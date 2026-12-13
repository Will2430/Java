# C# to Java: how the job tracker's code maps across

This file answers one question: **"I know the C# version; where is that idea in the Java version, and why does it
look the way it does?"** The plan and the status live in [PLAN.md](PLAN.md).

How it's built:
- The **big-picture map** (sections 1–5) was written first, from the C# code and the plan.
- **Each phase adds its own section** (section 4 onward), quoting the real Java next to the real C# once that code
  exists. A row marked *(planned)* hasn't been checked against real Java code yet.
- Each idea is told in the order: what it means, why it exists, a small example, the code, the edge case.

---

## 1. The two projects side by side

| Job | C# (MailDashboard) | Java (capture-to-text) |
|---|---|---|
| Build file | `.csproj` + NuGet packages | `pom.xml` + Maven dependencies |
| Startup and wiring | `Program.cs`: `builder.Services.Add...()` lines, then `app.Map...()` | `@Configuration` classes with `@Bean` methods, plus `application.properties` |
| Settings | `appsettings.json` + user-secrets, bound with `IOptions<MailOptions>` | `application.properties` + env vars, bound with a `@ConfigurationProperties` record |
| Database | EF Core + SQLite (`ApplicationDbContext`) | JPA/Hibernate + PostgreSQL (entities + repositories), tables made by Flyway |
| Endpoints | Minimal API: `app.MapPost("/sync", ...)` | `@RestController` with `@PostMapping("/api/resume/sync")` |
| Login | Cookie + Google OpenID Connect handler | Spring Security `oauth2Login` (cookie session) in its own filter chain |
| UI | Blazor Server components (`.razor`) | React components (`.jsx`) calling a JSON API |
| Tests | xUnit | JUnit 5 + AssertJ (already used by CTT) |

**Dependency injection** means a class lists what it needs in its constructor, and the framework hands those things
in. It's the same idea in both:
- C#: `public sealed class ApplicationService(IDbContextFactory<ApplicationDbContext> dbFactory)` (a primary constructor).
- Java: `@Service class ApplicationService { private final JobApplicationRepository apps; ApplicationService(JobApplicationRepository apps) {...} }`.
- What changes is only where the registration happens. C# registers by hand (`builder.Services.AddScoped<ApplicationService>()`);
  Spring finds classes marked `@Service` / `@Component` by scanning packages.

## 2. Database: EF Core to JPA/Hibernate (planned; confirmed in Phase 1)

The overall shape stays the same: **load one person's "book", let the tracker change it, then save only what changed.**
Both EF Core and Hibernate do the "only what changed" part by themselves.

**Change tracking** means the framework remembers each row as it was loaded, and at save time it writes only the
differences. EF calls it change tracking; Hibernate calls it *dirty checking*. It's why `ApplicationService.UpdateAsync`
can let `ApplicationTracker` edit plain objects and never write an `UPDATE` by hand.

| EF Core (C#) | JPA / Hibernate (Java) | Note |
|---|---|---|
| `DbSet<JobApplication> Applications` | `interface JobApplicationRepository extends JpaRepository<JobApplication, Long>` | The repository is the table's "front door" |
| `IDbContextFactory` + `await using var db = ...` (one short-lived context per call) | A `@Transactional` method: Spring opens an `EntityManager` at the start and closes it at the end | Same lifetime idea: one unit of work per call |
| `db.SaveChangesAsync()` | Happens automatically when the `@Transactional` method returns | Dirty checking runs at commit |
| `db.Applications.AddRange(newOnes)` | `apps.saveAll(newOnes)` | New objects must still be announced, in both |
| `AsNoTracking()` | `@Transactional(readOnly = true)` | Read-only: skip the change bookkeeping |
| `.Where(a => a.Owner == owner)` (LINQ) | Derived query: `findByOwner(String owner)`, or `@Query("select a from JobApplication a where a.owner = :owner")` | Spring builds the SQL from the method name |
| `.Include(a => a.History)` | `@EntityGraph(attributePaths = "history")` on the repository method, or `join fetch` | **Edge case:** see "lazy loading" below |
| `OwnsOne(a => a.Job)` (owned type: its columns live in the parent's table) | `@Embeddable class JobIdentity` + `@Embedded JobIdentity job` | Same table, prefixed columns |
| `.HasConversion<string>()` on an enum | `@Enumerated(EnumType.STRING)` | Stored as `"Interview"`, not `2`, so reordering the enum can't corrupt data |
| `HasMany(a => a.History).WithOne().HasForeignKey(e => e.JobApplicationId)` | `@OneToMany(cascade = ALL) @JoinColumn(name = "job_application_id") List<ApplicationEvent> history` | `cascade` = saving the parent saves new history rows too |
| `HasOne(x => x.Suggested)...OnDelete(DeleteBehavior.SetNull)` | `@ManyToOne @JoinColumn(name = "suggested_application_id") @OnDelete(action = OnDeleteAction.SET_NULL)` | |
| `HasIndex(a => a.Owner)` | `@Table(indexes = @Index(columnList = "owner"))` | |
| `HasIndex(x => new { x.Owner, x.MessageId }).IsUnique()` | `@Table(uniqueConstraints = @UniqueConstraint(columnNames = {"owner", "message_id"}))` | |
| `Ignore(x => x.NeedsReview)` | `@Transient`, or simply a method instead of a field | |
| `EnsureCreated()` | (not used) `spring.jpa.hibernate.ddl-auto=update` is the closest match | We skip this: on RDS you want every table change written down and reviewed |
| EF Migrations (`dotnet ef migrations add`, then `database update`) | Flyway: numbered SQL files `V1__resume_tables.sql`, `V2__...`, run in order at startup; `ddl-auto=validate` checks the entities match | Same idea: each change to the tables is a file in git, applied once per database |
| `UseSqlite("Data Source=applications.db")` | `spring.datasource.url=jdbc:postgresql://localhost:5432/capturetotext` | The only line that names the database. Switching SQLite to Postgres in C# is the same one-line change, plus new migrations |

**Two edge cases that behave alike in both:**
- **Empty embedded groups come back as null.** C# needed `app.Navigation(a => a.Notes).IsRequired()` because a `Notes`
  with every column empty loaded as `null`. Hibernate does the same with an all-null `@Embedded`. Fix it the same
  way in spirit: the getter, or a `@PostLoad` method, replaces a null with an empty `JobNotes`.
- **Lazy loading (Java-only trap).** EF loads `History` only when you write `Include`. Hibernate loads a `@OneToMany`
  only when you first *touch* the list. If that first touch happens after the transaction has ended (say, while turning
  it into JSON for React), it throws `LazyInitializationException`. Fix: fetch it on purpose with `@EntityGraph`, the
  same as writing `Include`.

## 3. Language: C# to Java (planned; confirmed in Phases 2–5)

| C# | Java 17 | Example from this code |
|---|---|---|
| `record ApplicationRead(...)` | `record ApplicationRead(...)` | Almost identical |
| `read with { ReviewReason = doubt }` | No `with`. Write a small method: `read.withReviewReason(doubt)` returns a new record | `ApplicationTracker.Track` |
| `string?` (nullable reference) | Plain `String` (anything can be null); optionally `@Nullable` | Nulls aren't checked by the compiler in Java |
| `ApplicationStage?` (nullable enum) | `ApplicationStage` (an enum variable can already be null) | |
| `stage > app.Progress.Stage` (comparing enums) | `stage.compareTo(app.progress().stage()) > 0` | "Enum order is the journey order" stays true |
| LINQ: `.Where().Select().ToList()` | Streams: `.stream().filter().map().toList()` | `Match()` in the tracker |
| `MaxBy(a => a.Progress.LastEmailUtc)` | `.max(Comparator.comparing(a -> a.progress().lastEmailUtc())).orElseThrow()` | `Latest()` |
| `switch` expression with `_ =>` | `switch` expression with `default ->` | Stage mapping in `OllamaReader` |
| `[GeneratedRegex(...)]` | `private static final Pattern X = Pattern.compile(...)` | `HtmlText`, `ApplicationKeys` |
| `async Task<T>` / `await` | Ordinary blocking methods returning `T` | Spring MVC gives each request its own thread, so waiting doesn't block anyone else |
| `CancellationToken` (the Stop button) | A per-sync stop flag (`AtomicBoolean`) checked between emails, plus `Future.cancel(true)` to interrupt a wait | Phase 5 |
| `Channel.CreateBounded<T>(2)` (a queue between two loops) | `new ArrayBlockingQueue<>(2)`; `put()` waits when full, just like `WriteAsync` | `ApplicationProfile` |
| `IAsyncEnumerable<T>` + `yield return` | A callback (`Consumer<List<MailItem>>`) called for each batch | `GmailMailSource.FetchBatchesAsync` |
| `HttpClient.PostAsJsonAsync` | `RestClient.post().uri(...).body(req).retrieve().body(Answer.class)` | `OllamaReader.AskAsync` |
| `JsonSerializer` | Jackson `ObjectMapper` (already in Spring) | |
| MimeKit (`MimeMessage.Load`) | Jakarta Mail (`new MimeMessage(session, inputStream)`) | `.eml` parsing |
| `IAntiforgery` (CSRF check on `/sync`) | Spring Security CSRF + `CookieCsrfTokenRepository` | Phase 6 |

## 4. Blazor to React: what carries over and what doesn't

This is the part that *doesn't* port line by line, so here's the background first.

**Blazor Server** runs your components **on the server**. The browser is a screen connected over a live socket
(SignalR). When you click a button, the click travels to the server, your C# method runs there, and the server sends
back only the bits of HTML that changed.

**React** runs your components **in the browser**. It has no direct access to the database or to C# services. It can
only ask the server over HTTP (`fetch`) and get JSON back.

That single difference explains every row below:

| In `ApplicationsBoard.razor` | In React | Why it changes |
|---|---|---|
| `@inject ApplicationService Apps`, then `Apps.ListAsync(owner)` directly | `fetch("/api/resume/board")` to a `@GetMapping` that calls `ApplicationService.list(owner)` | The browser can't call a Java object; an endpoint has to exist in between |
| `private bool reviewTab;` + `@onclick="() => reviewTab = true"` | `const [reviewTab, setReviewTab] = useState(false)` + `onClick={() => setReviewTab(true)}` | **Carries over almost directly.** Both are "a field the UI redraws from" |
| `@if (...) { } else { }`, `@foreach` | `{cond ? <A/> : <B/>}`, `{list.map(a => <tr key={a.id}>...</tr>)}` | Same idea, different syntax |
| `StateHasChanged()` / the live board refresh during sync | Polling `GET /api/resume/sync/status` every ~2 s while running, then refetching the board | No server push by default. CTT already polls for OCR. (Server-Sent Events would be the closer match to Blazor's push.) |
| Owner read from the server's auth state | Still read on the server, from the Google login in the controller | The browser is never trusted for "who am I" |
| Forms posting with an antiforgery token | `fetch` with the `X-XSRF-TOKEN` header, copied from the `XSRF-TOKEN` cookie | Same protection, done by hand in JS |
| CSS classes (`tile`, `badge interview`, `tabs`) | Same class names, with the CSS copied across | **Carries over unchanged** |

So what transfers: **how the screen is broken into pieces, the state each piece holds, the conditions and loops, and
the CSS.** What's new: **an API layer** (each Blazor method call becomes an endpoint plus a `fetch`), and **polling**
instead of the server pushing updates.

## 5. Sign-in: one scheme per mode (C#) vs one chain per URL area (Java) (planned; confirmed in Phase 6)

- **C#:** `Program.cs` picks **one** login for the whole app from config: `if (UseGraph) AddMicrosoftIdentityWebApp(...)
  else if (UseGmail) AddGoogleOpenIdConnect(...)`. The scope `GmailReadonly` is added at sign-in.
- **Java:** CTT already has one `SecurityFilterChain` (a list of security checks every request passes through) for
  Keycloak bearer tokens. We add a **second** chain with `securityMatcher("/api/resume/**", "/oauth2/**", "/login/oauth2/**")`
  and `@Order(1)`, so those URLs use Google + a session cookie and everything else keeps using Keycloak.
- **Why two chains instead of one switch:** C# chose one login per run. Here both services run at once, each with its own login.
- **Edge case:** a cookie login brings CSRF risk back (CTT's `CLAUDE.md` says so). The Google chain turns CSRF on;
  the Keycloak chain keeps it off.

---

## 6. Phase 1, in real code: the database

### 6.1 Switching the tracker on and off

**Meaning:** the tracker only runs when the Spring **profile** `resume` is on. A profile is a named set of extra
settings, chosen when the app starts (`-Dspring-boot.run.profiles=resume`).

**Why:** adding the JPA library makes Spring Boot try to connect to a database at startup. The AWS server has no
Postgres, so without a switch the whole API (receipts too) would fail to start there.

**How it works.** Three parts, each in its own file:

| Part | Where | What breaks without it |
|---|---|---|
| `spring.autoconfigure.exclude=...DataSource..., ...HibernateJpa..., ...Flyway...` | `application.properties` | Boot connects to Postgres on every start, and the server crashes |
| `spring.autoconfigure.exclude=` (empty) + the Postgres URL | `application-resume.properties` | With the profile on, there would still be no database |
| `@Profile("resume")` on `ApplicationService` | the class | With the profile off its repositories don't exist, so Spring can't build it and fails at startup |

**C# had no such switch:** MailDashboard was only ever the tracker (plus invoices), and SQLite is just a file, so
"no database" never happened.

### 6.2 `DbContext` → entities + repositories

C# put the mapping in one place (`OnModelCreating`). JPA puts each rule as an annotation on the field it's about.

```csharp
// ApplicationDbContext.cs
app.OwnsOne(a => a.Progress, p => p.Property(x => x.Stage).HasConversion<string>());
app.Navigation(a => a.Notes).IsRequired();
app.HasMany(a => a.History).WithOne().HasForeignKey(e => e.JobApplicationId);
```

```java
// JobApplication.java + JobProgress.java
@Embedded private JobProgress progress;          // JobProgress is @Embeddable, with:
@Enumerated(EnumType.STRING) private ApplicationStage stage;

@OneToMany(cascade = CascadeType.ALL)
@JoinColumn(name = "job_application_id", nullable = false)
@OrderBy("mail.receivedAtUtc")
private List<ApplicationEvent> history;

@PostLoad private void fillEmptyGroups() { if (notes == null) notes = new JobNotes(); }   // = IsRequired()
```

Things that differ:
- **`@OrderBy` lives on the field.** C# sorted in the query (`Include(a => a.History.OrderBy(...))`). In Java, the
  list is always loaded oldest first.
- **No `JobApplicationId` property on `ApplicationEvent`.** `@JoinColumn` on the parent owns that column, so the child
  doesn't need a copy of it.
- **`ApplicationRead` is a record and also `@Embeddable`.** Hibernate 6 can store records. Its `needsReview()` is a
  method, not a field, so nothing needs ignoring (C#: `g.Ignore(x => x.NeedsReview)`).
- **Column names are written out** (`mail_from`, `guess_company`) because the Flyway SQL creates them by name.
  `FROM` is also an SQL keyword.

### 6.3 Queries: LINQ → method names

```csharp
db.Applications.Where(a => a.Owner == owner).Include(a => a.History).OrderByDescending(a => a.Progress.LastEmailUtc)
```

```java
@EntityGraph(attributePaths = "history")
List<JobApplication> findByOwnerOrderByProgressLastEmailUtcDesc(String owner);
```

Spring Data reads the method name: `findBy` + `Owner` (where owner = ?) + `OrderBy` + `ProgressLastEmailUtc`
(the `progress.lastEmailUtc` path) + `Desc`. `@EntityGraph` is the `Include`.

### 6.4 The unit of work: `IDbContextFactory` → `@Transactional`

```csharp
await using var db = await dbFactory.CreateDbContextAsync(ct);   // open
...change objects...
await db.SaveChangesAsync(ct);                                    // write what changed
```

```java
@Transactional                       // Spring opens the database session here...
public void update(String owner, Consumer<ApplicationBook> change) {
    ...change objects...
    applications.saveAll(newOnes);   // new rows still have to be announced, as in C#
}                                    // ...and writes what changed here, on commit
```

The "load the book, change it, save what changed" story (`ApplicationService.update`) is the same in both, line for
line, including the comment about new rows.

### 6.5 Tests: throwaway SQLite file → throwaway Postgres container

| C# `ApplicationServiceTests` | Java `ApplicationServiceStoreTest` |
|---|---|
| A temp `.db` file per test class, `EnsureCreated()` | `@Container @ServiceConnection PostgreSQLContainer` (Docker), with the real Flyway files |
| A fresh `DbContext` per call, so reads really hit the file | `@Transactional(propagation = NOT_SUPPORTED)`: without it, `@DataJpaTest` wraps each test in one transaction, and reads come back from memory |
| Deletes the file in `Dispose()` | A random owner per test instead of cleaning up |

The C# tests run the tracker and the sync loop (phases 2 and 5). Phase 1's Java test checks the mapping alone: a
saved book loads back with every group filled in. The C# tests get ported once those pieces exist.

## 7. Phase 2, in real code: emails and the tracker

### 7.1 Reading an email: MimeKit → Jakarta Mail

| MimeKit (C#) | Jakarta Mail (Java), in `EmlParser` | Note |
|---|---|---|
| `MimeMessage.LoadAsync(stream)` | `new MimeMessage(session, inputStream)` | A `Session` is Jakarta's settings holder; an empty one is enough for parsing |
| `message.MessageId` | `message.getMessageID()`, then strip `<` `>` | MimeKit strips the brackets itself. We strip them too, so ids match between the folder and Gmail |
| `message.From.Mailboxes.FirstOrDefault()` | `message.getFrom()[0]`, as an `InternetAddress` | `getAddress()` / `getPersonal()` = `Address` / `Name` |
| `message.Date` | `message.getSentDate().toInstant()` | |
| `message.TextBody ?? HtmlText.ToPlain(message.HtmlBody)` | `findText(message, "text/plain")`, else the HTML one through `HtmlText` | Jakarta has no `TextBody`, so `findText` walks the parts itself, skipping attachments |

`MailItem` has **no attachments** in Java: only the invoice side reads PDFs, and that stays in MailDashboard. Your
MimeKit comments (on `Mailboxes`, `MimePart`, `MemoryStream`) stay in the C# file, because they describe MimeKit.

### 7.2 Regex with a function: the Java 17 catch

```csharp
text = Links().Replace(text, m => ... m.Groups["u"].Value ...);
```

```java
Matcher m = LINKS.matcher(html);
while (m.find()) {
    m.appendReplacement(out, Matcher.quoteReplacement(words + " [" + m.group("u") + "]"));
}
m.appendTail(out);
```

- **Why the loop:** Java does have `replaceAll(match -> ...)`, but in Java 17 the `match` object can't read a named
  group like `"u"` (that arrived in Java 20). The `find()` / `appendReplacement` loop is the classic way.
- **Edge case:** in Java's replacement text, `$1` means "group 1" and `\` escapes. A URL like `?p=$1` would break, or
  even throw. `Matcher.quoteReplacement` makes it plain text. C# treats a function's return value as plain text
  already. The test `a_dollar_sign_in_a_link_is_kept_as_text` covers it.
- `RegexOptions.Singleline` = `Pattern.DOTALL` (`.` also matches a newline). `WebUtility.HtmlDecode` = Jsoup's
  `Parser.unescapeEntities`.

### 7.3 The tracker: almost line for line

| C# | Java |
|---|---|
| `(JobApplication? App, string? Doubt)` (a tuple) | `private record Match(JobApplication app, String doubt)` |
| `read with { ReviewReason = doubt }` | `read.withReviewReason(doubt)`, a small method on the record |
| `stage > app.Progress.Stage` | `stage.compareTo(app.getProgress().getStage()) > 0` |
| `app.Notes.PostingUrl ??= read.PostingUrl` | `if (notes.getPostingUrl() == null) notes.setPostingUrl(read.postingUrl())` |
| `switch` with `case ... when item.Suggested is { } app:` | `if / else if`. Java 17 has no `when` guards in `switch` (Java 21 does) |
| `MaxBy(a => a.Progress.LastEmailUtc)!` | `stream().max(Comparator.comparing(...)).orElseThrow()` |

### 7.4 `ResolveAsync`: changing a local from inside a lambda

```csharp
var ok = false;
await UpdateAsync(owner, book => { ... ok = ApplicationTracker.Resolve(book, item, choice); }, ct);
```

```java
var ok = new AtomicBoolean(false);
update(owner, book -> ... ok.set(ApplicationTracker.resolve(book, item, choice)));
```

**Why:** a C# lambda can change a local variable. A Java lambda can only *read* locals, and only ones that are never
reassigned ("effectively final"). So the answer goes in a small holder object, which the lambda changes instead.

## 8. Phases 3 and 4, in real code: the reader and the eval

### 8.1 Calling Ollama: HttpClient → RestClient

| C# | Java (`OllamaReader`) | Note |
|---|---|---|
| `http.PostAsJsonAsync(uri, request, Json, ct)` | `http.post().uri("/api/chat").body(request).retrieve().body(ChatResponse.class)` | Jackson writes and reads the JSON, like `System.Text.Json` |
| `response.EnsureSuccessStatusCode()` | built into `retrieve()` | A 5xx throws `HttpServerErrorException` |
| anonymous `new { model, stream, ... }` | `private record ChatRequest(...)` | Java has no anonymous objects; a record is the short way. `keep_alive` needs `@JsonProperty` |
| `catch (...) when (ex is HttpRequestException or ...)` | `catch (RestClientException \| JsonProcessingException \| IllegalStateException ex)` | Connection refused and timeouts arrive as `ResourceAccessException`, a `RestClientException` |
| `HttpClient` default 100 s timeout | `SimpleClientHttpRequestFactory` with `readTimeout` (2 min) | Spring has **no** read timeout by default: a hung model would block forever |
| `Action<string>? log` | `Consumer<String> log` | The app passes the SLF4J logger; tests pass `line -> { }` |
| raw string `""" ... """` | text block `""" ... """` | Both strip the shared indent. A Java text block also strips spaces at line ends (one in the prompt) |
| `text[..max]` | `text.substring(0, max)` | |

**The schema's field order:** an anonymous C# object keeps the order you write it in. A Java `Map.of` doesn't promise
any order, so the schema uses a `LinkedHashMap`. The test `the_model_writes_the_quote_before_the_stage` checks it.

### 8.2 The fake server: HttpMessageHandler → MockRestServiceServer

```csharp
new OllamaReader(new HttpClient(new FakeOllama(answer, status)), new OllamaSettings())
```

```java
RestClient.Builder builder = RestClient.builder();
MockRestServiceServer.bindTo(builder).build()
        .expect(requestTo("http://localhost:11434/api/chat"))
        .andExpect(request -> sent = JSON.readTree(((MockClientHttpRequest) request).getBodyAsString()))
        .andRespond(ollamaSays(answer));
new OllamaReader(builder, new OllamaSettings(), line -> { });
```

**Why the reader takes a builder:** `bindTo` swaps the builder's network layer for the fake one. If the reader
received a finished `RestClient`, there would be nowhere to plug the fake in. `connect(...)` adds the real timeouts
for the app; tests skip it. `withException(new ConnectException(...))` stands in for "Ollama not running". The C#
tests had no case for that.

### 8.3 A lambda that changes a list (compare 7.4)

```java
var links = new ArrayList<String>();
URLS.matcher(body).replaceAll(m -> { links.add(m.group(1)); return "[link " + links.size() + "]"; });
```

This compiles, while `ok = true` inside a lambda doesn't. The rule only forbids pointing `links` at a *different*
list. Adding to the list it already points at is fine. Here the group is read by number (`group(1)`), because the
object passed to `replaceAll` can't read a named group in Java 17.

### 8.4 Tagged tests: `[Trait]` → `@Tag`

| xUnit | JUnit 5 + Surefire |
|---|---|
| `[Trait("needs", "ollama")]` | `@Tag("ollama")` |
| `dotnet test --filter "needs!=ollama"` | `<excludedGroups>ollama</excludedGroups>` in the pom (the default) |
| `dotnet test --filter "needs=ollama"` | `-Dgroups=ollama -DexcludedGroups=none` |

### 8.5 The eval: precision and recall

The meaning, with the sample run as the example:
- **precision** = of the emails the reader *kept*, how many really were applications. A job alert on the board lowers it.
- **recall** = of the real application emails, how many the reader *kept*. A dropped rejection lowers it.
- **right stage** = real emails given exactly the right stage (kept as "applied" when it was "rejected" still counts for recall).

```
run 1: precision 9/9 = 1.00   recall 9/9 = 1.00   right stage 9/9
```

Why two runs: Ollama at temperature 0 is close to repeatable, but not guaranteed. An email whose answer changes
between runs is marked `UNSTABLE`, which is a sign it's borderline. Why `exec:java` and not a test: the eval is a
measurement, not a pass/fail check, and it needs a real model. `EvalScore` (the maths) is the part that is tested.

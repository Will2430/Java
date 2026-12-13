# Job tracker: moving it from MailDashboard (C#) into capture-to-text (Java)

**Read this first in any new session.** It says what we're doing, what's decided, and where we stopped.
Its partner file, [PARALLELS.md](PARALLELS.md), maps each C# idea to its Java version.

- Started: 2026-12-13
- Status: **Phase 0 done (this plan). Phase 1 not started.**

---

## 1. Why we're doing this

- **MailDashboard is the work project.** The job tracker inside it is personal exploration, and mixing the two clutters
  the work code. The C# copy stays where it is. **Nothing in MailDashboard gets deleted.**
- **The real goal is the ML work** (see section 6). The tracker's local model (Ollama, `qwen2.5:7b`) has hit a "prompt
  ceiling": extra prompt rules stopped helping. The next step is measuring it properly, then trying a fine-tuned
  adapter or a small classifier. That's easier to grow in a personal repo.
- **The port should read like the C#.** The same class names, the same steps, the same comments where they still fit.
  Then the Java can be read by comparing it with the C#, without relearning it.

## 2. Decisions (locked)

| Decision | Choice | Why |
|---|---|---|
| Where | Inside `capture-to-text`, package `com.capturetotext.app.resume` | You want one project. It sits under `app` because Spring only scans for classes under the main class's package (`CaptureToTextApplication` is in `com.capturetotext.app`). |
| Grouping | Everything for the tracker under `resume/`, split into sub-folders by job (see section 4) | In MailDashboard the invoice code and the tracker share generic folders (`Mail/`, `Sync/`, `Data/`). Here the tracker gets its own folder. |
| Database | **PostgreSQL through JPA/Hibernate** for the tracker; receipts stay on MongoDB. Local: a `postgres` service in `docker-compose.yml`. AWS later: RDS. Tables are made by **Flyway** migration files, not by Hibernate. | Postgres runs the same locally and on RDS, so nothing changes at deploy time. JPA code doesn't care which SQL database it talks to; only the driver, the URL and the table-creation SQL differ. Flyway is the Java version of EF Migrations, and it's safer than auto-creating tables on a real server. |
| Sign-in | **One sign-in page with two buttons**: "Continue with your account" (Keycloak) and "Continue with Google". Each sign-in unlocks its own service; the other service's tab is **greyed out and locked** in the top bar, with a link to sign in with that method too. | Gmail access needs a Google login. Spring lets each URL area have its own security rules (a "filter chain"), so the two sit side by side. A Keycloak user and a Google user are separate people to the app, with no account linking for now. |
| UI | **React**, in the existing `frontend/` (Vite), with **one shared theme for both services**: MailDashboard's warm beige palette (`--bg #f6f1e9`, clay accent `#a4532b`, light and dark mode) | It's consistent, and React is the more common skill. Blazor stays alive in your work project. |
| Look check | **Playwright screenshots** of every screen at desktop (1280) and phone (390) width, light and dark mode, compared against the wireframes | It catches broken layout and theme drift without anyone clicking through by hand. |
| Wireframes | Canvas: https://claude.ai/artifact/Km72Qez5sUsrP44KziJrdQ (1 sign-in picker, 2 Receipts with Job tracker locked, 3 Job tracker with Receipts locked) | It's the target for Phase 7 and the Playwright checks. |
| Mail sources | **Gmail + folder of `.eml` files only.** No Outlook/Graph | Graph (Outlook) mode is the work-side need; the tracker only ever used Gmail. |
| On the AWS server | **Off unless the Spring profile `resume` is on** (`-Dspring-boot.run.profiles=resume`). Changed from a plain `app.resume.enabled` property in Phase 1: see PARALLELS.md 6.1 | Adding JPA makes Spring Boot connect to a database at startup, and the server has no Postgres. A profile can switch that whole startup step off; a plain property can't. The stage 4 deploy doesn't change. |

## 3. What moves and what stays

**Moves** (about 1,500 of MailDashboard's 4,180 lines, plus ~500 lines of tests):

| C# file | What it does |
|---|---|
| `Core/Mail/MailItem.cs`, `HtmlText.cs`, `FolderMailSource.cs`, `IMailBatchSource.cs` | One email in a common shape; HTML to plain text; reading `.eml` files |
| `Core/Applications/*` (6 files) | The entities, name matching, the tracker rules, the Ollama reader |
| `Core/Sync/MailProfile.cs` (the `ApplicationProfile` half) | The download-while-reading sync loop |
| `Web/Data/ApplicationDbContext.cs`, `ApplicationService.cs` | Database mapping and queries |
| `Web/Mail/GmailMailSource.cs` | Gmail download with batching and rate-limit stop |
| `Web/Services/SyncJobs.cs`, `SyncLog.cs`, `SyncService.cs`, part of `MailOptions.cs` | One background sync per person, Stop, the sync log |
| `Web/Components/Applications/ApplicationsBoard.razor` | The board (rewritten in React, not ported) |
| Part of `Web/Program.cs` | Google sign-in, `/sync`, `/sync/stop` |
| `tests/.../ApplicationTrackerTests.cs`, `OllamaReaderTests.cs`, `HtmlTextTests.cs`, `ApplicationServiceTests.cs`, part of `SampleSyncTests.cs` | Tests |
| `samples/applications/*.eml` | Test emails |

**Stays in MailDashboard only:** the invoice side (`Documents/`, `Recognition/`, `PdfText`, `DocumentService`,
`MailDbContext`, `Home.razor`, `Notifier`, `GraphMailSource`, `tools/SampleGen`, `samples/*.eml` + `samples/pdfs`).

## 4. Where things go in capture-to-text

```
capture-to-text/
  docs/resume-tracker/PLAN.md, PARALLELS.md      <- these files
  src/main/java/com/capturetotext/app/resume/
    mail/      MailItem, HtmlText, EmlParser + FolderMailSource, GmailMailSource
    reader/    ApplicationRead, ApplicationReader (interface), OllamaReader, OllamaSettings
    tracker/   ApplicationTracker, ApplicationKeys, ApplicationBook, TrackOutcome, ReviewChoice
    model/     JobApplication (+ JobIdentity, JobProgress, JobNotes), ApplicationEvent, MailRef, ReviewItem, SeenEmail
    store/     JPA repositories + ApplicationService
    sync/      ApplicationProfile, SyncJobs, SyncLog, SyncResult
    web/       ResumeController (board, notes, review, sync, stop)
    config/    ResumeSecurityConfig (Google chain), ResumeProperties, JPA setup
  src/test/java/com/capturetotext/app/resume/   <- ported tests
  samples/resume/            <- the trimmed sample .eml files
  samples/resume/private/    <- full real emails for scoring, GIT-IGNORED
  frontend/src/resume/       <- the React board
  ml/resume-reader/          <- later: Python training notebooks (Phase 8)
```

## 5. Phases

Each phase ends with something that runs and has tests. **Each phase also adds its section to PARALLELS.md, quoting
the real Java next to the real C#.**

The order puts the ML path first. After Phase 4 you can score the model **without** any login or UI. Sign-in and React
come after.

### Phase 1: Foundations (Postgres beside Mongo)
1. Add `spring-boot-starter-data-jpa`, `org.postgresql:postgresql`, `org.flywaydb:flyway-core` +
   `flyway-database-postgresql` to `pom.xml`. Add a `postgres` service to `docker-compose.yml`.
2. Tell Spring Data which repositories are which: Mongo ones in `app.repository`, JPA ones in `app.resume.store`.
   Without this, Spring sees both modules, can't tell which store a repository belongs to, and logs warnings or guesses.
3. Port the entities (`model/`) and the repositories. Write the first Flyway file
   (`src/main/resources/db/migration/V1__resume_tables.sql`) and set `spring.jpa.hibernate.ddl-auto=validate`, so
   Hibernate only *checks* that the tables match the entities. That's the EF Migrations workflow, not `EnsureCreated()`.
4. Add the `resume` profile switch. (The Docker build uses `-DskipTests`, so tests that need Docker can't break it.)
   Store tests use a Postgres Testcontainer (CTT already uses Testcontainers for Mongo, Kafka and Redis).
5. A store mapping test (`ApplicationServiceStoreTest`). The C# `ApplicationServiceTests` drive the tracker and the
   sync loop, so they're ported in Phases 2 (`resolve`) and 5 (sync).
- **Done when:** the app starts with both Mongo and Postgres, the store tests pass, and the existing CTT tests still pass.
- **Status: DONE 2026-12-13.** 33/33 API tests pass. `spring-boot:run` with the `resume` profile ran Flyway V1 on the
  compose Postgres and started. `ApplicationService.resolve` (needs `ApplicationTracker`) moves to Phase 2.

### Phase 2: Core logic (pure code, no web)
1. `mail/`: `MailItem`, `HtmlText`, and `.eml` parsing (MimeKit becomes Jakarta Mail), plus `FolderMailSource`.
2. `tracker/`: `ApplicationKeys`, `ApplicationBook`, `ApplicationTracker` (match / create / apply / review).
3. Copy `samples/applications/*.eml` to `samples/resume/`.
4. Port `HtmlTextTests`, `ApplicationTrackerTests` and the tracker part of `SampleSyncTests`.
- **Done when:** the same tests pass in Java with the same expected results.
- **Status: DONE 2026-12-13.** `resume/mail` (MailItem, MailSource, HtmlText, EmlParser, FolderMailSource),
  `resume/tracker` (ApplicationKeys, ApplicationTracker, TrackOutcome, ReviewChoice), `ApplicationService.resolve`.
  Ported tests: HtmlTextTest, ApplicationTrackerTest (14), FolderMailSourceTest (reads the 13 samples), and 2 more
  store tests from `ApplicationServiceTests`. 57/57 API tests pass. The C# `SampleSyncTests` turned out to be
  invoice-only, so they don't move.

### Phase 3: The reader (Ollama)
1. `reader/OllamaReader`: the same prompt, the same JSON schema (field order kept: `quote` first), `NumberLinks`, the
   `KEPT / REVIEW / DROPPED` log line. HttpClient becomes Spring's `RestClient`.
2. Port `OllamaReaderTests`, with a fake HTTP server so no real model is needed.
3. Tag any test that needs a real Ollama so the Docker build skips it.
- **Done when:** tests pass, and one manual run against your local Ollama reads a sample email.
- **Status: DONE 2026-12-13.** `resume/reader`: `ApplicationReader`, `OllamaReader` (prompt word for word, typos
  kept, so the eval measures what MailDashboard used), `OllamaSettings` (`resume.ollama.*`), `ReaderConfig`,
  `OllamaUnavailableException`. `OllamaReaderTest` (11) uses `MockRestServiceServer`. `OllamaReaderLiveTest` is
  tagged `ollama`; the pom's `excludedGroups` keeps it out of a normal `mvnw test`. Manual run: qwen2.5:7b read
  a1-dtcpay as applied / dtcpay / 1.00 in ~11 s.

### Phase 4: Eval tool (the ML starting line)
1. A small runnable class (or Maven profile). For every `.eml` in a folder, it runs the reader and compares the result
   with an expected stage stored next to it. It prints **precision** (of the emails kept, how many were real
   applications) and **recall** (of the real ones, how many were found).
2. Export the real emails listed in the MailDashboard handoff (Stronium, Bybit, Horizontal, Randstad, NASA, a Glassdoor
   alert, LinkedIn "application viewed", Maybank) into `samples/resume/private/` (git-ignored).
3. Run every check twice: temperature 0 still isn't stable on borderline emails.
- **Done when:** one command prints a score table. This is the **baseline** every later change is measured against.
- **Status: tool DONE 2026-12-13; step 2 (private emails) waits on you.** `resume/eval`: `EvalScore` (tested),
  `ReaderEval` (main). Labels in `expected.csv` next to the emails. Command:
  `./mvnw -q compile exec:java -Dskip.npm -Dskip.installnodenpm "-Dexec.args=<folder> 2"`.
  Public samples: precision 9/9, recall 9/9, right stage 9/9, both runs identical, ~50 s. Not a real baseline:
  the prompt was tuned on these. **To finish:** in Gmail, open each email, "⋮" > "Download message" (saves a
  .eml), put them in `samples/resume/private/` with an `expected.csv`, run the command on that folder.

### Phase 5: Sync engine
1. `sync/ApplicationProfile`: downloader and reader running together, joined by a queue that holds at most 2 batches.
   Save every 10 emails; on Stop or an error, keep what was already read.
2. `SyncJobs` (one sync per person, Stop button), `SyncLog` (`App_Data/sync-log.txt` becomes `data/sync-log.txt`, git-ignored).
3. Drive it with `FolderMailSource` first, so it's testable without Google.
- **Done when:** the C# "stop keeps already-read emails" test passes in Java.

### Phase 6: Google sign-in + Gmail
1. `config/ResumeSecurityConfig`: a **second security chain** for `/api/resume/**` and Google's login URLs. It uses
   `oauth2Login` (server-side session cookie) with the `gmail.readonly` scope and offline access (so Google returns a
   refresh token). CSRF protection is on, because this chain uses cookies. The existing Keycloak chain is unchanged.
2. `mail/GmailMailSource`: search, then download in batches of 20, and stop politely on the rate limit.
3. The Google client id and secret go in env vars or a git-ignored `application-local.properties`, never in git.
- **Done when:** sign in with Google, press sync (via curl or a test page), and rows appear in SQLite.

### Phase 7: React: sign-in picker, shared theme, board
1. **Sign-in picker.** Today `auth.js` calls `keycloak.init({ onLoad: 'login-required' })`, which jumps straight to
   Keycloak before React draws anything. Change it to `'check-sso'` (it only checks for an existing session), then show
   the picker page when neither login is active. "Continue with Google" goes to `/oauth2/authorization/google`.
2. **Who's signed in.** On load, the app asks both: does keycloak-js have a token, and does `GET /api/resume/me`
   answer 200? Each "yes" unlocks its tab. A locked tab is a disabled button with a lock icon and a "sign in with …" link.
3. **One theme.** Copy MailDashboard's tokens and shared classes (`topbar`, `tiles`, `tabs`, `badge`, `btn`,
   `table-wrap`) into `frontend/src/theme.css`, and restyle the existing OCR screens with them (they're plain blue
   today). Both services then share the top bar, buttons and tables.
4. **The board** in `frontend/src/resume/`: stage tiles, Applications and Needs-review tabs, notes editing, review
   buttons, Sync and Stop. It refreshes by polling while a sync runs, the same way CTT already polls for OCR results.
5. The Vite dev proxy also forwards `/oauth2` and `/login/oauth2`, so the cookie stays on one origin.
6. **Playwright look check:** a script that opens each screen (picker, Receipts, Job tracker, each with the other tab
   locked) at 1280 and 390 px wide, in light and dark mode, and saves screenshots to a git-ignored folder. Read them
   against the wireframes and fix anything off: overflow at phone width, wrong colours, text under 4.5:1 contrast.
- **Done when:** the whole flow works in the browser locally and the screenshots match the wireframes.

### Phase 8+: The ML track (the reason for all this)
1. **Input clues:** pass a `bulk` flag (from the `List-Unsubscribe` / `Precedence` headers) and strip footers before
   cutting to 1500 characters. Score it against the Phase 4 baseline.
2. **More labels:** grow the labelled set to a few hundred emails, using a stronger model to draft labels that you then check.
3. **Train**, in `ml/resume-reader/` (Python): (a) a QLoRA adapter on `qwen2.5:3b`, and (b) a small classifier
   (DeBERTa / ModernBERT). Compare prompted 7B vs LoRA 3B vs classifier on the same set: precision, recall, seconds per email.
4. Load the winner back in. Ollama takes an adapter through a Modelfile `ADAPTER` line; a classifier would be its own
   `ApplicationReader` implementation, which is exactly what that interface is for.

## 6. Known risks

- **Two transaction managers.** JPA adds one. CTT has no `@Transactional` today, so nothing breaks. If Mongo
  transactions are ever added, each `@Transactional` must name which manager it means.
- **Lazy loading.** `@OneToMany` lists (History) load lazily in Hibernate, unlike the explicit `Include` in EF. Reading
  them after the database session closes throws `LazyInitializationException`. Fetch them on purpose (see PARALLELS.md, Phase 1).
- **Empty embedded groups load as null** in Hibernate, the same gotcha as EF's `Notes` (`IsRequired()`). The same kind of fix is needed.
- **Sample emails in a GitHub repo.** `samples/applications/a1–a11` are trimmed copies of real emails (real company
  names). The repo has a GitHub remote (`Will2430/Java`). Check its visibility before committing them. Full real emails only ever go in the git-ignored folder.
- **The rate limiter skips Google users.** `RateLimitInterceptor` only charges requests that carry a Keycloak token
  (`JwtAuthenticationToken`). Google-session requests pass straight through. That's fine locally; in Phase 6, decide
  whether to key it on the Google user too.
- **Follow CTT's house rules** (its `CLAUDE.md`): the owner always comes from the signed-in user, never from the request
  body; someone else's row is a 404; and new failures are typed exceptions handled in `GlobalExceptionHandler`.
- **AWS is still suspended.** Phases 1–5 and 8 don't need AWS. Keep `app.resume.enabled=false` on the server so the stage 4 apply isn't affected.

## 7. Session log

Add one entry per session: date, what was done, where it stopped, and the next step.

- **2026-12-13:** Phase 0. Decisions made, this plan and PARALLELS.md written. No code yet.
- **2026-12-13 (later):** SQLite swapped for Postgres + Flyway (RDS-ready). Sign-in picker with locked tabs, one beige
  theme for both services, Playwright look check added to Phase 7. Wireframes published (link in section 2).
- **2026-12-13 (Phase 1 done):** JPA + Postgres + Flyway beside Mongo, behind the `resume` profile. Entities in
  `resume/model`, repositories + `ApplicationService` (list, saveNotes, getSeenIds, update) in `resume/store`,
  `ApplicationBook` in `resume/tracker`, `ApplicationStore` in `resume/sync`, `ApplicationRead` in `resume/reader`.
  `V1__resume_tables.sql`. `ApplicationServiceStoreTest`: 4 tests on a Postgres Testcontainer. All 33 API tests pass.
  The app started with the `resume` profile against the compose Postgres (it also needs MinIO up, as CTT always has).
  PARALLELS.md section 6 written. Nothing committed.
- **2026-12-13 (Phase 2 done):** see Phase 2's status. New libraries: `angus-mail` (Jakarta Mail) and `jsoup` (HTML
  entities). Samples copied to `samples/resume/` (13 files); `samples/resume/private/` is git-ignored. Nothing committed.
- **2026-12-13 (Phases 3 + 4):** see their statuses. Started the `ollama` container (MailDashboard's, models
  qwen2.5:7b + 3b). 71/71 API tests pass; the app starts with the `resume` profile. Nothing committed.
  **Next:** export the private emails + label them, run the eval twice on them, record the baseline here. Then
  Phase 5 (sync engine).

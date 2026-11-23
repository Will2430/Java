# Study Notes

## Table of Contents
1. [Payment Service](#1-payment-service)
2. [Kafka OCR Workers](#2-kafka-ocr-workers)
3. [Kubernetes / Minikube CPU Starvation](#3-kubernetes--minikube-cpu-starvation)
4. [AWS SAA / Networking Fundamentals](#4-aws-saa--networking-fundamentals)
5. [Statistics (SPC)](#5-statistics-spc)
6. [.NET: DbContext and DbContextFactory](#6-net-dbcontext-and-dbcontextfactory)
7. [Spring Annotations and Code Walkthrough](#7-spring-annotations-and-code-walkthrough)
8. [Stage 4 Deploy: Reverse Proxy and First Login](#8-stage-4-deploy-reverse-proxy-and-first-login)
9. [DynamoDB vs Cassandra](#9-dynamodb-vs-cassandra)
10. [Memory Page](#10-memory-page)
11. [Protocol Layers](#11-protocol-layers)
12. [DNS](#12-dns)
13. [Atlas Terraform Specification](#13-atlas-terraform-specification)
14. [Spring Proxies, AOP and Lazy Loading](#14-spring-proxies-aop-and-lazy-loading)
15. [Hibernate vs EF Core](#15-hibernate-vs-ef-core)
16. [EF Core: MailDbContext](#16-ef-core-maildbcontext)
17. [Stage 4 Terraform: Reverse Proxy and the Boot Script](#17-stage-4-terraform-reverse-proxy-and-the-boot-script)

---

## 1. Payment Service

### 1.1 Checkout retry guard: `hasCheckoutAttemptSince`

- `hasCheckoutAttemptSince(cutoff)` checks whether there is an attempt within the last *threshold* seconds (30s).
- `cutoff = now − threshold`. For example, if the current instant is `10:00:00` and the threshold is 30s, the cutoff is `09:59:30`.
- If the last checkout attempt is stamped **after** the cutoff, it is less than 30s old. This means the previous request hadn't finished, so we return **409**.
- If the last attempt is stamped **at or before** the cutoff, 30s have passed, so it should be retried and a new checkout attempt is made.
- So the cutoff marks the start of a 30s window before the current instant. If our initial checkout attempt is stamped inside that window, 30s have not passed. Realistically, if we retry after 30s, the attempt now falls before the cutoff, and only then do we retry.

> **Correction:** The original note had `isAfter()` reversed ("the current timestamp was before the cutoff, meaning it should be retried"). The comparison is `lastAttempt.isAfter(cutoff)`. **True** means the attempt is recent (409). **False** means it is stale (retry).

```
                cutoff (now − 30s)
                  ↓
---- OLD --------|---------------- NOW
                 |<----- 30s ----->|
                 |
          attempt inside this window?
                 |
            YES → 409
            NO  → retry
```

```mermaid
flowchart TD
    A[Checkout request arrives] --> B["cutoff = now − 30s"]
    B --> C{"lastAttempt.isAfter(cutoff)?"}
    C -->|"Yes: attempt is less than 30s old"| D["409 Conflict<br/>previous request still in flight"]
    C -->|"No: attempt is 30s+ old"| E["Retry<br/>create new checkout attempt"]
```

### 1.2 Checkout URL flow (Stripe → browser redirect)

1. `startCheckout` takes the session created from Stripe and calls `markCheckoutCreated`, which sets the `checkoutUrl` in `Payment`.
   - Note: `PaymentResult` is a record declared at the end of `PaymentService` with `(Payment payment, boolean replayed)`.
2. `createPayment` then wraps the result in a `PaymentResult`.
3. The controller calling `createPayment()` uses `.replayed()` to decide the HTTP response code.
4. The controller constructs the `PaymentResponse` record from `Payment`, using `from()` to copy it, including `getCheckoutUrl()`.
5. Spring's Jackson then turns that record into JSON, and each record field becomes a JSON key.
6. Finally, in `PayPanel`, `payment.checkoutUrl` reads the key for the redirect.

```mermaid
flowchart TD
    A[Stripe Checkout Session] --> B[startCheckout]
    B --> C["markCheckoutCreated<br/>sets Payment.checkoutUrl"]
    C --> D["createPayment<br/>returns PaymentResult(payment, replayed)"]
    D --> E{"Controller: result.replayed()?"}
    E --> F["Pick HTTP status code"]
    F --> G["PaymentResponse.from(payment)<br/>copies getCheckoutUrl()"]
    G --> H["Jackson serializes record to JSON<br/>each field becomes a key"]
    H --> I["PayPanel reads payment.checkoutUrl"]
    I --> J[Browser redirects to Stripe]
```

### 1.3 Money representation

- Amount is usually stored in the smallest unit of the currency (e.g. cents for USD, as an integer/`long`), but here it's just going to be 1.
- `BigDecimal` is used for cases where we need arithmetic calculations, because a traditional `double` is a binary floating point. Some decimal fractions can't be represented exactly in binary.

> **Correction:** `0.1` isn't stored as something like "0.1;01000101". In binary, 0.1 is an infinitely repeating fraction, so a `double` stores the nearest representable value, `0.1000000000000000055511151231257827...`. That's why `0.1 + 0.2 != 0.3` with doubles.

- We need to explicitly define the rounding policy as well (`RoundingMode`), depending on whether we want to round up or down in different cases (e.g. `HALF_UP`, `HALF_EVEN`).

> **Note:** Create `BigDecimal` from a string or `BigDecimal.valueOf(...)`, not `new BigDecimal(0.1)`. The latter copies the double's binary error exactly.

### 1.4 MongoDB transactions and the outbox

- The current MongoDB can't handle multi-document transactions. You can't chain multiple queries updating different documents in a single transaction, because a standalone Mongo doesn't offer the option to bundle several writes into one all-or-nothing unit.
- If we start Mongo in **replica-set mode** (a single-node replica set is enough for development), we get access to the transaction machinery. This lets us commit and roll back a transaction as one unit, e.g. in the case of crashes. For example, in Postgres:

```sql
BEGIN;
  UPDATE payments SET status = 'SUCCEEDED' WHERE id = 42;
  INSERT INTO outbox (...) VALUES (...);
COMMIT;   -- a crash before this line undoes both
```

- With transactions, we could separate the outbox into its own **collection**.
- It's because of this limitation that we placed the outbox inside the payment document. A write to a single document is always atomic in MongoDB, so one write gives you the all-or-nothing guarantee.
- This stops being the case when one operation triggers updates across genuinely different documents.

---

## 2. Kafka OCR Workers

### 2.1 Topology

- A single Kafka broker is shared by all pods. It is a Docker Compose container living **outside** the Kubernetes cluster, whereas the pods are inside the Minikube cluster.
- The pods communicate with the broker from within the k8s cluster through an address and port reachable from inside the cluster.
- The consumer group is defined in the worker's properties. Since all 3 pods run the same image, they are in the same group. The broker sees 3 members and splits the partitions between them.
- Each active consumer has its own thread.
- The **workers** are really just another application we isolated for processing OCR. They are the consumers in a consumer group, and **Kafka** coordinates them. The API sends the capture ID to a topic, and the key decides which of the three partitions it goes to.

### 2.2 Offsets ("bookmarks")

- The `@KafkaListener` annotation means Spring Kafka handles progress tracking in consumer groups on its own.
- Kafka stores a bookmark (the **offset**) in an internal topic called `__consumer_offsets`. It is like a pointer that moves across the partition, indicating how far a consumer group has progressed within that partition.
- Spring's listener loop behind `@KafkaListener` polls the broker, gets a batch of messages, and calls the `handleUpload()` method once per message. After the batch is processed, it tells the broker to move the bookmark past this batch (default `AckMode.BATCH`).
- When a worker dies midway through processing:
  1. The bookmark was not moved.
  2. The broker realizes that the member is gone and triggers a **rebalance**.
  3. The partition is reassigned to one of the remaining workers.
  4. That worker picks up again from where the bookmark left off.

> **Note:** This means a message can be processed **more than once** (at-least-once delivery). `handleUpload()` should be idempotent, e.g. skip if the capture is already processed.

### 2.3 How a message ends up at a worker

1. The API calls `kafkaTemplate.send("capture-uploads", captureId, captureId)`.
   - The first `captureId` is the **key**. It is hashed, so the same ID always gets sent to the same partition.
   - The second is the **value**, so the listener/consumer can use it for database lookups.
2. The producer client hashes the key and picks a partition from it (e.g. P1). The same key always lands on the same partition.
3. The broker appends the message to P1.
4. The worker consumer assigned to P1 picks it up on its next `poll()`.
5. Spring calls `handleUpload(captureId)`, and after the batch, it commits the bookmark.

```mermaid
sequenceDiagram
    participant API as API pod
    participant Prod as Producer client (KafkaTemplate)
    participant Broker as Kafka broker
    participant Worker as Worker (assigned P1)

    API->>Prod: send("capture-uploads", captureId, captureId)
    Prod->>Prod: hash(key) → partition P1
    Prod->>Broker: produce to P1
    Broker->>Broker: append message to P1
    Worker->>Broker: poll()
    Broker-->>Worker: batch of messages
    Worker->>Worker: handleUpload(captureId) per message
    Worker->>Broker: commit offset (move bookmark)
```

### 2.4 Open concern: error handling

- With the default `DefaultErrorHandler`, a failing message is retried back to back with no delay, **10 delivery attempts in total** (1 + 9 retries). After that, it is logged and skipped.
- We need:
  - **Exponential backoff** between retries (`ExponentialBackOff`).
  - A **recovery mechanism**, so failed messages go to another topic instead of disappearing. `DeadLetterPublishingRecoverer` does this and publishes to `<topic>.DLT` by default.

### 2.5 Kafka broker address advertising

- Services in their own containers have an independent networking environment. In a plain localhost setup, the APIs can communicate through the Windows loopback interface. Containers need to rely on the Docker network, and Compose provides this via the service name.
- The Spring Boot pods connect to Kafka fine initially (the **bootstrap** connection). Upon connection, Kafka returns the broker's metadata, which advertises its address as `localhost` (relative to itself). When the producer (`KafkaTemplate` in the Spring pods) tries to connect to that address, it can't find a broker listening at localhost inside its own pod.
- Because Kafka is designed to work as a distributed cluster, each partition may be handled by a different broker, hence the need for separate, reachable addresses.

```mermaid
sequenceDiagram
    participant Client as Spring pod (KafkaTemplate)
    participant Kafka as Kafka broker
    Client->>Kafka: 1. Bootstrap connect (configured address)
    Kafka-->>Client: 2. Metadata: "I am at advertised.listeners address"
    Client->>Kafka: 3. Reconnect using the ADVERTISED address
    Note over Client: If advertised = localhost:9092,<br/>the pod connects to itself and fails
```

**Kafka settings:**

- `listeners=PLAINTEXT://0.0.0.0:9092`
  - `PLAINTEXT` is a non-TLS Kafka protocol. The producer sends structured binary requests to the broker without TLS encryption (`KafkaTemplate` takes care of the protocol). If encryption is needed, `SSL` (Kafka's protocol with TLS enabled) is used.
  - `0.0.0.0` means listen on all network interfaces.
- `advertised.listeners=PLAINTEXT://kafka:9092`
  - `kafka` is the hostname for a single-broker example. In a multi-broker cluster, each broker needs to advertise an address that uniquely identifies it **and** is reachable from the client's network.

> **Note:** `kafka` only resolves inside the Docker Compose network. If pods inside Minikube connect to a broker living in Compose, the advertised address must be reachable from the pods (e.g. `host.minikube.internal:<port>`). A common pattern is two listeners, e.g. `INTERNAL://kafka:9092` for Compose and `EXTERNAL://<host-reachable-address>:9094` for the cluster.

- Different brokers can share the same port number when they are distributed on different machines, because their IPs differ. If all brokers live on the same machine, the address (hostname/IP + port) must still be unique, so for local development, using different port numbers per broker is common.

---

## 3. Kubernetes / Minikube CPU Starvation

### 3.1 Container hierarchy

- **Node:** the machine that runs the pods. With the Docker driver, this is the Minikube container itself, not something within it.
- **Kubelet:** the k8s agent that runs on every node. It:
  - Starts and stops pods assigned to its node.
  - Reports the pods' status and node capacity back to the API server.
- **API server:** the k8s central point for reading and changing cluster state. Components read information from it. It checks and validates permissions and persists relevant state to **etcd** (k8s's persistent storage).
- **Scheduler:** lives within the node. Since it can't inspect the hardware itself, it simply trusts what the kubelet reports.

```
Docker Desktop Linux VM (kernel sees 16 CPUs)
└─ minikube container  ← the Node; cgroup cap 200 ms / 100 ms (= 2 CPUs)
   ├─ kubelet, kube-scheduler, API server, etcd   ← Kubernetes itself lives in here too
   ├─ API pods ×3      (request 250m each = 750m)
   ├─ Worker pods ×3   (request 500m each = 1500m)
   └─ Prometheus, Grafana, exporters, ...
                        total requests ≈ 2700m (2.7 CPUs)
```

**What happens when you run `kubectl get nodes`:**

1. `kubectl` sends an HTTP request to the Kubernetes API server.
2. The API server handles the request and returns the node information.
3. `kubectl` displays the result in your terminal.

So `kubectl` is the client, and the API server is the server that handles the request.

### 3.2 Why the node reports 16 CPUs

- The kubelet finds the node's capacity by asking the kernel. The Minikube container shares the Docker VM's Linux kernel, which in this case has **16 CPUs**.
- The cap on the Minikube container is declared elsewhere, in a **cgroup** file. A cgroup cap is a rule on how much CPU **time** is allowed, not how many CPUs exist.
- The kubelet doesn't read that cap, by design, so it reports the VM's hardware (16 CPUs).

### 3.3 Requests ("bookings") vs limits

- A **booking** is the pod's resource **request** defined in `deployment.yaml`, e.g. `cpu: "250m"` is a quarter of a full CPU. `worker.yaml` books `500m` per worker.
- 3 APIs (750m) + 3 workers (1500m) + Prometheus, Grafana, exporters, etc. comes to around 2700m, i.e. **2.7 CPUs**.
- When the scheduler compares the bookings, it sees that the node's reported capacity (16) can fit them. This is a **requests** check, not a limits check. So it simply places all the pods.
- However, it is the Docker VM's Linux kernel that enforces the cgroup cap, so in reality there is only 2 CPUs' worth of CPU time for all the pods. This causes **starvation**.

### 3.4 CFS period and quota

The kernel cap has two variables:

- **Period:** how often the budget (quota) refills. The default Linux period is **100ms**.
- **Quota:** the total CPU execution time allowed per period, **summed across all CPUs**.
  - Two cores can each contribute 100ms of work in parallel, giving a total of 200ms while only 100ms of real time passes.
  - Quota therefore scales with the number of CPUs: busy cores consume CPU time n times as fast as one core.
  - Example: one core needs 200ms of real time to use up a 200ms quota, but two cores need only **100ms**.

**Period trade-off:**

- **Shorter periods:** more frequent replenishment and smoother CPU availability, but more quota accounting and bookkeeping.
- **Longer periods:** longer throttling pauses once the quota is exhausted.

**Formula:**

```
quota = CPU limit × period
```

- The limit defines utilization **in units of one CPU core**. A limit of 0.5 means a full core working for half the time, **not a smaller core**. It will only execute for half of the real time elapsed, e.g. a 0.5 limit over a 100ms period gives 50ms of execution.
- The period plays two roles:
  1. It is a recurring schedule, independent of the CPU execution time.
  2. It acts as a **real-time accounting window**, tracking how much real time has elapsed. It is used in the formula to answer: "if the CPU runs this fraction of the time (relative to real time), how much CPU execution time is that?"
- A longer period favours tasks that need to run in larger chunks in one go. With a 0.5 limit:
  - **1s period → 500ms quota:** an 80ms task finishes before the quota needs replenishing.
  - **100ms period → 50ms quota:** the same 80ms task is throttled after 50ms and must wait for the next refill to finish.

### 3.5 Pending vs starvation

| | Pending | Starvation |
|---|---|---|
| **What** | A new pod's **request** is greater than what remains on the node (capacity minus existing bookings) | Real CPU **demand** is bigger than the CPU time actually available |
| **Symptom** | The pod is queued and not scheduled; it retries until a pod is deleted or another node is added | Every pod is `Running`, but very slow |
| **Checked by** | Scheduler (requests vs reported capacity) | Kernel (cgroup quota) |

### 3.6 The original dilemma

- Minikube's `--cpus 2` causes starvation not by restricting the pods to 2 cores, but to **2 CPUs' worth of execution time**. The kernel can choose to run threads on any of the 16 cores.
- There are 8 JVMs, each running multiple threads at startup. In the worst case, all 16 cores run threads at once and share the 200ms quota, so each core only gets 12.5ms (200 / 16) of execution before the whole container is paused for the remaining 87.5ms of the period.
- **Regardless**, the throttling pattern itself wasn't the cause of the slowness. The demand was simply too high for a 200ms-per-100ms supply.
- This is why the fault lies in **starvation, not pending**. We initially suspected the 2.7 CPU bookings wouldn't fit 2 CPUs, but that isn't what happened: 16 CPUs were reported to the scheduler, so every pod was scheduled and running, just very slowly.

---

## 4. AWS SAA / Networking Fundamentals

### 4.1 CIDR and AWS Organizations

- **CIDR** defines the IP address range available for the VPC and its subnets.
- A company can have multiple AWS accounts for managing the different services it offers, e.g. one for food, one for payments. Each has its own root user and resources.
- The **management account** is one of the AWS accounts. It is assigned a special organizational role: it enforces **SCPs** (Service Control Policies) and handles **consolidated billing**.
- The other accounts are **member accounts** under the **AWS Organization**.

> **Note:** SCPs restrict member accounts. They do not restrict the management account itself.

### 4.2 Web server (public subnet)

A web server in the public subnet acts as a **receptionist** for incoming requests:

- **Serves static files** (HTML, CSS) without involving the application server.
- **Forwards requests** that require business logic to the application server in the private subnet, using routing rules that match the URL against where it should go.
- **Can terminate TLS**, depending on which layer HTTPS terminates at:
  - At **Nginx** (the web server): Nginx handles the TLS handshake.
  - At an AWS **Application Load Balancer**: the ALB handles it, and forwards the decrypted request to the web server.

> **Correction:** The ALB normally sits **in front of** the web server (client → ALB → Nginx → app), so when TLS terminates at the ALB, the ALB forwards to the web server, not the other way around.

### 4.3 TLS handshake (after TCP is established)

1. **Client Hello:** the browser/client presents its TLS version and cryptographic options to the server.
2. **Server Hello + certificate:** the server (the TLS endpoint) selects cryptographic settings it supports and presents its **certificate**, an identity card ensuring the server serving the website is legitimate. A certificate contains:
   - The subject (domain name the certificate is for).
   - The site's **public key**.
   - A validity period.
   - The issuer.
   - A signature (the issuer's signature over the certificate's contents).

   **Chain validation:**
   1. The server sends the website's certificate along with an **intermediate certificate (IC)**. The IC belongs to the issuer of the website's certificate, which the root CA (anchor) has delegated the right to issue certificates.
   2. The browser uses the IC's public key to verify the signature on the site's certificate. If valid, it proves the certificate's contents haven't been altered and were signed by whoever holds the IC's private key. This doesn't yet prove that the IC itself is trustworthy.
   3. The browser then uses the **root certificate's** public key (already in the browser/OS trust store) to verify the signature on the IC. If that is valid, the IC can be trusted.

   > **Note:** The server also proves it owns the certificate by signing the handshake with its **private key** (the `CertificateVerify` message). Without this, anyone could replay a public certificate.

3. **Key establishment:** the client and server establish encryption keys, after which they exchange encrypted HTTP data.
   1. Key derivation starts with **Diffie-Hellman key exchange**. Both sides agree on two public numbers: `p`, a large prime, and `g`, a base for exponentiation.
      ```
      public value = g^x mod p
      ```
      Each side generates its own private value independently, calculates its public value with `x` set to that private value, and sends it across the network.
   2. Each side computes the **shared secret** by raising the other's public value to its own private value. Both get the same result:
      ```
      A = g^a mod p          B = g^b mod p
      S = B^a mod p = (g^b mod p)^a mod p = g^(ab) mod p
      S = A^b mod p = (g^a mod p)^b mod p = g^(ab) mod p
      ```
      This works because taking the remainder first and then raising to a power gives the same remainder as raising first and then taking the remainder.
   3. TLS 1.3 then uses **symmetric cryptography**. The shared secret is fed into a key-derivation function, from which both sides independently produce the same **client** and **server traffic keys**. The client encrypts with the client key and the server decrypts with that same key, and vice versa for the server key.

> **Note:** The order above matches TLS 1.2 conceptually. In **TLS 1.3**, the client sends its DH public value already in the Client Hello, so keys are derived immediately and the certificate is sent **encrypted**. TLS 1.3 also typically uses elliptic-curve DH (ECDHE) rather than plain `g^x mod p`, but the idea is the same.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Client Hello (TLS versions, cipher options, DH public value)
    S->>C: Server Hello (chosen settings, DH public value)
    Note over C,S: Both compute shared secret g^(ab) mod p,<br/>derive traffic keys
    S->>C: Certificate + intermediate certificate (encrypted)
    S->>C: CertificateVerify (signed with server private key)
    C->>C: Verify site cert with IC public key,<br/>verify IC with root public key
    C->>S: Finished
    Note over C,S: Encrypted HTTP using symmetric traffic keys
```

### 4.4 Private subnets, Security Groups and NACLs

- We segregate the application and database servers inside the private subnet so no outsiders can contact them directly, minimizing the attack surface.
- **Security groups** and **NACLs** (Network Access Control Lists) are the layers of security beneath that:
  - **Security group:** attached to the instance's ENI; **stateful** (return traffic is allowed automatically).
  - **NACL:** applied at the subnet level; **stateless** (inbound and outbound rules are evaluated separately).

### 4.5 VPC endpoints

**Gateway endpoint** (S3 and DynamoDB only)

- Adds one entry to the route table that directs the service's traffic through the endpoint.
- The destination is a **prefix list**, e.g. the S3 prefix list represents a collection of IP address ranges. If **outgoing** traffic's destination IP matches that range, the route table sends the packets to the endpoint (an identifier the VPC knows how to handle), instead of going through a NAT gateway and IGW.

**Interface endpoint** (AWS PrivateLink)

- Creates an **ENI** (Elastic Network Interface) with a private IP address in a subnet.
- The application uses the service's private DNS name, which resolves to that private IP. The request travels through AWS's private network to the supported service, without needing a NAT or IGW.
- An **ENI** is a virtual network card attached to a resource in the VPC. For example, the application server in the private subnet has an ENI with a private IP, security groups, a MAC address (the identifier of the network interface), etc.
- The interface endpoint sits in the private subnet alongside the application server and connects to the requested service via AWS's internally managed network infrastructure.

```mermaid
flowchart LR
    subgraph VPC
        App["App server<br/>(private subnet)"]
        RT[Route table]
        ENI["Interface endpoint ENI<br/>private IP"]
    end
    App --> RT
    RT -->|"destination matches S3 prefix list"| GW[Gateway endpoint] --> S3[(S3 / DynamoDB)]
    App -->|"private DNS resolves to ENI IP"| ENI -->|PrivateLink| SVC["Other AWS service<br/>(e.g. SSM, Secrets Manager)"]
```

### 4.6 IGW vs NAT gateway

Both translate between private and public addresses, but differently:

- **Internet Gateway (IGW):** translates between a resource's own **public IPv4 address** (assigned to the resource and managed by AWS) and its private IP, both ways. The public IP is never configured on the machine; its OS only knows its private IP.
- **NAT gateway:** translates a resource's private IP into the **NAT gateway's own** public IP, for **outbound-only** internet access. The NAT gateway itself sits in a public subnet and sends traffic out through the IGW.

### 4.7 SSH public-key authentication

1. The client connects to the destination server's public IP. First, the **server** proves its identity with its host key, and both sides establish an encrypted session.
2. The client claims it owns the private key matching a public key the server has stored (in `~/.ssh/authorized_keys`).
3. The client signs data unique to this session using the private key, creating a digital signature, and sends it to the server.
4. The server uses the stored public key to verify that the signature was made by the matching private key. If it matches, the server trusts your identity and opens the shell.

> **Correction:** In SSH-2, the server doesn't send a random piece of text to sign. The client signs the **session identifier** (derived from the key exchange), which serves the same purpose: it's unique per connection, so a signature can't be replayed.

### 4.8 Spread vs Partition placement groups

- **Spread:** places each instance on **different physical racks/hardware**, so if one fails, the others don't. Limited to 7 running instances per AZ per group.
- **Partition:** groups instances into partitions, and each partition has its **own set of racks**.
  - E.g. if each of 2 partitions has 3 servers, servers in the same partition may share a rack, but a server from one partition can't share a rack with a server from another.
  - The purpose is to prevent a rack failure from affecting servers in different partitions, which is the same idea as Spread. The difference is that **Partition is designed for workloads that need many instances organized into groups** (e.g. Kafka, HDFS, Cassandra).

### 4.9 SAN vs NAS

**Storage Area Network (SAN): block storage**

- A dedicated network giving servers access to shared storage. A database server, for example, connects to the shared storage system and uses it as if it were a locally attached disk.
- This is achieved through a storage networking standard such as **iSCSI**, which relays storage commands across an IP network to a remote **storage array** (a dedicated storage system with multiple SSDs/HDDs and network interfaces). The array's controller finds the requested data and returns it.
- The database receives the response as though it read the data from a local disk drive.

**Network Attached Storage (NAS): file storage**

- Also dedicated storage, but it provides **files** instead of raw storage blocks, arranged in a hierarchical folder structure like on a regular PC.
- **Access flow:**
  1. We access the shared folder using a path on our local device (a network path such as `\\fileserver\Engineer`). Windows resolves the server name to a network address.
  2. It connects to the file server using **SMB** (Server Message Block), the protocol commonly used for network file sharing on Windows.
  3. The NAS checks permissions. Opening `\\fileserver\Engineer` in File Explorer only requests the **directory listing** for it, not the files' contents.
  4. Only when you actually open a file does Windows ask the NAS to send that file's data across the network.
- Once the file bytes arrive on your PC, they're held in memory and maybe cached locally, or you can download a local copy.
- If the network drops while the file is open, content already loaded can still be displayed, but navigating to a part that needs uncached data may fail. E.g. for a 10-page PDF, the first request may have only fetched part of the file, so later pages may not have loaded yet.

### 4.10 IMDSv2 (Instance Metadata Service v2)

- **IMDS** is an API (at `169.254.169.254`) that an EC2 instance calls to ask about its own environment.
- To obtain temporary role credentials for AWS services:
  1. The server sends an HTTP **PUT** to `/latest/api/token`, requesting a **session token** and specifying its TTL in a header (`X-aws-ec2-metadata-token-ttl-seconds`).
  2. The server attaches that token in a header (`X-aws-ec2-metadata-token`) for all subsequent **GET** metadata requests.
  3. IMDS returns the temporary role credentials on `GET /latest/meta-data/iam/security-credentials/<role-name>` + session token. STS is not contacted directly by the instance; AWS handles the issuance behind the scenes.
- **Why PUT instead of GET (SSRF defence):**
  - SSRF (Server-Side Request Forgery) vulnerabilities usually only let an attacker trigger simple **GET** requests and rarely allow custom header injection. Requiring a PUT plus a custom header blocks basic SSRF attempts.
  - IMDSv2 also **rejects token requests containing `X-Forwarded-For`**, so requests relayed through a misconfigured reverse proxy fail.
  - The token response has an IP **hop limit** of 1 by default, so it can't travel beyond the instance (e.g. to another host).

> **Correction:** The original said reverse proxies and firewalls are configured to block inbound PUT. The protection actually comes from SSRF bugs typically being unable to send PUT/custom headers, plus IMDSv2 itself refusing proxied requests and limiting hops.

```mermaid
sequenceDiagram
    participant EC2 as App on EC2
    participant IMDS as IMDS (169.254.169.254)
    EC2->>IMDS: PUT /latest/api/token<br/>X-aws-ec2-metadata-token-ttl-seconds: 21600
    IMDS-->>EC2: session token
    EC2->>IMDS: GET /latest/meta-data/iam/security-credentials/role<br/>X-aws-ec2-metadata-token: token
    IMDS-->>EC2: temporary credentials (AccessKey, Secret, SessionToken)
```

### 4.11 AWS Systems Manager (SSM), SSM Agent, Session Manager plugin

- The **SSM Agent** on the Linux server first establishes an **outbound** connection to AWS Systems Manager. The manager can then send instructions back through that connection; data flows both ways over this channel, so no dedicated inbound connection (or open port 22) is needed.
- **Port forwarding flow:**
  1. When we start a port-forwarding session via the CLI, the **Session Manager plugin** opens a listening socket locally and relays traffic to Systems Manager.
  2. Systems Manager forwards it through the agent's established channel.
  3. The SSM Agent connects to the target port on the instance's own `localhost` (e.g. `127.0.0.1:8080`).
  4. Since we already defined the Docker port mapping, traffic arriving at host `127.0.0.1:8080` is forwarded to port 8080 inside the API container.
- **The response travels back the same way:**
  1. The API generates a response.
  2. Docker sends it through the port mapping to the connection opened by the SSM Agent.
  3. The agent relays it back to Systems Manager.
  4. AWS transports it through the session established with the local plugin.
  5. The plugin writes the response back into the browser's local TCP connection.

```mermaid
flowchart LR
    B["Browser<br/>localhost:8080"] <--> P["Session Manager plugin<br/>(local socket)"]
    P <--> SM[AWS Systems Manager]
    SM <-->|"outbound channel opened by agent"| A["SSM Agent<br/>(EC2)"]
    A <--> H["Host 127.0.0.1:8080"]
    H <-->|"Docker port mapping"| C["API container :8080"]
```

---

## 5. Statistics (SPC)

### 5.1 Sample variance: why divide by n − 1 (Bessel's correction)

- If we calculate variance from a sample of n readings and divide by n, it tends to **underestimate** the spread of the whole population.
- The reason: deviations above and below the **sample mean** add up to 0, because the mean was calculated from those same n readings. The sample mean sits closer to its own data than the true population mean does, so the squared deviations come out smaller.
- Dividing by n − 1 means losing one **degree of freedom** (how many values can vary independently once a constraint is imposed). E.g. for 3 numbers with a known mean, the 3rd number is fixed by the 1st and 2nd.
- On average, the sum of squared deviations from the sample mean is short by **exactly one population variance**: it equals (n − 1)σ² instead of nσ².
- **Example:** true population variance σ² = 10, n = 5.
  - Squared deviations about the **true** mean would sum to about 50 on average.
  - Squared deviations about the **sample** mean only sum to about **40** (= 4 × 10).
  - Dividing 40 by 5 gives 8 (biased low). Dividing by n − 1 = 4 gives **10** (correct).

> **Correction:** The original said estimating from a sample "underestimates the population **mean**"; it's the population **variance** that gets underestimated. The section title also should be *sample* variance, not *population* variance.

### 5.2 X̄ (mean) and R (range) charts

- **X̄ chart:** tracks changes in the process's **centre**. E.g. when a nozzle becomes worn, it might consistently deposit slightly more material, producing a subgroup mean larger than for a normal nozzle.
- **R chart:** tracks changes in the subgroup's **spread**, i.e. how widely the units produced within each subgroup vary around their mean.

---

## 6. .NET: DbContext and DbContextFactory

- **DbContext** is a base class offered by **Entity Framework Core** (an ORM for .NET, the bridge between C# code and a relational database). It represents an active session with the database and:
  - Manages transactions.
  - Translates LINQ queries into database operations, so we don't write SQL by hand.
  - Retrieves results and turns them back into C# objects (and tracks changes to them).
- **DbContextFactory** is the context creator. Whenever a service needs to work with the database, it creates a fresh `DbContext` for that operation.
- **Why:** a shared `DbContext` is **not thread-safe**. If two separate operations (one adding results, one querying) use the same context at the same time, they both touch the context's internal change-tracking state and interfere with each other. EF Core throws an `InvalidOperationException` when it detects this.
- This doesn't affect **database-level** concurrency. The database has its own mechanisms for handling simultaneous reads and writes.

---

## 7. Spring Annotations and Code Walkthrough

### 7.1 Startup

**ORM / ODM**

- **Hibernate** is the ORM used for SQL with Spring (it implements JPA).
- **Spring Data MongoDB** maps classes to documents, so it is an **ODM** (Object-Document Mapper).

**`@Component` vs `@Bean`**

- `@Component` declares a **bean** on classes **we** write. Spring calls their constructor itself and injects the parameters.
- `@Bean` is used inside a `@Configuration` class for classes that come from libraries/SDKs, or ones that need builder calls to set up (`.build()`).

**Component scanning**

1. During startup, Spring scans the package of the main class (`@SpringBootApplication`) and every sub-package under it. A package is the namespace that organizes classes (the folder), e.g. `com.capturetotext.app.ratelimit`, where `com.capturetotext.app` is the main package.
2. It looks for annotated classes in each file, and each `@Component` is constructed **once as a singleton** (the default scope).
3. The beans listed in a class's constructor parameters are built first and handed in (**constructor injection**).

**Constructors and fields**

- A constructor has the same name as the class and no return type. It runs when an instance is created, usually followed by `this.x = x`, so the instance keeps the constructor parameters and can use them in its methods later.
- Fields with initializers (declared before the constructor) are initialized when the object (here, the bean) is constructed.

> **Correction:** Instance fields belong to **each object**, not the class; only `static` fields belong to the class. Because a Spring bean is a singleton, there's only one instance, so its fields are effectively shared by everyone using that bean.

**`WebMvcConfigurer`**

- An interface whose methods are optional hooks for customizing **Spring MVC** (the part of Spring that routes HTTP requests to controller methods).
- `addInterceptors(InterceptorRegistry registry)` is a callback that Spring MVC's setup code calls **once at startup**:
  1. When creating the request-routing object (the `HandlerMapping`), it creates a registry and hands it to each configurer.
  2. Our configurer registers the interceptor into the registry.
  3. Spring copies everything registered onto the router, so the interceptor joins the request pipeline.

**`@ConfigurationProperties`**

- A way of reading a whole block of keys from `application.properties` into a typed object.
- For `RateLimitProperties`, it takes every property matching the prefix and binds each key to the record's declared fields.
- The matching is **relaxed**: it ignores case, dashes and underscores, so `max-requests`, `maxRequests`, `max_requests` and `MAX_REQUESTS` all bind to `maxRequests`.
- In our case, two records/sections are bound, one for `payment.*` and one for `api.*`. The bean is injected into the interceptor, which picks the matching limit at runtime based on the request (e.g. its path). *(Verify this against the interceptor code.)*

> **Note:** The properties class must be registered, via `@EnableConfigurationProperties(RateLimitProperties.class)` or `@ConfigurationPropertiesScan`.

### 7.2 Login (Keycloak, OAuth 2.0, OIDC, PKCE)

**Keycloak basics**

- A Keycloak **realm** is an isolated logical container. Users in a realm can only access the applications defined within it; they can't log in to applications in another realm, nor see the users in that realm.
- The test username and password come from the `realm.json` we wrote. Keycloak reads it, hashes the passwords and stores them inside the container where it lives.
- **OAuth 2.0** handles **authorization** (what the client may access).
- **OIDC** (OpenID Connect) is the layer on top that handles **authentication**: it hands out an **ID token** proving who the user is.

**PKCE (Proof Key for Code Exchange)**

PKCE prevents a stolen authorization code from being exchanged for tokens.

1. At every login attempt, the browser creates a one-time random secret (the `code_verifier`) and hashes it with SHA-256 (the `code_challenge`). It sends the **hash** with the login request to Keycloak.
2. The user logs in. Keycloak remembers the challenge and sends back a temporary **authorization code**.
3. The browser sends the code back together with the **original, unhashed** verifier.
4. Keycloak hashes the verifier and checks it matches the challenge it received earlier.
5. If it does, the client requesting the token is proven to be the same one that started the login, and Keycloak sends the **access token**.

```mermaid
sequenceDiagram
    participant B as Browser (keycloak-js)
    participant K as Keycloak
    B->>B: generate code_verifier,<br/>code_challenge = SHA256(verifier)
    B->>K: login request + code_challenge
    K->>K: user logs in, store challenge
    K-->>B: redirect back with authorization code
    B->>K: code + code_verifier
    K->>K: SHA256(verifier) == stored challenge?
    K-->>B: access token (+ ID token, refresh token)
```

These steps are packaged inside `keycloak-js`:

- `login()` builds the challenge and redirects to Keycloak.
- When the browser returns, `init()` detects the code in the URL, completes the exchange and stores the tokens.

**Access token (JWT)**

The access token is a **JWT**: a JSON object signed by Keycloak, which the browser attaches to every subsequent server request. Roughly:

```json
{
  "sub": "permanent UUID issued for the user",
  "iss": "the issuer, who signed it (Keycloak realm URL)",
  "aud": "the audience, who this token is meant for (the API)",
  "exp": "the expiry, by default 5 minutes after issue"
}
```

> **Correction:** `keycloak-js` keeps tokens **in memory** by default, not in `localStorage`.

**Server-side validation (`spring-boot-starter-oauth2-resource-server`)**

1. Every API request includes the token in the `Authorization: Bearer <token>` header.
2. Spring downloads Keycloak's list of public keys (the **JWKS** endpoint) and caches them.
3. For every request, Spring checks the token locally:
   1. It picks the matching public key using the token's `kid` header.
   2. It hashes the token's header and payload.
   3. It uses the public key to verify that the signature matches that hash.
   4. It checks `exp`, `iss` (and `aud`, if configured).
4. If valid, Spring stores the authenticated JWT in the **SecurityContext** for this request.
5. `@AuthenticationPrincipal Jwt jwt` in a controller injects that already-verified token, so the controller can read claims such as `jwt.getSubject()` (the user's `sub`) to know **which user** made the request.

> **Correction:** With RSA signatures, verification isn't "decrypting" the signature. It's a verify operation using the public key that confirms the signature was produced over that exact hash by the matching private key.

## 8. Stage 4 Deploy: Reverse Proxy and First Login

### 8.1 Why Stage 4

- Stage 1 has **no inbound SG rules**. `localhost:8080`/`8180` only work because the Session Manager tunnel maps **my PC's** ports to the server's.
- Once public, `localhost` in a visitor's browser means **their own laptop**, so every browser-facing URL must become the domain.
- It also needs **HTTPS**: Stripe only sends webhooks to HTTPS, Keycloak's `sslRequired: external` refuses plain HTTP off localhost, and the PKCE Web Crypto API (used by `keycloak-js`) only works on HTTPS or localhost.

### 8.2 Who opens what

A request to `https://example.com` passes three separate pieces:

1. **SG** (AWS firewall) opens 80/443. Without it, packets are dropped before reaching the server.
2. **Docker** publishes the Caddy container's `80:80`/`443:443`, so traffic on the server's ports goes to Caddy.
3. **Caddy** (reverse proxy) decrypts the HTTPS, reads the **Host header**, and makes a **new** plain-HTTP request to the right container.

> **Correction:** Caddy doesn't open ports and isn't a tunnel. A tunnel forwards raw bytes blindly; a proxy reads each request and decides where it goes, which is how one port 443 serves two sites.

```
Internet → IGW → EC2 (SG: 80, 443 only)
                  └─ caddy :80/:443   ← only published ports
                       ├─ example.com      → api:8080      (page + /api/**, incl. webhook)
                       └─ auth.example.com → keycloak:8080
                     worker, kafka, mongo, redis: no published port
```

```
example.com {
    reverse_proxy api:8080
}
auth.example.com {
    reverse_proxy keycloak:8080
}
```

- The Stripe webhook needs no special route. It's just a path on the API (`permitAll`, protected by Stripe's signature).
- **SAA comparison:** normally IGW → **ALB** (public subnet, ACM cert) → app servers (private subnet). The ALB *is* a managed reverse proxy. We skip the ALB (~$16/mo) and private subnet (needs NAT, ~$33/mo), so Caddy takes the ALB's place on the server itself. Stage 5 moves to the ALB shape.

### 8.3 First visit, step by step

1. **Page load:** `https://example.com` → DNS gives the Elastic IP → Caddy (`Host: example.com`) → `api:8080` serves the React files.
2. **`initAuth()`** runs before anything renders. `keycloak-js` builds the login URL from `VITE_KEYCLOAK_URL` (baked in at build time) and sets `window.location` → **redirect 1** (done by JS, not Caddy).
3. **Login page:** `auth.example.com` → same IP, same Caddy, but `Host: auth.example.com` → `keycloak:8080`.
4. **Alice logs in.** Keycloak replies 302 to `https://example.com/?code=...` → **redirect 2** (only if listed in the realm's `redirectUris`).
5. **Code → tokens:** `keycloak-js` fetches `auth.example.com/.../token` with the code + PKCE verifier. Cross-domain, so `https://example.com` must be in `webOrigins` (CORS).
6. **API calls** carry `Authorization: Bearer ...` → Caddy → API.
7. **API validates** the token, fetching keys **internally** from `http://keycloak:8080` (never via Caddy), and checks `iss` = `https://auth.example.com/realms/capture-to-text`.

```mermaid
sequenceDiagram
    participant B as Browser
    participant C as Caddy
    participant A as api:8080
    participant K as keycloak:8080
    B->>C: GET example.com
    C->>A: forward
    A-->>B: React files
    B->>C: redirect 1 → auth.example.com (keycloak-js)
    C->>K: forward
    K-->>B: login page → 302 example.com/?code (redirect 2)
    B->>C: POST auth.example.com/token (code + verifier)
    C->>K: forward
    K-->>B: access token
    B->>C: /api/... + Bearer token
    C->>A: forward
    A->>K: JWKS keys (internal, no Caddy)
```

### 8.4 Settings that must agree

All change from `localhost` together; one leftover breaks login at the step that uses it:

- `VITE_KEYCLOAK_URL` → `https://auth.example.com` (frontend build)
- `KC_HOSTNAME` → `https://auth.example.com`. Keycloak writes this into its own pages and the token's `iss`; left as localhost, the login form would post to the visitor's laptop.
- Realm `redirectUris` / `webOrigins` → `https://example.com`
- API `issuer-uri` → the new Keycloak URL (the internal JWK URL stays `http://keycloak:8080`)
- Stripe success/cancel URLs

> **Note:** Caddy talks plain HTTP to Keycloak, so Keycloak must trust Caddy's `X-Forwarded-*` headers (`KC_PROXY_HEADERS=xforwarded`) to know the original request was HTTPS.

> **Note:** Needs an **Elastic IP** (DNS points at a fixed IP; the public IP changes on every stop/start), and port **80 stays open** for Let's Encrypt's domain check.

---

## 9. DynamoDB vs Cassandra

### 9.1 Keys

| | Identifies the partition | Orders items within it | Querying by another attribute |
|---|---|---|---|
| **DynamoDB** | Partition key | Sort key | Secondary indexes (GSI) |
| **Cassandra** | Partition key | Clustering columns | Query-specific tables |

- Both use partitioning and ordering keys.
- **Partition key (PK):** the key to identify an item/entry with. Works like Kafka partitioning: the same hash lands in the same partition.
- **Sort key (SK):** differentiates items within the same partition, and also determines their order within it. That order is what enables range queries like `begins_with` / `between`.

| PK           | SK        | Status  | Total |
|--------------|-----------|---------|-------|
| CUSTOMER#001 | ORDER#001 | PAID    | 150   |
| CUSTOMER#001 | ORDER#002 | PENDING | 200   |

- Exact key matching eases retrieval:
  - **PK only** → all orders of that customer, with their attributes.
  - **PK + SK** → only that particular order.
- **GSI (Global Secondary Index):** a secondary key you can query by. E.g. to query by Status, make status the PK and order the SK. It's just another indexed access path to the same items.

> **Note:** GSIs only support eventually consistent reads, and have their own throughput/capacity.

### 9.2 Cassandra: clustering columns

- Cassandra uses a PK with **clustering columns**. Its CQL looks similar to Postgres on the surface:
  - it also has tables,
  - partitions within them via the PK,
  - sorting via the clustering columns.
- But: no joins, and no filtering on arbitrary columns without an index.

**Cassandra table: `orders_by_customer`** — Partition key / customer_id: `CUSTOMER#001`

| Order date | Order ID | Status  | Total |
|------------|----------|---------|-------|
| Oct 01     | 001      | PAID    | 150   |
| Oct 05     | 002      | PENDING | 200   |

> **Note:** Although Cassandra's storage is called *"wide-column"*, it is realistically still row-oriented, unlike columnar storage like Redshift.

### 9.3 Querying by another attribute

- Both can retrieve records by a range within a partition. What differs is their overall data model and query capabilities.
- E.g. retrieving orders with a particular status:
  - **Dynamo:** add a GSI.
  - **Cassandra (idiomatic):** create a new table with duplicated data, catered for that query specifically. Secondary indexes / materialized views exist, but have limitations.

**`orders_by_status`**
- PK: `status`
- Clustering columns: `order_date`, `order_id`

> ⚠️ Partitioning by `status` is a hot-partition risk in **both** DBs (low cardinality, e.g. everything `PENDING` lands in one partition). Usually mitigated by sharding the key (`PENDING#3`) or adding a time bucket.

### 9.4 Choosing between them

One is preferred over the other based on the requirements across infra, data modelling, querying, consistency and portability. **Consistency** here = how many replicas must acknowledge a write/read before it counts as successful, vs eventually consistent reads.

| Facet | Cassandra | DynamoDB |
|---|---|---|
| Cluster | Peer-to-peer distributed cluster | AWS-managed distributed service |
| Control | Finer control over nodes, replication and consistency | AWS-managed infrastructure and replication |
| Query pattern | CQL, PK/CK, query-specific tables | PK/SK and GSI |

- **Dynamo** suits an **e-commerce app** built on the AWS ecosystem: minimal database infra to manage, scalable, fits key-based lookups.
- **Cassandra** suits a **global IoT platform**: finer control over cluster topology, plus the facets above.

---

## 10. Memory Page

### 10.1 Pages and virtual addresses

- **Page:** a fixed-size, contiguous block of virtual memory (typically 4 KB on x64 Windows) that the OS manages as a unit.
  - If memory is a huge collection of numbered byte slots, a page is a managed chunk of those slots.
  - Its physical counterpart in RAM is a **page frame**.
- A pointer in code points to a **virtual address (VA)**, which isn't necessarily the actual physical address (PA) in RAM.
- Each process has its own virtual address space, so Windows keeps **per-process page tables**. The CPU's **MMU** (Memory Management Unit) uses them to translate VA → PA.

```mermaid
flowchart LR
    P["Pointer in code<br/>(virtual address)"] --> M[CPU's MMU]
    M -->|"looks up"| T["Process's page table<br/>(PTE)"]
    T -->|"resident"| F["Page frame in RAM<br/>(physical address)"]
    T -->|"not resident"| PF["Page fault (10.3)"]
```

### 10.2 Paging file, views and PTEs

- **Paging file:** a hidden system file on storage that Windows uses as an extension to RAM. It's the backing store for:
  - **Private committed memory:** memory belonging to one process only, e.g. its thread stacks and heaps. *Committed* = how Windows reserves memory: claims a VA range → guarantees a backing store for it.
  - **Pagefile-backed mappings.** (A mapping of an actual file is backed by that file instead.)
- **View:** maps a VA range into our process, through which our code can access the mapping. Windows doesn't necessarily have RAM allocated for every page in that range yet.
- **PTE (Page Table Entry):** one entry in the page table, holding:
  - a bit for whether the page is currently resident in RAM,
  - the frame number it maps to,
  - protection/permission bits,
  - accessed/dirty bits: whether the page was touched (accessed) or written to (dirty) recently.

### 10.3 Page faults

How physical pages get allocated in RAM:

1. CPU attempts to access some virtual address.
2. MMU discovers the required page isn't mapped to a resident physical page yet (PTE not valid).
3. CPU raises a **page fault** exception, handled by the Windows memory manager.
4. Windows takes a frame from its free/zeroed page lists (trimming working sets if none are free), fills it if needed (from the paging file/backing file, or zero-filled for a brand-new page), and updates the PTE to map the VA to that frame.
5. CPU re-executes the faulting instruction.

```mermaid
sequenceDiagram
    participant CPU
    participant MMU
    participant MM as Windows memory manager
    CPU->>MMU: access virtual address
    MMU-->>CPU: PTE not valid → page fault
    CPU->>MM: handle page fault
    MM->>MM: take a free/zeroed frame,<br/>fill it (paging file / file / zeros)
    MM->>MMU: update PTE → frame
    CPU->>MMU: re-execute the instruction
    MMU-->>CPU: VA → PA ok
```

> **Note:** Multiple virtual address ranges can translate onto the same physical page; the page table simply maps those addresses onto the same frame.

---

## 11. Protocol Layers

### 11.1 Request path

1. Client makes an HTTPS request (the actual request is still HTTP).
2. Browser establishes **TCP** with the server.
3. **TLS** encryption is set up over that TCP connection.
4. Browser sends the HTTP request within the established encrypted TLS channel (the raw request gets encrypted with TLS).
5. NLB/ALB/backend **terminates** the TLS, decrypting the record using the key derived during the handshake.
6. *(Optionally encrypt again for HTTPS to the backend.)*
7. Backend.

```mermaid
flowchart LR
    B[Browser] -->|"(1-2) TCP connection"| T["TLS endpoint<br/>(NLB / ALB / backend)"]
    B -.->|"(3-4) HTTP inside TLS"| T
    T -->|"(5) decrypts"| H[raw HTTP]
    H -->|"(6) optional re-encrypt"| BE["(7) Backend"]
```

> **Note:** L7, L4 and the backend can all terminate TLS, so the choice mainly lies in configuration needs.

### 11.2 OSI model

How you read the **OSI (Open Systems Interconnection)** model depends on whether you're the sender or the receiver. Traditionally:

| Layer | Name         | Example / Note |
|-------|--------------|----------------|
| L7    | Application  | HTTP. ALB is L7: it interprets application-layer HTTP info to make routing decisions |
| L6    | Presentation | Encryption, *"conceptually"* (TLS doesn't map cleanly, it sits somewhere between L4 and L7) |
| L5    | Session      | |
| L4    | Transport    | TCP, UDP. NLB is L4: it forwards using transport-layer info like IP, port, protocol |
| L3    | Network      | IP |
| L2    | Data Link    | Ethernet / Wi-Fi |
| L1    | Physical     | Wires |

> **Note:** The underlying networking stack is mainly responsible for the TCP/IP/TLS operations, distinct from NLB responsibilities (though NLB can do TLS termination, depending on configuration).

### 11.3 OSI vs real architecture

- OSI only describes how network protocols operate. It **does not translate** directly into how the actual architecture looks.
- E.g. OSI posits that a sender creating an HTTP request is at L7, but this sequential ladder doesn't really hold once real architecture is involved.

**NLB → ALB example**

- NLB operates at L4: it forwards TCP/UDP/TLS traffic without inspecting it (HTTP included).
- It can optionally sit in front of an ALB (e.g. for static IPs or PrivateLink).
- With a TCP listener, the NLB doesn't terminate TCP; it forwards at the connection level. So:
  1. The browser's TCP connection effectively ends at the **ALB**.
  2. The ALB is also the TLS endpoint the browser does the handshake with.
  3. The ALB terminates TLS, so it can inspect the raw HTTP request and route it to the backend by its listener rules.

```mermaid
flowchart LR
    B[Browser] -->|"TCP + TLS, passed through"| N["NLB (L4)<br/>no termination"]
    N --> A["ALB (L7)<br/>TCP + TLS end here"]
    A -->|"new connection,<br/>routed by listener rules"| BE[Backend]
```

**On the receiving backend**

- Data travels L1 → L7, completely independent of whether there's an NLB, ALB, or neither.
- This is **decapsulation** (encapsulation is L7 → L1): each layer strips its own header and rebuilds what the sender sent. E.g.:
  1. The backend's own L4 transport layer (NOT the NLB) processes the TCP header from the ALB's connection, since the ALB is a proxy that opens a separate connection to the backend.
  2. If HTTPS is used, the backend's TLS implementation decrypts.
  3. Only then can the application code process the HTTP request.

> **Summary:** OSI is merely a description of what each layer consists of, not a definite ladder a network architecture must follow.

---

## 12. DNS

### 12.1 Zones and resolution

- **DNS zone:** an administrative container holding the DNS records for a particular domain; the domain/subdomain names and their records are grouped together. Route 53 calls it a *hosted zone*.
- **Zone apex:** the top-level name of a zone, which is just the domain name itself (e.g. `kedaipay.my`).
- Once you purchase a domain like `kedaipay.my`, you configure subdomains in your DNS provider. In Route 53, a record name and type is attached to the domain.

When a user tries `pay.kedaipay.my`:

1. The resolver asks the **root** servers, which point to the `.my` **TLD** servers.
2. The `.my` TLD servers reply with an **NS delegation** to Route 53's name servers.
3. Route 53 returns the `A` (IPv4) record. It's an **Alias** record, since an ALB has no fixed IP.
4. The browser connects to the ALB with that address.

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as Resolver
    participant Root as Root servers
    participant TLD as .my TLD servers
    participant R53 as Route 53 name servers
    B->>R: pay.kedaipay.my?
    R->>Root: pay.kedaipay.my?
    Root-->>R: ask .my TLD
    R->>TLD: pay.kedaipay.my?
    TLD-->>R: NS → Route 53
    R->>R53: pay.kedaipay.my?
    R53-->>R: A (Alias) → ALB's IPs
    R-->>B: IP
    B->>B: connect to the ALB
```

### 12.2 SOA record

**SOA (Start of Authority):** a record holding the administrative metadata and sync info about a zone. A simplified one:

| Field | Meaning |
|---|---|
| **Primary name server** | The zone's primary authoritative name server (in Route 53, one of its assigned `awsdns` servers). Resolvers find the authoritative servers via the zone's NS records. |
| **Responsible party** | Who is responsible for the zone. |
| **Serial number** | Zone version; any change increments it. A secondary DNS server uses it to decide whether to resync its copy. *(Route 53 doesn't use zone transfers, so I believe it doesn't auto-increment this.)* |
| **Refresh** | How long a secondary waits before checking whether the primary changed. |
| **Retry** | How long a secondary waits before retrying after a failed refresh. |
| **Expire** | How long a secondary keeps serving the zone without reaching the primary, before it stops answering for it. |
| **Minimum** | How long a resolver may cache a negative result (e.g. a non-existent subdomain), so the same missing name isn't queried repeatedly. |

---

## 13. Atlas Terraform Specification

### 13.1 Cluster layout

```hcl
replication_specs = [
  {
    region_configs = [
      {
        electable_specs = { instance_size = "M0" }
        provider_name         = "TENANT"
        backing_provider_name = "AWS"
        region_name           = "AP_SOUTHEAST_1"
        priority              = 7
      }
    ]
  }
]
```

- **Replication specs:** defined per shard (sharding = the database is split into smaller portions). One spec entry describes how one shard is deployed.
- **Electable specs:** the electable nodes in that region for a given shard. Electable = can vote and become primary, vs read-only/analytics nodes.
  - **M0:** shared tier, fixed 3-node replica set (no `node_count` to set).
  - **Dedicated tiers:** `node_count` = 3, 5 or 7.
- **Priority:** how much *"this"* region is preferred for hosting the primary node (1–7, 7 highest). With a single region it must be 7, as there's no other region to compare to.

### 13.2 Database user and password

- **`auth_database_name`:** the DB Mongo uses for storing and verifying user logins.
  1. On apply, Atlas creates the user defined in the resource block and stores it in the cluster's `admin` DB.
  2. The cluster then uses that credential to verify every subsequent connection.
- On the first `terraform apply`:
  1. Terraform generates the password.
  2. The SSM parameter creates/stores the connection string containing username + password.
  3. The boot script later reads it and injects it into the env file the container uses.

```mermaid
flowchart LR
    PW["ephemeral random_password<br/>(memory only)"] -->|password_wo| U["Atlas DB user<br/>(admin DB)"]
    PW -->|value_wo| S["SSM SecureString<br/>connection string"]
    S -->|"read at boot"| E[env file]
    E --> C[api / worker containers]
```

> **Correction:** The earlier warning here ("`random_password` is not ephemeral, it's stored in plaintext in state") doesn't apply to this repo. `database.tf` uses the **ephemeral** form plus write-only arguments, so the password never lands in `terraform.tfstate`; the SSM parameter is the only place it survives. A plain `resource "random_password"` would be stored in state.
> ```hcl
> ephemeral "random_password" "db" { ... }
> password_wo = ephemeral.random_password.db.result
> ```

### 13.3 Connection string, SRV and the driver

**SRV**

- **Connection string:** the address + instructions an application uses to connect to a DB cluster.
- **SRV (Service Record):** a DNS record that helps MongoDB's driver look up the database servers it can connect to.
  - If Atlas changes the underlying servers/addresses, it updates the SRV records along with the change, and the driver discovers the servers through a DNS lookup itself. Nobody maintains the address list manually.
  - The `mongodb+srv` scheme in the connection string is what defines this.
  - The driver also reads a TXT record for options like `authSource` / `replicaSet`.
- The driver enables TLS by default for `+srv` connections because the `mongodb+srv` scheme specifies it, not because of the `+` sign itself.

**`${...}` and `replace()`**

```hcl
value_wo = "${replace(
  mongodbatlas_advanced_cluster.main.connection_strings.standard_srv,
  "mongodb+srv://",
  "mongodb+srv://${mongodbatlas_database_user.app.username}:${ephemeral.random_password.db.result}@"
)}/capturetotext?retryWrites=true&w=majority"
```

- **`${...}`** in Terraform = *process this expression and paste the result here*.
- `replace()` swaps the `mongodb+srv://` part of Atlas's connection string with one that has username + password, then appends the DB name + write properties:
  - **`retryWrites=true`:** retry a write once if the primary changes midway.
  - **`w=majority`:** a write only counts as successful once the majority of nodes have it (e.g. 2/3).

> **Note:** The password must be URL-encoded if it contains special characters (that's why `special = false` here).

**Driver vs client**

- **Driver:** the library that knows how to communicate with Mongo. Here, the MongoDB Java Driver, brought in by the pom's Maven dependency.
- **Client** (`MongoClient`, part of the driver's API): the object the application uses to communicate with Mongo.
- **Spring Boot** (not the driver) reads the MongoDB URI and builds the client with it. Locally that's `spring.data.mongodb.uri` in `application.properties`; on the server the env var `SPRING_DATA_MONGODB_URI` overrides it.

### 13.4 SSM and the `aws/ssm` KMS key

- **`aws/ssm`:** a KMS key every AWS account gets, which AWS manages for SSM.
  - Anyone in the account is allowed to use it, but only through the SSM service.
  - No additional decrypt policy is needed: KMS decryption is already part of the key policy.
- The connection string is stored encrypted by KMS. Retrieving it decrypted (`--with-decryption`):
  1. SSM checks the IAM policy for the `ssm:GetParameter` action, and whether this parameter is allowed under it.
  2. If yes, SSM tells KMS to decrypt.
  3. SSM returns the connection string as a plain string.

```mermaid
sequenceDiagram
    participant EC2 as Boot script (instance role)
    participant SSM
    participant KMS as KMS (aws/ssm key)
    EC2->>SSM: GetParameter --with-decryption
    SSM->>SSM: IAM allows ssm:GetParameter<br/>on this parameter?
    SSM->>KMS: decrypt
    KMS-->>SSM: plaintext
    SSM-->>EC2: JSON with Parameter.Value
```

### 13.5 Boot script: `templatefile()` and Bash

- **`templatefile()`:** `user_data` in `server.tf` passes a map of names the template script can use; each `${}` is substituted with the value defined on the right. *(Bash's own `${VAR}` must be escaped as `$${VAR}` in the template.)*
- **`$(...)`** in Bash = *run the command within and use whatever it prints*. In stage 3:

```bash
echo "SPRING_DATA_MONGODB_URI=$mongo_uri" > /opt/mongo.env
```

1. `aws ssm get-parameter` does the SSM request, signed with the instance role's temporary credentials.
2. SSM replies with the decrypted string inside JSON.
3. `--query Parameter.Value` picks out just the `Value` field; `--output text` prints it without quotes.
4. `echo` prints the line, and `>` redirects it into `/opt/mongo.env`.
5. `compose.server` declares that file, and Compose injects it into the `api` and `worker` containers.

> **Note:** Stage 4 replaced this with `/opt/refresh-secrets.sh`, which writes all three secrets into `/opt/secrets.env` (section 17.6).

### 13.6 Bash flags

| Flag | Meaning |
|---|---|
| **`-e`** | Exits on error: stops the script when a command fails. |
| **`-u`** | Unset var: reports an unbound variable rather than substituting an empty string. |
| **`-x`** | Prints commands as the script executes them. Stage 3 turned it off with `set +x` so the password wasn't logged. |
| **`-o pipefail`** | Detects pipeline failure. `\|` passes one command's output as the next one's input; without this flag, Bash uses the exit status of the **last** command only, so `fails \| succeeds` counts as success. With it, any failing command makes the pipeline fail. |

> **Note:** `refresh-secrets.sh` never turns `-x` on. It runs as a separate program, so the boot script's `-x` doesn't carry over to it.

### 13.7 umask

- Controls which permissions are **removed** from newly created files/directories.
- Permission digits: r = 4, w = 2, x = 1, for owner / group / others. The default base for files is usually `rw-rw-rw-` (666).
- `umask 077` does `666 & ~077`, each digit worked as binary:

```
  110 110 110
& 111 000 000   (~077)
= 110 000 000   = 600
```

- Result: only the owner (root) keeps read + write; group and others get nothing.

---

## 14. Spring Proxies, AOP and Lazy Loading

### 14.1 Dynamic proxies

- **Proxy:** an intermediary object that sits between the caller and the real object, e.g. a controller calling a service.
- It intercepts the method call so extra logic runs before/after it, then forwards to the real object. E.g. logging, transaction management.
- Spring generates proxies **programmatically at runtime**, so we don't manually write their classes.

```mermaid
flowchart LR
    C[Controller] -->|"calls service.pay()"| P["Proxy<br/>(made by Spring)"]
    P -->|"before: extra logic"| S[Real service]
    S -->|"after: extra logic"| P
    P --> C
```

> **Note:** A call from one method to another **inside the same class** goes through `this`, not the proxy, so the extra logic (e.g. `@Transactional`) doesn't run for it.

### 14.2 AOP (Aspect-Oriented Programming)

- A programming approach that separates **cross-cutting concerns** (logic shared across many parts of the app, e.g. logging, auth) from the main business logic.
- **`@Aspect`** tells Spring this class contains cross-cutting logic.
- **`@Before` / `@After`** mark methods that run before/after the intercepted call.
- Spring uses dynamic proxies to implement AOP. E.g. `@Transactional`: the begin and commit/rollback are the extra logic the proxy runs around the business logic.

```mermaid
sequenceDiagram
    participant C as Caller
    participant P as Proxy
    participant S as Service (business logic)
    C->>P: placeOrder()
    P->>P: begin transaction
    P->>S: placeOrder()
    S-->>P: return / throw
    P->>P: commit (or rollback on exception)
    P-->>C: result
```

### 14.3 Lazy loading

- A data retrieval strategy that delays loading related data until it's explicitly requested.
- E.g. a record with `id`, `user`, `orders[]`:
  1. Before `orders[]` is needed, Hibernate (the ORM Spring uses for SQL) puts a **placeholder proxy** there; its data isn't initialized yet.
  2. When the code accesses it, the placeholder intercepts the access call.
  3. Only then does it retrieve the data from the database.

> **Note:** If the placeholder is first touched after the session/transaction has closed, there's no connection left to load from, and Hibernate throws `LazyInitializationException`.

---

## 15. Hibernate vs EF Core

### 15.1 JPA, annotations and who reads them

- **JPA (Jakarta Persistence API):** the standardized specification/blueprint. It provides the dictionary of `@`s and interfaces, like `EntityManager` (≈ EF Core's `DbContext`).
- **Annotation:** a shorthand that Java Reflection reads at boot as a **metadata flag**, meaning some behaviour should apply to the code that follows it. JPA only defines them; the underlying engine picks them up and acts on them.
- **Hibernate:** the engine. Seeing `@Entity`, it knows to map that class to a database table.
- **JPQL (Jakarta Persistence Query Language):** JPA's query language, written against classes and fields, not tables.
- **Spring Data JPA:** the wrapper on top of Hibernate. Adds further abstraction and convenience methods (repositories) while Hibernate does the heavy lifting.

```mermaid
flowchart LR
    Code[Our code] --> SDJ["Spring Data JPA<br/>(repositories)"]
    SDJ --> JPA["JPA interfaces<br/>(EntityManager, @Entity...)"]
    JPA --> H["Hibernate<br/>(the engine)"]
    H --> DB[(SQL database)]
```

> **Correction:** `@PostMapping` isn't read by Hibernate; **Spring MVC** reads it and maps HTTP POST to that method. Same idea (an engine reading a flag), different engine.

### 15.2 Relationship annotations

- **`@OneToMany(mappedBy = "...", fetch = FetchType.LAZY/EAGER)`:** above the collection field on the parent side.
- **`@ManyToOne` + `@JoinColumn(name = "FK")`:** above the field on the child side that references the parent (the field's type + name, not the class).
- E.g. `TrackedDocument`'s `history` is a list joined from the `AuditEntry` table by `TrackedDocumentId`:

```java
@Entity
class TrackedDocument {
    @OneToMany(mappedBy = "document", fetch = FetchType.LAZY)
    List<AuditEntry> history;
}

@Entity
class AuditEntry {
    @ManyToOne
    @JoinColumn(name = "tracked_document_id")   // the FK column
    TrackedDocument document;
}
```

> **Correction:** `mappedBy` doesn't name the owner table/class; it names the **field on the other side** (`document`). The owner of the relationship is the side holding the FK (`@ManyToOne` / `@JoinColumn`). The `mappedBy` side is the inverse, read-only side.

> **Note:** Defaults: `@OneToMany` is LAZY, `@ManyToOne` is EAGER.

### 15.3 Example JPQL

```java
entityManager.createQuery("""
            SELECT d
            FROM TrackedDocument d
              LEFT JOIN FETCH d.history
            WHERE d.id = :id
            """, TrackedDocument.class)
        .setParameter("id", id)
        .getResultList()   // results as a list
        .stream()          // Java stream, to chain operations like LINQ / JS, e.g. filter().toList()
        .findFirst()
        .orElse(null);
```

- `LEFT JOIN FETCH` loads `history` in the same query, so it isn't lazy-loaded later.
- Since it's retrieving the single matching entity or null anyway, `.getSingleResultOrNull()` can replace the last four calls (Hibernate 6 / JPA 3.2).

### 15.4 Change tracking

| | EF Core | Hibernate |
|---|---|---|
| Tracks loaded entities | Yes | Yes |
| Explicit update/merge needed | No | No |
| Persisting the changes | Explicit `SaveChanges()` | Automatic **flush** |

> **Correction:** Hibernate doesn't flush the moment a managed entity changes. It compares entities with their loaded state (dirty checking) and flushes at **transaction commit**, or before a query that needs the fresh data.

### 15.5 Streams vs LINQ

- **Java streams** operate on objects **in memory**, so you often need JPQL to fetch the objects first, then act on them.
- **LINQ** on EF Core's `DbSet` (an `IQueryable`) can interpret the expression directly and translate it into SQL.

> **Note:** LINQ on an in-memory `List` behaves like a stream; only `IQueryable` gets translated to SQL.

---

## 16. EF Core: MailDbContext

### 16.1 The pieces

- **`DbContext`:** EF Core's database session / unit of work. Manages entity tracking, queries, inserts, updates and deletes.
- **`DbContextOptions`:** supplies configuration such as the database provider and connection string.
- **`DbSet<T>`:** an entity set you query and manipulate through the context. Exposing one as a property also lets EF Core **discover** `T` as an entity type by convention.
- **`Set<T>()`:** retrieves the corresponding `DbSet`; it does **not** register the entity.

### 16.2 Entity discovery

EF Core finds entity types three ways:

1. `DbSet<T>` properties on the context.
2. Navigation properties from already-discovered entities.
3. Explicit configuration with `model.Entity<T>()`.

### 16.3 `OnModelCreating`

- **`OnModelCreating(ModelBuilder model)`:** configures how C# entity types and their properties map to the database schema.
- **`model.Entity<T>()`:** accesses/configures an entity's metadata. Lambda parameter types are inferred from the API's method signatures.

```csharp
doc.OwnsOne(d => d.Source, s =>
{
    s.HasIndex(x => new { x.Owner, x.MessageId, x.AttachmentName }).IsUnique();
    s.HasIndex(x => new { x.Owner, x.ReceivedAtUtc });
});

doc.OwnsOne(d => d.Extracted, e => e.Property(x => x.Type).HasConversion<string>());
doc.OwnsOne(d => d.Decision, d => d.Property(x => x.Status).HasConversion<string>());

doc.HasMany(d => d.History).WithOne().HasForeignKey(a => a.TrackedDocumentId);
```

| Call | What it configures | Here |
|---|---|---|
| **`OwnsOne()`** | An **owned** type: a component whose lifecycle is tied to its owner. By default its properties become columns in the owner's table, not a separate table. | `Source.Owner` → column `Source_Owner` |
| **`HasIndex()`** | A database index to speed up queries. **Composite** = several columns together. **`.IsUnique()`** also blocks duplicate combinations. | Unique on owner + message + attachment; lookup by owner + date |
| **`HasConversion<string>()`** | Stores a property (e.g. an enum) as a string instead of its default number. | `Type`, `Status` |
| **`HasMany().WithOne().HasForeignKey()`** | A one-to-many relationship (below). | `History` ← `AuditEntry.TrackedDocumentId` |

**One-to-many, piece by piece**

- **`HasMany()`:** the collection navigation property on the principal entity (`History`).
- **`WithOne()`:** each dependent entity relates to one principal.
- **`HasForeignKey()`:** the FK property on the dependent (`TrackedDocumentId`).
- With no principal key configured, the FK references the principal's **primary key** by default.

### 16.4 Navigation properties

- **CLR navigation properties:** ordinary C# properties that represent relationships between entity objects.
  - **Collection navigation** (`History`) → one-to-many.
  - **Reference navigation** → many-to-one.
- An **inverse** navigation property is optional when the relationship is already configured through the FK. E.g. `AuditEntry` has no property pointing back to `TrackedDocument`, and EF Core still knows the relationship.

---

## 17. Stage 4 Terraform: Reverse Proxy and the Boot Script

### 17.1 `locals` vs `variable`

- **`locals`:** the declaration block for internally reusable values. Read them as `local.<name>` (singular).
- **`variable`:** declares **input** variables, which can have a default and a type, and can be overridden from outside.

```hcl
locals {
  site      = "${replace(aws_eip.server.public_ip, ".", "-")}.sslip.io"
  app_host  = "app.${local.site}"
  auth_host = "auth.${local.site}"
}
```

### 17.2 No file boundary, and where the EIP lives

- Terraform has no file boundary: every `.tf` in the folder is merged into a single config before anything runs. File names only help humans.
- So the EIP sitting in `database.tf` is history (stage 3 made it for Atlas's access list), not a rule. It could move to `server.tf` with nothing else changing.
- The EIP is its own resource block, outside the server, for two reasons:
  - **Lifetime:** if it were declared within the instance block, the IP would be gone when AWS inevitably destroys and rebuilds the server.
  - **Order:** the server's `user_data` needs the IP, so the IP must exist before the server. A setting inside the server couldn't exist first (`Error: Cycle`).

**Creation order** (Terraform builds in the order references require, not top to bottom):

1. `aws_eip.server` first: it has no dependencies to fulfil.
2. `aws_instance.server` second: its `user_data` (app/auth host) needs the EIP. The instance `id` gets populated once it's created.
3. `aws_eip_association.server` last: it needs both the instance id and the EIP id.

```mermaid
flowchart LR
    E["aws_eip.server<br/>IP 13.229.10.20"] -->|"user_data needs the IP"| I["aws_instance.server<br/>id i-0abc..."]
    E --> A[aws_eip_association.server]
    I --> A
```

### 17.3 Ports, TCP and the certificate

- Caddy has two ports for ingress: **80 for HTTP**, **443 for HTTPS**. Both receive; replies go back down the same connection, so sending needs no open port.
- `web.tf` defines an SG ingress rule for each, under the **TCP** protocol:
  - **TCP** = the pipeline that delivers bytes.
  - **HTTP/HTTPS** = the bytes transported within it.
- Caddy uses HTTP (port 80) for the Let's Encrypt **challenge** to get a signed certificate, because without one it can't do HTTPS at all.
- The point: what Caddy serves on 443 can be trusted by an outside requester. The browser verifies the claim through the CA chain during the TLS handshake. The certificate proves the **name**, not the IP.

```mermaid
sequenceDiagram
    participant C as Caddy
    participant LE as Let's Encrypt
    C->>LE: sign a cert for app.13-229-10-20.sslip.io
    LE-->>C: serve this token over http
    LE->>C: GET :80/.well-known/acme-challenge/...
    C-->>LE: token
    LE-->>C: signed certificate (90 days)
    Note over C: now serves HTTPS on 443
```

### 17.4 The Caddyfile: from `.tftpl` to the container

```yaml
volumes:
  - /opt/Caddyfile:/etc/caddy/Caddyfile:ro
```

- Left side = file on the server; right side = where the container sees it.
- **`/opt`:** a standard Linux folder for add-ons.
- **`/etc/caddy/Caddyfile`:** just a settings file; where the Caddy image looks for its settings at container boot.
- **`ro`:** read-only.

```mermaid
flowchart LR
    T["Caddyfile.tftpl<br/>(your PC)"] -->|"templatefile() fills the names"| U["user_data text<br/>(${caddyfile} replaced)"]
    U -->|"first boot: cat > /opt/Caddyfile"| F["/opt/Caddyfile<br/>(server)"]
    F -->|"mount, read on every<br/>container start"| C["/etc/caddy/Caddyfile<br/>(Caddy container)"]
```

- Written **once** at first boot; read by Caddy on **every** container start.

### 17.5 `echo`, `cat >` and here-docs

- **`>`:** redirects any command's output into a file. So `echo "x" > file` also writes a file (stage 3 did exactly that).
- **`echo`** suits one line. **`cat`** is preferred for multi-line files, as the text is written as it is, without wrapping it in quotes.
- **Here-doc marker** `<<`, paired with a **delimiter** word like `EOF` (a custom boundary word marking the end): *gather the multi-line text written below* and feed it to the command as input.
- **`cat`** copies its input to its output; with `>` that output goes into the file.
- The order of `<<` and `>` doesn't matter:

```bash
cat <<'EOF' > file.txt
cat > file.txt <<'EOF'
```

In `user_data.sh.tftpl` (after Terraform has replaced `${caddyfile}` with the whole filled-in Caddyfile):

```bash
cat > /opt/Caddyfile <<'CADDY'
${caddyfile}
CADDY
```

> **Correction:** The here-doc block isn't ignored by the shell and isn't a comment. It's fed to `cat` as input, and `cat` writes it into the file. (It only acts like a comment when fed to `:`, a command that does nothing.)

### 17.6 `refresh-secrets.sh`: `$1`, `chmod` and who runs it

```bash
param() {
  aws ssm get-parameter --region ${region} --name "$1" --with-decryption \
    --query Parameter.Value --output text
}

mongo_uri=$(param ${mongo_uri_param})
```

- **`$1`:** the first argument given to the function, i.e. the first word after `param` in the call.
- Each secret is fetched with the shape `$(param ${.._param})`:
  1. Terraform fills `${mongo_uri_param}` first, so the server sees `param /capture-to-text/mongo-uri`.
  2. That name is the argument `$1` holds.
  3. `aws` prints the secret; `$(...)` stores it in `mongo_uri`.
  4. All three are written into `/opt/secrets.env` via `cat >` with an unquoted `EOF` here-doc (so `$mongo_uri` etc. get filled in).

| Call | `$1` (input) | Stored (output) |
|---|---|---|
| `param /capture-to-text/mongo-uri` | Mongo name | `mongodb+srv://...` |
| `param /capture-to-text/stripe-secret-key` | Stripe key name | `sk_test_...` |
| `param /capture-to-text/stripe-webhook-secret` | Webhook name | `whsec_...` |

```bash
chmod 700 /opt/refresh-secrets.sh
/opt/refresh-secrets.sh
```

- **`chmod`:** changes a file/directory's access permissions in Unix/Linux. `700` = owner (root) read + write + run; nobody else anything. Without it, the next line fails with `Permission denied`.
- **The path on the line beneath** runs the script: in Bash, writing a file's path runs the file (no `bash` command in front needed).
- **Who runs it:**
  1. The boot script, **once**, at first boot.
  2. **You**, manually, after changing a secret in SSM: `sudo /opt/refresh-secrets.sh` (`sudo` because only root may run it).
  3. On stop/start, **nobody**: containers come back via `restart: unless-stopped` with the existing `secrets.env`.

### 17.7 The quotes around the delimiter

- The single quotes around the delimiter decide whether Bash fills in the `$` signs while **writing** the file at boot:
  - **Unquoted** (`<<SCRIPT`): Bash fills in `$var` and runs `$(command)` inside the text.
  - **Quoted** (`<<'SCRIPT'`): Bash passes the text through as plain text.

```bash
name=alice

cat <<EOF
hi $name
EOF
# prints: hi alice

cat <<'EOF'
hi $name
EOF
# prints: hi $name
```

- Without the quotes, `set -u` makes the boot script hit an "unbound variable" error at `$1` and stop.

> **Correction:** Bash doesn't fill in the `${..}` names; Terraform already replaced those on your PC. What's left for Bash at boot is its own `$1`, `$mongo_uri` and `$(param ...)`. And it's *with* the quotes (not without) that Bash passes them as plain text.

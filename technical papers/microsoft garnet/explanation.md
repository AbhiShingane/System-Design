# Garnet: A Next-Generation Cache-Store --- Research Paper Analysis

> An architectural deep dive into Microsoft's Garnet cache-store, covering concurrency, storage, durability, networking and distributed scalability.

**Paper:** Badrish Chandramouli et al., *Garnet: A Next-Generation Cache-Store for Accelerating Applications and Services*, PVLDB 19(2), 224--237, 2025. [DOI](https://doi.org/10.14778/3773749.3773760) \| [Source code](https://github.com/microsoft/garnet)

This is an independent explanation of the paper. Diagrams, pseudocode and application scenarios are simplified illustrations, not original figures or production implementation code. Benchmark numbers are reported by the authors and have not been independently reproduced.

## 1. What is the paper trying to achieve?

Garnet is a Redis-protocol-compatible cache-store that rethinks the entire server architecture to exploit modern multicore CPUs, memory, disks and networks. The objective is to provide high throughput, low tail latency, larger-than-memory storage, rich data types, transactions and configurable durability in one system. The authors report up to approximately 100× higher throughput and 4× lower high-percentile latency in their experiments. These are workload-specific results.

## 2. Why do we need Garnet when Redis already exists?

Imagine an e-commerce application with millions of users. Initially, application servers query a primary database for products, inventory and shopping carts. As traffic grows, a cache reduces database load and response latency. Over time, the cache also stores application state such as rate limits, job queues, sessions and leaderboards. Losing that state may be unacceptable.

``` mermaid
flowchart TD
    U[Users] --> A[Application servers]
    A --> C[Cache-store: Redis or Garnet]
    C -->|Cache miss in cache-aside workflow| DB[(Primary database)]
```

The paper identifies four requirements (Section 1.1):

  -----------------------------------------------------------------------------------------------------------------
  Requirement                               Meaning
  ----------------------------------------- -----------------------------------------------------------------------
  Larger-than-memory but memory-optimized   Support data exceeding RAM while optimizing the in-memory working set

  Bare-metal performance                    Exploit available CPU, memory, disk and network capacity

  Complex types and operations              Support strings, lists, sets, sorted sets, hashes and rich commands

  Tunable durability                        Choose between ephemeral caching and durable storage
  -----------------------------------------------------------------------------------------------------------------

## 3. Architectural limitations of existing cache-stores

### Redis: single execution thread

Redis can handle multiple clients concurrently and use additional threads for certain tasks, but the main command execution model considered in the paper is predominantly single-threaded. A 32-core server therefore cannot automatically use all 32 cores for command execution in one instance. The benefit is simple concurrency control; the limitation is vertical scalability.

### KeyDB: shared storage with locking

Multiple threads can execute commands, but coarse-grained synchronization can serialize access and create contention. Adding threads does not necessarily increase throughput if they compete for the same lock.

### Dragonfly: shared-nothing shards

Workers own separate portions of the key space. This reduces shared-memory contention, but routing requests to workers, splitting batches, collecting responses in order and handling skewed traffic introduce costs.

``` mermaid
flowchart TB
    subgraph Redis
        R1[Clients] --> R2[Single execution thread] --> R3[(Store)]
    end
    subgraph KeyDB
        K1[Thread 1] --> KL[Shared lock]
        K2[Thread 2] --> KL --> KS[(Store)]
    end
    subgraph Dragonfly
        D[Router] --> D1[Worker 1] --> DS1[(Shard 1)]
        D --> D2[Worker 2] --> DS2[(Shard 2)]
    end
    subgraph Garnet
        G1[Session 1] --> GS[(Concurrent shared storage)]
        G2[Session 2] --> GS
    end
```

These are simplified architectural models from the paper's discussion, not exhaustive descriptions of every product version.

## 4. Garnet's proposed architecture

Garnet combines a **shared-nothing processing layer with a shared-everything storage layer**. A thread processing a network batch can parse commands, access shared storage and prepare responses without mandatory routing to a dedicated storage worker. Disk I/O may require asynchronous continuation.

``` mermaid
flowchart TD
    C1[Client 1] --> S1[Session 1: parse and execute]
    C2[Client 2] --> S2[Session 2: parse and execute]
    C3[Client 3] --> S3[Session 3: parse and execute]
    S1 --> API[RUMDS interface]
    S2 --> API
    S3 --> API
    subgraph TS[Tsavorite storage engine]
        SS[String store] --> SI[Concurrent hash index]
        OS[Object store] --> OI[Concurrent hash index]
        SI --> SL[Record log]
        OI --> OL[Record log]
    end
    API --> SS
    API --> OS
    SL --> DISK[(Tiered storage)]
    OL --> DISK
    API --> DOL[Deterministic operation log]
    DOL --> REP[Replicas]
    TS --> CP[Consistent checkpoint]
```

For example, four clients can issue `GET user:100`, `SET product:200 Laptop`, `INCR counter:300` and `LPUSH jobs ProcessPayment` concurrently. Independent sessions execute against shared storage. The storage engine handles synchronization. This reduces queueing, inter-thread communication and response collation overhead.

``` mermaid
sequenceDiagram
    participant A as Client A
    participant B as Client B
    participant S1 as Session A
    participant S2 as Session B
    participant T as Tsavorite
    par Read
        A->>S1: GET user:100
        S1->>T: Read
        T-->>S1: Value
        S1-->>A: Response
    and Write
        B->>S2: SET product:200 Laptop
        S2->>T: Upsert
        T-->>S2: Success
        S2-->>B: OK
    end
```

## 5. Tsavorite --- the heart of Garnet

### 5.1 Dual-store architecture

The string store optimizes raw byte keys and values stored inline in records. The object store handles complex heap objects such as lists and sorted sets. Both participate in coordinated durability and transactions. Separating these representations avoids imposing heap-object overhead on every simple string operation.

  String store          Object store
  --------------------- ----------------------------------
  `SET username John`   `LPUSH jobs Job1`
  `GET username`        `ZADD leaderboard 1000 Player1`
  Inline byte records   Records referencing heap objects

### 5.2 RUMDS --- narrow storage interface

Instead of implementing concurrency and memory management independently for hundreds of RESP commands, Garnet maps them to five storage primitives (Section 4.2).

  Primitive   Purpose               Examples
  ----------- --------------------- ----------------------------
  Read        Retrieve data         GET, GETRANGE, TTL
  Upsert      Insert or overwrite   SET, SETEX
  Modify      Read-modify-write     INCRBY, LPUSH, ZADD, SETNX
  Delete      Logically remove      DEL
  Scan        Iterate records       SCAN, KEYS

``` mermaid
flowchart TD
    A[GET / TTL] --> R[Read]
    B[SET] --> U[Upsert]
    C[INCRBY / LPUSH] --> M[Modify]
    D[DEL] --> DE[Delete]
    E[SCAN] --> S[Scan]
    R --> T[Tsavorite]
    U --> T
    M --> T
    DE --> T
    S --> T
    T --> CC[Concurrency and memory management]
```

**Example: INCRBY.** Start with counter 85. Adding 10 produces 95, which can fit in the same two-byte decimal representation. Adding another 10 produces 105, requiring three bytes. If the mutable record lacks sufficient capacity, the engine uses a copy-update path rather than modifying it in place.

``` cpp
// Conceptual C++ pseudocode, not Garnet source.
bool InPlaceUpdater(Value& value, int delta) {
    int result = value.toInt() + delta;
    if (!value.hasEnoughSpace(result)) return false;
    value.set(result);
    return true;
}
```

``` mermaid
flowchart TD
    A[Modify counter] --> B{Mutable record with sufficient space?}
    B -->|Yes| C[InPlaceUpdater]
    B -->|No| D[CopyUpdater and allocate record]
    C --> E[Return updated value]
    D --> E
```

This separation allows command developers to focus on application logic while the engine manages storage and concurrency.

## 6. Concurrency without a global mutex

Garnet combines latch-free structural updates, atomic compare-and-swap (CAS), fetch-and-add, bucket-level shared/exclusive locks and epoch protection. It is **not entirely lock-free**: record-level application semantics still require synchronization.

### 6.1 Concurrent hash index

A 64-byte bucket contains seven eight-byte entries and an eight-byte field holding lock and overflow information. The cache-line-sized layout improves locality. Entries reference reverse-linked chains of records in the log.

``` mermaid
flowchart LR
    B[64-byte bucket: 7 entries plus lock and overflow] --> H[Latest record]
    H --> P[Previous record]
    P --> O[Older record]
```

### 6.2 Atomic compare-and-swap

Two threads observe head A. Thread 1 publishes B using CAS. Thread 2's attempt to replace A with C fails because the head is now B. It updates C's previous pointer and retries, producing C → B → A.

``` mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant H as Atomic head
    participant T2 as Thread 2
    Note over H: Head = A
    T1->>H: Load A
    T2->>H: Load A
    T1->>H: CAS A to B
    H-->>T1: Success
    T2->>H: CAS A to C
    H-->>T2: Failure, head is B
    T2->>T2: Set C previous to B
    T2->>H: CAS B to C
    H-->>T2: Success
    Note over H: C to B to A
```

``` cpp
// Simplified atomic publication example.
std::atomic<Node*> head{nullptr};
void insert(Node* node) {
    Node* old = head.load();
    do {
        node->next = old;
    } while (!head.compare_exchange_weak(old, node));
}
```

Production implementations must additionally handle memory reclamation and ABA hazards. This example illustrates the principle, not the full Tsavorite algorithm.

### 6.3 Fine-grained locking

Multiple readers may share a bucket lock; writers require exclusive access. Threads accessing independent buckets can proceed concurrently. Hot keys or hash collisions can still cause contention.

``` mermaid
flowchart TD
    T1[Reader 1] --> L1[Shared lock on bucket 1]
    T2[Reader 2] --> L1
    T3[Writer 1] --> L2[Exclusive lock on bucket 2]
    T4[Writer 2] --> L3[Exclusive lock on bucket 3]
```

## 7. EPSM --- Epoch-Protected State Machine

Resizing a hash table while threads still access the old table risks use-after-free. A global stop-the-world lock would avoid that risk but could increase tail latency. EPSM coordinates safe state transitions using epochs. Background tasks drive expensive control-plane work rather than imposing it on unlucky application threads.

``` mermaid
stateDiagram-v2
    [*] --> REST
    REST --> BARRIER: Resize requested
    BARRIER --> RESIZE: Epoch coordination
    RESIZE --> REST: Resize complete and old table safe to free
```

For example, threads initially operate in epoch 10. The system advances to epoch 11. Threads 1 and 2 finish old accesses, but thread 3 still holds an old pointer. Reclamation must wait until thread 3 leaves the protected old epoch. This mechanism also supports checkpointing and migration coordination.

``` mermaid
sequenceDiagram
    participant E as Epoch manager
    participant A as Thread 1
    participant B as Thread 2
    participant C as Thread 3
    Note over E,C: Epoch 10
    E->>E: Advance to epoch 11
    A->>E: Finish old protected access
    B->>E: Finish old protected access
    Note over C: Still accessing old memory
    C->>E: Finish old protected access
    E->>E: Old epoch safe to reclaim
```

## 8. Larger-than-memory storage

Suppose a service needs to store 500 GB of records but has only 64 GB RAM. Garnet can use tiered storage while optimizing the in-memory working set, provided index and other memory requirements fit the deployment budget.

### 8.1 Log-structured storage

The record log spans memory and disk. The in-memory portion is organized as a circular page buffer. Recent records may be mutable; older pages become read-only, are flushed and eventually evicted. New records can be appended at the tail. A read cache can retain frequently accessed disk records.

``` mermaid
flowchart LR
    I[Hash index] --> M[Mutable memory region]
    I --> R[Read-only memory region]
    I --> D[(Disk log)]
    M -->|Age| R
    R -->|Flush and evict| D
    D -->|Read| C[Read cache]
```

### 8.2 Revivification --- reusing wasted memory

A log can accumulate unused slots after deletion or replacement. Imagine records A, B and C occupy 100, 200 and 100 bytes. If B is deleted, a suitable new record D may reuse its 200-byte slot instead of growing the log. Tsavorite uses size-binned free lists and safety checks; not every deleted record is immediately reusable.

``` mermaid
flowchart TD
    A[Deleted or obsolete record] --> B{Eligible and safe to reuse?}
    B -->|Yes| C[Size-binned free list]
    B -->|No| D[Retain until eligible]
    E[New allocation] --> F{Suitable free slot?}
    C --> F
    F -->|Yes| G[Claim and reuse slot]
    F -->|No| H[Allocate at log tail]
```

This reduces space amplification, unnecessary log growth and allocation contention.

## 9. Transaction management

### 9.1 Pessimistic two-phase locking

Consider transferring 100 units from account A to account B using `MULTI`, `DECRBY account:A 100`, `INCRBY account:B 100`, `EXEC`. The engine identifies the required keys and acquires bucket locks in deterministic order to avoid circular lock-order deadlocks. It holds the locks while executing the transaction. In a cluster, keys must satisfy same-slot restrictions. This example illustrates atomic execution, not full banking validation or rollback semantics.

``` mermaid
flowchart TD
    A[Transaction commands] --> B[Identify read and write sets]
    B --> C[Sort required bucket locks]
    C --> D[Acquire locks]
    D --> E[Validate watched versions]
    E --> F{Valid?}
    F -->|Yes| G[Execute commands]
    F -->|No| H[Abort]
    G --> I[Release locks]
    H --> I
```

### 9.2 Optimistic watching

Inventory starts at 10. Client A wants 8 units, client B buys 5. Client A watches the key before reading it. When B changes inventory, A's EXEC detects the changed version and aborts. The application must reread and validate inventory before retrying. Hash collisions in the watch table can conservatively cause aborts.

``` mermaid
sequenceDiagram
    participant A as Client A
    participant G as Garnet
    participant B as Client B
    A->>G: WATCH inventory
    A->>G: GET inventory
    G-->>A: 10
    B->>G: DECRBY inventory 5
    G-->>B: 5
    A->>G: MULTI / DECRBY inventory 8 / EXEC
    G-->>A: Abort because watched version changed
```

## 10. Durability --- using Garnet as a database

  ----------------------------------------------------------------------------------------------------
  Mode                                Trade-off
  ----------------------------------- ----------------------------------------------------------------
  Ephemeral                           No durable persistence guarantee

  Periodic checkpoints                Recover snapshots; recent updates may be lost

  Lazy durability                     Background log commits; potential loss window

  Full durability                     Wait for durable commit before acknowledgement; higher latency
  ----------------------------------------------------------------------------------------------------

### 10.1 Deterministic Operation Log (DOL)

Garnet logs deterministic storage operations rather than simply replaying raw commands. For example, `SETEX session:100 60 active` at 10:00:00 should expire at 10:01:00. If recovery occurs at 10:00:45, replay must not restart the 60-second TTL. Capturing the relevant time input preserves the intended expiry. Nondeterministic operations such as random selection similarly require deterministic replay inputs. The log supports recovery and replication.

``` mermaid
flowchart TD
    W[Write command] --> T[Execute storage operation]
    T --> L[Deterministic operation log]
    T --> M[(Current data)]
    M --> C[Consistent checkpoint]
    L --> P[(Durable log)]
    C --> S[(Snapshot)]
    S --> R[Restore checkpoint]
    P --> Q[Replay subsequent operations]
    R --> Q --> A[Recovered database]
```

### 10.2 Concurrent checkpointing

Fork-based checkpoints can incur copy-on-write memory overhead. Garnet instead uses version-based checkpointing inspired by Concurrent Prefix Recovery. Operations transition from version V to V+1 while old operations drain and a consistent version V snapshot is persisted. Both stores participate in coordinated transitions. Normal conflict locking still applies; this is not a general MVCC snapshot-isolation guarantee.

``` mermaid
sequenceDiagram
    participant E as EPSM
    participant S as String store
    participant O as Object store
    participant D as Disk
    E->>S: Prepare checkpoint V
    E->>O: Prepare checkpoint V
    E->>E: Coordinate version transition
    Note over S,O: Old operations drain; new version operations proceed
    par Persist string store
        S->>D: Flush checkpoint V
    and Persist object store
        O->>D: Flush checkpoint V
    end
    D-->>E: Checkpoint complete
```

## 11. Distributed system architecture

### 11.1 Sharding

Garnet follows the Redis cluster model with 16,384 hash slots. The slot is CRC16(key) modulo 16384, using the hash tag when applicable. Primaries own slot ranges; secondaries provide redundancy and may serve reads. Gossip propagates configuration. Within a node storage is shared-memory; across nodes the architecture is shared-nothing.

``` mermaid
flowchart TD
    C[Cluster-aware client] --> P1[Primary 1: slots 0-5460]
    C --> P2[Primary 2: slots 5461-10922]
    C --> P3[Primary 3: slots 10923-16383]
    P1 -->|DOL replication| S1[Secondary 1]
    P2 -->|DOL replication| S2[Secondary 2]
    P3 -->|DOL replication| S3[Secondary 3]
    P1 -. Gossip .-> P2
    P2 -. Gossip .-> P3
```

### 11.2 Dynamic scaling and migration

Adding a fourth node requires transferring some slots from existing nodes. Garnet coordinates direct server-to-server batched migration, reducing intermediary overhead. EPSM coordinates the phases and a Bloom filter tracks the batch's keys. Restrictions affect migrating keys rather than the entire database.

``` mermaid
stateDiagram-v2
    [*] --> QUEUED
    QUEUED --> MIGRATING
    MIGRATING --> DELETING
    DELETING --> MIGRATED
    MIGRATED --> [*]
```

  Phase       Reads                 Writes
  ----------- --------------------- ---------------------
  QUEUED      Allowed               Allowed
  MIGRATING   Allowed               Delayed
  DELETING    Delayed               Delayed
  MIGRATED    Appropriate routing   Appropriate routing

### 11.3 Replication

Asynchronous primary-secondary replication streams deterministic operation records. Partial synchronization sends missing log records if available; full synchronization transfers a consistent snapshot followed by subsequent log records. Streaming snapshots can avoid first materializing a checkpoint on primary disk. Asynchronous replication can lag and does not guarantee zero loss on every failover.

``` mermaid
flowchart TD
    A[Replica connects] --> B{Required log history available?}
    B -->|Yes| C[Transfer missing log records]
    B -->|No| D[Stream consistent snapshot]
    D --> E[Restore snapshot]
    E --> C
    C --> F[Replay and continue replication]
```

## 12. Network optimization

Garnet supports pluggable networking, including standard TCP. The paper evaluates a kernel-bypass prototype using DPDK and eRPC, reducing traditional kernel networking overhead. The authors report approximately 4--5× lower latency in their kernel-bypass PING experiment. The prototype was not part of the open-source release described by the paper.

``` mermaid
flowchart TD
    subgraph Traditional
        N1[NIC] --> K[Kernel TCP stack] --> S[Socket] --> A1[Garnet]
    end
    subgraph Prototype[Kernel bypass prototype]
        N2[NIC] --> D[DPDK] --> E[eRPC] --> A2[Garnet]
    end
```

## 13. Performance results

### 13.1 Normalized comparison (paper Table 1)

  Metric                                  Redis   Valkey   KeyDB   Dragonfly   Garnet
  ------------------------------------- ------- -------- ------- ----------- --------
  Node throughput                            1×       1×    0.6×         10×     108×
  Latency, batch 16 (lower is better)        1×       1×    1.4×       0.67×    0.25×
  Checkpoint speed                           1×       1×   0.57×         59×     257×
  Scale-out speed                            1×       1×   0.88×         11×      94×

### 13.2 Architecture experiment (Section 8.5)

The authors modified Garnet to compare different execution models. The experiment used 256 million keys, 64 client threads, batch size 1024 and 90% GET / 10% SET.

  Architecture            Million operations/sec
  --------------------- ------------------------
  Global storage lock                        1.3
  Single worker queue                        4.4
  64 storage workers                           9
  Garnet                                      47

The native architecture achieved about 36× the global-lock variant's throughput, illustrating the cost of contention and inter-thread communication.

### 13.3 Checkpoint experiment (Section 8.6)

256 million keys, 12-byte keys and 100-byte values; eight NVMe SSDs with aggregate measured write bandwidth of 32.5 GB/s.

  System        Checkpoint time (seconds)
  ----------- ---------------------------
  Garnet                             1.06
  Dragonfly                          4.64
  Valkey                            273.1
  KeyDB                             481.7

Garnet uses efficient parallel disk I/O, including io_uring in this experiment. Section 8.7 reports 94× faster migration than Valkey and approximately 4--8× faster migration than Dragonfly in the evaluated configurations. Results depend on workload and hardware.

## 14. Infrastructure cost implications

Illustrative example: a service needs 10 million operations/sec. Existing nodes handle 500,000 operations/sec each; assume Garnet nodes handle 5 million each at the same cost of \$1,000/month.

  Metric              Existing     Garnet
  ---------------- ----------- ----------
  Required nodes            20          2
  Monthly cost        \$20,000    \$2,000
  Annual cost        \$240,000   \$24,000

Potential annual savings: \$216,000. This is a hypothetical calculation, not a measured result. It ignores replication, RAM capacity, utilization headroom, licensing and operational costs.

## 15. Real-world example: OTT streaming platform

Imagine a Netflix-like platform with millions of concurrent users. Garnet could serve multiple application services with a common high-performance storage layer.

``` mermaid
flowchart TD
    U[Users] --> A[API gateway]
    A --> S[Session service]
    A --> W[Continue watching]
    A --> R[Rate limiter]
    A --> T[Trending service]
    S --> G[(Garnet cluster)]
    W --> G
    R --> G
    T --> G
    W --> DB[(Persistent database)]
```

  Service             Data type            Purpose
  ------------------- -------------------- -------------------------
  Sessions            String with TTL      Authentication state
  Continue watching   Hash or sorted set   Playback progress
  Rate limiter        Sorted set           Sliding-window requests
  Trending            Sorted set           Popularity rankings
  Job processing      List                 Background jobs
  Counters            String with Modify   Atomic statistics

This is an illustrative design, not a claimed Netflix deployment.

## 16. Important system design concepts

  Concept                   Application in Garnet
  ------------------------- ----------------------------------------
  Shared-nothing            Independent processing sessions
  Shared-everything         Concurrent storage within a node
  CAS and fetch-and-add     Atomic structural operations
  Fine-grained locks        Bucket-level synchronization
  Epoch-based reclamation   Safe memory and state transitions
  State machines            Resizing, checkpointing and migration
  Callback interfaces       RUMDS command logic
  Memory reuse              Revivification and free lists
  Cache locality            Cache-line-sized hash buckets
  Log-structured storage    Memory and disk record organization
  Optimistic concurrency    WATCH validation
  Pessimistic concurrency   Two-phase locking
  Sharding and gossip       Cluster distribution and configuration
  Replication               Deterministic log streaming
  Bloom filters             Migration batch tracking
  Kernel bypass             Reduced networking overhead
  Group commit              Efficient log persistence

Garnet is implemented in C#, not C++. The architectural principles nevertheless apply to C++ systems.

## 17. Limitations and trade-offs

-   Garnet is not entirely lock-free; hot buckets and keys can serialize updates.
-   Disk access is slower than RAM access, and the index consumes memory.
-   Benchmark speedups are not guaranteed for every workload.
-   Asynchronous replication can lag and lose recent writes during some failovers.
-   Cluster multi-key operations are subject to same-slot restrictions.
-   Redis compatibility is broad but not necessarily complete.
-   The kernel-bypass implementation in the paper is a research prototype.
-   Concurrent storage, epochs and memory reuse introduce implementation complexity.

## 18. Conclusion

The research demonstrates that rich cache-store functionality, multicore scalability, tiered storage and configurable durability can coexist in one architecture. Its four major innovations are Tsavorite's narrow storage interface and concurrent dual-store design, thread-switch-free networking, epoch-coordinated state transitions and memory reuse, and efficient durability and clustering.

``` mermaid
flowchart TD
    G[Garnet] --> A[Shared-nothing sessions]
    G --> B[Tsavorite shared storage]
    G --> C[Epoch coordination and revivification]
    G --> D[Durability and distributed scaling]
    A --> R[High throughput and low tail latency]
    B --> R
    C --> R
    D --> R
```

**Key takeaway:** scalability is not achieved simply by adding threads. It requires minimizing contention, data movement, thread switching, memory allocation, cache misses and unnecessary synchronization throughout the execution pipeline.

### Suggested reading order

  Paper section   Topic
  --------------- ----------------------------------------------------
  3               Networking and concurrency model
  4.2--4.5        RUMDS and concurrent storage
  4.6--4.7        Transactions and memory management
  5               Durability and checkpointing
  6               Cluster design
  8.5--8.7        Architecture, checkpoint and migration experiments

## References

-   [Garnet research paper (DOI)](https://doi.org/10.14778/3773749.3773760)
-   [Microsoft Garnet GitHub repository](https://github.com/microsoft/garnet)

Mermaid diagrams use standard flowchart, sequence and state diagram syntax intended for GitHub Markdown; rendering has not been independently tested on GitHub.

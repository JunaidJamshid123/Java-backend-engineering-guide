# Distributed Systems and Data Consistency for Microservices

### Data ownership, distributed transactions, sagas, outbox, idempotency, events, CQRS, event sourcing, locking, replication, caching, failure recovery and testing

> **Who this guide is for:** Java/Spring developers who already build microservices (see the earlier guides on microservices, messaging, fault tolerance, observability and Spring Boot) and now need to keep **data correct** when it's spread across many services, databases and networks.
>
> **How to use it:** each part starts with learning objectives. Sections explain the theory, show diagrams and runnable code, and end with key takeaways. Every part ends with exercises. The running example is **ShopSphere**, the online shop used throughout the series, with `order-service`, `payment-service`, `inventory-service`, `shipping-service`, `catalog-service` and `notification-service`.

---

## Versions used

| Component | Version (December 2026) | Notes |
| --- | --- | --- |
| Java | 21 or 25 (LTS) | Records, sealed types, virtual threads |
| Spring Boot | 4.2 | Spring Framework 7.1 |
| Spring for Apache Kafka | 4.x (managed by Boot) | `@RetryableTopic`, `DefaultErrorHandler` |
| Apache Kafka | 4.2 (KRaft only, no ZooKeeper) | Share groups (Kafka queues) production-ready |
| RabbitMQ | 4.x | Quorum queues, streams |
| PostgreSQL | 17/18 | Logical replication for CDC |
| Debezium | 3.7 (3.x series) | CDC, outbox event router |
| Redis / Valkey | 8.x | Caching, locks, pub/sub |
| Redisson | 3.x | `RLock`, `RFencedLock` |
| Testcontainers | Managed by Boot | Kafka, PostgreSQL, Redis, Toxiproxy |
| OpenTelemetry / Micrometer | Managed by Boot | Traces, metrics, correlation |

---

## The ShopSphere system used in this guide

```mermaid
flowchart LR
    CLIENT[Web / mobile] --> GW[API gateway]
    GW --> ORD[order-service]
    GW --> CAT[catalog-service]
    ORD --> ODB[(orders DB)]
    ORD -->|events| K[(Kafka)]
    K --> PAY[payment-service]
    K --> INV[inventory-service]
    K --> SHP[shipping-service]
    K --> NOT[notification-service]
    PAY --> PDB[(payments DB)]
    INV --> IDB[(inventory DB)]
    SHP --> SDB[(shipping DB)]
    CAT --> CDB[(catalog DB)]
    CAT --> R[(Redis cache)]
```

The central question of this guide: **placing an order touches four services and four databases. How do we keep the data correct when any network call, broker, database or service can fail at any time?**

---

## Roadmap

| Part | Topic | Part | Topic |
| --- | --- | --- | --- |
| 1 | Distributed systems fundamentals | 9 | CQRS |
| 2 | Data management in microservices | 10 | Event sourcing |
| 3 | Distributed transactions | 11 | Distributed locking and concurrency |
| 4 | Saga pattern | 12 | Replication and synchronization |
| 5 | Eventual consistency | 13 | Distributed caching |
| 6 | Transactional outbox | 14 | Failure handling and recovery |
| 7 | Idempotency and duplicates | 15 | Design patterns catalog |
| 8 | Event-driven architecture | 16 | Testing and production |

---

# Part 1: Distributed Systems Fundamentals

**Learning objectives:** define distributed systems and their characteristics; compare monolithic and distributed architectures; understand network latency, partial failure and partitions; reason about availability, fault tolerance and scalability; apply the CAP and PACELC theorems.

## 1.1 Introduction to Distributed Systems

A **distributed system** is a collection of independent computers that communicate over a network and appear to their users as a single coherent system.

```mermaid
flowchart TB
    U[User] -->|"one logical system: ShopSphere"| SYS
    subgraph SYS["Many machines, many processes"]
        N1["Node 1<br/>order-service"]
        N2["Node 2<br/>payment-service"]
        N3["Node 3<br/>Kafka broker"]
        N4["Node 4<br/>PostgreSQL"]
        N1 <-->|network| N2
        N1 <-->|network| N3
        N2 <-->|network| N3
        N1 <-->|network| N4
    end
```

| Property | Meaning |
| --- | --- |
| No shared memory | Nodes communicate only by sending messages |
| No global clock | Each node has its own clock; clocks drift |
| Independent failure | One node can fail while others continue |
| Concurrency | Many nodes act at the same time |
| Unreliable network | Messages can be delayed, lost, duplicated or reordered |

Leslie Lamport's classic definition captures the main difficulty: a distributed system is one in which the failure of a computer you didn't even know existed can make your own computer unusable.

### Why build distributed systems at all?

| Reason | ShopSphere example |
| --- | --- |
| Scale beyond one machine | Black Friday traffic |
| Fault tolerance | One node fails, the shop stays up |
| Geographic distribution | Serve EU and US customers with low latency |
| Organizational scale | Independent teams own independent services |
| Specialized components | Kafka for events, Redis for cache, PostgreSQL for orders |

### Key takeaways

- A distributed system is many independent nodes cooperating over a network.
- No shared memory, no global clock, independent failures and an unreliable network define it.
- We accept that complexity for scale, availability, geography and team autonomy.

---

## 1.2 Monolithic vs. Distributed Architecture

```mermaid
flowchart LR
    subgraph mono["Monolith"]
        M["One deployable<br/>orders + payments + inventory + shipping"] --> MDB[(One database)]
    end
    subgraph dist["Distributed microservices"]
        O[order-service] --> OD[(orders)]
        P[payment-service] --> PD[(payments)]
        I[inventory-service] --> ID[(inventory)]
        O <-->|HTTP / events| P
        O <-->|HTTP / events| I
    end
```

| Aspect | Monolith | Distributed |
| --- | --- | --- |
| Deployment | One unit | Many independent units |
| Calls between modules | In-process method calls (nanoseconds, reliable) | Network calls (milliseconds, can fail) |
| Transactions | One ACID database transaction | No single transaction across services |
| Consistency | Strong by default | Usually eventual |
| Scaling | Whole application | Per service |
| Failure | All-or-nothing | Partial failures |
| Debugging | One log, one stack trace | Distributed tracing needed |
| Team autonomy | Coordinated releases | Independent releases |
| Operational cost | Low | High (brokers, observability, platforms) |

```java
// Monolith: one transaction protects everything
@Transactional
public Order placeOrder(Cart cart) {
    inventory.reserve(cart.items());        // same DB
    Order order = orders.save(Order.from(cart));
    payments.charge(order);                 // same DB
    return order;                            // all commit or all roll back
}
```

In a distributed architecture, `inventory.reserve` and `payments.charge` are remote calls to services with their own databases. A single `@Transactional` can no longer protect them. Most of this guide is about that change.

### Key takeaways

- Monoliths get strong consistency and simple transactions for free.
- Distributed architectures trade that for independent scaling and deployment.
- Moving to microservices turns in-process calls into unreliable network calls and splits transactions.

---

## 1.3 Distributed Systems Characteristics

| Characteristic | Description | Design response |
| --- | --- | --- |
| **Concurrency** | Many nodes and requests at once | Locks, optimistic concurrency, idempotency |
| **No global clock** | Clocks drift, time ordering is unreliable | Logical clocks, version numbers, sequence numbers |
| **Independent failures** | Nodes crash, restart, slow down | Redundancy, timeouts, retries |
| **Heterogeneity** | Different languages, databases, versions | Contracts, schemas, versioning |
| **Openness** | Components added and replaced | Well-defined APIs and events |
| **Transparency** | Hide distribution from users | Gateways, service discovery |
| **Scalability** | Handle more load by adding nodes | Stateless services, partitioning |
| **Security** | Many network boundaries | mTLS, tokens, zero trust |

### The eight fallacies of distributed computing

Engineers new to distributed systems often assume (wrongly):

| Fallacy | Reality | Consequence if ignored |
| --- | --- | --- |
| 1. The network is reliable | Packets are lost, connections reset | Lost requests, hanging threads |
| 2. Latency is zero | Every hop costs milliseconds | Chatty APIs become slow |
| 3. Bandwidth is infinite | Large payloads saturate links | Timeouts under load |
| 4. The network is secure | Traffic can be intercepted | Data leaks |
| 5. Topology doesn't change | Pods move, IPs change | Hard-coded addresses break |
| 6. There is one administrator | Many teams, clouds, vendors | Inconsistent configuration |
| 7. Transport cost is zero | Serialization and egress cost money and CPU | High bills, slow services |
| 8. The network is homogeneous | Mixed protocols and hardware | Interoperability bugs |

### Key takeaways

- Concurrency, lack of a global clock and independent failure are the defining traits.
- The eight fallacies list the false assumptions that cause most distributed bugs.
- Every design decision in this guide responds to one of these realities.

---

## 1.4 Microservices vs. Distributed Systems

**Every microservice architecture is a distributed system, but not every distributed system is a microservice architecture.**

| | Distributed system (general) | Microservices |
| --- | --- | --- |
| Definition | Any system of networked nodes | Architectural style: small, independently deployable services around business capabilities |
| Examples | Kafka cluster, Cassandra, DNS, a replicated database | ShopSphere's order, payment, inventory services |
| Focus | Coordination, replication, consensus | Business boundaries, team autonomy, deployment independence |
| Data | Often replicated copies of one dataset | Each service owns different data |

```mermaid
flowchart TB
    DS["Distributed systems"] --> MS["Microservice architectures"]
    DS --> DB["Distributed databases<br/>Cassandra, CockroachDB"]
    DS --> BR["Brokers<br/>Kafka, RabbitMQ clusters"]
    DS --> GR["Grid / HPC systems"]
    MS --> USES["...which themselves USE<br/>distributed databases and brokers"]
```

Microservices inherit **all** distributed system problems (partial failures, latency, consistency) and add their own: data split across service boundaries, independent schema evolution and cross-team contracts.

### Key takeaways

- Microservices are one kind of distributed system.
- They inherit every distributed systems problem.
- They add business-level data ownership and cross-service consistency problems.

---

## 1.5 Distributed Computing Principles

| Principle | Meaning | Applied in ShopSphere |
| --- | --- | --- |
| **Design for failure** | Assume every call can fail | Timeouts, retries, fallbacks on every remote call |
| **Loose coupling** | Services know little about each other | Events instead of direct calls where possible |
| **High cohesion** | Related logic and data together | Order data and rules inside order-service |
| **Statelessness** | Keep state in databases or caches, not instances | Any pod can serve any request |
| **Idempotency** | Repeated operations have the same effect | Payment with idempotency key |
| **Asynchrony** | Don't wait when you don't need to | Order confirmation emails via events |
| **Explicit contracts** | Versioned APIs and event schemas | OpenAPI, Avro/JSON Schema |
| **Smart endpoints, dumb pipes** | Logic in services, not in the network | Kafka just transports events |
| **Observability** | Make behavior visible | Traces, metrics, correlation IDs |
| **Back pressure** | Don't overwhelm downstream | Bounded queues, rate limits |

### Key takeaways

- Design for failure, loose coupling and statelessness are the foundations.
- Idempotency and asynchrony make retries and decoupling safe.
- Contracts and observability keep many services manageable.

---

## 1.6 Independent Service Deployment

The main promise of microservices: deploy one service **without coordinating** with others.

```mermaid
flowchart LR
    subgraph v1["Before"]
        O1["order-service v1.4"] --> P1["payment-service v2.0"]
    end
    subgraph v2["Deploy payment v2.1 alone"]
        O2["order-service v1.4<br/>unchanged"] --> P2["payment-service v2.1<br/>backward compatible API"]
    end
```

| Requirement | Why | Technique |
| --- | --- | --- |
| Backward-compatible APIs | Old clients keep working | Add fields, never remove or rename in place; version breaking changes |
| Backward-compatible events | Old consumers keep working | Schema registry with compatibility rules |
| Tolerant readers | New producers don't break old consumers | Ignore unknown JSON fields |
| Database owned by one service | Schema changes stay local | Database-per-service |
| Expand/contract migrations | Old and new code run side by side during rollout | Part 2, section 2.12 |
| Feature flags | Decouple deploy from release | Toggle new behavior at runtime |
| Consumer-driven contract tests | Catch breaking changes before deploy | Spring Cloud Contract, Pact |

```java
// Tolerant reader: ignore fields you don't know (Jackson 3 default in Spring Boot is to NOT fail)
@JsonIgnoreProperties(ignoreUnknown = true)
public record PaymentCompleted(String orderId, BigDecimal amount, String currency) { }
```

During a rolling deployment, **two versions of a service run at the same time**. Any API, event or database change must work with both.

### Key takeaways

- Independent deployment requires backward-compatible APIs, events and schemas.
- During rollouts, old and new versions coexist.
- Contract tests and tolerant readers prevent breaking changes.

---

## 1.7 Network Communication and Latency

### Latency numbers every engineer should know (orders of magnitude)

| Operation | Approximate time |
| --- | --- |
| Method call in memory | ~1–10 ns |
| Main memory reference | ~100 ns |
| Read 1 MB sequentially from memory | ~10–50 µs |
| SSD random read | ~16–100 µs |
| Round trip within a data center/availability zone | ~0.2–0.5 ms |
| Round trip across availability zones | ~1–2 ms |
| Round trip EU ↔ US | ~80–150 ms |

A remote call is **10,000 to 1,000,000 times slower** than a method call.

### Latency adds up

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant O as order-service
    participant I as inventory-service
    participant P as payment-service
    C->>G: POST /orders
    G->>O: forward (2 ms)
    O->>I: reserve stock (15 ms)
    I-->>O: ok
    O->>P: authorize payment (120 ms)
    P-->>O: ok
    O-->>G: 201 (total ~150 ms + processing)
    G-->>C: 201 Created
```

### Tail latency amplification

If each of 5 downstream calls has a 1% chance of taking more than 1 second, a request that calls all 5 sequentially is slow about 5% of the time (1 − 0.99⁵ ≈ 4.9%). Fan-out turns rare slowness into common slowness.

| Mitigation | How |
| --- | --- |
| Fewer hops | Coarse-grained APIs, data duplication |
| Parallel calls | `StructuredTaskScope` / `CompletableFuture` |
| Asynchronous messaging | Don't block the user on non-critical work |
| Caching | Avoid repeated remote reads |
| Timeouts on every call | Bound the worst case |
| Hedged requests | Send a second request if the first is slow (for idempotent reads) |
| Co-location | Same region/zone for chatty services |

```java
// Parallel calls with virtual threads: total ≈ max(latencies), not their sum
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<Customer> customer = executor.submit(() -> customerClient.get(customerId));
    Future<List<Order>> orders = executor.submit(() -> orderClient.recent(customerId));
    Future<LoyaltyStatus> loyalty = executor.submit(() -> loyaltyClient.status(customerId));
    return new Dashboard(customer.get(), orders.get(), loyalty.get());
}
```

### Key takeaways

- Network calls are orders of magnitude slower than local calls.
- Sequential calls add latency; fan-out amplifies tail latency.
- Reduce hops, parallelize, cache and set timeouts everywhere.

---

## 1.8 Partial Failures and Network Partitions

### Partial failure

In a monolith, the process is either up or down. In a distributed system, **some parts fail while others work**, and you often can't tell which.

```mermaid
sequenceDiagram
    participant O as order-service
    participant P as payment-service
    O->>P: charge 54.20 EUR
    Note over O,P: request sent... no response within 3 s
    Note over O: Did the charge happen?
    Note over O: 1 request lost before arriving: NOT charged
    Note over O: 2 payment crashed mid-way: MAYBE charged
    Note over O: 3 response lost: CHARGED
    Note over O: 4 payment just slow: WILL BE charged
```

A **timeout tells you nothing about whether the operation happened**. This single fact motivates idempotency keys (Part 7), sagas (Part 4) and reconciliation (Part 14).

### Network partition

A **partition** splits the network so groups of nodes can't talk to each other, although each group keeps running.

```mermaid
flowchart LR
    subgraph zoneA["Zone A"]
        A1[order-service]
        A2[(DB primary)]
    end
    subgraph zoneB["Zone B"]
        B1[order-service]
        B2[(DB replica)]
    end
    A1 --- A2
    B1 --- B2
    A2 -.-|"link broken: partition"| B2
```

| Failure type | Example |
| --- | --- |
| Crash failure | Pod killed by OOM |
| Omission failure | Message dropped |
| Timing failure | GC pause of 8 seconds |
| Network partition | Availability zone link down |
| Byzantine failure | Node sends wrong or malicious data (rare in business systems; handled with validation) |
| Gray failure | Node "up" for health checks but failing real requests |

### Key takeaways

- Partial failure means some components fail while others run.
- A timeout doesn't reveal whether the remote operation happened.
- Partitions split the system into groups that can't communicate but keep running.

---

## 1.9 Fault Tolerance and Availability

**Fault tolerance** is the ability to keep working correctly when components fail. **Availability** is the fraction of time the system is usable.

| Availability | Downtime per year | Per month |
| --- | --- | --- |
| 99% ("two nines") | 3.65 days | 7.3 hours |
| 99.9% | 8.8 hours | 43.8 minutes |
| 99.95% | 4.4 hours | 21.9 minutes |
| 99.99% | 52.6 minutes | 4.4 minutes |
| 99.999% | 5.3 minutes | 26 seconds |

### Availability of dependent services multiplies

If order-service synchronously needs payment (99.9%) and inventory (99.9%), and is itself 99.9%:

```
0.999 × 0.999 × 0.999 ≈ 0.997  →  99.7% (≈ 26 hours of downtime per year)
```

Synchronous dependency chains **reduce** availability. Asynchronous messaging, caching and fallbacks break the chain.

### Redundancy increases availability

Two independent instances each 99% available: `1 − (0.01 × 0.01) = 99.99%`, assuming failures are independent (they often aren't: same zone, same bug, same bad deploy).

| Technique | Purpose |
| --- | --- |
| Redundancy (replicas, multi-zone) | Survive node and zone loss |
| Timeouts, retries, circuit breakers | Contain failures (see the fault-tolerance guide) |
| Bulkheads | Isolate failures |
| Asynchronous messaging | Decouple availability of producer and consumer |
| Graceful degradation | Reduced functionality instead of outage |
| Health checks and self-healing | Restart or replace failed instances |

### Key takeaways

- Availability is measured in "nines"; each nine is 10x less downtime.
- Synchronous dependencies multiply unavailability; redundancy reduces it.
- Fault tolerance combines redundancy, isolation and asynchronous design.

---

## 1.10 Horizontal Scalability

| | Vertical scaling (scale up) | Horizontal scaling (scale out) |
| --- | --- | --- |
| How | Bigger machine | More machines |
| Limit | Largest available machine | Practically unlimited |
| Fault tolerance | Single point of failure | Redundant |
| Requirement | None | Stateless services, partitioned data |

```mermaid
flowchart LR
    LB[Load balancer] --> P1[order-service pod 1]
    LB --> P2[order-service pod 2]
    LB --> P3[order-service pod 3]
    P1 --> DB[(PostgreSQL)]
    P2 --> DB
    P3 --> DB
    P1 --> R[(Redis sessions / cache)]
    P2 --> R
    P3 --> R
```

### Requirements for scaling out

| Requirement | Example |
| --- | --- |
| Stateless instances | No in-memory sessions; use Redis or tokens |
| No local scheduling conflicts | Scheduled jobs run once (leader election or locks, Parts 11 and 15) |
| Shared-nothing data access | Avoid contention on single rows |
| Partitioning | Kafka partitions keyed by `orderId`; database sharding by customer |
| Idempotent consumers | Rebalances cause redelivery |

### Scaling the data tier

| Technique | Scales |
| --- | --- |
| Read replicas | Reads (Part 12) |
| Caching | Reads (Part 13) |
| CQRS read models | Reads with different shapes (Part 9) |
| Sharding / partitioning | Reads and writes |
| Event streaming | Write fan-out to many consumers |

Stateless services are easy to scale; **data is the hard part**.

### Key takeaways

- Horizontal scaling adds instances; it requires stateless services.
- Scheduled jobs and consumers need coordination when scaled out.
- Data scaling uses replicas, caches, read models and partitioning.

---

## 1.11 Distributed System Challenges

| Challenge | Example in ShopSphere | Covered in |
| --- | --- | --- |
| No distributed transactions by default | Order saved, payment failed | Parts 3, 4 |
| Dual writes | Order saved, event never published | Part 6 |
| Duplicate messages | Payment charged twice | Part 7 |
| Out-of-order events | `OrderShipped` before `OrderPaid` | Part 8 |
| Stale reads | Customer sees old order status | Part 5 |
| Concurrent updates | Two orders take the last item | Part 11 |
| Replication lag | Read replica behind primary | Part 12 |
| Cache inconsistency | Old price shown | Part 13 |
| Cascading failures | Slow payment service takes down checkout | Part 14 |
| Clock skew | Event timestamps out of order across nodes | Parts 8, 11 |
| Debugging | Error spread across 6 services | Part 16 |
| Testing | Failures hard to reproduce | Part 16 |

### Time and ordering

Physical clocks drift (typically tens of ppm; NTP keeps them within milliseconds but not perfectly). Two events on different machines can't be reliably ordered by wall-clock timestamps alone.

| Tool | Gives |
| --- | --- |
| Lamport timestamps | A total order consistent with causality |
| Vector clocks | Detection of concurrent (conflicting) updates |
| Version numbers per entity | Order of changes to one aggregate |
| Kafka partition offsets | Total order within a partition |
| Hybrid logical clocks | Wall-clock-like timestamps with causal ordering (used by CockroachDB, YugabyteDB) |

### Key takeaways

- Consistency, duplicates, ordering, concurrency, lag and cascading failures are the core challenges.
- Wall clocks can't order events across machines reliably.
- Use version numbers, partition ordering or logical clocks instead.

---

## 1.12 CAP Theorem

The **CAP theorem** (Eric Brewer, 2000; proved by Gilbert and Lynch, 2002) states that a distributed data store can't simultaneously guarantee all three of:

| Property | Formal meaning |
| --- | --- |
| **C**onsistency (linearizability) | Every read returns the most recent write (as if there were one copy) |
| **A**vailability | Every request to a non-failing node gets a non-error response |
| **P**artition tolerance | The system keeps operating despite network partitions |

```mermaid
flowchart TB
    CAP["During a network partition,<br/>choose one"] --> CP["CP: stay consistent<br/>reject or block some requests"]
    CAP --> AP["AP: stay available<br/>accept requests, risk stale or conflicting data"]
```

Because partitions **will** happen in real networks, P isn't optional. The real choice is: **when a partition happens, do you sacrifice consistency or availability?**

### Example: inventory during a partition

```mermaid
sequenceDiagram
    participant U1 as User in zone A
    participant A as Inventory node A
    participant B as Inventory node B
    participant U2 as User in zone B
    Note over A,B: partition: A and B can't communicate. Stock of item X = 1
    U1->>A: buy X
    U2->>B: buy X
    Note over A,B: CP choice: B refuses (can't confirm with A), only one sale
    Note over A,B: AP choice: both accept, item oversold, conflict resolved later
```

| System (typical configuration) | Leaning |
| --- | --- |
| PostgreSQL primary with synchronous replica, ZooKeeper, etcd, Consul | CP |
| Cassandra, DynamoDB (default eventually consistent reads), Couchbase XDCR, DNS | AP |
| Kafka | Configurable: `acks=all` + `min.insync.replicas=2` + no unclean leader election favors consistency |

### Common misunderstandings

| Misunderstanding | Clarification |
| --- | --- |
| "Pick two of three" | You can't give up P; the choice only matters during partitions |
| CAP consistency = ACID consistency | CAP's C means linearizability; ACID's C means integrity constraints |
| Systems are entirely CP or AP | Many are tunable per operation |
| CAP covers latency | It doesn't; PACELC adds that |

### Key takeaways

- CAP: during a partition, a system must choose consistency or availability.
- Partition tolerance is mandatory in real networks.
- Business needs decide per use case: overselling risk vs refusing orders.

---

## 1.13 PACELC Theorem

**PACELC** (Daniel Abadi, 2010) extends CAP: **if** there is a **P**artition, choose **A**vailability or **C**onsistency; **E**lse (normal operation), choose **L**atency or **C**onsistency.

```mermaid
flowchart TB
    Q{Network partition?} -->|yes| PA["Choose A or C"]
    Q -->|"no (normal operation)"| EL["Choose L or C"]
    PA --> PA1["PA: stay available"]
    PA --> PC1["PC: stay consistent"]
    EL --> EL1["EL: low latency<br/>e.g. async replication, local reads"]
    EL --> EC1["EC: consistent<br/>e.g. synchronous replication, quorum reads"]
```

Even without failures, strong consistency costs latency: synchronous replication must wait for replicas to acknowledge.

| System | PACELC classification |
| --- | --- |
| DynamoDB, Cassandra (default) | PA/EL |
| MongoDB (default settings) | PA/EC (roughly; tunable) |
| PostgreSQL with synchronous replication, Spanner, CockroachDB | PC/EC |
| PostgreSQL with async replicas and replica reads | PC/EL for reads |

### Applying PACELC in ShopSphere

| Data | Choice | Reason |
| --- | --- | --- |
| Payment ledger | PC/EC | Money must be correct |
| Inventory reservation | PC/EC for the decrement, EL for displayed stock | Prevent overselling, show approximate stock fast |
| Product catalog | PA/EL | Slightly stale prices on listing pages are acceptable; final price checked at checkout |
| Recommendations | PA/EL | Freshness hardly matters |
| Order status page | EL with read-your-writes | Fast, but customers see their own changes |

### Key takeaways

- PACELC adds the latency vs consistency trade-off during normal operation.
- Strong consistency costs latency even without failures.
- Choose per data type based on business impact.

---

## 1.14 Consistency, Availability and Partition Tolerance in Practice

### Tunable consistency: quorums

With **N** replicas, a write waits for **W** acknowledgments and a read queries **R** replicas. If `R + W > N`, every read overlaps with the latest write.

| N | W | R | Behavior |
| --- | --- | --- | --- |
| 3 | 3 | 1 | Strong reads, slow writes, writes fail if one replica is down |
| 3 | 2 | 2 | Quorum: strong reads, tolerates one replica down |
| 3 | 1 | 1 | Fast, eventually consistent, may read stale data |

```mermaid
flowchart LR
    W["Write v2<br/>W=2"] --> R1["Replica 1: v2"]
    W --> R2["Replica 2: v2"]
    W -.->|not yet| R3["Replica 3: v1"]
    RD["Read R=2"] --> R2
    RD --> R3
    RD -->|"newest of v2, v1 = v2"| OK[Correct value]
```

### Kafka durability settings (consistency vs availability)

```properties
# Producer
acks=all                                  # wait for all in-sync replicas
enable.idempotence=true                   # no duplicates from producer retries (default in Kafka 3+)
# Topic / broker
replication.factor=3
min.insync.replicas=2                     # writes fail (NotEnoughReplicas) if fewer than 2 replicas are in sync
unclean.leader.election.enable=false      # never elect an out-of-sync replica (prefer C over A)
```

### PostgreSQL synchronous replication

```sql
-- postgresql.conf on the primary
-- synchronous_standby_names = 'ANY 1 (replica_a, replica_b)'
-- synchronous_commit = on          -- commit waits for one standby to flush WAL
SET synchronous_commit = local;      -- per transaction: trade durability for latency on non-critical writes
```

### Practical decision table

| Question | If yes |
| --- | --- |
| Does a wrong value cost money or violate law? | Prefer consistency (CP/EC), accept errors/latency |
| Can the business compensate later (apology email, refund)? | Prefer availability (AP/EL) with reconciliation |
| Do users need to see their own writes immediately? | Read-your-writes techniques (Part 5) |
| Is the data reference data that changes rarely? | Cache aggressively (Part 13) |

### Key takeaways

- Quorums (`R + W > N`) give tunable consistency.
- Kafka and PostgreSQL settings let you trade availability and latency for consistency.
- Decide per data type using business impact, not a global rule.

---

## Part 1 exercises

1. List which of the eight fallacies each of these bugs violates: hard-coded IP address, unbounded retries, 10 MB JSON responses, no TLS between services.
2. Calculate the availability of a checkout that synchronously calls four services at 99.95% each. How does making two of the calls asynchronous change it?
3. Classify ShopSphere's customer profile, cart, payment ledger and product reviews as CP or AP during a partition, and justify each.
4. Configure a Kafka topic for payment events with settings that favor consistency; explain what happens when one of three brokers fails.

---

# Part 2: Data Management in Microservices

**Learning objectives:** apply database-per-service and isolate databases; define data ownership through service boundaries; handle duplicated data and synchronization; query across services with API composition, CQRS and materialized views; evolve schemas and run migrations safely across services.

## 2.1 Database-per-Service Pattern

Each service owns its data and is the **only** component allowed to access its database directly. Other services go through its API or events.

```mermaid
flowchart TB
    O[order-service] --> ODB[(orders DB<br/>PostgreSQL)]
    P[payment-service] --> PDB[(payments DB<br/>PostgreSQL)]
    I[inventory-service] --> IDB[(inventory DB<br/>PostgreSQL)]
    C[catalog-service] --> CDB[(catalog DB<br/>MongoDB / Elasticsearch)]
    O -->|"API / events"| P
    O -->|"API / events"| I
    P -.-x|"NO direct access"| ODB
```

| Variant | Isolation | Cost |
| --- | --- | --- |
| Private tables per service in a shared database server | Low (enforced by permissions) | Lowest |
| Schema per service on a shared server | Medium | Low |
| Database (server/cluster) per service | High | Higher |

```sql
-- Schema-per-service with enforced permissions (PostgreSQL)
CREATE SCHEMA orders;
CREATE ROLE order_service LOGIN PASSWORD '...';
GRANT USAGE, CREATE ON SCHEMA orders TO order_service;
REVOKE ALL ON SCHEMA payments FROM order_service;   -- order-service can't touch payments
```

| Benefit | Drawback |
| --- | --- |
| Services evolve schemas independently | No joins across services |
| Choose the best database per service (polyglot persistence) | No ACID transactions across services |
| Failures and load isolated | Data duplication and synchronization |
| Clear ownership | More infrastructure to operate |

### Key takeaways

- Each service owns its data; others access it only via APIs or events.
- Isolation can be schemas, users or separate servers.
- You gain independence and lose cross-service joins and transactions.

---

## 2.2 Shared Database vs. Database-per-Service

```mermaid
flowchart LR
    subgraph shared["Shared database (anti-pattern for microservices)"]
        O1[order-service] --> SDB[(shop DB)]
        P1[payment-service] --> SDB
        I1[inventory-service] --> SDB
    end
    subgraph own["Database per service"]
        O2[order-service] --> D1[(orders)]
        P2[payment-service] --> D2[(payments)]
        I2[inventory-service] --> D3[(inventory)]
    end
```

| Criterion | Shared database | Database per service |
| --- | --- | --- |
| Cross-service transactions | Easy (one ACID transaction) | Not available; use sagas |
| Joins and reporting | Easy SQL joins | API composition, CQRS, data warehouse |
| Schema changes | Coordinated across teams; risky | Local to one service |
| Coupling | High: hidden contract via tables | Low: explicit API/event contracts |
| Independent deployment | Hard | Easy |
| Scaling | One database bottleneck | Per service |
| Failure isolation | One DB outage breaks everything | Contained |
| Technology choice | One engine | Polyglot |

A shared database is acceptable for a **modular monolith** or during migration (with strict ownership of tables per module), but it defeats the purpose of independently deployable services.

### Key takeaways

- Shared databases give easy transactions and joins but couple services tightly.
- Database-per-service enables independence at the cost of distributed data management.
- Shared databases can be a temporary step during migration.

---

## 2.3 Database Isolation Between Microservices

Isolation must be **enforced**, not just agreed.

| Level | Enforcement |
| --- | --- |
| Credentials | Each service has its own DB user with access only to its schema |
| Network | Kubernetes NetworkPolicies / security groups: only order-service pods reach the orders DB |
| Separate instances | Separate managed database instances or clusters |
| No cross-schema foreign keys | References between services are plain IDs |
| No shared stored procedures or triggers across services | Logic stays in the owning service |

```yaml
# NetworkPolicy: only order-service may reach the orders database
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: orders-db-access
spec:
  podSelector:
    matchLabels: { app: orders-db }
  ingress:
    - from:
        - podSelector:
            matchLabels: { app: order-service }
      ports:
        - port: 5432
```

```java
// Cross-service reference: just an ID, no foreign key, no JPA relationship
@Entity
public class Order {
    @Id private UUID id;
    private UUID customerId;          // owned by customer-service: NOT @ManyToOne Customer
    private String paymentId;         // owned by payment-service
}
```

Reporting and analytics needing data from many services should use a **separate analytical store** (data warehouse/lakehouse fed by CDC or events), never direct queries into service databases.

### Key takeaways

- Enforce isolation with credentials, network policies and separate instances.
- Reference other services' data by ID only, without foreign keys.
- Feed analytics from events or CDC, not direct database access.

---

## 2.4 Data Ownership and Service Boundaries

Every piece of data has exactly **one owner**: the service that creates it, enforces its rules and is the source of truth.

| Data | Owner | Others hold |
| --- | --- | --- |
| Product name, description, price | catalog-service | Copies (snapshot at order time) |
| Stock levels and reservations | inventory-service | Nothing, or approximate availability |
| Order and its lines | order-service | Order ID references |
| Payment, refunds | payment-service | Payment ID, status copies |
| Shipment and tracking | shipping-service | Tracking number copies |
| Customer profile | customer-service | Name/email copies for notifications |

### Finding boundaries with Domain-Driven Design

| DDD concept | Meaning | Example |
| --- | --- | --- |
| Bounded context | Area where a model and its language are consistent | Ordering, Payments, Inventory |
| Aggregate | Cluster of objects changed together within one transaction | `Order` with `OrderLines` |
| Context map | How contexts relate | Ordering is downstream of Catalog |

**Rule:** a transaction should change only one aggregate in one service. If two pieces of data must always change atomically together, they probably belong to the same service.

```mermaid
flowchart LR
    subgraph catalog["Catalog context"]
        P1["Product<br/>sku, name, description, list price"]
    end
    subgraph ordering["Ordering context"]
        P2["OrderLine<br/>sku, name at order time, unit price paid"]
    end
    subgraph inventory["Inventory context"]
        P3["StockItem<br/>sku, on hand, reserved"]
    end
    catalog -->|ProductPriceChanged| ordering
```

The same real-world "product" appears as **different models** in each context, each holding only what that context needs.

### Key takeaways

- Each data item has one owning service and source of truth.
- Use bounded contexts and aggregates to draw boundaries.
- Data that must change atomically together usually belongs in one service.

---

## 2.5 Distributed Data Management

With data split across services, you need explicit strategies for:

| Problem | Solution | Part |
| --- | --- | --- |
| Changing data in several services consistently | Saga | 4 |
| Saving data and publishing an event atomically | Transactional outbox | 6 |
| Reading data owned by others | API composition, replicated data, CQRS | 2, 9 |
| Keeping copies up to date | Events, CDC | 6, 8, 12 |
| Handling duplicates and reordering | Idempotency, versioning | 7, 8 |
| Preventing conflicting concurrent updates | Locking, optimistic concurrency | 11 |
| Detecting and fixing drift | Reconciliation | 14 |

```mermaid
flowchart LR
    CMD["Command: place order"] --> SAGA["Saga across services"]
    SAGA --> OUT["Outbox: reliable events"]
    OUT --> EV["Events on Kafka"]
    EV --> RM["Read models / copies<br/>updated by consumers"]
    RM --> Q["Queries without<br/>cross-service joins"]
    EV --> REC["Reconciliation jobs<br/>detect drift"]
```

### Key takeaways

- Distributed data management combines sagas, outbox, events, read models and reconciliation.
- Each pattern addresses a specific consequence of splitting data.
- Most real systems use several of them together.

---

## 2.6 Data Duplication Across Services

Copying data between services is **normal and intentional** in microservices. It trades storage and freshness for autonomy and performance.

| Reason to duplicate | Example |
| --- | --- |
| Historical snapshot | Order stores the price **at purchase time**, not a live link to the catalog price |
| Autonomy | shipping-service keeps the delivery address so it works when customer-service is down |
| Performance | notification-service stores customer email to avoid calls per message |
| Query needs | Search service holds denormalized product documents |

```java
// Snapshot: correct to duplicate, the order must not change when the catalog changes later
@Embeddable
public record OrderLine(String sku, String productName, BigDecimal unitPrice, int quantity) { }

// Replica: copy that should follow the owner via events
@Entity
public class CustomerContact {          // inside notification-service
    @Id UUID customerId;
    String email;
    String preferredLanguage;
    long sourceVersion;                 // version from customer-service, to ignore stale updates
}
```

| Kind of copy | Updated? | Example |
| --- | --- | --- |
| Snapshot | Never (intentionally frozen) | Price on an order line |
| Replica / cache | Yes, from owner's events | Customer email in notification-service |
| Derived view | Rebuilt from events | Order history read model |

Rules: copy only what you need, record the source version, never let copies be modified by non-owners, and know how stale is acceptable.

### Key takeaways

- Data duplication is a deliberate microservices technique.
- Distinguish frozen snapshots from replicas that follow the owner.
- Copy minimal fields, track source versions and never edit copies locally.

---

## 2.7 Data Synchronization

How copies stay in sync with the owner:

| Mechanism | How | Freshness | Coupling |
| --- | --- | --- | --- |
| Synchronous API call on demand | Fetch when needed | Fresh | High (runtime dependency) |
| Domain/integration events | Owner publishes `CustomerEmailChanged`; consumers update | Seconds | Low |
| Event-carried state transfer | Events contain the full new state | Seconds | Low |
| CDC (Debezium) | Stream database changes | Seconds | Medium (schema exposure unless outbox) |
| Periodic batch sync | Nightly export/import | Hours | Low |
| Cache with TTL | Re-fetch after expiry | TTL bound | Medium |

```java
// notification-service keeps its copy in sync from customer events
@KafkaListener(topics = "customer.events", groupId = "notification-service")
@Transactional
public void on(CustomerUpdated event) {
    CustomerContact contact = contacts.findById(event.customerId())
            .orElseGet(() -> new CustomerContact(event.customerId()));
    if (event.version() <= contact.getSourceVersion()) {
        return;                                    // stale or duplicate event: ignore
    }
    contact.update(event.email(), event.language(), event.version());
    contacts.save(contact);
}
```

```mermaid
sequenceDiagram
    participant CS as customer-service
    participant K as Kafka
    participant NS as notification-service
    CS->>CS: update email in DB + outbox (one transaction)
    CS->>K: CustomerUpdated v7
    K->>NS: CustomerUpdated v7
    NS->>NS: v7 > stored v6, so apply
    K->>NS: CustomerUpdated v6 (late duplicate)
    NS->>NS: v6 <= v7, so ignore
```

### Key takeaways

- Synchronize copies with events, CDC, API calls, batches or TTL caches.
- Events give low coupling with seconds of delay.
- Version numbers make updates idempotent and order-safe.

---

## 2.8 Cross-Service Data Queries

Without joins across databases, a query like "show my orders with product images, payment status and tracking" needs another approach.

| Approach | How | Best for |
| --- | --- | --- |
| **API composition** | A composer calls several services and joins in memory | Simple queries, small result sets |
| **CQRS read model / materialized view** | A service subscribes to events and maintains a pre-joined view | Complex, frequent, or large queries |
| **Data replication into the querying service** | Store needed fields locally | Queries mainly about one service's data plus a few foreign fields |
| **Search index** | Events feed Elasticsearch/OpenSearch | Full-text and faceted search |
| **Data warehouse/lakehouse** | CDC/events into analytics store | Reporting, BI, ad-hoc analysis |

```mermaid
flowchart TB
    Q{"What kind of query?"} -->|"few services, small results"| AC[API Composition]
    Q -->|"frequent, complex, needs filtering/sorting across data"| CQ[CQRS read model]
    Q -->|"text search, facets"| SI[Search index]
    Q -->|"analytics, reports"| DW[Data warehouse]
```

### Key takeaways

- Cross-service queries can't use SQL joins.
- Choose API composition for simple cases and read models for complex ones.
- Use search indexes and warehouses for search and analytics.

---

## 2.9 API Composition Pattern

An **API composer** (a service, BFF or gateway) queries the owning services and combines results in memory.

```mermaid
sequenceDiagram
    participant C as Client
    participant BFF as order-details BFF
    participant O as order-service
    participant P as payment-service
    participant S as shipping-service
    C->>BFF: GET /orders/981/details
    BFF->>O: GET /orders/981
    O-->>BFF: order + lines
    par in parallel
        BFF->>P: GET /payments?orderId=981
        BFF->>S: GET /shipments?orderId=981
    end
    P-->>BFF: payment status
    S-->>BFF: tracking info
    BFF-->>C: combined OrderDetails
```

```java
@Service
public class OrderDetailsComposer {
    private final OrderClient orders;
    private final PaymentClient payments;
    private final ShippingClient shipping;

    public OrderDetailsComposer(OrderClient orders, PaymentClient payments, ShippingClient shipping) {
        this.orders = orders; this.payments = payments; this.shipping = shipping;
    }

    public OrderDetails details(UUID orderId) throws Exception {
        OrderDto order = orders.get(orderId);                          // required: fail if unavailable

        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            Future<Optional<PaymentDto>> payment = executor.submit(() -> optional(() -> payments.byOrder(orderId)));
            Future<Optional<ShipmentDto>> shipment = executor.submit(() -> optional(() -> shipping.byOrder(orderId)));
            return new OrderDetails(order,
                    payment.get(2, TimeUnit.SECONDS).orElse(null),     // degrade: show "payment status unavailable"
                    shipment.get(2, TimeUnit.SECONDS).orElse(null));
        }
    }

    private static <T> Optional<T> optional(Callable<T> call) {
        try { return Optional.ofNullable(call.call()); }
        catch (Exception e) { return Optional.empty(); }               // partial result instead of total failure
    }
}
```

| Benefit | Drawback |
| --- | --- |
| Simple, always fresh | Latency of the slowest call |
| No extra storage | Availability depends on several services |
| Easy to implement | In-memory joins of large data sets are inefficient |
| | Filtering/sorting across services (e.g. "orders where payment failed, sorted by amount") is hard |

### Key takeaways

- API composition queries owners and joins results in memory.
- Call in parallel, set timeouts and return partial results when optional data fails.
- Use it for simple queries; switch to read models for large or complex ones.

---

## 2.10 CQRS Pattern (Overview)

**Command Query Responsibility Segregation** separates the model that **changes** data from the model(s) that **read** it. For cross-service queries, a query service builds its own denormalized view from events.

```mermaid
flowchart LR
    O[order-service] -->|OrderPlaced| K[(Kafka)]
    P[payment-service] -->|PaymentCompleted| K
    S[shipping-service] -->|ShipmentDispatched| K
    K --> QS["order-history-service<br/>(query side)"]
    QS --> V[(order_history view<br/>pre-joined)]
    C[Client] -->|GET /my-orders| QS
```

Part 9 covers CQRS in depth.

### Key takeaways

- CQRS separates write models from read models.
- A query service can build a pre-joined view from other services' events.
- It solves complex cross-service queries at the cost of eventual consistency.

---

## 2.11 Materialized Views

A **materialized view** is a precomputed, stored query result, kept up to date as source data changes.

| Kind | Example |
| --- | --- |
| Database materialized view | `CREATE MATERIALIZED VIEW` within one database (refreshed periodically) |
| Event-driven materialized view | A table/document maintained by a consumer from events of several services |

```sql
-- Event-driven view in order-history-service
CREATE TABLE order_history_view (
    order_id        UUID PRIMARY KEY,
    customer_id     UUID NOT NULL,
    placed_at       TIMESTAMPTZ NOT NULL,
    total           NUMERIC(12,2) NOT NULL,
    order_status    TEXT NOT NULL,
    payment_status  TEXT,
    tracking_number TEXT,
    last_event_id   UUID,
    updated_at      TIMESTAMPTZ NOT NULL
);
CREATE INDEX ON order_history_view (customer_id, placed_at DESC);
```

```java
@Component
public class OrderHistoryProjector {
    private final JdbcClient jdbc;
    public OrderHistoryProjector(JdbcClient jdbc) { this.jdbc = jdbc; }

    @KafkaListener(topics = "order.events", groupId = "order-history")
    public void onOrderPlaced(OrderPlaced e) {
        jdbc.sql("""
            INSERT INTO order_history_view (order_id, customer_id, placed_at, total, order_status, updated_at)
            VALUES (:id, :customer, :placedAt, :total, 'PLACED', now())
            ON CONFLICT (order_id) DO NOTHING
            """)
            .param("id", e.orderId()).param("customer", e.customerId())
            .param("placedAt", e.placedAt()).param("total", e.total())
            .update();
    }

    @KafkaListener(topics = "payment.events", groupId = "order-history")
    public void onPaymentCompleted(PaymentCompleted e) {
        jdbc.sql("UPDATE order_history_view SET payment_status = 'PAID', updated_at = now() WHERE order_id = :id")
            .param("id", e.orderId()).update();
        // if the order row doesn't exist yet (events out of order), see section 8.10 for handling
    }
}
```

| Benefit | Cost |
| --- | --- |
| Fast reads, shaped for the UI | Eventual consistency |
| No runtime dependency on source services | Extra storage and code |
| Can be rebuilt by replaying events | Must handle ordering and duplicates |

### Key takeaways

- Materialized views precompute query results for fast reads.
- Event-driven views combine data from many services.
- They can be rebuilt from events; consumers must be idempotent and order-aware.

---

## 2.12 Database Schema Evolution

Each service changes its schema independently, but changes must not break **running code** (old and new versions during rollout) or **consumers** of its data (events, CDC).

| Change | Safe? | How to do it safely |
| --- | --- | --- |
| Add nullable column / column with default | ✓ | Directly |
| Add table | ✓ | Directly |
| Add index | ✓ (use `CREATE INDEX CONCURRENTLY` in PostgreSQL) | Avoid locking big tables |
| Rename column | ✗ | Expand/contract: add new, dual-write, backfill, switch reads, drop old |
| Drop column | ✗ (old code still reads it) | Stop using it first, drop in a later release |
| Change type | ✗ | New column + backfill |
| Add NOT NULL constraint | Careful | Backfill first; in PostgreSQL add `CHECK ... NOT VALID` then `VALIDATE` |

### Expand/contract (parallel change)

```mermaid
flowchart LR
    E1["1 Expand<br/>add column shipping_address_json"] --> E2["2 Deploy code that writes BOTH<br/>old and new columns"]
    E2 --> E3["3 Backfill<br/>copy old data to new column"]
    E3 --> E4["4 Deploy code that READS new column"]
    E4 --> E5["5 Stop writing old column"]
    E5 --> E6["6 Contract<br/>drop old columns"]
```

Each step is a separate deployment, so at every moment the running versions work with the schema.

### Key takeaways

- Schema changes must work with old and new code during rollouts.
- Additive changes are safe; renames, drops and type changes need expand/contract.
- Don't expose internal schemas to other services, so they can evolve freely.

---

## 2.13 Managing Database Migrations Across Services

```
order-service/src/main/resources/db/migration/
├── V1__create_orders.sql
├── V2__add_order_lines.sql
├── V3__add_shipping_address_json.sql        # expand
└── V5__drop_old_address_columns.sql         # contract (a later release)
```

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-flyway</artifactId>      <!-- Boot 4 -->
</dependency>
<dependency>
  <groupId>org.flywaydb</groupId>
  <artifactId>flyway-database-postgresql</artifactId>
</dependency>
```

| Practice | Why |
| --- | --- |
| Migrations live in the service's repository | Owned with the code |
| Versioned, immutable scripts (Flyway/Liquibase) | Reproducible history |
| Backward-compatible migrations only | Rolling deploys and rollbacks work |
| Run migrations before the new version takes traffic | Kubernetes init container/Job or on startup with one instance holding Flyway's lock |
| Long data backfills in batches, outside startup | Avoid slow startups and long locks |
| Lock timeout for DDL | `SET lock_timeout = '5s'` so migrations don't block production traffic |
| Test migrations against production-like data | Testcontainers with realistic volumes |
| Event schemas versioned separately from DB schema | Outbox decouples them (Part 6) |

```sql
-- V3__add_shipping_address_json.sql
SET lock_timeout = '5s';
ALTER TABLE orders ADD COLUMN shipping_address JSONB;
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_orders_customer ON orders (customer_id);
```

`CREATE INDEX CONCURRENTLY` can't run inside a transaction; in Flyway, put it in its own migration and mark it to run outside a transaction (Flyway detects some cases; otherwise use `executeInTransaction=false` script config).

### Cross-service changes

When a change spans services (e.g. a new field in an event that another service must use):

1. Producer adds the field (optional) and publishes it; consumers ignore it.
2. Consumers deploy code that uses it when present.
3. Producer makes it always present.
4. Never require lockstep deployments.

### Key takeaways

- Each service versions its own migrations with Flyway or Liquibase.
- Keep migrations backward compatible and lock-safe; backfill separately.
- Cross-service changes roll out in steps, never in lockstep.

---

## Part 2 exercises

1. Draw ShopSphere's data ownership map: which service owns customer, product, price, stock, order, payment and shipment data?
2. Implement `OrderDetailsComposer` with parallel calls, timeouts and partial results; test it with one service down.
3. Build an `order_history_view` projector from three topics; handle a payment event arriving before the order event.
4. Plan an expand/contract migration renaming `orders.address` to `orders.shipping_address` with zero downtime.

---

# Part 3: Distributed Transactions

**Learning objectives:** distinguish local and distributed transactions; understand ACID and transaction boundaries; explain 2PC and 3PC and their problems; know how Spring manages transactions and why `@Transactional` stops at service boundaries; analyze failure scenarios and design compensating transactions.

## 3.1 Introduction to Distributed Transactions

A **distributed transaction** is a transaction that updates data in **more than one** resource (databases, message brokers, services) and must succeed or fail as a whole.

```mermaid
flowchart LR
    T["Place order:<br/>must all succeed or none"] --> A["orders DB<br/>insert order"]
    T --> B["inventory DB<br/>reserve 2 mugs"]
    T --> C["payments DB<br/>charge 54.20 EUR"]
    T --> D["Kafka<br/>publish OrderPlaced"]
```

| Approach | Guarantee | Used in microservices? |
| --- | --- | --- |
| Distributed ACID transaction (2PC/XA) | Atomic across resources | Rarely |
| Saga with compensations | Eventually consistent, semantic atomicity | **Standard** |
| Outbox | Atomic "DB write + event" within one service | **Standard** |
| Distributed SQL database (Spanner, CockroachDB, YugabyteDB) | ACID across nodes of **one** database | Sometimes, within a service |

### Key takeaways

- Distributed transactions span multiple resources and must be all-or-nothing.
- Classic 2PC/XA is rare in microservices.
- Sagas plus outbox are the standard approach.

---

## 3.2 Local Transactions vs. Distributed Transactions

| | Local transaction | Distributed transaction |
| --- | --- | --- |
| Resources | One database | Several databases/brokers/services |
| Coordination | Database engine | External coordinator or saga |
| Performance | Fast | Slow (extra round trips, locks held longer) |
| Failure modes | Commit or rollback | Partial commits, in-doubt states, coordinator failures |
| Isolation | Database isolation levels | Usually none across services |
| Spring support | `@Transactional` with `DataSourceTransactionManager`/`JpaTransactionManager` | JTA (Atomikos, Narayana) or patterns |

```java
// Local transaction: one database, ACID
@Transactional
public void reserve(UUID orderId, List<OrderLine> lines) {
    for (OrderLine l : lines) {
        StockItem item = stock.findBySkuForUpdate(l.sku());
        item.reserve(l.quantity());                        // throws if insufficient
    }
    reservations.save(new Reservation(orderId, lines));    // all lines or none
}
```

**Design goal:** keep every transaction **local to one service and one database**, and coordinate across services with sagas and events.

### Key takeaways

- Local transactions touch one database and are fast and reliable.
- Distributed transactions add coordination, latency and new failure modes.
- Microservice design keeps transactions local and coordinates with patterns.

---

## 3.3 ACID Properties

| Property | Meaning | Example |
| --- | --- | --- |
| **Atomicity** | All operations succeed or none do | Order and its lines saved together |
| **Consistency** | Transactions move the database from one valid state to another (constraints hold) | Stock never negative (CHECK constraint) |
| **Isolation** | Concurrent transactions don't see each other's intermediate state (per isolation level) | Two buyers don't both take the last item |
| **Durability** | Committed data survives crashes | WAL flushed to disk before commit returns |

### Isolation levels and anomalies

| Level | Dirty read | Non-repeatable read | Phantom read | Lost update / write skew |
| --- | --- | --- | --- | --- |
| Read uncommitted | Possible (not in PostgreSQL) | Possible | Possible | Possible |
| **Read committed** (PostgreSQL default) | Prevented | Possible | Possible | Possible |
| Repeatable read (PostgreSQL: snapshot isolation) | Prevented | Prevented | Prevented in PG | Lost updates detected; write skew possible |
| Serializable | Prevented | Prevented | Prevented | Prevented |

```java
@Transactional(isolation = Isolation.SERIALIZABLE)        // strongest; may throw serialization failures → retry
public void transferLoyaltyPoints(UUID from, UUID to, int points) { /* ... */ }
```

### ACID vs BASE

| ACID | BASE |
| --- | --- |
| Atomic, Consistent, Isolated, Durable | **B**asically **A**vailable, **S**oft state, **E**ventually consistent |
| Within one database | Across distributed services |
| Pessimistic: prevent inconsistency | Optimistic: allow temporary inconsistency, converge later |

Sagas provide **ACD** across services (atomicity through compensation, consistency eventually, durability), but **not isolation**: other transactions can see intermediate states (section 4.8 covers countermeasures).

### Key takeaways

- ACID gives atomicity, consistency, isolation and durability within one database.
- Isolation levels trade anomalies for concurrency; PostgreSQL defaults to read committed.
- Across services, systems follow BASE; sagas lack isolation.

---

## 3.4 Transaction Boundaries

A **transaction boundary** defines where a transaction starts and ends: which operations must be atomic together.

| Rule | Why |
| --- | --- |
| One transaction = one aggregate in one service | Aggregates are consistency boundaries |
| Keep transactions short | Locks and connections are held during the transaction |
| No remote calls inside a database transaction | A slow call holds locks and connections; rollback can't undo the remote effect |
| Publish events via outbox in the same transaction | Atomic state change + event |
| Put boundaries on service-layer methods | Not in controllers or repositories |

```java
// BAD: remote call inside a DB transaction
@Transactional
public Order placeOrder(PlaceOrder cmd) {
    Order order = orders.save(Order.from(cmd));
    paymentClient.charge(order);             // HTTP call: holds DB connection + locks for seconds
    // if the commit fails afterwards, the customer was charged for an order that doesn't exist
    return order;
}

// GOOD: local transaction + event; payment happens asynchronously in a saga step
@Transactional
public Order placeOrder(PlaceOrder cmd) {
    Order order = orders.save(Order.pending(cmd));
    outbox.add(OrderEvents.placed(order));   // same transaction
    return order;
}
```

```mermaid
flowchart LR
    subgraph tx1["Tx 1: order-service"]
        A[save order PENDING] --> B[insert outbox event]
    end
    subgraph tx2["Tx 2: payment-service"]
        C[create payment] --> D[insert outbox event]
    end
    subgraph tx3["Tx 3: order-service"]
        E[mark order CONFIRMED]
    end
    tx1 -->|OrderPlaced| tx2 -->|PaymentCompleted| tx3
```

### Key takeaways

- Draw transaction boundaries around one aggregate in one service.
- Never make remote calls inside a database transaction.
- Chain local transactions with events to span services.

---

## 3.5 Challenges of Maintaining Transactions Across Services

| Challenge | Explanation |
| --- | --- |
| No shared transaction manager | Each service has its own database and connection |
| Heterogeneous resources | PostgreSQL, MongoDB, Kafka, third-party APIs (Stripe) don't share a protocol |
| Third-party APIs aren't transactional | You can't "roll back" an email or a card charge; you must refund |
| Locks across services | Holding locks across network calls kills throughput and availability |
| Availability | 2PC needs all participants available; one down blocks everyone |
| Latency | Extra round trips and waiting for the slowest participant |
| Coupling | All participants must implement the same protocol |
| Failure ambiguity | Timeouts leave participants unsure of the outcome |
| Isolation | Intermediate states are visible in other services |

```mermaid
sequenceDiagram
    participant O as order-service
    participant I as inventory-service
    participant P as payment-service (Stripe)
    O->>O: save order
    O->>I: reserve stock
    I-->>O: reserved
    O->>P: charge card
    P--xO: timeout
    Note over O: order saved, stock reserved, payment unknown
    Note over O: can't roll back inventory DB from here
```

### Key takeaways

- There's no shared transaction manager across services and third-party APIs.
- Locking across services hurts throughput and availability.
- Partial results and ambiguous outcomes must be handled explicitly.

---

## 3.6 Two-Phase Commit (2PC)

**Two-phase commit** is a protocol where a **coordinator** asks all **participants** to prepare, then tells them all to commit or abort.

```mermaid
sequenceDiagram
    participant TC as Coordinator
    participant A as Orders DB
    participant B as Inventory DB
    Note over TC,B: Phase 1: prepare (voting)
    TC->>A: PREPARE
    TC->>B: PREPARE
    A-->>TC: YES (changes durable, locks held)
    B-->>TC: YES
    Note over TC,B: Phase 2: commit
    TC->>TC: write COMMIT decision to log
    TC->>A: COMMIT
    TC->>B: COMMIT
    A-->>TC: done
    B-->>TC: done
```

If any participant votes NO (or times out), the coordinator sends ABORT to all.

### PostgreSQL prepared transactions (2PC building block)

```sql
-- requires max_prepared_transactions > 0
BEGIN;
UPDATE stock SET reserved = reserved + 2 WHERE sku = 'MUG-1';
PREPARE TRANSACTION 'order-981-inventory';   -- phase 1: durable, locks held
-- later, after all participants prepared:
COMMIT PREPARED 'order-981-inventory';       -- phase 2
-- or: ROLLBACK PREPARED 'order-981-inventory';
```

### Problems

| Problem | Effect |
| --- | --- |
| **Blocking** | If the coordinator crashes after participants vote YES, they hold locks until it recovers ("in-doubt" transactions) |
| Availability | Every participant must be up; overall availability is the product of all |
| Latency | Two round trips plus forced log writes |
| Lock duration | Locks held across network round trips |
| Support | Kafka, most NoSQL stores and HTTP APIs don't support XA |
| Coordinator is a single point of failure | Needs its own replication |

### Key takeaways

- 2PC uses a prepare phase and a commit phase coordinated by a transaction manager.
- It provides atomicity but blocks when the coordinator fails.
- Poor availability, latency and limited support make it unsuitable for most microservices.

---

## 3.7 Three-Phase Commit (3PC) Overview

**Three-phase commit** adds a **pre-commit** phase so participants can make progress if the coordinator fails.

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant P as Participants
    C->>P: 1 CanCommit?
    P-->>C: Yes
    C->>P: 2 PreCommit
    P-->>C: Ack
    C->>P: 3 DoCommit
    P-->>C: HaveCommitted
```

| | 2PC | 3PC |
| --- | --- | --- |
| Phases | 2 | 3 |
| Blocking on coordinator failure | Yes | Not with bounded delays (participants can time out and decide) |
| Assumptions | Works with crash failures | Assumes no network partitions and bounded message delay |
| Practical use | Databases, XA | Almost none |

3PC fails under network partitions (some participants may commit while others abort), which are exactly the failures real networks have. Modern systems use **consensus algorithms** (Paxos, Raft) for agreement among replicas instead, as in Spanner, CockroachDB, etcd and Kafka's KRaft.

### Key takeaways

- 3PC adds a pre-commit phase to avoid blocking on coordinator failure.
- It's unsafe under network partitions and rarely used.
- Consensus protocols like Raft and Paxos replaced it in practice.

---

## 3.8 Distributed Transaction Coordinators

| Coordinator | Type | Notes |
| --- | --- | --- |
| JTA transaction managers: Narayana, Atomikos | XA/2PC in Java | Used with Spring via JTA; XA-capable resources only |
| Database-internal coordinators (Spanner, CockroachDB, YugabyteDB) | 2PC + consensus within one distributed database | Transparent ACID across shards |
| Seata (AT/TCC/Saga modes) | Distributed transaction framework | Popular in some ecosystems |
| Saga orchestrators: Temporal, Camunda/Zeebe, Conductor, AWS Step Functions | Workflow engines | Saga coordination, not ACID |
| Kafka transactions | Atomic writes across Kafka partitions + consumer offsets | Only within Kafka |

### TCC (Try-Confirm-Cancel)

A business-level 2PC variant: each service offers **try** (reserve), **confirm** and **cancel** operations.

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant I as inventory-service
    participant P as payment-service
    C->>I: try: reserve 2 mugs (expires in 15 min)
    C->>P: try: authorize 54.20 EUR
    I-->>C: reserved
    P-->>C: authorized
    C->>I: confirm reservation
    C->>P: capture payment
```

TCC avoids database locks by using **business reservations** with expiry, but every service must implement three operations, and confirm/cancel must be idempotent and retried until they succeed.

### Key takeaways

- XA coordinators like Narayana and Atomikos implement 2PC for XA resources.
- Distributed SQL databases coordinate internally with consensus.
- Workflow engines coordinate sagas; TCC uses business-level reservations.

---

## 3.9 Transaction Management in Spring

```mermaid
flowchart LR
    CALL[Caller] --> PROXY["Transactional proxy<br/>(AOP)"]
    PROXY -->|begin| TM["PlatformTransactionManager<br/>JpaTransactionManager"]
    PROXY --> SVC["OrderService.placeOrder"]
    SVC --> REPO["Repositories use the<br/>connection bound to the thread"]
    PROXY -->|"commit / rollback"| TM
```

| Feature | Usage |
| --- | --- |
| Declarative | `@Transactional` on service methods |
| Programmatic | `TransactionTemplate` |
| Propagation | `REQUIRED` (default), `REQUIRES_NEW`, `MANDATORY`, `NESTED`, `SUPPORTS`, `NOT_SUPPORTED`, `NEVER` |
| Rollback rules | Rolls back on unchecked exceptions by default; `rollbackFor` for checked ones |
| Read-only | `@Transactional(readOnly = true)` optimizes reads |
| Timeout | `@Transactional(timeout = 5)` |
| Events after commit | `@TransactionalEventListener(phase = AFTER_COMMIT)` |
| Kafka transactions | `KafkaTransactionManager`, `executeInTransaction` |

```java
@Service
public class OrderService {
    private final OrderRepository orders;
    private final OutboxRepository outbox;
    private final TransactionTemplate tx;

    public OrderService(OrderRepository orders, OutboxRepository outbox, PlatformTransactionManager tm) {
        this.orders = orders; this.outbox = outbox;
        this.tx = new TransactionTemplate(tm);
    }

    @Transactional
    public Order place(PlaceOrder cmd) {
        Order order = orders.save(Order.pending(cmd));
        outbox.save(OutboxEvent.of("Order", order.getId(), "OrderPlaced", OrderPlaced.from(order)));
        return order;
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)     // separate tx: audit survives caller rollback
    public void audit(String action) { /* ... */ }

    public void programmatic(UUID id) {
        tx.executeWithoutResult(status -> {
            Order o = orders.findById(id).orElseThrow();
            o.cancel();
        });
    }
}
```

### Key takeaways

- Spring manages transactions with proxies and a `PlatformTransactionManager`.
- Propagation, rollback rules, timeouts and read-only flags are configurable.
- `TransactionTemplate` provides programmatic control.

---

## 3.10 Spring @Transactional Limitations in Microservices

| Limitation | Why | Consequence |
| --- | --- | --- |
| Only covers resources bound to the transaction manager | HTTP calls, other services' DBs aren't enlisted | Remote effects aren't rolled back |
| Database and Kafka are separate resources | `JpaTransactionManager` doesn't include Kafka sends | Dual-write problem (Part 6) |
| Proxy-based | Self-invocation, private methods aren't transactional | Silent loss of transactional behavior |
| Thread-bound | Work on other threads (`@Async`, `CompletableFuture`) isn't in the transaction | Partial commits |
| Rollback doesn't undo side effects | Emails sent, files written, API calls made | Need compensations |
| Holding transactions during remote calls | Connection pool exhaustion | Outages under load |

```java
@Transactional
public void placeOrder(PlaceOrder cmd) {
    Order o = orders.save(Order.pending(cmd));
    kafkaTemplate.send("order.events", o.getId().toString(), OrderPlaced.from(o));   // sent immediately
    if (cmd.items().size() > 50) throw new TooManyItemsException();
    // DB rolls back, but the OrderPlaced event is already in Kafka: phantom order downstream
}
```

### Chained "best effort" transaction managers

Spring's old `ChainedTransactionManager` (commit DB, then Kafka) was deprecated because it can't guarantee atomicity: if the second commit fails after the first succeeded, data is inconsistent. Use the outbox pattern instead.

### Key takeaways

- `@Transactional` covers only one transaction manager's resources.
- It can't roll back remote calls, Kafka sends or other side effects.
- Use outbox for DB + events and sagas for cross-service changes.

---

## 3.11 Distributed Transaction Failure Scenarios

Placing an order: create order → reserve stock → charge payment → confirm order.

| Failure point | Resulting state | Required handling |
| --- | --- | --- |
| order-service crashes before saving | Nothing happened | Client retries (with idempotency key) |
| Order saved, event never published | Order stuck PENDING | Outbox guarantees publishing |
| Inventory reservation fails (out of stock) | Order PENDING, nothing reserved | Reject order |
| Stock reserved, payment declined | Stock held for a dead order | Compensate: release stock, reject order |
| Payment call times out | Unknown if charged | Query payment status by idempotency key; retry safely |
| Payment succeeded, confirmation event lost | Customer charged, order PENDING | Reliable messaging + timeout watchdog + reconciliation |
| Duplicate `PaymentCompleted` delivered | Order confirmed twice, two emails | Idempotent consumers |
| Compensation fails (inventory down) | Stock stays reserved | Retry compensation until success; alert; reservations with expiry |
| Events arrive out of order | `OrderCancelled` before `OrderPlaced` processed | Versioning, state machine guards |

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> STOCK_RESERVED: StockReserved
    PENDING --> REJECTED: OutOfStock
    STOCK_RESERVED --> CONFIRMED: PaymentCompleted
    STOCK_RESERVED --> CANCELLING: PaymentFailed
    CANCELLING --> REJECTED: StockReleased
    PENDING --> TIMED_OUT: no progress in 15 min
    TIMED_OUT --> REJECTED: compensations done
    CONFIRMED --> [*]
    REJECTED --> [*]
```

### Key takeaways

- Every step can fail before, during or after its effect.
- Timeouts leave unknown outcomes that need status queries and idempotent retries.
- Model the process as a state machine with explicit failure and timeout states.

---

## 3.12 Compensation Transactions

A **compensating transaction** semantically undoes the effect of an earlier completed step. It's not a database rollback; it's a new business operation.

| Forward action | Compensation |
| --- | --- |
| Reserve stock | Release reservation |
| Authorize payment | Void authorization |
| Capture payment | Refund |
| Create shipment | Cancel shipment (if not yet dispatched) |
| Send confirmation email | Send cancellation email (can't unsend) |
| Award loyalty points | Deduct points |

```java
@Service
public class InventoryService {

    @Transactional
    public void reserve(UUID orderId, List<OrderLine> lines) { /* forward */ }

    @Transactional
    public void releaseReservation(UUID orderId) {             // compensation
        reservations.findByOrderId(orderId).ifPresent(r -> {
            if (r.getStatus() == ReservationStatus.RELEASED) return;   // idempotent
            r.getLines().forEach(l -> stock.findBySku(l.sku()).release(l.quantity()));
            r.markReleased();
        });
    }
}
```

| Property | Requirement |
| --- | --- |
| Idempotent | May be executed more than once |
| Retryable until success | Compensations must eventually succeed |
| Commutative where possible | Works even if the forward action arrives late (handle "release before reserve") |
| Recorded | Persist that compensation happened |
| Semantic | Business meaning, may differ from exact undo (refund fee, cancellation email) |

### Pivot transactions

Some steps can't be compensated (shipping a parcel, sending money abroad). Order steps so that **compensatable** steps come first, then the **pivot** (point of no return), then **retryable** steps that must eventually succeed.

```mermaid
flowchart LR
    C1["Compensatable<br/>create order, reserve stock,<br/>authorize payment"] --> PIV["Pivot<br/>capture payment"]
    PIV --> R1["Retryable<br/>confirm order, create shipment,<br/>send email"]
```

### Key takeaways

- Compensations are new business operations that semantically undo earlier steps.
- They must be idempotent, retryable and recorded.
- Order steps as compensatable, pivot, then retryable.

---

## Part 3 exercises

1. Write a `@Transactional` method that sends a Kafka message and then throws; observe the phantom event. Fix it with an outbox.
2. Use PostgreSQL `PREPARE TRANSACTION` across two databases manually, then kill the "coordinator" between phases and inspect `pg_prepared_xacts`.
3. Draw the state machine for ShopSphere checkout including timeouts and compensations.
4. List compensations for each checkout step and identify the pivot transaction.

---

# Part 4: Saga Pattern

**Learning objectives:** explain why sagas are needed; design long-running transactions as sagas; implement orchestration and choreography; define participants and compensations; handle failures, retries and recovery; build sagas with Spring Boot and Kafka/RabbitMQ; monitor saga execution.

## 4.1 Introduction to the Saga Pattern

A **saga** is a sequence of **local transactions**, one per service. Each local transaction updates its database and publishes an event or message triggering the next step. If a step fails, the saga runs **compensating transactions** for the steps already completed.

The pattern was described by Hector Garcia-Molina and Kenneth Salem in 1987 for long-lived database transactions.

```mermaid
flowchart LR
    T1["T1 create order<br/>(order-service)"] --> T2["T2 reserve stock<br/>(inventory-service)"]
    T2 --> T3["T3 charge payment<br/>(payment-service)"]
    T3 --> T4["T4 confirm order<br/>(order-service)"]
    T3 -.->|fails| C2["C2 release stock"]
    C2 -.-> C1["C1 reject order"]
```

| Term | Meaning |
| --- | --- |
| Local transaction (Ti) | ACID transaction in one service |
| Compensating transaction (Ci) | Semantically undoes Ti |
| Saga execution coordinator | Logic deciding the next step (orchestrator or distributed in events) |
| Saga log | Persistent state of the saga |

### Key takeaways

- A saga is a chain of local transactions with compensations for failures.
- Each step is ACID locally; the whole saga is eventually consistent.
- Sagas replace distributed ACID transactions in microservices.

---

## 4.2 Why Saga is Needed

| Need | Why not 2PC | Saga answer |
| --- | --- | --- |
| Atomic outcome across services | 2PC blocks and needs XA everywhere | Compensations give semantic atomicity |
| High availability | 2PC requires all participants online | Each step runs when its service is available |
| Heterogeneous resources | Kafka, NoSQL, SaaS APIs don't do XA | Any service with a local transaction works |
| Long-running processes | Can't hold locks for minutes or days | No cross-service locks |
| Loose coupling | 2PC couples services to a protocol | Services communicate with events/commands |

### Key takeaways

- Sagas provide atomic outcomes without distributed locks.
- They work with any technology and tolerate temporary unavailability.
- They support long-running processes that 2PC can't.

---

## 4.3 Understanding Long-Running Transactions

Business processes often take **minutes, hours or days**: waiting for payment confirmation (3-D Secure), manual fraud review, warehouse picking, delivery.

| Process | Duration |
| --- | --- |
| Card payment with 3-D Secure | Seconds to minutes (user interaction) |
| Bank transfer payment | Days |
| Fraud manual review | Hours |
| Order fulfillment | Days |
| Return and refund | Weeks |

Holding database locks for that long is impossible. Long-running transactions need:

| Requirement | Technique |
| --- | --- |
| Persisted state between steps | Saga state table / workflow engine |
| Timeouts | Scheduled checks, deadlines per step |
| Resumability after crashes | State machine + reliable messaging |
| Visibility of intermediate states | Explicit statuses (`PAYMENT_PENDING`) |
| Business reservations instead of locks | Stock reserved for 15 minutes |
| Human tasks | Workflow engines (Camunda, Temporal signals) |

```java
@Entity
public class StockReservation {
    @Id UUID id;
    UUID orderId;
    Instant expiresAt;                        // semantic lock with expiry
    @Enumerated(EnumType.STRING) ReservationStatus status;   // ACTIVE, CONFIRMED, RELEASED, EXPIRED
}

@Scheduled(fixedDelay = 60_000)
@Transactional
public void expireReservations() {
    reservations.findExpired(Instant.now(clock), 500).forEach(r -> {
        r.expire();                                           // releases stock
        outbox.save(OutboxEvent.of("Reservation", r.getOrderId(), "ReservationExpired", new ReservationExpired(r.getOrderId())));
    });
}
```

### Key takeaways

- Business transactions can last far longer than database transactions allow.
- Persist saga state, use reservations with expiry and timeouts.
- Expose intermediate states explicitly.

---

## 4.4 Saga Architecture

```mermaid
flowchart TB
    subgraph saga["Saga building blocks"]
        SD["Saga definition<br/>steps, compensations, order"]
        SS["Saga state store<br/>current step, data, status"]
        MSG["Messaging<br/>commands, events, replies (reliable)"]
        PART["Participants<br/>local transaction + compensation handlers"]
        TO["Timeout / recovery<br/>scheduler, reconciler"]
    end
    SD --> SS
    SS --> MSG
    MSG --> PART
    PART --> MSG
    TO --> SS
```

| Component | Responsibility |
| --- | --- |
| Saga definition | Steps, their compensations, success and failure transitions |
| State store | Current state, so the saga survives restarts |
| Messaging | Reliable delivery (outbox + broker), correlation by saga ID |
| Participants | Perform local transactions, publish outcomes |
| Timeouts | Detect stuck sagas |
| Observability | Traces, metrics, saga status queries |

Two ways to coordinate:

| Style | Coordination |
| --- | --- |
| **Orchestration** | A central orchestrator tells participants what to do |
| **Choreography** | Participants react to each other's events; no central controller |

### Key takeaways

- Sagas need definitions, durable state, reliable messaging, participants and timeouts.
- Coordination is either orchestrated or choreographed.
- Correlate all messages by saga or order ID.

---

## 4.5 Saga Orchestration

A **saga orchestrator** sends **commands** to participants and reacts to their **replies**, driving a state machine.

```mermaid
sequenceDiagram
    participant O as Order saga orchestrator
    participant I as inventory-service
    participant P as payment-service
    participant S as shipping-service
    O->>O: create saga, state STARTED
    O->>I: ReserveStock command
    I-->>O: StockReserved reply
    O->>P: ChargePayment command
    P-->>O: PaymentFailed reply
    Note over O: failure: compensate completed steps in reverse
    O->>I: ReleaseStock command
    I-->>O: StockReleased reply
    O->>O: state REJECTED, mark order rejected
```

| Benefit | Drawback |
| --- | --- |
| Logic in one place: easy to understand and change | Orchestrator can become a "god service" |
| Clear state and status | Extra component to build and run |
| Easier to add timeouts and compensations | Participants depend on command contracts |
| No cyclic dependencies between services | |

Orchestrators can be **custom code** (state table + messaging) or a **workflow engine** (Temporal, Camunda 8/Zeebe, Netflix/Orkes Conductor, AWS Step Functions).

### Key takeaways

- An orchestrator sends commands and drives the saga state machine.
- It centralizes flow, state and compensation logic.
- Implement it with custom code or a workflow engine.

---

## 4.6 Saga Choreography

In **choreography**, each service listens for events and decides what to do next. No component knows the whole flow.

```mermaid
sequenceDiagram
    participant O as order-service
    participant K as Kafka
    participant I as inventory-service
    participant P as payment-service
    O->>K: OrderPlaced
    K->>I: OrderPlaced
    I->>K: StockReserved
    K->>P: StockReserved
    P->>K: PaymentCompleted
    K->>O: PaymentCompleted
    O->>O: confirm order
    Note over O,P: failure path
    P->>K: PaymentFailed
    K->>I: PaymentFailed, so release stock
    K->>O: PaymentFailed, so reject order
```

| Benefit | Drawback |
| --- | --- |
| Loose coupling, no central component | Flow is implicit, spread across services |
| Simple for few steps | Hard to understand and change for many steps |
| Services just publish facts | Risk of cyclic event dependencies |
| Natural for event-driven systems | Harder to track saga status and timeouts |

### Key takeaways

- Choreography uses events; each service reacts independently.
- It's simple and decoupled for short flows.
- The flow becomes hard to follow as steps grow.

---

## 4.7 Orchestration vs. Choreography

| Criterion | Orchestration | Choreography |
| --- | --- | --- |
| Flow visibility | Explicit in one place | Implicit across services |
| Coupling | Participants coupled to orchestrator commands | Services coupled to each other's events |
| Number of steps | Scales well to many steps | Best for 2–4 steps |
| Changing the flow | Change orchestrator | Change several services |
| Status tracking | Easy (orchestrator state) | Needs a separate tracker/read model |
| Timeouts | Natural | Each service must handle its own |
| Single point of failure | Orchestrator (mitigate with HA and persistence) | None |
| Testing | Orchestrator unit-testable | End-to-end tests needed |

```mermaid
flowchart TD
    Q1{More than 4 steps or<br/>complex branching?} -->|yes| ORCH[Orchestration]
    Q1 -->|no| Q2{Need central status,<br/>timeouts, human tasks?}
    Q2 -->|yes| ORCH
    Q2 -->|no| Q3{Services already publish<br/>domain events?}
    Q3 -->|yes| CHOR[Choreography]
    Q3 -->|no| ORCH
```

Hybrid designs are common: orchestrate the core checkout saga, while other services (notifications, analytics, loyalty) react to its events via choreography.

### Key takeaways

- Orchestration suits complex flows needing visibility and timeouts.
- Choreography suits short, simple flows with established events.
- Hybrid: orchestrate the core, choreograph side effects.

---

## 4.8 Saga Participants and Compensating Actions

Each participant exposes forward and compensating operations and replies with outcomes.

| Participant | Forward command | Success reply | Failure reply | Compensation |
| --- | --- | --- | --- | --- |
| order-service | `CreateOrder` | `OrderCreated` | — | `RejectOrder` |
| inventory-service | `ReserveStock` | `StockReserved` | `OutOfStock` | `ReleaseStock` |
| payment-service | `AuthorizePayment` | `PaymentAuthorized` | `PaymentDeclined` | `VoidAuthorization` |
| payment-service | `CapturePayment` (pivot) | `PaymentCaptured` | (retry) | `Refund` (business process) |
| shipping-service | `CreateShipment` | `ShipmentCreated` | (retry) | `CancelShipment` |

### Countermeasures for lack of isolation

Because sagas lack isolation, other transactions can see or change data mid-saga.

| Anomaly | Example | Countermeasure |
| --- | --- | --- |
| Dirty read | Analytics counts an order that's later rejected | **Semantic lock**: status `PENDING`; readers ignore or label pending data |
| Lost update | Customer edits order while saga cancels it | State machine rejects edits in `CANCELLING` |
| Fuzzy read | Two steps read different versions | **Reread value** / version checks before updating |
| Concurrent sagas on same data | Two orders reserve last item | Reservations in inventory (atomic local decrement) |

| Countermeasure | Description |
| --- | --- |
| Semantic lock | Flag a record as "in a saga" (`PENDING`, `APPROVAL_PENDING`) |
| Commutative updates | Operations that can be applied in any order (`credit`/`debit`) |
| Pessimistic view | Reorder steps to minimize business risk (reserve before charging) |
| Reread value | Check data hasn't changed before overwriting (optimistic locking) |
| Version file | Record operations to reorder them correctly |
| By value | Choose concurrency strategy by risk (high-value orders use stricter flow) |

### Key takeaways

- Participants expose forward commands, replies and compensations.
- Sagas lack isolation; use semantic locks, state guards and version checks.
- Order steps to minimize risk: reserve and authorize before capturing.

---

## 4.9 Transaction Rollback Through Compensation

When step *k* fails, the saga executes compensations for steps *k−1 … 1* in reverse order.

```mermaid
flowchart LR
    S1["1 create order ✓"] --> S2["2 reserve stock ✓"] --> S3["3 authorize payment ✓"] --> S4["4 create shipment ✗"]
    S4 -.-> C3["void authorization"] -.-> C2["release stock"] -.-> C1["reject order"]
```

```java
public enum CheckoutStep {
    CREATE_ORDER, RESERVE_STOCK, AUTHORIZE_PAYMENT, CAPTURE_PAYMENT, CREATE_SHIPMENT;

    public boolean compensatable() {
        return this != CAPTURE_PAYMENT && this != CREATE_SHIPMENT;   // after pivot: retry forward instead
    }
}

public List<CheckoutStep> compensationsFor(List<CheckoutStep> completed) {
    List<CheckoutStep> reversed = new ArrayList<>(completed);
    Collections.reverse(reversed);
    return reversed.stream().filter(CheckoutStep::compensatable).toList();
}
```

| Rule | Why |
| --- | --- |
| Compensate only completed steps | Undoing an unexecuted step is pointless (but must be harmless if it happens) |
| Reverse order | Dependencies are undone safely |
| Steps after the pivot are retried, not compensated | The point of no return has passed |
| Record each compensation | Recovery knows what's left |
| Compensations never "fail permanently" | Retry with backoff, then alert humans |

### Key takeaways

- On failure, compensate completed steps in reverse order.
- After the pivot, retry forward rather than compensate.
- Persist progress so compensation resumes after crashes.

---

## 4.10 Saga Failure Handling

| Failure | Handling |
| --- | --- |
| Business failure (out of stock, card declined) | Immediate compensation path |
| Transient technical failure (timeout, 503) | Retry the step with backoff (idempotently) |
| Participant down for long | Saga waits (messages queued); timeout eventually triggers compensation |
| Orchestrator crash | Resume from persisted state; replay pending commands idempotently |
| Lost message | Outbox + at-least-once delivery; timeout watchdog resends |
| Duplicate message | Idempotent participants (Part 7) |
| Compensation failure | Retry indefinitely with backoff; alert; manual intervention queue |
| Out-of-order replies | Correlate by saga ID and step; ignore replies for steps not awaited |

```mermaid
stateDiagram-v2
    [*] --> RESERVING_STOCK
    RESERVING_STOCK --> AUTHORIZING_PAYMENT: StockReserved
    RESERVING_STOCK --> REJECTED: OutOfStock
    RESERVING_STOCK --> COMPENSATING: timeout
    AUTHORIZING_PAYMENT --> CONFIRMED: PaymentAuthorized
    AUTHORIZING_PAYMENT --> COMPENSATING: PaymentDeclined
    AUTHORIZING_PAYMENT --> COMPENSATING: timeout
    COMPENSATING --> REJECTED: all compensations done
    COMPENSATING --> NEEDS_ATTENTION: compensation retries exhausted
    CONFIRMED --> [*]
    REJECTED --> [*]
```

A timed-out step may still complete later. Compensations must handle that: for example, if `StockReserved` arrives after the saga moved to `COMPENSATING`, the orchestrator immediately sends `ReleaseStock`.

### Key takeaways

- Distinguish business failures (compensate) from transient ones (retry).
- Persist state, use timeouts and correlate all replies.
- Compensation must eventually succeed; escalate to humans when it can't.

---

## 4.11 Retry and Recovery Mechanisms

| Mechanism | Where |
| --- | --- |
| Retry with exponential backoff and jitter | Saga step commands, HTTP calls |
| Kafka consumer retries (`DefaultErrorHandler`, `@RetryableTopic`) | Participants |
| Outbox republishing | Producers |
| Timeout watchdog | Orchestrator scheduled job |
| Resume on startup | Orchestrator loads non-terminal sagas |
| Dead-letter topic + replay | Poison messages (Part 14) |
| Manual intervention UI/endpoint | `NEEDS_ATTENTION` sagas |

```java
@Component
public class SagaWatchdog {
    private final SagaRepository sagas;
    private final CheckoutSagaOrchestrator orchestrator;
    private final Clock clock;

    public SagaWatchdog(SagaRepository sagas, CheckoutSagaOrchestrator orchestrator, Clock clock) {
        this.sagas = sagas; this.orchestrator = orchestrator; this.clock = clock;
    }

    @Scheduled(fixedDelay = 30_000)
    public void checkStuckSagas() {
        Instant now = Instant.now(clock);
        for (CheckoutSaga saga : sagas.findStepDeadlineBefore(now, 200)) {
            if (saga.getAttempts() < 5) {
                orchestrator.resendCurrentCommand(saga);        // idempotent resend
            } else {
                orchestrator.timeout(saga);                     // start compensation
            }
        }
    }
}
```

When several orchestrator instances run, the watchdog must not process the same saga twice: use `SELECT ... FOR UPDATE SKIP LOCKED` (section 11.6) or a scheduler lock (ShedLock).

### Key takeaways

- Retry transient failures with backoff; resend commands idempotently.
- A watchdog detects stuck sagas and triggers retries or compensation.
- Coordinate watchdogs across instances with row locks or ShedLock.

---

## 4.12 Implementing Saga with Spring Boot

An orchestrated checkout saga with a persisted state machine.

### Saga state

```java
@Entity
@Table(name = "checkout_saga")
public class CheckoutSaga {
    @Id private UUID id;                                   // = orderId for simplicity
    @Enumerated(EnumType.STRING) private SagaState state;
    private UUID customerId;
    private BigDecimal amount;
    private String paymentId;
    private Instant stepDeadline;
    private int attempts;
    @Version private long version;                         // optimistic locking for concurrent replies

    protected CheckoutSaga() { }

    public static CheckoutSaga start(UUID orderId, UUID customerId, BigDecimal amount, Instant now) {
        CheckoutSaga s = new CheckoutSaga();
        s.id = orderId; s.customerId = customerId; s.amount = amount;
        s.state = SagaState.RESERVING_STOCK;
        s.stepDeadline = now.plus(Duration.ofMinutes(2));
        return s;
    }

    public void moveTo(SagaState next, Instant now, Duration timeout) {
        if (!state.canMoveTo(next)) throw new IllegalStateException(state + " -> " + next);
        state = next; attempts = 0; stepDeadline = now.plus(timeout);
    }
    // getters...
}

public enum SagaState {
    RESERVING_STOCK, AUTHORIZING_PAYMENT, COMPENSATING_STOCK, CONFIRMED, REJECTED;

    boolean canMoveTo(SagaState next) {
        return switch (this) {
            case RESERVING_STOCK -> next == AUTHORIZING_PAYMENT || next == REJECTED || next == COMPENSATING_STOCK;
            case AUTHORIZING_PAYMENT -> next == CONFIRMED || next == COMPENSATING_STOCK;
            case COMPENSATING_STOCK -> next == REJECTED;
            case CONFIRMED, REJECTED -> false;
        };
    }
}
```

### Orchestrator

```java
@Service
public class CheckoutSagaOrchestrator {
    private final SagaRepository sagas;
    private final OrderRepository orders;
    private final OutboxRepository outbox;
    private final Clock clock;

    public CheckoutSagaOrchestrator(SagaRepository sagas, OrderRepository orders, OutboxRepository outbox, Clock clock) {
        this.sagas = sagas; this.orders = orders; this.outbox = outbox; this.clock = clock;
    }

    @Transactional
    public void start(Order order) {
        sagas.save(CheckoutSaga.start(order.getId(), order.getCustomerId(), order.total(), now()));
        send("inventory.commands", new ReserveStock(order.getId(), order.lines()));
    }

    @Transactional
    public void on(StockReserved reply) {
        CheckoutSaga saga = load(reply.orderId());
        if (saga.getState() != SagaState.RESERVING_STOCK) return;           // duplicate or late reply
        saga.moveTo(SagaState.AUTHORIZING_PAYMENT, now(), Duration.ofMinutes(5));
        send("payment.commands", new AuthorizePayment(saga.getId(), saga.getCustomerId(), saga.getAmount(),
                "checkout-" + saga.getId()));                              // idempotency key
    }

    @Transactional
    public void on(OutOfStock reply) {
        CheckoutSaga saga = load(reply.orderId());
        if (saga.getState() != SagaState.RESERVING_STOCK) return;
        saga.moveTo(SagaState.REJECTED, now(), Duration.ZERO);
        orders.findById(saga.getId()).orElseThrow().reject("OUT_OF_STOCK");
    }

    @Transactional
    public void on(PaymentAuthorized reply) {
        CheckoutSaga saga = load(reply.orderId());
        if (saga.getState() != SagaState.AUTHORIZING_PAYMENT) return;
        saga.moveTo(SagaState.CONFIRMED, now(), Duration.ZERO);
        orders.findById(saga.getId()).orElseThrow().confirm(reply.paymentId());
        send("inventory.commands", new ConfirmReservation(saga.getId()));
    }

    @Transactional
    public void on(PaymentDeclined reply) {
        CheckoutSaga saga = load(reply.orderId());
        if (saga.getState() != SagaState.AUTHORIZING_PAYMENT) return;
        saga.moveTo(SagaState.COMPENSATING_STOCK, now(), Duration.ofMinutes(5));
        send("inventory.commands", new ReleaseStock(saga.getId()));        // compensation
    }

    @Transactional
    public void on(StockReleased reply) {
        CheckoutSaga saga = load(reply.orderId());
        if (saga.getState() != SagaState.COMPENSATING_STOCK) return;
        saga.moveTo(SagaState.REJECTED, now(), Duration.ZERO);
        orders.findById(saga.getId()).orElseThrow().reject("PAYMENT_DECLINED");
    }

    private void send(String topic, Object command) {
        outbox.save(OutboxEvent.command(topic, command));                  // same transaction as state change
    }

    private CheckoutSaga load(UUID id) { return sagas.findById(id).orElseThrow(); }
    private Instant now() { return Instant.now(clock); }

    public void resendCurrentCommand(CheckoutSaga saga) { /* re-emit command for current state */ }
    public void timeout(CheckoutSaga saga) { /* move to compensation */ }
}
```

Key design points: the state change and outgoing command are saved in **one local transaction** (outbox); every handler checks the current state, so duplicate and late replies are harmless; `@Version` prevents two concurrent replies from both advancing the saga.

### Key takeaways

- Persist the saga state and emit commands through an outbox in one transaction.
- Guard each handler by state to ignore duplicates and late replies.
- Use optimistic locking to serialize concurrent replies.

---

## 4.13 Implementing Saga Using RabbitMQ or Kafka

### Topic/queue design

| Channel | Kafka topic | RabbitMQ | Key |
| --- | --- | --- | --- |
| Commands to inventory | `inventory.commands` | exchange `inventory.commands` → queue `inventory.commands.q` | `orderId` |
| Replies from inventory | `inventory.replies` | exchange `inventory.replies` → queue `order.saga.inventory-replies` | `orderId` |
| Commands to payment | `payment.commands` | ... | `orderId` |
| Domain events | `order.events` | topic exchange `order.events` | `orderId` |

Keying by `orderId` keeps all messages of one saga **in order** on the same Kafka partition.

### Participant with Kafka (inventory-service)

```java
@Component
public class InventoryCommandHandler {
    private final InventoryService inventory;
    private final ProcessedMessageRepository processed;
    private final OutboxRepository outbox;

    public InventoryCommandHandler(InventoryService inventory, ProcessedMessageRepository processed, OutboxRepository outbox) {
        this.inventory = inventory; this.processed = processed; this.outbox = outbox;
    }

    @KafkaListener(topics = "inventory.commands", groupId = "inventory-service")
    @Transactional
    public void handle(ConsumerRecord<String, InventoryCommand> record,
                       @Header("messageId") String messageId) {
        if (!processed.markProcessed(messageId, "inventory-service")) return;     // dedup (Part 7)

        switch (record.value()) {
            case ReserveStock cmd -> {
                try {
                    inventory.reserve(cmd.orderId(), cmd.lines());
                    outbox.save(OutboxEvent.reply("inventory.replies", new StockReserved(cmd.orderId())));
                } catch (InsufficientStockException e) {
                    outbox.save(OutboxEvent.reply("inventory.replies", new OutOfStock(cmd.orderId(), e.sku())));
                }
            }
            case ReleaseStock cmd -> {
                inventory.releaseReservation(cmd.orderId());                       // idempotent
                outbox.save(OutboxEvent.reply("inventory.replies", new StockReleased(cmd.orderId())));
            }
            case ConfirmReservation cmd -> inventory.confirm(cmd.orderId());
        }
    }
}
```

`InventoryCommand` is a sealed interface of records, so the `switch` is exhaustive.

### Orchestrator reply listener

```java
@Component
public class SagaReplyListener {
    private final CheckoutSagaOrchestrator orchestrator;
    public SagaReplyListener(CheckoutSagaOrchestrator orchestrator) { this.orchestrator = orchestrator; }

    @KafkaListener(topics = { "inventory.replies", "payment.replies" }, groupId = "order-saga")
    public void onReply(SagaReply reply) {
        switch (reply) {
            case StockReserved r -> orchestrator.on(r);
            case OutOfStock r -> orchestrator.on(r);
            case StockReleased r -> orchestrator.on(r);
            case PaymentAuthorized r -> orchestrator.on(r);
            case PaymentDeclined r -> orchestrator.on(r);
        }
    }
}
```

### Kafka consumer configuration

```yaml
spring:
  kafka:
    consumer:
      enable-auto-commit: false               # Spring commits after the listener succeeds
      auto-offset-reset: earliest
      isolation-level: read_committed          # ignore aborted transactional messages
      properties:
        spring.json.trusted.packages: "com.shopsphere.*"
    listener:
      ack-mode: record
```

```java
@Bean
DefaultErrorHandler kafkaErrorHandler(KafkaTemplate<Object, Object> template) {
    var recoverer = new DeadLetterPublishingRecoverer(template);         // → <topic>-dlt after retries
    var backoff = new ExponentialBackOffWithMaxRetries(5);
    backoff.setInitialInterval(500); backoff.setMultiplier(2.0); backoff.setMaxInterval(10_000);
    var handler = new DefaultErrorHandler(recoverer, backoff);
    handler.addNotRetryableExceptions(DeserializationException.class, ValidationException.class);
    return handler;
}
```

### RabbitMQ variant

```java
@RabbitListener(queues = "inventory.commands.q")
@Transactional
public void handle(ReserveStock cmd, @Header(AmqpHeaders.MESSAGE_ID) String messageId) { /* same logic */ }
```

With RabbitMQ, use quorum queues, publisher confirms, manual or auto acknowledgment after the transaction commits, and dead-letter exchanges for failures. The async messaging guide covers both brokers in detail.

### Key takeaways

- Use command, reply and event channels keyed by order ID.
- Participants deduplicate, run a local transaction and reply via outbox.
- Configure retries, DLTs and `read_committed` consumption.

---

## 4.14 Monitoring Saga Execution

| What to monitor | How |
| --- | --- |
| Sagas by state | Gauge: count of sagas per state |
| Duration | Timer from start to terminal state |
| Outcome rates | Counter: confirmed, rejected (by reason), compensated |
| Stuck sagas | Count of sagas past their step deadline |
| Compensation failures | Counter + alert; `NEEDS_ATTENTION` count |
| Per-step latency | Timer per step |
| End-to-end trace | Trace context propagated in message headers |
| Saga history | Audit table of transitions |

```java
@Component
public class SagaMetrics {
    public SagaMetrics(MeterRegistry registry, SagaRepository sagas) {
        for (SagaState state : SagaState.values()) {
            Gauge.builder("checkout.saga.active", () -> sagas.countByState(state))
                 .tag("state", state.name()).register(registry);
        }
        Gauge.builder("checkout.saga.stuck", () -> sagas.countByStepDeadlineBefore(Instant.now()))
             .register(registry);
    }
}
```

```sql
-- Saga transition history for debugging
CREATE TABLE saga_transition (
    saga_id     UUID NOT NULL,
    from_state  TEXT,
    to_state    TEXT NOT NULL,
    reason      TEXT,
    occurred_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

```mermaid
flowchart LR
    SAGA[Orchestrator] -->|metrics| PROM[Prometheus] --> GRAF["Grafana dashboard<br/>active by state, stuck, outcomes"]
    SAGA -->|traces with orderId| TEMPO[Tracing backend]
    SAGA -->|transition table| API["GET /admin/sagas/{id}"]
    PROM --> ALERT["Alerts:<br/>stuck sagas > 0 for 10 min<br/>compensation failures"]
```

| Alert | Condition |
| --- | --- |
| Stuck sagas | `checkout_saga_stuck > 0` for 10 minutes |
| Rejection spike | Rejection rate > 3× baseline |
| Compensation failures | Any `NEEDS_ATTENTION` |
| Slow sagas | p95 duration > target |

### Key takeaways

- Track sagas by state, duration, outcome and stuck count.
- Keep a transition history and propagate trace context through messages.
- Alert on stuck sagas and compensation failures.

---

## Part 4 exercises

1. Implement the orchestrated checkout saga with Kafka and Testcontainers; test the out-of-stock and payment-declined paths.
2. Rewrite the same flow as choreography; compare how many services change when you add a fraud-check step.
3. Kill the orchestrator between `StockReserved` and `AuthorizePayment` and verify the saga resumes.
4. Add Grafana panels for active sagas by state and stuck sagas.

---

# Part 5: Eventual Consistency

**Learning objectives:** define eventual consistency and compare it with strong consistency; understand consistency models including read-after-write and monotonic guarantees; handle propagation delays and stale data; detect and resolve conflicts; design reconciliation; apply these in practical scenarios.

## 5.1 Introduction to Eventual Consistency

**Eventual consistency** guarantees that if no new updates are made to a data item, all copies **eventually** converge to the same value. It says nothing about how long "eventually" takes or what readers see meanwhile.

```mermaid
sequenceDiagram
    participant C as Customer
    participant CS as customer-service
    participant K as Kafka
    participant NS as notification-service
    participant SS as shipping-service
    C->>CS: change email to new@x.com
    CS-->>C: 200 OK (owner updated)
    Note over NS,SS: still old@x.com (inconsistent window)
    CS->>K: CustomerEmailChanged
    K->>NS: event (after 200 ms)
    K->>SS: event (after 900 ms)
    Note over CS,SS: all copies converge to new@x.com
```

| Term | Meaning |
| --- | --- |
| Inconsistency window | Time between a write and all copies reflecting it |
| Convergence | All replicas reach the same state |
| Staleness | How old the data a reader sees can be |

### Key takeaways

- Eventual consistency guarantees convergence, not immediacy.
- An inconsistency window exists after every write.
- Most cross-service data in microservices is eventually consistent.

---

## 5.2 Strong Consistency vs. Eventual Consistency

| | Strong consistency | Eventual consistency |
| --- | --- | --- |
| Reads see | Latest committed write | Possibly older values |
| Latency | Higher (coordination) | Lower |
| Availability during partitions | Lower | Higher |
| Programming model | Simple | Must handle stale and conflicting data |
| Scalability | Limited by coordination | High |
| Examples | Single PostgreSQL primary, Spanner | Event-driven read models, DNS, caches, async replicas |

```mermaid
flowchart LR
    subgraph strong["Strong"]
        W1[write] --> ALL["all replicas updated<br/>before ack"] --> R1["read: always new"]
    end
    subgraph eventual["Eventual"]
        W2[write] --> ONE["one replica updated, ack"] --> R2["read: maybe old"]
        ONE -.->|async| OTHERS["others later"]
    end
```

| Use strong consistency for | Accept eventual consistency for |
| --- | --- |
| Account balances, payments | Order history views |
| Stock decrement (the reservation itself) | Displayed stock counts |
| Unique usernames | Search results |
| Seat booking | Recommendations, analytics, notifications |

### Key takeaways

- Strong consistency gives simple reads at the cost of latency and availability.
- Eventual consistency scales and stays available but exposes stale data.
- Choose per use case based on the cost of wrong or stale data.

---

## 5.3 Eventual Consistency in Microservices

In ShopSphere, eventual consistency appears everywhere data crosses a service boundary:

| Situation | Inconsistency window |
| --- | --- |
| Order placed → payment-service sees it | Event latency (ms to seconds) |
| Payment completed → order status page updated | Projection lag |
| Price changed in catalog → search index updated | Indexing lag |
| Stock changed → cached "in stock" badge updated | Cache TTL or invalidation delay |
| Order rejected → loyalty points reversed | Saga compensation time |

### Designing for it

| Technique | Example |
| --- | --- |
| Make pending states explicit | "Order received, confirming payment..." |
| Return 202 Accepted for async operations | `Location: /orders/981` to poll status |
| Push updates when ready | WebSocket/SSE notification on `OrderConfirmed` |
| Validate at the owner | Final price and stock verified by owners at checkout |
| Communicate in the UI | "Stock levels update every few seconds" |

```java
@PostMapping("/api/orders")
public ResponseEntity<OrderAccepted> place(@Valid @RequestBody PlaceOrderRequest req,
                                           @RequestHeader("Idempotency-Key") String key) {
    Order order = orderService.place(req, key);                      // state: PENDING
    return ResponseEntity.accepted()
            .location(URI.create("/api/orders/" + order.getId()))
            .body(new OrderAccepted(order.getId(), "PENDING"));
}
```

### Key takeaways

- Every cross-service copy and asynchronous step introduces eventual consistency.
- Make intermediate states visible and use 202 with status polling or push.
- Owners validate critical data at decision points.

---

## 5.4 Consistency Models

From strongest to weakest:

| Model | Guarantee | Example system |
| --- | --- | --- |
| **Linearizability** | Operations appear instantaneous in real-time order; reads see the latest write | etcd, Spanner, single-leader DB reads on the leader |
| **Sequential consistency** | All nodes see operations in the same order (not necessarily real-time) | |
| **Causal consistency** | Causally related operations are seen in order by everyone; concurrent ones may differ | MongoDB causal sessions |
| **Session guarantees** | Read-your-writes, monotonic reads, monotonic writes, writes-follow-reads within a session | Sticky sessions, version tokens |
| **Eventual consistency** | Replicas converge eventually | DNS, Cassandra with ONE |

```mermaid
flowchart TB
    L[Linearizable] --> S[Sequential]
    S --> C[Causal]
    C --> SG["Session guarantees<br/>read-your-writes, monotonic reads/writes"]
    SG --> E[Eventual]
    note["Stronger = simpler to reason about, slower and less available"]
```

### Causal consistency example

A customer posts a product review, then replies to a comment on it. Everyone must see the review before the reply. Causal consistency ensures that; eventual consistency alone doesn't.

### Key takeaways

- Consistency models range from linearizable to eventual.
- Causal and session guarantees offer a useful middle ground.
- Pick the weakest model that keeps behavior correct for users.

---

## 5.5 Read-After-Write Consistency

**Read-your-writes**: after a user makes a change, *that user* always sees it, even if others may briefly see old data.

```mermaid
sequenceDiagram
    participant U as User
    participant W as order-service write (primary)
    participant R as order-history read model
    U->>W: cancel order 981
    W-->>U: 200 OK
    U->>R: GET /my-orders
    R-->>U: order 981 still CONFIRMED (projection lagging)
    Note over U: user thinks cancel failed and retries
```

### Techniques

| Technique | How |
| --- | --- |
| Read from the owner/primary after writes | For N seconds after a write, route this user's reads to the primary |
| Version tokens | Write returns a version; reads wait until the read model reaches it |
| Return the new state in the write response | UI uses the response, not a re-read |
| Optimistic UI | Client updates its own view immediately |
| Synchronous projection for the writer's view | Update the user-facing read model in the same transaction (if same service) |

```java
// Version token approach
@PostMapping("/api/orders/{id}/cancel")
public ResponseEntity<Void> cancel(@PathVariable UUID id) {
    long version = orderService.cancel(id);                          // returns new aggregate version
    return ResponseEntity.noContent().header("X-Min-Version", String.valueOf(version)).build();
}

@GetMapping("/api/my-orders/{id}")
public OrderView get(@PathVariable UUID id,
                     @RequestHeader(value = "X-Min-Version", required = false) Long minVersion) throws InterruptedException {
    Instant deadline = Instant.now().plusSeconds(2);
    OrderView view = views.get(id);
    while (minVersion != null && view.version() < minVersion && Instant.now().isBefore(deadline)) {
        Thread.sleep(50);                                            // brief wait for projection to catch up
        view = views.get(id);
    }
    if (minVersion != null && view.version() < minVersion) {
        return orderService.readFromWriteModel(id);                  // fallback to owner
    }
    return view;
}
```

### Key takeaways

- Read-your-writes ensures users see their own changes.
- Use version tokens, primary reads after writes or response-based UI updates.
- Others may still see stale data briefly.

---

## 5.6 Monotonic Reads and Writes

| Guarantee | Meaning | Violation example |
| --- | --- | --- |
| **Monotonic reads** | Once you've seen a value, you never see an older one later | Refresh shows order SHIPPED, next refresh (different replica) shows PAID |
| **Monotonic writes** | A client's writes are applied in the order issued | "Set address A" then "set address B" applied as B then A |
| **Writes follow reads** | A write based on a read is ordered after that read's write | Reply to a review applied before the review exists |

```mermaid
sequenceDiagram
    participant U as User
    participant R1 as Replica 1 (fresh)
    participant R2 as Replica 2 (lagging)
    U->>R1: GET order 981
    R1-->>U: SHIPPED
    U->>R2: GET order 981 (load balancer picks another replica)
    R2-->>U: PAID
    Note over U: status went backwards: monotonic reads violated
```

### Techniques

| Technique | Provides |
| --- | --- |
| Sticky routing (same replica per session) | Monotonic reads |
| Client remembers highest version seen; replicas below it are skipped | Monotonic reads |
| Key messages by entity ID (same Kafka partition) | Monotonic writes per entity |
| Version numbers / optimistic locking | Reject out-of-order writes |
| Sequence numbers per client | Server applies writes in order |

```java
// Consumers apply updates only if newer: monotonic per entity
@Transactional
public void apply(OrderStatusChanged e) {
    int updated = jdbc.sql("""
        UPDATE order_view SET status = :status, version = :version
        WHERE order_id = :id AND version < :version
        """).param("status", e.status()).param("version", e.version()).param("id", e.orderId()).update();
    if (updated == 0) log.debug("Ignored stale event v{} for {}", e.version(), e.orderId());
}
```

### Key takeaways

- Monotonic reads prevent data appearing to go backwards.
- Monotonic writes keep a client's writes in issue order.
- Use sticky routing, version tracking and per-entity ordering.

---

## 5.7 Data Propagation Delays

| Source of delay | Typical size |
| --- | --- |
| Outbox polling interval | 100 ms – few seconds |
| CDC (Debezium) | Tens to hundreds of ms |
| Broker delivery | ms |
| Consumer lag under load | Seconds to hours (backlog) |
| Retries with backoff | Seconds to minutes |
| Batch synchronization | Hours |
| Cache TTL | TTL value |
| Replica lag | ms to minutes |

### Measuring propagation delay

```java
@KafkaListener(topics = "order.events", groupId = "order-history")
public void on(OrderEvent event, @Header(KafkaHeaders.RECEIVED_TIMESTAMP) long brokerTs) {
    long endToEndMs = Instant.now().toEpochMilli() - event.occurredAt().toEpochMilli();
    meterRegistry.timer("projection.lag", "projection", "order-history")
                 .record(endToEndMs, TimeUnit.MILLISECONDS);
    // ... apply
}
```

| Metric | Meaning |
| --- | --- |
| Consumer group lag (records) | How far behind a consumer is |
| End-to-end latency (event time → applied) | User-visible staleness |
| Outbox backlog | Unpublished events |
| Replication lag | Replica behind primary |

Define an **SLO for staleness**, for example "99% of order status changes visible in the order history within 5 seconds", and alert on it.

### Key takeaways

- Delays come from polling, brokers, consumer lag, retries, caches and replication.
- Measure end-to-end propagation time, not just consumer lag.
- Set and monitor staleness SLOs.

---

## 5.8 Synchronization Between Services

| Pattern | Direction | Consistency | Example |
| --- | --- | --- | --- |
| Request/response query | Pull, on demand | Fresh | Checkout fetches current price from catalog |
| Event notification + callback | Push notification, pull details | Fresh at fetch time | `ProductChanged(sku)` → fetch product |
| Event-carried state transfer | Push full state | Eventually consistent | `ProductUpdated` with all fields |
| CDC | Push from DB log | Eventually consistent | Debezium → search index |
| Periodic full sync | Batch | Bounded staleness | Nightly re-sync of all customers |
| Reconciliation | Compare and fix | Corrects drift | Daily payment vs order comparison |

Combine them: event-carried state transfer for normal operation, plus periodic reconciliation to catch anything missed.

```mermaid
flowchart LR
    OWNER["catalog-service<br/>(owner)"] -->|"ProductUpdated events (real time)"| COPY["search-service copy"]
    OWNER -->|"nightly snapshot export"| REC["reconciler"]
    REC -->|"fix differences"| COPY
```

### Key takeaways

- Choose pull, push or CDC based on freshness and coupling needs.
- Event-carried state transfer is the common default.
- Add periodic reconciliation to repair missed updates.

---

## 5.9 Handling Stale Data

| Strategy | Example |
| --- | --- |
| Validate at the owner before acting | Checkout re-checks price and stock with owners |
| Show staleness to users | "Prices as of 10:42" |
| Use versions in commands | `UpdateCart(sku, expectedPriceVersion=12)` rejected if price changed |
| Bound staleness with TTLs | Cache price for 60 s |
| Treat copies as hints, not truth | "Probably in stock" badge |
| Re-fetch on conflict | 409 Conflict → client reloads |

```java
// Checkout validates prices against the owner; stale cart prices don't reach the order
@Transactional
public Order checkout(Cart cart) {
    Map<String, PriceDto> current = catalogClient.prices(cart.skus());           // authoritative
    List<String> changed = cart.lines().stream()
            .filter(l -> l.unitPrice().compareTo(current.get(l.sku()).amount()) != 0)
            .map(CartLine::sku).toList();
    if (!changed.isEmpty()) throw new PricesChangedException(changed, current);   // → 409, UI shows new prices
    return orders.save(Order.from(cart, current));
}
```

### Key takeaways

- Treat copies as possibly stale hints; validate with owners before important decisions.
- Use version checks to reject decisions based on outdated data.
- Tell users when data may be out of date.

---

## 5.10 Conflict Detection and Resolution

Conflicts arise when the same data is modified concurrently in different places (multi-region writes, offline clients, concurrent updates).

### Detection

| Technique | Detects |
| --- | --- |
| Version numbers / optimistic locking | Concurrent updates to one record (single owner) |
| ETags / `If-Match` | Concurrent HTTP updates |
| Vector clocks / version vectors | Concurrent updates on different replicas |
| Hashes/checksums comparison | Divergence between copies |

### Resolution strategies

| Strategy | How | Risk |
| --- | --- | --- |
| Last-writer-wins (LWW) | Highest timestamp wins | Silently loses updates; clock skew |
| First-writer-wins | Reject later concurrent writes | User must retry |
| Merge | Combine changes (field-level merge) | Merge rules can be complex |
| CRDTs | Data types that merge automatically (counters, sets) | Limited data types |
| Application/business rules | "Cancellation beats shipment address change" | Needs domain knowledge |
| Human resolution | Show both versions | Slow |

```java
// HTTP optimistic concurrency with ETag
@PutMapping("/api/customers/{id}/address")
public ResponseEntity<Void> updateAddress(@PathVariable UUID id,
                                          @RequestHeader("If-Match") String etag,
                                          @RequestBody AddressDto address) {
    long expectedVersion = Long.parseLong(etag.replace("\"", ""));
    try {
        long newVersion = customers.updateAddress(id, address, expectedVersion);
        return ResponseEntity.noContent().eTag(String.valueOf(newVersion)).build();
    } catch (OptimisticLockingFailureException e) {
        return ResponseEntity.status(HttpStatus.PRECONDITION_FAILED).build();   // 412: reload and retry
    }
}
```

```java
// Simple CRDT: grow-only counter per region (e.g. product view counts)
public record GCounter(Map<String, Long> perRegion) {
    public GCounter increment(String region) {
        var m = new HashMap<>(perRegion); m.merge(region, 1L, Long::sum); return new GCounter(m);
    }
    public GCounter merge(GCounter other) {
        var m = new HashMap<>(perRegion);
        other.perRegion().forEach((r, v) -> m.merge(r, v, Math::max));
        return new GCounter(m);
    }
    public long value() { return perRegion.values().stream().mapToLong(Long::longValue).sum(); }
}
```

### Key takeaways

- Detect conflicts with versions, ETags or vector clocks.
- Resolve with LWW (lossy), rejection, merges, CRDTs or business rules.
- Prefer single ownership to avoid most conflicts.

---

## 5.11 Reconciliation Processes

**Reconciliation** periodically compares data between systems and fixes differences. It's the safety net for every eventual consistency mechanism.

```mermaid
flowchart LR
    SRC["Source of truth<br/>payment-service"] --> CMP{Compare}
    COPY["Copy / dependent state<br/>order-service"] --> CMP
    CMP -->|match| OK[No action]
    CMP -->|"missing / mismatched"| FIX["Repair:<br/>republish event, apply correction,<br/>or create ticket"]
    FIX --> AUDIT[Audit log + metrics]
```

```java
@Component
public class PaymentOrderReconciler {
    private final PaymentClient payments;
    private final OrderRepository orders;
    private final OrderService orderService;
    private final MeterRegistry meters;

    public PaymentOrderReconciler(PaymentClient payments, OrderRepository orders, OrderService orderService, MeterRegistry meters) {
        this.payments = payments; this.orders = orders; this.orderService = orderService; this.meters = meters;
    }

    @Scheduled(cron = "0 */15 * * * *")
    @SchedulerLock(name = "payment-order-reconciler", lockAtMostFor = "10m")          // ShedLock: one instance runs
    public void reconcile() {
        Instant from = Instant.now().minus(Duration.ofHours(2));
        Instant to = Instant.now().minus(Duration.ofMinutes(10));                     // skip in-flight window

        for (PaymentSummary p : payments.capturedBetween(from, to)) {
            Order order = orders.findById(p.orderId()).orElse(null);
            if (order == null) {
                meters.counter("reconciliation.mismatch", "type", "payment_without_order").increment();
                // alert / create refund task
            } else if (order.getStatus() == OrderStatus.PENDING) {
                meters.counter("reconciliation.mismatch", "type", "paid_order_pending").increment();
                orderService.confirmFromReconciliation(order.getId(), p.paymentId());  // idempotent repair
            }
        }
    }
}
```

| Design point | Recommendation |
| --- | --- |
| Time window | Exclude very recent data still in flight |
| Idempotent repairs | Reconciliation may run concurrently with normal processing |
| Automatic vs manual | Auto-fix well-understood cases; ticket the rest |
| Metrics | Count mismatches by type; rising numbers reveal bugs |
| Source of truth | Always repair copies toward the owner |
| Scale | Compare hashes per batch/day first, then details |

### Key takeaways

- Reconciliation compares copies with the source of truth and repairs drift.
- Skip in-flight data, make repairs idempotent and record metrics.
- It catches bugs and lost messages that other mechanisms miss.

---

## 5.12 Practical Eventual Consistency Scenarios

| Scenario | Inconsistency | Design |
| --- | --- | --- |
| **Order status page** | Shows PENDING after payment succeeded | Show "confirming payment", push update via SSE, read-your-writes token |
| **Product price change** | Search shows old price | Checkout validates price with catalog; show new price before payment |
| **Stock display** | "In stock" but sold out | Reservation at checkout is authoritative; offer back-order or alternatives |
| **Customer email change** | Shipping notification sent to old email | Accept small window; send to email from event version at send time |
| **Loyalty points after order** | Points appear minutes later | Show "points pending" |
| **Refund** | Order shows "refund requested" for days | Explicit refund states and notifications |
| **Account deletion (GDPR)** | Copies of personal data in many services | `CustomerDeleted` event, each service deletes/anonymizes, reconciliation verifies |

### Example: order confirmation with server-sent events

```java
@GetMapping(path = "/api/orders/{id}/events", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public SseEmitter subscribe(@PathVariable UUID id) {
    SseEmitter emitter = new SseEmitter(Duration.ofMinutes(2).toMillis());
    registry.register(id, emitter);
    return emitter;
}

@KafkaListener(topics = "order.events", groupId = "order-status-push-#{T(java.util.UUID).randomUUID()}")  // every instance receives
public void onStatus(OrderStatusChanged e) {
    registry.emittersFor(e.orderId()).forEach(em -> {
        try { em.send(SseEmitter.event().name("status").data(e.status())); }
        catch (IOException ex) { em.completeWithError(ex); }
    });
}
```

### Key takeaways

- Eventual consistency is a UX and business design question, not just a technical one.
- Show pending states, validate at decision points and push updates.
- Plan multi-service flows such as GDPR deletion with events and verification.

---

## Part 5 exercises

1. Implement read-your-writes for order cancellation using a version token.
2. Show a monotonic reads violation with two read replicas, then fix it by tracking the highest seen version.
3. Write a reconciler comparing captured payments with order statuses; inject a lost event and confirm the repair.
4. Measure end-to-end propagation delay for a projection and define a staleness SLO.

---

# Part 6: Transactional Outbox Pattern

**Learning objectives:** understand the dual-write problem; design an outbox table; write state and events atomically; publish outbox events with polling or log tailing; use CDC with Debezium; process outbox events with Kafka; handle duplicates; implement the outbox in Spring Boot.

## 6.1 Introduction to the Outbox Pattern

The **transactional outbox** pattern ensures a service **reliably publishes an event whenever it changes its state**, by writing the event to an **outbox table in the same local transaction** as the state change. A separate process then publishes outbox rows to the broker.

```mermaid
flowchart LR
    subgraph svc["order-service"]
        API["placeOrder()"] --> TX["One local DB transaction"]
        TX --> T1[(orders)]
        TX --> T2[(outbox)]
    end
    T2 --> RELAY["Message relay<br/>(poller or CDC)"]
    RELAY --> K[(Kafka order.events)]
    K --> C1[payment-service]
    K --> C2[inventory-service]
```

| Guarantee | Explanation |
| --- | --- |
| Atomicity | State change and event are committed together or not at all |
| At-least-once publishing | Relay retries until the broker acknowledges |
| Ordering per aggregate | Publish in commit order per aggregate key |

### Key takeaways

- The outbox writes events to a table in the same transaction as state changes.
- A relay publishes them to the broker afterwards.
- It gives atomic "state + event" with at-least-once delivery.

---

## 6.2 The Dual-Write Problem

A **dual write** updates two systems (database and broker) without a shared transaction. Any failure between them leaves the systems inconsistent.

```mermaid
sequenceDiagram
    participant S as order-service
    participant DB as PostgreSQL
    participant K as Kafka
    Note over S,K: Variant A: write DB, then publish
    S->>DB: commit order
    S-xK: publish fails / pod crashes
    Note over DB,K: order exists, no event: payment never happens
    Note over S,K: Variant B: publish, then write DB
    S->>K: publish OrderPlaced
    S-xDB: commit fails
    Note over DB,K: event exists, no order: phantom order downstream
```

| Ordering | Failure result |
| --- | --- |
| DB first, then broker | Lost event |
| Broker first, then DB | Phantom event |
| Broker send inside DB transaction | Event sent before commit; commit may still fail |
| `@TransactionalEventListener(AFTER_COMMIT)` publishing | Lost event if crash after commit |

### Key takeaways

- Writing to a database and a broker separately can't be atomic.
- Either order of operations produces lost or phantom events.
- The outbox removes the second write from the transaction's critical path.

---

## 6.3 Database Transaction and Message Publishing Problem

Why not just use a transaction across both?

| Option | Problem |
| --- | --- |
| XA transaction (DB + broker) | Kafka doesn't support XA; RabbitMQ doesn't either; heavy and blocking |
| Kafka transactions | Cover only Kafka writes and offsets, not PostgreSQL |
| "Best effort" chained transactions | Second commit can fail after first succeeded |
| Publish after commit with retries in memory | Lost if the process crashes |
| Event sourcing (events are the state) | Solves it, but changes the whole persistence model (Part 10) |
| **Outbox** | Uses the database transaction you already have |

```java
// Looks safe, but isn't: if the pod dies after commit and before the listener runs, the event is lost
@Transactional
public Order place(PlaceOrder cmd) {
    Order o = orders.save(Order.pending(cmd));
    publisher.publishEvent(new OrderPlacedInternal(o.getId()));
    return o;
}

@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void after(OrderPlacedInternal e) {
    kafkaTemplate.send("order.events", e.orderId().toString(), toAvro(e));   // not durable before this point
}
```

### Key takeaways

- No practical transaction spans PostgreSQL and Kafka/RabbitMQ.
- After-commit publishing still loses events on crashes.
- The outbox or event sourcing are the reliable solutions.

---

## 6.4 Outbox Table Design

```sql
CREATE TABLE outbox_event (
    id              UUID PRIMARY KEY,                 -- unique event ID (consumers dedupe on it)
    aggregate_type  VARCHAR(100) NOT NULL,            -- 'Order' → routes to topic order.events
    aggregate_id    VARCHAR(100) NOT NULL,            -- message key: ordering per aggregate
    event_type      VARCHAR(100) NOT NULL,            -- 'OrderPlaced'
    payload         JSONB NOT NULL,                   -- event body (public contract, not the entity)
    headers         JSONB,                            -- traceparent, correlation id, schema version
    occurred_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    published_at    TIMESTAMPTZ,                      -- NULL = not yet published (polling relay)
    attempts        INT NOT NULL DEFAULT 0,
    sequence_no     BIGSERIAL                         -- commit-order helper for polling
);

CREATE INDEX idx_outbox_unpublished ON outbox_event (sequence_no) WHERE published_at IS NULL;
```

| Column | Purpose |
| --- | --- |
| `id` | Event ID for deduplication |
| `aggregate_type` | Topic routing |
| `aggregate_id` | Kafka key for per-aggregate ordering |
| `event_type` | Consumer dispatch |
| `payload` | Public event schema |
| `headers` | Tracing and metadata |
| `published_at` / `attempts` | Polling relay bookkeeping |

| Design decision | Recommendation |
| --- | --- |
| Payload format | Stable public schema (JSON with version or Avro), not serialized entities |
| Size | Keep events small; reference large blobs by URL |
| Cleanup | Delete published rows after N days (or immediately with CDC) |
| Partitioning | Partition by time for high volume (drop old partitions) |
| One outbox per service database | Never shared |

### Key takeaways

- The outbox holds event ID, aggregate type/ID, type, payload and metadata.
- Aggregate ID becomes the message key for ordering.
- Store a public event contract and clean up old rows.

---

## 6.5 Atomic Database Updates and Event Creation

```java
@Entity
@Table(name = "outbox_event")
public class OutboxEvent {
    @Id private UUID id;
    private String aggregateType;
    private String aggregateId;
    private String eventType;
    @JdbcTypeCode(SqlTypes.JSON) private String payload;
    @JdbcTypeCode(SqlTypes.JSON) private String headers;
    private Instant occurredAt;
    private Instant publishedAt;
    private int attempts;

    protected OutboxEvent() { }

    public static OutboxEvent of(String aggregateType, Object aggregateId, String eventType, String payload, String headers) {
        OutboxEvent e = new OutboxEvent();
        e.id = UUID.randomUUID();
        e.aggregateType = aggregateType;
        e.aggregateId = aggregateId.toString();
        e.eventType = eventType;
        e.payload = payload;
        e.headers = headers;
        e.occurredAt = Instant.now();
        return e;
    }
    // getters, markPublished(), incrementAttempts()
}

@Component
public class Outbox {
    private final OutboxRepository repo;
    private final JsonMapper json;                                    // Jackson 3
    private final Tracer tracer;

    public Outbox(OutboxRepository repo, JsonMapper json, Tracer tracer) {
        this.repo = repo; this.json = json; this.tracer = tracer;
    }

    @Transactional(propagation = Propagation.MANDATORY)               // must join the caller's transaction
    public void add(String aggregateType, Object aggregateId, String eventType, Object event) {
        Map<String, String> headers = new HashMap<>();
        Span span = tracer.currentSpan();
        if (span != null) headers.put("traceId", span.context().traceId());
        headers.put("schemaVersion", "1");
        repo.save(OutboxEvent.of(aggregateType, aggregateId, eventType,
                json.writeValueAsString(event), json.writeValueAsString(headers)));
    }
}

@Service
public class OrderService {
    private final OrderRepository orders;
    private final Outbox outbox;

    public OrderService(OrderRepository orders, Outbox outbox) { this.orders = orders; this.outbox = outbox; }

    @Transactional
    public Order place(PlaceOrder cmd) {
        Order order = orders.save(Order.pending(cmd));
        outbox.add("Order", order.getId(), "OrderPlaced",
                new OrderPlaced(order.getId(), order.getCustomerId(), order.lines(), order.total(), order.getCreatedAt()));
        return order;                                                 // both rows commit together
    }
}
```

`Propagation.MANDATORY` makes it impossible to write an outbox event outside a transaction by mistake.

### Key takeaways

- Insert the outbox row inside the same transaction as the state change.
- `Propagation.MANDATORY` enforces that.
- Include trace context and schema version in headers.

---

## 6.6 Outbox Event Publishing

Two ways to move rows from the outbox to the broker:

| | Polling publisher | Transaction log tailing (CDC) |
| --- | --- | --- |
| How | Query the table periodically | Read the database's write-ahead log |
| Latency | Polling interval (100 ms – seconds) | Near real time |
| Database load | Repeated queries | Minimal (reads WAL) |
| Infrastructure | None extra | Debezium + Kafka Connect (or Debezium Server/Engine) |
| Ordering | Careful with concurrent transactions | Commit order from the log |
| Complexity | Low | Medium |
| Best for | Low/medium volume, simple setups | High volume, low latency |

```mermaid
flowchart TB
    subgraph poll["Polling publisher"]
        P1[(outbox)] -->|"SELECT ... WHERE published_at IS NULL"| P2[Relay in service] --> P3[(Kafka)]
    end
    subgraph cdc["Log tailing"]
        C1[(outbox)] --> C2[WAL] --> C3["Debezium connector"] --> C4[(Kafka)]
    end
```

### Key takeaways

- Polling is simple; log tailing is fast and light on the database.
- Both give at-least-once publishing.
- Choose by volume, latency needs and operational capacity.

---

## 6.7 Polling Publisher Pattern

```java
@Component
public class OutboxRelay {
    private final JdbcClient jdbc;
    private final KafkaTemplate<String, String> kafka;
    private final TransactionTemplate tx;

    public OutboxRelay(JdbcClient jdbc, KafkaTemplate<String, String> kafka, PlatformTransactionManager tm) {
        this.jdbc = jdbc; this.kafka = kafka; this.tx = new TransactionTemplate(tm);
    }

    @Scheduled(fixedDelay = 200)
    public void publishBatch() {
        tx.executeWithoutResult(status -> {
            List<OutboxRow> batch = jdbc.sql("""
                    SELECT id, aggregate_type, aggregate_id, event_type, payload, headers
                    FROM outbox_event
                    WHERE published_at IS NULL
                    ORDER BY sequence_no
                    LIMIT 100
                    FOR UPDATE SKIP LOCKED
                    """).query(OutboxRow.class).list();                 // SKIP LOCKED: several instances can relay

            for (OutboxRow row : batch) {
                ProducerRecord<String, String> record = new ProducerRecord<>(
                        topicFor(row.aggregateType()), row.aggregateId(), row.payload());
                record.headers().add("eventId", row.id().toString().getBytes(StandardCharsets.UTF_8));
                record.headers().add("eventType", row.eventType().getBytes(StandardCharsets.UTF_8));
                try {
                    kafka.send(record).get(5, TimeUnit.SECONDS);         // wait for broker ack (acks=all)
                } catch (Exception e) {
                    throw new IllegalStateException("Publish failed, retry next cycle", e);   // rollback: rows stay unpublished
                }
            }
            if (!batch.isEmpty()) {
                jdbc.sql("UPDATE outbox_event SET published_at = now() WHERE id IN (:ids)")
                    .param("ids", batch.stream().map(OutboxRow::id).toList()).update();
            }
        });
    }

    private String topicFor(String aggregateType) { return aggregateType.toLowerCase() + ".events"; }
}
```

| Concern | Solution |
| --- | --- |
| Crash after send, before marking published | Event published again: consumers must dedupe |
| Several relay instances | `FOR UPDATE SKIP LOCKED` or a leader/ShedLock |
| Ordering with `SKIP LOCKED` across instances | Per-aggregate order can break if two instances take different rows of one aggregate; use a single active relay (ShedLock) or partition rows by aggregate hash |
| Commit-order gaps | `sequence_no` from a sequence reflects insert order, not commit order; a long transaction may commit an earlier number later. Mitigate with small transactions, a short "settle" delay, or CDC |
| Table growth | Delete published rows older than N days |

```sql
-- Cleanup job
DELETE FROM outbox_event WHERE published_at < now() - interval '7 days';
```

### Key takeaways

- The poller selects unpublished rows, sends them, waits for acks and marks them published.
- Expect duplicates after crashes; consumers must be idempotent.
- Handle concurrency, ordering and cleanup deliberately.

---

## 6.8 Transaction Log Tailing Pattern

Databases record every committed change in a log: PostgreSQL **WAL**, MySQL **binlog**, MongoDB **oplog**, SQL Server transaction log. A tailer reads this log and emits changes.

```mermaid
sequenceDiagram
    participant App as order-service
    participant PG as PostgreSQL
    participant WAL as WAL / logical replication slot
    participant DBZ as Debezium
    participant K as Kafka
    App->>PG: BEGIN, INSERT orders, INSERT outbox, COMMIT
    PG->>WAL: commit record (in commit order)
    DBZ->>WAL: read changes via replication slot (pgoutput)
    WAL-->>DBZ: INSERT outbox row
    DBZ->>K: publish to order.events (key = aggregate_id)
    DBZ->>DBZ: store source offset (LSN) after Kafka ack
```

| Benefit | Consideration |
| --- | --- |
| Changes emitted in commit order | Requires logical replication setup (`wal_level=logical`) |
| No polling queries | Replication slot retains WAL if the connector is down: monitor disk |
| Low latency | More infrastructure |
| Captures everything committed | Duplicates possible after connector restarts (at-least-once) |

### Key takeaways

- Log tailing reads committed changes from the database's log.
- It preserves commit order and avoids polling load.
- Watch replication slots: a stopped connector makes WAL grow.

---

## 6.9 CDC (Change Data Capture)

**Change Data Capture** captures inserts, updates and deletes from a database and streams them as events.

| CDC use | Example |
| --- | --- |
| Outbox publishing | Stream only the `outbox_event` table |
| Data replication | Sync to search index, cache, warehouse |
| Legacy integration | Turn a monolith database's changes into events (strangler fig) |
| Auditing | Full change history |

### Raw table CDC vs outbox CDC

| | CDC on business tables | CDC on outbox table |
| --- | --- | --- |
| Event shape | Row-level change (before/after columns) | Designed domain/integration event |
| Coupling | Consumers depend on internal schema | Consumers depend on a public contract |
| Semantics | "Row updated" | "OrderPlaced" |
| Use | Replication, analytics, legacy migration | Service-to-service integration |

```json
// Raw Debezium change event (simplified): exposes internal columns
{
  "before": { "id": "981", "status": "PENDING", "total": 54.2 },
  "after":  { "id": "981", "status": "CONFIRMED", "total": 54.2 },
  "source": { "connector": "postgresql", "table": "orders", "lsn": 23658984 },
  "op": "u",
  "ts_ms": 1765880000000
}
```

### Key takeaways

- CDC streams database changes as events.
- Use it on the outbox for integration events and on tables for replication/analytics.
- Raw table CDC couples consumers to internal schemas.

---

## 6.10 Debezium Introduction

**Debezium** is an open-source CDC platform with connectors for PostgreSQL, MySQL/MariaDB, MongoDB, SQL Server, Oracle, Db2 and others. The current release line is 3.x.

| Deployment mode | Description |
| --- | --- |
| Kafka Connect | Connectors run in a Kafka Connect cluster (most common) |
| Debezium Server | Standalone app streaming to Kafka, Kinesis, Pub/Sub, Pulsar, Redis, NATS, etc. |
| Debezium Engine | Embedded library in your Java app |
| Debezium Platform / operator | Kubernetes-native management |

### PostgreSQL prerequisites

```sql
-- postgresql.conf: wal_level = logical
CREATE ROLE debezium WITH LOGIN REPLICATION PASSWORD '...';
GRANT SELECT ON outbox_event TO debezium;
CREATE PUBLICATION dbz_outbox FOR TABLE outbox_event;
```

### Outbox connector configuration (Kafka Connect)

```json
{
  "name": "order-outbox-connector",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "plugin.name": "pgoutput",
    "database.hostname": "orders-db",
    "database.port": "5432",
    "database.user": "debezium",
    "database.password": "${file:/secrets/db.properties:password}",
    "database.dbname": "orders",
    "topic.prefix": "orders",
    "table.include.list": "public.outbox_event",
    "publication.name": "dbz_outbox",
    "slot.name": "order_outbox_slot",
    "tombstones.on.delete": "false",

    "transforms": "outbox",
    "transforms.outbox.type": "io.debezium.transforms.outbox.EventRouter",
    "transforms.outbox.table.field.event.id": "id",
    "transforms.outbox.table.field.event.key": "aggregate_id",
    "transforms.outbox.table.field.event.payload": "payload",
    "transforms.outbox.table.fields.additional.placement": "event_type:header:eventType,headers:header:meta",
    "transforms.outbox.route.by.field": "aggregate_type",
    "transforms.outbox.route.topic.replacement": "${routedByValue}.events",
    "value.converter": "org.apache.kafka.connect.json.JsonConverter",
    "value.converter.schemas.enable": "false"
  }
}
```

The **outbox event router** SMT turns each outbox row into a clean message: topic from `aggregate_type` (`Order` → `Order.events`; lower-case it in the application or with a further transform if you want `order.events`), key from `aggregate_id`, value from `payload`, event ID in a header.

With CDC, rows can be **deleted immediately** after insert in the same transaction (the WAL still has the insert), keeping the table empty:

```java
@Transactional
public Order place(PlaceOrder cmd) {
    Order o = orders.save(Order.pending(cmd));
    OutboxEvent e = outboxRepo.save(OutboxEvent.of(...));
    outboxRepo.delete(e);            // Debezium sees INSERT (and ignores DELETE); table stays small
    return o;
}
```

### Key takeaways

- Debezium streams database changes from the log into Kafka or other sinks.
- Its outbox event router turns outbox rows into clean integration events.
- With CDC, outbox rows can be deleted right away.

---

## 6.11 Outbox Event Processing with Kafka

```mermaid
flowchart LR
    OB[(outbox)] --> RELAY["Relay / Debezium"]
    RELAY -->|"key = orderId<br/>header eventId"| T["order.events<br/>(12 partitions)"]
    T --> G1["payment-service group"]
    T --> G2["inventory-service group"]
    T --> G3["order-history group"]
```

### Producer settings (relay)

```yaml
spring:
  kafka:
    producer:
      acks: all
      properties:
        enable.idempotence: true                    # broker dedupes producer retries
        max.in.flight.requests.per.connection: 5     # ordering preserved with idempotence
        delivery.timeout.ms: 120000
```

### Consumer

```java
@KafkaListener(topics = "order.events", groupId = "payment-service")
@Transactional
public void on(ConsumerRecord<String, String> record) {
    String eventId = header(record, "eventId");
    String type = header(record, "eventType");
    if (!processed.markProcessed(eventId, "payment-service")) return;     // duplicate: already handled

    switch (type) {
        case "OrderPlaced" -> payments.prepare(json.readValue(record.value(), OrderPlaced.class));
        case "OrderCancelled" -> payments.cancel(json.readValue(record.value(), OrderCancelled.class));
        default -> log.debug("Ignoring event type {}", type);              // tolerant reader
    }
}
```

| Rule | Why |
| --- | --- |
| Key by aggregate ID | All events of one order in one partition, in order |
| Event ID header | Consumer deduplication |
| Event type header | Dispatch without parsing |
| Ignore unknown types | Producers can add events safely |
| Commit offset after processing | At-least-once |

### Key takeaways

- Key outbox messages by aggregate ID for per-entity ordering.
- Use idempotent producers with `acks=all`.
- Consumers deduplicate by event ID and ignore unknown event types.

---

## 6.12 Duplicate Event Handling

The outbox gives **at-least-once** publishing. Duplicates come from:

| Source | Example |
| --- | --- |
| Relay crash after send, before marking published | Same row sent twice |
| Debezium restart from an older offset | Replayed changes |
| Producer retry without idempotence | Duplicate record |
| Consumer crash after processing, before offset commit | Message redelivered |
| Consumer group rebalance | Uncommitted messages redelivered |

**Consumers must be idempotent.** The standard approach is a processed-messages table checked in the same transaction as the consumer's state change (Part 7, section 7.10).

```sql
CREATE TABLE processed_message (
    consumer   VARCHAR(100) NOT NULL,
    message_id UUID NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (consumer, message_id)
);
```

```java
public boolean markProcessed(String messageId, String consumer) {
    int inserted = jdbc.sql("""
        INSERT INTO processed_message (consumer, message_id) VALUES (:c, :id)
        ON CONFLICT DO NOTHING
        """).param("c", consumer).param("id", UUID.fromString(messageId)).update();
    return inserted == 1;                     // false → duplicate
}
```

### Key takeaways

- Outbox publishing is at-least-once, so duplicates are expected.
- Deduplicate in consumers with a processed-messages table.
- Insert the dedup record in the same transaction as the business change.

---

## 6.13 Reliable Event Publishing

End-to-end reliability needs every link to be reliable:

```mermaid
flowchart LR
    A["Atomic write<br/>state + outbox"] --> B["Relay retries<br/>until ack"]
    B --> C["Broker durability<br/>acks=all, RF=3, min ISR=2"]
    C --> D["Consumer commits<br/>after processing"]
    D --> E["Idempotent handling<br/>dedup by event ID"]
    E --> F["DLT + replay<br/>for poison messages"]
    F --> G["Reconciliation<br/>safety net"]
```

| Link | Setting/technique |
| --- | --- |
| Producer service | Outbox in the same transaction |
| Relay | Retry, wait for acks, monitor backlog |
| Broker | Replication factor 3, `min.insync.replicas=2`, no unclean leader election |
| Consumer | Manual/after-processing offset commits, idempotency |
| Failures | Retry with backoff, dead-letter topics, replay tooling |
| Verification | Reconciliation and metrics |

### Metrics to watch

| Metric | Alert |
| --- | --- |
| Outbox backlog (`count(*) where published_at is null`) | Growing for > 5 minutes |
| Oldest unpublished event age | > 1 minute |
| Debezium replication slot lag / retained WAL | Above disk threshold |
| Consumer lag | Above SLO |
| DLT message count | Any new message |

### Key takeaways

- Reliability requires atomic writes, durable brokers, careful consumers and recovery paths.
- Monitor outbox backlog, slot lag, consumer lag and DLTs.
- Reconciliation remains the final safety net.

---

## 6.14 Outbox Implementation Using Spring Boot

A compact, complete setup with polling, cleanup and metrics.

### Migration

```sql
-- V10__outbox.sql
CREATE TABLE outbox_event (
    id             UUID PRIMARY KEY,
    aggregate_type VARCHAR(100) NOT NULL,
    aggregate_id   VARCHAR(100) NOT NULL,
    event_type     VARCHAR(100) NOT NULL,
    payload        JSONB NOT NULL,
    headers        JSONB,
    occurred_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    published_at   TIMESTAMPTZ,
    sequence_no    BIGSERIAL
);
CREATE INDEX idx_outbox_pending ON outbox_event (sequence_no) WHERE published_at IS NULL;
```

### Configuration

```yaml
shop:
  outbox:
    poll-interval: 200ms
    batch-size: 100
    retention: 7d
spring:
  kafka:
    bootstrap-servers: ${KAFKA_BOOTSTRAP:localhost:9092}
    producer:
      acks: all
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.apache.kafka.common.serialization.StringSerializer
```

```java
@ConfigurationProperties(prefix = "shop.outbox")
public record OutboxProperties(
        @DefaultValue("200ms") Duration pollInterval,
        @DefaultValue("100") int batchSize,
        @DefaultValue("7d") Duration retention) { }
```

### Relay with single active instance (ShedLock) and metrics

```java
@Component
@EnableConfigurationProperties(OutboxProperties.class)
public class OutboxPublisher {
    private final JdbcClient jdbc;
    private final KafkaTemplate<String, String> kafka;
    private final OutboxProperties props;
    private final TransactionTemplate tx;

    public OutboxPublisher(JdbcClient jdbc, KafkaTemplate<String, String> kafka, OutboxProperties props,
                           PlatformTransactionManager tm, MeterRegistry meters) {
        this.jdbc = jdbc; this.kafka = kafka; this.props = props; this.tx = new TransactionTemplate(tm);
        Gauge.builder("outbox.pending", () -> jdbc.sql("SELECT count(*) FROM outbox_event WHERE published_at IS NULL")
                .query(Long.class).single()).register(meters);
    }

    @Scheduled(fixedDelayString = "${shop.outbox.poll-interval:200ms}")
    @SchedulerLock(name = "outbox-publisher", lockAtMostFor = "PT30S")      // one active relay keeps order
    public void publish() {
        boolean more = true;
        while (more) {
            more = Boolean.TRUE.equals(tx.execute(status -> publishOneBatch()));
        }
    }

    private boolean publishOneBatch() {
        List<OutboxRow> rows = jdbc.sql("""
                SELECT id, aggregate_type, aggregate_id, event_type, payload::text AS payload
                FROM outbox_event WHERE published_at IS NULL
                ORDER BY sequence_no LIMIT :limit
                """).param("limit", props.batchSize()).query(OutboxRow.class).list();
        if (rows.isEmpty()) return false;

        List<CompletableFuture<SendResult<String, String>>> sends = rows.stream().map(r -> {
            var rec = new ProducerRecord<>(r.aggregateType().toLowerCase() + ".events", r.aggregateId(), r.payload());
            rec.headers().add("eventId", r.id().toString().getBytes(StandardCharsets.UTF_8));
            rec.headers().add("eventType", r.eventType().getBytes(StandardCharsets.UTF_8));
            return kafka.send(rec);
        }).toList();
        CompletableFuture.allOf(sends.toArray(CompletableFuture[]::new)).join();   // all acked or exception → rollback

        jdbc.sql("UPDATE outbox_event SET published_at = now() WHERE id IN (:ids)")
            .param("ids", rows.stream().map(OutboxRow::id).toList()).update();
        return rows.size() == props.batchSize();
    }

    @Scheduled(cron = "0 0 3 * * *")
    @SchedulerLock(name = "outbox-cleanup")
    public void cleanup() {
        jdbc.sql("DELETE FROM outbox_event WHERE published_at < now() - make_interval(secs => :s)")
            .param("s", props.retention().toSeconds()).update();
    }
}
```

### Integration test with Testcontainers

```java
@SpringBootTest
@Testcontainers
class OutboxIT {
    @Container @ServiceConnection static PostgreSQLContainer postgres = new PostgreSQLContainer("postgres:18");
    @Container @ServiceConnection static KafkaContainer kafka = new KafkaContainer("apache/kafka:4.2.0");

    @Autowired OrderService orders;

    @Test
    void publishesOrderPlacedAfterCommit() {
        Order order = orders.place(samplePlaceOrder());
        try (var consumer = testConsumer("order.events")) {
            ConsumerRecord<String, String> rec = KafkaTestUtils.getSingleRecord(consumer, "order.events", Duration.ofSeconds(10));
            assertThat(rec.key()).isEqualTo(order.getId().toString());
            assertThat(new String(rec.headers().lastHeader("eventType").value())).isEqualTo("OrderPlaced");
        }
    }

    @Test
    void noEventWhenTransactionRollsBack() {
        assertThatThrownBy(() -> orders.place(invalidPlaceOrder())).isInstanceOf(ValidationException.class);
        assertThat(countOutboxRows()).isZero();
    }
}
```

Spring Modulith also provides an **event publication registry** (persisting application events and republishing incomplete ones) and externalization of events to Kafka/AMQP, a ready-made outbox alternative for modular applications.

### Key takeaways

- A Spring outbox needs a table, a transactional writer, a relay, cleanup and metrics.
- ShedLock keeps a single active relay to preserve ordering.
- Test both successful publishing and rollback with Testcontainers.

---

## Part 6 exercises

1. Reproduce the dual-write problem by killing the app between DB commit and Kafka send.
2. Implement the polling outbox and verify no events are lost when Kafka is down for 2 minutes.
3. Replace polling with Debezium's outbox event router in Docker Compose; compare latency.
4. Stop the Debezium connector for 10 minutes and watch the replication slot's retained WAL grow.

---

# Part 7: Idempotency and Duplicate Message Handling

**Learning objectives:** define idempotency; classify operations; understand why duplicates happen and the delivery guarantees; reason about exactly-once processing; use idempotency keys for REST APIs; detect duplicates with tracking tables and unique constraints; build idempotent payment processing in Spring Boot.

## 7.1 Introduction to Idempotency

An operation is **idempotent** if performing it multiple times has the same effect as performing it once.

```
f(f(x)) = f(x)
```

| Idempotent | Not idempotent |
| --- | --- |
| `setStatus(order, SHIPPED)` | `incrementQuantity(cart, 1)` |
| `DELETE /carts/42` | `POST /payments` (charge card) without a key |
| `PUT /customers/7/address` | `balance = balance - 10` |
| "Reserve stock for order 981" (keyed by order) | "Reserve 2 mugs" (no reference) |

In distributed systems, **retries are unavoidable** (timeouts, redeliveries), so operations must be made idempotent, either naturally or with deduplication.

### Key takeaways

- Idempotent operations can be repeated without changing the result.
- Retries and redeliveries make idempotency essential.
- Non-idempotent operations need keys or deduplication.

---

## 7.2 Idempotent vs. Non-Idempotent Operations

### HTTP methods

| Method | Safe (no side effects) | Idempotent |
| --- | --- | --- |
| GET, HEAD, OPTIONS | ✓ | ✓ |
| PUT | ✗ | ✓ (replace with same representation) |
| DELETE | ✗ | ✓ (second delete: resource already gone) |
| POST | ✗ | ✗ (unless made idempotent with a key) |
| PATCH | ✗ | Depends (`set` yes, `increment` no) |

### Turning non-idempotent operations into idempotent ones

| Non-idempotent | Idempotent version |
| --- | --- |
| `quantity += 1` | `quantity = 3` (absolute value) |
| `balance -= 10` | Ledger entry with unique `transactionId` |
| "Create order" | "Create order with client-generated ID / idempotency key" |
| "Send email" | Record `emailSent(orderId, type)`; skip if already sent |
| "Append event" | Append with expected version |

```java
// Non-idempotent: retries add points repeatedly
public void addPoints(UUID customerId, int points) {
    jdbc.sql("UPDATE loyalty SET points = points + :p WHERE customer_id = :c")...;
}

// Idempotent: each award has a unique ID, so repeats are ignored
@Transactional
public void awardPoints(UUID customerId, UUID awardId, int points) {
    int inserted = jdbc.sql("""
        INSERT INTO loyalty_ledger (award_id, customer_id, points) VALUES (:a, :c, :p)
        ON CONFLICT (award_id) DO NOTHING
        """).param("a", awardId).param("c", customerId).param("p", points).update();
    if (inserted == 1) {
        jdbc.sql("UPDATE loyalty SET points = points + :p WHERE customer_id = :c")
            .param("p", points).param("c", customerId).update();
    }
}
```

### Key takeaways

- GET, PUT and DELETE are idempotent by definition; POST isn't.
- Use absolute values, unique operation IDs or ledgers to make operations idempotent.
- Track side effects like emails explicitly.

---

## 7.3 Why Duplicate Messages Occur

```mermaid
sequenceDiagram
    participant P as Producer
    participant B as Broker
    participant C as Consumer
    participant DB as Consumer DB
    P->>B: send M1
    B--xP: ack lost
    P->>B: retry M1 (duplicate 1)
    B->>C: deliver M1
    C->>DB: process M1, commit
    C--xB: crash before committing offset
    B->>C: redeliver M1 (duplicate 2)
```

| Cause | Layer |
| --- | --- |
| Producer retry after lost ack | Producer → broker |
| Outbox relay re-sending after crash | Relay |
| CDC connector restart | Relay |
| Consumer crash before offset commit/ack | Broker → consumer |
| Consumer rebalance | Broker → consumer |
| Processing timeout (`max.poll.interval.ms` exceeded) | Consumer kicked out, partition reassigned |
| Client retries HTTP after timeout | Client → API |
| User double-clicks "Pay" | UI |
| Manual replay from DLT | Operations |

### Key takeaways

- Duplicates arise from retries, crashes, rebalances, replays and users.
- They occur at every hop, not just in the broker.
- Every consumer and write API must tolerate them.

---

## 7.4 At-Most-Once Delivery

Each message is delivered **zero or one time**. Messages can be lost, never duplicated.

```mermaid
sequenceDiagram
    participant B as Broker
    participant C as Consumer
    B->>C: M1
    C->>B: commit offset FIRST
    C-xC: crash while processing
    Note over B,C: M1 never processed: lost
```

```java
// Kafka at-most-once: commit before processing (auto-commit can also behave this way)
ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
consumer.commitSync();                       // commit first
records.forEach(this::process);              // crash here → messages lost
```

| Use when | Examples |
| --- | --- |
| Losing some messages is acceptable, duplicates are not | Metrics samples, telemetry, ephemeral UI updates |

### Key takeaways

- At-most-once can lose messages but never duplicates them.
- It's achieved by acknowledging before processing.
- Suitable only for loss-tolerant data.

---

## 7.5 At-Least-Once Delivery

Each message is delivered **one or more times**. Nothing is lost, but duplicates happen.

```mermaid
sequenceDiagram
    participant B as Broker
    participant C as Consumer
    B->>C: M1
    C->>C: process M1
    C-xB: crash before commit
    B->>C: M1 again
    C->>C: process again (must be idempotent)
    C->>B: commit offset
```

```yaml
spring:
  kafka:
    consumer:
      enable-auto-commit: false
    listener:
      ack-mode: record          # Spring commits after each record is processed successfully
```

| Use when | Examples |
| --- | --- |
| Messages must not be lost | Orders, payments, inventory, almost all business events |

**At-least-once delivery + idempotent processing = effectively-once results.** This is the standard approach.

### Key takeaways

- At-least-once never loses messages but delivers duplicates.
- It's achieved by acknowledging after processing.
- Combined with idempotency, it's the default for business events.

---

## 7.6 Exactly-Once Processing Concepts

"Exactly-once **delivery**" over an unreliable network is impossible in general. What systems offer is **exactly-once processing (effects)** within defined boundaries.

| Mechanism | Scope |
| --- | --- |
| Kafka idempotent producer | No duplicates from producer retries, per partition per producer session |
| Kafka transactions + `read_committed` | Atomic consume-transform-produce within Kafka (offsets + outputs) |
| Kafka Streams `processing.guarantee=exactly_once_v2` | Exactly-once for Kafka-to-Kafka stream processing |
| Idempotent consumer + DB transaction | Exactly-once **effect** in your database |
| Flink checkpoints with transactional sinks | Exactly-once for stream processing to supported sinks |

```mermaid
flowchart LR
    subgraph kafkaonly["Kafka transactions: exactly-once"]
        IN[(input topic)] --> APP["consume + transform"] --> OUT[(output topic)]
        APP --> OFF[(offsets)]
    end
    subgraph external["Side effects outside Kafka"]
        APP2["consume"] --> DB[(PostgreSQL)]
        APP2 --> API[Stripe API]
    end
    note["Kafka transactions do NOT cover DB writes or API calls: use idempotency there"]
```

```java
// Kafka consume-transform-produce exactly-once (within Kafka)
@Bean
KafkaTransactionManager<String, String> kafkaTm(ProducerFactory<String, String> pf) {
    return new KafkaTransactionManager<>(pf);   // requires spring.kafka.producer.transaction-id-prefix
}

@KafkaListener(topics = "order.events", groupId = "order-enricher")
@Transactional("kafkaTm")
public void enrich(OrderPlaced e) {
    kafkaTemplate.send("order.enriched", e.orderId().toString(), enrichedJson(e));   // committed with the offset
}
```

### Key takeaways

- Exactly-once delivery is impossible; exactly-once effects are achievable.
- Kafka transactions give exactly-once only for Kafka-to-Kafka processing.
- For databases and external APIs, use idempotency.

---

## 7.7 Idempotency Keys

An **idempotency key** is a unique client-generated identifier sent with a request, so the server can recognize retries and return the original result instead of repeating the operation.

```mermaid
sequenceDiagram
    participant C as Client
    participant API as payment-service
    participant DB as DB
    C->>API: POST /payments, Idempotency-Key: 7f3a...
    API->>DB: insert key 7f3a (IN_PROGRESS)
    API->>API: charge card
    API->>DB: store response for 7f3a (COMPLETED)
    API--xC: response lost (timeout)
    C->>API: POST /payments, Idempotency-Key: 7f3a... (retry)
    API->>DB: key exists, COMPLETED
    API-->>C: same stored response, no second charge
```

| Rule | Why |
| --- | --- |
| Client generates the key (UUID v4/v7) once per logical operation | Retries reuse it |
| Server stores key + request fingerprint + response | Detect retries and misuse |
| Same key, different request body → 422 | Prevent accidental key reuse |
| Concurrent request with same key in progress → 409 | Avoid parallel double execution |
| Keys expire (e.g. 24 h) | Bounded storage |
| Scope keys per client/account | Avoid collisions across tenants |

The IETF draft "The Idempotency-Key HTTP Header Field" standardizes the `Idempotency-Key` header, which is widely used by payment APIs such as Stripe.

### Key takeaways

- Clients send a unique key per logical operation; retries reuse it.
- Servers store results by key and replay them for retries.
- Validate request fingerprints and handle in-progress duplicates.

---

## 7.8 Idempotent REST APIs

| Design | Example |
| --- | --- |
| Client-generated resource IDs with PUT | `PUT /orders/{clientGeneratedId}` creates or returns existing |
| `Idempotency-Key` header on POST | `POST /payments` |
| Conditional requests | `If-Match` with ETag for updates |
| Natural business keys | Unique `(customerId, cartId)` for order creation |

### Idempotency filter/interceptor

```sql
CREATE TABLE idempotency_record (
    scope          VARCHAR(100) NOT NULL,          -- client or customer id
    idem_key       VARCHAR(100) NOT NULL,
    request_hash   CHAR(64) NOT NULL,
    status         VARCHAR(20) NOT NULL,           -- IN_PROGRESS, COMPLETED
    response_code  INT,
    response_body  JSONB,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (scope, idem_key)
);
```

```java
@Service
public class IdempotencyService {
    private final JdbcClient jdbc;
    public IdempotencyService(JdbcClient jdbc) { this.jdbc = jdbc; }

    public sealed interface Outcome permits New, Replay, InProgress, Mismatch { }
    public record New() implements Outcome { }
    public record Replay(int status, String body) implements Outcome { }
    public record InProgress() implements Outcome { }
    public record Mismatch() implements Outcome { }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public Outcome begin(String scope, String key, String requestHash) {
        int inserted = jdbc.sql("""
            INSERT INTO idempotency_record (scope, idem_key, request_hash, status)
            VALUES (:s, :k, :h, 'IN_PROGRESS') ON CONFLICT DO NOTHING
            """).param("s", scope).param("k", key).param("h", requestHash).update();
        if (inserted == 1) return new New();

        var existing = jdbc.sql("SELECT request_hash, status, response_code, response_body::text FROM idempotency_record WHERE scope = :s AND idem_key = :k")
                .param("s", scope).param("k", key).query((rs, i) -> new Object[] {
                        rs.getString(1), rs.getString(2), rs.getInt(3), rs.getString(4) }).single();
        if (!existing[0].equals(requestHash)) return new Mismatch();
        if ("IN_PROGRESS".equals(existing[1])) return new InProgress();
        return new Replay((Integer) existing[2], (String) existing[3]);
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void complete(String scope, String key, int status, String body) {
        jdbc.sql("UPDATE idempotency_record SET status = 'COMPLETED', response_code = :c, response_body = CAST(:b AS jsonb) WHERE scope = :s AND idem_key = :k")
            .param("c", status).param("b", body).param("s", scope).param("k", key).update();
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void abandon(String scope, String key) {        // failed before any side effect: allow retry
        jdbc.sql("DELETE FROM idempotency_record WHERE scope = :s AND idem_key = :k AND status = 'IN_PROGRESS'")
            .param("s", scope).param("k", key).update();
    }
}
```

```java
@PostMapping("/api/payments")
public ResponseEntity<String> pay(@RequestHeader("Idempotency-Key") String key,
                                  @AuthenticationPrincipal Jwt jwt,
                                  @RequestBody String rawBody) {
    String scope = jwt.getSubject();
    String hash = DigestUtils.sha256Hex(rawBody);
    return switch (idempotency.begin(scope, key, hash)) {
        case IdempotencyService.Replay r -> ResponseEntity.status(r.status()).header("Idempotent-Replayed", "true").body(r.body());
        case IdempotencyService.InProgress p -> ResponseEntity.status(HttpStatus.CONFLICT).body("{\"error\":\"request in progress\"}");
        case IdempotencyService.Mismatch m -> ResponseEntity.unprocessableEntity().body("{\"error\":\"key reused with different body\"}");
        case IdempotencyService.New n -> {
            try {
                String body = json.writeValueAsString(paymentService.pay(json.readValue(rawBody, PaymentRequest.class), key));
                idempotency.complete(scope, key, 201, body);
                yield ResponseEntity.status(HttpStatus.CREATED).body(body);
            } catch (ValidationException e) {
                idempotency.abandon(scope, key);
                throw e;
            }
        }
    };
}
```

### Key takeaways

- Use PUT with client IDs, `Idempotency-Key` on POST, or natural unique keys.
- Store key, request hash, status and response; replay for retries.
- Return 409 for in-progress duplicates and 422 for key reuse with a different body.

---

## 7.9 Duplicate Event Detection

| Technique | How | Strength |
| --- | --- | --- |
| Event ID tracking | Store processed event IDs | Exact, general |
| Natural idempotency | Operation is idempotent by design (set status) | No storage |
| Version/sequence check | Apply only if `event.version > stored.version` | Also handles reordering |
| Unique business constraint | Unique `(order_id)` on payments | Strong DB guarantee |
| Bloom filter / cache of recent IDs | Fast probabilistic pre-check | Only as optimization (false positives) |

```java
// Version-based detection: duplicates and stale events are both ignored
@Transactional
public void on(InventoryLevelChanged e) {
    int updated = jdbc.sql("""
        UPDATE product_availability SET available = :a, version = :v
        WHERE sku = :sku AND version < :v
        """).param("a", e.available()).param("v", e.version()).param("sku", e.sku()).update();
    if (updated == 0) {
        jdbc.sql("""
            INSERT INTO product_availability (sku, available, version) VALUES (:sku, :a, :v)
            ON CONFLICT (sku) DO NOTHING
            """).param("sku", e.sku()).param("a", e.available()).param("v", e.version()).update();
    }
}
```

### Key takeaways

- Detect duplicates with event IDs, versions, unique constraints or natural idempotency.
- Version checks also protect against out-of-order events.
- Probabilistic filters only speed up checks; they don't replace them.

---

## 7.10 Processed Message Tracking

The **idempotent consumer** pattern: record each processed message ID in the same transaction as the business change.

```mermaid
sequenceDiagram
    participant K as Kafka
    participant C as Consumer
    participant DB as Consumer DB
    K->>C: event E1 (id=abc)
    C->>DB: BEGIN
    C->>DB: INSERT processed_message(abc)
    alt new message
        DB-->>C: inserted
        C->>DB: apply business change
        C->>DB: COMMIT
    else duplicate
        DB-->>C: conflict: already processed
        C->>DB: ROLLBACK / skip
    end
    C->>K: commit offset
```

```java
@Component
public class PaymentEventsConsumer {
    private final ProcessedMessages processed;
    private final OrderService orders;

    public PaymentEventsConsumer(ProcessedMessages processed, OrderService orders) {
        this.processed = processed; this.orders = orders;
    }

    @KafkaListener(topics = "payment.events", groupId = "order-service")
    @Transactional
    public void on(PaymentCompleted event, @Header("eventId") String eventId) {
        if (!processed.tryMark("order-service.payment-events", eventId)) {
            return;                                               // duplicate
        }
        orders.markPaid(event.orderId(), event.paymentId());      // same transaction as the marker
    }
}
```

| Detail | Recommendation |
| --- | --- |
| Key | `(consumer name, message id)`, so different consumers sharing a DB don't collide |
| Same transaction | Marker and business change commit atomically |
| Retention | Keep IDs longer than the maximum redelivery/replay window (e.g. 14–30 days), then purge |
| Non-transactional side effects (emails, API calls) | Use the external system's idempotency key, or a "pending → done" state with outbox |

### Key takeaways

- Store processed message IDs in the same transaction as business changes.
- Scope IDs per consumer and purge after the replay window.
- External side effects need their own idempotency mechanism.

---

## 7.11 Database-Based Deduplication

| Technique | SQL |
| --- | --- |
| Insert-if-absent | `INSERT ... ON CONFLICT DO NOTHING` (PostgreSQL), `INSERT IGNORE` (MySQL), `MERGE` |
| Upsert with version guard | `INSERT ... ON CONFLICT (id) DO UPDATE SET ... WHERE target.version < EXCLUDED.version` |
| Conditional update | `UPDATE ... WHERE status = 'PENDING'` (state transitions happen once) |

```sql
-- Upsert projection with version guard: idempotent and order-safe
INSERT INTO order_view (order_id, status, version, updated_at)
VALUES (:id, :status, :version, now())
ON CONFLICT (order_id) DO UPDATE
   SET status = EXCLUDED.status, version = EXCLUDED.version, updated_at = now()
 WHERE order_view.version < EXCLUDED.version;
```

```java
// State transition happens only once even if the command repeats
int changed = jdbc.sql("UPDATE orders SET status = 'CONFIRMED', payment_id = :p WHERE id = :id AND status = 'PENDING'")
        .param("p", paymentId).param("id", orderId).update();
if (changed == 0) {
    log.info("Order {} already confirmed or not pending; ignoring", orderId);
}
```

### Key takeaways

- Insert-if-absent, version-guarded upserts and conditional updates make writes idempotent.
- State transitions guarded by the current state run only once.
- Let the database enforce deduplication atomically.

---

## 7.12 Unique Constraints for Duplicate Prevention

Unique constraints are the **strongest** duplicate prevention: the database enforces them even under concurrency and application bugs.

```sql
-- One payment per order and purpose
ALTER TABLE payment ADD CONSTRAINT uq_payment_order UNIQUE (order_id, purpose);

-- One order per checkout session (prevents double-click duplicate orders)
ALTER TABLE orders ADD CONSTRAINT uq_orders_checkout UNIQUE (checkout_session_id);

-- One shipment per order
CREATE UNIQUE INDEX uq_shipment_order ON shipment (order_id) WHERE status <> 'CANCELLED';   -- partial unique index
```

```java
@Transactional
public Order placeOrder(PlaceOrder cmd) {
    try {
        return orders.saveAndFlush(Order.pending(cmd));             // flush to hit the constraint now
    } catch (DataIntegrityViolationException e) {
        return orders.findByCheckoutSessionId(cmd.checkoutSessionId())   // duplicate: return existing
                .orElseThrow(() -> e);
    }
}
```

When catching the violation inside a transaction, note that in PostgreSQL the transaction is aborted after an error; run the lookup in a new transaction or use `ON CONFLICT DO NOTHING` + select instead.

### Key takeaways

- Unique constraints enforce "at most one" at the database level.
- Partial unique indexes handle conditional uniqueness.
- On violation, return the existing resource; mind PostgreSQL's aborted-transaction behavior.

---

## 7.13 Idempotent Payment Processing

Payments are where duplicates cost real money.

```mermaid
sequenceDiagram
    participant O as order-service
    participant P as payment-service
    participant DB as payments DB
    participant PSP as Payment provider (Stripe)
    O->>P: AuthorizePayment(orderId=981, key=checkout-981)
    P->>DB: insert payment(order 981, key, PENDING) unique on key
    P->>PSP: create PaymentIntent, Idempotency-Key: checkout-981
    PSP-->>P: authorized pi_123
    P->>DB: update payment AUTHORIZED, store pi_123 + outbox PaymentAuthorized
    Note over O,P: duplicate command arrives
    O->>P: AuthorizePayment(orderId=981, key=checkout-981)
    P->>DB: key exists, status AUTHORIZED
    P-->>O: re-emit PaymentAuthorized (no new charge)
```

```java
@Service
public class PaymentService {
    private final PaymentRepository payments;
    private final PaymentProviderClient psp;
    private final Outbox outbox;
    private final TransactionTemplate tx;

    public PaymentService(PaymentRepository payments, PaymentProviderClient psp, Outbox outbox, PlatformTransactionManager tm) {
        this.payments = payments; this.psp = psp; this.outbox = outbox; this.tx = new TransactionTemplate(tm);
    }

    public void authorize(AuthorizePayment cmd) {
        // 1. Record intent (idempotent): unique on idempotency_key
        Payment payment = tx.execute(s -> payments.findByIdempotencyKey(cmd.idempotencyKey())
                .orElseGet(() -> payments.save(Payment.pending(cmd))));

        switch (payment.getStatus()) {
            case AUTHORIZED, DECLINED -> { republishOutcome(payment); return; }   // duplicate: same answer
            case PENDING -> { /* continue (first attempt or retry after crash) */ }
        }

        // 2. Call provider OUTSIDE the DB transaction, with the SAME idempotency key
        ProviderResult result = psp.authorize(cmd.amount(), cmd.currency(), cmd.paymentMethod(), cmd.idempotencyKey());

        // 3. Record outcome + event atomically
        tx.executeWithoutResult(s -> {
            Payment p = payments.findByIdempotencyKey(cmd.idempotencyKey()).orElseThrow();
            if (p.getStatus() != PaymentStatus.PENDING) return;                   // concurrent duplicate finished first
            if (result.approved()) {
                p.authorized(result.providerReference());
                outbox.add("Payment", p.getOrderId(), "PaymentAuthorized", new PaymentAuthorized(p.getOrderId(), p.getId()));
            } else {
                p.declined(result.reason());
                outbox.add("Payment", p.getOrderId(), "PaymentDeclined", new PaymentDeclined(p.getOrderId(), result.reason()));
            }
        });
    }
}
```

| Safeguard | Purpose |
| --- | --- |
| Unique idempotency key in payments table | One payment record per logical attempt |
| Same key passed to the provider | Provider doesn't double-charge on retries |
| Provider call outside DB transaction | No locks/connections held during slow calls |
| PENDING state survives crashes | Retry resumes with the same key; provider returns the original result |
| Reconciliation with provider reports | Catches anything missed (section 14.10) |
| Webhooks deduplicated by provider event ID | Providers also deliver at least once |

### Key takeaways

- Store a payment intent with a unique key before calling the provider.
- Pass the same key to the provider so retries can't double-charge.
- Return the recorded outcome for duplicates and reconcile with provider reports.

---

## 7.14 Implementing Idempotency in Spring Boot

A reusable building block: an `@IdempotentConsumer` aspect.

```java
@Target(ElementType.METHOD) @Retention(RetentionPolicy.RUNTIME)
public @interface IdempotentConsumer {
    String consumer();                                 // e.g. "order-service.payment-events"
    String messageIdHeader() default "eventId";
}

@Aspect
@Component
@Order(Ordered.LOWEST_PRECEDENCE - 1)                   // run INSIDE the @Transactional proxy
public class IdempotentConsumerAspect {
    private final ProcessedMessages processed;
    private final MeterRegistry meters;

    public IdempotentConsumerAspect(ProcessedMessages processed, MeterRegistry meters) {
        this.processed = processed; this.meters = meters;
    }

    @Around("@annotation(cfg)")
    public Object dedupe(ProceedingJoinPoint pjp, IdempotentConsumer cfg) throws Throwable {
        if (!TransactionSynchronizationManager.isActualTransactionActive()) {
            throw new IllegalStateException("@IdempotentConsumer requires an active transaction");
        }
        String messageId = Arrays.stream(pjp.getArgs())
                .filter(ConsumerRecord.class::isInstance).map(ConsumerRecord.class::cast)
                .map(r -> new String(r.headers().lastHeader(cfg.messageIdHeader()).value(), StandardCharsets.UTF_8))
                .findFirst().orElseThrow(() -> new IllegalArgumentException("No ConsumerRecord argument"));

        if (!processed.tryMark(cfg.consumer(), messageId)) {
            meters.counter("messages.duplicates", "consumer", cfg.consumer()).increment();
            return null;
        }
        return pjp.proceed();
    }
}

@Component
public class ShipmentEventsConsumer {
    @KafkaListener(topics = "shipment.events", groupId = "order-service")
    @Transactional
    @IdempotentConsumer(consumer = "order-service.shipment-events")
    public void on(ConsumerRecord<String, String> record) {
        // business logic runs once per eventId
    }
}
```

```java
@Component
public class ProcessedMessages {
    private final JdbcClient jdbc;
    public ProcessedMessages(JdbcClient jdbc) { this.jdbc = jdbc; }

    public boolean tryMark(String consumer, String messageId) {
        return jdbc.sql("INSERT INTO processed_message (consumer, message_id) VALUES (:c, :m) ON CONFLICT DO NOTHING")
                .param("c", consumer).param("m", UUID.fromString(messageId)).update() == 1;
    }

    @Scheduled(cron = "0 30 3 * * *")
    @SchedulerLock(name = "processed-message-purge")
    public void purge() {
        jdbc.sql("DELETE FROM processed_message WHERE processed_at < now() - interval '30 days'").update();
    }
}
```

### Testing idempotency

```java
@Test
void duplicatePaymentEventConfirmsOrderOnce() {
    var event = new PaymentCompleted(orderId, "pay-1");
    sendWithEventId("payment.events", event, "11111111-1111-1111-1111-111111111111");
    sendWithEventId("payment.events", event, "11111111-1111-1111-1111-111111111111");   // duplicate

    await().atMost(Duration.ofSeconds(10)).untilAsserted(() ->
            assertThat(orders.findById(orderId)).get().extracting(Order::getStatus).isEqualTo(OrderStatus.CONFIRMED));
    assertThat(outboxCount("OrderConfirmed", orderId)).isEqualTo(1);
}
```

### Key takeaways

- Package deduplication as an aspect or helper that runs inside the transaction.
- Count duplicates as a metric; rising counts reveal upstream issues.
- Test by sending the same event twice and asserting single effects.

---

## Part 7 exercises

1. Make `POST /api/orders` idempotent with an `Idempotency-Key`; test a retry after a simulated timeout and a key reuse with a different body.
2. Build the processed-message table and aspect; send duplicate Kafka events and verify single processing.
3. Add a unique constraint preventing two shipments per order; handle the violation gracefully.
4. Simulate a crash between the provider call and recording the outcome in `PaymentService`; prove no double charge occurs on retry.

---

# Part 8: Event-Driven Architecture (EDA)

**Learning objectives:** describe EDA and its components; distinguish domain and integration events; apply event notification, event-carried state transfer and event sourcing; design schemas, serialization and versioning; handle ordering, replay and evolution; design event-driven systems.

## 8.1 Introduction to Event-Driven Architecture

In **event-driven architecture**, components communicate by producing and consuming **events**: immutable records that something **happened**.

```mermaid
flowchart LR
    O["order-service<br/>(producer)"] -->|OrderPlaced| B[("Event broker<br/>Kafka")]
    B --> P["payment-service"]
    B --> I["inventory-service"]
    B --> N["notification-service"]
    B --> A["analytics"]
```

| Concept | Meaning |
| --- | --- |
| Event | Fact about the past: `OrderPlaced`, `PaymentFailed` |
| Command | Request to do something: `ReserveStock` (may be rejected) |
| Query | Request for data |
| Producer | Emits events without knowing consumers |
| Consumer | Reacts to events |
| Broker | Transports and stores events |

| Benefit | Cost |
| --- | --- |
| Loose coupling: producers don't know consumers | Harder to follow flows |
| Easy to add consumers | Eventual consistency |
| Temporal decoupling: consumers can be offline | Duplicates and ordering issues |
| Scalability, buffering spikes | Schema governance needed |
| Audit trail / replay | Debugging needs tracing |

### Key takeaways

- EDA connects services through events describing facts.
- Producers are decoupled from consumers in space and time.
- It trades simplicity of flow for decoupling and scalability.

---

## 8.2 Event Producers and Consumers

| Role | Responsibilities |
| --- | --- |
| Producer | Publish reliably (outbox), stable schema, meaningful names, key for ordering, include IDs and metadata |
| Consumer | Idempotent, tolerant of unknown fields and types, handle out-of-order, don't assume who else consumes |
| Broker | Durability, partitioning, retention, delivery |

### Event naming

| Good (past tense, business language) | Bad |
| --- | --- |
| `OrderPlaced` | `CreateOrder` (command), `OrderEvent` (vague) |
| `PaymentAuthorized` | `PaymentTableUpdated` (technical) |
| `ShipmentDispatched` | `SendShipment` |

### Event envelope

```json
{
  "eventId": "0193b7a0-5c1e-7c3e-9f00-1a2b3c4d5e6f",
  "eventType": "OrderPlaced",
  "schemaVersion": 2,
  "occurredAt": "2026-12-16T09:42:01.123Z",
  "source": "order-service",
  "aggregateId": "981",
  "aggregateVersion": 1,
  "correlationId": "c-77a1",
  "causationId": "cmd-55f0",
  "data": {
    "orderId": "981",
    "customerId": "c-17",
    "lines": [ { "sku": "MUG-1", "quantity": 2, "unitPrice": "12.90" } ],
    "total": "25.80",
    "currency": "EUR"
  }
}
```

The **CloudEvents** specification (CNCF) standardizes envelope attributes (`id`, `source`, `type`, `time`, `specversion`, `datacontenttype`) with bindings for Kafka, AMQP and HTTP.

### Key takeaways

- Producers publish reliable, well-named, versioned events; consumers are idempotent and tolerant.
- Name events in past tense using business language.
- Use a consistent envelope with IDs, version, time and correlation (or CloudEvents).

---

## 8.3 Domain Events and Integration Events

| | Domain event | Integration event |
| --- | --- | --- |
| Scope | Inside one service/bounded context | Between services |
| Audience | Same codebase | Other teams/services |
| Shape | Rich, may use internal types | Stable public contract |
| Transport | In-process (Spring `ApplicationEventPublisher`) | Broker (Kafka) via outbox |
| Change freedom | Change anytime | Versioned, backward compatible |

```java
// Domain event: internal
public record OrderLineAdded(Order order, OrderLine line) { }

// Integration event: public contract, only primitive/stable types
public record OrderPlacedV2(String orderId, String customerId, List<Line> lines, String total, String currency,
                            Instant placedAt) {
    public record Line(String sku, int quantity, String unitPrice) { }
}

@Component
class OrderIntegrationEventTranslator {
    private final Outbox outbox;
    OrderIntegrationEventTranslator(Outbox outbox) { this.outbox = outbox; }

    @EventListener                                     // same transaction as the domain change
    void on(OrderPlacedDomainEvent e) {
        outbox.add("Order", e.order().getId(), "OrderPlaced", OrderPlacedV2.from(e.order()));
    }
}
```

```mermaid
flowchart LR
    AGG["Order aggregate"] -->|domain events| L1["in-process listeners<br/>same service"]
    AGG -->|domain events| TR["Translator"]
    TR -->|integration event| OB[(outbox)] --> K[(Kafka)] --> OTHER[Other services]
```

### Key takeaways

- Domain events are internal and free to change; integration events are public contracts.
- Translate domain events to integration events at the boundary.
- Publish integration events through the outbox.

---

## 8.4 Event Notification Pattern

The event carries **minimal data** (IDs, type); consumers call back the producer for details if needed.

```mermaid
sequenceDiagram
    participant C as catalog-service
    participant K as Kafka
    participant S as search-service
    C->>K: ProductChanged(sku=MUG-1)
    K->>S: ProductChanged(sku=MUG-1)
    S->>C: GET /products/MUG-1
    C-->>S: full product
    S->>S: reindex
```

| Benefit | Drawback |
| --- | --- |
| Small events, simple schema | Callback load on the producer (thundering herd after bulk changes) |
| Consumers always fetch current state | Runtime coupling: producer must be available |
| Sensitive data stays in owner | Extra latency |

Good for: notifying many consumers that something changed, when they need fresh or access-controlled data.

### Key takeaways

- Event notification sends minimal data; consumers fetch details.
- It keeps events small but couples consumers to the producer at runtime.
- Use it when fresh or sensitive data must stay with the owner.

---

## 8.5 Event-Carried State Transfer

The event carries **all the data consumers need**, so they can keep local copies without callbacks.

```json
{
  "eventType": "ProductUpdated",
  "data": {
    "sku": "MUG-1", "name": "Red mug", "price": "12.90", "currency": "EUR",
    "category": "kitchen", "active": true, "version": 14
  }
}
```

| Benefit | Drawback |
| --- | --- |
| Consumers autonomous (work if producer is down) | Larger events |
| No callback load | Data duplicated in consumers |
| Lower latency | Schema evolution affects more consumers |
| | Sensitive data spreads (GDPR) |

**Compacted Kafka topics** (`cleanup.policy=compact`) keyed by entity ID keep the latest state per key forever: new consumers can bootstrap the full dataset by reading the topic from the beginning.

```bash
kafka-topics.sh --create --topic catalog.products --partitions 12 --replication-factor 3 \
  --config cleanup.policy=compact --config min.compaction.lag.ms=60000
```

### Key takeaways

- Event-carried state transfer includes full state in events.
- Consumers become autonomous at the cost of duplication and larger events.
- Compacted topics provide the latest state per key for bootstrapping.

---

## 8.6 Event Sourcing Introduction

In **event sourcing**, the events themselves are the **source of truth**: current state is derived by replaying an entity's events instead of being stored directly.

```mermaid
flowchart LR
    E1["OrderPlaced"] --> E2["ItemAdded"] --> E3["PaymentAuthorized"] --> E4["OrderShipped"]
    E4 --> STATE["Current state<br/>= fold of all events"]
```

| Event-driven architecture | Event sourcing |
| --- | --- |
| Events communicate between services | Events persist state inside a service |
| State usually stored in tables | State derived from an event store |
| Common | Specialized; used where audit/history matters |

Part 10 covers event sourcing in depth.

### Key takeaways

- Event sourcing stores state as a sequence of events.
- It's a persistence pattern, distinct from (but compatible with) EDA.
- Part 10 details it.

---

## 8.7 Event-Driven Communication Between Microservices

| Style | When |
| --- | --- |
| Pub/sub events | Notify many consumers of facts |
| Commands over messaging | Ask one service to do something asynchronously (saga steps) |
| Request/reply over messaging | Async request with correlated response |
| Event streaming | Continuous processing (Kafka Streams, Flink) |
| Queues / work distribution | Competing consumers: RabbitMQ queues, Kafka share groups (production-ready since Kafka 4.2) |

```mermaid
flowchart TB
    subgraph pubsub["Pub/sub: every group gets every event"]
        T1[(order.events)] --> G1[payment group]
        T1 --> G2[inventory group]
    end
    subgraph queue["Work queue: each message to one worker"]
        Q[(email.jobs)] --> W1[worker 1]
        Q --> W2[worker 2]
        Q --> W3[worker 3]
    end
```

| Topic design rule | Example |
| --- | --- |
| One topic per aggregate type (events of one entity type) | `order.events` |
| Key by aggregate ID | `orderId` |
| Separate command topics per receiving service | `payment.commands` |
| Partition count sized for consumer parallelism | 12–48 partitions typical |
| Retention per need | 7 days for events, compacted for state topics |

### Key takeaways

- Use pub/sub for facts, commands for directed requests and queues for work distribution.
- Organize topics by aggregate type and key by aggregate ID.
- Kafka 4.2 share groups add queue semantics to Kafka.

---

## 8.8 Event Schemas and Versioning

Events are **APIs**. Their schema must be defined, documented and versioned.

| Schema format | Pros | Cons |
| --- | --- | --- |
| JSON (with JSON Schema) | Human-readable, universal | Larger, weaker typing |
| Avro | Compact, strong schema evolution rules, Schema Registry support | Binary, needs registry |
| Protobuf | Compact, fast, good evolution | Binary, field numbers to manage |
| CloudEvents envelope | Standard metadata | Wraps any of the above |

### Schema Registry

```mermaid
sequenceDiagram
    participant P as Producer
    participant SR as Schema Registry
    participant K as Kafka
    participant C as Consumer
    P->>SR: register schema OrderPlaced v3 (compatibility check)
    SR-->>P: schema id 42 (or reject if incompatible)
    P->>K: message [magic byte, schema id 42, payload]
    K->>C: message
    C->>SR: get schema 42 (cached)
    C->>C: deserialize
```

| Compatibility mode | Allowed changes | Upgrade order |
| --- | --- | --- |
| BACKWARD (default in Confluent SR) | Delete fields, add optional fields | Consumers first |
| FORWARD | Add fields, delete optional fields | Producers first |
| FULL | Add/delete optional fields only | Any order |
| *_TRANSITIVE | Same, checked against all previous versions | |

### Avro example

```json
{
  "type": "record", "name": "OrderPlaced", "namespace": "com.shopsphere.order.events",
  "fields": [
    { "name": "orderId", "type": "string" },
    { "name": "customerId", "type": "string" },
    { "name": "total", "type": { "type": "bytes", "logicalType": "decimal", "precision": 12, "scale": 2 } },
    { "name": "currency", "type": "string", "default": "EUR" },
    { "name": "channel", "type": ["null", "string"], "default": null }
  ]
}
```

### Key takeaways

- Treat event schemas as versioned public APIs.
- Avro/Protobuf with a schema registry enforce compatibility automatically.
- Choose a compatibility mode and deploy producers/consumers in the right order.

---

## 8.9 Event Serialization and Deserialization

### Spring Kafka with JSON

```yaml
spring:
  kafka:
    producer:
      value-serializer: org.springframework.kafka.support.serializer.JacksonJsonSerializer
      properties:
        spring.json.add.type.headers: false        # don't couple consumers to producer class names
    consumer:
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.value.delegate.class: org.springframework.kafka.support.serializer.JacksonJsonDeserializer
        spring.json.value.default.type: com.shopsphere.payment.events.OrderPlaced
        spring.json.trusted.packages: com.shopsphere.*
```

`ErrorHandlingDeserializer` catches deserialization failures and passes them to the error handler (→ DLT) instead of crashing the consumer in a loop on a bad record (a "poison pill").

### Dispatching multiple event types from one topic

```java
@Component
@KafkaListener(topics = "order.events", groupId = "inventory-service")
public class OrderEventsHandler {

    @KafkaHandler
    public void on(OrderPlaced e) { /* reserve */ }

    @KafkaHandler
    public void on(OrderCancelled e) { /* release */ }

    @KafkaHandler(isDefault = true)
    public void unknown(Object e) { /* ignore unknown types: tolerant reader */ }
}
```

(Type mapping uses a type header mapped to local classes via `spring.json.type.mapping`, e.g. `OrderPlaced:com.shopsphere.inventory.events.OrderPlaced`.)

### Serialization rules

| Rule | Why |
| --- | --- |
| Money as decimal strings or Avro decimals, not doubles | Precision |
| Timestamps in ISO-8601 UTC / epoch millis | Unambiguous |
| Enums: tolerate unknown values | New values added later |
| Don't serialize JPA entities | Leaks internals, lazy-loading issues |
| Don't use Java serialization | Security and compatibility problems |

### Key takeaways

- Configure explicit serializers and wrap deserializers with error handling.
- Map type headers to local classes instead of sharing producer classes.
- Use precise types for money and time, and tolerate unknown values.

---

## 8.10 Event Ordering

Kafka guarantees order **within a partition**, not across partitions or topics.

```mermaid
flowchart LR
    subgraph topic["order.events (3 partitions)"]
        P0["P0: order 981 Placed → Paid → Shipped"]
        P1["P1: order 982 Placed → Cancelled"]
        P2["P2: order 983 Placed"]
    end
    note["Same key → same partition → ordered.<br/>No ordering between 981 and 982."]
```

| Ordering need | Technique |
| --- | --- |
| Per entity | Key by entity ID |
| Across event types of one entity | Same topic and key (or merge) |
| Across topics (e.g. payment.events vs order.events) | Not guaranteed: use versions/state machines |
| Global order | Single partition (no parallelism) - rarely acceptable |

### Ordering pitfalls

| Pitfall | Effect | Fix |
| --- | --- | --- |
| Producer retries with `max.in.flight > 1` and no idempotence | Reordering | `enable.idempotence=true` (default) |
| Changing partition count | Keys map to different partitions | Avoid; create a new topic and migrate |
| Parallel processing within a consumer | Reordering per key | Process per key sequentially (key-ordered executors, e.g. Confluent Parallel Consumer with KEY ordering) |
| Retry topics (`@RetryableTopic`) | Retried event processed after later events of same key | Use blocking retries where order matters |
| Events from different services | No order | Guard with state machine and versions |

### Handling out-of-order events

```java
@Transactional
public void on(PaymentCompleted e) {
    Optional<OrderView> view = views.findById(e.orderId());
    if (view.isEmpty()) {
        // OrderPlaced not yet seen: park the event and apply when the order arrives
        parked.save(new ParkedEvent(e.orderId(), "PaymentCompleted", json(e)));
        return;
    }
    view.get().markPaid(e.paymentId());
}

@Transactional
public void on(OrderPlaced e) {
    views.save(OrderView.from(e));
    parked.findByAggregateId(e.orderId()).forEach(this::replayParked);   // apply events that arrived early
}
```

### Key takeaways

- Kafka orders events per partition; key by entity ID.
- Retries, parallelism and partition changes can break order.
- Across topics/services, rely on versions, state machines and parking early events.

---

## 8.11 Event Replay

Because Kafka retains events, consumers can **reprocess** them: rebuild projections, fix bugs, bootstrap new services.

| Use case | How |
| --- | --- |
| New consumer needs history | Start a new group with `auto.offset.reset=earliest` |
| Bug fix in projection | Reset offsets of the group, rebuild view |
| Recover from data loss | Replay from a timestamp |
| Reprocess DLT messages | Move from DLT back to main topic |

```bash
# Reset a consumer group to a point in time (group must be inactive)
kafka-consumer-groups.sh --bootstrap-server kafka:9092 --group order-history \
  --topic order.events --reset-offsets --to-datetime 2026-12-15T00:00:00.000 --execute
```

### Blue/green projection rebuild

```mermaid
flowchart LR
    T[(order.events)] --> V1["projection v1<br/>group order-history-v1<br/>table order_view_v1 (serving)"]
    T --> V2["projection v2<br/>group order-history-v2<br/>table order_view_v2 (rebuilding from offset 0)"]
    V2 -->|caught up| SWITCH["switch reads to v2, drop v1"]
```

| Replay requirement | Why |
| --- | --- |
| Idempotent consumers | Replays reprocess events already handled |
| No side effects during replay | Don't resend emails or charge cards: disable side-effect handlers or check a replay flag |
| Sufficient retention | Events must still exist (`retention.ms`, tiered storage, or archive to object storage) |
| Schema compatibility | Old events must still deserialize |

### Key takeaways

- Kafka retention allows replaying events to rebuild or bootstrap consumers.
- Rebuild projections side by side and switch when caught up.
- Replays require idempotency, no side effects, retention and compatible schemas.

---

## 8.12 Event Evolution and Backward Compatibility

| Change | Backward compatible? | Approach |
| --- | --- | --- |
| Add optional field with default | ✓ | Directly |
| Add required field | ✗ for old producers' events | Add as optional with default |
| Remove field | Depends on mode | Mark deprecated; remove after all consumers stop using it |
| Rename field | ✗ | Add new field, populate both, migrate consumers, remove old |
| Change type | ✗ | New field or new event version |
| Change meaning | ✗ (silently dangerous) | New event type |
| Add new event type | ✓ if consumers ignore unknown types | Tolerant readers |

### Strategies for breaking changes

| Strategy | Description |
| --- | --- |
| New version, same topic | `OrderPlaced` v2 with `schemaVersion` field; consumers handle both |
| New topic | `order.events.v2`; dual-publish during migration |
| Upcasting | Consumers convert old versions to the latest shape on read |

```java
// Upcaster: convert v1 events to v2 shape before handling
public OrderPlacedV2 upcast(JsonNode node) {
    int version = node.path("schemaVersion").asInt(1);
    return switch (version) {
        case 1 -> new OrderPlacedV2(node.get("orderId").asText(), node.get("customerId").asText(),
                readLines(node), node.get("total").asText(), "EUR",       // v1 had no currency: default
                Instant.parse(node.get("occurredAt").asText()));
        case 2 -> json.treeToValue(node.get("data"), OrderPlacedV2.class);
        default -> throw new UnsupportedEventVersionException(version);
    };
}
```

### Key takeaways

- Additive optional changes are safe; renames, type and meaning changes aren't.
- Handle breaking changes with versioned events, new topics or upcasters.
- Never change an event's meaning in place.

---

## 8.13 Event-Driven System Design

### Design process

```mermaid
flowchart LR
    ES["1 Event storming<br/>domain events on a timeline"] --> BC["2 Bounded contexts<br/>and owners"]
    BC --> EV["3 Integration events<br/>and schemas"]
    EV --> TOP["4 Topics, keys,<br/>partitions, retention"]
    TOP --> REL["5 Reliability<br/>outbox, idempotency, DLT"]
    REL --> OBS["6 Observability<br/>tracing, lag, catalogs"]
```

### ShopSphere event catalog (excerpt)

| Event | Producer | Topic | Key | Consumers |
| --- | --- | --- | --- | --- |
| `OrderPlaced` | order-service | `order.events` | orderId | payment, inventory, history, analytics |
| `OrderCancelled` | order-service | `order.events` | orderId | payment, inventory, shipping, notification |
| `PaymentAuthorized` | payment-service | `payment.events` | orderId | order, history, notification |
| `StockReserved` / `OutOfStock` | inventory-service | `inventory.events` | orderId | order |
| `ShipmentDispatched` | shipping-service | `shipping.events` | orderId | order, notification, history |
| `ProductUpdated` | catalog-service | `catalog.products` (compacted) | sku | search, order, recommendations |

### Design checklist

| Area | Questions |
| --- | --- |
| Semantics | Is it a fact (event) or a request (command)? Past-tense name? |
| Ownership | One producer per event type? |
| Content | Notification or state transfer? Sensitive data? |
| Ordering | What key? Cross-topic dependencies? |
| Reliability | Outbox? Idempotent consumers? DLT and replay plan? |
| Evolution | Schema registry? Compatibility mode? |
| Retention | Replay window? Compaction? |
| Observability | Trace propagation? Lag alerts? Event catalog (AsyncAPI)? |

**AsyncAPI** documents event-driven interfaces the way OpenAPI documents REST APIs.

### Key takeaways

- Design events from the domain (event storming) and assign clear owners.
- Decide keys, topics, retention, reliability and evolution deliberately.
- Maintain an event catalog and document with AsyncAPI.

---

## Part 8 exercises

1. Run an event-storming session for ShopSphere checkout and returns; list domain and integration events.
2. Implement `ProductUpdated` with event-carried state transfer on a compacted topic; bootstrap a new search-service from it.
3. Register an Avro schema, then attempt an incompatible change and observe the registry reject it.
4. Rebuild an order-history projection from offset 0 into a new table while the old one keeps serving.

---

# Part 9: CQRS (Command Query Responsibility Segregation)

**Learning objectives:** understand CQRS and command/query separation; design write and read models; implement command and query handlers; synchronize read models; combine CQRS with events and Kafka; implement it in Spring Boot; evaluate trade-offs.

## 9.1 Introduction to CQRS

**CQRS** separates operations that **change** state (commands) from operations that **read** state (queries), often using different models and even different databases.

It builds on Bertrand Meyer's **Command-Query Separation** (CQS) principle: a method either changes state or returns data, not both. Greg Young extended it to the architectural level.

```mermaid
flowchart LR
    UI[Client] -->|commands| CMD["Command side<br/>validation, business rules"]
    CMD --> WDB[(Write model<br/>normalized PostgreSQL)]
    WDB -->|events / CDC| PROJ[Projector]
    PROJ --> RDB[(Read model<br/>denormalized views,<br/>Elasticsearch, Redis)]
    UI -->|queries| QRY["Query side<br/>no business logic"]
    QRY --> RDB
```

### Key takeaways

- CQRS splits the write model from the read model.
- Commands enforce rules; queries just read optimized views.
- The two sides can use different storage technologies.

---

## 9.2 Command vs. Query

| | Command | Query |
| --- | --- | --- |
| Purpose | Change state | Return data |
| Naming | Imperative: `PlaceOrder`, `CancelOrder` | `GetOrderById`, `SearchOrders` |
| Side effects | Yes | None |
| Result | Success/failure, ID, version | Data (DTO) |
| Validation | Business rules, invariants | Authorization, parameters |
| Scaling | Usually lower volume | Often 10–1000× more frequent |
| Consistency | Strong within the aggregate | May be eventually consistent |

```java
public sealed interface OrderCommand permits PlaceOrder, CancelOrder, ChangeShippingAddress { }
public record PlaceOrder(UUID orderId, UUID customerId, List<LineItem> lines, String idempotencyKey) implements OrderCommand { }
public record CancelOrder(UUID orderId, String reason, long expectedVersion) implements OrderCommand { }
public record ChangeShippingAddress(UUID orderId, Address address, long expectedVersion) implements OrderCommand { }

public record GetOrderDetails(UUID orderId) { }
public record SearchCustomerOrders(UUID customerId, OrderStatus status, int page, int size) { }
```

### Key takeaways

- Commands change state and enforce rules; queries return data without side effects.
- Name commands imperatively and queries descriptively.
- Their scale and consistency needs differ.

---

## 9.3 Separating Read and Write Models

| Write model | Read model |
| --- | --- |
| Normalized, aggregate-oriented | Denormalized, screen/query-oriented |
| Enforces invariants | No invariants, just data |
| Optimistic locking, transactions | Fast lookups, indexes, full-text search |
| One model | Many models (one per use case) |
| JPA entities | Flat tables, documents, cache entries |

```java
// Write model: aggregate with behavior
@Entity
public class Order {
    @Id private UUID id;
    private UUID customerId;
    @Enumerated(EnumType.STRING) private OrderStatus status;
    @OneToMany(cascade = CascadeType.ALL, orphanRemoval = true) private List<OrderLine> lines = new ArrayList<>();
    @Version private long version;

    public void cancel(String reason) {
        if (status == OrderStatus.SHIPPED) throw new OrderAlreadyShippedException(id);
        status = OrderStatus.CANCELLED;
        registerEvent(new OrderCancelled(id, reason));
    }
}

// Read model: flat, shaped for "My orders" screen
public record CustomerOrderSummary(UUID orderId, Instant placedAt, String status, BigDecimal total,
                                   int itemCount, String firstItemName, String firstItemImageUrl,
                                   String trackingNumber, String paymentStatus) { }
```

### Key takeaways

- The write model enforces invariants; read models are optimized for queries.
- You can have many read models for different screens or consumers.
- Read models contain data from multiple sources and no business logic.

---

## 9.4 CQRS Architecture

### Levels of CQRS

| Level | Description | Consistency |
| --- | --- | --- |
| 1. Separate classes, same DB | Command handlers + query handlers on the same tables (queries use SQL projections) | Strong |
| 2. Separate read tables, same DB | Read tables updated in the same transaction or by triggers/events | Strong or near-real-time |
| 3. Separate read store | Read model in another DB (Elasticsearch, Redis, MongoDB) via events | Eventual |
| 4. Event-sourced write side | Events are the write store; projections build read models | Eventual |

```mermaid
flowchart TB
    subgraph cmd["Command side"]
        API1["Command API<br/>POST/PUT/DELETE"] --> CH["Command handlers"]
        CH --> AGG["Aggregates"]
        AGG --> WS[(Write store)]
        AGG --> OB[(Outbox)]
    end
    OB --> BUS[(Kafka)]
    subgraph qry["Query side"]
        BUS --> P1["Projector: order summary"] --> R1[(PostgreSQL view)]
        BUS --> P2["Projector: search"] --> R2[(Elasticsearch)]
        BUS --> P3["Projector: dashboard counters"] --> R3[(Redis)]
        API2["Query API<br/>GET"] --> QH["Query handlers"]
        QH --> R1
        QH --> R2
        QH --> R3
    end
```

Start at level 1 or 2; move to 3 only when read needs (scale, search, shape) justify it.

### Key takeaways

- CQRS ranges from separate classes to separate stores and event sourcing.
- Command and query sides scale and evolve independently.
- Adopt the lowest level that solves the problem.

---

## 9.5 Command Handlers

A **command handler** loads the aggregate, invokes behavior, saves it and emits events, all in one transaction.

```java
@Service
public class OrderCommandHandler {
    private final OrderRepository orders;
    private final Outbox outbox;
    private final Clock clock;

    public OrderCommandHandler(OrderRepository orders, Outbox outbox, Clock clock) {
        this.orders = orders; this.outbox = outbox; this.clock = clock;
    }

    @Transactional
    public UUID handle(PlaceOrder cmd) {
        if (orders.existsById(cmd.orderId())) return cmd.orderId();              // idempotent (client-generated ID)
        Order order = Order.place(cmd.orderId(), cmd.customerId(), cmd.lines(), Instant.now(clock));
        orders.save(order);
        outbox.add("Order", order.getId(), "OrderPlaced", OrderPlaced.from(order));
        return order.getId();
    }

    @Transactional
    public long handle(CancelOrder cmd) {
        Order order = orders.findById(cmd.orderId()).orElseThrow(() -> new OrderNotFoundException(cmd.orderId()));
        if (order.getVersion() != cmd.expectedVersion()) throw new ConcurrentModificationException("Order changed");
        order.cancel(cmd.reason());
        outbox.add("Order", order.getId(), "OrderCancelled", new OrderCancelled(order.getId(), cmd.reason(), order.getVersion() + 1));
        return order.getVersion() + 1;
    }
}

@RestController
@RequestMapping("/api/orders")
class OrderCommandController {
    private final OrderCommandHandler handler;
    OrderCommandController(OrderCommandHandler handler) { this.handler = handler; }

    @PostMapping("/{id}/cancel")
    ResponseEntity<Void> cancel(@PathVariable UUID id, @RequestHeader("If-Match") long version,
                                @RequestBody CancelRequest req) {
        long newVersion = handler.handle(new CancelOrder(id, req.reason(), version));
        return ResponseEntity.accepted().eTag(String.valueOf(newVersion)).build();
    }
}
```

| Rule | Why |
| --- | --- |
| One aggregate per command | Transaction boundary |
| Validate, then mutate, then emit events | Invariants first |
| Return minimal results (ID, version) | Clients query the read side for data |
| Make commands idempotent | Retries |
| Use expected versions for concurrency | Avoid lost updates |

### Key takeaways

- Command handlers load, mutate and save one aggregate and emit events transactionally.
- Return IDs and versions, not full data.
- Make commands idempotent and version-checked.

---

## 9.6 Query Handlers

Query handlers read from read models with **no business logic** and **no writes**.

```java
@Service
@Transactional(readOnly = true)
public class OrderQueryHandler {
    private final JdbcClient jdbc;
    public OrderQueryHandler(JdbcClient jdbc) { this.jdbc = jdbc; }

    public Page<CustomerOrderSummary> handle(SearchCustomerOrders q) {
        List<CustomerOrderSummary> rows = jdbc.sql("""
                SELECT order_id, placed_at, status, total, item_count, first_item_name,
                       first_item_image_url, tracking_number, payment_status
                FROM customer_order_summary
                WHERE customer_id = :c AND (:s::text IS NULL OR status = :s)
                ORDER BY placed_at DESC
                LIMIT :limit OFFSET :offset
                """)
                .param("c", q.customerId()).param("s", q.status() == null ? null : q.status().name())
                .param("limit", q.size()).param("offset", q.page() * q.size())
                .query(CustomerOrderSummary.class).list();
        long total = jdbc.sql("SELECT count(*) FROM customer_order_summary WHERE customer_id = :c")
                .param("c", q.customerId()).query(Long.class).single();
        return new PageImpl<>(rows, PageRequest.of(q.page(), q.size()), total);
    }
}
```

| Rule | Why |
| --- | --- |
| No side effects | Queries can be cached, retried, routed to replicas |
| Return DTOs shaped for the client | No mapping work at read time |
| Authorization still applies | Customers see only their orders |
| Indicate freshness if relevant | `updatedAt` / version in response |

### Key takeaways

- Query handlers read precomputed views without business logic.
- They're side-effect free, so easily cached and scaled.
- Still enforce authorization and expose freshness.

---

## 9.7 Read Models and Write Models

| Read model example | Store | Built from |
| --- | --- | --- |
| Customer order list | PostgreSQL table | order, payment, shipping events |
| Product search | Elasticsearch/OpenSearch | catalog, inventory, review events |
| Order counts per status (dashboard) | Redis hashes | order events |
| Customer 360 view (support) | MongoDB document | events from many services |
| Daily revenue | Data warehouse | CDC/events |

```mermaid
flowchart LR
    W["Write model: Order aggregate"] -->|events| RM1["customer_order_summary"]
    W -->|events| RM2["support_order_view"]
    W -->|events| RM3["revenue_by_day"]
    PAY["Payment events"] --> RM1
    PAY --> RM2
    SHIP["Shipping events"] --> RM1
```

| Write model concerns | Read model concerns |
| --- | --- |
| Correctness, invariants, concurrency | Speed, shape, indexes |
| Normalization | Denormalization |
| Few writes per aggregate | Many reads |
| Strong consistency | Bounded staleness |

Read models are **disposable**: they can be dropped and rebuilt from events.

### Key takeaways

- Each read model serves specific queries in the most suitable store.
- Read models can combine data from several services.
- They're disposable and rebuildable from events.

---

## 9.8 Synchronizing Read and Write Databases

| Method | Latency | Consistency | Notes |
| --- | --- | --- | --- |
| Same transaction (same DB) | 0 | Strong | Only when write and read model share a DB |
| Domain events in-process after commit | ms | Eventual (lost on crash) | Simple; add rebuild capability |
| Outbox + broker + projector | ms–s | Eventual, reliable | Standard approach |
| CDC (Debezium) from write tables | ms–s | Eventual, reliable | No code changes in writer |
| Periodic batch rebuild | minutes–hours | Bounded staleness | Analytics |

```java
@Component
public class CustomerOrderSummaryProjector {
    private final JdbcClient jdbc;
    public CustomerOrderSummaryProjector(JdbcClient jdbc) { this.jdbc = jdbc; }

    @KafkaListener(topics = "order.events", groupId = "customer-order-summary")
    @Transactional
    public void on(ConsumerRecord<String, String> rec, @Header("eventType") String type) {
        JsonNode e = readTree(rec.value());
        switch (type) {
            case "OrderPlaced" -> jdbc.sql("""
                    INSERT INTO customer_order_summary
                      (order_id, customer_id, placed_at, status, total, item_count, first_item_name, version)
                    VALUES (:id, :c, :at, 'PLACED', :total, :count, :first, :v)
                    ON CONFLICT (order_id) DO NOTHING
                    """)
                    .param("id", uuid(e, "orderId")).param("c", uuid(e, "customerId"))
                    .param("at", instant(e, "placedAt")).param("total", decimal(e, "total"))
                    .param("count", e.get("lines").size()).param("first", e.get("lines").get(0).get("name").asText())
                    .param("v", e.get("version").asLong()).update();
            case "OrderCancelled" -> jdbc.sql("""
                    UPDATE customer_order_summary SET status = 'CANCELLED', version = :v
                    WHERE order_id = :id AND version < :v
                    """).param("id", uuid(e, "orderId")).param("v", e.get("version").asLong()).update();
            default -> { }
        }
    }
}
```

### Key takeaways

- Synchronize read models via outbox + broker or CDC for reliability.
- Projectors must be idempotent and version-aware.
- Keep the ability to rebuild read models from scratch.

---

## 9.9 CQRS with Event-Driven Architecture

CQRS and EDA reinforce each other: the write side publishes events; any number of read sides subscribe.

```mermaid
sequenceDiagram
    participant C as Client
    participant CMD as Command API
    participant W as Write DB + outbox
    participant K as Kafka
    participant P as Projector
    participant R as Read DB
    participant Q as Query API
    C->>CMD: POST /orders/981/cancel
    CMD->>W: update order + outbox (one tx)
    CMD-->>C: 202 Accepted, ETag v4
    W->>K: OrderCancelled v4 (relay)
    K->>P: OrderCancelled v4
    P->>R: update view to CANCELLED v4
    C->>Q: GET /orders/981 (If-None-Match / min version 4)
    Q->>R: read
    Q-->>C: CANCELLED
```

| Concern | Technique |
| --- | --- |
| UI shows stale data after a command | Version tokens, optimistic UI, push notifications (section 5.5) |
| Projection failures | DLT, alerting, rebuild |
| New read model | Replay events from the beginning (retention or compacted state topics) |
| Cross-service read models | Subscribe to several services' events |

### Key takeaways

- The write side publishes events; read sides project them.
- Handle the read-after-write gap with versions and push updates.
- New read models are built by replaying events.

---

## 9.10 CQRS Implementation Using Spring Boot

### Package structure

```
order-service/src/main/java/com/shopsphere/order/
├── command/
│   ├── OrderCommandController.java
│   ├── OrderCommandHandler.java
│   ├── PlaceOrder.java, CancelOrder.java
│   └── domain/Order.java, OrderRepository.java
├── query/
│   ├── OrderQueryController.java
│   ├── OrderQueryHandler.java
│   ├── CustomerOrderSummary.java
│   └── projection/CustomerOrderSummaryProjector.java
└── outbox/
```

### Separate data sources for write and read (optional)

```yaml
shop:
  datasource:
    write:
      url: jdbc:postgresql://orders-primary:5432/orders
    read:
      url: jdbc:postgresql://orders-read:5432/orders_read
```

```java
@Configuration
public class DataSourceConfig {

    @Bean @Primary
    @ConfigurationProperties("shop.datasource.write")
    DataSourceProperties writeProps() { return new DataSourceProperties(); }

    @Bean @Primary
    DataSource writeDataSource(@Qualifier("writeProps") DataSourceProperties p) {
        return p.initializeDataSourceBuilder().type(HikariDataSource.class).build();
    }

    @Bean
    @ConfigurationProperties("shop.datasource.read")
    DataSourceProperties readProps() { return new DataSourceProperties(); }

    @Bean
    DataSource readDataSource(@Qualifier("readProps") DataSourceProperties p) {
        return p.initializeDataSourceBuilder().type(HikariDataSource.class).build();
    }

    @Bean
    JdbcClient readJdbcClient(@Qualifier("readDataSource") DataSource ds) { return JdbcClient.create(ds); }
}
```

### Query controller

```java
@RestController
@RequestMapping("/api/customers/{customerId}/orders")
class OrderQueryController {
    private final OrderQueryHandler queries;
    OrderQueryController(OrderQueryHandler queries) { this.queries = queries; }

    @GetMapping
    @PreAuthorize("#customerId.toString() == authentication.name")
    Page<CustomerOrderSummary> list(@PathVariable UUID customerId,
                                    @RequestParam(required = false) OrderStatus status,
                                    @RequestParam(defaultValue = "0") int page,
                                    @RequestParam(defaultValue = "20") @Max(100) int size) {
        return queries.handle(new SearchCustomerOrders(customerId, status, page, size));
    }
}
```

Frameworks like **Axon Framework** provide command/query/event buses, aggregates and projections out of the box; plain Spring is enough for most services.

### Key takeaways

- Separate command and query packages, handlers and controllers.
- Optionally use separate data sources for write and read stores.
- Plain Spring suffices; Axon offers a full CQRS/ES framework.

---

## 9.11 CQRS with Kafka

```mermaid
flowchart LR
    CMDAPI[Command API] --> WDB[(orders DB + outbox)]
    WDB --> DBZ[Debezium] --> T[(order.events)]
    T --> PJ1["Projector (Spring Kafka)<br/>→ PostgreSQL read DB"]
    T --> KS["Kafka Streams app<br/>→ order-counts state store"]
    KS --> IQ["Interactive queries<br/>GET /stats/orders-by-status"]
```

### Kafka Streams read model with interactive queries

```java
@Configuration
@EnableKafkaStreams
public class OrderStatsTopology {

    @Bean
    KTable<String, Long> ordersByStatus(StreamsBuilder builder) {
        return builder.stream("order.events", Consumed.with(Serdes.String(), orderEventSerde()))
                .filter((orderId, e) -> e.status() != null)
                .groupBy((orderId, e) -> e.status(), Grouped.with(Serdes.String(), orderEventSerde()))
                .count(Materialized.as("orders-by-status-store"));
        // note: counts every status event; a real model would track current status per order (aggregate by key first)
    }
}

@RestController
class OrderStatsController {
    private final StreamsBuilderFactoryBean factory;
    OrderStatsController(StreamsBuilderFactoryBean factory) { this.factory = factory; }

    @GetMapping("/api/stats/orders/{status}")
    long count(@PathVariable String status) {
        ReadOnlyKeyValueStore<String, Long> store = factory.getKafkaStreams()
                .store(StoreQueryParameters.fromNameAndType("orders-by-status-store", QueryableStoreTypes.keyValueStore()));
        Long v = store.get(status);
        return v == null ? 0 : v;
    }
}
```

| Option | Read model lives in |
| --- | --- |
| Spring Kafka listener + DB | Any database (most flexible) |
| Kafka Streams state store | Local RocksDB, queryable via interactive queries |
| Kafka Connect sink connector | Elasticsearch, JDBC, Redis without code |
| ksqlDB / Flink SQL | Materialized views via SQL |

### Key takeaways

- Kafka carries events from the write side to projectors.
- Projections can be Spring listeners, Kafka Streams stores or sink connectors.
- Kafka Streams interactive queries serve read models directly.

---

## 9.12 CQRS Benefits and Trade-offs

| Benefit | Trade-off |
| --- | --- |
| Read and write scale independently | More moving parts |
| Read models optimized per query | Eventual consistency between sides |
| Simpler write model (no query concerns) | Duplicate data, more storage |
| Different technologies per side | Projection code, ordering and idempotency |
| Easy to add new views from events | Rebuild/replay operations needed |
| Natural fit with events and event sourcing | Team must understand the pattern |

### Key takeaways

- CQRS gives independent scaling, optimized reads and flexible views.
- It costs complexity, eventual consistency and extra infrastructure.
- Benefits grow with read/write asymmetry and query complexity.

---

## 9.13 When to Use and Avoid CQRS

| Use CQRS when | Avoid CQRS when |
| --- | --- |
| Reads vastly outnumber writes with different shapes | Simple CRUD with matching read/write shapes |
| Queries combine data from several services | One service, simple queries |
| Search, analytics or dashboards need specialized stores | Strong read-after-write needed everywhere |
| Complex domain logic on the write side | Small team, tight deadline, little domain complexity |
| Event sourcing is used | The team is new to distributed systems |

```mermaid
flowchart TD
    Q1{"Cross-service or<br/>complex read needs?"} -->|no| CRUD[Plain CRUD / level 1 CQRS]
    Q1 -->|yes| Q2{"Can tolerate seconds<br/>of staleness?"}
    Q2 -->|no| L2["Level 2: read tables in same transaction<br/>or API composition"]
    Q2 -->|yes| L3["Level 3: separate read store via events"]
```

Apply CQRS **per bounded context or per use case**, not to the whole system.

### Key takeaways

- Use CQRS for asymmetric, complex or cross-service reads.
- Avoid it for simple CRUD and where staleness is unacceptable.
- Apply it selectively, not system-wide.

---

## Part 9 exercises

1. Split order-service into command and query packages with a `customer_order_summary` read model.
2. Build a projection from order, payment and shipping events; rebuild it from scratch with a new consumer group.
3. Implement a Kafka Streams order-count read model with an interactive query endpoint.
4. Decide for five ShopSphere features whether CQRS is justified and at which level.

---

# Part 10: Event Sourcing

**Learning objectives:** understand event sourcing and contrast it with CRUD; model aggregates as event streams; design an event store; rebuild state, replay events and use snapshots; version and evolve events; combine event sourcing with CQRS; implement it and weigh the trade-offs.

## 10.1 Introduction to Event Sourcing

**Event sourcing** persists the state of an entity as an **append-only sequence of events**. The current state is computed by applying all events in order.

```mermaid
flowchart LR
    subgraph stream["Stream: order-981"]
        E1["1 OrderPlaced<br/>2 mugs, 25.80"] --> E2["2 ShippingAddressChanged"] --> E3["3 PaymentAuthorized"] --> E4["4 OrderShipped"]
    end
    stream -->|"replay / fold"| S["State: SHIPPED, paid,<br/>address B, total 25.80"]
```

Think of a bank account statement: the balance isn't stored as the truth; the list of transactions is, and the balance is derived from it.

### Key takeaways

- Event sourcing stores every state change as an immutable event.
- Current state is derived by replaying events.
- The event log is the source of truth.

---

## 10.2 Traditional CRUD vs. Event Sourcing

| | CRUD | Event sourcing |
| --- | --- | --- |
| Stored | Current state (row) | All changes (events) |
| Update | Overwrite | Append |
| History | Lost (unless audited separately) | Complete, built-in |
| Audit | Extra tables/triggers | Natural |
| "Why is it in this state?" | Hard to answer | Read the stream |
| Temporal queries ("state on Dec 1") | Hard | Replay until that point |
| Queries across entities | SQL on tables | Needs projections (CQRS) |
| Schema changes | Migrate rows | Version events, upcast |
| Complexity | Low | High |

```sql
-- CRUD: only the latest state
UPDATE orders SET status = 'CANCELLED', updated_at = now() WHERE id = '981';
-- previous status, who changed it and why: gone

-- Event sourcing: append a fact
INSERT INTO events (stream_id, version, event_type, payload)
VALUES ('order-981', 5, 'OrderCancelled', '{"reason":"customer request","by":"c-17"}');
```

### Key takeaways

- CRUD overwrites state; event sourcing appends facts.
- Event sourcing gives history, audit and temporal queries for free.
- It requires projections for queries and careful event versioning.

---

## 10.3 Events as the Source of Truth

| Principle | Consequence |
| --- | --- |
| Events are immutable | Never update or delete; correct with new events (`PaymentCorrected`) |
| Events are facts in the past tense | Can't be rejected; validation happens before appending |
| State is derived | Any number of state representations can be built |
| Append is the only write | Simple, fast, easy to replicate |
| Order matters within a stream | Version numbers per stream |

```mermaid
flowchart LR
    CMD["Command: CancelOrder"] --> AGG["Aggregate (rehydrated)<br/>checks rules"]
    AGG -->|rejected| ERR[Error]
    AGG -->|accepted| EV["New event: OrderCancelled"]
    EV --> STORE[(Event store: append)]
    STORE --> PROJ[Projections update read models]
```

GDPR's right to erasure conflicts with immutability. Common solutions: keep personal data out of events (store references), or **crypto-shredding** (encrypt personal fields with a per-customer key and delete the key).

### Key takeaways

- Events are immutable facts; corrections are new events.
- Commands are validated before events are appended.
- Handle personal data with references or crypto-shredding.

---

## 10.4 Event Store Fundamentals

An **event store** is a database optimized for appending events to streams and reading streams in order.

| Capability | Purpose |
| --- | --- |
| Append to stream with expected version | Optimistic concurrency |
| Read stream forward from version N | Rehydrate aggregates |
| Read all events globally in order | Projections |
| Subscriptions | Push new events to projectors |
| Snapshots (optional) | Faster rehydration |

| Event store options | Notes |
| --- | --- |
| EventStoreDB / KurrentDB | Purpose-built event database |
| PostgreSQL table | Simple, transactional, common in practice |
| Axon Server | Event store for Axon Framework |
| Kafka | Good event log and transport, but weak as primary event store (no per-stream optimistic concurrency, no efficient per-entity reads) |
| DynamoDB/Cosmos DB with conditional writes | Cloud-native options |

### PostgreSQL event store schema

```sql
CREATE TABLE event_store (
    global_position BIGSERIAL PRIMARY KEY,           -- global order for projections
    stream_id       VARCHAR(200) NOT NULL,           -- e.g. 'order-981'
    stream_version  BIGINT NOT NULL,                 -- 1, 2, 3 ... per stream
    event_id        UUID NOT NULL UNIQUE,
    event_type      VARCHAR(200) NOT NULL,
    event_version   INT NOT NULL DEFAULT 1,          -- schema version
    payload         JSONB NOT NULL,
    metadata        JSONB,
    occurred_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_id, stream_version)               -- optimistic concurrency guard
);
CREATE INDEX idx_event_store_stream ON event_store (stream_id, stream_version);
```

The `UNIQUE (stream_id, stream_version)` constraint rejects a second writer that read the same version: exactly optimistic locking.

### Key takeaways

- Event stores append to streams with expected-version checks and read streams in order.
- PostgreSQL works well as a simple event store.
- Kafka is excellent transport but a weak primary event store.

---

## 10.5 Event Streams

A **stream** is the ordered sequence of events for one aggregate instance.

| Concept | Example |
| --- | --- |
| Stream ID | `order-981`, `cart-c17-2026-12-16` |
| Stream version | Number of events in the stream; increments by 1 |
| Category | `order` (all order streams), used for projections |
| `$all` / global stream | Every event in commit order |

```mermaid
flowchart TB
    subgraph all["Global log ordered by position"]
        G1["pos 101: order-981 v1 OrderPlaced"]
        G2["pos 102: order-982 v1 OrderPlaced"]
        G3["pos 103: order-981 v2 PaymentAuthorized"]
        G4["pos 104: cart-17 v8 ItemRemoved"]
    end
    G1 -.-> S1["stream order-981: v1, v2"]
    G3 -.-> S1
    G2 -.-> S2["stream order-982: v1"]
```

Keep streams **short-lived and small** where possible (one order, one cart, one payment); long-lived streams (an account open for years) need snapshots or "closing the books" (start a new stream per period with an opening balance event).

### Key takeaways

- Each aggregate instance has its own ordered stream with versions.
- A global log orders all events for projections.
- Keep streams small or use snapshots and period-based streams.

---

## 10.6 Aggregate and Event Modeling

An event-sourced aggregate has two kinds of methods: **command methods** (validate and produce events) and **apply methods** (change state from events, no validation).

```java
public sealed interface OrderEvent permits OrderPlaced, OrderItemAdded, OrderCancelled, OrderPaid { }
public record OrderPlaced(UUID orderId, UUID customerId, Instant at) implements OrderEvent { }
public record OrderItemAdded(UUID orderId, String sku, int qty, BigDecimal unitPrice) implements OrderEvent { }
public record OrderPaid(UUID orderId, String paymentId) implements OrderEvent { }
public record OrderCancelled(UUID orderId, String reason) implements OrderEvent { }

public final class OrderAggregate {
    private UUID id;
    private OrderStatus status;
    private final Map<String, Integer> quantities = new HashMap<>();
    private BigDecimal total = BigDecimal.ZERO;
    private long version;                                    // events applied so far
    private final List<OrderEvent> uncommitted = new ArrayList<>();

    // ----- command methods: validate, then raise events -----
    public static OrderAggregate place(UUID id, UUID customerId, Instant now) {
        OrderAggregate o = new OrderAggregate();
        o.raise(new OrderPlaced(id, customerId, now));
        return o;
    }

    public void addItem(String sku, int qty, BigDecimal price) {
        if (status != OrderStatus.PLACED) throw new IllegalStateException("Order not modifiable");
        if (qty <= 0) throw new IllegalArgumentException("qty must be positive");
        raise(new OrderItemAdded(id, sku, qty, price));
    }

    public void cancel(String reason) {
        if (status == OrderStatus.CANCELLED) return;          // idempotent
        if (status == OrderStatus.PAID) throw new IllegalStateException("Refund required");
        raise(new OrderCancelled(id, reason));
    }

    // ----- apply methods: no validation, just state change -----
    private void apply(OrderEvent e) {
        switch (e) {
            case OrderPlaced p -> { id = p.orderId(); status = OrderStatus.PLACED; }
            case OrderItemAdded i -> {
                quantities.merge(i.sku(), i.qty(), Integer::sum);
                total = total.add(i.unitPrice().multiply(BigDecimal.valueOf(i.qty())));
            }
            case OrderPaid p -> status = OrderStatus.PAID;
            case OrderCancelled c -> status = OrderStatus.CANCELLED;
        }
        version++;
    }

    private void raise(OrderEvent e) { apply(e); uncommitted.add(e); }

    public static OrderAggregate rehydrate(List<OrderEvent> history) {
        OrderAggregate o = new OrderAggregate();
        history.forEach(o::apply);
        return o;
    }

    public List<OrderEvent> uncommittedEvents() { return List.copyOf(uncommitted); }
    public void markCommitted() { uncommitted.clear(); }
    public long version() { return version; }
    public long versionBeforeUncommitted() { return version - uncommitted.size(); }
}
```

| Modeling rule | Why |
| --- | --- |
| Events describe business facts, not field changes | `ShippingAddressChanged`, not `OrderUpdated` |
| Apply methods never fail or call external systems | Replays must be deterministic |
| Commands validate against current state | Invariants |
| Small aggregates | Short streams, less contention |

### Key takeaways

- Command methods validate and raise events; apply methods mutate state.
- Apply must be deterministic and side-effect free.
- Model events as business facts with fine-grained meaning.

---

## 10.7 Rebuilding Application State

```java
@Repository
public class EventSourcedOrderRepository {
    private final JdbcClient jdbc;
    private final EventSerializer serializer;

    public EventSourcedOrderRepository(JdbcClient jdbc, EventSerializer serializer) {
        this.jdbc = jdbc; this.serializer = serializer;
    }

    public OrderAggregate load(UUID orderId) {
        List<OrderEvent> events = jdbc.sql("""
                SELECT event_type, event_version, payload::text FROM event_store
                WHERE stream_id = :s ORDER BY stream_version
                """).param("s", "order-" + orderId)
                .query((rs, i) -> serializer.deserialize(rs.getString(1), rs.getInt(2), rs.getString(3)))
                .list();
        if (events.isEmpty()) throw new OrderNotFoundException(orderId);
        return OrderAggregate.rehydrate(events);
    }

    @Transactional
    public void save(UUID orderId, OrderAggregate order) {
        long expected = order.versionBeforeUncommitted();
        long v = expected;
        for (OrderEvent e : order.uncommittedEvents()) {
            v++;
            try {
                jdbc.sql("""
                    INSERT INTO event_store (stream_id, stream_version, event_id, event_type, event_version, payload)
                    VALUES (:s, :v, :id, :type, :ev, CAST(:p AS jsonb))
                    """).param("s", "order-" + orderId).param("v", v).param("id", UUID.randomUUID())
                    .param("type", e.getClass().getSimpleName()).param("ev", 1)
                    .param("p", serializer.serialize(e)).update();
            } catch (DuplicateKeyException ex) {
                throw new ConcurrencyException("Stream order-" + orderId + " changed since version " + expected);
            }
        }
        order.markCommitted();
    }
}

@Service
public class OrderApplicationService {
    private final EventSourcedOrderRepository repo;
    public OrderApplicationService(EventSourcedOrderRepository repo) { this.repo = repo; }

    @Retryable(includes = ConcurrencyException.class, maxRetries = 3)    // Spring Framework 7 resilience
    public void cancel(UUID orderId, String reason) {
        OrderAggregate order = repo.load(orderId);       // rehydrate
        order.cancel(reason);                            // decide
        repo.save(orderId, order);                       // append with expected version
    }
}
```

```mermaid
sequenceDiagram
    participant S as Application service
    participant ES as Event store
    participant A as Aggregate
    S->>ES: read stream order-981
    ES-->>S: events v1..v4
    S->>A: rehydrate (apply v1..v4)
    S->>A: cancel()
    A-->>S: new event OrderCancelled
    S->>ES: append at v5 expecting v4
    ES-->>S: ok (or conflict, then retry)
```

### Key takeaways

- Load by reading the stream and applying events; save by appending with an expected version.
- The unique `(stream, version)` constraint detects concurrent writers.
- Retry the command on conflicts.

---

## 10.8 Event Replay

| Replay purpose | Scope |
| --- | --- |
| Rehydrate an aggregate | One stream |
| Build a new projection | All events of a category / global log |
| Fix a buggy projection | Drop and rebuild |
| Debug / audit | Replay up to a point in time |
| Test new business logic against history | Replay into a test projection |

```java
@Component
public class ProjectionRebuilder {
    private final JdbcClient jdbc;
    private final Map<String, Projection> projections;

    public ProjectionRebuilder(JdbcClient jdbc, List<Projection> list) {
        this.jdbc = jdbc;
        this.projections = list.stream().collect(Collectors.toMap(Projection::name, p -> p));
    }

    public void rebuild(String projectionName) {
        Projection p = projections.get(projectionName);
        p.reset();                                                   // truncate its tables
        long position = 0;
        while (true) {
            List<StoredEvent> batch = jdbc.sql("""
                    SELECT global_position, stream_id, event_type, event_version, payload::text
                    FROM event_store WHERE global_position > :pos ORDER BY global_position LIMIT 1000
                    """).param("pos", position).query(StoredEvent.class).list();
            if (batch.isEmpty()) break;
            batch.forEach(p::handle);
            position = batch.getLast().globalPosition();
            p.saveCheckpoint(position);
        }
    }
}
```

A subtle issue with `BIGSERIAL` global positions: concurrent transactions may commit out of sequence order, so a projector reading "position > N" can skip an event that commits later with a smaller number. Mitigations: read only events older than a small delay, track gaps, or use a single-writer append / dedicated event store with gap-free positions.

### Key takeaways

- Replay rebuilds aggregates and projections from history.
- Projections track a checkpoint (last global position processed).
- Watch for commit-order gaps when using database sequences as positions.

---

## 10.9 Snapshots

A **snapshot** stores an aggregate's state at a version, so rehydration starts there instead of from event 1.

```mermaid
flowchart LR
    SNAP["Snapshot at v500<br/>(serialized state)"] --> E501[v501] --> E502[v502] --> E503[v503]
    E503 --> STATE["Current state<br/>= snapshot + 3 events"]
```

```sql
CREATE TABLE snapshot_store (
    stream_id       VARCHAR(200) PRIMARY KEY,
    stream_version  BIGINT NOT NULL,
    snapshot_type   VARCHAR(200) NOT NULL,
    snapshot_schema INT NOT NULL,
    state           JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

```java
public OrderAggregate load(UUID id) {
    Optional<Snapshot> snap = snapshots.find("order-" + id);
    long fromVersion = snap.map(Snapshot::streamVersion).orElse(0L);
    OrderAggregate agg = snap.map(s -> OrderAggregate.fromSnapshot(s.state())).orElseGet(OrderAggregate::new);
    eventsAfter("order-" + id, fromVersion).forEach(agg::applyHistorical);
    return agg;
}

// after saving: snapshot every 100 events (asynchronously is fine)
if (agg.version() % 100 == 0) snapshots.save("order-" + id, agg.version(), agg.toSnapshot());
```

| Rule | Why |
| --- | --- |
| Snapshots are a cache, not truth | Can be deleted and recreated anytime |
| Version the snapshot schema | Aggregate code changes invalidate old snapshots |
| Take them only when needed | Short streams don't need them |
| Create asynchronously | Don't slow down command handling |

### Key takeaways

- Snapshots speed up rehydration of long streams.
- They're disposable caches, versioned by schema.
- Use them only when streams get long.

---

## 10.10 Event Versioning

Events stored years ago must still be readable by today's code.

| Technique | How |
| --- | --- |
| Weak schema / tolerant deserialization | Missing fields get defaults; unknown fields ignored |
| Version number per event type | `event_version` column/header |
| **Upcasting** | Transform old event versions to the latest on read |
| New event type | `OrderPlacedV2` when meaning changes |
| Copy-transform stream migration | Rewrite streams into a new store (rare, risky) |

```java
public interface Upcaster {
    boolean canUpcast(String type, int version);
    JsonNode upcast(JsonNode payload);
    int targetVersion();
}

@Component
class OrderItemAddedV1toV2 implements Upcaster {           // v1 stored price as a double in cents
    public boolean canUpcast(String type, int v) { return type.equals("OrderItemAdded") && v == 1; }
    public int targetVersion() { return 2; }
    public JsonNode upcast(JsonNode p) {
        ObjectNode n = p.deepCopy();
        long cents = n.remove("priceCents").asLong();
        n.put("unitPrice", BigDecimal.valueOf(cents, 2).toPlainString());
        n.put("currency", "EUR");
        return n;
    }
}

@Component
public class EventSerializer {
    private final List<Upcaster> upcasters;
    private final JsonMapper json;
    public EventSerializer(List<Upcaster> upcasters, JsonMapper json) { this.upcasters = upcasters; this.json = json; }

    public OrderEvent deserialize(String type, int version, String payload) {
        JsonNode node = json.readTree(payload);
        int v = version;
        boolean changed = true;
        while (changed) {                                      // chain v1 → v2 → v3
            changed = false;
            for (Upcaster u : upcasters) {
                if (u.canUpcast(type, v)) { node = u.upcast(node); v = u.targetVersion(); changed = true; }
            }
        }
        return json.treeToValue(node, classFor(type));
    }
}
```

### Key takeaways

- Stored events must remain readable forever.
- Version events and upcast old versions to the current shape on read.
- Create new event types when meaning changes.

---

## 10.11 Event Schema Evolution

| Change | Strategy |
| --- | --- |
| Add optional field | Default value in code |
| Remove field | Stop reading it; keep it in old events |
| Rename field | Upcaster maps old name to new |
| Split event (`OrderUpdated` → `AddressChanged` + `ItemsChanged`) | Upcaster emitting multiple events, or interpret old event in apply |
| Merge events | New event type going forward; old ones still applied |
| Change meaning | New event type, never reuse |
| Fix wrong historical data | Compensating/correction event, not editing history |

| Practice | Benefit |
| --- | --- |
| Contract tests with stored event samples from production (anonymized) | Detect breaking deserialization early |
| Keep old event classes or upcasters forever | History stays readable |
| Separate internal (stored) events from integration events | Evolve storage without breaking consumers |
| Store schema version with each event | Deterministic upcasting |

### Key takeaways

- Evolve events additively; use upcasters for renames and splits.
- Never edit history; append corrections.
- Keep stored events and published integration events separate.

---

## 10.12 Event Sourcing with CQRS

Event sourcing **requires** CQRS for anything but loading by ID: you can't efficiently query "all orders over 100 EUR placed yesterday" from event streams.

```mermaid
flowchart LR
    CMD[Commands] --> AGG["Aggregates<br/>(rehydrated from streams)"]
    AGG -->|append| ES[(Event store)]
    ES -->|subscription / polling by global position| P1["Projector: order list"] --> R1[(PostgreSQL)]
    ES --> P2["Projector: search"] --> R2[(Elasticsearch)]
    ES --> PUB["Publisher: integration events"] --> K[(Kafka)]
    Q[Queries] --> R1
    Q --> R2
```

| Component | Role |
| --- | --- |
| Event store | Write model / source of truth |
| Projectors with checkpoints | Build read models |
| Integration event publisher | Translate stored events into public events (outbox not needed: the event store **is** the outbox) |
| Query side | Read models only |

### Key takeaways

- Event-sourced systems use CQRS read models for queries.
- Projectors subscribe to the event store with checkpoints.
- The event store doubles as the outbox for integration events.

---

## 10.13 Event Sourcing Implementation Concepts

| Concern | Approach |
| --- | --- |
| Optimistic concurrency | Expected version on append |
| Idempotent commands | Command ID stored in event metadata; check before appending |
| Projections | Checkpointed, idempotent, rebuildable |
| Publishing | Poll event store by position or subscription → Kafka |
| Snapshots | Every N events, asynchronous |
| Upcasting | On read |
| Personal data | References or crypto-shredding |
| Testing | Given events, when command, then events |

### Given-When-Then aggregate tests

```java
class OrderAggregateTest {
    @Test
    void cancellingPlacedOrderRaisesOrderCancelled() {
        // given
        var order = OrderAggregate.rehydrate(List.of(
                new OrderPlaced(ID, CUSTOMER, NOW),
                new OrderItemAdded(ID, "MUG-1", 2, new BigDecimal("12.90"))));
        // when
        order.cancel("changed mind");
        // then
        assertThat(order.uncommittedEvents()).containsExactly(new OrderCancelled(ID, "changed mind"));
    }

    @Test
    void cannotCancelPaidOrder() {
        var order = OrderAggregate.rehydrate(List.of(new OrderPlaced(ID, CUSTOMER, NOW), new OrderPaid(ID, "p-1")));
        assertThatThrownBy(() -> order.cancel("late")).isInstanceOf(IllegalStateException.class);
    }
}
```

| Framework/tool | Notes |
| --- | --- |
| Axon Framework + Axon Server | Full CQRS/ES for Java/Spring |
| EventStoreDB/KurrentDB Java client | Purpose-built store |
| Eventuate | Event sourcing + sagas |
| Plain Spring + PostgreSQL | Simple, transparent, as shown here |

### Key takeaways

- Implement concurrency, idempotency, projections, publishing, snapshots and upcasting.
- Test aggregates with given-events/when-command/then-events.
- Use Axon or EventStoreDB for full frameworks, or plain Spring for transparency.

---

## 10.14 Challenges and Trade-offs

| Challenge | Mitigation |
| --- | --- |
| Learning curve | Apply only where valuable; train the team |
| Eventual consistency of read models | Read-your-writes techniques |
| Event versioning forever | Upcasters, contract tests |
| Querying | CQRS projections |
| Long streams | Snapshots, period-based streams |
| GDPR / data deletion | Crypto-shredding, references |
| Projection rebuild time | Parallel rebuilds, snapshots of projections |
| Debugging bad events | Correction events; tooling to inspect streams |
| Storage growth | Archiving, tiered storage |

| Good fit | Poor fit |
| --- | --- |
| Audit-heavy domains: finance, payments, ledgers, insurance claims | Simple CRUD (product descriptions, settings) |
| Complex state transitions with business meaning | Data mostly read, rarely changed |
| Need for temporal queries/"what if" analysis | Teams without event-driven experience under deadline pressure |
| Collaborative domains with conflict handling | Heavy reporting directly on the write model |

### Key takeaways

- Event sourcing brings audit, history and flexibility at significant complexity cost.
- Use it in audit-heavy, behavior-rich domains.
- Avoid it for simple CRUD data.

---

## Part 10 exercises

1. Implement the event-sourced `OrderAggregate` with a PostgreSQL event store and optimistic concurrency.
2. Write Given-When-Then tests for placing, adding items, paying and cancelling.
3. Add snapshots every 50 events and measure rehydration time for a 10,000-event stream.
4. Change `OrderItemAdded` from cents to decimal with currency, and write an upcaster with a test using a stored v1 event.

---

# Part 11: Distributed Locking and Concurrency Control

**Learning objectives:** understand race conditions across services; compare local and distributed locks; apply optimistic and pessimistic locking; implement database and Redis locks with Redisson; manage lease time, renewal and deadlocks; use fencing tokens; prevent overselling inventory.

## 11.1 Introduction to Distributed Locking

A **distributed lock** ensures that only one process, across many machines, performs a critical operation at a time.

```mermaid
flowchart LR
    P1["order-service pod 1"] -->|acquire lock: job-daily-report| LS[("Lock service<br/>DB / Redis / etcd")]
    P2["order-service pod 2"] -->|acquire: denied| LS
    P3["order-service pod 3"] -->|acquire: denied| LS
    LS -->|granted| P1
```

| Use case | Example |
| --- | --- |
| Run a scheduled job once across replicas | Daily settlement report |
| Serialize access to an external resource | Only one process calls a rate-limited supplier API per account |
| Leader election | One instance consumes a non-partitioned source |
| Coarse mutual exclusion | Rebuilding a cache |

Distributed locks are harder than they look: processes pause (GC), clocks drift and networks partition. Prefer **database constraints, optimistic concurrency and single-writer designs** wherever possible; use locks when nothing simpler works.

### Key takeaways

- Distributed locks provide mutual exclusion across machines.
- They're needed for jobs, external resources and leader election.
- Prefer simpler concurrency control when possible.

---

## 11.2 Local Locks vs. Distributed Locks

| | Local lock (`synchronized`, `ReentrantLock`) | Distributed lock |
| --- | --- | --- |
| Scope | One JVM | All instances |
| Failure | Released when thread exits or JVM dies | Needs expiry (lease) because holder may die |
| Latency | Nanoseconds | Milliseconds (network) |
| Correctness | Guaranteed by JVM memory model | Depends on timing assumptions |

```java
// WRONG in a scaled-out service: each pod has its own lock
private final ReentrantLock lock = new ReentrantLock();

public void reserve(String sku, int qty) {
    lock.lock();                 // pod 1 and pod 2 both enter simultaneously
    try { /* read stock, check, write */ }
    finally { lock.unlock(); }
}
```

### Key takeaways

- JVM locks don't protect anything across instances.
- Distributed locks need leases because holders can die.
- They're slower and rely on timing assumptions.

---

## 11.3 Race Conditions Across Services

```mermaid
sequenceDiagram
    participant A as inventory pod A
    participant DB as Inventory DB
    participant B as inventory pod B
    A->>DB: SELECT available FROM stock WHERE sku='MUG-1' → 1
    B->>DB: SELECT available FROM stock WHERE sku='MUG-1' → 1
    A->>DB: UPDATE stock SET available = 0
    B->>DB: UPDATE stock SET available = 0
    Note over A,B: both sold the last mug: oversold (lost update)
```

| Race | Example |
| --- | --- |
| Lost update (read-modify-write) | Overselling stock |
| Check-then-act | "If no shipment exists, create one" done twice |
| Double processing | Two instances run the same scheduled job |
| Write skew | Two doctors go off-call simultaneously (classic); two promotions both use the last budget |
| Out-of-order updates | Older event overwrites newer state |

| Fix (preferred first) | How |
| --- | --- |
| Atomic conditional update | `UPDATE ... SET available = available - 1 WHERE available >= 1` |
| Unique constraints | One shipment per order |
| Optimistic locking | Version check |
| Pessimistic row lock | `SELECT ... FOR UPDATE` |
| Single writer per key | Kafka partition by SKU, one consumer per partition |
| Distributed lock | Last resort for non-DB resources |

### Key takeaways

- Read-modify-write and check-then-act across instances cause races.
- Fix them first with atomic updates, constraints and optimistic locking.
- Use single-writer designs or distributed locks when needed.

---

## 11.4 Optimistic Locking

**Optimistic locking** assumes conflicts are rare: read with a version, write only if the version hasn't changed.

```java
@Entity
public class StockItem {
    @Id private String sku;
    private int available;
    @Version private long version;          // JPA adds "WHERE version = ?" and increments it

    public void reserve(int qty) {
        if (available < qty) throw new InsufficientStockException(sku);
        available -= qty;
    }
}
```

```sql
-- What Hibernate executes
UPDATE stock_item SET available = 0, version = 8 WHERE sku = 'MUG-1' AND version = 7;
-- 0 rows updated → OptimisticLockException
```

```java
@Service
public class InventoryService {
    @Retryable(includes = ObjectOptimisticLockingFailureException.class, maxRetries = 3,
               delay = 20, jitter = 10, multiplier = 2)                        // Spring Framework 7
    @Transactional
    public void reserve(String sku, int qty) {
        stock.findById(sku).orElseThrow().reserve(qty);
    }
}
```

(Enable with `@EnableResilientMethods` on a configuration class. The retry must wrap the transaction, so each attempt runs in a new transaction: place `@Retryable` on the outer proxy or call through another bean.)

| Pros | Cons |
| --- | --- |
| No locks held, high concurrency | Retries under heavy contention (hot items) |
| No deadlocks | Wasted work on conflicts |
| Works across HTTP (ETags) | Needs version propagation to clients |

### Key takeaways

- Optimistic locking checks a version at write time and fails on conflicts.
- Retry the whole transaction on conflict.
- It's ideal for low-contention data and HTTP APIs with ETags.

---

## 11.5 Pessimistic Locking

**Pessimistic locking** locks data when reading it, blocking other writers until commit.

```java
public interface StockRepository extends JpaRepository<StockItem, String> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)                              // SELECT ... FOR UPDATE
    @QueryHints(@QueryHint(name = "jakarta.persistence.lock.timeout", value = "3000"))
    @Query("select s from StockItem s where s.sku = :sku")
    Optional<StockItem> findForUpdate(@Param("sku") String sku);
}

@Transactional
public void reserve(String sku, int qty) {
    StockItem item = stock.findForUpdate(sku).orElseThrow();          // other transactions wait here
    item.reserve(qty);
}
```

| PostgreSQL lock clause | Effect |
| --- | --- |
| `FOR UPDATE` | Exclusive row lock |
| `FOR UPDATE NOWAIT` | Fail immediately if locked |
| `FOR UPDATE SKIP LOCKED` | Skip locked rows (job queues) |
| `FOR SHARE` | Shared lock (prevents updates, allows other shares) |

| Optimistic | Pessimistic |
| --- | --- |
| Conflicts rare | Conflicts frequent (hot rows) |
| Short or user-think-time workflows | Short transactions only |
| Retries acceptable | Waiting acceptable |
| No deadlocks | Deadlocks possible: lock in consistent order |

### Key takeaways

- Pessimistic locking blocks other writers with row locks.
- Use timeouts, `NOWAIT` or `SKIP LOCKED` to avoid long waits.
- Prefer it for hot rows with short transactions; lock rows in a consistent order.

---

## 11.6 Database-Based Distributed Locks

The database most services already have can provide distributed locks.

### PostgreSQL advisory locks

```java
@Component
public class PgAdvisoryLock {
    private final JdbcClient jdbc;
    public PgAdvisoryLock(JdbcClient jdbc) { this.jdbc = jdbc; }

    /** Transaction-scoped: released automatically at commit/rollback. */
    @Transactional(propagation = Propagation.MANDATORY)
    public boolean tryLock(String name) {
        return Boolean.TRUE.equals(jdbc.sql("SELECT pg_try_advisory_xact_lock(hashtext(:n))")
                .param("n", name).query(Boolean.class).single());
    }
}

@Transactional
public void runSettlement() {
    if (!locks.tryLock("daily-settlement")) return;        // another instance is running it
    settlement.run();
}
```

### Lock table (works on any SQL database)

```sql
CREATE TABLE distributed_lock (
    name        VARCHAR(100) PRIMARY KEY,
    owner       VARCHAR(100) NOT NULL,
    locked_until TIMESTAMPTZ NOT NULL,
    fencing_token BIGINT NOT NULL DEFAULT 0
);
```

```sql
-- Acquire (or take over an expired lock) atomically; returns the new fencing token
INSERT INTO distributed_lock (name, owner, locked_until, fencing_token)
VALUES (:name, :owner, now() + :lease, 1)
ON CONFLICT (name) DO UPDATE
   SET owner = EXCLUDED.owner, locked_until = EXCLUDED.locked_until,
       fencing_token = distributed_lock.fencing_token + 1
 WHERE distributed_lock.locked_until < now()
RETURNING fencing_token;
```

### ShedLock for scheduled jobs

```java
@Configuration
@EnableScheduling
@EnableSchedulerLock(defaultLockAtMostFor = "PT10M")
class SchedulingConfig {
    @Bean
    LockProvider lockProvider(DataSource ds) {
        return new JdbcTemplateLockProvider(JdbcTemplateLockProvider.Configuration.builder()
                .withJdbcTemplate(new JdbcTemplate(ds)).usingDbTime().build());
    }
}

@Scheduled(cron = "0 0 2 * * *")
@SchedulerLock(name = "nightly-reconciliation", lockAtLeastFor = "PT5M", lockAtMostFor = "PT2H")
public void nightlyReconciliation() { /* runs on one instance */ }
```

| Option | Pros | Cons |
| --- | --- | --- |
| Advisory locks | No table, auto-release with session/transaction | PostgreSQL-specific; session locks tied to connection pool behavior |
| Lock table | Portable, supports leases and fencing tokens | Polling, clock use (use DB time) |
| `SELECT ... FOR UPDATE SKIP LOCKED` | Great for work queues | Per-row only |
| ShedLock | Simple for `@Scheduled` | Not a general-purpose lock |

### Key takeaways

- Databases provide advisory locks, lock tables and row-level locks.
- ShedLock makes scheduled jobs run on one instance.
- Use database time and leases to handle crashed holders.

---

## 11.7 Redis Distributed Locks

### The basic pattern

```bash
# Acquire: set only if not exists, with expiry; value is a unique token
SET lock:report "instance-a:5f2c" NX PX 30000
# → OK (acquired) or nil (held by someone else)
```

```lua
-- Release only if we still own it (atomic compare-and-delete)
if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
else
    return 0
end
```

```java
@Component
public class SimpleRedisLock {
    private static final RedisScript<Long> UNLOCK = RedisScript.of(
            "if redis.call('get', KEYS[1]) == ARGV[1] then return redis.call('del', KEYS[1]) else return 0 end", Long.class);
    private final StringRedisTemplate redis;
    public SimpleRedisLock(StringRedisTemplate redis) { this.redis = redis; }

    public Optional<String> tryLock(String name, Duration lease) {
        String token = UUID.randomUUID().toString();
        Boolean ok = redis.opsForValue().setIfAbsent("lock:" + name, token, lease);
        return Boolean.TRUE.equals(ok) ? Optional.of(token) : Optional.empty();
    }

    public void unlock(String name, String token) {
        redis.execute(UNLOCK, List.of("lock:" + name), token);
    }
}
```

| Pitfall | Consequence |
| --- | --- |
| `SETNX` then `EXPIRE` separately | Crash between them → lock never expires |
| Delete without checking the token | Deletes someone else's lock after your lease expired |
| Lease shorter than work | Two holders at once |
| Single Redis with async replication | Failover can lose the lock (replica didn't have it) |

### Redlock

**Redlock** acquires the lock on a majority of N independent Redis masters. It's debated: Martin Kleppmann argued it relies on timing assumptions (bounded pauses and clock drift) that don't hold in practice, and recommended fencing tokens instead; Salvatore Sanfilippo (antirez) responded defending it. Redisson has deprecated its RedLock implementation. For correctness-critical locks, prefer a consensus-based store (etcd, ZooKeeper) or a database with fencing tokens.

### Key takeaways

- Acquire with `SET key token NX PX lease`; release with an atomic token check.
- Leases must exceed the work time, or be renewed.
- Redis locks are efficient but not safe for strict correctness without fencing.

---

## 11.8 Redisson Introduction

**Redisson** is a Java client for Redis/Valkey offering distributed objects, including locks with automatic lease renewal.

```xml
<dependency>
  <groupId>org.redisson</groupId>
  <artifactId>redisson-spring-boot-starter</artifactId>
  <version>${redisson.version}</version>
</dependency>
```

```java
@Service
public class SupplierSyncService {
    private final RedissonClient redisson;
    public SupplierSyncService(RedissonClient redisson) { this.redisson = redisson; }

    public void syncSupplier(String supplierId) throws InterruptedException {
        RLock lock = redisson.getLock("lock:supplier-sync:" + supplierId);
        if (!lock.tryLock(0, TimeUnit.SECONDS)) {                 // wait 0 s; watchdog renews lease
            log.info("Sync for {} already running elsewhere", supplierId);
            return;
        }
        try {
            doSync(supplierId);
        } finally {
            if (lock.isHeldByCurrentThread()) lock.unlock();
        }
    }
}
```

| Redisson lock type | Use |
| --- | --- |
| `RLock` | Reentrant lock with watchdog renewal |
| `getFairLock` | FIFO order for waiters |
| `RReadWriteLock` | Multiple readers or one writer |
| `getMultiLock` | Several locks acquired as one |
| `RFencedLock` | Lock that returns fencing tokens |
| `RSemaphore`, `RPermitExpirableSemaphore` | Limit concurrency (e.g. max 5 calls to a supplier) |
| `RCountDownLatch` | Distributed coordination |

### Key takeaways

- Redisson provides distributed locks, semaphores and more on Redis.
- `RLock` renews its lease automatically while the holder is alive.
- `RFencedLock` adds fencing tokens for safer locking.

---

## 11.9 Lock Expiration and Lease Time

A **lease** is a lock that expires automatically, so a crashed holder can't block others forever.

```mermaid
sequenceDiagram
    participant A as Client A
    participant L as Lock service
    participant B as Client B
    A->>L: acquire (lease 30 s)
    L-->>A: granted
    Note over A: long GC pause (40 s)
    Note over L: lease expires at 30 s
    B->>L: acquire
    L-->>B: granted
    Note over A: wakes up, still thinks it holds the lock
    A->>A: writes to resource
    B->>B: writes to resource
    Note over A,B: two holders at once
```

| Lease length | Risk |
| --- | --- |
| Too short | Expires while work is still running → concurrent holders |
| Too long | Crashed holder blocks others for a long time |

| Guideline | Detail |
| --- | --- |
| Lease ≫ expected work time, or renew | Watchdog/heartbeat |
| Check remaining lease before critical steps | Abort if close to expiry |
| Use server time for expiry | Avoid client clock drift |
| Always combine with fencing for correctness | Expiry can't prevent paused holders from acting |

### Key takeaways

- Leases release locks from crashed holders automatically.
- Paused holders can outlive their lease and act concurrently.
- Size leases carefully, renew them and use fencing tokens.

---

## 11.10 Lock Renewal

Long-running holders periodically **extend** the lease while alive (heartbeat/watchdog).

```java
// Redisson: with no explicit leaseTime, a watchdog extends the lock every lockWatchdogTimeout/3 (default 30 s → every 10 s)
RLock lock = redisson.getLock("lock:catalog-rebuild");
lock.lock();                           // watchdog active
try {
    rebuildCatalog();                  // may take minutes
} finally {
    lock.unlock();
}

// With an explicit leaseTime, the watchdog is DISABLED: lock expires after 60 s regardless
lock.lock(60, TimeUnit.SECONDS);
```

### Manual renewal (database lock table)

```java
ScheduledFuture<?> heartbeat = scheduler.scheduleAtFixedRate(() -> {
    int renewed = jdbc.sql("""
        UPDATE distributed_lock SET locked_until = now() + interval '30 seconds'
        WHERE name = :n AND owner = :o AND fencing_token = :t
        """).param("n", name).param("o", owner).param("t", token).update();
    if (renewed == 0) lostLock.set(true);              // someone took it: stop work ASAP
}, 10, 10, TimeUnit.SECONDS);
```

Renewal doesn't solve long pauses: if the holder is paused, the renewal thread is paused too. Work loops should check a "still holding" flag, and resources should verify fencing tokens.

### Key takeaways

- Renewal extends leases while the holder is alive.
- Redisson's watchdog renews automatically unless an explicit lease is set.
- Renewal can't prevent pauses; check ownership and use fencing.

---

## 11.11 Deadlocks in Distributed Systems

A **deadlock** occurs when processes wait for each other in a cycle.

```mermaid
flowchart LR
    T1["Transaction 1<br/>holds lock A (SKU MUG-1)"] -->|waits for| B["lock B (SKU PEN-2)"]
    T2["Transaction 2<br/>holds lock B (SKU PEN-2)"] -->|waits for| A["lock A (SKU MUG-1)"]
```

| Prevention | How |
| --- | --- |
| Consistent lock ordering | Always lock SKUs in sorted order |
| Timeouts | `lock_timeout`, `tryLock(timeout)` |
| Leases | Distributed locks expire |
| Lock fewer things / shorter | Smaller critical sections |
| Avoid nested distributed locks | Use `MultiLock` atomically if needed |
| Detection | Databases detect cycles and abort one transaction (PostgreSQL `deadlock_timeout`) |

```java
@Transactional
public void reserveAll(UUID orderId, List<OrderLine> lines) {
    lines.stream()
         .sorted(Comparator.comparing(OrderLine::sku))           // consistent order prevents deadlocks
         .forEach(l -> stock.findForUpdate(l.sku()).orElseThrow().reserve(l.quantity()));
}
```

Distributed deadlocks across services (service A waits on B's lock while B waits on A's) can't be detected by one database; leases and timeouts are the safeguard.

### Key takeaways

- Deadlocks are cyclic waits for locks.
- Prevent them with consistent ordering, timeouts and leases.
- Cross-service deadlocks need leases since no single detector exists.

---

## 11.12 Fencing Tokens

A **fencing token** is a monotonically increasing number issued with each lock acquisition. The protected resource rejects writes with a token lower than the highest it has seen.

```mermaid
sequenceDiagram
    participant A as Client A
    participant L as Lock service
    participant B as Client B
    participant R as Storage (checks tokens)
    A->>L: acquire
    L-->>A: granted, token 33
    Note over A: long pause, lease expires
    B->>L: acquire
    L-->>B: granted, token 34
    B->>R: write with token 34
    R-->>B: ok (max seen = 34)
    A->>R: write with token 33 (woke up late)
    R-->>A: rejected: 33 < 34
```

```sql
-- Resource side: only accept writes with a newer token
UPDATE supplier_catalog_state
   SET data = :data, last_token = :token
 WHERE supplier_id = :id AND last_token < :token;
-- 0 rows → stale lock holder, abort
```

```java
RFencedLock lock = redisson.getFencedLock("lock:supplier-sync:" + supplierId);
Long token = lock.lockAndGetToken();
try {
    supplierState.writeWithToken(supplierId, newData, token);    // storage enforces token order
} finally {
    lock.unlock();
}
```

Fencing requires the **resource** to check tokens. If the resource can't (e.g. a third-party API), the lock can't be made fully safe; make the operation idempotent instead.

### Key takeaways

- Fencing tokens increase with every lock grant.
- Resources reject writes with outdated tokens, neutralizing paused holders.
- Without resource-side checks, rely on idempotency.

---

## 11.13 Preventing Concurrent Inventory Updates

The classic problem: two customers buy the last item at the same time.

| Approach | Implementation | Throughput | Notes |
| --- | --- | --- | --- |
| **Atomic conditional update** | `UPDATE ... WHERE available >= qty` | High | Recommended default |
| Optimistic locking | `@Version` + retry | Medium (retries on hot items) | Good for low contention |
| Pessimistic row lock | `SELECT FOR UPDATE` | Medium | Short transactions, sorted locking |
| Single writer per SKU | Kafka partition by SKU | High | Async; reservation result via event |
| Redis atomic decrement | `DECRBY` / Lua for flash sales | Very high | Redis becomes authority; sync to DB |
| Distributed lock per SKU | Redisson lock | Low | Rarely needed |

### Atomic conditional update (recommended)

```java
@Repository
public class StockRepository {
    private final JdbcClient jdbc;
    public StockRepository(JdbcClient jdbc) { this.jdbc = jdbc; }

    /** @return true if reserved; false if insufficient stock. Safe under any concurrency. */
    public boolean tryReserve(String sku, int qty) {
        return jdbc.sql("""
                UPDATE stock SET available = available - :q, reserved = reserved + :q
                WHERE sku = :sku AND available >= :q
                """).param("q", qty).param("sku", sku).update() == 1;
    }
}

@Transactional
public ReservationResult reserve(UUID orderId, List<OrderLine> lines) {
    for (OrderLine l : lines.stream().sorted(Comparator.comparing(OrderLine::sku)).toList()) {
        if (!stock.tryReserve(l.sku(), l.quantity())) {
            throw new InsufficientStockException(l.sku());        // whole transaction rolls back
        }
    }
    reservations.save(Reservation.active(orderId, lines, Instant.now().plus(Duration.ofMinutes(15))));
    return ReservationResult.reserved(orderId);
}
```

```sql
ALTER TABLE stock ADD CONSTRAINT stock_non_negative CHECK (available >= 0);   -- last line of defense
```

### Flash sale with Redis

```lua
-- KEYS[1] = stock:MUG-1, ARGV[1] = qty
local available = tonumber(redis.call('GET', KEYS[1]) or '0')
if available >= tonumber(ARGV[1]) then
  return redis.call('DECRBY', KEYS[1], ARGV[1])
else
  return -1
end
```

### Key takeaways

- Atomic conditional updates prevent overselling without explicit locks.
- Add a CHECK constraint as a safety net and lock rows in a consistent order.
- Use Redis Lua scripts or partition-based single writers for extreme contention.

---

## 11.14 Distributed Concurrency Control

| Technique | Scope | Example |
| --- | --- | --- |
| Optimistic concurrency with versions | One entity, across HTTP and services | ETag/If-Match |
| Pessimistic locks | One database | `FOR UPDATE` |
| Atomic operations | One database/cache | Conditional `UPDATE`, Redis `INCR` |
| Single writer (partitioning) | Per key, across instances | Kafka partition per SKU/order |
| Leases and fencing | Shared external resources | Supplier sync |
| Consensus (Raft/Paxos) | Cluster metadata, leader election | etcd, ZooKeeper, KRaft |
| CRDTs | Multi-writer, multi-region counters/sets | View counts |
| Semantic locks in sagas | Business-level | Order status `PENDING` |
| Rate limiting / semaphores | Concurrency limits | Max 10 concurrent calls to supplier |

```mermaid
flowchart TD
    Q1{"Single database owns the data?"} -->|yes| DB["Atomic updates, constraints,<br/>optimistic/pessimistic locking"]
    Q1 -->|no| Q2{"Can you route all writes for a key<br/>to one consumer?"}
    Q2 -->|yes| SW["Single writer via partitioning"]
    Q2 -->|no| Q3{"Resource can check fencing tokens?"}
    Q3 -->|yes| FL["Lease + fencing tokens"]
    Q3 -->|no| ID["Lock + idempotent operation<br/>+ reconciliation"]
```

### Key takeaways

- Pick concurrency control based on where data lives and who writes it.
- Partitioned single writers avoid locks entirely.
- Combine leases with fencing or idempotency for external resources.

---

## Part 11 exercises

1. Reproduce overselling with two concurrent requests and a read-modify-write; fix it with an atomic conditional update and a CHECK constraint.
2. Implement optimistic locking with `@Version` and a Spring Framework 7 `@Retryable`; measure retries under contention.
3. Run a scheduled job on three replicas with ShedLock and verify it executes once.
4. Simulate a paused lock holder (sleep longer than the lease) and show how fencing tokens prevent a stale write.

---

# Part 12: Data Replication and Synchronization

**Learning objectives:** understand replication architectures; compare synchronous and asynchronous replication; use database replication and read replicas; synchronize data between services with CDC; handle replication lag and conflicts; keep replicas consistent; plan failover and recovery.

## 12.1 Introduction to Data Replication

**Replication** keeps copies of the same data on multiple nodes.

| Goal | How replication helps |
| --- | --- |
| High availability | A replica takes over if the primary fails |
| Read scalability | Spread reads across replicas |
| Latency | Replicas close to users |
| Disaster recovery | Copies in another region |
| Analytics isolation | Heavy queries on a replica |

| Architecture | Writes accepted by | Example |
| --- | --- | --- |
| Single-leader (primary-replica) | One primary | PostgreSQL, MySQL |
| Multi-leader | Several leaders | Multi-region active-active, CouchDB |
| Leaderless | Any replica (quorums) | Cassandra, DynamoDB |

### Key takeaways

- Replication keeps copies of data on several nodes.
- It improves availability, read scale, latency and disaster recovery.
- Architectures differ in who accepts writes.

---

## 12.2 Primary-Replica Architecture

```mermaid
flowchart LR
    APP[Services] -->|writes| P[(Primary)]
    APP -->|reads| R1[(Replica 1)]
    APP -->|reads| R2[(Replica 2)]
    P -->|WAL stream| R1
    P -->|WAL stream| R2
    P -->|WAL stream| DR[(DR replica<br/>other region)]
```

| Property | Detail |
| --- | --- |
| Writes | Only on the primary: no write conflicts |
| Reads | Primary or replicas (replicas may lag) |
| Failover | Promote a replica when primary fails |
| Tools (PostgreSQL) | Streaming replication, Patroni, CloudNativePG, managed services (RDS, Cloud SQL, Azure) |

### Key takeaways

- One primary accepts writes; replicas follow its log.
- It avoids write conflicts and scales reads.
- Failover promotes a replica.

---

## 12.3 Synchronous vs. Asynchronous Replication

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Primary
    participant R as Replica
    Note over C,R: Synchronous
    C->>P: COMMIT
    P->>R: WAL
    R-->>P: flushed
    P-->>C: committed
    Note over C,R: Asynchronous
    C->>P: COMMIT
    P-->>C: committed
    P->>R: WAL (later)
```

| | Synchronous | Asynchronous | Semi-synchronous |
| --- | --- | --- | --- |
| Commit waits for replica | Yes | No | At least one of N |
| Data loss on primary failure | None (for committed data) | Possible (recent commits) | None if the synced replica survives |
| Write latency | Higher | Lowest | Medium |
| Availability | Writes block if replica down | Unaffected | Unaffected while one replica is up |

```
# PostgreSQL primary
synchronous_standby_names = 'ANY 1 (replica_a, replica_b)'   # quorum: any one of two
synchronous_commit = remote_apply                            # replica has applied: read-your-writes on replica
# levels: off | local | remote_write | on (remote flush) | remote_apply
```

### Key takeaways

- Synchronous replication prevents data loss at the cost of latency and availability.
- Asynchronous replication is fast but can lose recent writes on failover.
- Quorum (semi-synchronous) replication balances both.

---

## 12.4 Database Replication

| Type | How | Use |
| --- | --- | --- |
| Physical (streaming) | Byte-level WAL shipping | HA replicas, exact copies |
| Logical | Row-level changes via publications/subscriptions | Selective replication, version upgrades, CDC |
| Statement-based | Replay SQL statements | Legacy MySQL; non-deterministic functions problematic |
| Trigger-based | Triggers write change tables | Legacy tools |

```sql
-- PostgreSQL logical replication: copy the products table to another database
-- on source
CREATE PUBLICATION catalog_pub FOR TABLE products;
-- on target
CREATE SUBSCRIPTION catalog_sub
  CONNECTION 'host=catalog-db dbname=catalog user=replicator password=...'
  PUBLICATION catalog_pub;
```

Logical replication between **different services' databases** couples them to each other's schema. Prefer events or outbox-based CDC for service-to-service sync; use logical replication for migrations, upgrades and analytics.

### Key takeaways

- Physical replication copies the whole database; logical replication copies selected rows.
- Logical replication powers CDC and migrations.
- Don't use raw replication to share data between services.

---

## 12.5 Read Replicas

```java
// Route read-only transactions to replicas with a routing DataSource
public class ReadWriteRoutingDataSource extends AbstractRoutingDataSource {
    @Override
    protected Object determineCurrentLookupKey() {
        return TransactionSynchronizationManager.isCurrentTransactionReadOnly() ? "replica" : "primary";
    }
}

@Configuration
public class RoutingConfig {
    @Bean @Primary
    DataSource dataSource(@Qualifier("primaryDs") DataSource primary, @Qualifier("replicaDs") DataSource replica) {
        var routing = new ReadWriteRoutingDataSource();
        routing.setTargetDataSources(Map.of("primary", primary, "replica", replica));
        routing.setDefaultTargetDataSource(primary);
        routing.afterPropertiesSet();
        return new LazyConnectionDataSourceProxy(routing);   // decide AFTER readOnly flag is set
    }
}

@Service
public class OrderQueries {
    @Transactional(readOnly = true)                          // → replica
    public List<OrderSummary> recent(UUID customerId) { /* ... */ return List.of(); }
}
```

| Caution | Mitigation |
| --- | --- |
| Replica lag → stale reads | Use primary after writes (read-your-writes), monitor lag |
| Lagging replica in pool | Health check excludes replicas with lag > threshold |
| Queries that must be fresh | Mark as read-write or route explicitly to primary |
| Long queries on replica conflict with WAL replay | `hot_standby_feedback`, `max_standby_streaming_delay` tuning |

### Key takeaways

- Route read-only transactions to replicas with a routing DataSource.
- `LazyConnectionDataSourceProxy` ensures the read-only flag is known before choosing.
- Handle staleness with primary reads after writes and lag monitoring.

---

## 12.6 Data Synchronization Between Services

| Mechanism | Coupling | Latency | Typical use |
| --- | --- | --- | --- |
| Integration events (outbox) | Low (public contract) | Seconds | Default for service-to-service |
| Outbox via CDC | Low | Sub-second | High volume |
| Raw table CDC | Medium-high (internal schema) | Sub-second | Legacy systems, analytics |
| Logical replication | High | Sub-second | Migrations |
| API polling | Medium | Poll interval | Systems without events |
| Batch files/exports | Low | Hours | Partners, warehouses |

```mermaid
flowchart LR
    LEG[("Legacy monolith DB")] -->|"raw CDC (Debezium)"| ACL["Anti-corruption layer<br/>translates rows to events"]
    ACL -->|"ProductUpdated"| K[(Kafka)]
    NEW["catalog-service (new)"] -->|outbox| K
    K --> S1[search-service]
    K --> S2[order-service copy]
```

### Key takeaways

- Prefer integration events via outbox for service-to-service synchronization.
- Use raw CDC behind an anti-corruption layer for legacy systems.
- Batch exports remain useful for partners and analytics.

---

## 12.7 Change Data Capture (CDC)

| CDC approach | Mechanism | Pros | Cons |
| --- | --- | --- | --- |
| Log-based (Debezium) | Reads WAL/binlog | Complete, low overhead, ordered | Setup, slot management |
| Trigger-based | DB triggers write changes to a table | Works without log access | Write overhead, complex |
| Query-based (timestamp polling) | `WHERE updated_at > :last` | Simple | Misses deletes, needs indexes, clock issues |

```mermaid
flowchart LR
    DB[(PostgreSQL)] -->|WAL| DBZ["Debezium<br/>(Kafka Connect)"]
    DBZ --> T1[(inventory.public.stock)]
    T1 --> SINK1["Elasticsearch sink"]
    T1 --> SINK2["Analytics / lakehouse"]
    T1 --> SVC["catalog-service availability cache"]
```

| Debezium features | Purpose |
| --- | --- |
| Initial snapshot | Emit existing rows before streaming changes |
| Incremental snapshots | Re-snapshot tables without stopping streaming |
| Single message transforms | Filter, route, unwrap (`ExtractNewRecordState`) |
| Schema history | Track DDL changes |
| Heartbeats | Keep replication slots advancing in low-traffic DBs |

### Key takeaways

- Log-based CDC is the most complete and efficient approach.
- Debezium snapshots existing data then streams changes.
- Use transforms to shape events and heartbeats to manage slots.

---

## 12.8 Database Event Propagation

How changes flow from one database to dependent stores:

```mermaid
sequenceDiagram
    participant APP as inventory-service
    participant DB as inventory DB
    participant DBZ as Debezium
    participant K as Kafka
    participant C as catalog-service
    participant R as Redis availability cache
    APP->>DB: UPDATE stock SET available=0 WHERE sku=MUG-1
    DB->>DBZ: WAL change
    DBZ->>K: inventory.public.stock (key MUG-1, after available=0)
    K->>C: change event
    C->>R: SET availability:MUG-1 = OUT_OF_STOCK
```

| Concern | Handling |
| --- | --- |
| Deletes | Debezium emits delete + tombstone; consumers remove copies |
| Ordering | Key by primary key; same partition |
| Schema changes | Schema history topic; consumers tolerant |
| Large transactions | Consumers see many events; may use transaction metadata topic for boundaries |
| Sensitive columns | Exclude with `column.exclude.list` |

### Key takeaways

- CDC propagates every committed change to dependent stores.
- Handle deletes, ordering and schema changes explicitly.
- Exclude sensitive columns at the connector.

---

## 12.9 Replication Lag

**Replication lag** is how far a replica or copy is behind the source.

| Lag type | Measure |
| --- | --- |
| Database replica lag | `pg_stat_replication` (`write_lag`, `flush_lag`, `replay_lag`); on replica `now() - pg_last_xact_replay_timestamp()` |
| CDC/connector lag | Source offset vs current WAL LSN, retained WAL size |
| Kafka consumer lag | Committed offset vs log end offset |
| End-to-end | Event time vs applied time |

```sql
-- On the primary
SELECT application_name, state, write_lag, flush_lag, replay_lag
FROM pg_stat_replication;

-- Replication slot WAL retention (Debezium)
SELECT slot_name, active, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained_wal
FROM pg_replication_slots;
```

| Symptom of lag | Mitigation |
| --- | --- |
| User doesn't see own write | Read from primary after writes |
| Status goes backwards | Sticky replica per session or version tracking |
| Growing lag | Scale consumers, tune replicas, reduce long queries |
| WAL disk filling | Alert on retained WAL; drop abandoned slots |

### Key takeaways

- Lag exists at database, connector, broker and consumer levels.
- Measure each and the end-to-end delay.
- Mitigate user-visible effects and alert on growth.

---

## 12.10 Conflict Resolution

Conflicts occur in **multi-leader** and **leaderless** replication when the same data is written in two places concurrently.

| Strategy | How | Example |
| --- | --- | --- |
| Avoid conflicts | Route all writes for a record to one leader ("home region") | Customer's data written only in their home region |
| Last write wins | Highest timestamp | Cassandra default (cells) |
| Version vectors | Detect concurrency, keep siblings, resolve in app | Riak, DynamoDB-style |
| CRDTs | Automatically mergeable types | Counters, sets, registers |
| Custom merge | Business rule | Union of cart items |
| Operational transformation | Transform concurrent edits | Collaborative editors |

```mermaid
flowchart LR
    EU["EU leader:<br/>cart adds MUG-1"] --> M{"Merge"}
    US["US leader:<br/>cart adds PEN-2"] --> M
    M --> RES["Cart: MUG-1 + PEN-2<br/>(set union)"]
```

**Best practice:** design for single-leader writes per entity (home region or owner service) and reserve multi-leader setups for data with natural merge semantics.

### Key takeaways

- Conflicts arise when concurrent writes hit different leaders.
- Avoid them with per-record write ownership; otherwise use LWW, version vectors, CRDTs or merges.
- LWW is simple but loses data.

---

## 12.11 Data Consistency Across Replicas

| Guarantee needed | Technique |
| --- | --- |
| Never lose committed writes | Synchronous/quorum replication |
| Read-your-writes on replicas | `synchronous_commit=remote_apply` or route to primary |
| Bounded staleness | Exclude replicas with lag > threshold |
| Detect divergence | Checksums (`pg_checksums` for corruption; data comparison tools), row counts, hash comparisons |
| Fix divergence | Rebuild replica from backup/snapshot; re-sync copies |

```java
// Copy verification job: compare hashes per day between source and copy
@Scheduled(cron = "0 0 4 * * *")
@SchedulerLock(name = "catalog-copy-verify")
public void verifyCatalogCopy() {
    for (LocalDate day : lastDays(7)) {
        String sourceHash = catalogClient.hashOfProductsChangedOn(day);       // owner exposes a hash endpoint
        String localHash = jdbc.sql("""
                SELECT md5(string_agg(sku || ':' || version, ',' ORDER BY sku))
                FROM product_copy WHERE changed_on = :d
                """).param("d", day).query(String.class).single();
        if (!Objects.equals(sourceHash, localHash)) {
            meters.counter("copy.divergence", "copy", "catalog").increment();
            resync.schedule(day);                                             // targeted re-sync
        }
    }
}
```

### Key takeaways

- Choose replication settings for durability and read freshness needs.
- Detect divergence with hashes and counts.
- Repair by re-syncing from the source of truth.

---

## 12.12 Failover and Recovery

```mermaid
sequenceDiagram
    participant HA as HA manager (Patroni / operator)
    participant P as Primary
    participant R as Replica
    participant APP as Services
    HA->>P: health check
    P--xHA: no response
    HA->>HA: confirm failure via consensus (etcd), avoid split brain
    HA->>R: promote to primary
    HA->>APP: update endpoint (DNS / service / proxy)
    APP->>R: reconnect, writes resume
    Note over P: old primary must be fenced (STONITH) and rejoin as replica
```

| Concept | Meaning |
| --- | --- |
| RPO (recovery point objective) | Max acceptable data loss (time) |
| RTO (recovery time objective) | Max acceptable downtime |
| Split brain | Two nodes both act as primary → divergent data |
| Fencing / STONITH | Ensure old primary can't accept writes |
| Rewind | `pg_rewind` to make old primary a replica |

| Application-side practice | Why |
| --- | --- |
| Connection pool validation and short timeouts | Reconnect quickly after failover |
| Retry idempotent operations | Transactions in flight during failover fail |
| Use a stable endpoint (service DNS, proxy) | Avoid reconfiguration |
| Kafka consumers resume from committed offsets | No data loss on consumer side |
| Reconcile after async failover | Recent writes may have been lost (RPO > 0) |
| Test failover regularly (game days) | Untested failover doesn't work |

### Key takeaways

- Failover promotes a replica; consensus and fencing prevent split brain.
- Define RPO and RTO; async replication implies RPO > 0.
- Applications must reconnect, retry idempotently and reconcile.

---

## Part 12 exercises

1. Set up PostgreSQL primary + replica with Docker Compose; measure replica lag under write load.
2. Route `@Transactional(readOnly = true)` to the replica and demonstrate a read-your-writes violation; fix it.
3. Stream inventory changes with Debezium into a Redis availability cache.
4. Simulate primary failure with Patroni or CloudNativePG and observe application reconnection.

---

# Part 13: Distributed Caching and Cache Consistency

**Learning objectives:** understand distributed caching and local vs distributed caches; use Redis in distributed systems; apply cache-aside, read-through, write-through and write-behind; invalidate and synchronize caches; prevent stampede, penetration and avalanche; keep caches consistent with pub/sub and versioning.

## 13.1 Distributed Caching Fundamentals

A **cache** stores copies of data for faster access. A **distributed cache** is shared by all instances of a service (or several services) over the network.

```mermaid
flowchart LR
    U[Users] --> S1[catalog pod 1]
    U --> S2[catalog pod 2]
    S1 --> RC[(Redis cluster)]
    S2 --> RC
    S1 -->|miss| DB[(catalog DB)]
    S2 -->|miss| DB
```

| Benefit | Risk |
| --- | --- |
| Lower latency | Stale data |
| Reduced DB load | Another component to operate |
| Absorbs traffic spikes | Thundering herd on expiry/failure |
| Shared state across pods | Consistency is hard |

| Metric | Meaning |
| --- | --- |
| Hit ratio | hits / (hits + misses); aim high for hot data |
| Latency | p99 cache response |
| Eviction rate | Memory pressure |
| Staleness | Age of served data vs source |

> "There are only two hard things in Computer Science: cache invalidation and naming things." (Phil Karlton)

### Key takeaways

- Distributed caches share data across instances to cut latency and DB load.
- They introduce staleness and consistency challenges.
- Track hit ratio, latency, evictions and staleness.

---

## 13.2 Local Cache vs. Distributed Cache

| | Local (in-process: Caffeine) | Distributed (Redis/Valkey) |
| --- | --- | --- |
| Latency | Nanoseconds–microseconds | ~0.2–1 ms (network) |
| Shared across pods | No: each pod has its own copy | Yes |
| Consistency across pods | Hard (each copy invalidated separately) | One copy |
| Capacity | JVM heap | Cluster memory |
| Survives restarts | No | Yes |
| Failure | Never "down" | Network/cluster failures |

### Two-level (near) cache

```mermaid
flowchart LR
    APP["Pod"] --> L1["L1 Caffeine<br/>30 s TTL"]
    L1 -->|miss| L2["L2 Redis<br/>10 min TTL"]
    L2 -->|miss| DB[(Database)]
    PUB["Invalidation via Redis pub/sub"] -.-> L1
```

```java
@Configuration
@EnableCaching
public class CacheConfig {
    @Bean
    RedisCacheManager redisCacheManager(RedisConnectionFactory cf) {
        var defaults = RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(10))
                .disableCachingNullValues()
                .serializeValuesWith(RedisSerializationContext.SerializationPair.fromSerializer(
                        new GenericJacksonJsonRedisSerializer(JsonMapper.builder().build())));
        return RedisCacheManager.builder(cf).cacheDefaults(defaults)
                .withCacheConfiguration("products", defaults.entryTtl(Duration.ofMinutes(30)))
                .build();
    }

    @Bean
    Cache<String, ProductDto> localProductCache() {                // L1
        return Caffeine.newBuilder().maximumSize(10_000).expireAfterWrite(Duration.ofSeconds(30)).recordStats().build();
    }
}
```

### Key takeaways

- Local caches are fastest but inconsistent across pods; distributed caches are shared but slower.
- Two-level caches combine both, with short L1 TTLs and invalidation.
- Choose by latency needs and tolerance for per-pod staleness.

---

## 13.3 Redis in Distributed Systems

| Redis use | Data structure |
| --- | --- |
| Cache | Strings/hashes with TTL |
| Sessions | Hashes (Spring Session) |
| Rate limiting | `INCR` + `EXPIRE`, sorted sets, token buckets via Lua |
| Distributed locks | `SET NX PX`, Redisson |
| Leaderboards | Sorted sets |
| Pub/sub | Invalidation broadcasts |
| Streams | Lightweight event log |
| Counters / flash-sale stock | `INCR`/`DECRBY` |

| Deployment | Use |
| --- | --- |
| Standalone + replica + Sentinel | HA with automatic failover |
| Redis Cluster | Sharding across nodes (16,384 hash slots) |
| Managed (ElastiCache/MemoryDB, Azure Managed Redis, Memorystore) | Operated for you |
| Valkey | Open-source fork (BSD) compatible with Redis OSS 7.2 |

| Consideration | Detail |
| --- | --- |
| Replication is asynchronous | Failover can lose recent writes: caches tolerate it; locks/stock counters must consider it |
| Eviction policy | `allkeys-lru` / `allkeys-lfu` for caches; `noeviction` for data that must not disappear |
| Cluster multi-key ops | Keys must share a hash slot: use hash tags `{order:981}:items` |
| Big keys / hot keys | Split large values; replicate hot keys locally |

### Key takeaways

- Redis serves as cache, session store, lock service, rate limiter and pub/sub.
- Replication is async; failover can lose writes.
- Choose eviction policies and key design deliberately.

---

## 13.4 Cache-Aside Pattern

**Cache-aside (lazy loading):** the application checks the cache, loads from the database on a miss and stores the result.

```mermaid
sequenceDiagram
    participant A as App
    participant C as Redis
    participant D as DB
    A->>C: GET product:MUG-1
    C-->>A: miss
    A->>D: SELECT product
    D-->>A: product
    A->>C: SET product:MUG-1 (TTL 30 min)
    Note over A,D: on update: write DB, then DELETE cache key
```

```java
@Service
public class ProductService {
    private final ProductRepository repo;
    public ProductService(ProductRepository repo) { this.repo = repo; }

    @Cacheable(cacheNames = "products", key = "#sku", sync = true)     // sync: one loader per key per JVM
    public ProductDto get(String sku) {
        return repo.findBySku(sku).map(ProductDto::from).orElseThrow(() -> new ProductNotFoundException(sku));
    }

    @Transactional
    @CacheEvict(cacheNames = "products", key = "#sku")                   // evicted after method returns
    public void updatePrice(String sku, BigDecimal price) {
        repo.findBySku(sku).orElseThrow().changePrice(price);
    }
}
```

### Why delete instead of update the cache on writes?

```mermaid
sequenceDiagram
    participant W1 as Writer 1
    participant W2 as Writer 2
    participant C as Cache
    participant D as DB
    W1->>D: price = 10
    W2->>D: price = 12
    W2->>C: SET price 12
    W1->>C: SET price 10 (late)
    Note over C,D: cache 10, DB 12: stale until TTL
```

Deleting avoids this race (the next read loads the latest). A smaller race remains (a reader loads old data, a writer deletes, the reader then writes old data back); TTLs bound it, and delayed double-delete or versioned values (section 13.14) reduce it.

**Transaction caveat:** `@CacheEvict` runs when the method returns, which may be **before** the surrounding transaction commits. A concurrent reader can reload the old value between eviction and commit. Evict after commit with `@TransactionalEventListener(phase = AFTER_COMMIT)` or wrap the cache manager in `TransactionAwareCacheManagerProxy`.

### Key takeaways

- Cache-aside loads on miss and evicts on write.
- Delete rather than update cache entries on writes.
- Evict after the transaction commits, and keep TTLs as a safety net.

---

## 13.5 Read-Through and Write-Through Caching

| Pattern | Reads | Writes |
| --- | --- | --- |
| **Read-through** | Cache loads from DB on miss (cache library owns loading) | — |
| **Write-through** | — | Write goes to cache, which synchronously writes to DB |

```mermaid
flowchart LR
    subgraph rt["Read-through"]
        A1[App] -->|get| C1[Cache]
        C1 -->|"miss: loader"| D1[(DB)]
    end
    subgraph wt["Write-through"]
        A2[App] -->|put| C2[Cache]
        C2 -->|"sync write"| D2[(DB)]
    end
```

```java
// Read-through with Caffeine LoadingCache (local)
LoadingCache<String, ProductDto> products = Caffeine.newBuilder()
        .maximumSize(50_000)
        .refreshAfterWrite(Duration.ofMinutes(1))          // async refresh: serve old while reloading
        .expireAfterWrite(Duration.ofMinutes(10))
        .build(sku -> repo.findBySku(sku).map(ProductDto::from).orElse(null));

// Write-through with Redisson MapLoader/MapWriter (distributed)
RMapCache<String, ProductDto> map = redisson.getMapCache("products",
        MapCacheOptions.<String, ProductDto>defaults()
                .loader(productLoader)                              // read-through
                .writer(productWriter)                              // write-through to DB
                .writeMode(MapOptions.WriteMode.WRITE_THROUGH));
```

| | Read-through | Write-through |
| --- | --- | --- |
| Benefit | Simpler app code | Cache always has latest written values |
| Cost | Cache coupled to loader | Write latency = cache + DB; cache holds data nobody may read |

### Key takeaways

- Read-through lets the cache load missing data.
- Write-through writes to cache and DB synchronously.
- Combine them for a cache that hides the database from the application.

---

## 13.6 Write-Behind Caching

**Write-behind (write-back):** writes go to the cache and are flushed to the database **asynchronously**, often in batches.

```mermaid
sequenceDiagram
    participant A as App
    participant C as Cache
    participant D as DB
    A->>C: put view-count MUG-1 +1
    C-->>A: ok (fast)
    A->>C: put view-count MUG-1 +1
    Note over C: batch every 5 s
    C->>D: UPDATE view_count += 2
```

| Benefit | Risk |
| --- | --- |
| Very fast writes | Data loss if cache fails before flush |
| Batching reduces DB load | Database temporarily behind |
| Absorbs write spikes | Ordering and conflict complexity |

Suitable for: counters, analytics, view counts, "last seen" timestamps. **Not** for orders, payments or stock.

```java
RMapCache<String, Long> viewCounts = redisson.getMapCache("view-counts",
        MapCacheOptions.<String, Long>defaults()
                .writer(viewCountWriter)
                .writeMode(MapOptions.WriteMode.WRITE_BEHIND)
                .writeBehindBatchSize(500)
                .writeBehindDelay(5000));
```

### Key takeaways

- Write-behind acknowledges writes from the cache and persists later.
- It's fast but can lose data on failure.
- Use it only for loss-tolerant, high-volume data.

---

## 13.7 Cache Invalidation

| Strategy | How | Staleness |
| --- | --- | --- |
| TTL expiry | Entries expire after a fixed time | Up to TTL |
| Explicit eviction on write | Delete key after DB commit | Small race window |
| Event-driven invalidation | Consume `ProductUpdated` → delete key | Event latency |
| CDC-driven invalidation | Debezium change → delete key | Sub-second |
| Versioned keys | Change key when data version changes | None for new readers |
| Refresh-ahead | Reload before expiry | Low |

```java
// Event-driven invalidation in services that cache catalog data
@KafkaListener(topics = "catalog.products", groupId = "order-service-cache-invalidation")
public void onProductChanged(ProductUpdated e) {
    cacheManager.getCache("products").evict(e.sku());
}
```

| Rule | Why |
| --- | --- |
| Always set a TTL, even with explicit invalidation | Safety net for missed invalidations |
| Invalidate after commit | Avoid reloading pre-commit data |
| Add jitter to TTLs | Avoid synchronized expiry (avalanche) |
| Prefer delete over update | Avoid write races |

### Key takeaways

- Combine TTLs with explicit or event-driven invalidation.
- Invalidate after commit and add TTL jitter.
- CDC enables invalidation without changing writer code.

---

## 13.8 Cache Synchronization

Keeping **local caches** on many pods and caches in **other services** in sync with the source.

```mermaid
flowchart LR
    W["catalog-service<br/>updates price"] --> DB[(catalog DB)]
    W -->|after commit| PS[("Redis pub/sub<br/>channel cache-invalidation")]
    PS --> P1["pod 1: evict L1"]
    PS --> P2["pod 2: evict L1"]
    PS --> P3["pod 3: evict L1"]
    W -->|outbox| K[(Kafka catalog.products)]
    K --> OS["order-service: evict its cache"]
```

| Scope | Mechanism |
| --- | --- |
| Pods of the same service (L1 caches) | Redis pub/sub broadcast, or Kafka with a unique group per pod |
| Other services' caches | Integration events via Kafka (durable) |
| Redis L2 | Single shared copy: evict once |

Pub/sub is fire-and-forget: a pod disconnected at the moment misses the message, so keep short L1 TTLs.

### Key takeaways

- Broadcast invalidations to all pods for local caches.
- Use durable events to invalidate caches in other services.
- Short TTLs cover missed broadcasts.

---

## 13.9 Cache Stampede

A **cache stampede** (thundering herd, dog-piling) happens when a popular key expires and many requests simultaneously miss and hit the database.

```mermaid
sequenceDiagram
    participant R as 1000 requests
    participant C as Cache
    participant D as DB
    Note over C: hot key expires
    R->>C: GET (x1000)
    C-->>R: miss (x1000)
    R->>D: SELECT (x1000)
    Note over D: overload
```

| Prevention | How |
| --- | --- |
| Request coalescing (single flight) | One loader per key; others wait (`@Cacheable(sync = true)` per JVM; Caffeine per JVM) |
| Distributed mutex on miss | `SET lock:key NX PX 5000`; others wait briefly or serve stale |
| Stale-while-revalidate | Keep serving the old value while one request refreshes |
| Refresh-ahead / early probabilistic expiration | Refresh before expiry with increasing probability (XFetch) |
| TTL jitter | Spread expiry times |

```java
// Stale-while-revalidate with a soft TTL stored inside the value
public ProductDto get(String sku) {
    CachedValue<ProductDto> cached = redisCache.get(sku);              // hard TTL e.g. 1 h
    if (cached != null && cached.softExpiresAt().isAfter(Instant.now())) return cached.value();
    if (cached != null) {                                              // soft-expired: refresh in background once
        if (refreshLock.tryLock(sku, Duration.ofSeconds(10)).isPresent()) {
            executor.submit(() -> redisCache.put(sku, load(sku), Duration.ofMinutes(5), Duration.ofHours(1)));
        }
        return cached.value();                                         // serve stale meanwhile
    }
    return loadWithMutex(sku);                                         // cold miss: single loader
}
```

### Key takeaways

- Stampedes occur when hot keys expire and many requests reload at once.
- Coalesce loads, use mutexes, serve stale while revalidating, refresh early.
- Add TTL jitter to spread expirations.

---

## 13.10 Cache Penetration

**Cache penetration**: requests for data that **doesn't exist** bypass the cache every time (nothing to cache) and hit the database. Often caused by bugs or attacks (random IDs).

| Prevention | How |
| --- | --- |
| Cache negative results | Store "not found" with a short TTL |
| Bloom filter of existing keys | Reject IDs that definitely don't exist |
| Input validation | Reject malformed IDs early |
| Rate limiting | Limit abusive clients |

```java
public Optional<ProductDto> find(String sku) {
    String cached = redis.opsForValue().get("product:" + sku);
    if ("__NULL__".equals(cached)) return Optional.empty();                   // negative cache hit
    if (cached != null) return Optional.of(deserialize(cached));

    if (!skuBloomFilter.mightContain(sku)) return Optional.empty();           // definitely absent

    Optional<ProductDto> loaded = repo.findBySku(sku).map(ProductDto::from);
    redis.opsForValue().set("product:" + sku,
            loaded.map(this::serialize).orElse("__NULL__"),
            loaded.isPresent() ? Duration.ofMinutes(30) : Duration.ofMinutes(1));    // short negative TTL
    return loaded;
}
```

```java
// Redisson Bloom filter populated from the catalog
RBloomFilter<String> skuBloomFilter = redisson.getBloomFilter("bf:skus");
skuBloomFilter.tryInit(5_000_000L, 0.01);       // expected items, false-positive rate
```

### Key takeaways

- Penetration is repeated misses for non-existent keys.
- Cache negative results briefly and use Bloom filters.
- Validate inputs and rate-limit abusers.

---

## 13.11 Cache Avalanche

**Cache avalanche**: many keys expire at once, or the cache itself fails, sending a flood of requests to the database.

| Cause | Prevention |
| --- | --- |
| Same TTL set for many keys at the same time (bulk load, deploy warmup) | TTL jitter (random ± 10–20%) |
| Cache cluster down | HA (replicas, cluster), circuit breaker around cache, local L1 fallback |
| Cache restart (cold) | Warm-up before taking traffic, gradual rollout |
| DB can't cope with misses | Rate-limit/bulkhead DB access on miss path, serve degraded responses |

```java
Duration ttlWithJitter(Duration base) {
    long jitter = ThreadLocalRandom.current().nextLong(-base.toMillis() / 10, base.toMillis() / 10);
    return base.plusMillis(jitter);
}

@Bean
RedisCacheManager cacheManager(RedisConnectionFactory cf) {
    var cfg = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl((key, value) -> ttlWithJitter(Duration.ofMinutes(30)));   // TtlFunction (Spring Data Redis 3.2+)
    return RedisCacheManager.builder(cf).cacheDefaults(cfg).build();
}
```

```mermaid
flowchart LR
    REQ[Request] --> CB{"Cache circuit breaker"}
    CB -->|closed| REDIS[(Redis)]
    CB -->|open| L1["Local Caffeine fallback"]
    L1 -->|miss| BH["Bulkhead: max 20 concurrent DB loads"]
    BH --> DB[(DB)]
    BH -->|full| DEG["Degraded response"]
```

### Key takeaways

- Avalanches come from mass expiry or cache outages.
- Jitter TTLs, keep caches highly available and warm them up.
- Protect the database with bulkheads and degraded responses.

---

## 13.12 Distributed Cache Consistency

| Approach | Consistency | Cost |
| --- | --- | --- |
| TTL only | Bounded staleness (TTL) | Simple |
| Evict after commit | Small race window | Low |
| Delayed double delete | Narrower race window | Extra delete |
| CDC-driven invalidation | Strong ordering per key, sub-second | Debezium infra |
| Versioned values / keys | Readers never get older version than they know | Version tracking |
| Don't cache (read from DB) | Strong | DB load |

### Delayed double delete

```java
@Transactional
public void updatePrice(String sku, BigDecimal price) {
    repo.findBySku(sku).orElseThrow().changePrice(price);
    TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {
        @Override public void afterCommit() {
            cache.evict(sku);                                                        // first delete after commit
            scheduler.schedule(() -> cache.evict(sku), 500, TimeUnit.MILLISECONDS);  // second delete removes late stale reloads
        }
    });
}
```

| Data type | Recommended approach |
| --- | --- |
| Product descriptions, images | TTL 30–60 min + event invalidation |
| Prices | Short TTL + event invalidation; checkout validates with owner |
| Stock availability badges | Short TTL (seconds) or CDC; reservation authoritative |
| User permissions | Short TTL, invalidate on change |
| Payment/order state | Usually don't cache, or cache with version checks |

### Key takeaways

- Choose cache consistency mechanisms per data type.
- Evict after commit; delayed double delete narrows races.
- Don't cache data where staleness causes harm, or validate at the owner.

---

## 13.13 Redis Pub/Sub for Cache Invalidation

```java
@Configuration
public class CacheInvalidationConfig {

    @Bean
    RedisMessageListenerContainer invalidationListener(RedisConnectionFactory cf, Cache<String, ProductDto> l1) {
        var container = new RedisMessageListenerContainer();
        container.setConnectionFactory(cf);
        container.addMessageListener((message, pattern) -> {
            String sku = new String(message.getBody(), StandardCharsets.UTF_8);
            l1.invalidate(sku);                                      // every pod evicts its local copy
        }, new ChannelTopic("cache-invalidation:products"));
        return container;
    }
}

@Component
public class ProductCacheInvalidator {
    private final StringRedisTemplate redis;
    private final CacheManager cacheManager;
    public ProductCacheInvalidator(StringRedisTemplate redis, CacheManager cacheManager) {
        this.redis = redis; this.cacheManager = cacheManager;
    }

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void on(ProductChangedDomainEvent e) {
        cacheManager.getCache("products").evict(e.sku());                         // L2 (Redis)
        redis.convertAndSend("cache-invalidation:products", e.sku());             // L1 on all pods
    }
}
```

| Pub/sub property | Implication |
| --- | --- |
| At-most-once, no persistence | Disconnected subscribers miss messages: keep L1 TTL short |
| Broadcast to all subscribers | Every pod gets it |
| Cluster: messages propagate to all nodes (sharded pub/sub `SSUBSCRIBE` in Redis 7+ limits scope) | Choose per volume |
| Client-side caching (`CLIENT TRACKING`, RESP3) | Redis itself sends invalidations for keys a client cached (Lettuce/Redisson support) |

### Key takeaways

- Redis pub/sub broadcasts invalidations to every pod's local cache.
- It's fire-and-forget; short L1 TTLs cover missed messages.
- Redis client-side caching can automate invalidation.

---

## 13.14 Cache Versioning

| Technique | How | Benefit |
| --- | --- | --- |
| **Versioned keys** | `product:MUG-1:v14` | New version is a new key: no stale reads after a reader knows the version |
| **Namespace version** | `catalog:v3:product:MUG-1`; bump `v3` → `v4` to invalidate everything | Mass invalidation without `SCAN`/`DEL` |
| **Versioned values** | Store `{version, data}`; reject writes of older versions | Prevents stale overwrite races |
| **Schema version in key** | `product:dto-v2:MUG-1` | Deployments with new DTO shape don't read old format |

```java
// Versioned value: only write if newer (Lua compare-and-set)
private static final RedisScript<Long> SET_IF_NEWER = RedisScript.of("""
        local cur = redis.call('HGET', KEYS[1], 'v')
        if (not cur) or tonumber(cur) < tonumber(ARGV[1]) then
          redis.call('HSET', KEYS[1], 'v', ARGV[1], 'data', ARGV[2])
          redis.call('PEXPIRE', KEYS[1], ARGV[3])
          return 1
        end
        return 0
        """, Long.class);

public void putIfNewer(String sku, long version, String json, Duration ttl) {
    redis.execute(SET_IF_NEWER, List.of("product:" + sku), String.valueOf(version), json, String.valueOf(ttl.toMillis()));
}
```

```java
// Namespace bump: invalidate all catalog cache entries at once (old keys expire naturally)
public String key(String sku) {
    String ns = redis.opsForValue().get("catalog:cache-version");     // e.g. "7"
    return "catalog:v" + ns + ":product:" + sku;
}
public void invalidateAll() { redis.opsForValue().increment("catalog:cache-version"); }
```

### Key takeaways

- Versioned keys and values prevent stale reads and stale overwrites.
- Namespace versions invalidate whole caches instantly.
- Include DTO schema versions in keys across deployments.

---

## Part 13 exercises

1. Implement cache-aside for products with `@Cacheable(sync = true)` and after-commit eviction; demonstrate the eviction-before-commit race and fix it.
2. Simulate a stampede on a hot key with 500 concurrent requests; add stale-while-revalidate and compare DB queries.
3. Add negative caching and a Bloom filter; attack with random SKUs and measure DB load.
4. Build a two-level cache with Redis pub/sub invalidation across three pods.

---

# Part 14: Distributed Failure Handling and Recovery

**Learning objectives:** handle partial failures, timeouts and unavailable services; retry safely with exponential backoff; handle duplicate requests; use dead-letter queues and deal with poison messages; replay and recover messages; degrade gracefully; reconcile data; recover saga workflows.

## 14.1 Partial Failures

Partial failure is the normal state of a distributed system: at any moment, something is degraded.

```mermaid
flowchart LR
    CHK[checkout] -->|ok| INV[inventory]
    CHK -->|slow 4 s| PAY[payment]
    CHK -->|down| REC[recommendations]
    CHK -->|ok| K[(Kafka)]
    REC -.->|"fallback: no recommendations"| CHK
    PAY -.->|"timeout + retry + circuit breaker"| CHK
```

| Principle | Application |
| --- | --- |
| Classify dependencies | Critical (payment) vs optional (recommendations) |
| Fail fast | Timeouts and circuit breakers |
| Contain failures | Bulkheads, separate pools |
| Degrade gracefully | Optional features off, core works |
| Recover automatically | Retries, replays, reconciliation |
| Make failures visible | Metrics, traces, alerts |

### Key takeaways

- Something is always partially failing in distributed systems.
- Classify dependencies as critical or optional.
- Fail fast, contain, degrade and recover automatically.

---

## 14.2 Network Timeouts

Every remote call needs a timeout; the default is often "forever".

| Timeout | Meaning | Typical value |
| --- | --- | --- |
| Connect timeout | Establishing the TCP connection | 1–2 s |
| Read/response timeout | Waiting for the response | p99.9 of the dependency + margin |
| Overall (deadline) | Whole operation including retries | User-facing budget (e.g. 3 s) |
| Connection pool acquisition | Waiting for a free connection | 1–2 s |
| DB statement/lock timeout | Long queries/locks | 5–30 s |
| Kafka `delivery.timeout.ms`, `max.poll.interval.ms` | Producer delivery, consumer processing | 120 s, 300 s defaults |

```java
@Bean
RestClient paymentClient(RestClient.Builder builder) {
    var settings = HttpClientSettings.defaults()
            .withConnectTimeout(Duration.ofSeconds(1))
            .withReadTimeout(Duration.ofSeconds(3));
    return builder.baseUrl("http://payment-service")
            .requestFactory(ClientHttpRequestFactoryBuilder.jdk().build(settings))
            .build();
}
```

### Deadline propagation

Each hop should use the **remaining** time budget, not a fresh full timeout.

```mermaid
sequenceDiagram
    participant G as Gateway (budget 3 s)
    participant O as order-service
    participant P as payment-service
    G->>O: request, deadline T+3s
    Note over O: 0.4 s used
    O->>P: call with timeout min(own 2.5 s, remaining 2.6 s)
    Note over P: if remaining < expected work, fail fast
```

Remember: **a timeout doesn't mean the operation failed** (section 1.8). Follow up with idempotent retries or status queries.

### Key takeaways

- Set connect, read, pool and overall timeouts on every remote call.
- Propagate deadlines so hops use the remaining budget.
- A timeout means "unknown outcome", not "failed".

---

## 14.3 Service Unavailability

| Situation | Handling |
| --- | --- |
| Synchronous dependency down | Circuit breaker opens → fast failure or fallback |
| Asynchronous consumer down | Messages queue in broker; processed on recovery |
| Downstream overloaded (429/503) | Respect `Retry-After`, back off, shed load |
| Whole region down | Failover to another region (if designed) |

```java
@Service
public class RecommendationClient {
    private final RestClient client;
    public RecommendationClient(RestClient recommendationRestClient) { this.client = recommendationRestClient; }

    @CircuitBreaker(name = "recommendations", fallbackMethod = "none")       // Resilience4j
    @TimeLimiter(name = "recommendations")
    public CompletableFuture<List<ProductDto>> forCustomer(UUID customerId) {
        return CompletableFuture.supplyAsync(() ->
                client.get().uri("/recommendations/{c}", customerId).retrieve().body(new ParameterizedTypeReference<>() { }));
    }

    private CompletableFuture<List<ProductDto>> none(UUID customerId, Throwable t) {
        return CompletableFuture.completedFuture(List.of());                  // optional feature: empty
    }
}
```

```yaml
resilience4j:
  circuitbreaker:
    instances:
      recommendations:
        sliding-window-size: 50
        failure-rate-threshold: 50
        slow-call-duration-threshold: 1s
        slow-call-rate-threshold: 50
        wait-duration-in-open-state: 30s
        permitted-number-of-calls-in-half-open-state: 5
```

The fault-tolerance guide in this series covers circuit breakers, bulkheads and rate limiters in depth.

### Key takeaways

- Use circuit breakers for synchronous dependencies and queues for async ones.
- Respect `429`/`503` and `Retry-After`.
- Provide fallbacks for optional features.

---

## 14.4 Retry and Exponential Backoff

```mermaid
flowchart LR
    A1["Attempt 1 fails"] -->|wait 200 ms ± jitter| A2["Attempt 2 fails"]
    A2 -->|wait 400 ms ± jitter| A3["Attempt 3 fails"]
    A3 -->|wait 800 ms ± jitter| A4["Attempt 4"]
    A4 -->|fails| GIVEUP["Give up: fallback, DLQ, or error"]
```

| Rule | Why |
| --- | --- |
| Retry only transient errors (timeouts, 503, connection reset) | Retrying 400/422 never helps |
| Retry only idempotent operations (or with idempotency keys) | Avoid duplicates |
| Exponential backoff | Give the dependency time to recover |
| **Jitter** | Avoid synchronized retry waves |
| Cap attempts and total time | Bounded latency |
| Retry at one layer | Retries at every layer multiply (3 × 3 × 3 = 27 calls) |
| Retry budgets | Limit retries to a fraction of traffic (e.g. 10%) |

```java
// Spring Framework 7 core resilience
@Configuration
@EnableResilientMethods
class ResilienceConfig { }

@Service
public class InventoryClient {
    @Retryable(includes = { ResourceAccessException.class, HttpServerErrorException.ServiceUnavailable.class },
               maxRetries = 3, delay = 200, multiplier = 2, maxDelay = 2000, jitter = 100)
    public StockLevel stock(String sku) {
        return restClient.get().uri("/stock/{sku}", sku).retrieve().body(StockLevel.class);
    }
}
```

```java
// Programmatic: Spring Framework 7 RetryTemplate
RetryTemplate retry = new RetryTemplate(RetryPolicy.builder()
        .includes(TransientDataAccessException.class)
        .maxRetries(4).delay(Duration.ofMillis(100)).multiplier(2).jitter(Duration.ofMillis(50))
        .build());
StockLevel level = retry.execute(() -> inventoryClient.fetch(sku));
```

| Backoff formula (full jitter) | `sleep = random(0, min(cap, base × 2^attempt))` |
| --- | --- |

### Key takeaways

- Retry only transient errors on idempotent operations.
- Use exponential backoff with jitter, capped attempts and a single retry layer.
- Spring Framework 7 provides `@Retryable` and `RetryTemplate` in core.

---

## 14.5 Duplicate Request Handling

Retries create duplicates by design. Combine every retry mechanism with idempotency (Part 7).

| Duplicate source | Protection |
| --- | --- |
| Client HTTP retry | `Idempotency-Key` header |
| Gateway/service mesh retries | Only for idempotent methods (GET/PUT/DELETE) by configuration |
| Message redelivery | Idempotent consumer (processed message table) |
| Saga command resend | State-guarded handlers |
| User double submit | Disable button + idempotency key generated on page load |
| Replay from DLT | Idempotent consumers |

```yaml
# Istio VirtualService: retry only on safe conditions
retries:
  attempts: 2
  perTryTimeout: 2s
  retryOn: connect-failure,refused-stream,unavailable,503
```

### Key takeaways

- Every retry layer creates duplicates.
- Pair retries with idempotency keys and idempotent consumers.
- Restrict infrastructure retries to safe methods and conditions.

---

## 14.6 Dead-Letter Queues

A **dead-letter queue/topic (DLQ/DLT)** holds messages that can't be processed after retries, so they don't block the stream and aren't lost.

```mermaid
flowchart LR
    T[(payment.commands)] --> C[Consumer]
    C -->|"fails: retry 1..N with backoff"| C
    C -->|"still failing"| DLT[(payment.commands-dlt)]
    DLT --> OPS["Alert + inspection UI"]
    OPS -->|"fixed: replay"| T
    OPS -->|"invalid: discard with audit"| ARCH[(archive)]
```

### Spring Kafka: blocking retries then DLT

```java
@Bean
DefaultErrorHandler errorHandler(KafkaTemplate<Object, Object> template) {
    var recoverer = new DeadLetterPublishingRecoverer(template,
            (rec, ex) -> new TopicPartition(rec.topic() + "-dlt", rec.partition()));   // same partition keeps key order in DLT
    var backoff = new ExponentialBackOffWithMaxRetries(4);
    backoff.setInitialInterval(1000); backoff.setMultiplier(2); backoff.setMaxInterval(15_000);
    var handler = new DefaultErrorHandler(recoverer, backoff);
    handler.addNotRetryableExceptions(DeserializationException.class, MethodArgumentNotValidException.class,
                                      InvalidCommandException.class);                   // straight to DLT
    return handler;
}
```

### Spring Kafka: non-blocking retry topics

```java
@RetryableTopic(attempts = "4", backoff = @BackOff(delay = 2000, multiplier = 3),
                dltTopicSuffix = "-dlt", exclude = InvalidCommandException.class)
@KafkaListener(topics = "notification.requests", groupId = "notification-service")
public void send(NotificationRequest req) { emailGateway.send(req); }

@DltHandler
public void dlt(NotificationRequest req, @Header(KafkaHeaders.EXCEPTION_MESSAGE) String error) {
    log.error("Notification {} dead-lettered: {}", req.id(), error);
}
```

| | Blocking retries (`DefaultErrorHandler`) | Non-blocking retry topics (`@RetryableTopic`) |
| --- | --- | --- |
| Partition blocked while retrying | Yes | No |
| Ordering per key preserved | Yes | **No** (retried message processed later) |
| Good for | Saga commands, ordered events | Independent messages (emails, webhooks) |

DLT records carry headers with the original topic, partition, offset, exception class and message, and stack trace.

### Key takeaways

- DLQs capture messages that keep failing without blocking the stream.
- Use blocking retries when order matters; retry topics when it doesn't.
- Send non-retryable errors straight to the DLT and alert on it.

---

## 14.7 Poison Messages

A **poison message** fails every time it's processed (malformed payload, unexpected data, bug). Without handling, it blocks a partition forever (Kafka) or loops endlessly (queues).

| Cause | Example |
| --- | --- |
| Deserialization failure | Invalid JSON, unknown schema ID |
| Validation failure | Negative quantity |
| Bug triggered by specific data | NPE for orders without address |
| Missing dependency data permanently | References a deleted product |

| Defense | How |
| --- | --- |
| `ErrorHandlingDeserializer` | Deserialization errors go to the error handler, not a crash loop |
| Classify exceptions | Non-retryable → DLT immediately |
| Max delivery attempts | RabbitMQ quorum queues: `x-delivery-limit`; Kafka share groups: delivery count limit |
| DLT + alert | Humans investigate |
| Schema validation at producer | Prevent bad messages entering |

```yaml
# RabbitMQ quorum queue with delivery limit and dead-lettering
arguments:
  x-queue-type: quorum
  x-delivery-limit: 5
  x-dead-letter-exchange: payment.dlx
  x-dead-letter-strategy: at-least-once
```

### Key takeaways

- Poison messages fail on every attempt and can block processing.
- Catch deserialization errors, classify exceptions and cap delivery attempts.
- Route them to a DLT and fix the root cause.

---

## 14.8 Message Replay and Recovery

| Recovery scenario | Technique |
| --- | --- |
| Bug fixed, DLT messages must be reprocessed | Replay DLT → original topic |
| Consumer processed events wrongly | Reset consumer group offsets, reprocess (idempotent!) |
| Downstream DB restored from backup | Replay events since backup time |
| New projection | Replay from earliest |
| Outbox rows unpublished after outage | Relay catches up automatically |

```java
@RestController
@RequestMapping("/admin/dlt")
@PreAuthorize("hasRole('OPS')")
class DltReplayController {
    private final KafkaTemplate<String, byte[]> kafka;
    private final ConsumerFactory<String, byte[]> cf;

    DltReplayController(KafkaTemplate<String, byte[]> kafka, ConsumerFactory<String, byte[]> cf) {
        this.kafka = kafka; this.cf = cf;
    }

    @PostMapping("/{dltTopic}/replay")
    int replay(@PathVariable String dltTopic, @RequestParam(defaultValue = "100") int max) {
        int count = 0;
        try (Consumer<String, byte[]> consumer = cf.createConsumer("dlt-replayer", null)) {
            consumer.subscribe(List.of(dltTopic));
            for (ConsumerRecord<String, byte[]> rec : consumer.poll(Duration.ofSeconds(5))) {
                if (count >= max) break;
                String originalTopic = new String(rec.headers().lastHeader(KafkaHeaders.DLT_ORIGINAL_TOPIC).value());
                var out = new ProducerRecord<>(originalTopic, rec.key(), rec.value());
                rec.headers().forEach(h -> { if (!h.key().startsWith("kafka_dlt")) out.headers().add(h); });
                out.headers().add("replayed-from-dlt", "true".getBytes());
                kafka.send(out).join();
                count++;
            }
            consumer.commitSync();
        }
        return count;
    }
}
```

| Replay rule | Why |
| --- | --- |
| Consumers idempotent | Replays reprocess |
| Replay in small batches with monitoring | Avoid re-triggering mass failures |
| Preserve keys and headers | Ordering and tracing |
| Mark replayed messages | Audit and debugging |
| Disable side effects when rebuilding projections | No duplicate emails/charges |

### Key takeaways

- Replay DLT messages after fixes and reset offsets to reprocess.
- Preserve keys/headers and replay gradually.
- Idempotent consumers make replay safe.

---

## 14.9 Graceful Degradation

Provide reduced but useful functionality when dependencies fail.

| Failed dependency | Degraded behavior |
| --- | --- |
| Recommendations | Hide section or show bestsellers (static) |
| Reviews | Hide reviews |
| Search cluster | Basic category browsing from DB |
| Real-time stock | Show "check availability at checkout" |
| Payment provider A | Switch to provider B or offer invoice payment |
| Loyalty service | Accept order, award points later (async) |
| Pricing service | Serve cached prices; checkout validates or queues |

```java
public ProductPage productPage(String sku) {
    ProductDto product = catalog.get(sku);                                   // critical: fail if unavailable
    List<ReviewDto> reviews = safely(() -> reviewsClient.top(sku), List.of()); // optional
    Availability availability = safely(() -> inventoryClient.availability(sku), Availability.UNKNOWN);
    return new ProductPage(product, reviews, availability);
}

private <T> T safely(Supplier<T> call, T fallback) {
    try { return call.get(); }
    catch (Exception e) { meters.counter("degraded.calls").increment(); return fallback; }
}
```

| Technique | Purpose |
| --- | --- |
| Feature flags / kill switches | Turn off expensive features during incidents |
| Load shedding | Reject low-priority traffic first |
| Static fallbacks | Cached/precomputed content |
| Asynchronous deferral | Accept work now, process later |

### Key takeaways

- Keep core functions working when optional dependencies fail.
- Use fallbacks, feature flags, load shedding and deferral.
- Measure how often you degrade.

---

## 14.10 Data Reconciliation

Reconciliation (section 5.11) is the final recovery mechanism after failures.

| Reconciliation | Compares | Fix |
| --- | --- | --- |
| Payments vs orders | Captured payments vs confirmed orders | Confirm order or refund |
| Payment provider vs ledger | Provider settlement report vs internal payments | Investigate discrepancies |
| Inventory reservations vs orders | Active reservations vs live orders | Release orphaned reservations |
| Outbox vs consumers | Published events vs projection state | Republish / rebuild |
| Shipments vs orders | Paid orders without shipment after SLA | Create shipment / alert |

```mermaid
flowchart TB
    SCHED["Scheduled reconciler<br/>(ShedLock)"] --> FETCH["Fetch source of truth<br/>for time window"]
    FETCH --> COMPARE["Compare with dependent data"]
    COMPARE --> CLASSIFY{"Mismatch type"}
    CLASSIFY -->|known, safe| AUTOFIX["Automatic idempotent repair"]
    CLASSIFY -->|unknown / risky| TICKET["Create ticket / manual queue"]
    AUTOFIX --> METRIC["Metrics + audit log"]
    TICKET --> METRIC
```

```sql
-- Orphaned reservations: reserved for orders that are no longer active
SELECT r.order_id, r.created_at
FROM reservation r
LEFT JOIN order_status_copy o ON o.order_id = r.order_id
WHERE r.status = 'ACTIVE'
  AND r.created_at < now() - interval '30 minutes'
  AND (o.order_id IS NULL OR o.status IN ('REJECTED', 'CANCELLED'));
```

### Key takeaways

- Reconciliation compares systems against the source of truth after failures.
- Auto-fix known cases idempotently; escalate the rest.
- Record metrics and audit logs for every repair.

---

## 14.11 Distributed System Recovery Strategies

| Strategy | Description |
| --- | --- |
| Backward recovery | Undo to a previous consistent state (compensations, restore backup) |
| Forward recovery | Push forward to a new consistent state (retry, complete remaining steps) |
| Checkpointing | Persist progress so work resumes (consumer offsets, saga state, projection checkpoints) |
| Replay | Rebuild state from logs/events |
| Restore + replay | Restore DB backup, replay events since backup |
| Rebuild from source of truth | Drop derived data and recompute |
| Failover | Switch to replicas/regions |

```mermaid
flowchart TD
    INC[Incident: data inconsistent] --> Q1{"Derived data only?<br/>(projection, cache, index)"}
    Q1 -->|yes| REBUILD["Rebuild from events / source"]
    Q1 -->|no| Q2{"Can process move forward?"}
    Q2 -->|yes| FWD["Forward recovery:<br/>retry / complete steps"]
    Q2 -->|no| BWD["Backward recovery:<br/>compensate"]
    FWD --> REC["Reconcile + verify"]
    BWD --> REC
    REBUILD --> REC
```

| Preparedness | Example |
| --- | --- |
| Runbooks | "Outbox backlog growing", "DLT not empty", "Projection lag" |
| Tooling | DLT replay endpoint, offset reset scripts, saga admin UI |
| Backups with tested restores | Point-in-time recovery for PostgreSQL |
| Event retention | Long enough to replay after restore |
| Game days | Practice recovery |

### Key takeaways

- Choose backward (compensate) or forward (complete) recovery per case.
- Derived data is rebuilt from sources; primary data restored and replayed.
- Prepare runbooks, tools and tested backups in advance.

---

## 14.12 Handling Unavailable Downstream Services

| Interaction | Strategy when downstream is down |
| --- | --- |
| Synchronous read, optional | Fallback/default, cached value |
| Synchronous read, critical | Fail fast with clear error (503), circuit breaker |
| Synchronous write, critical | Convert to async: accept, queue, process later (202) |
| Asynchronous command | Broker buffers; consumer catches up |
| Third-party API | Queue + retry with backoff for hours; alternate provider |

```java
// Store-and-forward: accept the request even if the downstream is down
@Transactional
public ResponseEntity<Void> requestReturn(ReturnRequest req) {
    returns.save(ReturnCase.requested(req));
    outbox.add("Return", req.orderId(), "ReturnRequested", ReturnRequested.from(req));   // delivered when available
    return ResponseEntity.accepted().build();
}
```

```mermaid
sequenceDiagram
    participant U as User
    participant O as order-service
    participant K as Kafka
    participant W as warehouse-service (down)
    U->>O: request return
    O->>O: save + outbox
    O-->>U: 202 Accepted "return requested"
    O->>K: ReturnRequested
    Note over K,W: messages wait in Kafka
    W->>K: back online, consume backlog
    W->>K: ReturnLabelCreated
    K->>O: update status, notify user
```

### Key takeaways

- Fallbacks for optional reads, fast failure for critical reads.
- Turn critical writes into asynchronous store-and-forward operations.
- Brokers buffer work until downstream services recover.

---

## 14.13 Failure Recovery in Saga Workflows

| Saga failure | Recovery |
| --- | --- |
| Orchestrator crashes | Restart, load non-terminal sagas, resend current commands (idempotent) |
| Participant down | Commands wait in broker; step deadline triggers retries, then compensation |
| Reply lost | Watchdog resends command; participant replies again from recorded result |
| Compensation fails repeatedly | Exponential retry; after limit → `NEEDS_ATTENTION` + alert; manual tools |
| Late reply after timeout/compensation | Orchestrator compensates the late success (e.g. release late reservation) |
| Bug in saga logic | Fix, then resume affected sagas via admin endpoint |
| Inconsistent final state | Reconciliation job |

```java
@RestController
@RequestMapping("/admin/sagas")
@PreAuthorize("hasRole('OPS')")
class SagaAdminController {
    private final SagaRepository sagas;
    private final CheckoutSagaOrchestrator orchestrator;

    SagaAdminController(SagaRepository sagas, CheckoutSagaOrchestrator orchestrator) {
        this.sagas = sagas; this.orchestrator = orchestrator;
    }

    @GetMapping
    List<SagaView> list(@RequestParam SagaState state) { return sagas.findByState(state).stream().map(SagaView::from).toList(); }

    @PostMapping("/{id}/retry")
    void retry(@PathVariable UUID id) { orchestrator.resendCurrentCommand(sagas.findById(id).orElseThrow()); }

    @PostMapping("/{id}/compensate")
    void compensate(@PathVariable UUID id) { orchestrator.timeout(sagas.findById(id).orElseThrow()); }
}
```

Workflow engines (Temporal, Camunda) provide durable execution, automatic retries, timers and visibility out of the box, which removes much of this custom code.

### Key takeaways

- Persisted saga state plus idempotent commands make recovery a matter of resending.
- Late replies after compensation must be compensated too.
- Provide admin tools for stuck sagas or use a workflow engine.

---

## Part 14 exercises

1. Configure timeouts, retries with jitter and a circuit breaker for the payment client; test with Toxiproxy latency.
2. Send a malformed message and verify it lands in the DLT without blocking the partition; replay it after fixing the consumer.
3. Implement store-and-forward for return requests while warehouse-service is stopped.
4. Write a reconciler for orphaned stock reservations and verify it releases them.

---

# Part 15: Distributed System Design Patterns

**Learning objectives:** know the main distributed data and architecture patterns, the problems they solve, how to implement them in Spring/Kubernetes, and their trade-offs. Patterns covered in earlier parts are summarized with references.

```mermaid
flowchart TB
    subgraph data["Data patterns"]
        DPS[Database per Service]
        AC[API Composition]
        CQ[CQRS]
        MV[Materialized View]
        ES[Event Sourcing]
        CDCP[Change Data Capture]
    end
    subgraph tx["Consistency patterns"]
        SG[Saga]
        OB[Transactional Outbox]
    end
    subgraph mig["Migration / integration"]
        SF[Strangler Fig]
        ACL[Anti-Corruption Layer]
        BFF[Backend for Frontend]
    end
    subgraph infra["Infrastructure / resilience"]
        SN[Shared Nothing]
        BH[Bulkhead]
        LE[Leader Election]
        SC[Sidecar]
    end
```

## 15.1 API Composition

| | |
| --- | --- |
| Problem | Query data owned by several services |
| Solution | A composer calls owners in parallel and joins in memory |
| Use when | Simple queries, small results, fresh data needed |
| Avoid when | Large joins, cross-service filtering/sorting, high availability needed |
| Details | Section 2.9 |

```mermaid
flowchart LR
    C[Client] --> COMP[Composer / BFF]
    COMP --> A[order-service]
    COMP --> B[payment-service]
    COMP --> D[shipping-service]
```

### Key takeaways

- API composition joins data from several services at query time.
- Call in parallel with timeouts and partial results.
- Replace with CQRS views for complex queries.

---

## 15.2 Database-per-Service

| | |
| --- | --- |
| Problem | Shared databases couple services |
| Solution | Each service owns a private database/schema |
| Consequences | No cross-service joins/transactions → need sagas, outbox, CQRS |
| Details | Sections 2.1–2.3 |

### Key takeaways

- Each service owns its data exclusively.
- It enables independent evolution and deployment.
- It requires distributed data patterns for consistency and queries.

---

## 15.3 Saga Pattern

| | |
| --- | --- |
| Problem | Business transactions span services without distributed ACID |
| Solution | Sequence of local transactions with compensations |
| Variants | Orchestration, choreography |
| Details | Part 4 |

### Key takeaways

- Sagas coordinate multi-service changes with local transactions and compensations.
- Choose orchestration for complex flows, choreography for simple ones.
- Combine with outbox and idempotency.

---

## 15.4 Transactional Outbox

| | |
| --- | --- |
| Problem | Dual writes to DB and broker aren't atomic |
| Solution | Write events to an outbox table in the same transaction; relay publishes |
| Variants | Polling publisher, log tailing (Debezium) |
| Details | Part 6 |

### Key takeaways

- The outbox makes state changes and events atomic.
- A relay publishes at-least-once.
- Consumers must be idempotent.

---

## 15.5 CQRS

| | |
| --- | --- |
| Problem | One model can't serve complex writes and diverse, high-volume reads well |
| Solution | Separate command and query models |
| Details | Part 9 |

### Key takeaways

- CQRS separates write and read models.
- Read models are built from events.
- Apply selectively where read needs justify it.

---

## 15.6 Event Sourcing

| | |
| --- | --- |
| Problem | Need full history, audit, temporal queries; atomic state + events |
| Solution | Store state as an append-only event stream |
| Details | Part 10 |

### Key takeaways

- Events are the source of truth; state is derived.
- Requires CQRS for queries and careful versioning.
- Best in audit-heavy, behavior-rich domains.

---

## 15.7 Strangler Fig Pattern

Incrementally replace a legacy system by routing functionality piece by piece to new services, until the old system can be removed (named after the strangler fig vine, by Martin Fowler).

```mermaid
flowchart LR
    U[Users] --> PROXY["Routing layer<br/>API gateway / proxy"]
    PROXY -->|"/catalog/* (migrated)"| NEW["catalog-service (new)"]
    PROXY -->|"/orders/* (migrated)"| NEW2["order-service (new)"]
    PROXY -->|"everything else"| MONO["Legacy monolith"]
    MONO -->|"CDC / events"| NEW
    NEW -->|"sync back if needed"| MONO
```

| Step | Action |
| --- | --- |
| 1 | Put a routing facade in front of the monolith |
| 2 | Pick a bounded context with low coupling and high value |
| 3 | Build the new service; sync data (CDC from monolith, events back) |
| 4 | Route traffic gradually (by path, header, percentage) |
| 5 | Make the new service the data owner; stop writes in the monolith |
| 6 | Remove the old code; repeat |

```yaml
# Spring Cloud Gateway routes during migration
spring:
  cloud:
    gateway:
      server:
        webmvc:
          routes:
            - id: catalog-new
              uri: http://catalog-service
              predicates:
                - Path=/api/catalog/**
            - id: legacy
              uri: http://legacy-shop
              predicates:
                - Path=/**
```

| Risk | Mitigation |
| --- | --- |
| Two sources of truth during migration | Clear ownership per phase, sync via CDC/events |
| Long migrations stall | Prioritize, remove old code promptly |
| Shared database coupling | Migrate data ownership early |

### Key takeaways

- The strangler fig replaces legacy systems incrementally behind a routing layer.
- Data synchronization and ownership transfer are the hardest parts.
- Remove migrated code to finish each step.

---

## 15.8 Anti-Corruption Layer

An **anti-corruption layer (ACL)** translates between your domain model and an external or legacy model, so foreign concepts don't leak into your service.

```mermaid
flowchart LR
    LEG["Legacy ERP<br/>ART_NR, LAGERBESTAND, STATUS_CD 3"] --> ACL["Anti-corruption layer<br/>adapter + translator"]
    ACL --> DOM["inventory-service domain<br/>sku, available, StockStatus.IN_STOCK"]
```

```java
// ACL translating the legacy ERP's stock feed into domain events
@Component
class ErpStockTranslator {
    private final Outbox outbox;
    ErpStockTranslator(Outbox outbox) { this.outbox = outbox; }

    @KafkaListener(topics = "erp.dbo.ARTIKEL_BESTAND", groupId = "inventory-acl")      // raw CDC from legacy DB
    @Transactional
    void on(ErpStockRow row) {
        String sku = SkuMapping.fromErpArticleNumber(row.ART_NR());
        StockStatus status = switch (row.STATUS_CD()) {
            case 1 -> StockStatus.DISCONTINUED;
            case 3 -> StockStatus.IN_STOCK;
            case 4 -> StockStatus.BACKORDER;
            default -> throw new UnknownErpStatusException(row.STATUS_CD());
        };
        outbox.add("Stock", sku, "StockLevelChanged", new StockLevelChanged(sku, row.LAGERBESTAND(), status));
    }
}
```

| Component | Role |
| --- | --- |
| Facade | Simplified interface to the external system |
| Adapter | Protocol conversion (SOAP, files, DB) |
| Translator | Model conversion (codes, names, structures) |

### Key takeaways

- An ACL protects your domain from foreign models.
- It combines facades, adapters and translators.
- Essential in strangler fig migrations and third-party integrations.

---

## 15.9 Backend for Frontend (BFF)

A **BFF** is a backend dedicated to one frontend (web, mobile, partner API), shaping data and composing calls for that client.

```mermaid
flowchart LR
    WEB[Web app] --> BFFW[Web BFF]
    MOB[Mobile app] --> BFFM[Mobile BFF]
    PART[Partners] --> PAPI[Partner API]
    BFFW --> O[order-service]
    BFFW --> C[catalog-service]
    BFFM --> O
    BFFM --> C
    PAPI --> O
```

| Benefit | Drawback |
| --- | --- |
| Responses tailored per client (smaller payloads for mobile) | More services to maintain |
| Client-specific auth/session handling (token handler pattern) | Risk of duplicated logic |
| Frontend teams own their BFF | Business logic must stay in domain services |
| Aggregation close to the client | |

```java
@RestController
@RequestMapping("/mobile/home")
class MobileHomeController {
    private final CatalogClient catalog;
    private final OrderClient orders;
    MobileHomeController(CatalogClient catalog, OrderClient orders) { this.catalog = catalog; this.orders = orders; }

    @GetMapping
    MobileHome home(@AuthenticationPrincipal Jwt jwt) throws Exception {
        try (var exec = Executors.newVirtualThreadPerTaskExecutor()) {
            var featured = exec.submit(() -> catalog.featured(8));
            var lastOrder = exec.submit(() -> orders.latest(jwt.getSubject()));
            return new MobileHome(featured.get().stream().map(MobileProductCard::from).toList(),   // small cards for mobile
                                  lastOrder.get().map(MobileOrderStatus::from).orElse(null));
        }
    }
}
```

### Key takeaways

- A BFF serves one client type with tailored, aggregated APIs.
- It reduces client complexity and payload size.
- Keep business rules in domain services, not BFFs.

---

## 15.10 Shared Nothing Architecture

In a **shared-nothing** architecture, each node has its own CPU, memory and storage and shares nothing with others except the network.

| Shared resource avoided | Instead |
| --- | --- |
| Shared database | Database per service, partitioned data |
| Shared file system | Object storage with per-service buckets |
| Shared in-memory state | Stateless services + external stores |
| Shared libraries with business logic | Duplicated small utilities or versioned contracts |
| Shared mutable caches across services | Per-service caches |

```mermaid
flowchart LR
    subgraph n1["Node / partition 1"]
        S1[service instance] --> D1[(data shard 1)]
    end
    subgraph n2["Node / partition 2"]
        S2[service instance] --> D2[(data shard 2)]
    end
    subgraph n3["Node / partition 3"]
        S3[service instance] --> D3[(data shard 3)]
    end
    R[Router by key] --> S1
    R --> S2
    R --> S3
```

Shared-nothing enables near-linear horizontal scaling (Kafka partitions, Cassandra, sharded databases) and isolates failures, at the cost of cross-partition operations being expensive.

### Key takeaways

- Shared-nothing nodes share only the network.
- It scales horizontally and isolates failures.
- Cross-partition queries and transactions become expensive.

---

## 15.11 Materialized View

| | |
| --- | --- |
| Problem | Expensive or cross-service queries at read time |
| Solution | Precompute and store query results; update on changes |
| Details | Section 2.11 and Part 9 |

| Implementation | Example |
| --- | --- |
| Event-driven table | `customer_order_summary` |
| Database materialized view | `REFRESH MATERIALIZED VIEW CONCURRENTLY daily_sales` |
| Stream processing | Kafka Streams KTable |
| Search index | Elasticsearch documents |

### Key takeaways

- Materialized views precompute reads for speed.
- Keep them updated by events, refreshes or stream processing.
- They're rebuildable derived data.

---

## 15.12 Change Data Capture

| | |
| --- | --- |
| Problem | Propagate database changes reliably without dual writes or code changes |
| Solution | Read the transaction log and stream changes |
| Uses | Outbox relay, replication, cache invalidation, legacy integration, analytics |
| Details | Sections 6.9, 6.10, 12.7 |

### Key takeaways

- CDC turns database logs into event streams.
- It powers outbox publishing, replication and migrations.
- Expose public contracts (outbox) rather than raw tables to other services.

---

## 15.13 Bulkhead Pattern

Isolate resources per dependency or workload so one failure can't exhaust everything (named after watertight compartments in ships).

```mermaid
flowchart LR
    REQ[Incoming requests] --> APP[order-service]
    subgraph pools["Isolated pools"]
        P1["Payment calls<br/>max 20 concurrent"]
        P2["Recommendations<br/>max 5 concurrent"]
        P3["DB pool<br/>max 30 connections"]
    end
    APP --> P1 --> PAY[payment-service]
    APP --> P2 --> REC[recommendations]
    APP --> P3 --> DB[(DB)]
```

```yaml
resilience4j:
  bulkhead:
    instances:
      recommendations:
        max-concurrent-calls: 5
        max-wait-duration: 0
      payment:
        max-concurrent-calls: 20
        max-wait-duration: 100ms
```

```java
@Bulkhead(name = "recommendations", fallbackMethod = "noRecommendations")
public List<ProductDto> recommendations(UUID customerId) { return client.forCustomer(customerId); }

// Spring Framework 7 core alternative
@ConcurrencyLimit(5)
public List<ProductDto> recommendationsCore(UUID customerId) { return client.forCustomer(customerId); }
```

| Bulkhead level | Example |
| --- | --- |
| Thread/concurrency per dependency | Resilience4j bulkhead, `@ConcurrencyLimit` |
| Connection pools per dependency | Separate HTTP client pools |
| Separate consumer groups/instances per workload | Critical vs bulk Kafka consumers |
| Separate deployments | Checkout pods vs reporting pods |
| Cell-based architecture | Customers partitioned into independent cells |

### Key takeaways

- Bulkheads isolate resources so failures don't spread.
- Apply them at concurrency, pool, deployment and cell levels.
- Slow optional dependencies get small bulkheads.

---

## 15.14 Leader Election

Choose one instance among many to perform a task (scheduled jobs, single-consumer sources, coordination).

| Mechanism | Notes |
| --- | --- |
| Kubernetes Lease objects | `coordination.k8s.io/v1` Lease; Spring Cloud Kubernetes leader election |
| etcd / ZooKeeper / Consul | Consensus-based, safe (ZooKeeper via Spring Integration, Curator) |
| Database lock | `pg_try_advisory_lock`, lock table with lease (section 11.6) |
| Redis lock | Simpler, weaker guarantees |
| Kafka consumer group with single partition | One active consumer naturally |

```java
// Spring Integration leader election with a JDBC lock registry
@Bean
DefaultLockRepository lockRepository(DataSource ds) { return new DefaultLockRepository(ds); }

@Bean
JdbcLockRegistry lockRegistry(LockRepository repo) { return new JdbcLockRegistry(repo); }

@Bean
LockRegistryLeaderInitiator leaderInitiator(JdbcLockRegistry registry) {
    return new LockRegistryLeaderInitiator(registry);
}

@EventListener
void onGranted(OnGrantedEvent e) { exporter.start(); }   // became leader

@EventListener
void onRevoked(OnRevokedEvent e) { exporter.stop(); }    // lost leadership: stop immediately
```

| Requirement | Why |
| --- | --- |
| Leases with renewal | Detect dead leaders |
| Stop work on losing leadership | Avoid two leaders acting |
| Fencing tokens for writes | Protect against paused former leaders |
| Idempotent leader work | Handover may repeat work |

### Key takeaways

- Leader election picks one instance for singleton tasks.
- Use Kubernetes leases, consensus stores or database locks.
- Leaders must stop on revocation; use fencing and idempotency.

---

## 15.15 Sidecar Pattern

A **sidecar** runs alongside the application container in the same pod, providing infrastructure capabilities without changing application code.

```mermaid
flowchart LR
    subgraph pod["Kubernetes pod"]
        APP["order-service container"] <-->|localhost| SC["Sidecar<br/>Envoy proxy / log agent / Dapr"]
    end
    SC <-->|mTLS| OTHER[Other services]
    SC --> OBS[Telemetry backend]
```

| Sidecar | Provides |
| --- | --- |
| Envoy (Istio service mesh) | mTLS, retries, timeouts, traffic shifting, telemetry |
| Linkerd proxy | mTLS, retries, metrics |
| Fluent Bit / OpenTelemetry Collector | Log and telemetry shipping |
| Dapr | Pub/sub, state, bindings, workflows via local API |
| Vault Agent | Secret injection and renewal |
| Cloud SQL Auth Proxy | Secure database connectivity |

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: order-service
spec:
  containers:
    - name: app
      image: shopsphere/order-service:1.4.0
    - name: otel-collector                 # sidecar
      image: otel/opentelemetry-collector-contrib:latest
      args: ["--config=/etc/otel/config.yaml"]
```

Kubernetes native sidecar containers (`initContainers` with `restartPolicy: Always`, stable since Kubernetes 1.33) start before and stop after the main container, fixing old startup/shutdown ordering issues. Ambient (sidecar-less) service mesh modes are an alternative that moves proxies to node-level components.

| Benefit | Cost |
| --- | --- |
| Language-agnostic infrastructure | Extra resources per pod |
| Consistent policies across services | Added latency hop |
| Upgrades independent of app | Operational complexity |

### Key takeaways

- Sidecars add infrastructure features next to the app without code changes.
- Service meshes, telemetry agents and secret agents are common sidecars.
- Native sidecar containers and ambient meshes reduce traditional drawbacks.

---

## Part 15 exercises

1. For each pattern in this part, name a ShopSphere problem it solves and one it would make worse.
2. Plan a strangler fig migration of ShopSphere's legacy catalog with an anti-corruption layer and CDC.
3. Add bulkheads for payment and recommendations calls; load-test with recommendations slowed down.
4. Implement leader election for the outbox relay using Spring Integration's JDBC lock registry.

---

# Part 16: Distributed Systems Testing and Production Considerations

**Learning objectives:** test distributed transactions, eventual consistency, sagas and duplicate handling; run integration tests with Testcontainers; simulate network failures and practice chaos engineering; trace requests with correlation IDs; monitor event processing; detect inconsistencies, recover data, design for failure and test performance.

## 16.1 Testing Distributed Transactions

```mermaid
flowchart TB
    UT["Unit tests<br/>aggregates, saga state machine, handlers"] --> CT["Contract tests<br/>APIs and event schemas"]
    CT --> IT["Integration tests<br/>service + real DB + Kafka (Testcontainers)"]
    IT --> CIT["Component / multi-service tests<br/>docker compose, failure injection"]
    CIT --> E2E["Few end-to-end tests<br/>staging"]
```

| What to test | How |
| --- | --- |
| Local transaction atomicity | State + outbox rolled back together on exception |
| Each saga step and compensation | Unit tests of orchestrator handlers |
| Failure at each step | Inject failures; assert compensations and final state |
| Duplicate and late replies | Send twice / after timeout |
| Concurrency | Parallel commands; optimistic locking behavior |
| Contracts | Spring Cloud Contract / Pact for REST and messages |

```java
@Test
void outboxAndStateRollBackTogether() {
    assertThatThrownBy(() -> orderService.place(placeOrderThatFailsValidationAfterSave()))
            .isInstanceOf(ValidationException.class);
    assertThat(orderRepository.count()).isZero();
    assertThat(outboxRepository.count()).isZero();
}
```

### Key takeaways

- Test most logic with unit tests; verify integration with real infrastructure.
- Test every failure point, duplicates and concurrency.
- Contract tests protect API and event compatibility.

---

## 16.2 Testing Eventual Consistency

Asynchronous outcomes need **polling assertions** with timeouts, not `Thread.sleep`.

```java
@Test
void orderHistoryEventuallyShowsPaidStatus() {
    UUID orderId = placeOrder();
    publishPaymentCompleted(orderId);

    await().atMost(Duration.ofSeconds(10))
           .pollInterval(Duration.ofMillis(200))
           .untilAsserted(() -> assertThat(orderHistory.get(orderId).paymentStatus()).isEqualTo("PAID"));
}
```

| Test | Purpose |
| --- | --- |
| Convergence | Final state reached within the SLO |
| Out-of-order delivery | Send events in different orders; same final state |
| Duplicates | Same final state when events repeat |
| Replay | Rebuild projection from scratch matches incremental result |
| Staleness bounds | Measure propagation delay under load |

```java
@ParameterizedTest
@MethodSource("allPermutationsOfOrderEvents")
void projectionConvergesRegardlessOfOrder(List<Object> events) {
    events.forEach(this::publish);
    await().atMost(Duration.ofSeconds(10)).untilAsserted(() ->
            assertThat(orderHistory.get(ORDER_ID)).isEqualTo(expectedFinalView()));
}
```

### Key takeaways

- Use Awaitility-style polling assertions for async outcomes.
- Test convergence with reordered, duplicated and replayed events.
- Measure propagation delays against SLOs.

---

## 16.3 Testing Saga Workflows

```java
class CheckoutSagaOrchestratorTest {
    private final InMemorySagaRepository sagas = new InMemorySagaRepository();
    private final RecordingOutbox outbox = new RecordingOutbox();
    private final FakeOrders orders = new FakeOrders();
    private final CheckoutSagaOrchestrator orchestrator =
            new CheckoutSagaOrchestrator(sagas, orders, outbox, Clock.fixed(NOW, ZoneOffset.UTC));

    @Test
    void happyPath() {
        orchestrator.start(order());
        assertThat(outbox.lastCommand()).isInstanceOf(ReserveStock.class);

        orchestrator.on(new StockReserved(ORDER_ID));
        assertThat(outbox.lastCommand()).isInstanceOf(AuthorizePayment.class);

        orchestrator.on(new PaymentAuthorized(ORDER_ID, "pay-1"));
        assertThat(sagas.get(ORDER_ID).getState()).isEqualTo(SagaState.CONFIRMED);
        assertThat(orders.get(ORDER_ID).getStatus()).isEqualTo(OrderStatus.CONFIRMED);
    }

    @Test
    void paymentDeclinedReleasesStock() {
        orchestrator.start(order());
        orchestrator.on(new StockReserved(ORDER_ID));
        orchestrator.on(new PaymentDeclined(ORDER_ID, "insufficient funds"));
        assertThat(outbox.lastCommand()).isInstanceOf(ReleaseStock.class);

        orchestrator.on(new StockReleased(ORDER_ID));
        assertThat(sagas.get(ORDER_ID).getState()).isEqualTo(SagaState.REJECTED);
    }

    @Test
    void duplicateReplyIsIgnored() {
        orchestrator.start(order());
        orchestrator.on(new StockReserved(ORDER_ID));
        int commandsBefore = outbox.size();
        orchestrator.on(new StockReserved(ORDER_ID));            // duplicate
        assertThat(outbox.size()).isEqualTo(commandsBefore);
    }
}
```

| Saga test matrix | Cases |
| --- | --- |
| Paths | Happy path, each business failure |
| Timing | Timeout at each step, late replies after timeout |
| Duplicates | Each reply twice |
| Crash recovery | Restart orchestrator mid-saga (integration test) |
| Compensation failure | Participant rejects compensation, retries, `NEEDS_ATTENTION` |

### Key takeaways

- Unit-test the orchestrator as a state machine with fakes.
- Cover happy paths, failures, timeouts, duplicates and late replies.
- Add integration tests for crash recovery with real infrastructure.

---

## 16.4 Testing Duplicate Event Processing

```java
@SpringBootTest
@Testcontainers
class DuplicateProcessingIT {
    @Container @ServiceConnection static PostgreSQLContainer pg = new PostgreSQLContainer("postgres:18");
    @Container @ServiceConnection static KafkaContainer kafka = new KafkaContainer("apache/kafka:4.2.0");

    @Autowired KafkaTemplate<String, String> template;
    @Autowired JdbcClient jdbc;

    @Test
    void sameEventTwiceAwardsPointsOnce() {
        String eventId = UUID.randomUUID().toString();
        send("order.events", "981", orderConfirmedJson("981"), eventId);
        send("order.events", "981", orderConfirmedJson("981"), eventId);       // duplicate delivery

        await().atMost(Duration.ofSeconds(10)).untilAsserted(() ->
                assertThat(points("c-17")).isEqualTo(25));
        // wait a little longer to make sure the duplicate didn't add more
        await().during(Duration.ofSeconds(2)).atMost(Duration.ofSeconds(3)).untilAsserted(() ->
                assertThat(points("c-17")).isEqualTo(25));
    }

    @Test
    void redeliveryAfterCrashBeforeOffsetCommitIsHarmless() {
        // simulate: listener processes then throws AFTER commit of DB tx (e.g. via test hook), Kafka redelivers
        // assert single effect
    }
}
```

| Duplicate scenario to simulate | How |
| --- | --- |
| Same event ID twice | Publish twice |
| Same business event, different IDs (producer bug) | Business unique constraints must catch it |
| Redelivery after consumer crash | Throw after processing; container redelivers |
| Rebalance | Stop/start consumers during processing |
| DLT replay of processed message | Replay and assert no double effect |

### Key takeaways

- Send duplicates explicitly and assert single effects.
- Use `await().during(...)` to prove nothing changes afterwards.
- Simulate crashes, rebalances and replays.

---

## 16.5 Integration Testing with Testcontainers

```java
@TestConfiguration(proxyBeanMethods = false)
public class InfraContainers {

    @Bean @ServiceConnection
    PostgreSQLContainer postgres() {
        return new PostgreSQLContainer("postgres:18").withReuse(true);
    }

    @Bean @ServiceConnection
    KafkaContainer kafka() {
        return new KafkaContainer("apache/kafka:4.2.0");
    }

    @Bean @ServiceConnection(name = "redis")
    GenericContainer<?> redis() {
        return new GenericContainer<>("redis:8").withExposedPorts(6379);
    }
}

@SpringBootTest
@Import(InfraContainers.class)
class CheckoutFlowIT {
    @Autowired OrderService orders;
    @Autowired InventoryTestClient inventory;

    @Test
    void placesAndConfirmsOrder() {
        inventory.setStock("MUG-1", 5);
        UUID id = orders.place(placeOrder("MUG-1", 2)).getId();
        await().atMost(Duration.ofSeconds(20)).untilAsserted(() ->
                assertThat(orders.get(id).getStatus()).isEqualTo(OrderStatus.CONFIRMED));
    }
}
```

| Testcontainers module | Use |
| --- | --- |
| PostgreSQL / MySQL | Real SQL, migrations, locking behavior |
| Kafka / Redpanda | Messaging, transactions |
| RabbitMQ | AMQP flows |
| Redis | Caching, locks |
| Debezium/Kafka Connect (generic containers) | CDC pipelines |
| Toxiproxy | Network fault injection |
| WireMock | External HTTP APIs (payment provider) |

| Practice | Why |
| --- | --- |
| `@ServiceConnection` | Boot wires connection details automatically |
| Reuse containers locally | Faster feedback |
| Same versions as production | Realistic behavior |
| Spring Boot `spring-boot:test-run` / `SpringApplication.from(...).with(...)` | Run the app locally against the same containers |

### Key takeaways

- Testcontainers runs real PostgreSQL, Kafka, Redis and more in tests.
- `@ServiceConnection` removes manual configuration.
- Use production versions and combine with Toxiproxy and WireMock.

---

## 16.6 Simulating Network Failures

**Toxiproxy** sits between your service and a dependency and injects latency, timeouts, bandwidth limits and connection resets.

```mermaid
flowchart LR
    APP[order-service under test] --> TP["Toxiproxy<br/>latency, reset, timeout"] --> PG[(PostgreSQL / payment stub)]
```

```java
@Testcontainers
class PaymentTimeoutIT {
    static Network network = Network.newNetwork();

    @Container static GenericContainer<?> paymentStub = new GenericContainer<>("wiremock/wiremock:3.13.0")
            .withNetwork(network).withNetworkAliases("payment").withExposedPorts(8080);

    @Container static ToxiproxyContainer toxiproxy = new ToxiproxyContainer("ghcr.io/shopify/toxiproxy:2.12.0")
            .withNetwork(network);

    static Proxy paymentProxy;

    @BeforeAll
    static void setup() throws IOException {
        var client = new ToxiproxyClient(toxiproxy.getHost(), toxiproxy.getControlPort());
        paymentProxy = client.createProxy("payment", "0.0.0.0:8666", "payment:8080");
    }

    @DynamicPropertySource
    static void props(DynamicPropertyRegistry r) {
        r.add("shop.payment.base-url", () -> "http://" + toxiproxy.getHost() + ":" + toxiproxy.getMappedPort(8666));
    }

    @Test
    void slowPaymentTriggersTimeoutAndSafeRetry() throws IOException {
        paymentProxy.toxics().latency("slow", ToxicDirection.DOWNSTREAM, 5_000);     // 5 s > 3 s read timeout
        // act: authorize payment → expect timeout, retry with same idempotency key
        // assert: payment stub received requests with the SAME Idempotency-Key header
        paymentProxy.toxics().get("slow").remove();
    }

    @Test
    void connectionResetMidResponse() throws IOException {
        paymentProxy.toxics().resetPeer("reset", ToxicDirection.DOWNSTREAM, 100);
        // assert retry + idempotency + eventual status
    }
}
```

| Failure to simulate | Tool |
| --- | --- |
| Latency, timeouts, resets | Toxiproxy |
| Broker unavailable | Stop the Kafka container mid-test |
| DB failover | Restart PostgreSQL container |
| Partition between services | Docker network disconnect |
| HTTP errors from dependencies | WireMock fault responses (`CONNECTION_RESET_BY_PEER`, 503) |

### Key takeaways

- Toxiproxy injects latency, timeouts and resets in tests.
- Stop or restart containers to simulate outages and failovers.
- Assert timeouts, retries, idempotency and final consistency.

---

## 16.7 Chaos Engineering Introduction

**Chaos engineering** is experimenting on a system to build confidence in its ability to withstand turbulent conditions in production (Principles of Chaos Engineering, from Netflix).

```mermaid
flowchart LR
    H["1 Define steady state<br/>orders/min, p99, error rate"] --> HY["2 Hypothesis<br/>'killing one payment pod<br/>doesn't affect checkout'"]
    HY --> EXP["3 Inject failure<br/>small blast radius"]
    EXP --> OBS["4 Observe metrics"]
    OBS --> LEARN["5 Learn and fix<br/>then automate the experiment"]
```

| Experiment | ShopSphere example |
| --- | --- |
| Kill pods | Delete a payment-service pod during checkout load |
| Network latency | Add 300 ms to inventory calls |
| Dependency outage | Block recommendations service |
| Broker failure | Stop one Kafka broker |
| Database failover | Trigger PostgreSQL switchover |
| Resource exhaustion | CPU/memory stress on a node |
| Clock skew | Shift time on one node |

| Tool | Notes |
| --- | --- |
| Chaos Mesh, LitmusChaos | Kubernetes-native chaos (CNCF) |
| AWS Fault Injection Service, Azure Chaos Studio | Cloud-managed |
| Gremlin | Commercial |
| Toxiproxy | Network chaos in tests and staging |

```yaml
# Chaos Mesh: 300 ms latency to inventory-service for 5 minutes
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: inventory-latency
spec:
  action: delay
  mode: all
  selector:
    labelSelectors:
      app: inventory-service
  delay:
    latency: "300ms"
    jitter: "50ms"
  duration: "5m"
```

| Principle | Why |
| --- | --- |
| Start in staging, small blast radius | Safety |
| Have an abort switch | Stop if steady state breaks badly |
| Run during working hours with the team present | Learning and response |
| Automate experiments in CI/CD over time | Prevent regressions |

### Key takeaways

- Chaos engineering tests resilience with controlled experiments.
- Define steady state, form hypotheses, inject failures, observe and learn.
- Start small, keep an abort switch and automate over time.

---

## 16.8 Distributed Tracing

**Distributed tracing** records the path of a request across services as a **trace** made of **spans**.

```mermaid
sequenceDiagram
    participant G as gateway (span A)
    participant O as order-service (span B)
    participant K as Kafka
    participant P as payment-service (span C)
    G->>O: HTTP + traceparent 00-4bf9...-a1-01
    O->>K: produce OrderPlaced + traceparent header
    K->>P: consume (span C, same trace id, linked to B)
    Note over G,P: one trace id 4bf9... across HTTP and Kafka
```

```yaml
management:
  tracing:
    sampling:
      probability: 0.1               # sample 10% in production (tail sampling in the collector is better)
  opentelemetry:
    tracing:
      export:
        otlp:
          endpoint: http://otel-collector:4318/v1/traces
spring:
  kafka:
    template:
      observation-enabled: true      # propagate trace context into Kafka headers
    listener:
      observation-enabled: true      # continue traces in consumers
```

| Trace content | Use |
| --- | --- |
| Span per HTTP call, DB query, Kafka produce/consume | Find slow steps |
| Attributes: `order.id`, `saga.state` | Search traces by business ID |
| Errors and events | Locate failures |
| Links for async messages | Connect producer and consumer spans |

Outbox relays break automatic propagation (publishing happens in another thread later): store `traceparent` in the outbox headers and restore it when publishing (section 6.5).

### Key takeaways

- Tracing follows requests across HTTP and messaging with shared trace IDs.
- Spring Boot + Micrometer Tracing + OpenTelemetry export traces with little code.
- Carry trace context through the outbox and add business IDs as attributes.

---

## 16.9 Correlation IDs and Request Tracking

| ID | Meaning | Example |
| --- | --- | --- |
| Trace ID | Technical trace of one request flow | `4bf92f3577b34da6a3ce929d0e0e4736` |
| Correlation ID | Business-level ID linking related work (may span many traces) | Order ID `981`, checkout session |
| Causation ID | ID of the message that caused this message | Command ID that produced the event |
| Idempotency key | Dedup key for an operation | `checkout-981` |

```java
@Component
public class CorrelationFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {
        String correlationId = Optional.ofNullable(req.getHeader("X-Correlation-Id"))
                .orElse(UUID.randomUUID().toString());
        MDC.put("correlationId", correlationId);
        res.setHeader("X-Correlation-Id", correlationId);
        try { chain.doFilter(req, res); }
        finally { MDC.remove("correlationId"); }
    }
}

// Propagate on Kafka messages
@Bean
ProducerInterceptor<String, String> correlationInterceptor() { /* add MDC correlationId as header */ return null; }

@KafkaListener(topics = "order.events", groupId = "payment-service")
public void on(ConsumerRecord<String, String> rec) {
    try (var ignored = MDC.putCloseable("correlationId", header(rec, "correlationId"))) {
        // logs now include correlationId
    }
}
```

```json
{"@timestamp":"2026-12-16T10:42:01Z","log.level":"INFO","service.name":"payment-service",
 "message":"Payment authorized","traceId":"4bf92f3577b34da6","correlationId":"order-981","orderId":"981"}
```

Search logs and traces by `orderId` to reconstruct everything that happened to one order across all services.

### Key takeaways

- Use trace IDs for technical flows and correlation IDs for business flows.
- Propagate IDs through HTTP headers, message headers and MDC.
- Index logs by order ID to follow a business transaction end to end.

---

## 16.10 Monitoring Event Processing

| Metric | Source | Alert example |
| --- | --- | --- |
| Consumer lag (records, time) | Kafka exporter, Burrow, `kafka.consumer.fetch.manager.records.lag` | Lag time > 60 s for 5 min |
| Processing rate and errors | `spring.kafka.listener` observations | Error rate > 1% |
| Processing duration | Listener timers | p99 > target |
| DLT size / new DLT messages | Topic end offsets | Any new message |
| Outbox backlog and oldest age | Custom gauge | Oldest > 1 min |
| CDC slot lag / retained WAL | PostgreSQL, Debezium metrics | Retained WAL > 10 GB |
| Duplicates detected | Custom counter | Spike vs baseline |
| Saga states / stuck sagas | Custom gauges | Stuck > 0 for 10 min |
| End-to-end event latency | Event time vs processing time | p99 > staleness SLO |

```mermaid
flowchart LR
    SVC[Services] -->|Micrometer| PROM[Prometheus]
    KAFKA[Kafka exporter] --> PROM
    PG[Postgres exporter] --> PROM
    PROM --> GRAF["Grafana: event pipeline dashboard"]
    PROM --> AM["Alertmanager"] --> ONCALL[On-call]
```

```promql
# Seconds of lag (if exporter provides time lag) or records lag per group
sum by (consumergroup, topic) (kafka_consumergroup_lag)

# Oldest unpublished outbox event age
max(outbox_oldest_pending_seconds)
```

### Key takeaways

- Monitor lag, errors, durations, DLTs, outbox backlog, CDC lag and saga health.
- Alert on user-visible staleness, not just raw counts.
- Build one dashboard showing the whole event pipeline.

---

## 16.11 Detecting Inconsistent Data

| Technique | Detects |
| --- | --- |
| Reconciliation jobs | Mismatches between owner and copies |
| Invariant checks (SQL "should return zero rows" queries) | Violations of business rules across data |
| Counts and checksums per day/partition | Missing or extra records |
| Shadow reads / dual reads during migrations | Differences between old and new systems |
| Consumer-side assertions | Events referencing unknown entities |
| Metrics anomalies | Confirmed orders ≠ captured payments trend |

```sql
-- Invariant: every CONFIRMED order older than 1 hour has a captured payment (via the payment-status copy)
SELECT o.id FROM orders o
LEFT JOIN payment_status_copy p ON p.order_id = o.id
WHERE o.status = 'CONFIRMED' AND o.updated_at < now() - interval '1 hour'
  AND (p.status IS NULL OR p.status <> 'CAPTURED');
```

```java
@Scheduled(cron = "0 */30 * * * *")
@SchedulerLock(name = "invariant-checks")
public void checkInvariants() {
    invariants.forEach(inv -> {
        long violations = jdbc.sql(inv.countSql()).query(Long.class).single();
        meters.gauge("data.invariant.violations", Tags.of("invariant", inv.name()), violations);
        if (violations > 0) log.warn("Invariant {} violated by {} rows", inv.name(), violations);
    });
}
```

### Key takeaways

- Detect inconsistencies proactively with reconciliation, invariant queries and checksums.
- Expose violations as metrics and alert on them.
- Shadow reads validate migrations.

---

## 16.12 Data Recovery and Reconciliation

| Situation | Recovery |
| --- | --- |
| Projection corrupted | Rebuild from events (blue/green) |
| Copy diverged | Targeted re-sync from owner (by ID or time window) |
| Events lost before outbox existed | Republish from source data ("re-emit" job) |
| Bad data written by bug | Correction events / compensating updates; never silent edits |
| Database corruption / accidental delete | Point-in-time restore + replay events since restore point |
| Payment discrepancy | Reconcile with provider reports; refunds or captures |

```java
// Re-emit job: publish current state for a set of aggregates so consumers can repair copies
@Transactional
public int reemitOrders(Instant from, Instant to) {
    List<Order> affected = orders.findUpdatedBetween(from, to);
    affected.forEach(o -> outbox.add("Order", o.getId(), "OrderStateSnapshot", OrderStateSnapshot.from(o)));
    return affected.size();     // consumers apply snapshots idempotently (version-guarded)
}
```

| Rule | Why |
| --- | --- |
| Repair toward the source of truth | Avoid spreading errors |
| Use the normal event path where possible | Consumers already handle it |
| Idempotent, version-guarded repairs | Safe to run repeatedly |
| Audit every manual correction | Compliance and learning |
| Postmortem with action items | Prevent recurrence |

### Key takeaways

- Rebuild derived data; re-sync copies from owners; correct with new events.
- Re-emit state snapshots through the normal event path.
- Make repairs idempotent and audited.

---

## 16.13 Designing for Failure

| Principle | Implementation |
| --- | --- |
| Assume every call fails | Timeouts, retries, circuit breakers |
| Assume every message duplicates or reorders | Idempotency, versions, state machines |
| Assume every process crashes at the worst time | Outbox, persisted saga state, checkpoints |
| Assume data will diverge | Reconciliation, invariants, re-sync tools |
| Avoid single points of failure | Replicas, multi-zone, leader election |
| Limit blast radius | Bulkheads, cells, rate limits |
| Prefer async for non-critical paths | Brokers buffer failures |
| Degrade gracefully | Fallbacks, feature flags |
| Make failure visible | Tracing, metrics, alerts, runbooks |
| Practice failure | Chaos experiments, game days |

```mermaid
flowchart TB
    subgraph prevent["Prevent"]
        A1[Timeouts] --- A2[Idempotency] --- A3[Outbox] --- A4[Constraints]
    end
    subgraph contain["Contain"]
        B1[Circuit breakers] --- B2[Bulkheads] --- B3[Rate limits]
    end
    subgraph recover["Recover"]
        C1[Retries/DLT] --- C2[Saga compensation] --- C3[Replay] --- C4[Reconciliation]
    end
    subgraph observe["Observe"]
        D1[Tracing] --- D2[Metrics/alerts] --- D3[Runbooks]
    end
    prevent --> contain --> recover --> observe
```

### Pre-production checklist (data consistency)

| Item | ✓ |
| --- | --- |
| Every state change that others need emits an event via outbox | |
| Every consumer is idempotent and tolerant of reordering | |
| Every remote call has timeouts; retries only with idempotency | |
| Every saga has timeouts, compensations and an admin view | |
| DLTs exist, are alerted on and have replay tooling | |
| Reconciliation jobs cover money and stock | |
| Unique constraints enforce business uniqueness | |
| Caches have TTLs and post-commit invalidation | |
| Dashboards show lag, backlog, DLTs, stuck sagas | |
| Chaos experiments ran for key dependencies | |

### Key takeaways

- Assume failures, duplicates, crashes and divergence everywhere.
- Layer prevention, containment, recovery and observability.
- Use a checklist before going to production.

---

## 16.14 Distributed System Performance Testing

| Test type | Goal | Tool |
| --- | --- | --- |
| Load test | Behavior at expected peak | Gatling, k6, JMeter |
| Stress test | Find the breaking point | Gatling, k6 |
| Soak test | Leaks and degradation over hours | k6, Gatling |
| Spike test | Sudden traffic bursts (flash sale) | k6 |
| Event pipeline throughput | Messages/s through producers, Kafka, consumers | `kafka-producer-perf-test.sh`, custom producers |
| Failure under load | Resilience with chaos during load | Load tool + Chaos Mesh/Toxiproxy |

```javascript
// k6: checkout spike test with idempotency keys
import http from 'k6/http';
import { check } from 'k6';
import { uuidv4 } from 'https://jslib.k6.io/k6-utils/1.4.0/index.js';

export const options = {
  scenarios: {
    flash_sale: { executor: 'ramping-arrival-rate', startRate: 50, timeUnit: '1s',
                  preAllocatedVUs: 200, stages: [{ target: 1000, duration: '1m' }, { target: 1000, duration: '3m' }] },
  },
  thresholds: { http_req_failed: ['rate<0.01'], http_req_duration: ['p(99)<800'] },
};

export default function () {
  const res = http.post('https://staging.shopsphere.example/api/orders',
    JSON.stringify({ items: [{ sku: 'MUG-1', quantity: 1 }] }),
    { headers: { 'Content-Type': 'application/json', 'Idempotency-Key': uuidv4() } });
  check(res, { 'accepted': (r) => r.status === 202 || r.status === 409 });
}
```

| Measure during tests | Why |
| --- | --- |
| End-to-end latency (request → order confirmed) | Async pipeline included |
| Consumer lag growth and recovery | Can consumers keep up? |
| DB connections, lock waits, deadlocks | Contention on hot rows (stock) |
| Outbox backlog | Relay throughput |
| Correctness after the test | No oversold stock, no double charges, all sagas terminal |

**Always verify correctness after a performance test**: run reconciliation and invariant checks. A fast system that oversells is broken.

### Key takeaways

- Load, stress, soak and spike tests reveal capacity and bottlenecks.
- Include async pipelines and consumer lag in measurements.
- Verify data correctness after every performance test.

---

## Part 16 exercises

1. Write unit tests for the checkout saga covering happy path, failures, timeouts and duplicates.
2. Build a Testcontainers integration suite with PostgreSQL, Kafka, Redis and Toxiproxy; test payment timeouts with safe retries.
3. Run a Chaos Mesh experiment killing a payment pod under load; record steady-state metrics.
4. Run a k6 flash-sale test and then verify no stock was oversold and every saga ended in a terminal state.

---

# Appendix A: Pattern Selection Guide

| Problem | Pattern(s) | Part |
| --- | --- | --- |
| Change data in several services atomically | Saga (+ outbox, idempotency) | 4, 6, 7 |
| Save state and publish an event reliably | Transactional outbox / CDC | 6 |
| Duplicate messages or requests | Idempotency keys, idempotent consumer, unique constraints | 7 |
| Query data across services | API composition, CQRS read model, materialized view | 2, 9 |
| Full audit history, temporal queries | Event sourcing | 10 |
| Two instances update the same data | Atomic updates, optimistic/pessimistic locking, fencing | 11 |
| Scheduled job must run once | ShedLock / leader election | 11, 15 |
| Scale reads | Read replicas, caching, CQRS | 12, 13, 9 |
| Stale caches | TTL + post-commit eviction + event invalidation + versioning | 13 |
| Downstream unavailable | Timeouts, retries, circuit breaker, store-and-forward, degradation | 14 |
| Messages that always fail | DLT, poison message handling, replay | 14 |
| Copies drift from source | Reconciliation, re-emit, rebuild | 5, 14, 16 |
| Migrate away from a monolith | Strangler fig + anti-corruption layer + CDC | 15 |

---

# Appendix B: Common Mistakes and Fixes

| Mistake | Symptom | Fix |
| --- | --- | --- |
| Publishing to Kafka inside `@Transactional` | Phantom or lost events | Transactional outbox |
| Remote calls inside DB transactions | Pool exhaustion, inconsistent rollback | Local transaction + events/saga |
| Non-idempotent consumers | Double charges, double emails | Processed-message table, unique constraints |
| Relying on `@Transactional` across services | Partial updates | Sagas with compensations |
| No timeouts | Hanging threads, cascading failures | Connect/read/overall timeouts |
| Retries without idempotency keys | Duplicate side effects | Idempotency keys |
| Retries at every layer | Retry storms | Retry at one layer with budgets |
| Read-modify-write for stock | Overselling | Atomic conditional update + CHECK constraint |
| JVM locks in scaled services | Concurrent execution | DB/Redis locks, single writer |
| Redis lock without token check or fencing | Two holders | Token-checked release, fencing tokens |
| Cache evicted before commit | Stale data cached | After-commit eviction |
| Same TTL for all keys | Cache avalanche | TTL jitter |
| Ordering assumed across topics | Inconsistent projections | Versions, state machines, parking |
| `@RetryableTopic` for ordered events | Out-of-order processing | Blocking retries for ordered streams |
| Raw table CDC consumed by other services | Schema coupling | Outbox CDC with public events |
| No DLT alerting | Silent data loss | Alerts + replay tooling |
| No reconciliation | Undetected drift | Scheduled reconcilers for money/stock |
| Event schema changed incompatibly | Consumer crashes | Schema registry + compatibility rules |
| Event-sourcing everything | Complexity explosion | Use ES only where it pays off |
| Ignoring replication lag | Users see old data | Read-your-writes routing, lag monitoring |

---

# Appendix C: Glossary

| Term | Definition |
| --- | --- |
| ACID | Atomicity, Consistency, Isolation, Durability |
| BASE | Basically Available, Soft state, Eventually consistent |
| CAP | Consistency, Availability, Partition tolerance trade-off |
| PACELC | CAP plus latency vs consistency in normal operation |
| Saga | Sequence of local transactions with compensations |
| Compensation | Business operation semantically undoing an earlier step |
| Pivot transaction | Saga step after which the saga must complete forward |
| Outbox | Table storing events written in the same transaction as state |
| CDC | Change Data Capture from database logs |
| Idempotency | Repeating an operation has the same effect as once |
| At-least-once | Messages never lost, may duplicate |
| CQRS | Separate command and query models |
| Event sourcing | State stored as an append-only event sequence |
| Projection | Read model built from events |
| Upcasting | Converting old event versions to the current shape |
| Fencing token | Monotonic number that lets resources reject stale lock holders |
| Lease | Time-bounded lock |
| Replication lag | Delay between primary and replica/copy |
| Cache stampede | Many concurrent misses for one expired key |
| Cache penetration | Repeated misses for keys that don't exist |
| Cache avalanche | Mass expiry or cache outage flooding the DB |
| DLT/DLQ | Dead-letter topic/queue for unprocessable messages |
| Reconciliation | Comparing copies with the source of truth and repairing |
| Strangler fig | Incremental replacement of a legacy system |
| Anti-corruption layer | Translation layer protecting a domain model |
| BFF | Backend for Frontend |
| Bulkhead | Resource isolation to contain failures |
| Sidecar | Helper container alongside the app in a pod |

---

# Appendix D: Capstone Project

Build ShopSphere's checkout as a distributed system that **stays correct under failure**:

1. **Services:** order (orchestrator), inventory, payment (with a WireMock payment provider), shipping, order-history (CQRS read model), notification.
2. **Data:** database per service (PostgreSQL schemas), Flyway migrations with expand/contract.
3. **Messaging:** Kafka 4.x with command, reply and event topics keyed by order ID.
4. **Consistency:** orchestrated saga with timeouts and compensations; transactional outbox (polling first, then Debezium).
5. **Idempotency:** `Idempotency-Key` on `POST /orders` and payments; processed-message table in every consumer; unique constraints.
6. **Concurrency:** atomic conditional stock reservation with CHECK constraint; ShedLock for scheduled jobs.
7. **Caching:** catalog cache-aside with post-commit invalidation, TTL jitter, negative caching and pub/sub L1 invalidation.
8. **Failure handling:** timeouts, retries with jitter, circuit breakers, DLTs with replay endpoint, reconciliation for payments and reservations.
9. **Observability:** OpenTelemetry tracing through Kafka, correlation IDs, dashboards for lag, outbox backlog, DLTs and saga states.
10. **Testing:** saga unit tests, Testcontainers integration tests with Toxiproxy, a chaos experiment and a k6 flash-sale test followed by invariant checks.

**Success criteria:** after a load test with injected failures (payment latency, a killed inventory pod, a Kafka broker restart), there is no oversold stock, no double charge, no order stuck in a non-terminal state, and every reconciliation check returns zero mismatches.

---

## Sources

- Martin Kleppmann, *Designing Data-Intensive Applications* (O'Reilly)
- Chris Richardson, *Microservices Patterns* (Manning) and microservices.io pattern catalog
- Hector Garcia-Molina and Kenneth Salem, "Sagas" (ACM SIGMOD, 1987)
- Daniel Abadi, "Consistency Tradeoffs in Modern Distributed Database System Design" (IEEE Computer, 2012) - PACELC
- Seth Gilbert and Nancy Lynch, "Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services" (2002)
- Martin Kleppmann, "How to do distributed locking" (2016) and the Redis documentation on distributed locks
- Debezium documentation and outbox event router: debezium.io
- Apache Kafka documentation (4.2, KIP-932 share groups): kafka.apache.org
- Spring Framework 7 reference (transactions, resilience features), Spring Boot 4 and Spring for Apache Kafka reference documentation: docs.spring.io
- Redisson documentation: redisson.pro
- Testcontainers documentation: testcontainers.com
- Principles of Chaos Engineering: principlesofchaos.org
- IETF draft "The Idempotency-Key HTTP Header Field"; CloudEvents specification (cloudevents.io); AsyncAPI (asyncapi.com)

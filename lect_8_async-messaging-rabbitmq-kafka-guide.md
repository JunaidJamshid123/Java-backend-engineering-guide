# Asynchronous Communication in Spring Boot Microservices: RabbitMQ, Kafka and Messaging Patterns

*A senior architect's learning guide, using the ShopSphere e-commerce microservices as the running example. Checked against Spring Boot 4.1, Spring AMQP 4.x, Spring for Apache Kafka 4.x, RabbitMQ 4.4 and Apache Kafka 4.2 as of December 2026.*

---

## How to use this guide

This guide continues ShopSphere from the earlier guides: six Spring Boot services (User, Product, Inventory, Order, Payment, Notification), Config Server, Eureka, the API gateway, the observability stack, and the fault-tolerance patterns. Until now, services talked mostly over synchronous HTTP. Here you move the right interactions to asynchronous messaging, with RabbitMQ and Apache Kafka.

| Part | Topic | Focus |
| --- | --- | --- |
| 1 | Asynchronous communication | Broker-independent concepts: events, delivery guarantees, acknowledgments, retries, ordering, consistency |
| 2 | RabbitMQ with Spring Boot | Exchanges, queues, Spring AMQP, reliability, delays, concurrency, monitoring |
| 3 | Apache Kafka with Spring Boot | Topics, partitions, consumer groups, Spring Kafka, serialization, retries, transactions, Streams |
| 4 | Advanced messaging patterns | Outbox, sagas, event sourcing, exactly-once, deduplication, versioning |
| 5 | Practical implementation in ShopSphere | Every event flow implemented end to end, with tests |

Every section follows the same shape: learning objectives, concepts and internals, ShopSphere code and configuration, common mistakes, exercises and key takeaways. Diagrams are Mermaid and render on GitHub, GitLab, IntelliJ, VS Code and most Markdown viewers.

### What you will build

```mermaid
flowchart LR
    subgraph services["ShopSphere services"]
        U[User Service]
        O[Order Service]
        I[Inventory Service]
        P[Payment Service]
        N[Notification Service]
    end

    subgraph kafka["Apache Kafka: domain event streams"]
        T1[(shopsphere.user.events)]
        T2[(shopsphere.order.events)]
        T3[(shopsphere.inventory.events)]
        T4[(shopsphere.payment.events)]
    end

    subgraph rabbit["RabbitMQ: work and commands"]
        X1((notifications<br/>exchange))
        Q1[notifications.email]
        Q2[notifications.sms]
        DLQ[notifications.dlq]
    end

    U -->|UserRegistered| T1
    O -->|OrderCreated, OrderConfirmed| T2
    I -->|StockReserved, StockReservationFailed| T3
    P -->|PaymentCompleted, PaymentFailed| T4

    T2 --> I
    T3 --> P
    T3 --> O
    T4 --> O
    T4 --> I

    T1 --> N
    T2 --> N
    N -->|SendEmail, SendSms commands| X1
    X1 --> Q1
    X1 --> Q2
    Q1 -.failed.-> DLQ
```

ShopSphere uses both brokers, each where it fits best:

- **Kafka** carries **domain events** (`OrderCreated`, `PaymentCompleted`): a durable, replayable log that several services read independently.
- **RabbitMQ** carries **work**: individual email and SMS jobs that one worker should process, with flexible routing, per-message retries and dead lettering.

Many real systems pick only one. The guide explains when each is the right choice (sections 1.4, 2.1 and 3.1), so you can make that decision for your own systems.

### Versions used

| Component | Version | Notes |
| --- | --- | --- |
| Java | 21 | |
| Spring Boot | 4.1.x | Boot 3.x differences called out inline |
| Spring AMQP | 4.x | Jackson 3 converters; Jackson 2 classes deprecated |
| Spring for Apache Kafka | 4.x | Jackson 3 serializers; Kafka 4 clients; Spring Retry dependency removed |
| RabbitMQ | 4.4 | Quorum queues with native delayed retries (4.3) and delayed messages (4.4) |
| Apache Kafka | 4.2 | KRaft only (no ZooKeeper); share groups ("Queues for Kafka") production-ready |
| Confluent Schema Registry | 8.x | Avro schemas |

### Spring Boot 4 changes that affect messaging

| Topic | Spring Boot 4 / Spring 7 generation | Spring Boot 3 generation |
| --- | --- | --- |
| RabbitMQ starter | `spring-boot-starter-amqp` | Same |
| Kafka dependency | `spring-boot-starter-kafka` | `org.springframework.kafka:spring-kafka` |
| RabbitMQ JSON converter | `JacksonJsonMessageConverter` (Jackson 3) | `Jackson2JsonMessageConverter` |
| Kafka JSON serializer | `JacksonJsonSerializer` / `JacksonJsonDeserializer` | `JsonSerializer` / `JsonDeserializer` |
| Kafka retry backoff annotations | Spring Kafka's own types (no Spring Retry) | Spring Retry's `@Backoff` |
| Kafka cluster | KRaft only | ZooKeeper or KRaft |
| RabbitMQ delays | Quorum queue delayed retries and `x-opt-delivery-time` | Delayed-message plugin or TTL + DLX |

### Roadmap

| Part | Sections | You will be able to |
| --- | --- | --- |
| 1 | 1.1 to 1.14 | Reason about any asynchronous system: guarantees, failures, ordering, consistency |
| 2 | 2.1 to 2.20 | Build, configure, secure, tune and monitor RabbitMQ messaging in Spring Boot |
| 3 | 3.1 to 3.25 | Build, configure, tune and monitor Kafka producers, consumers and streams in Spring Boot |
| 4 | 4.1 to 4.15 | Apply outbox, saga, event sourcing, exactly-once and versioning patterns correctly |
| 5 | 5.1 to 5.12 | Implement and test ShopSphere's asynchronous flows end to end |

---

# Part 1: Asynchronous Communication in Spring Boot Microservices

## 1.1 Introduction to Asynchronous Communication

**Learning objectives**

- Define asynchronous communication and the role of a message broker.
- Explain the problems in ShopSphere that asynchronous messaging solves.
- Describe the costs it introduces.

### What asynchronous means

In **synchronous** communication, the caller sends a request and waits for the answer before continuing. In **asynchronous** communication, the sender hands a message to an intermediary and continues; the receiver processes it later, at its own pace.

```mermaid
sequenceDiagram
    participant O as Order Service
    participant B as Message broker
    participant N as Notification Service
    O->>B: publish OrderConfirmed
    B-->>O: stored (ack)
    Note over O: continues immediately:<br/>returns 201 to the customer
    Note over N: may be busy, restarting or down
    B->>N: deliver OrderConfirmed (seconds or minutes later)
    N->>N: send confirmation email
    N-->>B: ack (processed)
```

The intermediary is a **message broker** (RabbitMQ, Kafka, Amazon SQS, Azure Service Bus, Google Pub/Sub). It stores messages durably, routes them to the right consumers, and tracks which ones have been processed.

### Why ShopSphere needs it

| Problem with synchronous HTTP | Example | Asynchronous answer |
| --- | --- | --- |
| **Temporal coupling**: both sides must be up at the same moment | Notification is restarting; order confirmation fails | Message waits in the broker until Notification returns |
| **Latency adds up** | Checkout waits for the email to be sent | Checkout returns after publishing; email happens in the background |
| **Fan-out coupling**: the caller must know every interested party | Order must call Notification, Analytics, Loyalty, Fraud... | Order publishes one `OrderConfirmed`; each interested service subscribes |
| **Load spikes** hit downstream services directly | Black Friday floods the email provider | Messages queue up and are processed at a sustainable rate |
| **Retries block users** | A failing call is retried while the customer waits | The broker redelivers later; no user waits |
| **Lost work on crashes** | Order calls Notification, then crashes before it answers | The message stays in the broker until processed |

### What it costs

Asynchronous messaging is not free. It trades one set of problems for another:

| New concern | What it means | Covered in |
| --- | --- | --- |
| Eventual consistency | Other services see changes after a delay | 1.13, 4.15 |
| Duplicates | Messages can be delivered more than once | 1.8, 4.9, 4.12 |
| Ordering | Messages may be processed out of order | 1.12 |
| Error handling | No caller to return an error to | 1.10, 1.11 |
| Debugging | A flow spans producers, a broker and consumers | 2.20, 3.25, 5.12 |
| New infrastructure | A broker to run, secure, monitor and upgrade | Parts 2 and 3 |
| Contracts | Message formats must evolve without breaking consumers | 1.7, 4.13 |

### Common mistakes

- Making everything asynchronous, including interactions where the user needs an immediate answer.
- Treating the broker as a reliable black box without designing for duplicates and failures.
- Adding messaging without observability, then being unable to say where a message went.

### Exercises

1. List every interaction in ShopSphere and mark whether the user is waiting for its result.
2. For Order → Notification, describe what happens today (synchronous) when Notification is down, and what would happen with a broker.

### Key takeaways

- Asynchronous communication decouples sender and receiver in time, through a broker.
- It removes temporal coupling, absorbs load spikes and enables fan-out.
- It introduces eventual consistency, duplicates, ordering and debugging challenges you must design for.

---

## 1.2 Synchronous vs Asynchronous Communication

**Learning objectives**

- Compare synchronous and asynchronous styles across several dimensions.
- Choose the right style for each interaction.
- Recognize hybrid patterns such as asynchronous request-reply.

### Comparison

| Dimension | Synchronous (HTTP, gRPC) | Asynchronous (messaging) |
| --- | --- | --- |
| Coupling in time | Both must be available | Only the broker must be available |
| Response | Immediate answer to the caller | No direct answer; maybe a reply message later |
| Latency for the caller | Sum of downstream calls | Time to publish |
| Failure visibility | Exceptions and status codes, immediately | Queue depth, lag, dead letters, later |
| Consistency | Immediate (within the call) | Eventual |
| Load handling | Downstream must keep up in real time | Broker buffers bursts |
| Fan-out | Caller calls each recipient | Publish once; many subscribe |
| Discoverability | Clear call graph | Flows hidden in topic subscriptions |
| Testing | Request/response tests | Requires broker, async assertions |
| Typical use | Queries, commands needing an answer now | Notifications, background work, integration events |

### Choosing per interaction

```mermaid
flowchart TD
    A[New interaction] --> B{Does the user wait<br/>for the result?}
    B -->|Yes| C{Must it complete<br/>in this request?}
    C -->|Yes| SYNC[Synchronous call<br/>with timeouts, breaker, retries]
    C -->|"No: show 'processing'"| ASYNCRR[Async request-reply<br/>or command + status polling]
    B -->|No| D{How many services<br/>care about it?}
    D -->|One worker| QUEUE[Message queue<br/>point-to-point]
    D -->|Several, independently| PUBSUB[Publish-subscribe<br/>event]
```

| ShopSphere interaction | Style | Reason |
| --- | --- | --- |
| Get product details for a page | Synchronous | User waits for the data |
| Reserve stock at checkout | Synchronous (or saga, Part 4) | Customer needs to know now |
| Charge payment | Synchronous request, asynchronous confirmation | PayFast confirms some payments later via webhook |
| Send order confirmation email | **Asynchronous queue** | Nobody waits for it |
| Order confirmed → loyalty points, analytics, email | **Publish-subscribe** | Several independent consumers |
| Generate monthly sales report | **Asynchronous queue** | Long-running job |
| User registered → welcome email, CRM sync | **Publish-subscribe** | Several independent consumers |

### Asynchronous request-reply

Sometimes the caller does need an answer, but not immediately. Two common shapes:

1. **Reply queue.** The requester sends a message with `replyTo` and `correlationId`; the responder publishes the result to the reply queue. Spring AMQP supports this directly (`RabbitTemplate.convertSendAndReceive`), and Spring Kafka has `ReplyingKafkaTemplate`. Use sparingly: it reintroduces waiting.
2. **Accepted + status.** The API returns `202 Accepted` with a status URL. Background processing updates the status; the client polls or receives a push notification. Best for long-running operations like report generation.

### Common mistakes

- Using messaging for queries ("ask Inventory for stock via a queue") where a synchronous call is simpler and clearer.
- Building synchronous request-reply on top of a broker for everything, getting the drawbacks of both.
- Replacing all HTTP calls at once instead of moving interactions one by one.

### Exercises

1. Classify the ten most frequent interactions in ShopSphere using the decision tree.
2. Redesign report generation as `202 Accepted` with a status resource and a queue.

### Key takeaways

- Use synchronous calls when the user needs the answer now; asynchronous messaging when nobody waits.
- Choose a queue for one worker, publish-subscribe for several independent consumers.
- Asynchronous request-reply exists, but use it only when the delay is acceptable.

---

## 1.3 Event-Driven Architecture

**Learning objectives**

- Define events, commands and queries, and distinguish them.
- Describe the building blocks of an event-driven architecture.
- Design an event: name, envelope and content.

### Events, commands and queries

| | Event | Command | Query |
| --- | --- | --- | --- |
| Meaning | Something **happened** | Please **do** something | Tell me something |
| Tense | Past: `OrderCreated` | Imperative: `SendEmail`, `ReserveStock` | Question: `GetOrder` |
| Sender knows the receiver? | No | Yes, a specific handler | Yes |
| Receivers | Zero, one or many | Exactly one | Exactly one |
| Can be rejected? | No: it is a fact | Yes | Not applicable |
| Typical transport | Pub/sub topic (Kafka) | Queue (RabbitMQ) or topic with one consumer | Synchronous HTTP |

An event-driven architecture (EDA) is one where services communicate mainly by **publishing events** about changes in their own domain and **reacting** to events from others. The publisher does not know or care who listens.

```mermaid
flowchart LR
    O[Order Service<br/>event producer] -->|OrderConfirmed| BUS[(Event broker)]
    BUS --> N[Notification<br/>sends email]
    BUS --> L[Loyalty<br/>adds points]
    BUS --> A[Analytics<br/>updates dashboards]
    BUS --> F[Fraud<br/>scores the order]
    style O fill:#eef
```

Adding Fraud scoring requires **no change** to Order Service. That is the central benefit: producers and consumers evolve independently.

### Building blocks

| Block | Role | ShopSphere |
| --- | --- | --- |
| **Event producer** | Detects a state change and publishes an event | Order Service publishes `OrderCreated` |
| **Event broker / channel** | Stores and delivers events | Kafka topic `shopsphere.order.events` |
| **Event consumer** | Subscribes and reacts | Inventory reserves stock |
| **Event schema** | The contract: names, fields, types | `OrderCreated v1` (Avro or JSON Schema) |
| **Event store** (optional) | Keeps the full history | Kafka log with long retention, or an event-sourced store |

### Designing an event

**Names** are past tense, in the language of the business: `OrderCreated`, `PaymentFailed`, `StockReserved`. Avoid technical names (`OrderTableUpdated`) and commands disguised as events (`SendEmailEvent`).

**Envelope.** Every ShopSphere event shares the same metadata, so tooling, tracing and deduplication work uniformly:

```json
{
  "eventId": "8f14e45f-ceea-467a-9575-1b2a3c4d5e6f",
  "eventType": "OrderCreated",
  "eventVersion": 1,
  "occurredAt": "2026-12-08T10:15:42.317Z",
  "source": "order-service",
  "aggregateType": "Order",
  "aggregateId": "9182",
  "correlationId": "7f3a2c1e-5b6d-4e8f-9a0b-1c2d3e4f5a6b",
  "causationId": null,
  "payload": {
    "orderId": 9182,
    "userId": 42,
    "items": [ { "sku": "KB-100", "quantity": 2, "unitPrice": 89.99 } ],
    "total": 179.98,
    "currency": "EUR"
  }
}
```

| Field | Purpose |
| --- | --- |
| `eventId` | Unique ID; consumers deduplicate on it |
| `eventType`, `eventVersion` | What it is, and which schema version |
| `occurredAt` | When it happened (not when it was sent) |
| `source` | Producing service |
| `aggregateType`, `aggregateId` | The entity it concerns; also the partition key for ordering |
| `correlationId` | Ties together every message and request in one business flow |
| `causationId` | The `eventId` of the message that caused this one |

```java
package com.shopsphere.common.events;

public record EventEnvelope<T>(
        UUID eventId,
        String eventType,
        int eventVersion,
        Instant occurredAt,
        String source,
        String aggregateType,
        String aggregateId,
        String correlationId,
        String causationId,
        T payload) {

    public static <T> EventEnvelope<T> of(String type, int version, String source,
                                          String aggregateType, Object aggregateId,
                                          String correlationId, String causationId, T payload) {
        return new EventEnvelope<>(UUID.randomUUID(), type, version, Instant.now(), source,
                aggregateType, String.valueOf(aggregateId), correlationId, causationId, payload);
    }
}
```

**Content.** How much data to include is a real design choice: a thin "something changed, here is the ID" notification, or the full new state. Sections 4.2 and 4.3 compare the two patterns.

### Common mistakes

- Commands named as events (`SendWelcomeEmailEvent`), creating hidden coupling.
- Events that leak internal database structure, so consumers break when tables change.
- No envelope: every team invents its own metadata, and deduplication and tracing become impossible.

### Exercises

1. Write the envelope and payload for `UserRegistered`, `StockReserved` and `PaymentFailed`.
2. Classify each of these as event, command or query: "reserve 2 units of KB-100", "order 9182 was paid", "what is the stock of KB-100?".

### Key takeaways

- Events state facts in the past tense; commands ask one handler to act; queries ask for data.
- In EDA, producers publish facts and consumers react, so both sides evolve independently.
- A shared envelope with IDs, types, versions and correlation makes events manageable at scale.

---

## 1.4 Message Brokers and Messaging Patterns

**Learning objectives**

- Explain what a broker does and the two main broker designs.
- Compare RabbitMQ, Kafka and managed alternatives.
- Know the core messaging patterns.

### What a broker does

| Responsibility | Description |
| --- | --- |
| Accept | Receive messages from producers and confirm receipt |
| Store | Keep messages durably until delivered (and, for logs, beyond) |
| Route | Decide which consumers receive each message |
| Deliver | Push or let consumers pull messages |
| Track | Know which messages each consumer has processed |
| Protect | Authenticate, authorize, apply quotas and limits |

### Two broker designs

```mermaid
flowchart TB
    subgraph queue["Queue broker (RabbitMQ)"]
        P1[Producer] --> EX((Exchange)) --> Q[(Queue)]
        Q -->|"deliver, then delete<br/>after ack"| C1[Consumer]
    end
    subgraph log["Log broker (Kafka)"]
        P2[Producer] --> T[("Partitioned log<br/>0 1 2 3 4 5 6 ...")]
        T -->|"read from offset 4"| G1[Consumer group A]
        T -->|"read from offset 1"| G2[Consumer group B]
    end
```

| | Queue broker (RabbitMQ) | Log broker (Kafka) |
| --- | --- | --- |
| Storage | Messages removed once acknowledged | Messages kept for a retention period, whether read or not |
| Consumer position | Broker tracks per-message state | Each consumer group tracks an offset |
| Replay | Not after consumption | Yes: reset the offset |
| Routing | Rich: exchanges, routing keys, headers | Simple: topic and partition |
| Ordering | Per queue, with caveats on redelivery and concurrency | Per partition, strong |
| Per-message features | TTL, priority, delayed retry, individual ack | Offsets per partition; per-record ack via share groups (Kafka 4.2+) |
| Throughput | High | Very high, with batching |
| Best for | Work queues, commands, complex routing, per-message retries | Event streams, many independent consumers, replay, stream processing |

### Choosing a broker

| Need | RabbitMQ | Kafka | Managed queue (SQS, Service Bus) |
| --- | --- | --- | --- |
| Background jobs, one worker per message | ✓ Excellent | Possible (share groups or partitions) | ✓ |
| Many consumers each reading every event | ✓ (one queue per consumer) | ✓ Excellent | Needs a topic service (SNS, topics) |
| Replay history to rebuild a service | ✗ | ✓ | ✗ |
| Complex routing by type, region, priority | ✓ Excellent | ✗ (design topics instead) | Limited |
| Per-message delay and retry | ✓ (quorum queue delays) | Via retry topics | ✓ |
| Very high throughput event streams | Good | ✓ Excellent | Varies |
| Stream processing (joins, aggregations) | ✗ | ✓ Kafka Streams | ✗ |
| Operational simplicity | Simpler | More moving parts | ✓ No servers |

### Core messaging patterns

| Pattern | Description | Section |
| --- | --- | --- |
| Point-to-point (queue) | Each message goes to one consumer | 1.6 |
| Publish-subscribe | Each message goes to every subscriber | 1.6, 4.1 |
| Competing consumers | Several instances share a queue to scale processing | 1.5 |
| Request-reply | Correlated request and reply messages | 1.2 |
| Routing / content-based routing | Send to different destinations by key or content | 2.5, 2.6 |
| Dead letter channel | Park messages that cannot be processed | 1.11 |
| Message filter, splitter, aggregator | Enterprise Integration Patterns for transformation | Spring Integration |
| Transactional outbox | Publish reliably with a database change | 4.4 |
| Saga | Multi-service workflows with compensation | 4.5 to 4.7 |

The classic reference is *Enterprise Integration Patterns* (Hohpe and Woolf, 2003); its vocabulary is still used by every broker and by Spring Integration.

### Key takeaways

- A broker accepts, stores, routes, delivers and tracks messages.
- Queue brokers delete processed messages and route richly; log brokers retain and replay.
- Use RabbitMQ for work and routing, Kafka for event streams and replay; many systems use both.

---

## 1.5 Producer and Consumer Architecture

**Learning objectives**

- Describe the responsibilities and internals of producers and consumers.
- Explain push and pull delivery, competing consumers and backpressure.
- Structure messaging code inside a Spring Boot service.

### The producer

```mermaid
flowchart LR
    BL[Business logic] --> PUB[Event publisher<br/>domain → message]
    PUB --> SER[Serializer<br/>object → bytes]
    SER --> CLI[Broker client<br/>connections, batching, retries]
    CLI --> BRK[(Broker)]
    BRK -->|confirm / ack| CLI
```

A producer must:

1. Build the message (envelope, headers, key) from a domain change.
2. Serialize it into bytes.
3. Send it, and **know whether the broker accepted it** (publisher confirms in RabbitMQ, `acks` in Kafka).
4. Handle send failures: retry, or keep the message somewhere safe (outbox, section 4.4).

### The consumer

```mermaid
flowchart LR
    BRK[(Broker)] -->|push or pull| CLI[Broker client]
    CLI --> CONT[Listener container<br/>threads, concurrency, acks, errors]
    CONT --> DES[Deserializer<br/>bytes → object]
    DES --> H[Handler<br/>@RabbitListener / @KafkaListener]
    H --> BL[Business logic]
    H -->|success| ACK[ack / commit offset]
    H -->|failure| ERR[retry / DLQ]
```

A consumer must:

1. Receive messages (pushed by RabbitMQ, pulled by Kafka).
2. Deserialize, handling bad payloads without crashing.
3. Process them, **idempotently**.
4. Acknowledge only after processing succeeded.
5. Handle failures: retry, or route to a dead letter queue.

In Spring, a **listener container** does steps 1, 2, 4 and 5; you write step 3.

### Push vs pull

| | Push (RabbitMQ) | Pull (Kafka) |
| --- | --- | --- |
| Who drives | Broker sends messages to consumers | Consumer polls the broker |
| Flow control | Prefetch limit: at most N unacknowledged messages per consumer | Consumer controls batch size and pace |
| Latency | Very low | Low; depends on poll settings |
| Slow consumer | Broker stops sending at the prefetch limit | Consumer simply reads slower; lag grows |

### Competing consumers

Several instances of the same service read from the same queue (RabbitMQ) or the same consumer group (Kafka). Each message is processed by one of them, so you scale by adding instances.

```mermaid
flowchart LR
    P[Order Service] --> Q[(notifications.email)]
    Q --> C1[notification-service #1]
    Q --> C2[notification-service #2]
    Q --> C3[notification-service #3]
```

Competing consumers trade ordering for throughput: messages are processed in parallel, so their completion order is not guaranteed (section 1.12).

### Backpressure

When consumers are slower than producers, messages accumulate. That is the broker doing its job, up to a point:

| Signal | RabbitMQ | Kafka |
| --- | --- | --- |
| Backlog | Queue depth (`messages_ready`) | Consumer lag (latest offset minus committed offset) |
| Limits | Queue length limits, memory and disk alarms that block publishers | Retention: old messages deleted even if unread |
| Response | Scale consumers, limit prefetch, shed or reject at publish | Scale consumers up to the partition count, tune batching |

Monitor backlog continuously (sections 2.20, 3.25); a growing backlog is the asynchronous equivalent of rising latency.

### Structuring messaging code

```text
com.shopsphere.order
├── domain/                     business logic; knows nothing about brokers
├── messaging/
│   ├── outbound/
│   │   ├── OrderEventPublisher.java     domain events → messages
│   │   └── events/OrderCreated.java      message payload classes (this service's copy)
│   ├── inbound/
│   │   ├── PaymentEventsListener.java    @KafkaListener → domain calls
│   │   └── events/PaymentCompleted.java
│   └── config/
│       └── KafkaConfig.java              topics, serializers, error handlers
```

As with HTTP clients (microservices guide, section 6.4), keep broker code at the edges. Listeners translate messages into domain calls; publishers translate domain changes into messages. The domain stays testable without a broker.

### Common mistakes

- Acknowledging before processing, losing messages on crashes.
- Business logic inside listener methods, untestable without a broker.
- Unbounded prefetch, so one consumer hoards thousands of messages while others sit idle.
- Ignoring publish confirmation, so failed sends go unnoticed.

### Exercises

1. Draw the producer and consumer pipeline for `OrderConfirmed` → email, naming each Spring component.
2. Run three Notification instances against one queue and watch the distribution of messages.

### Key takeaways

- Producers build, serialize, send and confirm; consumers receive, deserialize, process, acknowledge and handle failures.
- RabbitMQ pushes with prefetch limits; Kafka consumers pull.
- Competing consumers scale processing; backlog is the signal to watch.

---

## 1.6 Message Queues vs Pub/Sub

**Learning objectives**

- Distinguish point-to-point queues from publish-subscribe.
- Implement each in RabbitMQ and Kafka.
- Combine them: pub/sub between services, competing consumers within a service.

### Point-to-point

Each message is consumed by **exactly one** consumer, even if several are listening. Used for work: "send this email", "generate this report".

### Publish-subscribe

Each message is delivered to **every subscriber**. Used for events: "order confirmed" goes to Notification, Loyalty and Analytics.

```mermaid
flowchart TB
    subgraph p2p["Point-to-point"]
        PA[Producer] --> QA[(Queue)]
        QA -->|msg 1| W1[Worker 1]
        QA -->|msg 2| W2[Worker 2]
    end
    subgraph ps["Publish-subscribe"]
        PB[Producer] --> TB((Topic / exchange))
        TB -->|every msg| S1[Notification]
        TB -->|every msg| S2[Loyalty]
        TB -->|every msg| S3[Analytics]
    end
```

### Combining both: the common case

In microservices, you nearly always want **publish-subscribe between services** and **competing consumers within a service**: every service gets every event once, and within a service the instances share the work.

| | RabbitMQ | Kafka |
| --- | --- | --- |
| Pub/sub between services | One queue **per subscribing service**, each bound to the same exchange | One **consumer group per service**, each reading the same topic |
| Competing consumers within a service | Several instances consume from that service's queue | Several instances in the same group share the topic's partitions |

```mermaid
flowchart LR
    O[Order Service] --> X((order.events<br/>topic exchange))
    X --> QN[(notification.order-events)]
    X --> QL[(loyalty.order-events)]
    QN --> N1[notification #1]
    QN --> N2[notification #2]
    QL --> L1[loyalty #1]
```

```mermaid
flowchart LR
    O2[Order Service] --> T[(shopsphere.order.events<br/>3 partitions)]
    T -->|"group: notification-service"| NG[notification #1: P0, P1<br/>notification #2: P2]
    T -->|"group: loyalty-service"| LG[loyalty #1: P0, P1, P2]
```

### Comparison

| | Queue | Pub/sub |
| --- | --- | --- |
| Receivers per message | One | All subscribers |
| Producer knows consumers? | Usually yes (sends work to a known queue) | No |
| Adding a consumer | Shares the existing work | Gets its own copy of every message |
| Message lifetime | Until processed | Until all subscribers process it (RabbitMQ) or retention ends (Kafka) |
| Typical content | Commands, jobs | Events |

### Key takeaways

- Queues give each message to one consumer; pub/sub gives it to every subscriber.
- Between services use pub/sub; within a service use competing consumers.
- RabbitMQ: a queue per subscribing service. Kafka: a consumer group per service.

---

## 1.7 Message Serialization and Deserialization

**Learning objectives**

- Compare serialization formats for messages.
- Design payloads that can evolve.
- Handle deserialization failures safely.

### Formats

| Format | Schema | Size | Human-readable | Evolution support | Typical use |
| --- | --- | --- | --- | --- | --- |
| **JSON** | Optional (JSON Schema) | Larger | Yes | By convention (tolerant readers) | Most Spring services, RabbitMQ, simple Kafka |
| **Avro** | Required, with a schema registry | Compact | No | Strong, enforced compatibility rules | Kafka event streams at scale |
| **Protobuf** | Required (`.proto`) | Compact | No | Strong (field numbers) | Polyglot systems, gRPC shops |
| **Java serialization** | Implicit | Large | No | Fragile | **Never** for messages: insecure and couples to classes |
| Plain string / bytes | None | Varies | Varies | None | Simple signals, pre-serialized data |

### Rules for evolvable payloads

Producers and consumers deploy independently, so for some time old and new versions coexist. Changes must be **compatible**:

| Change | Safe? | Notes |
| --- | --- | --- |
| Add an optional field | ✓ | Old consumers ignore it (tolerant reader) |
| Add a required field | ✗ for old producers | Give it a default |
| Remove a field consumers use | ✗ | Deprecate first; remove after all consumers stop reading it |
| Rename a field | ✗ | Add the new field, keep the old, then remove later |
| Change a type (`int` → `string`) | ✗ | Add a new field instead |
| Change meaning of a field | ✗ | Never; add a new field |

Configure consumers to ignore unknown fields (Spring's Jackson 3 default), and never deserialize into your **entity** classes; use dedicated message records (section 1.5).

### Type information

Consumers need to know which class to deserialize into. Options:

| Approach | How | Trade-off |
| --- | --- | --- |
| Type header with class name | Spring's default: `__TypeId__` = `com.shopsphere.order.events.OrderCreated` | Couples consumers to producer's package names |
| Logical type mapping | Header carries `orderCreated`; each side maps it to its own class | **Recommended**: no class coupling |
| One payload type per destination | Each queue or topic carries one type | Simple; less flexible |
| Envelope `eventType` field | Consumer reads the type, then the payload | Works across languages |

### Deserialization failures

A message that cannot be deserialized will never succeed on retry. It is a **poison message**. Without protection, a consumer can loop on it forever, or crash and block the partition.

- Kafka: wrap deserializers in `ErrorHandlingDeserializer`, so failures reach the error handler and the record goes to a dead letter topic (section 3.14).
- RabbitMQ: conversion errors are fatal by default and the message is rejected without requeue, so it is dead-lettered if a DLX is configured (section 2.19).

### Security

Deserializing arbitrary types from messages is a known attack vector. Never use Java serialization; restrict JSON type mapping to **trusted packages** or explicit logical mappings.

### Key takeaways

- Use JSON for simplicity, Avro or Protobuf with a registry for large-scale event streams; never Java serialization.
- Evolve payloads compatibly: add optional fields, never rename or retype.
- Map logical type names to classes, and treat deserialization failures as poison messages.

---

## 1.8 Message Delivery Guarantees

**Learning objectives**

- Define at-most-once, at-least-once and exactly-once delivery.
- Identify where messages can be lost or duplicated.
- Choose a guarantee per flow and know what it costs.

### Three guarantees

| Guarantee | Meaning | Lost messages | Duplicates | How |
| --- | --- | --- | --- | --- |
| **At-most-once** | Delivered zero or one time | Possible | Never | Acknowledge before processing; no retries |
| **At-least-once** | Delivered one or more times | Never (if configured right) | Possible | Acknowledge after processing; retry on failure |
| **Exactly-once** | Effect happens once | Never | Never (in effect) | At-least-once delivery + idempotent processing, or broker transactions in a closed system |

### Where loss and duplication happen

```mermaid
sequenceDiagram
    participant P as Producer
    participant B as Broker
    participant C as Consumer
    P->>B: send
    Note over P,B: LOSS: broker crashes before persisting;<br/>producer did not wait for confirm
    B--xP: confirm lost in network
    P->>B: send again (retry)
    Note over P,B: DUPLICATE: broker now has the message twice
    B->>C: deliver
    C->>C: process (email sent)
    Note over C: crash before ack
    B->>C: redeliver
    Note over C: DUPLICATE: email sent twice
```

| Stage | Loss risk | Duplication risk | Defense |
| --- | --- | --- | --- |
| Producer → broker | Not waiting for confirmation | Retrying after a lost confirmation | Confirms/acks; idempotent producer (Kafka) or deduplication |
| Inside the broker | Non-durable queues, unreplicated topics | | Durable/quorum queues; replication factor 3, `min.insync.replicas` 2 |
| Broker → consumer | Auto-ack before processing | Crash after processing, before ack | Ack after processing; idempotent consumers |
| Database + publish | Commit then crash before publish | Publish then rollback | Transactional outbox (4.4) |

### The practical answer

For business events, **design for at-least-once delivery with idempotent consumers**. That gives the *effect* of exactly-once across any broker and any database, which broker-level "exactly-once" cannot do on its own (section 4.10).

| ShopSphere flow | Guarantee | Why |
| --- | --- | --- |
| `OrderCreated`, `PaymentCompleted` | At-least-once + idempotency | Must never be lost; duplicates are handled |
| Order confirmation email | At-least-once + dedup by event ID | A rare duplicate email is acceptable; a missing one is not |
| Click-stream analytics | At-most-once acceptable | Losing a few page views is fine; throughput matters |
| Inventory counts within Kafka Streams | Exactly-once (Kafka transactions) | Closed Kafka-to-Kafka pipeline |

### Key takeaways

- At-most-once can lose; at-least-once can duplicate; exactly-once is an effect you build.
- Loss and duplication happen at publish, storage, delivery and the database boundary.
- Default to at-least-once delivery with idempotent consumers.

---

## 1.9 Message Acknowledgment

**Learning objectives**

- Explain acknowledgments on the producer and consumer side.
- Know what positive, negative and requeue acknowledgments do.
- Choose between automatic and manual acknowledgment.

### Two acknowledgments

```mermaid
sequenceDiagram
    participant P as Producer
    participant B as Broker
    participant C as Consumer
    P->>B: publish
    B-->>P: 1. publisher confirm / producer ack<br/>"I have it, durably"
    B->>C: deliver
    C->>C: process
    C-->>B: 2. consumer ack<br/>"I processed it, you may forget it"
```

| Acknowledgment | Who sends it | RabbitMQ | Kafka |
| --- | --- | --- | --- |
| Producer side | Broker → producer | Publisher confirms (`basic.ack` / `basic.nack`) | `acks=0/1/all` response |
| Consumer side | Consumer → broker | `basic.ack`, `basic.nack`, `basic.reject` per delivery | Offset commit per partition |

### Consumer acknowledgment outcomes

| Outcome | RabbitMQ | Kafka | Effect |
| --- | --- | --- | --- |
| Success | `ack` | Commit offset past the record | Message is done |
| Failure, try again | `nack`/`reject` with `requeue=true` | Do not commit; seek back | Redelivered (possibly immediately) |
| Failure, give up | `nack`/`reject` with `requeue=false` | Commit after sending to a DLT | Dead-lettered (if configured) or dropped |
| No answer (consumer died) | Redelivered when the channel closes | Redelivered from last committed offset after rebalance | Duplicate processing possible |

Kafka acknowledges **positions**, not individual messages: committing offset 105 on a partition means everything before it is done. RabbitMQ acknowledges **each delivery**. That difference drives most of their behavioral differences in retries and ordering. Kafka's share groups (section 3.6) add per-record acknowledgment for queue-like use.

### Automatic vs manual

| Mode | When the ack happens | Risk | Use |
| --- | --- | --- | --- |
| Broker auto-ack (RabbitMQ `NONE`) | On delivery, before processing | Loss on crash | Only for disposable messages |
| Container-managed (Spring `AUTO`, Kafka `RECORD`/`BATCH`) | After the listener returns normally | Duplicates on crash after processing | **Default choice** |
| Manual (Spring `MANUAL`) | When your code calls `ack()` | Forgotten acks block delivery | Async processing, batching, deferred decisions |

Spring's container-managed modes give you at-least-once semantics with no acknowledgment code in your listener: return normally to acknowledge, throw to trigger the error handling path.

### Key takeaways

- Producer acknowledgments confirm the broker stored the message; consumer acknowledgments confirm processing.
- RabbitMQ acks individual deliveries; Kafka commits positions.
- Let the Spring container acknowledge after successful processing, unless you have a reason not to.

---

## 1.10 Retry Mechanisms and Error Handling

**Learning objectives**

- Classify consumer failures and decide what to do with each.
- Compare blocking and non-blocking retry strategies.
- Avoid retry loops and head-of-line blocking.

### Classify the failure

| Failure | Example | Retry? | Action |
| --- | --- | --- | --- |
| Transient infrastructure | Database deadlock, email provider timeout | Yes, with backoff | Retry a few times |
| Downstream outage | Email provider down for 30 minutes | Yes, slowly | Delayed retries over minutes, or pause the consumer |
| Poison message | Malformed payload, unknown event version | **No** | Dead-letter immediately |
| Business rule | Order already cancelled | **No** | Log, maybe emit an event, acknowledge |
| Bug | `NullPointerException` | No (it will fail again) | Dead-letter; fix; replay |

### Retry strategies

```mermaid
flowchart TB
    subgraph blocking["Blocking (in-place) retry"]
        b1[Message fails] --> b2[Consumer waits, retries<br/>same message, same thread]
        b2 --> b3[Messages behind it wait]
    end
    subgraph nonblocking["Non-blocking retry"]
        n1[Message fails] --> n2[Move to a retry queue / topic<br/>with a delay]
        n2 --> n3[Consumer continues with<br/>the next message]
        n2 -->|after delay| n4[Retried]
    end
```

| | Blocking retry | Non-blocking retry |
| --- | --- | --- |
| How | Retry inside the listener or container, with backoff | Republish to a delay or retry destination |
| Ordering | Preserved | Lost for the retried message |
| Throughput during failures | Blocked behind the failing message (head-of-line blocking) | Unaffected |
| Survives restart | No (in-memory) | Yes (state is in the broker) |
| Good for | Short transient errors (milliseconds to seconds) | Longer waits (seconds to hours) |
| RabbitMQ | Listener retry interceptor | Quorum queue delayed retries (4.3+), or TTL + DLX queues |
| Kafka | `DefaultErrorHandler` with backoff | Retry topics (`@RetryableTopic`) |

A common combination: a short blocking retry (2 to 3 attempts within a second or two), then non-blocking retries with growing delays, then a dead letter queue.

### Rules

1. **Bound retries.** Every message has a maximum number of attempts.
2. **Back off.** Exponential delays with jitter (fault-tolerance guide, section 1.7).
3. **Classify exceptions.** Non-retryable ones skip straight to the DLQ.
4. **Never requeue to the head forever.** `requeue=true` on every failure creates a tight loop that burns CPU and blocks the queue. RabbitMQ quorum queues protect against this with a delivery limit (default 20).
5. **Keep handlers idempotent**, because a retried message may already have partly succeeded.
6. **Make failures visible**: metrics for retries and dead letters, and alerts.

### Key takeaways

- Retry transient failures, dead-letter poison messages and bugs, acknowledge business-rule outcomes.
- Blocking retries preserve order but stall the queue; non-blocking retries keep flowing but lose order.
- Bound, back off, classify, and never requeue indefinitely.

---

## 1.11 Dead Letter Queues (DLQ)

**Learning objectives**

- Explain why every consumer needs a dead letter destination.
- Describe the DLQ lifecycle: arrive, alert, inspect, fix, replay, park.
- Know what metadata a dead-lettered message must carry.

### The role of a DLQ

A **dead letter queue** (Kafka: dead letter topic, DLT) receives messages that could not be processed. It:

- **unblocks** the main flow, so one bad message does not stop thousands of good ones,
- **preserves** the failed message for investigation instead of dropping it,
- **enables replay** after the cause is fixed.

```mermaid
flowchart LR
    Q[Main queue / topic] --> C[Consumer]
    C -->|success| OK[ack]
    C -->|retries exhausted<br/>or non-retryable| D[(DLQ / DLT)]
    D --> AL[Alert: depth > 0]
    AL --> IN[Inspect: cause headers,<br/>trace ID, payload]
    IN --> FX[Fix code or data]
    FX --> RP[Replay to main destination]
    RP -->|fails again N times| PK[(Parking lot)]
```

### What a dead-lettered message must carry

| Information | RabbitMQ | Kafka (Spring) |
| --- | --- | --- |
| Original destination | `x-death` header: queue, exchange, routing keys | `kafka_dlt-original-topic`, partition, offset headers |
| Reason | `x-death` reason: `rejected`, `expired`, `maxlen`, `delivery_limit` | `kafka_dlt-exception-fqcn`, message, stack trace headers |
| Count | `x-death` count | Attempt headers (with retry topics) |
| Time | `x-death` time | `kafka_dlt-original-timestamp` |
| Business context | Your headers: event ID, correlation ID, trace context | Same |

### Operating rules

1. **Every consumer has a DLQ.** No exceptions.
2. **Alert on DLQ depth > 0** for business-critical flows.
3. **Own it.** Each DLQ has a team that triages it.
4. **Replay in controlled batches**, rate-limited, after the fix.
5. **Park repeat failures**, so replays cannot loop.
6. **Set retention**: how long messages stay, and what happens after.

Broker-specific implementations: RabbitMQ in section 2.16, Kafka in section 3.20, and ShopSphere's in section 5.11.

### Key takeaways

- A DLQ unblocks the flow, preserves failed messages and enables replay.
- Dead-lettered messages carry the original destination, reason, count and business context.
- Alert on DLQs, own them, replay in batches, and park repeat failures.

---

## 1.12 Message Ordering and Idempotency

**Learning objectives**

- Explain when ordering matters and what breaks it.
- Get per-entity ordering in RabbitMQ and Kafka.
- Make consumers idempotent and tolerant of out-of-order messages.

### When ordering matters

| Events | Out of order | Consequence |
| --- | --- | --- |
| `OrderCreated` → `OrderCancelled` for order 9182 | Cancelled processed first | Consumer creates an order that should be cancelled |
| `PriceChanged(89.99)` → `PriceChanged(79.99)` | Applied in reverse | Wrong final price |
| `UserRegistered` for user 42 and `OrderCreated` for user 7 | Any order | Nothing: different entities |

Most systems need **per-entity ordering** (all events for order 9182 in order), not global ordering. Global ordering would force everything through one consumer.

### What breaks ordering

| Cause | Why |
| --- | --- |
| Competing consumers | Two instances process messages 1 and 2 in parallel; 2 may finish first |
| Concurrency within a consumer | Several threads per consumer |
| Redelivery and retries | Message 1 fails and is retried after message 2 succeeds |
| Non-blocking retry destinations | The retried message is processed later, out of sequence |
| Multiple partitions or queues | No order across them |
| Producer retries without idempotence | A retried batch lands after a later one (Kafka without idempotent producer) |

### Getting per-entity ordering

| Broker | Technique |
| --- | --- |
| Kafka | Use the entity ID as the **message key**. Same key → same partition → strict order within the partition, processed by one consumer at a time. |
| RabbitMQ | One queue with a **single active consumer**; or partition entities across several queues with the consistent-hash exchange and one consumer per queue |
| Both | Avoid non-blocking retries for order-sensitive flows, or make consumers order-tolerant (below) |

### Order-tolerant consumers

Even with keys, assume messages *can* arrive out of order or twice. Defensive techniques:

- **Version numbers.** Each event carries the entity's version. Consumers ignore events older than the version they have stored:

  ```sql
  update product_view set price = ?, version = ?
  where sku = ? and version < ?          -- stale or duplicate events change nothing
  ```

- **State machines.** Reject transitions that are invalid from the current state (an `OrderPaid` for an order already `CANCELLED` is logged and acknowledged, not applied).
- **Buffer briefly** for events that arrive before their prerequisite, or re-fetch the current state from the source.

### Idempotency

Because delivery is at-least-once, every consumer must produce the same result when it processes the same message twice. Techniques, from simplest:

| Technique | Example |
| --- | --- |
| Naturally idempotent operation | `set status = 'PAID'`, upsert by key |
| Conditional update | `... where version < :eventVersion` |
| Deduplication table | Record processed `eventId`s in the same transaction as the side effect |
| Idempotency key at the external system | Pass `eventId` as the email provider's or PayFast's idempotency key |

Sections 4.9 and 4.12 implement these in depth.

### Key takeaways

- Most systems need per-entity, not global, ordering.
- Kafka message keys give per-entity order; RabbitMQ needs single active consumers or hash partitioning.
- Assume duplicates and reordering anyway: version checks, state machines and deduplication.

---

## 1.13 Eventual Consistency

**Learning objectives**

- Define eventual consistency and contrast it with strong consistency.
- Recognize where it appears in an event-driven ShopSphere.
- Design user experiences and checks that accommodate it.

### Strong vs eventual

| | Strong consistency | Eventual consistency |
| --- | --- | --- |
| After a write | Every read sees it immediately | Reads may return old data for a while |
| Mechanism | One database transaction, or synchronous coordination | Changes propagate through events |
| Availability during partitions | Reduced | Maintained |
| Typical scope | Inside one service | Across services |

In an event-driven system, each service is strongly consistent **inside** its own database and eventually consistent **with** other services. The CAP theorem formalizes the trade-off: during a network partition you choose between consistency and availability; asynchronous designs choose availability.

### Where it shows up

```mermaid
sequenceDiagram
    participant C as Customer
    participant O as Order Service
    participant K as Kafka
    participant H as Order History view<br/>(read model)
    C->>O: place order
    O->>K: OrderCreated
    O-->>C: 201 Created, order 9182
    C->>H: GET /my-orders
    H-->>C: list without 9182 (not processed yet)
    K->>H: OrderCreated
    C->>H: GET /my-orders (a second later)
    H-->>C: list with 9182
```

| Situation | Inconsistency window |
| --- | --- |
| Order history read model behind the order database | Milliseconds to seconds |
| Stock count on product pages after a reservation | Seconds |
| Loyalty points after an order | Seconds to minutes |
| Search index after a product update | Seconds |

### Designing for it

- **Read your own writes** where the user expects it: return the created order in the `201` response, and show it from the response rather than re-querying a lagging view.
- **Show status explicitly**: "Payment processing" instead of pretending the order is final.
- **Check invariants where the data lives**: Inventory decides whether stock is available at reservation time, not the product page.
- **Monitor the lag**: consumer lag and end-to-end event latency are consistency metrics.
- **Reconcile**: periodic jobs that compare sources and fix drift (fault-tolerance guide, section 4.4).

### Key takeaways

- Services are strongly consistent internally and eventually consistent with each other.
- The inconsistency window is usually short, but it is never zero.
- Design UX, invariants, monitoring and reconciliation around it.

---

## 1.14 Event-Driven Microservices Communication

**Learning objectives**

- Design the event flows between ShopSphere services.
- Decide topic and queue naming, ownership and contracts.
- Plan the migration from synchronous calls to events.

### ShopSphere's event map

| Event | Producer | Consumers | Transport |
| --- | --- | --- | --- |
| `UserRegistered` | User | Notification (welcome email), Loyalty (account) | Kafka `shopsphere.user.events` |
| `OrderCreated` | Order | Inventory (reserve), Notification (optional) | Kafka `shopsphere.order.events` |
| `StockReserved` / `StockReservationFailed` | Inventory | Payment, Order | Kafka `shopsphere.inventory.events` |
| `PaymentCompleted` / `PaymentFailed` | Payment | Order, Inventory (release on failure) | Kafka `shopsphere.payment.events` |
| `OrderConfirmed` / `OrderCancelled` | Order | Notification, Loyalty, Analytics | Kafka `shopsphere.order.events` |
| `SendEmail`, `SendSms` (commands) | Notification | Notification workers | RabbitMQ `notifications` exchange |

```mermaid
sequenceDiagram
    participant O as Order
    participant K as Kafka
    participant I as Inventory
    participant P as Payment
    participant N as Notification
    O->>K: OrderCreated
    K->>I: OrderCreated
    I->>K: StockReserved
    K->>P: StockReserved
    P->>K: PaymentCompleted
    K->>O: PaymentCompleted
    O->>K: OrderConfirmed
    K->>N: OrderConfirmed
    N->>N: SendEmail command → RabbitMQ
```

### Ownership and naming

| Rule | ShopSphere convention |
| --- | --- |
| A topic is owned by the producing service | `shopsphere.order.events` is owned by Order Service |
| Name topics by domain, not by consumer | `shopsphere.order.events`, not `order-to-inventory` |
| One topic per aggregate's events (or per event type at high volume) | Order events share a topic so they stay ordered per order |
| Consumers own their queues and groups | `notification-service` consumer group; `notification.order-events` queue |
| Commands go to the handler's destination | `notifications` exchange is owned by Notification |
| Version contracts | `eventVersion` in the envelope; schema registry for Kafka (3.23) |

### Contracts

An event is a public API. Treat its schema with the same care as an HTTP API:

- Document every event: producer, meaning, fields, ordering key, guarantees.
- Evolve compatibly (section 1.7) and enforce it with schema compatibility checks (sections 3.23, 4.13).
- Test contracts: producer tests verify the schema; consumer tests verify they handle the documented shape (section 5.12).

### Migration path

Move one interaction at a time, starting with the least risky:

1. **Notifications**: Order publishes `OrderConfirmed`; Notification consumes it. Remove the synchronous call.
2. **Fan-out integrations**: Loyalty and Analytics subscribe to existing events; no producer change.
3. **Read models**: Order history and product search built from events.
4. **Core workflow**: checkout as a saga over events (sections 4.5 to 4.7, 5.9), with the outbox (4.4, 5.10).

### Key takeaways

- Map every event: producer, consumers, transport, key.
- Producers own topics, consumers own their subscriptions, and events are versioned contracts.
- Migrate incrementally, starting with notifications and fan-out.

---

# Part 2: RabbitMQ with Spring Boot

## 2.1 Introduction to RabbitMQ

**Learning objectives**

- Describe what RabbitMQ is, its protocols and its queue types.
- Know its strengths and limits, and where ShopSphere uses it.
- Understand what changed in the RabbitMQ 4 series.

### What RabbitMQ is

RabbitMQ is an open-source message broker written in Erlang, first released in 2007. It implements **AMQP 0-9-1** (the protocol Spring AMQP uses) and, since 4.0, **AMQP 1.0** natively, plus MQTT, STOMP and its own stream protocol. It is the most widely deployed queue broker.

### Queue types

| Type | Replicated | Ordering and features | Use |
| --- | --- | --- | --- |
| **Quorum queue** | Yes (Raft consensus) | Durable; delivery limit for poison messages; strict priorities; consumer timeouts; delayed retries (4.3+) and delayed messages (4.4+) | **Default for anything important** |
| Classic queue | No | Single node; fastest; non-replicated | Temporary, disposable or reply queues |
| Stream | Yes | Append-only log with offsets, replay, many readers | Kafka-like fan-out and replay inside RabbitMQ |

Classic **mirrored** queues, the old high-availability option, were removed in RabbitMQ 4.0. Replicated queues are quorum queues now.

### Strengths and limits

| Strengths | Limits |
| --- | --- |
| Flexible routing with exchanges and bindings | No long-term replay for classic and quorum queues (streams add it) |
| Per-message acknowledgment, TTL, priority, dead lettering | Very large backlogs cost more than in a log broker |
| Native delayed retries and delayed messages on quorum queues | Ordering weakens with multiple consumers and requeues |
| Low latency push delivery with prefetch flow control | Throughput lower than Kafka at the extreme end |
| Simple to run; excellent management UI | Cluster partitions need careful configuration |
| Mature Spring support (Spring AMQP) | |

### In ShopSphere

Notification Service uses RabbitMQ for **work**: individual email and SMS jobs that must be retried with delays, routed by channel and priority, and dead-lettered when they fail. Kafka carries the domain events that trigger them (Part 3).

### What changed in RabbitMQ 4

| Release | Change relevant to this guide |
| --- | --- |
| 4.0 | Native AMQP 1.0; classic mirrored queues removed; quorum queues become the default replicated type |
| 4.2 to 4.3 | Khepri, a Raft-based metadata store, replaces Mnesia (Mnesia is gone in 4.3) |
| 4.3 | Quorum queue delayed retries with linear backoff; 32 strict priority levels; consumer timeouts; global QoS removed |
| 4.4 | Native per-message delayed delivery in quorum queues (`x-opt-delivery-time`) |

The community delayed-message-exchange plugin, used for years for delays, has been discontinued; section 2.17 shows the native replacements.

### Key takeaways

- RabbitMQ is a routing-centric queue broker speaking AMQP 0-9-1 and 1.0.
- Use quorum queues for anything that matters; classic queues for disposable data; streams for replay.
- RabbitMQ 4.3 and 4.4 brought native delayed retries and delayed messages.

---

## 2.2 RabbitMQ Architecture

**Learning objectives**

- Name every component a message passes through.
- Explain connections, channels and virtual hosts.
- Describe clustering and quorum queue replication.

### Components

```mermaid
flowchart LR
    subgraph app["notification-service (Spring AMQP)"]
        CONN["TCP connection<br/>(one per app, long-lived)"]
        CH1[Channel 1: publish]
        CH2[Channel 2: consume]
        CONN --- CH1
        CONN --- CH2
    end
    subgraph broker["RabbitMQ node, vhost /shopsphere"]
        EX((Exchange<br/>notifications))
        B1{{binding<br/>email.*}}
        B2{{binding<br/>sms.*}}
        Q1[(Queue<br/>notifications.email)]
        Q2[(Queue<br/>notifications.sms)]
        EX --- B1 --> Q1
        EX --- B2 --> Q2
    end
    CH1 -->|"publish(exchange, routing key, message)"| EX
    Q1 -->|"deliver (push, up to prefetch)"| CH2
```

| Component | What it is |
| --- | --- |
| **Connection** | A TCP (optionally TLS) connection between the application and a node. Expensive to open; kept for the life of the app. |
| **Channel** | A lightweight virtual connection multiplexed over one TCP connection. Each publish or consume happens on a channel. Not thread-safe; Spring caches and manages them. |
| **Virtual host (vhost)** | A namespace with its own exchanges, queues, bindings and permissions. ShopSphere uses `/shopsphere`. |
| **Exchange** | Receives published messages and routes them to queues using bindings. Producers publish to exchanges, never directly to queues. |
| **Binding** | A rule linking an exchange to a queue (or another exchange), with a binding key or header arguments. |
| **Queue** | Stores messages until consumers acknowledge them. |
| **Consumer** | A subscription on a channel that receives messages pushed from a queue. |

### A message's journey

1. The producer publishes to exchange `notifications` with routing key `email.order-confirmed`.
2. The exchange evaluates its bindings and copies the message into every matching queue.
3. If no binding matches, the message is dropped, unless the producer set `mandatory` (it is returned) or the exchange has an alternate exchange.
4. The quorum queue replicates the message to a majority of its members, then the broker sends a publisher confirm.
5. The queue pushes the message to a consumer, respecting the consumer's prefetch limit.
6. The consumer processes it and acknowledges; the queue deletes it.

### Clustering and replication

A RabbitMQ cluster is several nodes sharing metadata (users, vhosts, exchanges, bindings, queue definitions). **Queue contents** are replicated only for quorum queues and streams.

```mermaid
flowchart TB
    subgraph cluster["3-node cluster"]
        N1["rabbit-1<br/>notifications.email: LEADER"]
        N2["rabbit-2<br/>notifications.email: follower"]
        N3["rabbit-3<br/>notifications.email: follower"]
    end
    P[Publisher] -->|publish| N2
    N2 -->|forward to leader| N1
    N1 -->|replicate| N2
    N1 -->|replicate| N3
    N1 -.->|"confirm after majority (2 of 3)"| P
```

- A quorum queue has one **leader** and followers on other nodes; writes are confirmed once a **majority** has them.
- If the leader's node fails, the followers elect a new leader; no confirmed message is lost.
- A 3-node cluster tolerates one node failure; 5 nodes tolerate two. Use an odd number.

### Key takeaways

- Producers publish to exchanges; bindings route to queues; consumers receive from queues.
- One long-lived connection per app, many short-lived channels managed by Spring.
- Quorum queues replicate to a majority using Raft; run clusters of 3 or 5 nodes.

---

## 2.3 RabbitMQ Installation using Docker

**Learning objectives**

- Run RabbitMQ with the management UI and Prometheus metrics in Docker Compose.
- Pre-load users, vhosts, exchanges, queues and policies from a definitions file.
- Run a 3-node cluster locally.

### Single node

```yaml
# compose.yaml (excerpt)
services:
  rabbitmq:
    image: rabbitmq:4.4-management            # includes the management UI; pin a tested patch version
    hostname: rabbitmq                         # node name rabbit@rabbitmq: keep it stable for the data volume
    ports:
      - "5672:5672"      # AMQP
      - "15672:15672"    # management UI and HTTP API
      - "15692:15692"    # Prometheus metrics
    environment:
      RABBITMQ_DEFAULT_USER: ${RABBITMQ_USER:-shop}
      RABBITMQ_DEFAULT_PASS: ${RABBITMQ_PASSWORD:-shop_dev_pw}
      RABBITMQ_DEFAULT_VHOST: /shopsphere
    volumes:
      - rabbitmq-data:/var/lib/rabbitmq
      - ./docker/rabbitmq/rabbitmq.conf:/etc/rabbitmq/conf.d/20-shopsphere.conf:ro
      - ./docker/rabbitmq/enabled_plugins:/etc/rabbitmq/enabled_plugins:ro
      - ./docker/rabbitmq/definitions.json:/etc/rabbitmq/definitions.json:ro
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "-q", "check_port_connectivity"]
      interval: 10s
      timeout: 5s
      retries: 10
    restart: unless-stopped

volumes:
  rabbitmq-data:
```

```ini
# docker/rabbitmq/rabbitmq.conf
load_definitions = /etc/rabbitmq/definitions.json
default_queue_type = quorum            # queues declared without a type become quorum queues
vm_memory_high_watermark.relative = 0.6
disk_free_limit.absolute = 2GB
```

```text
# docker/rabbitmq/enabled_plugins
[rabbitmq_management,rabbitmq_prometheus].
```

The hostname matters: RabbitMQ stores data under a directory named after the node (`rabbit@rabbitmq`). If the hostname changes between restarts, the node starts empty.

### Definitions: infrastructure as code

Export a working setup from the UI (Overview → Export definitions) or write it by hand, and load it at startup:

```json
{
  "vhosts": [ { "name": "/shopsphere" } ],
  "users": [
    { "name": "notification-service", "password_hash": "<generated hash>", "hashing_algorithm": "rabbit_password_hashing_sha256", "tags": [] },
    { "name": "ops", "password_hash": "<generated hash>", "hashing_algorithm": "rabbit_password_hashing_sha256", "tags": ["administrator"] }
  ],
  "permissions": [
    { "user": "notification-service", "vhost": "/shopsphere",
      "configure": "^notifications\\..*", "write": "^notifications.*", "read": "^notifications.*" }
  ],
  "policies": [
    { "vhost": "/shopsphere", "name": "notifications-limits", "pattern": "^notifications\\.",
      "apply-to": "queues", "priority": 1,
      "definition": { "delivery-limit": 10, "max-length": 500000, "overflow": "reject-publish" } }
  ],
  "exchanges": [
    { "name": "notifications", "vhost": "/shopsphere", "type": "topic", "durable": true, "auto_delete": false }
  ],
  "queues": [],
  "bindings": []
}
```

Who declares queues and exchanges, the broker definitions or the application? Both work:

| Approach | Pros | Cons |
| --- | --- | --- |
| Application declares (Spring `Declarables`, section 2.12) | Topology lives with the code that uses it | Every app needs `configure` permission |
| Definitions file or operator-managed | Central control, least privilege | Code and topology can drift |

ShopSphere lets each service declare its own queues and bindings, while the definitions file creates vhosts, users, permissions and policies. Policies (limits, delivery limits, delayed retries) can then change without redeploying applications.

### A 3-node cluster

```yaml
x-rabbit: &rabbit
  image: rabbitmq:4.4-management
  environment:
    RABBITMQ_DEFAULT_USER: shop
    RABBITMQ_DEFAULT_PASS: shop_dev_pw
  volumes:
    - ./docker/rabbitmq/cluster.conf:/etc/rabbitmq/conf.d/10-cluster.conf:ro
    - ./docker/rabbitmq/.erlang.cookie:/var/lib/rabbitmq/.erlang.cookie:ro   # identical on all nodes, mode 400

services:
  rabbit-1: { <<: *rabbit, hostname: rabbit-1, ports: ["15672:15672", "5672:5672"] }
  rabbit-2: { <<: *rabbit, hostname: rabbit-2 }
  rabbit-3: { <<: *rabbit, hostname: rabbit-3 }
```

```ini
# docker/rabbitmq/cluster.conf
cluster_formation.peer_discovery_backend = classic_config
cluster_formation.classic_config.nodes.1 = rabbit@rabbit-1
cluster_formation.classic_config.nodes.2 = rabbit@rabbit-2
cluster_formation.classic_config.nodes.3 = rabbit@rabbit-3
default_queue_type = quorum
```

All nodes must share the same Erlang cookie (a shared secret for inter-node communication). Point Spring at all three nodes (`spring.rabbitmq.addresses: rabbit-1:5672,rabbit-2:5672,rabbit-3:5672`) so it reconnects to another node if one fails. In Kubernetes, use the RabbitMQ Cluster Operator instead of hand-written manifests.

### Common mistakes

- Changing the container hostname, so the node starts with an empty data directory.
- Committing real passwords in `definitions.json`; use password hashes and secrets.
- A single node in production for queues that matter.
- Mixing default `guest` credentials into deployed environments; `guest` can only connect from localhost by default for good reason.

### Exercises

1. Start the single node, open `http://localhost:15672`, and confirm the vhost, user and policy from the definitions file exist.
2. Start the 3-node cluster, declare a quorum queue, stop its leader node, and watch a new leader take over in the UI.

### Key takeaways

- Run `rabbitmq:4.x-management` with a stable hostname, a data volume and a health check.
- Load vhosts, users, permissions and policies from a definitions file.
- Production clusters have 3 or 5 nodes with a shared Erlang cookie and quorum queues by default.

---

## 2.4 Exchanges, Queues and Bindings

**Learning objectives**

- Describe exchange, queue and binding properties.
- Choose queue arguments and properties for each use.
- Understand how a message reaches zero, one or many queues.

### Exchanges

| Property | Meaning |
| --- | --- |
| Name | Unique per vhost; the empty name `""` is the default exchange |
| Type | `direct`, `fanout`, `topic`, `headers` (section 2.5) |
| Durable | Survives a broker restart. Always `true` for application exchanges |
| Auto-delete | Deleted when the last binding is removed |
| Internal | Cannot be published to directly; only from other exchanges |
| Arguments | For example `alternate-exchange` for unroutable messages |

### Queues

| Property / argument | Meaning | ShopSphere default |
| --- | --- | --- |
| Durable | Definition survives restart | `true` |
| Exclusive | Used by one connection only; deleted when it closes | `false` (only for temporary reply queues) |
| Auto-delete | Deleted when the last consumer unsubscribes | `false` |
| `x-queue-type` | `quorum`, `classic`, `stream` | `quorum` |
| `x-dead-letter-exchange`, `x-dead-letter-routing-key` | Where rejected or expired messages go | Per queue (section 2.16) |
| `x-delivery-limit` | Quorum queues: dead-letter after this many redeliveries (default 20) | 10 via policy |
| `x-message-ttl` | Messages expire after this many ms | Only for retry or time-sensitive queues |
| `x-max-length`, `x-overflow` | Length limit and behavior (`drop-head`, `reject-publish`, `reject-publish-dlx`) | Via policy |
| `x-single-active-consumer` | Only one consumer receives at a time; others are standby | For order-sensitive queues |
| `x-delayed-retry-type`, `-min`, `-max` | Quorum queues 4.3+: delay redelivery of returned messages | Section 2.16 |

Prefer **policies** for limits and dead lettering where possible: queue arguments are fixed at declaration time, and redeclaring a queue with different arguments fails with `PRECONDITION_FAILED`. Policies can change at any time.

### Bindings

A binding connects an exchange to a queue with a **binding key** (for direct and topic exchanges) or **header arguments** (for headers exchanges). A queue can have many bindings; an exchange can bind to many queues; exchanges can also bind to other exchanges.

```mermaid
flowchart LR
    X((notifications<br/>topic)) -->|"email.#"| QE[(notifications.email)]
    X -->|"sms.#"| QS[(notifications.sms)]
    X -->|"#.urgent"| QU[(notifications.urgent)]
    X -->|"#"| QA[(notifications.audit)]
```

A message published with routing key `email.password-reset.urgent` lands in three queues: `email`, `urgent` and `audit`. Each gets its own copy.

### Key takeaways

- Exchanges route, queues store, bindings connect them.
- Use durable exchanges and durable quorum queues; exclusive and auto-delete only for temporary queues.
- Put limits, delivery limits and dead lettering in policies so they can change without redeclaring queues.

---

## 2.5 Exchange Types (Direct, Fanout, Topic, Headers)

**Learning objectives**

- Explain how each exchange type routes.
- Choose the right type for each ShopSphere flow.
- Declare each type with Spring AMQP.

### Direct

Routes to queues whose binding key **equals** the routing key.

```mermaid
flowchart LR
    P[Producer] -->|"rk: email"| X((notifications.direct))
    X -->|"bk: email"| QE[(email)]
    X -->|"bk: sms"| QS[(sms)]
```

Use for: commands to a specific worker type; routing by an exact category.

### Fanout

Routes to **every bound queue**, ignoring the routing key.

```mermaid
flowchart LR
    P[Producer] --> X((order.confirmed.fanout))
    X --> Q1[(notification.order-confirmed)]
    X --> Q2[(loyalty.order-confirmed)]
    X --> Q3[(analytics.order-confirmed)]
```

Use for: broadcasting one kind of event to all subscribers.

### Topic

Routes by **pattern**. Routing keys are dot-separated words; binding keys may use `*` (exactly one word) and `#` (zero or more words).

| Binding key | Matches `order.created.eu` | Matches `order.cancelled.us` | Matches `order.created` |
| --- | --- | --- | --- |
| `order.created.*` | ✓ | ✗ | ✗ |
| `order.*.eu` | ✓ | ✗ | ✗ |
| `order.#` | ✓ | ✓ | ✓ |
| `#.eu` | ✓ | ✗ | ✗ |
| `order.created.#` | ✓ | ✗ | ✓ |

Use for: events where consumers select subsets by type, region or priority. Topic exchanges are the most flexible and the most common choice.

### Headers

Routes by **message header values** instead of the routing key. The binding specifies headers and `x-match`: `all` (every header must match) or `any` (at least one). Since RabbitMQ 3.10, `all-with-x` and `any-with-x` also consider headers starting with `x-`.

```mermaid
flowchart LR
    P["Producer<br/>headers: channel=email, priority=high"] --> X((notifications.headers))
    X -->|"x-match=all<br/>channel=email, priority=high"| Q1[(email.priority)]
    X -->|"x-match=any<br/>channel=email"| Q2[(email.all)]
```

Use for: routing on several attributes that do not fit a dotted key. Slower than topic routing; use only when needed.

### Comparison

| Type | Routes on | Example binding | Typical use |
| --- | --- | --- | --- |
| Direct | Exact routing key | `email` | Commands, work types |
| Fanout | Nothing (all bound queues) | | Broadcast events |
| Topic | Routing key patterns | `email.#`, `*.urgent` | Events, flexible subscriptions |
| Headers | Header values | `channel=email` (`x-match=all`) | Multi-attribute routing |
| Default (`""`) | Queue name as routing key | Implicit for every queue | Sending directly to one queue |

Other types exist as plugins or built-ins: **consistent hash** (partitions messages across queues by hashing the routing key, useful for per-key ordering with parallelism) and **local random** (picks a queue on the local node).

### Declaring each with Spring AMQP

```java
@Bean DirectExchange notificationsDirect()   { return ExchangeBuilder.directExchange("notifications.direct").durable(true).build(); }
@Bean FanoutExchange orderConfirmedFanout()  { return ExchangeBuilder.fanoutExchange("order.confirmed.fanout").durable(true).build(); }
@Bean TopicExchange notifications()          { return ExchangeBuilder.topicExchange("notifications").durable(true).build(); }
@Bean HeadersExchange notificationsHeaders() { return ExchangeBuilder.headersExchange("notifications.headers").durable(true).build(); }

@Bean
Binding emailPriorityBinding(Queue emailPriority, HeadersExchange notificationsHeaders) {
    return BindingBuilder.bind(emailPriority).to(notificationsHeaders)
            .whereAll(Map.of("channel", "email", "priority", "high")).match();
}
```

### Key takeaways

- Direct: exact key. Fanout: everyone. Topic: patterns with `*` and `#`. Headers: header values.
- Topic exchanges cover most event routing needs; direct exchanges suit commands.
- Consistent-hash exchanges add parallelism while keeping per-key order.

---

## 2.6 Routing Keys

**Learning objectives**

- Design a routing key scheme that lasts.
- Handle unroutable messages with mandatory returns and alternate exchanges.

### A routing key scheme

A good scheme is hierarchical, from general to specific, so consumers can subscribe at any level:

```text
<channel>.<template>.<priority>

email.order-confirmed.normal
email.password-reset.urgent
sms.delivery-update.normal
push.cart-reminder.low
```

| Consumer | Binding key |
| --- | --- |
| Email worker | `email.#` |
| SMS worker | `sms.#` |
| Urgent lane (dedicated fast workers) | `*.*.urgent` |
| Audit of everything | `#` |

Rules:

- Words are lowercase, separated by dots; use hyphens inside words.
- Put the most important routing dimension first.
- Keep the number of words fixed, so `*` patterns stay meaningful.
- Do not put IDs in routing keys; they are not for routing and make patterns useless.
- Document the scheme next to the exchange definition.

### Unroutable messages

If no binding matches, RabbitMQ silently drops the message. Two protections:

**1. Mandatory flag with returns.** The broker returns the message to the publisher:

```yaml
spring:
  rabbitmq:
    publisher-returns: true
    template:
      mandatory: true
```

```java
@Bean
RabbitTemplateCustomizer returnsLogging() {
    return template -> template.setReturnsCallback(returned ->
            log.error("Unroutable message: exchange={} routingKey={} reply={}",
                    returned.getExchange(), returned.getRoutingKey(), returned.getReplyText()));
}
```

**2. Alternate exchange.** The exchange forwards unroutable messages to another exchange, typically bound to a catch-all queue:

```java
@Bean
TopicExchange notifications() {
    return ExchangeBuilder.topicExchange("notifications").durable(true)
            .alternate("notifications.unrouted")               // sets the alternate-exchange argument
            .build();
}

@Bean FanoutExchange unrouted() { return new FanoutExchange("notifications.unrouted"); }
@Bean Queue unroutedQueue()     { return QueueBuilder.durable("notifications.unrouted").quorum().build(); }
@Bean Binding unroutedBinding() { return BindingBuilder.bind(unroutedQueue()).to(unrouted()); }
```

Alert on any message in the unrouted queue: it means a producer is using a routing key nobody subscribed to, usually a typo or a missing binding after a deployment.

### Key takeaways

- Design hierarchical, fixed-length routing keys from general to specific.
- Never put IDs in routing keys.
- Catch unroutable messages with mandatory returns or an alternate exchange, and alert on them.

---

## 2.7 RabbitMQ Management Dashboard

**Learning objectives**

- Use the management UI to inspect and operate RabbitMQ.
- Use the HTTP API and CLI tools for automation.
- Manage users, permissions and policies safely.

### The UI tabs

| Tab | Look for |
| --- | --- |
| Overview | Message rates (publish, deliver, ack), queued messages, node health, memory and disk alarms |
| Connections | Which applications are connected, from where, with which user; blocked connections |
| Channels | Unacknowledged messages per channel; prefetch; publish confirms |
| Exchanges | Message rates in and out; bindings |
| Queues and Streams | Ready, unacked and total messages; consumers; consumer utilization; delivery and ack rates; queue type and leader node |
| Admin | Users, vhosts, permissions, policies, limits, feature flags |

On a queue's detail page you can see bindings, consumers, the effective policy, and **Get messages** to peek at payloads for debugging. "Get" with ack mode "Nack message requeue true" leaves the message in the queue; other modes remove it.

### Signs of trouble

| What you see | Usually means |
| --- | --- |
| Ready messages growing | Consumers too slow or absent |
| Unacked messages high and flat | Consumers stuck, or prefetch too high with slow processing |
| Consumer utilization well below 100% with a backlog | Prefetch too low or network latency; consumers idle between messages |
| Redeliveries climbing | Consumers failing and requeueing |
| Connections in "blocked" state | Memory or disk alarm: publishers are throttled |
| Messages in a DLQ | Processing failures to triage |

### HTTP API and CLI

The management plugin exposes everything over HTTP, which is useful in scripts and runbooks:

```bash
# Queue depth and consumers
curl -su ops:secret http://localhost:15672/api/queues/%2Fshopsphere/notifications.email \
  | jq '{messages, messages_ready, messages_unacknowledged, consumers}'

# List queues with messages, sorted by depth
curl -su ops:secret 'http://localhost:15672/api/queues/%2Fshopsphere?sort=messages&sort_reverse=true' \
  | jq '.[] | {name, messages}'
```

```bash
# Inside the container
rabbitmqctl list_queues -p /shopsphere name type messages consumers
rabbitmq-queues quorum_status notifications.email --vhost /shopsphere
rabbitmq-diagnostics status
rabbitmqctl set_policy -p /shopsphere notifications-limits '^notifications\.' \
  '{"delivery-limit":10,"max-length":500000}' --apply-to queues
```

### Access control

- One user per service, with permissions limited by regex to its own exchanges and queues (definitions example in section 2.3).
- Separate vhosts for unrelated systems or environments sharing a cluster.
- The `administrator` tag only for operators; `monitoring` for read-only dashboards.
- Never expose the management port to the internet.

### Key takeaways

- The UI shows rates, depths, consumers, unacked messages and alarms at a glance.
- Script the HTTP API and CLI for runbooks and automation.
- Give each service its own user with narrow permissions; keep the management port private.

---

## 2.8 Spring AMQP Integration

**Learning objectives**

- Add Spring AMQP to a Spring Boot service and understand what it auto-configures.
- Configure connections, channel caching and publisher settings.
- Know the listener container types.

### Setup

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-amqp</artifactId>
</dependency>
```

```yaml
spring:
  rabbitmq:
    addresses: ${RABBITMQ_ADDRESSES:localhost:5672}
    username: ${RABBITMQ_USER:notification-service}
    password: ${RABBITMQ_PASSWORD}
    virtual-host: /shopsphere
    connection-timeout: 5s
    requested-heartbeat: 30s
    publisher-confirm-type: correlated
    publisher-returns: true
    template:
      mandatory: true
    cache:
      channel:
        size: 25                     # cached channels per connection
    listener:
      type: simple
      simple:
        acknowledge-mode: auto
        prefetch: 20
        concurrency: 2
        max-concurrency: 8
        default-requeue-rejected: false
```

### What Spring Boot creates

```mermaid
flowchart TB
    PROPS[spring.rabbitmq.* properties] --> CF[CachingConnectionFactory<br/>connections + channel cache]
    CF --> RT[RabbitTemplate<br/>publishing, receiving]
    CF --> RA[RabbitAdmin<br/>declares Queue, Exchange, Binding beans]
    CF --> LCF[SimpleRabbitListenerContainerFactory<br/>used by @RabbitListener]
    MC[MessageConverter bean<br/>if you define one] --> RT
    MC --> LCF
```

| Bean | Role |
| --- | --- |
| `CachingConnectionFactory` | Opens one connection (by default) and caches channels on it |
| `RabbitTemplate` | Sends and receives messages; applies the message converter |
| `RabbitAdmin` / `AmqpAdmin` | Declares every `Queue`, `Exchange`, `Binding` and `Declarables` bean when the connection opens |
| `SimpleRabbitListenerContainerFactory` | Creates listener containers for `@RabbitListener` methods |

If you define a `MessageConverter` bean, Boot uses it for both the template and the listener containers (section 2.13).

### Connections and channels

- **One connection for publishing and consuming can deadlock under flow control**: when the broker blocks a connection because of a memory alarm, consumers on that connection cannot acknowledge, so memory is never freed. Spring AMQP's `RabbitTemplate` can use a separate connection for publishing: `rabbitTemplate.setUsePublisherConnection(true)`.
- Channels are cached and reused; you never manage them directly.
- RabbitMQ recovers dropped connections; Spring AMQP has its own recovery and re-declares topology when a connection is re-established.

### Listener container types

| | `SimpleMessageListenerContainer` (`type: simple`) | `DirectMessageListenerContainer` (`type: direct`) |
| --- | --- | --- |
| Threads | Its own consumer threads; messages handed off from the client thread | Listener runs on the RabbitMQ client's thread |
| Scaling | `concurrency` to `max-concurrency`, adjusted automatically by load | Fixed `consumers-per-queue` |
| Batching | Supports consumer-side batching | No |
| Choose | Default; dynamic scaling | Many queues per container; lower overhead |

### TLS

```yaml
spring:
  rabbitmq:
    port: 5671
    ssl:
      enabled: true
      bundle: rabbitmq          # Spring Boot SSL bundle with the CA and client certificates
```

### Key takeaways

- `spring-boot-starter-amqp` auto-configures the connection factory, template, admin and listener factory.
- Use publisher confirms and returns, and a separate publisher connection under heavy load.
- Choose the simple container by default; the direct container for many queues with low overhead.

---

## 2.9 RabbitTemplate

**Learning objectives**

- Publish messages with routing keys, headers and properties.
- Confirm that the broker accepted each message.
- Use request-reply and pull receiving when appropriate.

### Sending

```java
// Converter turns the object into a message body (JSON with JacksonJsonMessageConverter)
rabbitTemplate.convertAndSend("notifications", "email.order-confirmed.normal", command);

// With properties and headers
rabbitTemplate.convertAndSend("notifications", "email.order-confirmed.normal", command, message -> {
    MessageProperties props = message.getMessageProperties();
    props.setMessageId(command.commandId().toString());            // consumers deduplicate on this
    props.setCorrelationId(command.correlationId());
    props.setContentType(MessageProperties.CONTENT_TYPE_JSON);
    props.setDeliveryMode(MessageDeliveryMode.PERSISTENT);         // the default for convertAndSend
    props.setHeader("x-correlation-id", command.correlationId());
    props.setPriority(command.urgent() ? 9 : 0);
    return message;
});

// Default exchange: routing key = queue name
rabbitTemplate.convertAndSend("", "notifications.email", command);
```

Set the default exchange and routing key on the template when a service always publishes to one place:

```java
@Bean
RabbitTemplateCustomizer notificationDefaults() {
    return template -> template.setExchange("notifications");
}
```

### Publisher confirms

Without confirms, `convertAndSend` returns as soon as the bytes are written to the socket; the broker may still lose the message (node crash, queue full with `reject-publish`). With `publisher-confirm-type: correlated`, each publish gets a confirmation you can wait for:

```java
public void sendConfirmed(String routingKey, NotificationCommand command) {
    CorrelationData correlation = new CorrelationData(command.commandId().toString());
    rabbitTemplate.convertAndSend("notifications", routingKey, command, correlation);
    try {
        CorrelationData.Confirm confirm = correlation.getFuture().get(5, TimeUnit.SECONDS);
        if (!confirm.ack()) {
            throw new PublishFailedException("Broker nacked " + command.commandId() + ": " + confirm.reason());
        }
        if (correlation.getReturned() != null) {
            throw new PublishFailedException("Unroutable: " + correlation.getReturned().getReplyText());
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        throw new PublishFailedException("Interrupted waiting for confirm", e);
    } catch (ExecutionException | TimeoutException e) {
        throw new PublishFailedException("No confirm for " + command.commandId(), e);
    }
}
```

| Confirm | Meaning |
| --- | --- |
| `ack` | The broker has taken responsibility. For quorum queues, a majority of replicas have it. |
| `nack` | The broker could not handle it (internal error, `reject-publish` overflow) |
| Returned (with `mandatory`) | No queue matched the routing key |
| Timeout | Unknown: treat as a failure and retry; consumers deduplicate |

Waiting for each confirm synchronously limits throughput. For high volume, send many messages and check their futures afterwards, or use a confirm callback (`setConfirmCallback`) and track outstanding messages; the outbox relay (section 4.4) does exactly that.

### Request-reply

```java
// Waits for a reply on an auto-created reply queue (direct reply-to)
OrderSummary summary = (OrderSummary) rabbitTemplate.convertSendAndReceive(
        "reports", "summary.order", new SummaryRequest(9182));

// Typed variant
OrderSummary typed = rabbitTemplate.convertSendAndReceiveAsType(
        "reports", "summary.order", new SummaryRequest(9182),
        new ParameterizedTypeReference<OrderSummary>() { });
```

The default reply timeout is 5 seconds (`spring.rabbitmq.template.reply-timeout`). A `null` return means the timeout passed. Section 1.2 explains why to use this sparingly.

### Pull receiving

```java
NotificationCommand next = (NotificationCommand) rabbitTemplate.receiveAndConvert("notifications.email", 2000);
```

Polling is useful for batch jobs and admin tools (the DLQ replay tool in section 2.16). For continuous consumption, use listeners: they push messages efficiently and handle acknowledgments and errors.

### Key takeaways

- `convertAndSend` publishes through the configured converter; a post-processor sets IDs, headers and priority.
- Use correlated publisher confirms and mandatory returns to know the broker really accepted a message.
- Request-reply and pull receiving exist; prefer listeners for normal consumption.

---

## 2.10 Message Producers and Consumers

**Learning objectives**

- Build a production-quality producer and consumer for ShopSphere notifications.
- Separate messaging concerns from business logic.

### The command

```java
package com.shopsphere.notification.messaging;

public record NotificationCommand(
        UUID commandId,
        Channel channel,                 // EMAIL, SMS, PUSH
        String template,                 // "order-confirmed"
        String recipient,                // email address or phone number
        Map<String, Object> variables,   // values for the template
        boolean urgent,
        String correlationId,
        String sourceEventId) {          // the Kafka event that caused this command

    public enum Channel { EMAIL, SMS, PUSH }

    public String routingKey() {
        return channel.name().toLowerCase() + "." + template + "." + (urgent ? "urgent" : "normal");
    }
}
```

### The producer

Notification Service consumes domain events from Kafka (section 5.6) and turns each into one or more commands for its own workers:

```java
@Component
public class NotificationCommandPublisher {

    private static final Logger log = LoggerFactory.getLogger(NotificationCommandPublisher.class);
    private final RabbitTemplate rabbit;

    public NotificationCommandPublisher(RabbitTemplate rabbit) { this.rabbit = rabbit; }

    public void publish(NotificationCommand command) {
        CorrelationData correlation = new CorrelationData(command.commandId().toString());
        rabbit.convertAndSend("notifications", command.routingKey(), command, message -> {
            message.getMessageProperties().setMessageId(command.commandId().toString());
            message.getMessageProperties().setCorrelationId(command.correlationId());
            return message;
        }, correlation);
        awaitConfirm(correlation, command);           // as in section 2.9
        log.atInfo().setMessage("notification command published")
           .addKeyValue("commandId", command.commandId())
           .addKeyValue("routingKey", command.routingKey())
           .log();
    }
}
```

### The consumer

```java
@Component
public class EmailWorker {

    private final EmailSender sender;
    private final SentNotificationRepository sent;

    public EmailWorker(EmailSender sender, SentNotificationRepository sent) {
        this.sender = sender;
        this.sent = sent;
    }

    @RabbitListener(queues = "notifications.email", id = "emailWorker")
    public void handle(NotificationCommand command) {
        if (sent.existsByCommandId(command.commandId())) {
            return;                                                  // duplicate delivery: already sent
        }
        sender.send(command.recipient(), command.template(), command.variables(),
                command.commandId().toString());                     // provider idempotency key
        sent.save(SentNotification.of(command));
    }
}
```

The listener stays thin: deduplicate, delegate, record. Exceptions propagate to the container, which applies the retry and dead-letter configuration (sections 2.16, 2.19).

### Key takeaways

- Commands carry IDs for deduplication, correlation IDs for tracing, and routing information.
- Producers confirm every publish; consumers deduplicate, delegate and record.
- Keep listeners thin; let the container handle acknowledgments and errors.

---

## 2.11 Message Listeners with @RabbitListener

**Learning objectives**

- Use `@RabbitListener` attributes and method signatures effectively.
- Declare queues and bindings inline, handle several types in one class, and reply.
- Control listeners at runtime.

### Method signatures

```java
@RabbitListener(queues = "notifications.email")
public void handle(NotificationCommand command,                          // converted payload
                   @Header(AmqpHeaders.MESSAGE_ID) String messageId,
                   @Header(name = "x-correlation-id", required = false) String correlationId,
                   @Header(AmqpHeaders.REDELIVERED) boolean redelivered,
                   Message raw) {                                         // full AMQP message if needed
    ...
}
```

| Parameter | Gives you |
| --- | --- |
| A POJO or record | The converted payload |
| `@Payload` | Explicitly marks the payload (needed with validation or several parameters) |
| `@Header("name")` / `@Headers Map<String,Object>` | One or all headers |
| `org.springframework.amqp.core.Message` | Raw body and `MessageProperties` |
| `org.springframework.messaging.Message<T>` | Payload plus headers, Spring Messaging style |
| `com.rabbitmq.client.Channel` | The channel, for manual acknowledgment (section 2.14) |

### Key attributes

| Attribute | Use |
| --- | --- |
| `queues` / `queuesToDeclare` / `bindings` | Which queues to consume; optionally declare them |
| `id` | Container ID, for runtime control and metrics |
| `concurrency` | `"2-8"` overrides the factory's min-max consumers |
| `containerFactory` | Use a specific container factory (different prefetch, converter, retry) |
| `ackMode` | Override the acknowledge mode for this listener |
| `exclusive` | Exclusive consumer: only one consumer on the queue |
| `autoStartup` | `"false"` to start manually |
| `errorHandler` | Bean name of a `RabbitListenerErrorHandler` |
| `priority` | Consumer priority: higher-priority consumers get messages first |

### Declaring inline

```java
@RabbitListener(id = "smsWorker", bindings = @QueueBinding(
        value = @Queue(name = "notifications.sms", durable = "true",
                arguments = {
                    @Argument(name = "x-queue-type", value = "quorum"),
                    @Argument(name = "x-dead-letter-exchange", value = "notifications.dlx"),
                    @Argument(name = "x-dead-letter-routing-key", value = "notifications.sms")
                }),
        exchange = @Exchange(name = "notifications", type = ExchangeTypes.TOPIC),
        key = "sms.#"))
public void handleSms(NotificationCommand command) { ... }
```

Inline declarations are convenient for small services. For anything with dead lettering and several queues, central `Declarables` configuration (section 2.12) is easier to read and review.

### Several message types in one queue

```java
@Component
@RabbitListener(queues = "notifications.admin")
public class AdminCommandsListener {

    @RabbitHandler
    public void resend(ResendNotificationCommand command) { ... }

    @RabbitHandler
    public void cancel(CancelNotificationCommand command) { ... }

    @RabbitHandler(isDefault = true)
    public void unknown(Object other) {
        throw new AmqpRejectAndDontRequeueException("Unsupported command: " + other.getClass());
    }
}
```

The converter must know the concrete type (from the type header and type mapping, section 2.13) for dispatch to work.

### Validation

```java
@Configuration
public class RabbitValidationConfig implements RabbitListenerConfigurer {

    private final LocalValidatorFactoryBean validator;

    public RabbitValidationConfig(LocalValidatorFactoryBean validator) { this.validator = validator; }

    @Override
    public void configureRabbitListeners(RabbitListenerEndpointRegistrar registrar) {
        registrar.setValidator(validator);
    }
}

@RabbitListener(queues = "notifications.email")
public void handle(@Payload @Valid NotificationCommand command) { ... }
```

A validation failure throws `MethodArgumentNotValidException`; treat it as a poison message (section 2.19).

### Replies

```java
@RabbitListener(queues = "reports.requests")
@SendTo("reports.replies")                 // used when the request has no replyTo property
public ReportResult generate(ReportRequest request) {
    return reports.build(request);
}
```

### Runtime control

Stop consuming during a downstream outage, and resume later, without restarting:

```java
@Component
public class EmailProviderOutageHandler {

    private final RabbitListenerEndpointRegistry registry;

    public EmailProviderOutageHandler(RabbitListenerEndpointRegistry registry) { this.registry = registry; }

    public void pauseEmail()  { registry.getListenerContainer("emailWorker").stop(); }
    public void resumeEmail() { registry.getListenerContainer("emailWorker").start(); }
}
```

Combined with a circuit breaker on the email provider (fault-tolerance guide, section 2.12), you can stop the container when the breaker opens and start it when it closes: messages wait safely in the queue instead of being retried into a dead provider.

### Key takeaways

- Listener methods receive converted payloads plus headers, raw messages or the channel.
- Use `id` for control, `concurrency` and `containerFactory` for tuning, `@RabbitHandler` for several types.
- Pause and resume containers through the registry during downstream outages.

---

## 2.12 Queue and Exchange Configuration

**Learning objectives**

- Declare a complete topology with `Declarables`.
- Configure quorum queues, dead lettering and limits.
- Avoid and resolve declaration conflicts.

### Notification Service topology

```java
package com.shopsphere.notification.messaging.config;

@Configuration
public class NotificationTopology {

    public static final String EXCHANGE = "notifications";
    public static final String DLX = "notifications.dlx";

    @Bean
    Declarables notificationDeclarables() {
        TopicExchange notifications = ExchangeBuilder.topicExchange(EXCHANGE).durable(true)
                .alternate("notifications.unrouted").build();
        DirectExchange dlx = ExchangeBuilder.directExchange(DLX).durable(true).build();
        FanoutExchange unrouted = ExchangeBuilder.fanoutExchange("notifications.unrouted").durable(true).build();

        Queue email = workQueue("notifications.email");
        Queue sms = workQueue("notifications.sms");
        Queue push = workQueue("notifications.push");

        Queue emailDlq = QueueBuilder.durable("notifications.email.dlq").quorum().build();
        Queue smsDlq = QueueBuilder.durable("notifications.sms.dlq").quorum().build();
        Queue pushDlq = QueueBuilder.durable("notifications.push.dlq").quorum().build();
        Queue unroutedQueue = QueueBuilder.durable("notifications.unrouted").quorum().build();

        return new Declarables(
                notifications, dlx, unrouted,
                email, sms, push, emailDlq, smsDlq, pushDlq, unroutedQueue,
                BindingBuilder.bind(email).to(notifications).with("email.#"),
                BindingBuilder.bind(sms).to(notifications).with("sms.#"),
                BindingBuilder.bind(push).to(notifications).with("push.#"),
                BindingBuilder.bind(emailDlq).to(dlx).with("notifications.email"),
                BindingBuilder.bind(smsDlq).to(dlx).with("notifications.sms"),
                BindingBuilder.bind(pushDlq).to(dlx).with("notifications.push"),
                BindingBuilder.bind(unroutedQueue).to(unrouted));
    }

    private static Queue workQueue(String name) {
        return QueueBuilder.durable(name)
                .quorum()                                     // replicated, durable
                .deadLetterExchange(DLX)
                .deadLetterRoutingKey(name)                   // each queue's dead letters go to its own DLQ
                .deliveryLimit(10)                            // poison message protection
                .build();
    }
}
```

```mermaid
flowchart LR
    X((notifications<br/>topic)) -->|email.#| E[(notifications.email)]
    X -->|sms.#| S[(notifications.sms)]
    X -->|push.#| P[(notifications.push)]
    X -. unroutable .-> U((notifications.unrouted)) --> UQ[(notifications.unrouted)]
    E -. rejected / delivery limit .-> D((notifications.dlx))
    S -.-> D
    P -.-> D
    D -->|notifications.email| ED[(notifications.email.dlq)]
    D -->|notifications.sms| SD[(notifications.sms.dlq)]
    D -->|notifications.push| PD[(notifications.push.dlq)]
```

`RabbitAdmin` declares everything in the `Declarables` bean when the first connection opens, and again after any reconnection, so a queue deleted by mistake reappears.

### Useful `QueueBuilder` options

| Builder method | Argument |
| --- | --- |
| `.quorum()` / `.stream()` | `x-queue-type` |
| `.deadLetterExchange(..)`, `.deadLetterRoutingKey(..)` | `x-dead-letter-exchange`, `x-dead-letter-routing-key` |
| `.deliveryLimit(n)` | `x-delivery-limit` (quorum) |
| `.ttl(ms)` | `x-message-ttl` |
| `.maxLength(n)`, `.overflow(Overflow.rejectPublish)` | `x-max-length`, `x-overflow` |
| `.singleActiveConsumer()` | `x-single-active-consumer` |
| `.withArgument(name, value)` | Anything else, such as delayed retry arguments |

### Declaration conflicts

Declaring an existing queue with **different** arguments fails with `PRECONDITION_FAILED - inequivalent arg`. The channel closes, and the application logs errors on every reconnect. To change a queue's arguments:

1. Prefer changing it through a **policy** (limits, dead lettering, delivery limit, delayed retries) where possible.
2. Otherwise create a new queue (`notifications.email.v2`), bind it, move consumers, drain the old one, delete it.

Setting `RabbitAdmin.setIgnoreDeclarationExceptions(true)` lets the application start despite conflicts; use it only as a temporary measure, because the running queue no longer matches what the code expects.

### Key takeaways

- Group a service's topology in one `Declarables` bean: exchanges, quorum queues, DLQs, bindings.
- Give each work queue its own dead letter queue and a delivery limit.
- Arguments are fixed at declaration; use policies for things that change.

---

## 2.13 Message Conversion and Serialization

**Learning objectives**

- Configure JSON conversion with Jackson 3.
- Decouple producer and consumer classes with logical type mapping.
- Handle content types, compression and conversion failures.

### The default and why to replace it

Without configuration, Spring AMQP uses `SimpleMessageConverter`: strings and byte arrays as-is, and Java serialization for `Serializable` objects. Java serialization is insecure and couples every consumer to the producer's classes. Replace it with JSON.

### JSON with Jackson 3

```java
@Configuration
public class RabbitConversionConfig {

    @Bean
    MessageConverter jacksonMessageConverter(JsonMapper jsonMapper) {        // Boot's auto-configured mapper
        JacksonJsonMessageConverter converter = new JacksonJsonMessageConverter(jsonMapper);
        DefaultJacksonJavaTypeMapper typeMapper = new DefaultJacksonJavaTypeMapper();
        typeMapper.setIdClassMapping(Map.of(
                "notificationCommand", NotificationCommand.class,
                "resendNotificationCommand", ResendNotificationCommand.class));
        typeMapper.setTrustedPackages("com.shopsphere.notification.messaging");
        converter.setJavaTypeMapper(typeMapper);
        return converter;
    }
}
```

Spring Boot applies this bean to the `RabbitTemplate` and to listener containers automatically. On Spring Boot 3 (Jackson 2), use `Jackson2JsonMessageConverter` and `DefaultJackson2JavaTypeMapper`; both are deprecated for removal in Spring AMQP 4.

### Type information

When the converter writes a message, it adds a `__TypeId__` header. Without a mapping, that header holds the full class name, so the consumer needs a class with that exact name. With `setIdClassMapping`, the header holds a logical ID (`notificationCommand`) and each side maps it to its own class.

| Scenario | Configuration |
| --- | --- |
| Producer and consumer share class names (same service) | Default; set trusted packages |
| Different services, own classes | Logical ID mapping on both sides (**recommended**) |
| Consumer ignores the header and uses the listener parameter type | `typeMapper.setTypePrecedence(TypePrecedence.INFERRED)` |
| Non-Spring producer (no type header) | Inferred type from the listener parameter |

### Content type and charset

The converter sets `content_type: application/json` and `content_encoding: UTF-8`. Consumers in other languages rely on these; do not override them with inconsistent values.

### Compression

For large payloads (templates with embedded content, reports), compress on publish and decompress on receive:

```java
@Bean
RabbitTemplateCustomizer compression() {
    return template -> template.setBeforePublishPostProcessors(new GZipPostProcessor());
}

@Bean
SimpleRabbitListenerContainerFactory rabbitListenerContainerFactory(
        SimpleRabbitListenerContainerFactoryConfigurer configurer, ConnectionFactory connectionFactory) {
    SimpleRabbitListenerContainerFactory factory = new SimpleRabbitListenerContainerFactory();
    configurer.configure(factory, connectionFactory);
    factory.setAfterReceivePostProcessors(new GUnzipPostProcessor());    // decompress before conversion
    return factory;
}
```

Better still: keep messages small. Store large content elsewhere (object storage) and send a reference.

### Conversion failures

If a body cannot be converted, the container throws a `MessageConversionException`. Spring AMQP's default error handler treats conversion errors as **fatal**: the message is rejected without requeue, so it goes to the DLQ if one is configured, instead of looping forever. Make sure every queue has a dead letter exchange, or such messages are dropped.

### Key takeaways

- Replace the default converter with `JacksonJsonMessageConverter` (Jackson 3) as a bean.
- Use logical type IDs and trusted packages; never rely on Java serialization.
- Conversion failures are fatal and rejected; give every queue a dead letter exchange.

---

## 2.14 Acknowledgment Modes

**Learning objectives**

- Explain `NONE`, `AUTO` and `MANUAL` acknowledgment.
- Implement manual acknowledgment correctly.
- Understand requeue behavior, special exceptions and consumer timeouts.

### Modes

| Mode | Broker behavior | Spring behavior | Risk | Use |
| --- | --- | --- | --- | --- |
| `NONE` | Broker considers a message acknowledged when sent (autoAck) | Nothing to do | Messages lost if the consumer crashes or throws | Disposable data only |
| `AUTO` (default) | Waits for ack | Acks when the listener returns; nacks when it throws | Duplicates if the consumer crashes after processing | **Default** |
| `MANUAL` | Waits for ack | Your code calls `basicAck`/`basicNack` | Forgotten acks: messages stay unacked, blocking prefetch | Async processing, batching |

### What happens on an exception in `AUTO`

```mermaid
flowchart TD
    E[Listener throws] --> R{Retry enabled?}
    R -->|yes| RT[Retry in place with backoff<br/>section 2.16]
    RT -->|retries exhausted| REC[MessageRecoverer<br/>default: reject without requeue]
    R -->|no| T{Exception type}
    T -->|AmqpRejectAndDontRequeueException<br/>or fatal (conversion, validation)| REJ[reject, requeue=false<br/>→ DLX or dropped]
    T -->|ImmediateRequeueAmqpException| RQ[reject, requeue=true]
    T -->|other| D{default-requeue-rejected}
    D -->|true (Spring default)| RQ
    D -->|false| REJ
    REC --> REJ
```

Spring's default (`default-requeue-rejected: true`) requeues failed messages to the front of the queue, which can create a tight redelivery loop. Quorum queues stop it at the delivery limit, but set `default-requeue-rejected: false` and rely on retries plus dead lettering instead.

| Exception | Effect |
| --- | --- |
| `AmqpRejectAndDontRequeueException` | Reject without requeue (dead-letter), even if requeue is the default |
| `ImmediateRequeueAmqpException` | Requeue immediately, even if retries would apply |
| `ListenerExecutionFailedException` | Wrapper Spring throws around your exception |

### Manual acknowledgment

```java
@RabbitListener(queues = "notifications.email", ackMode = "MANUAL")
public void handle(NotificationCommand command, Channel channel,
                   @Header(AmqpHeaders.DELIVERY_TAG) long deliveryTag) throws IOException {
    try {
        emailService.send(command);
        channel.basicAck(deliveryTag, false);                         // false: only this message
    } catch (TransientEmailException ex) {
        channel.basicNack(deliveryTag, false, true);                  // requeue (counts toward delivery limit)
    } catch (Exception ex) {
        channel.basicNack(deliveryTag, false, false);                 // dead-letter
    }
}
```

Rules for manual mode:

- **Every delivery must be acked or nacked exactly once**, on the same channel, or it stays unacked until the channel closes.
- The `multiple=true` flag acknowledges all deliveries up to this tag; useful for batches, dangerous by accident.
- Do not ack from another thread after the container has moved on unless you understand channel thread-safety; Spring's `Channel` wrapper serializes access, but deferred acks still need care.

### Consumer timeouts

RabbitMQ closes a channel if a delivery stays unacknowledged longer than the **consumer timeout** (30 minutes by default, set with `consumer_timeout` in `rabbitmq.conf`). Quorum queues in 4.3+ also support per-queue consumer timeouts. Long-running jobs must either finish within the timeout or be redesigned (acknowledge on receipt and track progress elsewhere).

### Key takeaways

- Use `AUTO`: ack on return, nack on exception.
- Set `default-requeue-rejected: false` and use retries plus DLQs instead of requeue loops.
- In `MANUAL` mode, ack or nack every delivery exactly once; watch the consumer timeout.

---

## 2.15 Durable Queues and Persistent Messages

**Learning objectives**

- Know what each durability setting protects against.
- Configure end-to-end durability in Spring AMQP.

### Layers of durability

| Setting | Protects against | Without it |
| --- | --- | --- |
| Durable exchange | Broker restart removing the exchange | Publishes fail after restart |
| Durable queue | Broker restart removing the queue definition | Queue and messages gone |
| Persistent message (`delivery_mode=2`) | Broker restart losing classic queue contents | Messages in classic queues lost on restart |
| Quorum queue | Loss of a node | Messages on that node's queue unavailable or lost |
| Publisher confirms | Silent loss between publish and storage | Producer believes failed messages were sent |
| Consumer acks after processing | Consumer crash mid-processing | Messages lost on crash |
| Outbox (section 4.4) | Application crash between database commit and publish | Committed changes never announced |

**Quorum queues are always durable and persist every message**, regardless of the message's delivery mode. Classic queues need both a durable queue and persistent messages.

### What survives what

| Event | Classic durable queue, persistent messages | Quorum queue (3 replicas) |
| --- | --- | --- |
| Broker process restart | ✓ | ✓ |
| Disk loss on one node | ✗ | ✓ |
| One node down | Queue unavailable until it returns | ✓ (new leader) |
| Two of three nodes down | Unavailable | Unavailable (no majority), no loss |

### Spring AMQP settings

```java
// Durable quorum queue
Queue email = QueueBuilder.durable("notifications.email").quorum().build();

// Messages from convertAndSend are PERSISTENT by default; set explicitly when building raw messages
Message message = MessageBuilder.withBody(bytes)
        .setDeliveryMode(MessageDeliveryMode.PERSISTENT)
        .build();
```

```yaml
spring:
  rabbitmq:
    publisher-confirm-type: correlated     # know the message is stored (and replicated)
    listener:
      simple:
        acknowledge-mode: auto             # ack after processing
```

### Costs

Durability costs latency and throughput: quorum queues write to disk and replicate before confirming. For truly disposable messages (cache invalidation hints, live UI updates), a non-durable classic queue is a reasonable choice. Decide per queue.

### Key takeaways

- End-to-end durability needs durable topology, persistence, replication, confirms and acks after processing.
- Quorum queues persist and replicate every message.
- Spend durability where data matters; use transient queues only for disposable messages.

---

## 2.16 Message Retry and Dead Letter Exchanges

**Learning objectives**

- Configure in-process retries with a recoverer that preserves failure details.
- Use quorum queue delivery limits and native delayed retries.
- Build a DLQ replay tool.

### Three retry mechanisms

| Mechanism | Where the delay happens | Survives restart | Blocks the consumer | Use |
| --- | --- | --- | --- | --- |
| Spring listener retry | In the consumer thread | No | Yes | Short transient errors (up to a few seconds) |
| Quorum queue delayed retry (4.3+) | Inside the queue | Yes | No | Longer backoff without extra queues |
| TTL + DLX retry queues | In separate queues | Yes | No | Brokers older than 4.3; fixed delay tiers |

### 1. Spring listener retry, then dead letter

```yaml
spring:
  rabbitmq:
    listener:
      simple:
        default-requeue-rejected: false
        retry:
          enabled: true
          max-attempts: 3                  # total attempts, including the first
          initial-interval: 500ms
          multiplier: 2
          max-interval: 5s
```

When retries are exhausted, the configured `MessageRecoverer` decides. The default rejects without requeue, so the queue's DLX receives the message, but with little information about why. `RepublishMessageRecoverer` publishes it to a dead letter exchange **with the exception details in headers**; Spring Boot uses it if you define it as a bean:

```java
@Bean
MessageRecoverer notificationRecoverer(RabbitTemplate rabbit) {
    return new RepublishMessageRecoverer(rabbit, "notifications.dlx", "notifications.retries-exhausted");
}
```

`RepublishMessageRecoverer` adds `x-exception-message`, `x-exception-stacktrace`, `x-original-exchange` and `x-original-routingKey` headers, so whoever triages the DLQ sees why each message failed. With an error routing key, every exhausted message goes to one queue bound to that key (`notifications.retries-exhausted`). Without one, it republishes with `error.<original routing key>`. If you want a DLQ per work queue, give each queue's listener its own container factory with its own recoverer, or bind the DLX with `error.email.#`, `error.sms.#` patterns using a topic DLX.

Mark non-retryable exceptions so they skip retries:

```java
throw new AmqpRejectAndDontRequeueException("Invalid recipient address", cause);
```

### 2. Quorum queue delivery limit and delayed retries

Quorum queues count redeliveries. With `x-delivery-limit` (default 20), a message that has been returned more often is dead-lettered with reason `delivery_limit`. Since RabbitMQ 4.3, quorum queues can also **delay** returned messages before making them available again, with linear backoff:

```text
delay = min(delayed-retry-min × delivery-count, delayed-retry-max)
```

Configure it per queue with arguments, or (better) with a policy, so no application change is needed:

```bash
rabbitmqctl set_policy -p /shopsphere notifications-retry '^notifications\.(email|sms|push)$' \
  '{"delivery-limit": 10, "delayed-retry-type": "all", "delayed-retry-min": 5000, "delayed-retry-max": 300000}' \
  --apply-to quorum_queues
```

| Setting | Meaning |
| --- | --- |
| `delayed-retry-type` | `disabled` (default), `all`, `returned` or `failed`: which returned messages are delayed (the RabbitMQ quorum queue docs explain the difference between `returned` and `failed`) |
| `delayed-retry-min` | Delay per delivery attempt, in milliseconds |
| `delayed-retry-max` | Maximum delay |
| `delivery-limit` | After this many deliveries, dead-letter |

With the policy above, a failing email is retried after 5 s, 10 s, 15 s and so on, up to 5 minutes between attempts, and dead-lettered after 10 deliveries. The listener simply throws (with requeue) or nacks with requeue; the queue holds the message aside without blocking others.

```yaml
# For this pattern, let the broker drive retries
spring:
  rabbitmq:
    listener:
      simple:
        retry:
          enabled: false
        default-requeue-rejected: true      # requeue → delayed by the queue → dead-lettered at the limit
```

Throw `AmqpRejectAndDontRequeueException` for poison messages so they are dead-lettered immediately instead of using up the delivery limit.

### 3. TTL + DLX retry queues (pre-4.3)

```mermaid
flowchart LR
    W[(notifications.email)] -->|consumer rejects| RX((retry exchange))
    RX --> R1[(email.retry.30s<br/>TTL 30 s, DLX → main)]
    R1 -.expired.-> W
    W -->|after N attempts| D[(email.dlq)]
```

The consumer republishes failing messages to a retry queue with a TTL whose dead-letter exchange points back at the main queue, tracking the attempt count in a header. It works on any RabbitMQ version but needs extra queues and code. On 4.3+, prefer native delayed retries.

### The DLQ replay tool

```java
@RestController
@RequestMapping("/admin/dlq")
@PreAuthorize("hasRole('OPS')")
public class NotificationDlqController {

    private final RabbitTemplate rabbit;

    public NotificationDlqController(RabbitTemplate rabbit) { this.rabbit = rabbit; }

    @PostMapping("/{channel}/replay")
    public Map<String, Integer> replay(@PathVariable String channel, @RequestParam(defaultValue = "100") int max) {
        String dlq = "notifications." + channel + ".dlq";
        int replayed = 0, parked = 0;
        Message m;
        while (replayed + parked < max && (m = rabbit.receive(dlq, 1000)) != null) {
            MessageProperties props = m.getMessageProperties();
            int replays = Optional.ofNullable((Integer) props.getHeader("x-replays")).orElse(0);
            props.setHeader("x-replays", replays + 1);
            if (replays >= 3) {
                rabbit.send("", "notifications.parking-lot", m);        // stop replay loops
                parked++;
            } else {
                String routingKey = channel + ".replayed.normal";
                rabbit.send("notifications", routingKey, m);
                replayed++;
            }
        }
        return Map.of("replayed", replayed, "parked", parked);
    }
}
```

Replay is safe because workers deduplicate on `commandId`. Rate-limit replays of large DLQs, and fix the root cause first. To inspect dead-lettered messages without removing them, use the management UI's **Get messages** with the requeue option, or the HTTP API.

### Key takeaways

- In-process retries suit short blips; `RepublishMessageRecoverer` keeps failure details for the DLQ.
- Quorum queues' delivery limit and 4.3+ delayed retries give broker-side backoff with no extra queues.
- Dead-letter poison messages immediately, and replay DLQs in controlled batches after fixes.

---

## 2.17 Delayed Message Delivery

**Learning objectives**

- Schedule messages for future delivery with RabbitMQ 4.4 quorum queues.
- Know the alternatives for older brokers and very long delays.

### Use cases

| Use case | Delay |
| --- | --- |
| Cart reminder email | 1 hour after the cart was last updated |
| Re-check a pending PayFast payment | 15 minutes |
| Expire an unpaid order reservation | 30 minutes |
| Send a review request | 7 days after delivery |

### Native delayed messages (RabbitMQ 4.4+)

Since RabbitMQ 4.4, a producer can set `x-opt-delivery-time` (an **absolute** Unix timestamp in milliseconds) on a message published to a quorum queue. The queue stores it immediately, replicated, and makes it available to consumers only when that time arrives.

```java
@Component
public class CartReminderScheduler {

    private final RabbitTemplate rabbit;

    public CartReminderScheduler(RabbitTemplate rabbit) { this.rabbit = rabbit; }

    public void scheduleReminder(CartReminder reminder, Duration delay) {
        long deliverAt = Instant.now().plus(delay).toEpochMilli();
        rabbit.convertAndSend("notifications", "email.cart-reminder.normal", reminder, message -> {
            message.getMessageProperties().setHeader(MessageProperties.DELIVERY_TIME, deliverAt);   // "x-opt-delivery-time"
            message.getMessageProperties().setMessageId(reminder.reminderId().toString());
            return message;
        });
    }
}
```

Delayed messages count toward the queue's length limit and show in a separate "Delayed" column in the management UI. When the reminder is delivered, the consumer checks whether it is still relevant (the cart may have been checked out) before sending.

### Alternatives

| Approach | Works on | Pros | Cons |
| --- | --- | --- | --- |
| `x-opt-delivery-time` on quorum queues | RabbitMQ 4.4+ | Native, replicated, per-message delays | Requires 4.4 and quorum queues |
| Quorum queue delayed retries | 4.3+ | Native backoff for *redeliveries* | For retries, not first delivery |
| TTL queue + DLX | Any version | Simple, replicated with quorum queues | One queue per delay value; head-of-line: per-message TTLs only expire at the queue head |
| Delayed-message-exchange plugin | Discontinued upstream (a community fork exists) | Per-message delays | Single unreplicated copy; scaling limits; do not adopt for new work |
| Database + scheduler | Anything | Delays of days or months; easy cancellation and queries | More code; polling |

For delays of days (review requests), a database table of scheduled jobs with a `@Scheduled` poller (and ShedLock) is often clearer: you can query, cancel and reschedule them.

### Key takeaways

- On RabbitMQ 4.4+, set `x-opt-delivery-time` (absolute epoch milliseconds) on messages to quorum queues.
- Use TTL + DLX on older brokers; avoid the discontinued plugin for new work.
- Check relevance at delivery time, and use a database scheduler for very long or cancellable delays.

---

## 2.18 Prefetch and Consumer Concurrency

**Learning objectives**

- Explain prefetch and its effect on throughput, fairness and memory.
- Size prefetch and concurrency for ShopSphere workers.
- Understand the ordering implications.

### Prefetch

**Prefetch** (the QoS count) is the maximum number of unacknowledged messages the broker pushes to one consumer. Once a consumer holds that many unacked messages, the broker stops sending to it until it acknowledges some.

```mermaid
flowchart LR
    Q[(Queue: 1000 messages)] -->|"prefetch 20"| C1["Consumer 1<br/>holds ≤ 20 unacked"]
    Q -->|"prefetch 20"| C2["Consumer 2<br/>holds ≤ 20 unacked"]
```

| Prefetch | Throughput | Fairness across consumers | Memory | Redelivery on crash |
| --- | --- | --- | --- | --- |
| 1 | Low (round trip per message) | Perfect | Minimal | 1 message |
| 10 to 50 | Good | Good | Moderate | Up to prefetch |
| 250 (Spring default) | High for fast handlers | Poor if handlers are slow | Higher | Up to prefetch |
| Unlimited (0) | | Very poor: one consumer can take everything | Unbounded | Everything it held |

Rule of thumb: prefetch ≈ (throughput per consumer per second) × (round-trip latency in seconds) × 2, then adjust by measurement. For slow handlers (sending email: 200 ms each), keep it low (5 to 20) so work spreads across instances. For fast handlers (1 ms), higher values avoid idle time.

RabbitMQ 4.3 removed *global* QoS (a prefetch shared by all consumers on a channel); Spring AMQP uses per-consumer prefetch, which is unaffected.

### Concurrency

```yaml
spring:
  rabbitmq:
    listener:
      simple:
        prefetch: 10
        concurrency: 2          # consumers per listener at start
        max-concurrency: 8      # scale up under load
```

Total parallelism = instances × consumers per instance. Three Notification instances with `max-concurrency: 8` process up to 24 emails at once. Size that against the email provider's rate limit, not just your CPU.

The simple container adds consumers when messages keep arriving and removes idle ones; tune the triggers with `consecutiveActiveTrigger`, `consecutiveIdleTrigger` and `startConsumerMinInterval` on the factory if scaling is too eager or too slow.

### Ordering

With more than one consumer, or prefetch above 1 with failures and requeues, messages complete out of order. For a queue that needs strict order:

```java
Queue orderStatusUpdates = QueueBuilder.durable("notifications.order-status")
        .quorum()
        .singleActiveConsumer()     // only one consumer receives; others are hot standbys
        .build();
```

Run that listener with concurrency 1. For ordered *and* parallel processing, partition by key across several queues with a consistent-hash exchange, one consumer per queue.

### Per-listener factories

Different workloads need different settings. Define extra factories:

```java
@Bean
SimpleRabbitListenerContainerFactory slowWorkFactory(SimpleRabbitListenerContainerFactoryConfigurer configurer,
                                                     ConnectionFactory connectionFactory) {
    SimpleRabbitListenerContainerFactory factory = new SimpleRabbitListenerContainerFactory();
    configurer.configure(factory, connectionFactory);      // start from Boot's defaults
    factory.setPrefetchCount(2);
    factory.setConcurrentConsumers(1);
    factory.setMaxConcurrentConsumers(4);
    return factory;
}

@RabbitListener(queues = "reports.requests", containerFactory = "slowWorkFactory")
public void generate(ReportRequest request) { ... }
```

### Key takeaways

- Prefetch bounds unacked messages per consumer: low for slow handlers, higher for fast ones.
- Parallelism is instances × consumers; size it against downstream limits.
- For strict order, use single active consumer; for order plus parallelism, hash-partition across queues.

---

## 2.19 RabbitMQ Error Handling

**Learning objectives**

- Trace an error through Spring AMQP's handling chain.
- Handle errors in listeners, conversion, connections and publishing.
- Configure the error handlers for ShopSphere.

### The error chain on the consumer side

```mermaid
flowchart TD
    M[Message delivered] --> CV{Conversion OK?}
    CV -->|no| FATAL[Fatal: reject without requeue → DLX]
    CV -->|yes| L[Listener method]
    L -->|throws| LEH{RabbitListenerErrorHandler<br/>on this listener?}
    LEH -->|returns a value| REPLY[Reply sent / treated as success]
    LEH -->|rethrows or none| RI{Retry interceptor?}
    RI -->|attempts left| L
    RI -->|exhausted| REC[MessageRecoverer<br/>reject or republish]
    RI -->|no retry| CEH[Container ErrorHandler<br/>ConditionalRejectingErrorHandler]
    CEH -->|fatal exception| FATAL
    CEH -->|other| RQ{default-requeue-rejected}
    RQ -->|true| REQ[Requeue]
    RQ -->|false| FATAL
```

| Component | Scope | Typical use |
| --- | --- | --- |
| `RabbitListenerErrorHandler` | One listener | Translate an exception into a reply, or add context |
| Retry interceptor (Boot `retry.*` properties) | Container factory | In-process retries |
| `MessageRecoverer` | Container factory | What to do after retries: reject, republish with details |
| `ConditionalRejectingErrorHandler` | Container (default) | Decide fatal vs requeue; conversion and validation errors are fatal |
| `FatalExceptionStrategy` | Error handler | Customize which exceptions are fatal |

### Classifying exceptions as fatal

```java
@Bean
SimpleRabbitListenerContainerFactory rabbitListenerContainerFactory(
        SimpleRabbitListenerContainerFactoryConfigurer configurer, ConnectionFactory cf) {
    SimpleRabbitListenerContainerFactory factory = new SimpleRabbitListenerContainerFactory();
    configurer.configure(factory, cf);
    factory.setErrorHandler(new ConditionalRejectingErrorHandler(
            new ConditionalRejectingErrorHandler.DefaultExceptionStrategy() {
                @Override
                protected boolean isUserCauseFatal(Throwable cause) {
                    return cause instanceof InvalidRecipientException
                            || cause instanceof UnknownTemplateException;
                }
            }));
    return factory;
}
```

### Other failure points

| Failure | Behavior | What to do |
| --- | --- | --- |
| Broker unreachable at startup | Containers keep retrying the connection; the app starts | Health and readiness include `rabbit` only if the service cannot work without it |
| Queue missing at startup | By default fatal for the container (`missing-queues-fatal: true`) | Declare queues in the app, or relax for optional listeners |
| Connection lost while running | Spring AMQP reconnects and redeclares topology; unacked messages are redelivered | Idempotent consumers |
| Queue deleted while consuming | Consumer cancelled; the container tries to resubscribe | Alert; investigate |
| Memory or disk alarm | Publishing connections blocked | Monitor alarms; separate publisher connection |
| Publish nacked or unroutable | Confirm `nack` or return | Retry, alert, or keep in the outbox |
| Consumer timeout | Channel closed; message redelivered | Keep processing short, or redesign long jobs |

### Health indicator

Spring Boot registers a `rabbit` health indicator. Follow the fault-tolerance guide's rule (section 4.9): include it in readiness only for services whose core function needs RabbitMQ. A producer that publishes through an outbox keeps working without it.

### Key takeaways

- Errors flow through listener error handlers, retries, recoverers and the container error handler.
- Conversion and validation errors are fatal by default; add your own poison exceptions.
- Plan for broker outages, missing queues, alarms, nacks and consumer timeouts, and keep consumers idempotent.

---

## 2.20 Monitoring RabbitMQ

**Learning objectives**

- Collect broker metrics with the Prometheus plugin and client metrics with Micrometer.
- Trace messages across services.
- Build a dashboard and alerts for ShopSphere queues.

### Broker metrics

The `rabbitmq_prometheus` plugin exposes metrics on port 15692.

| Endpoint | Content | Cost |
| --- | --- | --- |
| `/metrics` | Aggregated across all queues and connections | Cheap; safe to scrape often |
| `/metrics/per-object` | One series per queue, connection, channel | Expensive with many objects |
| `/metrics/detailed?vhost=/shopsphere&family=queue_coarse_metrics` | Selected metric families, filtered | Middle ground for per-queue depth |

```yaml
# prometheus.yml
scrape_configs:
  - job_name: rabbitmq
    static_configs:
      - targets: ["rabbitmq:15692"]
  - job_name: rabbitmq-queues
    metrics_path: /metrics/detailed
    params:
      vhost: ["/shopsphere"]
      family: ["queue_coarse_metrics", "queue_consumer_count"]
    static_configs:
      - targets: ["rabbitmq:15692"]
```

| Question | Metric (aggregated or detailed) |
| --- | --- |
| Messages waiting | `rabbitmq_queue_messages_ready` / `rabbitmq_detailed_queue_messages_ready{queue=...}` |
| In progress | `rabbitmq_queue_messages_unacked` / `rabbitmq_detailed_queue_messages_unacked` |
| Consumers per queue | `rabbitmq_detailed_queue_consumers` |
| Publish and deliver rates | `rate(rabbitmq_global_messages_received_total[5m])`, `rate(rabbitmq_global_messages_delivered_total[5m])` |
| Redeliveries | `rate(rabbitmq_global_messages_redelivered_total[5m])` |
| Dead-lettered by reason | `rabbitmq_global_messages_dead_lettered_*_total` (for example `..._delivery_limit_total`) |
| Memory and disk alarms | `rabbitmq_alarms_memory_used_watermark`, `rabbitmq_alarms_free_disk_space_watermark` |
| Unroutable | `rabbitmq_global_messages_unroutable_dropped_total`, `..._returned_total` |

Metric names vary slightly between versions; confirm them on your broker's `/metrics` output. The RabbitMQ team publishes Grafana dashboards ("RabbitMQ-Overview", "RabbitMQ-Quorum-Queues-Raft") that work with these metrics.

### Client metrics

Spring Boot binds the RabbitMQ client's metrics to Micrometer automatically:

| Metric | Meaning |
| --- | --- |
| `rabbitmq_connections` | Open connections |
| `rabbitmq_published_total`, `rabbitmq_failed_to_publish_total` | Publishing outcomes |
| `rabbitmq_consumed_total`, `rabbitmq_acknowledged_total`, `rabbitmq_rejected_total` | Consuming outcomes |

Add listener timing through observations (which also gives tracing):

```yaml
spring:
  rabbitmq:
    template:
      observation-enabled: true
    listener:
      simple:
        observation-enabled: true
```

With observations on and a tracer configured (observability guide, section 18), the trace context travels in message headers: a trace that starts at the gateway continues through Kafka, Notification Service and RabbitMQ to the email worker.

### Dashboard

| Row | Panels |
| --- | --- |
| Backlog | Ready and unacked messages per queue; DLQ depth per queue |
| Throughput | Publish, deliver and ack rates; redelivery rate |
| Consumers | Consumers per queue; consumer utilization |
| Health | Memory and disk alarms; connections; node status |
| Application | Listener processing time (p95) per listener; failed publishes; rejected messages |

### Alerts

```yaml
groups:
  - name: rabbitmq
    rules:
      - alert: RabbitMqDlqNotEmpty
        expr: max by (queue) (rabbitmq_detailed_queue_messages{queue=~".*\\.dlq"}) > 0
        for: 5m
        labels: { severity: warning }
        annotations:
          summary: "Dead letter queue {{ $labels.queue }} has messages"

      - alert: RabbitMqQueueBacklogGrowing
        expr: deriv(rabbitmq_detailed_queue_messages_ready{queue=~"notifications\\..*"}[10m]) > 5
        for: 15m
        labels: { severity: warning }
        annotations:
          summary: "Backlog on {{ $labels.queue }} keeps growing"

      - alert: RabbitMqNoConsumers
        expr: rabbitmq_detailed_queue_consumers{queue=~"notifications\\.(email|sms|push)"} == 0
        for: 5m
        labels: { severity: critical }
        annotations:
          summary: "No consumers on {{ $labels.queue }}"

      - alert: RabbitMqResourceAlarm
        expr: max(rabbitmq_alarms_memory_used_watermark) > 0 or max(rabbitmq_alarms_free_disk_space_watermark) > 0
        for: 1m
        labels: { severity: critical }
        annotations:
          summary: "RabbitMQ resource alarm: publishers are blocked"
```

### Key takeaways

- Scrape aggregated metrics broadly and per-queue metrics selectively through the detailed endpoint.
- Combine broker metrics with Spring's client metrics and observations for tracing.
- Alert on DLQ depth, growing backlogs, missing consumers and resource alarms.

---

# Part 3: Apache Kafka with Spring Boot

## 3.1 Introduction to Apache Kafka

**Learning objectives**

- Describe Kafka as a distributed, partitioned, replicated log.
- Know its main use cases and what the Kafka 4 series changed.
- Decide what ShopSphere puts in Kafka.

### What Kafka is

Apache Kafka is a distributed event streaming platform, created at LinkedIn around 2010 and open-sourced through the Apache Software Foundation. At its core it is a **log**: an append-only, ordered, durable sequence of records, split into partitions and replicated across brokers. Producers append records; consumers read them by position (offset) and can re-read them at any time while they are retained.

```mermaid
flowchart LR
    P[Producers] -->|append| L["Partition 0: [0][1][2][3][4][5][6] ← new records"]
    L -->|"group A reads at offset 3"| A[Consumer group A]
    L -->|"group B reads at offset 6"| B[Consumer group B]
    L -->|"group C replays from 0"| C[Consumer group C]
```

Reading does not remove records. Each consumer group keeps its own position, so many independent consumers read the same stream, and a new consumer can start from the beginning.

### Use cases

| Use case | Example in ShopSphere |
| --- | --- |
| Event-driven microservices | `OrderCreated` triggers Inventory, Payment, Notification |
| Event sourcing and audit | Full history of every order's events |
| Read models and CQRS | Order history and search built from events |
| Stream processing | Revenue per minute, low-stock alerts (Kafka Streams) |
| Data integration | Change data capture from databases (Debezium) into Kafka |
| Log and metrics pipelines | High-volume telemetry |

### Kafka 4

| Change | Effect |
| --- | --- |
| **KRaft only** (4.0) | ZooKeeper is gone; Kafka manages its own metadata with a Raft-based controller quorum |
| New consumer group protocol, KIP-848 (GA in 4.0) | Rebalances coordinated by the broker, incremental, much less disruptive |
| Queues for Kafka, KIP-932: share groups (production-ready in 4.2) | Several consumers can share one partition with per-record acknowledgment, for queue-style work |
| Kafka Streams dead letter queue, KIP-1034 (4.2) | Built-in DLQ handling for Streams applications |

Spring for Apache Kafka 4.0 moved to the Kafka 4 client, removed all ZooKeeper-related features, and supports the new consumer rebalance protocol.

### Kafka vs RabbitMQ in one table

| | Kafka | RabbitMQ |
| --- | --- | --- |
| Model | Partitioned log; consumers track offsets | Queues; broker tracks deliveries |
| Retention | Time or size based, independent of consumption | Until acknowledged |
| Replay | Yes | Streams only |
| Ordering | Per partition, strong | Per queue, weakened by concurrency and requeues |
| Routing | Topics and keys | Exchanges, bindings, headers |
| Per-message retry and delay | Retry topics | Native in quorum queues |
| Throughput | Very high | High |
| Stream processing | Kafka Streams | No |

### In ShopSphere

Kafka carries every **domain event** between services: user, order, inventory and payment events. Those events are durable, ordered per entity, consumed by several services, and replayable to rebuild read models.

### Key takeaways

- Kafka is a replicated, partitioned, append-only log; reading does not delete.
- Each consumer group keeps its own offset, so many consumers read and replay independently.
- Kafka 4 is KRaft-only, with a new rebalance protocol and production-ready share groups.

---

## 3.2 Kafka Architecture

**Learning objectives**

- Name every component in a Kafka deployment and its role.
- Follow the write and read paths.
- Understand how data is stored on disk.

### Components

```mermaid
flowchart TB
    subgraph clients["Clients"]
        PR[Producer<br/>order-service]
        CG1[Consumer group<br/>inventory-service]
        CG2[Consumer group<br/>notification-service]
    end
    subgraph cluster["Kafka cluster (KRaft)"]
        subgraph ctrl["Controller quorum"]
            C1[controller 1<br/>active]
            C2[controller 2]
            C3[controller 3]
        end
        subgraph brokers["Brokers"]
            B1["broker 1<br/>P0 leader · P1 follower"]
            B2["broker 2<br/>P1 leader · P2 follower"]
            B3["broker 3<br/>P2 leader · P0 follower"]
        end
        ctrl -->|metadata log| brokers
    end
    PR -->|"write to partition leader"| B1
    B1 -->|replicate| B3
    CG1 -->|fetch| B1
    CG1 -->|fetch| B2
    CG2 -->|fetch| B3
```

| Component | Role |
| --- | --- |
| **Broker** | Stores partitions, serves produce and fetch requests, replicates data |
| **Controller** | Manages cluster metadata: topics, partitions, leaders, configs. Controllers form a Raft quorum; one is active |
| **Topic** | A named stream of records, divided into partitions |
| **Partition** | An ordered, append-only log; the unit of parallelism and ordering |
| **Replica** | A copy of a partition on another broker; one replica is the **leader**, others are **followers** |
| **ISR** (in-sync replicas) | Replicas fully caught up with the leader; only these can become leader without data loss |
| **Producer** | Client that appends records to partitions |
| **Consumer group** | Set of consumers that share a topic's partitions; each partition goes to one member |
| **Group coordinator** | Broker that manages a group's membership, assignment and committed offsets |

### Write path

1. The producer asks for metadata: which broker leads each partition.
2. It picks a partition (by key hash, or spreading keyless records).
3. It batches records per partition and sends the batch to the leader.
4. The leader appends to its log; followers fetch and append.
5. With `acks=all`, the leader responds once all in-sync replicas have the batch.

### Read path

1. A consumer joins a group; the coordinator assigns it partitions.
2. It fetches records from each assigned partition's leader, starting at its committed offset.
3. It processes them and commits new offsets, stored in the internal `__consumer_offsets` topic.

### Storage

```mermaid
flowchart LR
    subgraph p0["shopsphere.order.events-0 (directory)"]
        S1["00000000000000000000.log<br/>+ .index + .timeindex"]
        S2["00000000000000052133.log<br/>+ indexes"]
        S3["00000000000000104876.log<br/>(active segment)"]
    end
```

- Each partition is a directory of **segment** files. New records go to the active segment; when it reaches `segment.bytes` or `segment.ms`, a new one starts.
- Index files map offsets and timestamps to file positions for fast seeks.
- **Retention** deletes whole old segments (`cleanup.policy=delete`) or keeps the latest record per key (`cleanup.policy=compact`).
- Kafka relies on sequential disk I/O and the operating system's page cache, and sends data to consumers with zero-copy transfers. That is why it is fast on ordinary disks.

### Key takeaways

- Brokers store and serve partitions; a Raft controller quorum manages metadata.
- Each partition has one leader and followers; the ISR set guards against data loss.
- Partitions are directories of segment files with indexes; retention deletes or compacts segments.

---

## 3.3 Kafka Brokers and Clusters

**Learning objectives**

- Explain KRaft roles and controller quorums.
- Describe leader election and what happens when a broker fails.
- Know the essential broker settings for a reliable cluster.

### KRaft roles

| Role (`process.roles`) | Does | Use |
| --- | --- | --- |
| `broker` | Stores data, serves clients | Data nodes in larger clusters |
| `controller` | Votes in the metadata quorum, manages metadata | Dedicated controllers in production |
| `broker,controller` (combined) | Both | Development and small clusters |

The **controller quorum** (typically 3 or 5 controllers) keeps the cluster's metadata in a replicated log, `__cluster_metadata`. One controller is active; if it fails, another is elected. Brokers follow the metadata log to learn about topics, leaders and configuration changes.

### Broker failure

```mermaid
sequenceDiagram
    participant C as Active controller
    participant B1 as broker 1 (P0 leader)
    participant B3 as broker 3 (P0 follower, in ISR)
    participant P as Producer
    Note over B1: broker 1 crashes
    C->>C: heartbeat from broker 1 missing
    C->>B3: you are now leader of P0
    C-->>P: metadata update (via brokers)
    P->>B3: produce to P0
    Note over B3: no confirmed data lost:<br/>B3 was in sync
```

If the failed broker returns, it catches up as a follower and rejoins the ISR. With `unclean.leader.election.enable=false` (the default), Kafka never elects a leader that was out of sync, so it prefers being unavailable to losing acknowledged data.

### Essential settings

| Setting | Recommended | Why |
| --- | --- | --- |
| `default.replication.factor` | 3 | Survive one broker loss with room to spare |
| `min.insync.replicas` | 2 | With `acks=all`, a write needs 2 copies; one broker can fail without losing writes or data |
| `unclean.leader.election.enable` | false | Never lose acknowledged data |
| `auto.create.topics.enable` | false | Topics are created deliberately, with the right partitions and configs |
| `num.partitions` | Set per topic instead | Defaults lead to accidental configurations |
| `broker.rack` | Availability zone ID | Replicas spread across zones |
| `log.retention.hours` | Per topic | Retention is a business decision per stream |

### Sizing basics

- Start with 3 brokers (and 3 controllers, or combined nodes in small setups).
- Partition count across the cluster drives memory and recovery time; tens of thousands per cluster are fine with KRaft, but do not create partitions you do not need.
- Disk: write rate × retention × replication factor, plus headroom.

### Key takeaways

- KRaft nodes are brokers, controllers or both; a 3- or 5-member controller quorum manages metadata.
- Leaders move to in-sync followers when a broker fails; unclean election stays off.
- Replication factor 3 with `min.insync.replicas` 2 is the standard reliable configuration.

---

## 3.4 Topics and Partitions

**Learning objectives**

- Explain partitions, offsets and per-partition ordering.
- Choose a partition count and retention settings.
- Create ShopSphere's topics from Spring Boot.

### Partitions and offsets

A topic is split into partitions. Each record in a partition gets a sequential **offset**. Order is guaranteed **within** a partition, never across partitions.

```mermaid
flowchart LR
    subgraph topic["shopsphere.order.events (3 partitions)"]
        P0["P0: [0 order-12 created][1 order-12 paid][2 order-99 created]..."]
        P1["P1: [0 order-7 created][1 order-7 cancelled]..."]
        P2["P2: [0 order-42 created][1 order-42 paid][2 order-42 confirmed]..."]
    end
```

All events for order 42 share the key `42`, so they land in the same partition, in order.

### Choosing the partition count

| Factor | Effect |
| --- | --- |
| Consumer parallelism | A group can have at most one active consumer per partition. Partitions ≥ peak consumer instances × threads |
| Throughput | Each partition handles a few MB/s comfortably; total throughput / per-partition throughput |
| Ordering | More partitions do not break per-key order, but changing the count **remaps keys** |
| Overhead | Each partition costs file handles, memory and recovery time |

Increasing partitions later is possible, but keys then hash to different partitions, breaking per-key ordering across the change. **Choose generously up front**: for ShopSphere's event topics, 6 to 12 partitions comfortably covers growth.

### Retention and cleanup

| Policy | Behavior | Use |
| --- | --- | --- |
| `delete` with `retention.ms` | Delete segments older than the retention time | Event streams: 7 to 30 days |
| `delete` with `retention.bytes` | Delete oldest segments beyond a size per partition | Bounded storage |
| `compact` | Keep at least the latest record per key; a `null` value (tombstone) deletes the key | Current state per key: product catalog, user profiles |
| `compact,delete` | Compaction plus a time limit | Latest state, but not forever |

### ShopSphere topics

| Topic | Partitions | Key | Retention | Cleanup |
| --- | --- | --- | --- | --- |
| `shopsphere.user.events` | 6 | `userId` | 30 days | delete |
| `shopsphere.order.events` | 12 | `orderId` | 30 days | delete |
| `shopsphere.inventory.events` | 6 | `orderId` (reservations) | 14 days | delete |
| `shopsphere.payment.events` | 6 | `orderId` | 30 days | delete |
| `shopsphere.product.catalog` | 6 | `sku` | forever | compact |
| `*.retry-N`, `*-dlt` | Same as source | Same | 14 days | delete |

### Creating topics from Spring Boot

```java
package com.shopsphere.order.messaging.config;

@Configuration
public class OrderTopics {

    @Bean
    NewTopic orderEvents() {
        return TopicBuilder.name("shopsphere.order.events")
                .partitions(12)
                .replicas(3)
                .config(TopicConfig.RETENTION_MS_CONFIG, String.valueOf(Duration.ofDays(30).toMillis()))
                .config(TopicConfig.MIN_IN_SYNC_REPLICAS_CONFIG, "2")
                .config(TopicConfig.CLEANUP_POLICY_CONFIG, TopicConfig.CLEANUP_POLICY_DELETE)
                .build();
    }
}
```

Spring Boot's `KafkaAdmin` creates missing `NewTopic` beans at startup and can add partitions, but it never deletes topics or reduces partitions. The **producing** service owns and declares its topics. In production, many teams create topics through infrastructure tooling (Terraform, Strimzi `KafkaTopic` resources) instead, and set `spring.kafka.admin.auto-create=false`.

### Topic naming

`<system>.<domain>.<type>` keeps topics discoverable: `shopsphere.order.events`, `shopsphere.product.catalog`. Avoid environment names in topic names when each environment has its own cluster.

### Key takeaways

- Order is per partition; keys route related records to the same partition.
- Choose partitions for peak parallelism up front; adding them later remaps keys.
- Use `delete` retention for event streams and `compact` for current state per key.

---

## 3.5 Producers and Consumers

**Learning objectives**

- Explain the internals of the Kafka producer and consumer clients.
- Understand batching, partitioning, polling and heartbeats.

### Producer internals

```mermaid
flowchart LR
    APP["send(record)"] --> SER[Serialize key and value]
    SER --> PART[Partitioner<br/>key hash or sticky]
    PART --> ACC["RecordAccumulator<br/>one batch per partition"]
    ACC -->|"batch full (batch.size)<br/>or linger.ms elapsed"| SND[Sender thread]
    SND -->|"produce request"| LEAD[Partition leader]
    LEAD -->|"response (per acks)"| SND
    SND --> CB[Complete future / callback]
```

- `send()` is **asynchronous**: it serializes, picks a partition, appends to a batch and returns a future immediately.
- A background sender thread sends batches when they fill (`batch.size`) or after `linger.ms`, whichever comes first.
- With `enable.idempotence=true`, each record batch carries a producer ID and sequence number, so the broker discards duplicates caused by producer retries and keeps order.
- If the accumulator is full (`buffer.memory`), `send()` blocks up to `max.block.ms`.

**Partitioning.** A record with a key goes to `hash(key) % partitions`. A record without a key goes to a partition chosen by the sticky partitioner, which fills one batch at a time for efficiency.

### Consumer internals

```mermaid
flowchart LR
    LOOP["poll() loop"] --> FETCH[Fetch records from<br/>assigned partition leaders]
    FETCH --> DES[Deserialize]
    DES --> PROC[Process records]
    PROC --> COMMIT[Commit offsets]
    COMMIT --> LOOP
    HB[Heartbeats to group coordinator] -.-> LOOP
```

- The consumer calls `poll()` repeatedly; each call returns up to `max.poll.records` records.
- If processing takes longer than `max.poll.interval.ms` between polls, the consumer is considered stuck and removed from the group, causing a rebalance.
- Heartbeats keep group membership alive; missing them for `session.timeout.ms` also triggers a rebalance.
- A `KafkaConsumer` is **not thread-safe**: one consumer per thread. Spring's containers manage this for you (section 3.10).

### Spring's role

You rarely use these clients directly. `KafkaTemplate` wraps the producer (shared, thread-safe), and listener containers run the poll loop, deserialize, invoke your `@KafkaListener` method, commit offsets and handle errors.

### Key takeaways

- Producers batch per partition and send asynchronously; idempotence removes retry duplicates.
- Consumers poll in a loop, process, commit, and must poll again within `max.poll.interval.ms`.
- Spring wraps both: `KafkaTemplate` for producing, listener containers for consuming.

---

## 3.6 Consumer Groups

**Learning objectives**

- Explain how partitions are assigned within a group.
- Describe rebalancing, its costs, and the new consumer protocol.
- Use static membership, and know when share groups fit.

### Assignment

Each partition of a subscribed topic is assigned to exactly one consumer in the group. Consumers beyond the partition count sit idle.

```mermaid
flowchart LR
    subgraph t["shopsphere.order.events (6 partitions)"]
        P0[P0]; P1[P1]; P2[P2]; P3[P3]; P4[P4]; P5[P5]
    end
    subgraph g["group: inventory-service"]
        C1[instance 1]
        C2[instance 2]
        C3[instance 3]
    end
    P0 --> C1
    P1 --> C1
    P2 --> C2
    P3 --> C2
    P4 --> C3
    P5 --> C3
```

| Instances × concurrency | Partitions | Result |
| --- | --- | --- |
| 3 | 6 | 2 partitions each |
| 6 | 6 | 1 each: maximum parallelism |
| 8 | 6 | 2 consumers idle |

### Rebalancing

A **rebalance** reassigns partitions when members join, leave, crash or fail to poll in time, or when partitions are added.

| Protocol | How | Impact |
| --- | --- | --- |
| Classic, eager | Every member revokes all partitions, then all get new assignments | Whole group stops briefly |
| Classic, cooperative (`CooperativeStickyAssignor`) | Only partitions that move are revoked | Much less disruption |
| **New consumer protocol (KIP-848)** | The broker computes assignments and moves partitions incrementally; members reconcile without a global sync barrier | Least disruption; GA since Kafka 4.0 |

Enable the new protocol on the consumer:

```yaml
spring:
  kafka:
    consumer:
      properties:
        group.protocol: consumer        # "classic" is the long-standing protocol
```

With the new protocol, assignment strategy is configured on the broker side (`group.remote.assignor`), and some classic consumer settings no longer apply; check the Kafka upgrade notes before switching existing groups.

**Causes of unwanted rebalances:**

| Cause | Fix |
| --- | --- |
| Processing a batch takes longer than `max.poll.interval.ms` | Smaller `max.poll.records`, faster handlers, or a longer interval |
| Rolling restarts: every restart leaves and rejoins | Static membership (below) |
| Long GC pauses | Heap tuning |
| Frequent autoscaling | Scale less often; use the new protocol |

### Static membership

Give each instance a stable ID so a quick restart does not trigger a rebalance:

```yaml
spring:
  kafka:
    consumer:
      properties:
        group.instance.id: ${HOSTNAME}     # stable per pod, e.g. a StatefulSet pod name
        session.timeout.ms: 45000          # partitions wait this long for the member to return
```

The trade-off: if the instance does not come back, its partitions are unprocessed until the session timeout expires.

### One group per service

Each service uses its own `group.id` (usually its application name). Two different services must **never** share a group, or each would see only part of the events.

### Share groups (Queues for Kafka)

Classic consumer groups assign whole partitions, so parallelism is capped at the partition count and ordering is per partition. **Share groups** (KIP-932, production-ready in Kafka 4.2) let many consumers read the *same* partitions cooperatively, acknowledging individual records, with delivery counts that support automatic handling of unprocessable records. They suit work-queue workloads in Kafka: highly parallel processing where per-key order does not matter. Recent Spring for Apache Kafka versions are adding share consumer support; check the reference documentation for your version. ShopSphere uses RabbitMQ for its work queues, so classic groups remain the right model for its event streams.

### Key takeaways

- Each partition goes to one consumer in a group; parallelism is capped by partition count.
- Rebalances pause processing; cooperative assignment and the KIP-848 protocol minimize them.
- One group per service; static membership for smooth restarts; share groups for queue-like work.

---

## 3.7 Offsets and Offset Management

**Learning objectives**

- Explain committed offsets, lag and `auto.offset.reset`.
- Relate commit timing to delivery guarantees.
- Inspect and reset offsets with the CLI.

### What a committed offset means

The committed offset for a partition is the offset of the **next record to read**. Committing 105 means records 0 to 104 are done. Offsets are stored in the internal `__consumer_offsets` topic, per group and partition.

```mermaid
flowchart LR
    subgraph p["Partition 3"]
        R1["100 ✓"] --- R2["101 ✓"] --- R3["102 ✓"] --- R4["103 processing"] --- R5["104"] --- R6["105"] --- R7["106 (end)"]
    end
    CO["committed offset: 103"] -.-> R4
    LAG["lag = log end (107) − committed (103) = 4"]
```

**Lag** = log end offset − committed offset. It is the key health signal for consumers: growing lag means the consumer is falling behind.

### `auto.offset.reset`

Applies when a group has **no committed offset** for a partition (new group, or offsets expired):

| Value | Starts at | Use |
| --- | --- | --- |
| `earliest` | Oldest retained record | New services that must process history |
| `latest` (Kafka default) | Only new records | Consumers that only care about the future |
| `none` | Throws an error | Strict setups where missing offsets are a bug |

ShopSphere uses `earliest`: a new consumer (say, Loyalty) processes all retained order events once.

### Commit timing and guarantees

| Commit | Crash after processing, before commit | Crash after commit, before processing |
| --- | --- | --- |
| After processing (Spring default) | Records reprocessed: **at-least-once** | Not possible |
| Before processing | Not possible | Records skipped: **at-most-once** |

Kafka's own auto-commit (`enable.auto.commit=true`) commits on a timer during `poll()`, regardless of whether your processing finished. Spring Boot sets `enable.auto.commit` to `false` and lets the container commit after records are processed (section 3.19).

### Offsets on the CLI

```bash
# Inside the Kafka container
/opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group inventory-service
# GROUP  TOPIC                     PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG  CONSUMER-ID ...

# Reset a group to replay the last 2 hours (group must be inactive: stop the consumers first)
/opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --group order-history-projection --topic shopsphere.order.events \
  --reset-offsets --to-datetime 2026-12-08T08:00:00.000 --execute

# Other reset targets: --to-earliest, --to-latest, --to-offset 1500, --shift-by -100
```

Resetting offsets is how you **replay** events to rebuild a read model or reprocess after a bug fix. Consumers must be idempotent, because replayed events have been processed before.

### Offset retention

Committed offsets for an inactive group are deleted after `offsets.retention.minutes` (7 days by default). A consumer that has been down longer starts from `auto.offset.reset` when it returns.

### Key takeaways

- The committed offset is the next record to read; lag is how far behind a group is.
- Commit after processing for at-least-once; `auto.offset.reset=earliest` for new consumers that need history.
- Reset offsets to replay, with consumers stopped and handlers idempotent.

---

## 3.8 Kafka Installation using Docker

**Learning objectives**

- Run a single-node KRaft Kafka for development.
- Run a 3-broker cluster with replication.
- Create topics and use the CLI tools.

### Single node (KRaft, combined mode)

```yaml
# compose.yaml (excerpt)
services:
  kafka:
    image: apache/kafka:4.2.1                   # pin a tested version
    hostname: kafka
    ports:
      - "29092:29092"                          # for apps running on your laptop
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: INTERNAL://:9092,EXTERNAL://:29092,CONTROLLER://:9093
      KAFKA_ADVERTISED_LISTENERS: INTERNAL://kafka:9092,EXTERNAL://localhost:29092
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: INTERNAL:PLAINTEXT,EXTERNAL:PLAINTEXT,CONTROLLER:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: INTERNAL
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
      KAFKA_AUTO_CREATE_TOPICS_ENABLE: "false"
      KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: 0
      CLUSTER_ID: shopsphere-local-kraft-01
    volumes:
      - kafka-data:/var/lib/kafka/data
    healthcheck:
      test: ["CMD-SHELL", "/opt/kafka/bin/kafka-broker-api-versions.sh --bootstrap-server localhost:9092 > /dev/null 2>&1"]
      interval: 10s
      timeout: 10s
      retries: 12

volumes:
  kafka-data:
```

**Listeners** are the part most people get wrong. A client first connects to a bootstrap address, then reconnects to whatever address the broker **advertises**. Two listeners solve the "works in Docker, fails on the laptop" problem:

| Client | Connects to | Broker advertises |
| --- | --- | --- |
| Containers on the Compose network | `kafka:9092` | `INTERNAL://kafka:9092` |
| An app on your laptop | `localhost:29092` | `EXTERNAL://localhost:29092` |

`CLUSTER_ID` must be a fixed value for a given data volume; changing it with existing data prevents the node from starting.

### Creating topics

Applications can create their topics with `NewTopic` beans (section 3.4). For a shared local environment, an init container is convenient:

```yaml
  kafka-init:
    image: apache/kafka:4.2.1
    depends_on:
      kafka: { condition: service_healthy }
    entrypoint: ["/bin/sh", "-c"]
    command:
      - |
        for t in shopsphere.user.events:6 shopsphere.order.events:12 shopsphere.inventory.events:6 shopsphere.payment.events:6; do
          name=$${t%%:*}; parts=$${t##*:}
          /opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka:9092 --create --if-not-exists \
            --topic $$name --partitions $$parts --replication-factor 1
        done
        /opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka:9092 --create --if-not-exists \
          --topic shopsphere.product.catalog --partitions 6 --replication-factor 1 --config cleanup.policy=compact
```

### A 3-broker cluster

```yaml
x-kafka: &kafka
  image: apache/kafka:4.2.1
  environment: &kafka-env
    KAFKA_PROCESS_ROLES: broker,controller
    KAFKA_LISTENERS: INTERNAL://:9092,CONTROLLER://:9093
    KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: INTERNAL:PLAINTEXT,CONTROLLER:PLAINTEXT
    KAFKA_INTER_BROKER_LISTENER_NAME: INTERNAL
    KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
    KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka-1:9093,2@kafka-2:9093,3@kafka-3:9093
    KAFKA_DEFAULT_REPLICATION_FACTOR: 3
    KAFKA_MIN_INSYNC_REPLICAS: 2
    KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 3
    KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 3
    KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 2
    KAFKA_AUTO_CREATE_TOPICS_ENABLE: "false"
    CLUSTER_ID: shopsphere-local-kraft-03

services:
  kafka-1:
    <<: *kafka
    hostname: kafka-1
    environment: { <<: *kafka-env, KAFKA_NODE_ID: 1, KAFKA_ADVERTISED_LISTENERS: "INTERNAL://kafka-1:9092" }
  kafka-2:
    <<: *kafka
    hostname: kafka-2
    environment: { <<: *kafka-env, KAFKA_NODE_ID: 2, KAFKA_ADVERTISED_LISTENERS: "INTERNAL://kafka-2:9092" }
  kafka-3:
    <<: *kafka
    hostname: kafka-3
    environment: { <<: *kafka-env, KAFKA_NODE_ID: 3, KAFKA_ADVERTISED_LISTENERS: "INTERNAL://kafka-3:9092" }
```

Services connect with `spring.kafka.bootstrap-servers: kafka-1:9092,kafka-2:9092,kafka-3:9092`. In Kubernetes, use an operator such as Strimzi.

### CLI tools

```bash
docker compose exec kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 --list
docker compose exec kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 \
  --describe --topic shopsphere.order.events            # partitions, leaders, replicas, ISR

# Produce with keys, consume from the beginning with keys and headers
docker compose exec kafka /opt/kafka/bin/kafka-console-producer.sh --bootstrap-server localhost:9092 \
  --topic shopsphere.order.events --property parse.key=true --property key.separator=:
docker compose exec kafka /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic shopsphere.order.events --from-beginning \
  --property print.key=true --property print.headers=true --property print.partition=true
```

### Key takeaways

- Run KRaft Kafka with separate internal and external listeners and a fixed cluster ID.
- Disable auto-creation; create topics deliberately with the right partitions and configs.
- Use three brokers with replication factor 3 and `min.insync.replicas` 2 to test real behavior.

---

## 3.9 Kafka UI and Monitoring

**Learning objectives**

- Run Kafbat UI to browse topics, messages, consumer groups and schemas.
- Know what to look at first when something is wrong.

### Kafbat UI

The popular open-source "UI for Apache Kafka" from Provectus is no longer actively developed there; its original contributors continue it as **Kafbat UI**.

```yaml
  kafka-ui:
    image: ghcr.io/kafbat/kafka-ui:latest      # pin a tested version in real use
    ports:
      - "8090:8080"
    environment:
      KAFKA_CLUSTERS_0_NAME: shopsphere-local
      KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: kafka:9092
      KAFKA_CLUSTERS_0_SCHEMAREGISTRY: http://schema-registry:8081
      DYNAMIC_CONFIG_ENABLED: "true"
    depends_on:
      kafka: { condition: service_healthy }
```

| View | Use it for |
| --- | --- |
| Brokers | Broker status, disk use, partition leadership balance |
| Topics | Partitions, replicas, ISR, configs, size, messages per second |
| Messages | Browse and search records by partition, offset, time, key or content; see headers; produce test messages |
| Consumers | Groups, members, assigned partitions, committed offsets and **lag** per partition; reset offsets |
| Schema Registry | Subjects, versions, compatibility settings (section 3.23) |

Secure it (it can read every message and reset offsets): put it behind authentication, enable its RBAC, and use data masking for sensitive fields.

### First things to check

| Symptom | Look at |
| --- | --- |
| A service "is not receiving events" | Consumers: is the group present? Are partitions assigned? Is lag growing or zero? |
| Events missing | Topics → Messages: is the event in the topic? Which partition and key? |
| Duplicates downstream | Consumers: rebalances, offset resets; message headers for retries |
| Slow processing | Lag per partition: one hot partition (key skew) or all of them? |
| Producer errors | Topic ISR: under-replicated partitions with `min.insync.replicas=2` reject `acks=all` writes |

Production monitoring with Prometheus and Grafana is covered in section 3.25.

### Key takeaways

- Kafbat UI (the continuation of UI for Apache Kafka) browses topics, messages, groups, lag and schemas.
- Start investigations at consumer group lag and partition assignment.
- Protect the UI: it can read everything and reset offsets.

---

## 3.10 Spring Kafka Integration

**Learning objectives**

- Add Spring for Apache Kafka to a Spring Boot service.
- Understand the auto-configured beans and listener containers.
- Write a first `@KafkaListener`.

### Setup

```xml
<!-- Spring Boot 4 -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-kafka</artifactId>
</dependency>
<!-- Spring Boot 3: org.springframework.kafka:spring-kafka (version managed by Boot) -->
```

```yaml
spring:
  kafka:
    bootstrap-servers: ${KAFKA_BOOTSTRAP_SERVERS:localhost:29092}
    client-id: ${spring.application.name}
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JacksonJsonSerializer
      acks: all
      properties:
        enable.idempotence: true
        spring.json.add.type.headers: false
    consumer:
      group-id: ${spring.application.name}
      auto-offset-reset: earliest
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.value.delegate.class: org.springframework.kafka.support.serializer.JacksonJsonDeserializer
        spring.json.trusted.packages: com.shopsphere.*
    listener:
      ack-mode: record
      concurrency: 3
```

### What Spring Boot creates

```mermaid
flowchart TB
    PROPS[spring.kafka.* properties] --> PF[DefaultKafkaProducerFactory]
    PROPS --> CF[DefaultKafkaConsumerFactory]
    PROPS --> ADM[KafkaAdmin<br/>creates NewTopic beans]
    PF --> KT[KafkaTemplate<br/>thread-safe, shared producer]
    CF --> LCF[ConcurrentKafkaListenerContainerFactory]
    EH[CommonErrorHandler bean<br/>if defined] --> LCF
    LCF --> C["ConcurrentMessageListenerContainer<br/>per @KafkaListener"]
    C --> K1[KafkaMessageListenerContainer<br/>thread 1 · own consumer]
    C --> K2[KafkaMessageListenerContainer<br/>thread 2 · own consumer]
    C --> K3[KafkaMessageListenerContainer<br/>thread 3 · own consumer]
```

| Bean | Role |
| --- | --- |
| `KafkaTemplate` | Sends records; one shared, thread-safe producer by default |
| `ConcurrentKafkaListenerContainerFactory` | Builds containers for `@KafkaListener` methods; applies error handlers, ack mode, concurrency |
| `ConcurrentMessageListenerContainer` | Runs `concurrency` child containers, each with its own consumer and thread |
| `KafkaAdmin` | Creates topics declared as `NewTopic` beans |

Concurrency is **per instance**: three instances with `concurrency: 3` give nine consumers, which needs at least nine partitions to keep all of them busy.

### A first listener

```java
@Component
public class OrderEventsListener {

    private static final Logger log = LoggerFactory.getLogger(OrderEventsListener.class);
    private final ReservationService reservations;

    public OrderEventsListener(ReservationService reservations) { this.reservations = reservations; }

    @KafkaListener(topics = "shopsphere.order.events", groupId = "inventory-service")
    public void onOrderEvent(EventEnvelope<OrderCreatedPayload> event,
                             @Header(KafkaHeaders.RECEIVED_KEY) String key,
                             @Header(KafkaHeaders.RECEIVED_PARTITION) int partition,
                             @Header(KafkaHeaders.OFFSET) long offset) {
        log.info("Received {} for order {} (p{}@{})", event.eventType(), key, partition, offset);
        if ("OrderCreated".equals(event.eventType())) {
            reservations.reserveFor(event);
        }
    }
}
```

Generic types such as `EventEnvelope<OrderCreatedPayload>` need care during deserialization; section 3.14 shows type mapping and how to route several event types on one topic.

### Key takeaways

- Spring Boot 4 uses `spring-boot-starter-kafka`; Boot 3 adds `spring-kafka` directly.
- Boot auto-configures the template, consumer and producer factories, admin and listener container factory.
- `concurrency` creates one consumer and thread per child container, per instance.

---

## 3.11 KafkaTemplate

**Learning objectives**

- Send records with keys, headers and explicit partitions.
- Handle send results asynchronously and synchronously.
- Know the template's advanced variants.

### Sending

```java
@Component
public class OrderEventPublisher {

    private static final String TOPIC = "shopsphere.order.events";
    private final KafkaTemplate<String, Object> kafka;

    public OrderEventPublisher(KafkaTemplate<String, Object> kafka) { this.kafka = kafka; }

    public CompletableFuture<SendResult<String, Object>> publish(EventEnvelope<?> event) {
        ProducerRecord<String, Object> record = new ProducerRecord<>(TOPIC, event.aggregateId(), event);
        record.headers()
              .add("eventType", event.eventType().getBytes(StandardCharsets.UTF_8))
              .add("eventId", event.eventId().toString().getBytes(StandardCharsets.UTF_8))
              .add("correlationId", event.correlationId().getBytes(StandardCharsets.UTF_8));
        return kafka.send(record);
    }
}
```

| Overload | Use |
| --- | --- |
| `send(topic, value)` | No key: spread across partitions |
| `send(topic, key, value)` | Keyed: per-key ordering |
| `send(topic, partition, key, value)` | Explicit partition (rarely needed) |
| `send(ProducerRecord)` | Full control: headers, timestamp |
| `send(Message<?>)` | Spring Messaging message with `KafkaHeaders.TOPIC`, `KEY` and custom headers |
| `sendDefault(...)` | Uses `spring.kafka.template.default-topic` |

### Handling the result

`send` returns a `CompletableFuture<SendResult>` that completes when the broker acknowledges (according to `acks`) or fails after retries and `delivery.timeout.ms`.

```java
publisher.publish(event).whenComplete((result, ex) -> {
    if (ex != null) {
        log.error("Failed to publish {} {}", event.eventType(), event.eventId(), ex);
        // in ShopSphere this cannot lose data: events are published from the outbox (section 4.4)
    } else {
        RecordMetadata md = result.getRecordMetadata();
        log.debug("Published {} to {}-{}@{}", event.eventId(), md.topic(), md.partition(), md.offset());
    }
});
```

Waiting synchronously is acceptable when you must know the outcome before continuing, as the outbox relay does:

```java
SendResult<String, Object> result = publisher.publish(event).get(10, TimeUnit.SECONDS);
```

Synchronous sends one by one are slow; for throughput, send a batch of records, then wait for all their futures (`CompletableFuture.allOf`).

### Producer listener

A `ProducerListener` bean receives success and error callbacks for every send, useful for central logging and metrics. Spring Boot's default `LoggingProducerListener` logs failures.

### Variants

| Variant | Use |
| --- | --- |
| `RoutingKafkaTemplate` | Choose a producer factory by topic pattern (different serializers per topic) |
| `ReplyingKafkaTemplate` | Request-reply over Kafka with correlation headers (use sparingly) |
| `executeInTransaction` / `@Transactional` | Transactional sends (section 3.22) |
| Observation | `spring.kafka.template.observation-enabled=true` for tracing and timing |

### Key takeaways

- Send keyed `ProducerRecord`s with headers for event type, ID and correlation.
- `send` is asynchronous; handle failures in the future's callback or wait when you must.
- Use producer listeners for central monitoring and observations for tracing.

---

## 3.12 Kafka Producer Configuration

**Learning objectives**

- Configure producers for durability, ordering and throughput.
- Understand the interplay of acks, idempotence, retries and timeouts.

### Durability and ordering

| Setting | Recommended | Effect |
| --- | --- | --- |
| `acks` | `all` (default since Kafka 3.0) | Leader waits for all in-sync replicas; with `min.insync.replicas=2`, at least two copies |
| `enable.idempotence` | `true` (default since 3.0) | No duplicates from producer retries; per-partition order preserved |
| `retries` | Default (very large) | Keep retrying transient errors until `delivery.timeout.ms` |
| `delivery.timeout.ms` | 120 000 (default) | Upper bound for a send, including retries |
| `max.in.flight.requests.per.connection` | ≤ 5 (default 5) | With idempotence, order is preserved up to 5 in-flight requests |
| `request.timeout.ms` | 30 000 (default) | Per-request wait for a broker response |

| `acks` | Durability | Latency |
| --- | --- | --- |
| `0` | Fire and forget: may lose data silently | Lowest |
| `1` | Leader only: data lost if the leader dies before followers copy it | Low |
| `all` | All in-sync replicas | Higher, but safe |

### Throughput

| Setting | Default | Tuning |
| --- | --- | --- |
| `linger.ms` | 5 ms (Kafka 4.0 changed the default from 0) | Larger (10 to 50 ms) for bigger batches at a small latency cost |
| `batch.size` | 16 384 bytes | 64 to 256 KB for high-volume topics |
| `compression.type` | none | `lz4` or `zstd`: smaller network and disk use |
| `buffer.memory` | 32 MB | Larger if `send()` blocks under bursts |
| `max.block.ms` | 60 000 | Lower so `send()` fails fast when metadata or buffer is unavailable |

### ShopSphere producer profiles

```yaml
spring:
  kafka:
    producer:
      acks: all
      compression-type: zstd
      batch-size: 65536
      properties:
        enable.idempotence: true
        linger.ms: 10
        delivery.timeout.ms: 120000
        max.block.ms: 10000
```

For events whose loss would be a business problem, keep `acks=all` and idempotence, and publish through an outbox so even a two-minute broker outage loses nothing (section 4.4).

### Common mistakes

- `acks=1` for business events, losing records on leader failover.
- Disabling idempotence while retrying, producing duplicates and reordering.
- `min.insync.replicas=1` on the topic, so `acks=all` still means one copy.
- Very long `max.block.ms`, so request threads hang when Kafka is unreachable.

### Key takeaways

- Keep `acks=all` and idempotence on; set `min.insync.replicas=2` on the topic.
- Tune `linger.ms`, `batch.size` and compression for throughput.
- Bound blocking with `max.block.ms` and overall send time with `delivery.timeout.ms`.

---

## 3.13 Kafka Consumer Configuration

**Learning objectives**

- Configure consumer clients for reliability and throughput.
- Use `@KafkaListener` attributes and batch listeners.
- Avoid the settings that cause rebalance storms.

### Client settings

| Setting | Recommended | Effect |
| --- | --- | --- |
| `group.id` | `${spring.application.name}` | One group per service |
| `auto.offset.reset` | `earliest` | New groups process retained history |
| `enable.auto.commit` | `false` (Spring Boot's default) | Spring commits after processing |
| `max.poll.records` | 50 to 500 | Records per poll; lower if processing is slow |
| `max.poll.interval.ms` | 300 000 (default) | Max time between polls before the member is evicted |
| `session.timeout.ms` | 45 000 (default) | Heartbeat silence before eviction |
| `heartbeat.interval.ms` | ~1/3 of session timeout | Heartbeat frequency |
| `fetch.min.bytes` / `fetch.max.wait.ms` | 1 / 500 (defaults) | Raise both to batch fetches for throughput |
| `max.partition.fetch.bytes` | 1 MB (default) | Per-partition fetch size |
| `isolation.level` | `read_committed` when producers use transactions | Skip aborted transactional records |
| `group.protocol` | `consumer` to use KIP-848 | New rebalance protocol |
| `client.rack` | Zone ID | Fetch from a follower in the same zone (when brokers allow) |

The rule that prevents most incidents: **`max.poll.records` × worst-case processing time per record < `max.poll.interval.ms`**. With 500 records at 1 second each, the consumer needs 500 seconds per poll and is evicted at 300, triggering a rebalance; the records are redelivered to another consumer, which is evicted too.

### Spring listener settings

```yaml
spring:
  kafka:
    consumer:
      max-poll-records: 100
      properties:
        group.protocol: consumer
    listener:
      concurrency: 3
      ack-mode: record
      poll-timeout: 3s
      missing-topics-fatal: false
      observation-enabled: true
```

### `@KafkaListener` attributes

| Attribute | Use |
| --- | --- |
| `id` | Container ID for control and metrics; also the group ID unless `groupId` is set or `idIsGroup=false` |
| `topics`, `topicPattern`, `topicPartitions` | What to consume; explicit partitions bypass group management |
| `groupId` | Override the group |
| `concurrency` | Override the factory's concurrency |
| `containerFactory` | Use a specific factory (different deserializers, error handlers) |
| `batch` | `"true"` for a batch listener |
| `autoStartup` | `"false"` to start later |
| `properties` | Per-listener consumer properties, for example `"max.poll.records=20"` |

### Batch listeners

```java
@KafkaListener(id = "orderHistoryProjector", topics = "shopsphere.order.events", batch = "true",
               properties = "max.poll.records=500")
public void project(List<ConsumerRecord<String, EventEnvelope<JsonNode>>> records) {
    orderHistory.applyAll(records.stream().map(ConsumerRecord::value).toList());   // one DB batch
}
```

Batch listeners are efficient for projections and bulk writes. On failure, throw `BatchListenerFailedException` with the index of the failing record so the error handler commits the records before it and retries from it (section 3.21).

### Key takeaways

- One group per service, `earliest` reset, Spring-managed commits.
- Keep `max.poll.records` × processing time well under `max.poll.interval.ms`.
- Use batch listeners for bulk work, with `BatchListenerFailedException` for precise error handling.

---

## 3.14 Message Serialization and Deserialization

**Learning objectives**

- Use Kafka's built-in serializers and Spring's JSON serializers.
- Handle several event types on one topic.
- Protect consumers from poison payloads.

### Built-in serializers

| Class | For |
| --- | --- |
| `StringSerializer` / `StringDeserializer` | Keys, text payloads |
| `ByteArraySerializer`, `ByteBufferSerializer` | Pre-serialized data |
| `LongSerializer`, `IntegerSerializer`, `UUIDSerializer` | Simple keys |
| `JacksonJsonSerializer` / `JacksonJsonDeserializer` (Spring Kafka 4, Jackson 3) | JSON objects |
| `JsonSerializer` / `JsonDeserializer` | Jackson 2 versions, deprecated in Spring Kafka 4 |
| `ErrorHandlingDeserializer` | Wraps another deserializer and turns failures into handled errors |
| `KafkaAvroSerializer` (Confluent) | Avro with Schema Registry (section 3.15) |

### Poison payloads

If a value cannot be deserialized, a plain deserializer throws inside `poll()`, before your listener runs. The container cannot skip the record, so it fails on it forever. **Always wrap** value (and if needed key) deserializers:

```yaml
spring:
  kafka:
    consumer:
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.value.delegate.class: org.springframework.kafka.support.serializer.JacksonJsonDeserializer
```

On failure, `ErrorHandlingDeserializer` returns `null` and puts the exception in a header. The error handler sees a `DeserializationException`, which `DefaultErrorHandler` treats as non-retryable, and the dead letter recoverer publishes the raw bytes to the DLT (section 3.20).

### Type information

| Strategy | Producer | Consumer | Coupling |
| --- | --- | --- | --- |
| Type headers with class names (Spring default) | `__TypeId__` = producer's class | Needs the same class name or a mapping | High |
| **Type mapping** | `spring.json.type.mapping: orderCreated:com.shopsphere.order.events.OrderCreated` | `spring.json.type.mapping: orderCreated:com.shopsphere.inventory.events.OrderCreated` | Low |
| No type headers, fixed default type | `spring.json.add.type.headers: false` | `spring.json.value.default.type: ...` | One type per topic |
| Envelope with generic payload | Any | Deserialize to `EventEnvelope<JsonNode>`, dispatch on `eventType` | Lowest; works across languages |

### Several event types on one topic

ShopSphere puts all order events on one topic (for per-order ordering). The robust approach: deserialize to a generic envelope and convert the payload by `eventType`:

```java
@Component
public class OrderEventsDispatcher {

    private final JsonMapper mapper;
    private final InventoryReservationHandler reservations;

    public OrderEventsDispatcher(JsonMapper mapper, InventoryReservationHandler reservations) {
        this.mapper = mapper;
        this.reservations = reservations;
    }

    @KafkaListener(id = "inventory-order-events", topics = "shopsphere.order.events")
    public void onEvent(EventEnvelope<JsonNode> event) {
        switch (event.eventType()) {
            case "OrderCreated" -> reservations.reserve(event, mapper.treeToValue(event.payload(), OrderCreated.class));
            case "OrderCancelled" -> reservations.release(event, mapper.treeToValue(event.payload(), OrderCancelled.class));
            default -> { /* not interesting to Inventory: ignore, and the offset is committed */ }
        }
    }
}
```

```yaml
spring:
  kafka:
    consumer:
      properties:
        spring.json.value.default.type: com.shopsphere.common.events.EventEnvelope
        spring.json.use.type.headers: false
```

Unknown event types are ignored, not failed: producers can add new event types without breaking consumers.

An alternative is class-level `@KafkaListener` with `@KafkaHandler` methods per type, which relies on type headers and mappings; it reads nicely but couples consumers to type IDs.

### Message converters

Another option: consume `String` or `byte[]` and let a Spring Kafka `RecordMessageConverter` convert to the listener parameter's type. Configure `JacksonJsonMessageConverter` on the container factory (Boot applies a `RecordMessageConverter` bean automatically); the target type is inferred from the method signature, with no type headers needed.

### Key takeaways

- Always wrap deserializers in `ErrorHandlingDeserializer`, so bad payloads go to the DLT.
- Use type mappings or a generic envelope instead of class-name type headers.
- For many event types on one topic, dispatch on `eventType` and ignore unknown types.

---

## 3.15 JSON and Avro Serialization

**Learning objectives**

- Compare JSON and Avro for Kafka events.
- Define an Avro schema, generate classes and configure the Avro serializers.

### Comparison

| | JSON (Jackson) | Avro with Schema Registry |
| --- | --- | --- |
| Schema | Implicit in code (optional JSON Schema) | Explicit `.avsc`, registered and versioned |
| Compatibility checking | By convention and tests | Enforced by the registry on every new schema |
| Payload size | Field names in every record | Compact binary; schema ID in a 5-byte prefix |
| Human-readable | Yes | Needs tooling (UIs decode via the registry) |
| Cross-language | Good | Excellent (generated code in many languages) |
| Setup | None | Registry, build plugin, generated classes |
| Choose for | Few teams, moderate volume, fast start | Many teams, many consumers, high volume, strict contracts |

ShopSphere starts with JSON for simplicity. The Avro setup below is what you adopt when the number of consumer teams makes accidental breaking changes likely.

### An Avro schema

```json
// src/main/avro/OrderCreated.avsc
{
  "type": "record",
  "name": "OrderCreated",
  "namespace": "com.shopsphere.events.order.v1",
  "doc": "An order was placed and saved as PENDING.",
  "fields": [
    { "name": "eventId", "type": { "type": "string", "logicalType": "uuid" } },
    { "name": "occurredAt", "type": { "type": "long", "logicalType": "timestamp-millis" } },
    { "name": "orderId", "type": "long" },
    { "name": "userId", "type": "long" },
    { "name": "currency", "type": "string", "default": "EUR" },
    { "name": "total", "type": { "type": "bytes", "logicalType": "decimal", "precision": 12, "scale": 2 } },
    { "name": "items", "type": { "type": "array", "items": {
        "type": "record", "name": "OrderItem", "fields": [
          { "name": "sku", "type": "string" },
          { "name": "quantity", "type": "int" },
          { "name": "unitPrice", "type": { "type": "bytes", "logicalType": "decimal", "precision": 12, "scale": 2 } }
        ] } } },
    { "name": "couponCode", "type": ["null", "string"], "default": null }
  ]
}
```

New optional fields use a union with `null` and a default, which keeps the schema backward compatible.

### Generating classes

```xml
<plugin>
  <groupId>org.apache.avro</groupId>
  <artifactId>avro-maven-plugin</artifactId>
  <version>${avro.version}</version>
  <executions>
    <execution>
      <phase>generate-sources</phase>
      <goals><goal>schema</goal></goals>
      <configuration>
        <sourceDirectory>${project.basedir}/src/main/avro</sourceDirectory>
        <outputDirectory>${project.build.directory}/generated-sources/avro</outputDirectory>
        <stringType>String</stringType>
        <enableDecimalLogicalType>true</enableDecimalLogicalType>
      </configuration>
    </execution>
  </executions>
</plugin>
```

### Serializer configuration

```xml
<repositories>
  <repository>
    <id>confluent</id>
    <url>https://packages.confluent.io/maven/</url>
  </repository>
</repositories>

<dependency>
  <groupId>io.confluent</groupId>
  <artifactId>kafka-avro-serializer</artifactId>
  <version>${confluent.version}</version>
</dependency>
```

```yaml
spring:
  kafka:
    producer:
      value-serializer: io.confluent.kafka.serializers.KafkaAvroSerializer
      properties:
        schema.registry.url: ${SCHEMA_REGISTRY_URL:http://localhost:8081}
        auto.register.schemas: false          # schemas registered by CI, not by running services
        use.latest.version: true
    consumer:
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.value.delegate.class: io.confluent.kafka.serializers.KafkaAvroDeserializer
        schema.registry.url: ${SCHEMA_REGISTRY_URL:http://localhost:8081}
        specific.avro.reader: true            # deserialize to generated classes, not GenericRecord
```

```java
kafka.send("shopsphere.order.events.avro", String.valueOf(order.getId()),
        OrderCreated.newBuilder()
                .setEventId(UUID.randomUUID().toString())
                .setOccurredAt(Instant.now().toEpochMilli())
                .setOrderId(order.getId())
                .setUserId(order.getUserId())
                .setTotal(order.getTotal())
                .setItems(items)
                .build());
```

Protobuf works the same way with `KafkaProtobufSerializer` and `.proto` files; choose it if your organization already uses Protobuf for gRPC.

### Key takeaways

- JSON is simple and readable; Avro is compact with enforced compatibility through a registry.
- Define Avro schemas with defaults for new fields, and generate classes at build time.
- In production, register schemas from CI and disable auto-registration in services.

---

## 3.16 Message Keys and Partitioning

**Learning objectives**

- Choose message keys for ordering and distribution.
- Detect and fix hot partitions.
- Know when to write a custom partitioner.

### How partitioning works

| Record | Partition chosen by |
| --- | --- |
| Key present | `murmur2(keyBytes) % numPartitions`: same key, same partition, always (while the partition count is unchanged) |
| No key | Sticky partitioner: fills a batch on one partition, then moves on |
| Explicit partition | Exactly that partition |

### Choosing keys

| Goal | Key | ShopSphere example |
| --- | --- | --- |
| Order per entity | Entity ID | `orderId` on order, inventory and payment events |
| Compaction per entity | Entity ID | `sku` on the product catalog topic |
| Co-locate related entities | Shared parent ID | Payment events keyed by `orderId`, not `paymentId`, so a payment and its order stay together |
| Even spread, no ordering need | No key, or a random key | Click-stream analytics |

Key all events of one workflow by the same ID (`orderId`) across topics. Then Payment's events for order 42 and Order's events for order 42 are each ordered, and consumers that join topics by key (Kafka Streams) find them in co-partitioned positions when the topics have the same partition count.

### Hot partitions

A key with far more traffic than others overloads one partition and one consumer:

| Symptom | Cause | Fix |
| --- | --- | --- |
| One partition's lag grows; others are near zero | A dominant key (one huge B2B customer, one viral product) | Key by a finer ID; add a suffix (`sku#3`) and aggregate later; or a custom partitioner that spreads that key |
| Uneven partition sizes | Skewed key distribution | Review the key choice |
| All keyless records in one partition for a while | Sticky partitioner with low volume | Normal; evens out over time |

Check skew in Kafbat UI (messages per partition) or with lag per partition in Prometheus.

### Custom partitioner

```java
public class VipAwarePartitioner implements Partitioner {

    private final Set<String> spreadKeys = Set.of("customer-1001");      // known very hot keys

    @Override
    public int partition(String topic, Object key, byte[] keyBytes, Object value, byte[] valueBytes, Cluster cluster) {
        int partitions = cluster.partitionCountForTopic(topic);
        if (key != null && spreadKeys.contains(key.toString())) {
            return ThreadLocalRandom.current().nextInt(partitions);       // gives up ordering for this key
        }
        return Utils.toPositive(Utils.murmur2(keyBytes)) % partitions;
    }

    @Override public void configure(Map<String, ?> configs) { }
    @Override public void close() { }
}
```

```yaml
spring:
  kafka:
    producer:
      properties:
        partitioner.class: com.shopsphere.messaging.VipAwarePartitioner
```

Custom partitioners trade ordering for distribution. Make sure consumers of spread keys tolerate out-of-order events.

### Key takeaways

- Key by the entity whose events must stay ordered; use the same key across a workflow's topics.
- Watch per-partition lag and size for hot keys.
- Custom partitioners spread hot keys at the cost of their ordering.

---

## 3.17 Replication and Fault Tolerance

**Learning objectives**

- Explain replicas, the ISR and the high watermark.
- Predict behavior under broker failures for each `acks` and `min.insync.replicas` combination.
- Configure ShopSphere's topics for durability and availability.

### Replicas, ISR and high watermark

```mermaid
flowchart LR
    subgraph p["Partition 0, replication factor 3"]
        L["Leader (broker 1)<br/>offsets 0..120"]
        F1["Follower (broker 2)<br/>offsets 0..120 · in ISR"]
        F2["Follower (broker 3)<br/>offsets 0..112 · lagging, out of ISR"]
    end
    L --> F1
    L --> F2
    HW["High watermark = 120<br/>(replicated to all ISR members)<br/>consumers read up to here"]
```

- The **ISR** contains replicas that have caught up with the leader within `replica.lag.time.max.ms`.
- The **high watermark** is the highest offset replicated to all ISR members. Consumers can only read up to it, so they never see data that could be lost in a failover.

### `acks` × `min.insync.replicas`

| Configuration (RF 3) | Brokers down | Writes | Data loss risk |
| --- | --- | --- | --- |
| `acks=all`, `min.insync.replicas=2` | 0 | ✓ | None |
| | 1 | ✓ | None |
| | 2 | ✗ `NotEnoughReplicas` | None (unavailable instead) |
| `acks=all`, `min.insync.replicas=1` | 2 | ✓ | Leader's only copy: lost if it fails next |
| `acks=1` | 1 (the leader, before replication) | ✓ | Acknowledged writes lost |

`acks=all` with `min.insync.replicas=2` and RF 3 is the standard: it tolerates one broker failure with no loss and no unavailability, and refuses writes rather than risking loss when two fail.

### Failure scenarios

| Event | Effect on producers | Effect on consumers |
| --- | --- | --- |
| Follower fails | None; ISR shrinks | None |
| Leader fails | Brief errors; retried automatically to the new leader | Brief pause; resume from the new leader |
| Broker returns | None; it catches up and rejoins the ISR | None |
| Whole zone fails (with rack awareness) | Continue on other zones | Continue |
| Controller fails | None visible; another controller takes over | None |

Producer retries plus idempotence make leader failovers invisible to application code.

### Rack awareness

Set `broker.rack` to the availability zone on each broker. Kafka places a partition's replicas in different racks, so losing a zone loses at most one replica. Consumers with `client.rack` can fetch from a follower in their own zone, reducing cross-zone traffic costs (requires the replica selector configured on brokers).

### Monitoring replication

Alert on under-replicated partitions and offline partitions (section 3.25). An under-replicated partition is one broker failure away from refusing writes (with `min.insync.replicas=2`).

### Key takeaways

- Only in-sync replicas become leaders; consumers read up to the high watermark.
- RF 3, `acks=all`, `min.insync.replicas=2`: one failure tolerated without loss or downtime.
- Spread replicas across zones with rack awareness, and alert on under-replication.

---

## 3.18 Consumer Offset Management

**Learning objectives**

- Control where a Spring Kafka consumer starts and seek within partitions.
- Replay events for projections.
- Store offsets with your data for exactly-once effects.

Section 3.7 covered offset concepts and CLI resets. This section covers controlling offsets from Spring code.

### Seeking at startup

A projection that rebuilds itself from scratch on every start (an in-memory cache, for example) seeks to the beginning when partitions are assigned:

```java
@Component
public class ProductCatalogCache extends AbstractConsumerSeekAware {

    private final Map<String, ProductView> cache = new ConcurrentHashMap<>();

    @Override
    public void onPartitionsAssigned(Map<TopicPartition, Long> assignments, ConsumerSeekCallback callback) {
        callback.seekToBeginning(assignments.keySet());          // rebuild from the compacted topic
    }

    @KafkaListener(id = "productCatalogCache", topics = "shopsphere.product.catalog",
                   groupId = "order-service-catalog-${random.uuid}")   // fresh group per instance: every instance reads everything
    public void onProduct(@Header(KafkaHeaders.RECEIVED_KEY) String sku, @Payload(required = false) ProductView product) {
        if (product == null) cache.remove(sku);                  // tombstone: product deleted
        else cache.put(sku, product);
    }
}
```

`AbstractConsumerSeekAware` also lets you seek later, for example from an admin endpoint: `seekToTimestamp(...)`, `seekRelative(...)`.

### Pausing and resuming

```java
registry.getListenerContainer("inventory-order-events").pause();   // stops fetching; keeps partitions
registry.getListenerContainer("inventory-order-events").resume();
```

Pausing keeps the group membership (no rebalance), so it is the right tool when a downstream dependency is down: lag grows, nothing is lost, and processing resumes from where it stopped. Spring Kafka can also pause automatically after errors (`DefaultErrorHandler` with a `ContainerPausingBackOffHandler`).

### Replaying for a new projection

| Need | How |
| --- | --- |
| A new service needs all history | New group with `auto.offset.reset=earliest` |
| Rebuild an existing projection | Stop it, reset the group's offsets with the CLI (section 3.7), clear the projection, start it |
| Reprocess a time window after a bug fix | Seek to a timestamp, with idempotent handlers |
| Blue-green rebuild without downtime | Run the new version under a new group ID into a new table; switch reads when it catches up |

### Storing offsets with your data

For an exactly-once **effect** when writing to a database, store the consumed offset in the same database transaction as the result, and seek to it on assignment:

```java
@Component
public class OrderHistoryProjector extends AbstractConsumerSeekAware {

    private final OrderHistoryRepository history;
    private final ProjectionOffsetRepository offsets;

    // constructor omitted

    @Override
    public void onPartitionsAssigned(Map<TopicPartition, Long> assignments, ConsumerSeekCallback callback) {
        assignments.keySet().forEach(tp ->
                offsets.find("order-history", tp).ifPresent(next -> callback.seek(tp.topic(), tp.partition(), next)));
    }

    @Transactional
    @KafkaListener(id = "order-history-projector", topics = "shopsphere.order.events")
    public void apply(ConsumerRecord<String, EventEnvelope<JsonNode>> record) {
        history.apply(record.value());
        offsets.save("order-history", record.topic(), record.partition(), record.offset() + 1);   // same transaction
    }
}
```

If the service crashes after the commit, it restarts from the stored offset: no duplicates and no gaps, because result and position are atomic. Kafka's own committed offsets are then only a fallback.

### Key takeaways

- Use `AbstractConsumerSeekAware` to seek on assignment or on demand.
- Pause containers instead of stopping them during downstream outages: no rebalance, no loss.
- Store offsets with your results in one transaction for exactly-once effects on databases.

---

## 3.19 Acknowledgment Modes

**Learning objectives**

- Know every Spring Kafka acknowledgment mode and when offsets are committed.
- Use manual acknowledgment and `nack` correctly.

### Modes

| `AckMode` | Commits | Use |
| --- | --- | --- |
| `RECORD` | After each record is processed | Simplest reasoning; fewer duplicates after crashes; more commit traffic |
| `BATCH` (default) | After all records from one `poll()` are processed | Good throughput; up to a poll's worth of duplicates after a crash |
| `TIME` | After `ackTime` elapses | Commit frequency bounded by time |
| `COUNT` | After `ackCount` records | Commit frequency bounded by count |
| `COUNT_TIME` | Whichever comes first | Combination |
| `MANUAL` | When you call `Acknowledgment.acknowledge()`; committed with the next batch of commits | Asynchronous or conditional processing |
| `MANUAL_IMMEDIATE` | Immediately when you call `acknowledge()` | Same, with immediate commit |

With every mode except the manual ones, the container commits only offsets of records whose processing returned normally; failed records go to the error handler.

### Manual acknowledgment

```java
@KafkaListener(id = "payment-webhook-events", topics = "shopsphere.payment.webhooks",
               properties = "enable.auto.commit=false")
public void onWebhook(ConsumerRecord<String, PayFastWebhook> record, Acknowledgment ack) {
    try {
        payments.apply(record.value());
        ack.acknowledge();
    } catch (PayFastTemporarilyUnavailableException ex) {
        ack.nack(Duration.ofSeconds(5));     // re-seek this record; redelivered after the sleep
    }
}
```

```yaml
spring:
  kafka:
    listener:
      ack-mode: manual
```

`nack(Duration)` re-seeks the partition to the failed record (and discards the rest of the current batch for that partition), pauses for the given time, then redelivers. Use it sparingly; usually throwing and letting `DefaultErrorHandler` handle retries is clearer.

### Asynchronous acknowledgment

Acknowledging records out of order (when processing them on other threads) requires `asyncAcks=true` on the container; Spring then commits only up to the lowest unacknowledged offset, preserving at-least-once semantics.

### Key takeaways

- `BATCH` is the default; `RECORD` commits after each record and narrows duplicate windows.
- Manual modes give control, with responsibility to acknowledge every record.
- Prefer throwing to the error handler over `nack` for retry logic.

---

## 3.20 Retry Topics and Dead Letter Topics

**Learning objectives**

- Configure blocking retries with a dead letter topic.
- Configure non-blocking retry topics with `@RetryableTopic`.
- Choose between them, considering ordering.

### Blocking retries with `DefaultErrorHandler`

```java
@Configuration
public class KafkaErrorHandlingConfig {

    @Bean
    DefaultErrorHandler kafkaErrorHandler(KafkaTemplate<Object, Object> template) {
        DeadLetterPublishingRecoverer recoverer = new DeadLetterPublishingRecoverer(template,
                (record, ex) -> new TopicPartition(record.topic() + "-dlt", record.partition()));   // ShopSphere naming
        ExponentialBackOffWithMaxRetries backOff = new ExponentialBackOffWithMaxRetries(3);
        backOff.setInitialInterval(500);
        backOff.setMultiplier(2.0);
        backOff.setMaxInterval(5000);

        DefaultErrorHandler handler = new DefaultErrorHandler(recoverer, backOff);
        handler.addNotRetryableExceptions(
                InvalidEventException.class,
                UnsupportedEventVersionException.class);       // DeserializationException is not retried by default
        return handler;
    }
}
```

Spring Boot wires a single `CommonErrorHandler` bean into the auto-configured listener container factory. When a record fails, the handler re-seeks the partition and redelivers that record after each backoff interval, then publishes it to the DLT and commits past it. The DLT must exist with at least as many partitions as the source topic, since the recoverer keeps the partition number (create it as a `NewTopic`).

**Ordering:** preserved, because nothing behind the failing record is processed until it succeeds or is dead-lettered. **Cost:** the partition is blocked during retries, so keep total retry time short (seconds).

### Non-blocking retries with `@RetryableTopic`

```java
@Component
public class PaymentEventsListener {

    private final OrderSagaHandler saga;

    public PaymentEventsListener(OrderSagaHandler saga) { this.saga = saga; }

    @RetryableTopic(
            attempts = "4",                                                  // 1 + 3 retries
            backoff = @BackOff(delay = 2000, multiplier = 3.0, maxDelay = 60000),
            topicSuffixingStrategy = TopicSuffixingStrategy.SUFFIX_WITH_INDEX_VALUE,
            dltTopicSuffix = "-dlt",
            exclude = { InvalidEventException.class, DeserializationException.class },
            autoCreateTopics = "true",
            numPartitions = "6",
            replicationFactor = "3")
    @KafkaListener(id = "order-payment-events", topics = "shopsphere.payment.events")
    public void onPaymentEvent(EventEnvelope<JsonNode> event) {
        saga.onPaymentEvent(event);
    }

    @DltHandler
    public void onDeadLetter(EventEnvelope<JsonNode> event,
                             @Header(KafkaHeaders.EXCEPTION_MESSAGE) String error) {
        saga.flagForManualReview(event, error);                           // alert and park
    }
}
```

In Spring Kafka 4, `@BackOff` is Spring Kafka's own annotation (`org.springframework.kafka.annotation.BackOff`); in 3.x the attribute uses Spring Retry's `@Backoff`.

```mermaid
flowchart LR
    M[shopsphere.payment.events] --> L[listener]
    L -->|fails| R0[shopsphere.payment.events-retry-0<br/>wait 2 s]
    R0 --> L2[same listener] -->|fails| R1[...-retry-1<br/>wait 6 s]
    R1 --> L3[listener] -->|fails| R2[...-retry-2<br/>wait 18 s]
    R2 --> L4[listener] -->|fails| D[shopsphere.payment.events-dlt]
    D --> DH["@DltHandler"]
```

Each retry topic has its own consumer that delays processing until the record's due time (by pausing the partition), so the main topic keeps flowing. Retry state lives in Kafka, so it survives restarts.

### Choosing

| | Blocking (`DefaultErrorHandler`) | Non-blocking (`@RetryableTopic`) |
| --- | --- | --- |
| Ordering per key | Preserved | **Broken** for retried records |
| Main flow during failures | Blocked on that partition | Continues |
| Delay range | Seconds | Seconds to hours |
| Extra topics | DLT only | Retry topics and DLT |
| Good for | Order-sensitive flows, short blips | Independent records, longer outages |

ShopSphere's saga events are order-sensitive per order (a `PaymentCompleted` must not overtake its `StockReserved`), so the saga consumers use blocking retries and design for out-of-order tolerance anyway; notification and analytics consumers use retry topics.

A global configuration bean (`RetryTopicConfigurationSupport` or `RetryTopicConfiguration`) applies the same retry policy to many listeners without repeating annotations.

### Key takeaways

- `DefaultErrorHandler` with `DeadLetterPublishingRecoverer`: blocking retries, order preserved, then DLT.
- `@RetryableTopic`: non-blocking retries through delay topics, ordering lost for retried records.
- Mark poison exceptions non-retryable, and create DLTs with matching partition counts.

---

## 3.21 Error Handling and Recovery

**Learning objectives**

- Trace failures through Spring Kafka's error handling.
- Handle batch errors, poison records, broker outages and rebalances.
- Recover from DLTs safely.

### The error flow

```mermaid
flowchart TD
    POLL["poll()"] --> DES{Deserialization OK?}
    DES -->|"no (ErrorHandlingDeserializer)"| EH
    DES -->|yes| LIS["@KafkaListener method"]
    LIS -->|throws| LEH{KafkaListenerErrorHandler<br/>on this listener?}
    LEH -->|handles| OK[Treated as success]
    LEH -->|rethrows / none| EH["CommonErrorHandler<br/>(DefaultErrorHandler)"]
    EH --> CL{Retryable and<br/>attempts left?}
    CL -->|yes| SEEK[Seek back, back off, redeliver]
    CL -->|no| REC["Recoverer<br/>DeadLetterPublishingRecoverer"]
    REC --> COMMIT[Commit past the record]
    LIS -->|returns| COMMIT2[Commit per ack mode]
```

### Batch listener failures

If a batch listener throws a generic exception, the handler cannot know which record failed and retries the whole batch. Throw `BatchListenerFailedException` with the index:

```java
@KafkaListener(id = "orderHistoryProjector", topics = "shopsphere.order.events", batch = "true")
public void project(List<EventEnvelope<JsonNode>> events) {
    for (int i = 0; i < events.size(); i++) {
        try {
            orderHistory.apply(events.get(i));
        } catch (Exception ex) {
            throw new BatchListenerFailedException("Failed to project event", ex, i);
        }
    }
}
```

The error handler commits records before index `i`, then retries from `i`, and eventually dead-letters only that record.

### Other failures

| Failure | Behavior | What to do |
| --- | --- | --- |
| Broker unreachable | Consumer keeps retrying connection; listener idle; producer `send` fails after `max.block.ms` or `delivery.timeout.ms` | Outbox for producers; alert on consumer connectivity |
| Topic missing | Container logs errors (or fails to start with `missing-topics-fatal=true`) | Create topics before deploying consumers |
| Authorization failure | Container may stop; configurable retry with `authExceptionRetryInterval` | Fix ACLs; alert |
| Rebalance during processing | Partition revoked; uncommitted records redelivered to the new owner | Idempotent handlers; process within `max.poll.interval.ms` |
| Fatal error in handler (bug for every record) | Records go to the DLT one after another | Alert on DLT rate; consider `CommonContainerStoppingErrorHandler` for critical flows where skipping is worse than stopping |
| Downstream outage | Every record fails | Pause the container (section 3.18) instead of dead-lettering everything |

### Recovering from a DLT

The DLT records keep the original payload and Spring adds headers with the original topic, partition, offset, timestamp and exception. A replay tool reads the DLT and republishes to the original topic after the fix:

```java
@Component
public class DltReplayer {

    private final ConsumerFactory<String, byte[]> consumers;   // byte[] values: replay raw bytes untouched
    private final KafkaTemplate<String, byte[]> producer;

    // constructor omitted

    public int replay(String dlt, String targetTopic, int max) {
        Map<String, Object> props = Map.of(ConsumerConfig.GROUP_ID_CONFIG, "dlt-replayer-" + dlt,
                ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest",
                ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, false);
        try (Consumer<String, byte[]> consumer = consumers.createConsumer("dlt-replayer", null, null, toProperties(props))) {
            consumer.subscribe(List.of(dlt));
            int replayed = 0;
            for (ConsumerRecord<String, byte[]> r : consumer.poll(Duration.ofSeconds(5))) {
                if (replayed >= max) break;
                ProducerRecord<String, byte[]> out = new ProducerRecord<>(targetTopic, r.key(), r.value());
                r.headers().forEach(h -> { if (!h.key().startsWith("kafka_dlt")) out.headers().add(h); });
                out.headers().add("x-replayed-from", dlt.getBytes(StandardCharsets.UTF_8));
                producer.send(out).join();
                replayed++;
            }
            consumer.commitSync();
            return replayed;
        }
    }
}
```

Replay at a controlled rate, only after the root cause is fixed, and rely on idempotent consumers. Track replay counts in a header to stop loops (park records replayed more than a few times).

### Key takeaways

- Errors flow from deserialization or the listener to `DefaultErrorHandler`, then retry or recover.
- Use `BatchListenerFailedException` in batch listeners; pause containers during downstream outages.
- Replay DLT records after fixes, with idempotent consumers and loop protection.

---

## 3.22 Kafka Transactions

**Learning objectives**

- Explain what Kafka transactions guarantee and what they do not.
- Configure transactional producers and consume-process-produce in Spring.
- Understand why database + Kafka atomicity needs the outbox.

### What transactions give

| Feature | Without transactions | With transactions |
| --- | --- | --- |
| Producer retry duplicates | Prevented by idempotence | Prevented |
| Atomic writes to several partitions or topics | No | **Yes**: all or nothing |
| Atomic "consume, produce, commit offset" | No | **Yes**: exactly-once within Kafka |
| Consumers see aborted writes | Yes | Not with `isolation.level=read_committed` |
| Atomic with a database write | No | **No** |

### Configuration

```yaml
spring:
  kafka:
    producer:
      transaction-id-prefix: order-tx-${random.uuid}-   # unique per instance; Spring appends a counter
      acks: all
      properties:
        enable.idempotence: true
    consumer:
      isolation-level: read_committed
```

Setting `transaction-id-prefix` makes the producer factory transactional and Spring Boot creates a `KafkaTransactionManager`. Every send must then run inside a transaction.

### Producing atomically

```java
// Programmatic
kafka.executeInTransaction(ops -> {
    ops.send("shopsphere.order.events", key, orderConfirmed);
    ops.send("shopsphere.loyalty.commands", key, awardPoints);
    return null;
});                                   // both records committed together, or neither

// Declarative
@Transactional("kafkaTransactionManager")
public void confirm(Order order) {
    kafka.send("shopsphere.order.events", key(order), confirmed(order));
    kafka.send("shopsphere.loyalty.commands", key(order), awardPoints(order));
}
```

### Consume-process-produce (exactly-once within Kafka)

When the listener container has a `KafkaAwareTransactionManager`, it starts a transaction before invoking the listener, sends the consumed offsets as part of the transaction, and commits:

```mermaid
sequenceDiagram
    participant C as Container
    participant L as Listener
    participant K as Kafka
    C->>K: begin transaction
    C->>L: process record (orders, offset 41)
    L->>K: send OrderStatusChanged (in tx)
    C->>K: send offsets {orders-3: 42} (in tx)
    C->>K: commit transaction
    Note over K: output record and consumed offset<br/>become visible together, or not at all
```

Kafka Streams uses the same mechanism (`processing.guarantee=exactly_once_v2`).

### Kafka and a database

A Kafka transaction and a database transaction are **separate**. There is no reliable way to commit both atomically:

| Order | Failure | Result |
| --- | --- | --- |
| Commit DB, then Kafka | Crash between them | Order saved, event never published |
| Commit Kafka, then DB | DB commit fails | Event published for an order that does not exist |

Synchronizing them (Spring can nest a Kafka transaction inside a database transaction so they commit one after the other) narrows the window but does not close it. The reliable solution is the **transactional outbox** (section 4.4): write the event to an outbox table in the same database transaction, and publish it afterwards.

### Costs and cautions

- Transactions add latency (extra round trips, commit markers) and reduce throughput.
- Consumers must use `read_committed`, or they see aborted records.
- A unique `transactional.id` per producer instance is essential for fencing "zombie" instances; Spring handles suffixes, but the prefix must differ per application instance.

### Key takeaways

- Kafka transactions make multi-partition writes and consume-process-produce atomic within Kafka.
- Consumers need `read_committed`; transactional ids must be unique per instance.
- They do not cover databases: use the transactional outbox for DB + Kafka.

---

## 3.23 Schema Registry

**Learning objectives**

- Explain what a schema registry does and how serializers use it.
- Choose a compatibility mode.
- Run Confluent Schema Registry in Docker and check compatibility in CI.

### How it works

```mermaid
sequenceDiagram
    participant P as Producer (KafkaAvroSerializer)
    participant SR as Schema Registry
    participant K as Kafka
    participant C as Consumer (KafkaAvroDeserializer)
    P->>SR: get ID for schema of subject "shopsphere.order.events-value"
    SR-->>P: schema id 17 (cached afterwards)
    P->>K: record = [magic byte][id 17][Avro binary]
    K->>C: record
    C->>SR: get schema 17 (cached afterwards)
    SR-->>C: writer schema
    C->>C: decode with writer schema, resolve to reader schema
```

The registry stores schemas under **subjects**, by default `<topic>-key` and `<topic>-value` (`TopicNameStrategy`). Each new version of a subject is checked against the subject's compatibility rule before it is accepted.

### Compatibility modes

| Mode | New schema can read data written with | Allowed changes | Deploy order |
| --- | --- | --- | --- |
| `BACKWARD` (default) | The previous schema | Delete fields; add fields **with defaults** | Consumers first |
| `FORWARD` | (Old schema can read new data) | Add fields; delete fields with defaults | Producers first |
| `FULL` | Both directions | Add or delete fields with defaults only | Any order |
| `*_TRANSITIVE` | All previous versions, not just the last | Same, checked against all | |
| `NONE` | No check | Anything | Dangerous |

For event streams read by many independent services, `FULL_TRANSITIVE` (or at least `BACKWARD_TRANSITIVE`) avoids most surprises.

### Running it

```yaml
  schema-registry:
    image: confluentinc/cp-schema-registry:8.1.0     # pin a tested version
    hostname: schema-registry
    ports:
      - "8081:8081"
    environment:
      SCHEMA_REGISTRY_HOST_NAME: schema-registry
      SCHEMA_REGISTRY_KAFKASTORE_BOOTSTRAP_SERVERS: kafka:9092
      SCHEMA_REGISTRY_LISTENERS: http://0.0.0.0:8081
      SCHEMA_REGISTRY_SCHEMA_COMPATIBILITY_LEVEL: full_transitive
    depends_on:
      kafka: { condition: service_healthy }
```

The registry stores its schemas in a Kafka topic (`_schemas`). Apicurio Registry is an open-source alternative with a compatible API mode.

### The REST API

```bash
# Subjects and versions
curl -s localhost:8081/subjects | jq
curl -s localhost:8081/subjects/shopsphere.order.events.avro-value/versions/latest | jq

# Would this new schema be compatible?
curl -s -X POST -H 'Content-Type: application/vnd.schemaregistry.v1+json' \
  --data "{\"schema\": $(jq -Rs . < src/main/avro/OrderCreated.avsc)}" \
  localhost:8081/compatibility/subjects/shopsphere.order.events.avro-value/versions/latest | jq
# {"is_compatible": true}

# Set compatibility for one subject
curl -s -X PUT -H 'Content-Type: application/vnd.schemaregistry.v1+json' \
  --data '{"compatibility": "FULL_TRANSITIVE"}' localhost:8081/config/shopsphere.order.events.avro-value
```

### Schemas in CI

Make compatibility a build failure, not a production incident:

1. Keep `.avsc` files in the producer's repository.
2. In CI, call the compatibility endpoint (or use Confluent's `kafka-schema-registry-maven-plugin` `test-compatibility` goal) against the registry for each environment.
3. On merge, register the schema (the plugin's `register` goal), then deploy.
4. Services run with `auto.register.schemas=false`, so only CI changes schemas.

### Key takeaways

- The registry stores versioned schemas per subject; records carry only a schema ID.
- Choose compatibility deliberately; `FULL_TRANSITIVE` suits shared event streams.
- Check and register schemas in CI; disable auto-registration in services.

---

## 3.24 Kafka Streams Fundamentals

**Learning objectives**

- Explain streams, tables, state stores and windowing.
- Build a Kafka Streams topology in Spring Boot.
- Understand scaling, fault tolerance and testing for Streams applications.

### Concepts

| Concept | Meaning |
| --- | --- |
| **KStream** | An unbounded stream of records: each record is an independent event |
| **KTable** | A changelog view: the latest value per key (an update stream) |
| **GlobalKTable** | A KTable fully replicated to every instance, for lookups without co-partitioning |
| **Topology** | The graph of sources, processors and sinks |
| **State store** | Local storage (RocksDB by default) for aggregations and joins, backed by a changelog topic |
| **Windowing** | Grouping records by time: tumbling, hopping, sliding, session windows |
| **Repartitioning** | Changing the key (`selectKey`, `groupBy` on a new key) writes through an internal repartition topic |
| **Processing guarantee** | `at_least_once` (default) or `exactly_once_v2` |

```mermaid
flowchart LR
    SRC[shopsphere.order.events] --> F["filter: OrderConfirmed"]
    F --> MAP["mapValues: total"]
    MAP --> GRP["groupBy: currency"]
    GRP --> WIN["windowedBy: 1 minute (tumbling)"]
    WIN --> AGG["aggregate: sum"]
    AGG --> STORE[(state store<br/>+ changelog topic)]
    AGG --> OUT[shopsphere.analytics.revenue-per-minute]
```

### Setup in Spring Boot

```xml
<dependency>
  <groupId>org.apache.kafka</groupId>
  <artifactId>kafka-streams</artifactId>
</dependency>
```

```yaml
spring:
  kafka:
    streams:
      application-id: shopsphere-analytics          # also the consumer group and state store prefix
      properties:
        processing.guarantee: exactly_once_v2
        default.key.serde: org.apache.kafka.common.serialization.Serdes$StringSerde
        num.stream.threads: 2
```

```java
package com.shopsphere.analytics.streams;

@Configuration
@EnableKafkaStreams
public class RevenueTopology {

    @Bean
    KStream<String, EventEnvelope<JsonNode>> revenuePerMinute(StreamsBuilder builder, JsonMapper mapper) {
        JacksonJsonSerde<EventEnvelope<JsonNode>> eventSerde = new JacksonJsonSerde<>(
                new TypeReference<EventEnvelope<JsonNode>>() { }, mapper);

        KStream<String, EventEnvelope<JsonNode>> orders = builder.stream("shopsphere.order.events",
                Consumed.with(Serdes.String(), eventSerde));

        orders.filter((orderId, event) -> "OrderConfirmed".equals(event.eventType()))
              .map((orderId, event) -> KeyValue.pair(
                      event.payload().get("currency").asText(),
                      new BigDecimal(event.payload().get("total").asText())))
              .groupByKey(Grouped.with(Serdes.String(), new JacksonJsonSerde<>(BigDecimal.class, mapper)))
              .windowedBy(TimeWindows.ofSizeWithNoGrace(Duration.ofMinutes(1)))
              .reduce(BigDecimal::add, Materialized.as("revenue-per-minute-store"))
              .toStream()
              .map((window, sum) -> KeyValue.pair(
                      window.key() + "@" + window.window().startTime(),
                      new RevenuePoint(window.key(), window.window().startTime(), sum)))
              .to("shopsphere.analytics.revenue-per-minute",
                  Produced.with(Serdes.String(), new JacksonJsonSerde<>(RevenuePoint.class, mapper)));
        return orders;
    }
}
```

Changing the key with `map` causes a repartition before `groupByKey`. A second topology in the same app could keep a `KTable` of current stock per SKU from inventory events and emit `LowStockDetected` when it drops below a threshold.

### Scaling and fault tolerance

- Work is divided into **tasks**, one per input partition. Instances (and stream threads) share tasks; adding instances up to the partition count adds parallelism.
- State stores are backed by changelog topics. If an instance dies, another restores the store from the changelog and continues. Standby replicas (`num.standby.replicas`) speed up failover.
- With `exactly_once_v2`, reading input, updating state and writing output are atomic.
- Kafka 4.2 adds a built-in dead letter queue for Streams (KIP-1034), so records that fail processing or deserialization can be routed to a DLQ topic instead of stopping the application.

### Testing

`TopologyTestDriver` (from `kafka-streams-test-utils`) runs a topology in memory without a broker: pipe records into test input topics, advance wall-clock or stream time, and read test output topics. It is fast and deterministic, ideal for window logic.

### Key takeaways

- KStreams are events, KTables are latest-value views; state stores make aggregations and joins local and fast.
- Spring Boot runs a topology with `@EnableKafkaStreams` and a `StreamsBuilder` bean method.
- Tasks map to partitions; changelogs restore state; `exactly_once_v2` makes processing atomic.

---

## 3.25 Monitoring Kafka

**Learning objectives**

- Monitor brokers, topics, consumer lag and Spring clients.
- Build dashboards and alerts for ShopSphere's Kafka.

### Three layers

| Layer | Source | Tool |
| --- | --- | --- |
| Brokers and controllers | JMX metrics | Prometheus JMX exporter as a Java agent on each broker |
| Consumer lag | Committed offsets vs log end offsets | `kafka-exporter`, Burrow, or Kafbat UI |
| Spring clients | Kafka client metrics and Spring observations | Micrometer, through Spring Boot |

### Broker metrics that matter

| Metric (JMX) | Healthy | Meaning when not |
| --- | --- | --- |
| `UnderReplicatedPartitions` | 0 | Replicas behind; one more failure could block writes |
| `OfflinePartitionsCount` | 0 | Partitions with no leader: unavailable |
| `ActiveControllerCount` (summed across controllers) | 1 | No active controller, or split brain |
| `IsrShrinksPerSec` / `IsrExpandsPerSec` | Low, balanced | Replicas falling behind repeatedly |
| Request latency (Produce, FetchConsumer) p99 | Stable | Overloaded brokers or disks |
| `BytesInPerSec`, `BytesOutPerSec`, `MessagesInPerSec` | Expected trend | Traffic changes |
| Disk usage per broker | Below 70 to 80% | Retention misconfigured or growth |
| Request handler and network processor idle % | > 30% | Broker saturated |

### Consumer lag

Lag is the most important signal for consumers: it measures how far behind real time each service is.

```yaml
  kafka-exporter:
    image: danielqsj/kafka-exporter:latest       # pin a tested version
    command: ["--kafka.server=kafka:9092"]
    ports: ["9308:9308"]
```

| PromQL | Meaning |
| --- | --- |
| `sum by (consumergroup, topic) (kafka_consumergroup_lag)` | Total lag per service and topic |
| `max by (consumergroup, topic, partition) (kafka_consumergroup_lag)` | Hot partitions |
| `deriv(sum by (consumergroup) (kafka_consumergroup_lag)[10m:])` | Is lag growing? |

Lag in records is easier to collect; lag in **time** (how old the oldest unprocessed record is) is easier to reason about for SLOs. Burrow and some exporters estimate time lag.

### Spring client metrics and tracing

Spring Boot registers Kafka client metrics with Micrometer for clients created by its factories (`kafka_consumer_*`, `kafka_producer_*`, for example `kafka_consumer_fetch_manager_records_lag_max` and `kafka_producer_record_error_total`). Enable observations for timing and tracing:

```yaml
spring:
  kafka:
    template:
      observation-enabled: true
    listener:
      observation-enabled: true
```

That adds `spring_kafka_template_seconds` and `spring_kafka_listener_seconds` timers and propagates trace context in record headers, so a trace continues from Order Service's HTTP request through Kafka into Inventory's listener.

### Dashboard

| Row | Panels |
| --- | --- |
| Cluster health | Under-replicated and offline partitions; active controller; broker up |
| Throughput | Bytes and messages in/out per topic |
| Consumers | Lag per group and topic; lag growth; per-partition lag heat map |
| DLTs | Records per minute arriving in `*-dlt` topics |
| Clients | Producer error rate; listener p95 processing time; rebalances per group |
| Capacity | Disk use per broker; request latency p99 |

### Alerts

```yaml
groups:
  - name: kafka
    rules:
      - alert: KafkaUnderReplicatedPartitions
        expr: sum(kafka_server_replicamanager_underreplicatedpartitions) > 0
        for: 5m
        labels: { severity: warning }
        annotations:
          summary: "Under-replicated partitions: one more broker failure may block writes"

      - alert: KafkaOfflinePartitions
        expr: sum(kafka_controller_kafkacontroller_offlinepartitionscount) > 0
        for: 1m
        labels: { severity: critical }
        annotations:
          summary: "Offline partitions: some data is unavailable"

      - alert: KafkaConsumerLagGrowing
        expr: deriv(sum by (consumergroup) (kafka_consumergroup_lag)[15m:]) > 10
        for: 15m
        labels: { severity: warning }
        annotations:
          summary: "Consumer group {{ $labels.consumergroup }} is falling behind"

      - alert: KafkaDeadLetters
        expr: sum by (topic) (rate(kafka_topic_partition_current_offset{topic=~".*-dlt"}[10m])) > 0
        for: 5m
        labels: { severity: warning }
        annotations:
          summary: "Records arriving in {{ $labels.topic }}"
```

JMX metric names after the exporter's renaming rules depend on its configuration; confirm them in Prometheus before relying on these expressions.

### Key takeaways

- Monitor brokers (replication, controller, latency, disk), lag per group, and Spring client metrics.
- Lag growth is the primary consumer health signal; DLT arrival rate is the primary failure signal.
- Enable Spring Kafka observations for timing and trace propagation across services.

---

# Part 4: Advanced Messaging Patterns

## 4.1 Publish-Subscribe Pattern

**Learning objectives**

- Define publish-subscribe and contrast it with point-to-point messaging.
- Implement it in both Kafka and RabbitMQ.
- Know its design rules and pitfalls.

### The pattern

A publisher sends a message to a **channel**, not to a recipient. Every subscriber to that channel gets its own copy. The publisher does not know who, or how many, subscribers there are.

```mermaid
flowchart LR
    O[Order Service] -->|OrderCreated| CH((order events channel))
    CH --> I[Inventory]
    CH --> P[Payment]
    CH --> N[Notification]
    CH --> A[Analytics]
    CH -.->|"added later, no change to Order"| L[Loyalty]
```

| | Point-to-point | Publish-subscribe |
| --- | --- | --- |
| Each message reaches | One consumer | Every subscriber (one consumer per subscriber group) |
| Typical message | Command: "send this email" | Event: "order created" |
| Adding a recipient | Change routing or the sender | Subscribe; sender unchanged |

### In Kafka and RabbitMQ

| | Kafka | RabbitMQ |
| --- | --- | --- |
| Channel | Topic | Fanout or topic exchange |
| Subscriber | Consumer group (one per service) | A queue per subscribing service, bound to the exchange |
| Scaling inside a subscriber | More consumers in the group (up to partitions) | Competing consumers on that queue |
| Late subscriber sees past messages | Yes, within retention | No: only messages published after the queue is bound |

Both combine pub-sub between services with competing consumers inside each service.

### Design rules

- Publish **facts** in past tense (`OrderCreated`), not instructions to specific services.
- Make events useful to subscribers you have not met: include IDs and the data most consumers need (section 4.3).
- Never let the publisher wait for subscribers. If it needs an answer, it is a command or request, not an event.
- Document each channel: owner, schema, key, ordering, retention.

### Pitfalls

| Pitfall | Effect |
| --- | --- |
| Two services sharing one consumer group or queue | Each sees only part of the events |
| Subscribers depending on each other's processing order | Hidden coupling; races |
| "Event" that is really a command for one service | Coupling disguised as decoupling |
| Too many tiny topics per event type | Lost per-entity ordering across types; operational overhead |

### Key takeaways

- Pub-sub delivers a copy of each message to every subscriber; publishers stay unaware of them.
- Kafka uses consumer groups per service; RabbitMQ uses one queue per service bound to an exchange.
- Publish past-tense facts and never wait for subscribers.

---

## 4.2 Event Notification Pattern

**Learning objectives**

- Describe thin events that only announce a change.
- Weigh their benefits against the callback traffic they cause.

### The pattern

An event notification says **that** something happened and identifies it, with little or no data. Subscribers that need details call back to the source.

```mermaid
sequenceDiagram
    participant U as User Service
    participant K as Kafka
    participant N as Notification
    participant S as Search Indexer
    U->>K: UserProfileUpdated {userId: 42, changedFields: [email]}
    K->>N: event
    N->>U: GET /users/42  (needs the new email)
    K->>S: event
    S->>S: ignores: only cares about display names
```

```json
{
  "eventId": "0b8e...",
  "eventType": "UserProfileUpdated",
  "eventVersion": 1,
  "occurredAt": "2026-12-08T09:12:44Z",
  "aggregateType": "User",
  "aggregateId": "42",
  "payload": { "changedFields": ["email"] }
}
```

### Trade-offs

| Benefit | Cost |
| --- | --- |
| Small, stable event schema: few breaking changes | Callback traffic: N subscribers × M events requests |
| Subscribers always read current data | Runtime coupling: subscribers fail when the source is down |
| No sensitive data in the event stream | Callback may return a **newer** state than the event described |
| Easy to add | Latency: an extra round trip per event |

### When to use it

- Data is sensitive (personal details, payment data) and should stay behind the owning service's API.
- Data is large (documents, images).
- Few subscribers need the details; most only need to know the change happened.
- Subscribers need the **latest** state anyway, not the state at event time.

Including `changedFields` is a cheap improvement: subscribers ignore events irrelevant to them without calling back.

### Key takeaways

- Event notifications announce a change with IDs and little data; subscribers call back for details.
- They keep schemas small and data private but create callback load and runtime coupling.
- Use them for sensitive or large data, and add hints like `changedFields`.

---

## 4.3 Event-Carried State Transfer

**Learning objectives**

- Describe fat events that carry the state subscribers need.
- Build local read models from them.
- Manage the costs: size, staleness and schema coupling.

### The pattern

Events carry enough data that subscribers never need to call the source. Subscribers keep **local copies** of the data they need.

```mermaid
flowchart LR
    P[Product Service] -->|"ProductUpdated {sku, name, price, status}"| K[(shopsphere.product.catalog<br/>compacted)]
    K --> O[Order Service<br/>local product_view table]
    K --> S[Search Service<br/>search index]
    O -->|"place order: price lookup is local"| O
```

```json
{
  "eventType": "ProductUpdated",
  "aggregateId": "SKU-RED-MUG",
  "eventVersion": 2,
  "payload": {
    "sku": "SKU-RED-MUG",
    "name": "Red Mug 350 ml",
    "priceAmount": "12.90",
    "currency": "EUR",
    "status": "ACTIVE",
    "version": 17
  }
}
```

### Building a local replica

```java
@Component
public class ProductViewUpdater {

    private final ProductViewRepository views;

    public ProductViewUpdater(ProductViewRepository views) { this.views = views; }

    @Transactional
    @KafkaListener(id = "order-product-view", topics = "shopsphere.product.catalog")
    public void onProduct(@Header(KafkaHeaders.RECEIVED_KEY) String sku,
                          @Payload(required = false) EventEnvelope<ProductState> event) {
        if (event == null) {                                  // tombstone
            views.deleteById(sku);
            return;
        }
        ProductState p = event.payload();
        views.upsertIfNewer(sku, p.name(), p.priceAmount(), p.currency(), p.status(), p.version());
    }
}
```

```sql
-- upsertIfNewer: ignore stale or duplicate events using the source's version number
INSERT INTO product_view (sku, name, price_amount, currency, status, version)
VALUES (:sku, :name, :price, :currency, :status, :version)
ON CONFLICT (sku) DO UPDATE
   SET name = EXCLUDED.name, price_amount = EXCLUDED.price_amount,
       currency = EXCLUDED.currency, status = EXCLUDED.status, version = EXCLUDED.version
 WHERE product_view.version < EXCLUDED.version;
```

The version check makes the update idempotent and safe against reordering.

### Trade-offs

| Benefit | Cost |
| --- | --- |
| No runtime dependency: Order works while Product is down | Data is eventually consistent (stale for milliseconds to seconds) |
| Fast local reads | Storage duplicated in every subscriber |
| No callback load on the source | Larger events; schema changes affect more consumers |
| Compacted topics let new subscribers bootstrap the full state | Sensitive data spreads; deletion (GDPR) must reach every copy |

### Design tips

- Carry the **full current state** of the entity (not just changed fields), plus a version number. Subscribers then need no history to be correct.
- Use a compacted topic keyed by entity ID for current-state streams.
- Only replicate what subscribers need, and decide which service is authoritative. For money, the order should still record the price **at the moment of ordering**, confirmed by Product when placing the order if business rules require it.
- For personal data deletion, publish tombstones or deletion events and ensure every replica honors them.

### Key takeaways

- Fat events let subscribers keep local replicas and run without calling the source.
- Include full state and a version; upsert only if newer.
- Accept staleness, size and schema coupling; handle deletion across replicas.

---

## 4.4 Transactional Outbox Pattern

**Learning objectives**

- Explain the dual-write problem.
- Implement an outbox with a polling relay or change data capture.
- Operate the outbox: ordering, cleanup, multiple instances.

### The dual-write problem

A service must update its database **and** publish an event. Any order of doing both, without a shared transaction, can leave them inconsistent:

```mermaid
flowchart TD
    A["save order (DB commit)"] --> B{"publish OrderCreated"}
    B -->|succeeds| OK[Consistent]
    B -->|"crash / broker down"| BAD["Order exists, nobody knows:<br/>stock never reserved, never paid"]
```

Publishing inside the database transaction does not help: the publish might succeed and the commit fail, announcing an order that does not exist.

### The outbox

Write the event to an **outbox table in the same database transaction** as the business change. A separate relay publishes outbox rows to the broker and marks them sent.

```mermaid
flowchart LR
    subgraph svc["Order Service"]
        API[placeOrder] -->|"one DB transaction"| DB[("orders + outbox")]
    end
    DB --> RELAY["Relay<br/>(poller or Debezium CDC)"]
    RELAY -->|publish| K[(Kafka)]
    RELAY -->|"mark sent / log position"| DB
```

The relay publishes **at least once** (it may crash after publishing and before marking), so consumers must be idempotent, deduplicating on `eventId`.

### Outbox table

```sql
CREATE TABLE outbox_event (
    id              UUID PRIMARY KEY,               -- becomes eventId
    aggregate_type  VARCHAR(64)  NOT NULL,          -- "Order"
    aggregate_id    VARCHAR(64)  NOT NULL,          -- Kafka key
    event_type      VARCHAR(128) NOT NULL,
    event_version   INT          NOT NULL,
    topic           VARCHAR(255) NOT NULL,
    payload         JSONB        NOT NULL,          -- full envelope
    headers         JSONB,
    created_at      TIMESTAMPTZ  NOT NULL DEFAULT now(),
    published_at    TIMESTAMPTZ,
    attempts        INT          NOT NULL DEFAULT 0,
    last_error      TEXT
);
CREATE INDEX outbox_unpublished ON outbox_event (created_at) WHERE published_at IS NULL;
```

### Writing to the outbox

```java
@Service
public class OrderService {

    private final OrderRepository orders;
    private final OutboxWriter outbox;

    public OrderService(OrderRepository orders, OutboxWriter outbox) {
        this.orders = orders;
        this.outbox = outbox;
    }

    @Transactional
    public Order placeOrder(PlaceOrderCommand cmd, String correlationId) {
        Order order = orders.save(Order.pending(cmd));
        outbox.add("shopsphere.order.events", EventEnvelope.of(
                "OrderCreated", 1, "order-service", "Order", order.getId().toString(),
                correlationId, null, OrderCreated.from(order)));
        return order;                              // both rows commit together, or neither
    }
}
```

```java
@Component
public class OutboxWriter {

    private final OutboxRepository repo;
    private final JsonMapper mapper;

    public OutboxWriter(OutboxRepository repo, JsonMapper mapper) { this.repo = repo; this.mapper = mapper; }

    @Transactional(propagation = Propagation.MANDATORY)     // must join the caller's transaction
    public void add(String topic, EventEnvelope<?> event) {
        repo.save(new OutboxEvent(event.eventId(), event.aggregateType(), event.aggregateId(),
                event.eventType(), event.eventVersion(), topic, mapper.writeValueAsString(event)));
    }
}
```

`Propagation.MANDATORY` fails fast if someone writes to the outbox outside a transaction, which would defeat the pattern.

### Option 1: polling relay

```java
@Component
public class OutboxRelay {

    private static final Logger log = LoggerFactory.getLogger(OutboxRelay.class);
    private final OutboxRepository repo;
    private final KafkaTemplate<String, String> kafka;     // payload already serialized as JSON
    private final TransactionTemplate tx;

    public OutboxRelay(OutboxRepository repo, KafkaTemplate<String, String> kafka, TransactionTemplate tx) {
        this.repo = repo; this.kafka = kafka; this.tx = tx;
    }

    @Scheduled(fixedDelayString = "${shopsphere.outbox.poll-interval:500ms}")
    @SchedulerLock(name = "order-outbox-relay", lockAtMostFor = "PT1M")   // ShedLock: one instance at a time
    public void relay() {
        tx.executeWithoutResult(status -> {
            List<OutboxEvent> batch = repo.findUnpublishedForUpdate(100);   // ORDER BY created_at, FOR UPDATE SKIP LOCKED
            List<CompletableFuture<?>> sends = new ArrayList<>();
            for (OutboxEvent e : batch) {
                ProducerRecord<String, String> record = new ProducerRecord<>(e.getTopic(), e.getAggregateId(), e.getPayload());
                record.headers().add("eventId", e.getId().toString().getBytes(StandardCharsets.UTF_8));
                record.headers().add("eventType", e.getEventType().getBytes(StandardCharsets.UTF_8));
                sends.add(kafka.send(record));
            }
            try {
                CompletableFuture.allOf(sends.toArray(CompletableFuture[]::new)).get(30, TimeUnit.SECONDS);
                Instant now = Instant.now();
                batch.forEach(e -> e.markPublished(now));
            } catch (Exception ex) {
                log.warn("Outbox batch failed; will retry", ex);
                batch.forEach(e -> e.recordFailure(ex.getMessage()));
                // rows stay unpublished; the next run resends (duplicates are fine: consumers deduplicate)
            }
        });
    }
}
```

```sql
-- findUnpublishedForUpdate
SELECT * FROM outbox_event
 WHERE published_at IS NULL
 ORDER BY created_at
 LIMIT :limit
 FOR UPDATE SKIP LOCKED;
```

**Ordering.** One relay at a time (ShedLock) publishing in `created_at` order, with idempotent, in-order sends per partition, preserves per-aggregate order. Running several relays in parallel requires partitioning work by aggregate so one aggregate's events are never published by two relays at once.

**Cleanup.** Delete published rows after a few days with a scheduled job, or partition the table by day and drop old partitions.

### Option 2: change data capture with Debezium

Debezium reads the database's transaction log (PostgreSQL WAL, MySQL binlog) and turns inserts into the outbox table into Kafka records, with its **outbox event router** transformation routing each row to a topic and key.

```json
{
  "name": "order-outbox-connector",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname": "order-db",
    "database.port": "5432",
    "database.user": "debezium",
    "database.password": "${file:/secrets/order-db.properties:password}",
    "database.dbname": "orders",
    "topic.prefix": "orderdb",
    "table.include.list": "public.outbox_event",
    "plugin.name": "pgoutput",
    "transforms": "outbox",
    "transforms.outbox.type": "io.debezium.transforms.outbox.EventRouter",
    "transforms.outbox.table.field.event.id": "id",
    "transforms.outbox.table.field.event.key": "aggregate_id",
    "transforms.outbox.table.field.event.payload": "payload",
    "transforms.outbox.route.by.field": "topic",
    "transforms.outbox.route.topic.replacement": "${routedByValue}",
    "transforms.outbox.table.fields.additional.placement": "event_type:header:eventType",
    "value.converter": "org.apache.kafka.connect.storage.StringConverter"
  }
}
```

With CDC, the application inserts outbox rows and can delete them right away (Debezium reads the insert from the log); no polling, no `published_at`.

### Comparison

| | Polling relay | Debezium CDC |
| --- | --- | --- |
| Infrastructure | None beyond the app and a lock | Kafka Connect, Debezium, database log access |
| Latency | Poll interval (100 ms to 1 s) | Sub-second |
| Database load | Repeated queries | Reads the log; minimal |
| Ordering | Single relay or careful partitioning | Log order, per table |
| Operations | Simple, inside the service | Connector monitoring, replication slots |
| Good for | Most services, moderate volume | High volume, many services, platform teams |

The **inbox** pattern is the consumer-side counterpart: record each received `eventId` in an inbox (processed messages) table in the same transaction as the handling (section 4.9).

### Key takeaways

- Never dual-write; write the event to an outbox table in the business transaction.
- Publish with a polling relay (simple) or Debezium CDC (scalable); delivery is at-least-once.
- Preserve per-aggregate order, clean up published rows, and deduplicate in consumers.

---

## 4.5 Saga Pattern

**Learning objectives**

- Explain why distributed workflows need sagas instead of distributed transactions.
- Design steps, compensations and the pivot.
- Handle the lack of isolation.

### The problem

Placing an order touches four databases: Order, Inventory, Payment and (indirectly) Notification. A single ACID transaction across them is not available (section 4.14). A **saga** is a sequence of local transactions, each in one service, where each step publishes an event or message that triggers the next. If a step fails, **compensating transactions** undo the effects of the steps already completed.

```mermaid
flowchart LR
    T1["T1 Order: create PENDING"] --> T2["T2 Inventory: reserve stock"]
    T2 --> T3["T3 Payment: charge card<br/>(pivot)"]
    T3 --> T4["T4 Order: confirm"]
    T4 --> T5["T5 Notification: send confirmation"]
    T2 -. fails .-> C1["C1 Order: reject"]
    T3 -. fails .-> C2["C2 Inventory: release stock"]
    C2 -.-> C1
```

### Step types

| Type | Meaning | ShopSphere |
| --- | --- | --- |
| **Compensatable** | Can be undone by a compensating transaction | Create order (→ reject), reserve stock (→ release) |
| **Pivot** | The point of no return; after it, the saga must complete | Charge payment |
| **Retriable** | After the pivot; guaranteed to succeed eventually with retries | Confirm order, send notification |

Order compensatable steps before the pivot and retriable steps after it. Put the step most likely to fail (payment) as late as possible before irreversible effects, and make post-pivot steps simple enough to always succeed.

### Compensations

- A compensation is a **new transaction** that semantically undoes the step: refund instead of "un-charge", release instead of "un-reserve". The history remains visible.
- Compensations must be **idempotent** and **retriable**: they may run more than once and must not fail permanently.
- Some effects cannot be undone (an email sent). Delay them until after the pivot.

### The isolation problem

Saga steps commit immediately, so other transactions see intermediate states (an order PENDING, stock reserved but maybe released later). Anomalies: lost updates, dirty reads, fuzzy reads. Countermeasures:

| Countermeasure | Idea | ShopSphere |
| --- | --- | --- |
| **Semantic lock** | A state flag marks a record as in-progress | Order status `PENDING`; can't be shipped until `CONFIRMED` |
| **Commutative updates** | Design updates that can apply in any order | Stock adjustments as increments and decrements |
| **Pessimistic view** | Order steps to reduce business risk | Reserve stock before charging money |
| **Reread value** | Verify data hasn't changed before overwriting | Optimistic locking with `@Version` |
| **Versioning** | Record operations, reorder when needed | Event-sourced aggregates |

### Choreography or orchestration

| | Choreography (4.6) | Orchestration (4.7) |
| --- | --- | --- |
| Coordination | Each service reacts to events | A central orchestrator sends commands |
| Workflow visible in | Many services' code | One place |
| Coupling | Services know each other's events | Services know only the orchestrator's commands |
| Good for | 2 to 4 steps, simple flows | Many steps, branching, timeouts, complex compensation |

### Key takeaways

- A saga is a chain of local transactions with compensating transactions for rollback.
- Compensatable steps before the pivot, retriable steps after; compensations idempotent.
- Sagas lack isolation; use semantic locks, commutative updates and careful step ordering.

---

## 4.6 Choreography-Based Saga

**Learning objectives**

- Implement a saga where services react to each other's events.
- Know where choreography becomes hard to manage.

### The flow

```mermaid
sequenceDiagram
    participant O as Order
    participant K as Kafka
    participant I as Inventory
    participant P as Payment
    O->>K: OrderCreated
    K->>I: OrderCreated
    I->>K: StockReserved (or StockReservationFailed)
    K->>P: StockReserved
    P->>K: PaymentCompleted (or PaymentFailed)
    K->>O: PaymentCompleted → order CONFIRMED
    K->>I: PaymentFailed → release stock
    K->>O: PaymentFailed / StockReservationFailed → order REJECTED
```

### Implementation sketch

```java
// Inventory Service
@KafkaListener(id = "inventory-saga", topics = { "shopsphere.order.events", "shopsphere.payment.events" })
public void on(EventEnvelope<JsonNode> event) {
    switch (event.eventType()) {
        case "OrderCreated" -> inventory.tryReserve(event);           // emits StockReserved or StockReservationFailed via outbox
        case "PaymentFailed" -> inventory.release(event);             // compensation, emits StockReleased
        default -> { }
    }
}

// Payment Service
@KafkaListener(id = "payment-saga", topics = "shopsphere.inventory.events")
public void on(EventEnvelope<JsonNode> event) {
    if ("StockReserved".equals(event.eventType())) payments.charge(event);   // emits PaymentCompleted or PaymentFailed
}

// Order Service
@KafkaListener(id = "order-saga", topics = { "shopsphere.inventory.events", "shopsphere.payment.events" })
public void on(EventEnvelope<JsonNode> event) {
    switch (event.eventType()) {
        case "PaymentCompleted" -> orders.confirm(event);
        case "StockReservationFailed", "PaymentFailed" -> orders.reject(event);
        default -> { }
    }
}
```

Each handler runs a local transaction that updates the service's data, writes its outgoing event to the outbox, and records the incoming `eventId` for deduplication.

### Strengths and limits

| Strength | Limit |
| --- | --- |
| No central component; loose coupling at runtime | The workflow is spread over many services; hard to see and change |
| Simple for short flows | Cyclic dependencies between services' events |
| Each service owns its decisions | Timeouts ("payment never answered") have no natural owner |
| | Adding a step changes several services |
| | Testing the whole flow requires all services |

### Making it manageable

- Document the flow as a diagram in the repository (like the one above).
- Use correlation IDs and distributed tracing to follow one order across services.
- Give one service (usually Order) responsibility for timeouts: if no outcome arrives in N minutes, reject the order and publish `OrderRejected`, which triggers releases.
- Switch to orchestration when the flow outgrows a diagram you can explain in a minute.

### Key takeaways

- In choreography, services react to events and emit new ones; there is no coordinator.
- It suits short flows but scatters workflow logic and complicates timeouts.
- Document the flow, trace it, and assign timeout ownership.

---

## 4.7 Orchestration-Based Saga

**Learning objectives**

- Implement a saga orchestrator as a persistent state machine.
- Use commands and replies over messaging.
- Handle timeouts and retries in the orchestrator.

### The flow

```mermaid
sequenceDiagram
    participant OS as Order Saga Orchestrator
    participant I as Inventory
    participant P as Payment
    participant N as Notification
    OS->>I: ReserveStock command
    I-->>OS: StockReserved reply
    OS->>P: ChargePayment command
    P-->>OS: PaymentFailed reply
    OS->>I: ReleaseStock command (compensation)
    I-->>OS: StockReleased reply
    OS->>OS: order REJECTED
    OS->>N: (via OrderRejected event) notify customer
```

### State machine

```mermaid
stateDiagram-v2
    [*] --> RESERVING_STOCK : OrderCreated
    RESERVING_STOCK --> CHARGING_PAYMENT : StockReserved
    RESERVING_STOCK --> REJECTED : StockReservationFailed
    CHARGING_PAYMENT --> CONFIRMED : PaymentCompleted
    CHARGING_PAYMENT --> RELEASING_STOCK : PaymentFailed / timeout
    RELEASING_STOCK --> REJECTED : StockReleased
    CONFIRMED --> [*]
    REJECTED --> [*]
```

### Orchestrator

```java
@Entity
@Table(name = "order_saga")
public class OrderSaga {
    @Id private Long orderId;
    @Enumerated(EnumType.STRING) private SagaState state;
    private String correlationId;
    private Instant deadline;              // timeout for the current step
    private String failureReason;
    @Version private long version;
    // getters, transitions
}

@Service
public class OrderSagaOrchestrator {

    private final OrderSagaRepository sagas;
    private final OrderRepository orders;
    private final OutboxWriter outbox;

    // constructor omitted

    @Transactional
    public void start(Order order, String correlationId) {
        sagas.save(OrderSaga.start(order.getId(), correlationId, Instant.now().plusSeconds(30)));
        outbox.add("shopsphere.inventory.commands", command("ReserveStock", order, correlationId, ReserveStock.from(order)));
    }

    @Transactional
    public void onReply(EventEnvelope<JsonNode> reply) {
        OrderSaga saga = sagas.findById(Long.valueOf(reply.aggregateId())).orElseThrow();
        switch (saga.getState()) {
            case RESERVING_STOCK -> {
                if (is(reply, "StockReserved")) {
                    saga.moveTo(SagaState.CHARGING_PAYMENT, Instant.now().plusSeconds(60));
                    outbox.add("shopsphere.payment.commands", command("ChargePayment", saga, ChargePayment.from(orders.get(saga.getOrderId()))));
                } else if (is(reply, "StockReservationFailed")) {
                    reject(saga, "OUT_OF_STOCK");
                }
            }
            case CHARGING_PAYMENT -> {
                if (is(reply, "PaymentCompleted")) {
                    saga.moveTo(SagaState.CONFIRMED, null);
                    orders.confirm(saga.getOrderId());
                    outbox.add("shopsphere.order.events", event("OrderConfirmed", saga));
                } else if (is(reply, "PaymentFailed")) {
                    compensate(saga, "PAYMENT_FAILED");
                }
            }
            case RELEASING_STOCK -> {
                if (is(reply, "StockReleased")) reject(saga, saga.getFailureReason());
            }
            default -> { /* terminal state: duplicate or late reply, ignore */ }
        }
    }

    @Scheduled(fixedDelay = 5000)
    @SchedulerLock(name = "order-saga-timeouts", lockAtMostFor = "PT1M")
    @Transactional
    public void handleTimeouts() {
        for (OrderSaga saga : sagas.findExpired(Instant.now(), 100)) {
            switch (saga.getState()) {
                case RESERVING_STOCK -> reject(saga, "INVENTORY_TIMEOUT");        // nothing to undo yet... unless the reply is late
                case CHARGING_PAYMENT -> compensate(saga, "PAYMENT_TIMEOUT");
                case RELEASING_STOCK -> outbox.add("shopsphere.inventory.commands", command("ReleaseStock", saga, null)); // retry compensation
                default -> { }
            }
        }
    }

    private void compensate(OrderSaga saga, String reason) {
        saga.fail(SagaState.RELEASING_STOCK, reason, Instant.now().plusSeconds(30));
        outbox.add("shopsphere.inventory.commands", command("ReleaseStock", saga, null));
    }

    private void reject(OrderSaga saga, String reason) {
        saga.fail(SagaState.REJECTED, reason, null);
        orders.reject(saga.getOrderId(), reason);
        outbox.add("shopsphere.order.events", event("OrderRejected", saga));
    }
}
```

Points that make this robust:

- Saga state and outgoing commands commit together (outbox), so the orchestrator never loses its place.
- Replies that do not match the current state are ignored: duplicates and late replies are harmless.
- Timeouts drive compensation; a late `StockReserved` after an inventory timeout must be handled by participants: Inventory releases reservations for orders that were rejected (it consumes `OrderRejected`), or the orchestrator always sends `ReleaseStock` on rejection, which Inventory treats idempotently.
- A payment timeout is risky: the charge may have succeeded. Payment must support **querying** by order ID, and its refund command must be idempotent.

### Frameworks

| Option | Notes |
| --- | --- |
| Hand-written state machine (above) | Clear, testable, no new dependencies |
| Spring State Machine | Declarative state machines with persistence |
| Workflow engines: Temporal, Camunda, Conductor | Durable execution, visual workflows, timers, retries; more infrastructure |
| Axon Framework | Sagas plus event sourcing |

### Key takeaways

- An orchestrator is a persistent state machine that sends commands and reacts to replies.
- Commit state and outgoing commands together; ignore replies that do not match the state.
- Own timeouts in the orchestrator and make participant operations idempotent and queryable.

---

## 4.8 Event Sourcing

**Learning objectives**

- Explain storing state as a sequence of events.
- Rebuild state, use snapshots and build projections.
- Know when event sourcing is worth its complexity.

### The idea

Instead of storing the current state and overwriting it, store **every change as an event**. The current state is derived by replaying the events.

| Traditional (state) | Event sourced |
| --- | --- |
| `orders: id=42, status=SHIPPED, total=59.80` | `OrderPlaced(42, 59.80)` → `PaymentCaptured(42)` → `ItemRemoved(42, -10.00)` → `OrderShipped(42)` |
| History lost (or kept in a separate audit table) | History is the source of truth |

```mermaid
flowchart LR
    CMD[Command: ShipOrder] --> AGG["Load aggregate:<br/>replay events for order 42"]
    AGG --> DEC{Business rules OK?}
    DEC -->|yes| NEW["Append OrderShipped<br/>(expected version 3)"]
    NEW --> STORE[(Event store)]
    STORE --> PUB[Publish to Kafka]
    PUB --> PROJ1[Projection: order history view]
    PUB --> PROJ2[Projection: shipping dashboard]
```

### Aggregate

```java
public final class OrderAggregate {

    private long orderId;
    private OrderStatus status;
    private BigDecimal total = BigDecimal.ZERO;
    private long version;                                  // number of applied events
    private final List<OrderEvent> pending = new ArrayList<>();

    public static OrderAggregate rehydrate(List<OrderEvent> history) {
        OrderAggregate a = new OrderAggregate();
        history.forEach(a::apply);
        return a;
    }

    public void ship() {
        if (status != OrderStatus.PAID) throw new IllegalStateException("Order " + orderId + " is not paid");
        raise(new OrderShipped(orderId, Instant.now()));
    }

    private void raise(OrderEvent e) { apply(e); pending.add(e); }

    private void apply(OrderEvent e) {
        switch (e) {
            case OrderPlaced p -> { orderId = p.orderId(); total = p.total(); status = OrderStatus.PLACED; }
            case PaymentCaptured c -> status = OrderStatus.PAID;
            case OrderShipped s -> status = OrderStatus.SHIPPED;
            case OrderCancelled c -> status = OrderStatus.CANCELLED;
        }
        version++;
    }

    public List<OrderEvent> pendingEvents() { return List.copyOf(pending); }
    public long version() { return version; }
}
```

`OrderEvent` is a sealed interface, so the switch is exhaustive and the compiler flags unhandled event types.

### Event store

```sql
CREATE TABLE event_store (
    aggregate_id   VARCHAR(64) NOT NULL,
    version        BIGINT      NOT NULL,
    event_type     VARCHAR(128) NOT NULL,
    event_version  INT         NOT NULL,
    payload        JSONB       NOT NULL,
    occurred_at    TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (aggregate_id, version)          -- optimistic concurrency: duplicate version fails
);
```

Appending with `version = expected + 1` fails on the primary key if someone else appended first: optimistic concurrency without locks. Events from the store reach Kafka through the outbox or CDC.

**Kafka is not a good primary event store** for aggregates: it cannot efficiently load "all events for order 42" or enforce expected-version appends. Use a database (or EventStoreDB, Axon Server) as the store, and Kafka to distribute events.

### Snapshots

Replaying thousands of events per command is slow. Periodically store a **snapshot** (state at version N); load the snapshot, then replay only later events.

### Projections

Read models are built by consuming events (section 3.18 shows a projector with stored offsets). Because events are kept forever, you can build **new** projections from full history at any time, which is one of event sourcing's biggest benefits.

### When to use it

| Good fit | Poor fit |
| --- | --- |
| Audit is a hard requirement (finance, ledgers) | Simple CRUD |
| Business needs temporal queries ("state on March 1") | Teams new to event-driven design |
| Complex domains with rich behavior | Frequent ad hoc queries against current state only |
| Many different read models from the same data | Data with strict deletion requirements without a plan (crypto-shredding) |

Event sourcing is a choice per **aggregate**, not per system. In ShopSphere, a payment ledger is a good candidate; the product catalog is not.

### Key takeaways

- Event sourcing stores changes as events and derives state by replay.
- Use a database event store with versioned appends; distribute events via outbox or CDC to Kafka.
- Snapshots speed loading; projections give flexible read models; use it where history matters.

---

## 4.9 Idempotent Consumers

**Learning objectives**

- Explain why every consumer must be idempotent.
- Implement idempotency with a processed messages table, natural keys and version checks.

### Why

At-least-once delivery means **every** consumer eventually sees a duplicate: producer retries without idempotence, outbox relays resending after a crash, consumer crashes before committing, rebalances, DLQ replays, offset resets. A consumer is **idempotent** if processing a message twice has the same effect as processing it once.

### Techniques

| Technique | How | Good for |
| --- | --- | --- |
| **Naturally idempotent operations** | `SET status = 'CONFIRMED'`, upserts, deletes | State assignments |
| **Version or sequence check** | Apply only if `event.version > current.version` | Replicas of state (section 4.3) |
| **Unique business key** | Unique constraint on `(order_id)` in `stock_reservations` | Creating one thing per event |
| **Processed messages table (inbox)** | Insert `eventId` in the same transaction; duplicate key = already processed | General-purpose |
| **Idempotency key to external APIs** | Pass `eventId` as the provider's idempotency key | Payments, email providers |

### Processed messages table

```sql
CREATE TABLE processed_message (
    consumer      VARCHAR(100) NOT NULL,
    message_id    UUID         NOT NULL,
    processed_at  TIMESTAMPTZ  NOT NULL DEFAULT now(),
    PRIMARY KEY (consumer, message_id)
);
```

```java
@Component
public class IdempotencyGuard {

    private final JdbcClient jdbc;

    public IdempotencyGuard(JdbcClient jdbc) { this.jdbc = jdbc; }

    /** Returns true the first time; false for duplicates. Must run inside the handler's transaction. */
    @Transactional(propagation = Propagation.MANDATORY)
    public boolean firstTime(String consumer, UUID messageId) {
        int inserted = jdbc.sql("""
                INSERT INTO processed_message (consumer, message_id) VALUES (:c, :m)
                ON CONFLICT DO NOTHING
                """).param("c", consumer).param("m", messageId).update();
        return inserted == 1;
    }
}

@Service
public class InventoryReservationHandler {

    private final IdempotencyGuard guard;
    private final StockService stock;
    private final OutboxWriter outbox;

    // constructor omitted

    @Transactional
    public void reserve(EventEnvelope<?> event, OrderCreated order) {
        if (!guard.firstTime("inventory.reserve", event.eventId())) {
            return;                                   // duplicate: effects and outgoing event already committed
        }
        ReservationResult result = stock.reserve(order.orderId(), order.items());
        outbox.add("shopsphere.inventory.events", result.toEvent(event));
    }
}
```

Because the dedup row, the business change and the outgoing event commit in **one** transaction, a crash anywhere leaves either all or none of them. The redelivered message then either does the work (none committed) or is skipped (all committed).

### External side effects

Effects outside your database (an API call, an email) cannot join the transaction:

- Pass an **idempotency key** (`eventId` or `commandId`) to the external API when it supports one (payment providers do).
- Otherwise, record intent and outcome in your database, and check before calling again; accept a small duplicate risk where unavoidable (an email sent twice) and document it.

### Retention

Keep processed message IDs at least as long as duplicates can arrive: topic retention plus maximum replay window (for example 30 days), then delete old rows.

### Key takeaways

- Duplicates are certain with at-least-once delivery; every consumer must be idempotent.
- Commit the dedup record, business change and outgoing events in one transaction.
- Use idempotency keys for external APIs; retain dedup records for the replay window.

---

## 4.10 Exactly-Once Processing

**Learning objectives**

- Separate exactly-once delivery from exactly-once effects.
- Know what Kafka's exactly-once semantics cover.
- Achieve effectively-once processing end to end.

### Delivery vs effect

Exactly-once **delivery** over an unreliable network is impossible in general: a sender that gets no acknowledgment cannot know whether the message arrived. What systems provide is **exactly-once effect** (also called effectively-once): messages may be delivered more than once, but their effects are applied once.

```mermaid
flowchart LR
    A["At-least-once delivery"] --> PLUS(("+"))
    B["Idempotent or transactional processing"] --> PLUS
    PLUS --> C["Exactly-once effect"]
```

### What Kafka EOS covers

| Scope | Mechanism | Exactly-once? |
| --- | --- | --- |
| Producer → Kafka (retries) | Idempotent producer | Yes, per partition and producer session |
| Kafka → process → Kafka | Transactions + `read_committed` + offsets in the transaction (section 3.22) | Yes |
| Kafka Streams | `exactly_once_v2` | Yes, for state stores and output topics |
| Kafka → your database | Not covered by Kafka | Only with offsets in the DB transaction or idempotent writes |
| Kafka → external API or email | Not covered | Only with idempotency keys on the other side |
| Database → Kafka | Not covered | Outbox + idempotent consumers |

### Effectively-once options

| Path | Approach |
| --- | --- |
| Kafka → Kafka | Kafka transactions or Kafka Streams with `exactly_once_v2` |
| Kafka → DB | Inbox table (section 4.9) or store offsets with results (section 3.18) |
| DB → Kafka | Transactional outbox; consumers deduplicate |
| Anything → external API | Idempotency keys |
| RabbitMQ → DB | Publisher confirms + manual ack + inbox table |

### ShopSphere

ShopSphere aims for **effectively-once** everywhere money or stock is involved: outbox on every producer, inbox or natural keys on every consumer, idempotency keys toward the payment provider. Kafka transactions are used only in pure Kafka-to-Kafka processors (analytics streams).

### Key takeaways

- Exactly-once delivery is not achievable; exactly-once effect is.
- Kafka EOS covers Kafka-to-Kafka processing, not databases or external systems.
- Combine at-least-once delivery with idempotent or transactional processing.

---

## 4.11 At-Least-Once and At-Most-Once Delivery

**Learning objectives**

- Configure each guarantee in Kafka and RabbitMQ.
- Choose per use case.

Section 1.8 introduced the guarantees. This section is the configuration reference.

### Configuration matrix

| Guarantee | Kafka producer | Kafka consumer | RabbitMQ publisher | RabbitMQ consumer |
| --- | --- | --- | --- | --- |
| **At-most-once** | `acks=0` or no retries | Commit before processing (or auto-commit with fast timers) | No confirms | `acknowledge-mode: none` (auto ack on delivery) |
| **At-least-once** | `acks=all`, idempotence, retries; outbox | Commit after processing (Spring default) | Publisher confirms + returns; outbox | `acknowledge-mode: auto` (Spring acks after the listener returns) or manual after processing |
| **Effectively-once** | As at-least-once (+ transactions for Kafka→Kafka) | As at-least-once + idempotent handlers | As at-least-once | As at-least-once + idempotent handlers |

Note the naming trap: RabbitMQ's protocol-level "auto ack" (Spring `AcknowledgeMode.NONE`) means at-most-once, while Spring's `AcknowledgeMode.AUTO` acknowledges after the listener completes, which is at-least-once.

### Choosing

| Use case | Guarantee | Why |
| --- | --- | --- |
| Orders, payments, stock | Effectively-once | Business correctness |
| Notifications | At-least-once with dedup on `commandId` | Missing is worse than rare duplicates |
| Metrics, telemetry, click streams | At-most-once acceptable | Losing a few points is fine; throughput matters |
| Cache invalidation | At-least-once | Extra invalidations are harmless |
| Live location or price ticks | At-most-once | Only the latest value matters |

### Key takeaways

- At-most-once: acknowledge before processing; at-least-once: after processing with reliable publishing.
- Effectively-once is at-least-once plus idempotent processing.
- Watch the RabbitMQ naming trap between protocol auto-ack and Spring's AUTO mode.

---

## 4.12 Message Deduplication

**Learning objectives**

- Know where duplicates come from and where to remove them.
- Compare broker-level and consumer-level deduplication.

### Sources of duplicates

| Source | Layer |
| --- | --- |
| Producer retry after a lost acknowledgment | Producer → broker |
| Outbox relay crash after publishing, before marking | Application → broker |
| User double-clicks "Place order" | Client → API |
| Consumer crash before commit or ack | Broker → consumer |
| Rebalance, redelivery after timeout | Broker → consumer |
| DLQ replay, offset reset | Operations |

### Where to deduplicate

| Layer | Mechanism | Removes |
| --- | --- | --- |
| API | Idempotency key header (`Idempotency-Key`) stored with the created resource | Client retries, double submits |
| Kafka producer | `enable.idempotence=true` | Producer retry duplicates (per session) |
| RabbitMQ | No general built-in dedup for classic or quorum queues; streams support publisher dedup by publishing ID and producer name | Stream publisher retries |
| Consumer | Inbox table, natural keys, version checks | **Everything**, including all the above |

Broker-level dedup only covers part of the path. **Consumer-level deduplication is the one that always works**, so it is mandatory; the others reduce how often it triggers.

### Deduplication keys

| Key | Use |
| --- | --- |
| `eventId` (UUID created once, with the event in the outbox) | Default for events |
| `commandId` | Commands such as notifications |
| Business key: `(orderId, eventType)` | When upstream may generate new IDs for the same fact |
| Content hash | Last resort for sources without IDs |

The ID must be created **once**, when the fact is recorded, and reused on every retry. Generating a new UUID on each send attempt defeats deduplication.

### Time-window dedup

For high-volume streams where a database insert per message is too expensive, keep recent IDs in Redis with a TTL (`SET key 1 NX EX 86400`). It is cheaper but weaker: it is not transactional with your database write, so a crash between the Redis set and the DB commit can lose a message (or, with the opposite order, process it twice). Use it where rare errors are acceptable.

### Key takeaways

- Duplicates come from clients, producers, relays, consumers and operations.
- Consumer-level dedup is mandatory; producer and API dedup reduce frequency.
- Create IDs once at the source and reuse them on every retry.

---

## 4.13 Event Versioning

**Learning objectives**

- Classify schema changes as compatible or breaking.
- Evolve events with versions, upcasting and parallel topics.

### Compatible and breaking changes

| Change | JSON consumers (tolerant reader) | Avro under `FULL` |
| --- | --- | --- |
| Add an optional field | Compatible | Compatible with a default |
| Remove an optional field | Compatible if consumers do not require it | Compatible if it had a default |
| Rename a field | **Breaking** | **Breaking** (use aliases carefully) |
| Change a field type | **Breaking** | **Breaking** (except some promotions) |
| Change meaning (cents → euros) | **Breaking and invisible** | **Breaking and invisible** |
| Add an enum value | Breaking for strict consumers | Breaking without an enum default |

### Rules

1. **Tolerant reader**: consumers ignore unknown fields (`FAIL_ON_UNKNOWN_PROPERTIES=false`, the Spring Boot default for Jackson) and unknown event types.
2. **Additive changes only** within a version.
3. Breaking changes get a **new version** (`eventVersion: 2`) and a migration plan.
4. Never change a field's meaning without a new name or version.

### Strategies for breaking changes

| Strategy | How | Trade-off |
| --- | --- | --- |
| **Version in the envelope** | Same topic; `eventVersion` 1 and 2 coexist; consumers dispatch on version | Consumers handle both during migration |
| **Dual publishing** | Producer publishes v1 and v2 for a period | Producer complexity; ordering between the two |
| **New topic** | `shopsphere.order.events.v2`; consumers migrate; old topic retired | Clean, but per-key ordering across topics is lost |
| **Upcasting** | Consumers (or a shared library) convert old versions to the newest model on read | Consumers code against one model; needs conversion logic |

### Upcasting

```java
@Component
public class OrderCreatedUpcaster {

    private final JsonMapper mapper;

    public OrderCreatedUpcaster(JsonMapper mapper) { this.mapper = mapper; }

    /** v1 had "totalCents" (long); v2 has "total" (decimal string) and "currency". */
    public OrderCreatedV2 toLatest(EventEnvelope<JsonNode> event) {
        return switch (event.eventVersion()) {
            case 1 -> {
                JsonNode p = event.payload();
                yield new OrderCreatedV2(p.get("orderId").asLong(), p.get("userId").asLong(),
                        BigDecimal.valueOf(p.get("totalCents").asLong(), 2), "EUR",
                        mapper.convertValue(p.get("items"), new TypeReference<List<OrderItem>>() { }));
            }
            case 2 -> mapper.treeToValue(event.payload(), OrderCreatedV2.class);
            default -> throw new UnsupportedEventVersionException(event.eventType(), event.eventVersion());
        };
    }
}
```

`UnsupportedEventVersionException` is non-retryable (section 3.20): a consumer that is too old for a new version sends the event to the DLT, which alerts the team to upgrade, and replay works once it is upgraded.

### Rollout order

1. Deploy consumers that understand v1 **and** v2.
2. Deploy the producer emitting v2.
3. Wait until no v1 events remain within retention (or upcast them forever if events are kept forever, as in event sourcing).
4. Remove v1 handling.

### Key takeaways

- Consumers must be tolerant readers; producers make additive changes within a version.
- Breaking changes need a new version, with consumers upgraded first.
- Upcast old versions to the latest model; reject unknown versions to the DLT.

---

## 4.14 Distributed Transactions

**Learning objectives**

- Explain two-phase commit and XA.
- Understand why microservices avoid them and what replaces them.

### Two-phase commit

```mermaid
sequenceDiagram
    participant TM as Transaction manager
    participant DB1 as Order DB
    participant DB2 as Inventory DB
    TM->>DB1: prepare
    TM->>DB2: prepare
    DB1-->>TM: ready (locks held)
    DB2-->>TM: ready (locks held)
    TM->>DB1: commit
    TM->>DB2: commit
    Note over TM,DB2: if TM fails after prepare,<br/>participants hold locks until it recovers
```

XA is the standard interface for 2PC between a transaction manager (Atomikos, Narayana) and resources (databases, some message brokers).

### Why microservices avoid it

| Problem | Effect |
| --- | --- |
| **Blocking** | Prepared participants hold locks until the coordinator decides; a coordinator failure blocks them |
| **Availability** | All participants must be up; availability is the product of each one's |
| **Latency** | Extra round trips and long-held locks reduce throughput |
| **Support** | Kafka does not support XA; RabbitMQ does not; many cloud databases and managed services do not |
| **Coupling** | Services share a transaction manager and must expose their databases to it, breaking service autonomy |
| **CAP** | Under network partitions, 2PC chooses consistency over availability for the whole flow |

### What replaces it

| Need | Pattern |
| --- | --- |
| Update DB and publish event atomically | Transactional outbox (4.4) |
| Consume message and update DB exactly once | Inbox / idempotent consumer (4.9) |
| Multi-service business transaction | Saga with compensations (4.5 to 4.7) |
| Atomic multi-topic write in Kafka | Kafka transactions (3.22) |
| Read consistency across services | Accept eventual consistency, design UX for it (4.15) |

### When 2PC is still reasonable

Inside one service, across two databases you control that both support XA, in an on-premises system where latency and availability needs are modest. Even then, consider whether one database or an outbox removes the need.

### Key takeaways

- 2PC coordinates atomic commits but blocks, couples and reduces availability.
- Kafka and RabbitMQ do not support XA; microservices use outbox, inbox and sagas instead.
- Accept eventual consistency between services and design for it.

---

## 4.15 Eventual Consistency in Microservices

**Learning objectives**

- Design user experiences and APIs for eventual consistency.
- Measure and bound inconsistency windows.
- Detect and repair divergence.

Section 1.13 introduced eventual consistency. This section focuses on operating with it across a system.

### Where ShopSphere is eventually consistent

| Data | Source of truth | Copies | Typical lag |
| --- | --- | --- | --- |
| Order status | Order Service | Order history view, notifications, analytics | < 1 s |
| Product price and status | Product Service | Order's product view, search index | < 1 s |
| Stock levels | Inventory Service | Product page "in stock" badge | Seconds |
| User email | User Service | Notification's contact cache | < 1 s |

### UX patterns

| Pattern | Example |
| --- | --- |
| Return a **pending** state honestly | `202 Accepted` + `{"orderId": 42, "status": "PENDING"}`, with a status URL |
| **Read your own writes** | After placing an order, the UI shows the order from the response, not from a lagging list |
| Push updates | WebSocket or server-sent events when the order becomes `CONFIRMED` |
| Polling with backoff | Client polls `GET /orders/42` until a terminal status |
| Show freshness | "Stock updated a few seconds ago" for non-critical views |
| Re-validate at decision points | Stock and price checked again at checkout, not trusted from a cached page |

### Bounding the window

- Measure end-to-end lag: `now − occurredAt` at the consumer, as a histogram metric per event type and consumer.
- Define SLOs: "95% of order events processed by all consumers within 2 s".
- Alert on consumer lag (sections 2.20 and 3.25) before users notice.

```java
@Component
public class EventLagRecorder {

    private final MeterRegistry registry;

    public EventLagRecorder(MeterRegistry registry) { this.registry = registry; }

    public void record(String consumer, EventEnvelope<?> event) {
        Timer.builder("shopsphere.event.lag")
             .tag("consumer", consumer)
             .tag("eventType", event.eventType())
             .publishPercentileHistogram()
             .register(registry)
             .record(Duration.between(event.occurredAt(), Instant.now()));
    }
}
```

### Detecting and repairing divergence

Copies can diverge despite good engineering (bugs, events lost to misconfiguration, manual DB fixes):

| Technique | How |
| --- | --- |
| **Reconciliation jobs** | Periodically compare source and copy (counts, checksums per day, sample records) and report differences |
| **Replays** | Rebuild a projection from the topic (section 3.18) |
| **Compacted state topics** | A new consumer or repaired copy reloads the full current state |
| **Periodic snapshots** | Source publishes full state on a schedule for copies to resync |
| **Stuck-saga detection** | Query orders `PENDING` older than N minutes; alert and resolve |

```sql
-- Stuck orders: should have reached a terminal state long ago
SELECT id, status, created_at FROM orders
 WHERE status = 'PENDING' AND created_at < now() - interval '15 minutes';
```

### Key takeaways

- Know which data is eventually consistent, who owns the truth, and the typical lag.
- Design UX with pending states, read-your-writes, push updates and re-validation.
- Measure lag against SLOs, and reconcile or replay to repair divergence.

---

# Part 5: ShopSphere Implementation

This part assembles everything into ShopSphere's working asynchronous backbone. It uses the decisions made earlier:

- **Kafka** carries domain events and saga commands, published through the **transactional outbox**.
- **RabbitMQ** carries notification work (email, SMS, push) as `NotificationCommand`s.
- The **Order Service orchestrates** the order saga (section 4.7).
- Every consumer is **idempotent** (section 4.9).

### Topology overview

```mermaid
flowchart LR
    subgraph kafka["Kafka"]
        UE[(shopsphere.user.events)]
        OE[(shopsphere.order.events)]
        IC[(shopsphere.inventory.commands)]
        IE[(shopsphere.inventory.events)]
        PC[(shopsphere.payment.commands)]
        PE[(shopsphere.payment.events)]
    end
    subgraph rabbit["RabbitMQ"]
        NX{{notifications<br/>topic exchange}}
        QE[[notifications.email]]
        QS[[notifications.sms]]
        QP[[notifications.push]]
    end
    US[User Service] -->|outbox| UE
    OS[Order Service<br/>+ saga orchestrator] -->|outbox| OE
    OS -->|outbox| IC
    OS -->|outbox| PC
    IC --> INV[Inventory Service]
    INV -->|outbox| IE
    PC --> PAY[Payment Service]
    PAY -->|outbox| PE
    IE --> OS
    PE --> OS
    UE --> NS[Notification Service]
    OE --> NS
    NS --> NX
    NX --> QE & QS & QP
    QE & QS & QP --> W[Notification workers]
```

### Topics and queues

| Channel | Producer | Consumers | Key |
| --- | --- | --- | --- |
| `shopsphere.user.events` | User | Notification, Analytics | `userId` |
| `shopsphere.order.events` | Order | Notification, Analytics, Order history | `orderId` |
| `shopsphere.inventory.commands` | Order (orchestrator) | Inventory | `orderId` |
| `shopsphere.inventory.events` | Inventory | Order (orchestrator), Analytics | `orderId` |
| `shopsphere.payment.commands` | Order (orchestrator) | Payment | `orderId` |
| `shopsphere.payment.events` | Payment | Order (orchestrator), Analytics | `orderId` |
| RabbitMQ `notifications` → `notifications.{email,sms,push}` | Notification | Notification workers | routing key `<channel>.<template>.<priority>` |

### Shared library

All services depend on a small `shopsphere-messaging-common` module containing:

| Class | Purpose |
| --- | --- |
| `EventEnvelope<T>` | The envelope record (section 1.7) |
| `OutboxEvent`, `OutboxWriter`, `OutboxRelay` | Outbox (section 4.4), configured per service |
| `IdempotencyGuard` | Inbox deduplication (section 4.9) |
| `EventLagRecorder` | Lag metrics (section 4.15) |
| `KafkaErrorHandlingConfig` | Shared `DefaultErrorHandler` with DLT (section 3.20) |
| Exceptions | `InvalidEventException`, `UnsupportedEventVersionException` (non-retryable) |

Keep it small: infrastructure only. Event payload classes belong to each service (consumers define their own view of the events they read), avoiding a shared domain model.

---

## 5.1 User Registration Events

**Learning objectives**

- Publish `UserRegistered` reliably from the User Service.
- Consume it in Notification to send a welcome email.

### Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant U as User Service
    participant DB as User DB
    participant R as Outbox relay
    participant K as Kafka
    participant N as Notification
    C->>U: POST /users
    U->>DB: INSERT user + INSERT outbox (one tx)
    U-->>C: 201 Created
    R->>DB: poll outbox
    R->>K: UserRegistered (key userId)
    K->>N: UserRegistered
    N->>N: send welcome email command (section 5.6)
```

### Event

```java
package com.shopsphere.user.events;

public record UserRegistered(long userId, String email, String firstName, String locale,
                             boolean marketingOptIn, Instant registeredAt) { }
```

Carrying `email`, `firstName` and `locale` (event-carried state, section 4.3) lets Notification send a welcome email without calling the User Service. If your privacy policy forbids personal data in the event stream, publish only `userId` and have Notification call the User Service (event notification, section 4.2).

### Producer

```java
@Service
public class RegistrationService {

    private final UserRepository users;
    private final OutboxWriter outbox;
    private final PasswordEncoder encoder;

    public RegistrationService(UserRepository users, OutboxWriter outbox, PasswordEncoder encoder) {
        this.users = users; this.outbox = outbox; this.encoder = encoder;
    }

    @Transactional
    public User register(RegisterUserRequest req, String correlationId) {
        if (users.existsByEmail(req.email())) throw new EmailAlreadyRegisteredException(req.email());
        User user = users.save(User.create(req.email(), encoder.encode(req.password()), req.firstName(), req.locale(),
                req.marketingOptIn()));
        outbox.add("shopsphere.user.events", EventEnvelope.of(
                "UserRegistered", 1, "user-service", "User", user.getId().toString(), correlationId, null,
                new UserRegistered(user.getId(), user.getEmail(), user.getFirstName(), user.getLocale(),
                        user.isMarketingOptIn(), user.getCreatedAt())));
        return user;
    }
}
```

### Consumer (Notification)

```java
@Component
public class UserEventsListener {

    private final IdempotencyGuard guard;
    private final NotificationCommandPublisher notifications;
    private final JsonMapper mapper;

    // constructor omitted

    @Transactional
    @KafkaListener(id = "notification-user-events", topics = "shopsphere.user.events")
    public void on(EventEnvelope<JsonNode> event) {
        if (!"UserRegistered".equals(event.eventType())) return;
        if (!guard.firstTime("notification.user-registered", event.eventId())) return;

        UserRegistered user = mapper.treeToValue(event.payload(), UserRegistered.class);
        notifications.send(NotificationCommand.email(
                "welcome", user.email(),
                Map.of("firstName", user.firstName(), "locale", user.locale()),
                false, event.correlationId(), event.eventId()));
    }
}
```

`NotificationCommandPublisher` writes to RabbitMQ (section 5.6). The dedup row commits with the Notification database transaction; the RabbitMQ publish is outside it, so Notification uses its own outbox for commands (section 5.10) or accepts rare duplicates, which workers remove by deduplicating on `commandId`.

### Key takeaways

- `UserRegistered` is written to the outbox in the registration transaction.
- Notification consumes it idempotently and turns it into a welcome email command.
- Decide deliberately whether personal data travels in events.

---

## 5.2 Order Creation Events

**Learning objectives**

- Create an order, start the saga and publish `OrderCreated` in one transaction.
- Return an honest asynchronous response to the client.

### API

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    private final OrderService orders;

    public OrderController(OrderService orders) { this.orders = orders; }

    @PostMapping
    public ResponseEntity<OrderResponse> place(@Valid @RequestBody PlaceOrderRequest req,
                                               @RequestHeader("Idempotency-Key") UUID idempotencyKey,
                                               @AuthenticationPrincipal Jwt jwt) {
        Order order = orders.placeOrder(PlaceOrderCommand.from(req, jwt.getSubject(), idempotencyKey),
                MDC.get("traceId"));
        return ResponseEntity.accepted()
                .location(URI.create("/api/orders/" + order.getId()))
                .body(OrderResponse.from(order));            // status PENDING
    }
}
```

`202 Accepted` with status `PENDING` and a `Location` header tells the client the outcome follows asynchronously (section 4.15).

### Service

```java
@Service
public class OrderService {

    private final OrderRepository orders;
    private final OutboxWriter outbox;
    private final OrderSagaOrchestrator saga;

    // constructor omitted

    @Transactional
    public Order placeOrder(PlaceOrderCommand cmd, String correlationId) {
        Optional<Order> existing = orders.findByIdempotencyKey(cmd.idempotencyKey());
        if (existing.isPresent()) return existing.get();              // client retry: same order back

        Order order = orders.save(Order.pending(cmd));                  // unique constraint on idempotency_key
        outbox.add("shopsphere.order.events", EventEnvelope.of(
                "OrderCreated", 1, "order-service", "Order", order.getId().toString(),
                correlationId, null, OrderCreated.from(order)));
        saga.start(order, correlationId);                               // saga row + ReserveStock command (outbox)
        return order;
    }
}
```

One transaction writes four things: the order, `OrderCreated`, the saga state, and the `ReserveStock` command. Either all exist or none do.

### Event

```java
public record OrderCreated(long orderId, long userId, String currency, BigDecimal total,
                           List<Line> items, String shippingCountry, Instant placedAt) {
    public record Line(String sku, int quantity, BigDecimal unitPrice) { }

    public static OrderCreated from(Order o) {
        return new OrderCreated(o.getId(), o.getUserId(), o.getCurrency(), o.getTotal(),
                o.getLines().stream().map(l -> new Line(l.getSku(), l.getQuantity(), l.getUnitPrice())).toList(),
                o.getShippingAddress().country(), o.getCreatedAt());
    }
}
```

### Key takeaways

- The API returns `202 Accepted` with a pending order and a status URL.
- An idempotency key turns client retries into the same order.
- The order, its event, the saga state and the first command commit in one transaction.

---

## 5.3 Inventory Reservation Events

**Learning objectives**

- Handle `ReserveStock` and `ReleaseStock` commands idempotently.
- Reserve stock safely under concurrency.

### Commands and replies

| Incoming command | Outcome events (`shopsphere.inventory.events`) |
| --- | --- |
| `ReserveStock {orderId, items}` | `StockReserved {orderId, reservationId}` or `StockReservationFailed {orderId, reason, unavailableSkus}` |
| `ReleaseStock {orderId}` | `StockReleased {orderId}` (also when nothing was reserved) |

### Schema

```sql
CREATE TABLE stock (
    sku        VARCHAR(64) PRIMARY KEY,
    available  INT NOT NULL CHECK (available >= 0),
    reserved   INT NOT NULL DEFAULT 0 CHECK (reserved >= 0),
    version    BIGINT NOT NULL DEFAULT 0
);

CREATE TABLE stock_reservation (
    order_id    BIGINT PRIMARY KEY,                -- one reservation per order: natural idempotency
    status      VARCHAR(16) NOT NULL,              -- RESERVED, RELEASED, COMMITTED
    lines       JSONB NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Listener

```java
@Component
public class InventoryCommandListener {

    private final ReservationService reservations;
    private final JsonMapper mapper;

    // constructor omitted

    @KafkaListener(id = "inventory-commands", topics = "shopsphere.inventory.commands")
    public void on(EventEnvelope<JsonNode> command) {
        switch (command.eventType()) {
            case "ReserveStock" -> reservations.reserve(command, mapper.treeToValue(command.payload(), ReserveStock.class));
            case "ReleaseStock" -> reservations.release(command);
            default -> throw new InvalidEventException("Unknown inventory command " + command.eventType());
        }
    }
}
```

Unknown **commands** are errors (they are addressed to Inventory), unlike unknown events, which are ignored.

### Service

```java
@Service
public class ReservationService {

    private final IdempotencyGuard guard;
    private final StockRepository stock;
    private final ReservationRepository reservations;
    private final OutboxWriter outbox;

    // constructor omitted

    @Transactional
    public void reserve(EventEnvelope<?> cmd, ReserveStock req) {
        if (!guard.firstTime("inventory.reserve", cmd.eventId())) return;
        if (reservations.existsById(req.orderId())) {                         // already handled under another command ID
            replyFromExisting(cmd, req.orderId());
            return;
        }

        List<String> unavailable = new ArrayList<>();
        for (ReserveStock.Line line : req.items()) {
            // conditional update: no read-modify-write race
            int updated = stock.reserve(line.sku(), line.quantity());
            // UPDATE stock SET available = available - :q, reserved = reserved + :q, version = version + 1
            //  WHERE sku = :sku AND available >= :q
            if (updated == 0) unavailable.add(line.sku());
        }

        if (!unavailable.isEmpty()) {
            TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();   // undo partial reservations
            recordFailureInNewTransaction(cmd, req, unavailable);
            return;
        }

        reservations.save(StockReservation.reserved(req.orderId(), req.items()));
        outbox.add("shopsphere.inventory.events", reply(cmd, "StockReserved", new StockReserved(req.orderId())));
    }

    @Transactional
    public void release(EventEnvelope<?> cmd) {
        if (!guard.firstTime("inventory.release", cmd.eventId())) return;
        long orderId = Long.parseLong(cmd.aggregateId());
        reservations.findById(orderId)
                .filter(r -> r.getStatus() == ReservationStatus.RESERVED)
                .ifPresent(r -> {
                    r.getLines().forEach(l -> stock.release(l.sku(), l.quantity()));
                    r.markReleased();
                });
        if (reservations.findById(orderId).isEmpty()) {
            reservations.save(StockReservation.releasedWithoutReserve(orderId));   // blocks a late ReserveStock
        }
        outbox.add("shopsphere.inventory.events", reply(cmd, "StockReleased", new StockReleased(orderId)));
    }
}
```

Design points:

- **Conditional updates** (`WHERE available >= :q`) prevent overselling without explicit locks.
- **All-or-nothing**: if any line fails, the transaction rolls back, and the failure reply is written in a **separate** transaction (`recordFailureInNewTransaction` uses `Propagation.REQUIRES_NEW` through another bean, inserting the dedup row and the `StockReservationFailed` outbox event).
- **Release is idempotent and always replies**, even if nothing was reserved, so the orchestrator never waits forever.
- A `RELEASED` record created by a release that arrives first makes a **late** `ReserveStock` reply `StockReservationFailed`, handling the timeout race described in section 4.7.
- `replyFromExisting` re-emits the outcome for a reservation that already exists, so a resent command still gets a reply.

### Key takeaways

- Inventory handles reserve and release commands idempotently and always replies.
- Conditional SQL updates prevent overselling; failures roll back all lines.
- Releases arriving before reservations block late reservations.

---

## 5.4 Payment Processing Events

**Learning objectives**

- Charge payments idempotently through an external provider.
- Handle provider timeouts and unknown outcomes.

### Commands and replies

| Incoming command | Outcome events (`shopsphere.payment.events`) |
| --- | --- |
| `ChargePayment {orderId, userId, amount, currency, paymentMethodId}` | `PaymentCompleted {orderId, paymentId}` or `PaymentFailed {orderId, reason}` |
| `RefundPayment {orderId}` | `PaymentRefunded {orderId}` |

### Service

```java
@Service
public class PaymentService {

    private final IdempotencyGuard guard;
    private final PaymentRepository payments;
    private final PayFastClient provider;               // external payment provider
    private final OutboxWriter outbox;
    private final TransactionTemplate tx;

    // constructor omitted

    public void charge(EventEnvelope<?> cmd, ChargePayment req) {
        // 1. Record intent (own transaction) so we never charge without a record
        Payment payment = tx.execute(s -> {
            if (!guard.firstTime("payment.charge", cmd.eventId())) return null;
            return payments.findByOrderId(req.orderId())
                    .orElseGet(() -> payments.save(Payment.initiated(req)));
        });
        if (payment == null || payment.isTerminal()) {
            if (payment != null) tx.executeWithoutResult(s -> replyWithOutcome(cmd, payment));
            return;
        }

        // 2. Call the provider outside any DB transaction, with an idempotency key
        ChargeResult result;
        try {
            result = provider.charge(req.amount(), req.currency(), req.paymentMethodId(),
                    "order-" + req.orderId());               // provider idempotency key: one charge per order
        } catch (PayFastTimeoutException ex) {
            result = provider.findChargeByIdempotencyKey("order-" + req.orderId())   // unknown outcome: ask
                    .orElseThrow(() -> new TransientPaymentException("Outcome unknown for order " + req.orderId(), ex));
        }

        // 3. Record the outcome and reply (one transaction)
        ChargeResult outcome = result;
        tx.executeWithoutResult(s -> {
            Payment p = payments.findByOrderId(req.orderId()).orElseThrow();
            if (outcome.succeeded()) p.complete(outcome.providerChargeId()); else p.fail(outcome.declineReason());
            replyWithOutcome(cmd, p);
        });
    }
}
```

Why it is structured this way:

| Concern | Solution |
| --- | --- |
| Double charging on redelivery | Provider idempotency key `order-<id>`: the provider returns the original charge |
| Crash between charge and record | Redelivered command finds the `INITIATED` payment and calls the provider again with the same key, getting the same result |
| Provider timeout | Query the provider by idempotency key; if still unknown, throw a transient exception so the error handler retries |
| Long external call inside a DB transaction | The call happens between two short transactions |

The dedup check in step 1 is per command ID; a resent command with a new ID still converges, because the payment row and the provider key are per order.

### Key takeaways

- Record intent, call the provider outside transactions, then record outcome and reply.
- Use the order as the provider idempotency key so retries never double charge.
- Resolve unknown outcomes by querying the provider, and retry if still unknown.

---

## 5.5 Order Status Update Events

**Learning objectives**

- Drive order status from saga replies.
- Publish status change events for downstream consumers.

### Status lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING : OrderCreated
    PENDING --> CONFIRMED : PaymentCompleted
    PENDING --> REJECTED : StockReservationFailed / PaymentFailed / timeout
    CONFIRMED --> SHIPPED : OrderShipped (fulfilment)
    CONFIRMED --> CANCELLED : customer cancels (refund + release)
    SHIPPED --> DELIVERED
    REJECTED --> [*]
    DELIVERED --> [*]
    CANCELLED --> [*]
```

### Reply listener

```java
@Component
public class SagaReplyListener {

    private final OrderSagaOrchestrator saga;
    private final IdempotencyGuard guard;
    private final EventLagRecorder lag;

    // constructor omitted

    @Transactional
    @KafkaListener(id = "order-saga-replies", topics = { "shopsphere.inventory.events", "shopsphere.payment.events" })
    public void on(EventEnvelope<JsonNode> reply) {
        lag.record("order-saga", reply);
        if (!guard.firstTime("order.saga", reply.eventId())) return;
        saga.onReply(reply);                    // section 4.7: state transitions, commands, status updates
    }
}
```

### Status events

Each status change is published on `shopsphere.order.events` through the outbox. They are **state-carrying** so consumers need no callback:

```java
public record OrderStatusChanged(long orderId, long userId, OrderStatus previous, OrderStatus current,
                                 String reason, BigDecimal total, String currency, long orderVersion,
                                 Instant changedAt) { }
```

```java
// inside Order (aggregate) — every transition goes through here
public OrderStatusChanged transitionTo(OrderStatus next, String reason) {
    if (!status.canMoveTo(next)) throw new IllegalOrderTransitionException(id, status, next);
    OrderStatus previous = status;
    status = next;
    version++;
    return new OrderStatusChanged(id, userId, previous, next, reason, total, currency, version, Instant.now());
}
```

Event types `OrderConfirmed`, `OrderRejected`, `OrderShipped` are all published as specific types with this payload, so consumers can filter on `eventType` and still read a uniform structure. `orderVersion` lets projections ignore stale events (section 4.3).

### Order history projection

```java
@Transactional
@KafkaListener(id = "order-history", topics = "shopsphere.order.events")
public void project(EventEnvelope<JsonNode> event) {
    if (!event.eventType().startsWith("Order")) return;
    OrderStatusChanged change = mapper.treeToValue(event.payload(), OrderStatusChanged.class);
    history.upsertIfNewer(change);       // WHERE order_history.version < :orderVersion
}
```

### Key takeaways

- Saga replies drive status transitions through the orchestrator.
- Every transition is validated by the aggregate and published as a state-carrying event.
- Projections use the order version to stay correct under duplicates and reordering.

---

## 5.6 Notification Service Integration

**Learning objectives**

- Bridge Kafka domain events to RabbitMQ notification commands.
- Map events to templates and channels based on user preferences.

### Bridge

```mermaid
flowchart LR
    UE[(user.events)] --> L[Kafka listeners]
    OE[(order.events)] --> L
    L --> MAP["Event → notification rules<br/>(templates, channels, priority)"]
    PREF[(contact & preference cache)] --> MAP
    MAP --> OB[(notification outbox)]
    OB --> RELAY[Relay with publisher confirms]
    RELAY --> NX{{RabbitMQ notifications}}
```

The Notification Service has two roles: a **planner** (Kafka consumer that decides what to send) and **workers** (RabbitMQ consumers that send). They may be the same deployable or separate ones.

### Rules

| Event | Notifications |
| --- | --- |
| `UserRegistered` | Email `welcome` (normal) |
| `OrderConfirmed` | Email `order-confirmed` (normal); push `order-confirmed` if the app is installed |
| `OrderRejected` | Email `order-rejected` (high); SMS if the reason is `PAYMENT_FAILED` and SMS is enabled |
| `OrderShipped` | Email and push `order-shipped` |

```java
@Component
public class OrderNotificationPlanner {

    private final ContactCache contacts;         // built from user events (event-carried state)
    private final NotificationOutbox outbox;
    private final IdempotencyGuard guard;
    private final JsonMapper mapper;

    // constructor omitted

    @Transactional
    @KafkaListener(id = "notification-order-events", topics = "shopsphere.order.events")
    public void on(EventEnvelope<JsonNode> event) {
        Set<String> interesting = Set.of("OrderConfirmed", "OrderRejected", "OrderShipped");
        if (!interesting.contains(event.eventType())) return;
        if (!guard.firstTime("notification.order", event.eventId())) return;

        OrderStatusChanged order = mapper.treeToValue(event.payload(), OrderStatusChanged.class);
        Contact contact = contacts.get(order.userId())
                .orElseThrow(() -> new TransientException("Contact for user " + order.userId() + " not yet known"));
        String template = kebab(event.eventType());               // "order-confirmed"
        boolean urgent = "OrderRejected".equals(event.eventType());
        Map<String, Object> vars = Map.of("firstName", contact.firstName(), "orderId", order.orderId(),
                "total", order.total(), "currency", order.currency());

        outbox.add(NotificationCommand.email(template, contact.email(), vars, urgent,
                event.correlationId(), event.eventId()));
        if (contact.pushToken() != null && !"OrderRejected".equals(event.eventType())) {
            outbox.add(NotificationCommand.push(template, contact.pushToken(), vars, urgent,
                    event.correlationId(), event.eventId()));
        }
        if (urgent && contact.smsEnabled() && "PAYMENT_FAILED".equals(order.reason())) {
            outbox.add(NotificationCommand.sms(template, contact.phone(), vars, true,
                    event.correlationId(), event.eventId()));
        }
    }
}
```

If the contact is not yet known (the `UserRegistered` event has not been processed yet), a transient exception triggers retries: a case of eventual consistency between two topics handled by retry.

`commandId` is derived deterministically from `sourceEventId` and channel (for example a name-based UUID of `eventId + ":" + channel`), so re-planning the same event creates the same command IDs and workers deduplicate them.

### Key takeaways

- Notification plans commands from Kafka events and dispatches them over RabbitMQ.
- Rules map event types to templates, channels and priority, using a local contact cache.
- Deterministic command IDs keep re-planning idempotent.

---

## 5.7 RabbitMQ-Based Communication

**Learning objectives**

- Declare ShopSphere's notification topology and workers.
- Publish commands reliably with confirms.

### Topology

```java
@Configuration
public class NotificationTopology {

    public static final String EXCHANGE = "notifications";
    public static final String DLX = "notifications.dlx";

    @Bean TopicExchange notifications() {
        return ExchangeBuilder.topicExchange(EXCHANGE).durable(true)
                .alternate("notifications.unrouted").build();
    }
    @Bean FanoutExchange unrouted() { return new FanoutExchange("notifications.unrouted"); }
    @Bean Queue unroutedQueue() { return QueueBuilder.durable("notifications.unrouted").quorum().build(); }
    @Bean Binding unroutedBinding() { return BindingBuilder.bind(unroutedQueue()).to(unrouted()); }

    @Bean DirectExchange dlx() { return new DirectExchange(DLX); }

    @Bean Declarables channelQueues() {
        List<Declarable> d = new ArrayList<>();
        for (String channel : List.of("email", "sms", "push")) {
            Queue q = QueueBuilder.durable("notifications." + channel).quorum()
                    .deliveryLimit(5)
                    .deadLetterExchange(DLX)
                    .deadLetterRoutingKey("notifications." + channel + ".dlq")
                    .build();
            Queue dlq = QueueBuilder.durable("notifications." + channel + ".dlq").quorum().build();
            d.add(q);
            d.add(dlq);
            d.add(BindingBuilder.bind(q).to(notifications()).with(channel + ".#"));
            d.add(BindingBuilder.bind(dlq).to(dlx()).with("notifications." + channel + ".dlq"));
        }
        return new Declarables(d);
    }
}
```

The retries-exhausted recoverer from section 2.16 publishes to `notifications.dlx` with routing key `notifications.retries-exhausted`; bind a parking queue for it the same way.

### Publisher with confirms

```yaml
spring:
  rabbitmq:
    publisher-confirm-type: correlated
    publisher-returns: true
    template:
      mandatory: true
```

```java
@Component
public class NotificationCommandRelay {

    private final NotificationOutboxRepository outbox;
    private final RabbitTemplate rabbit;

    // constructor omitted

    @Scheduled(fixedDelay = 500)
    @SchedulerLock(name = "notification-outbox-relay", lockAtMostFor = "PT1M")
    @Transactional
    public void relay() {
        for (NotificationOutboxRow row : outbox.findUnpublishedForUpdate(200)) {
            NotificationCommand cmd = row.command();
            CorrelationData cd = new CorrelationData(cmd.commandId().toString());
            rabbit.convertAndSend(NotificationTopology.EXCHANGE, cmd.routingKey(), cmd, m -> {
                m.getMessageProperties().setMessageId(cmd.commandId().toString());
                m.getMessageProperties().setCorrelationId(cmd.correlationId());
                m.getMessageProperties().setPriority(cmd.urgent() ? 5 : 0);
                return m;
            }, cd);
            try {
                CorrelationData.Confirm confirm = cd.getFuture().get(5, TimeUnit.SECONDS);
                if (confirm.ack() && cd.getReturned() == null) row.markPublished();
                else row.recordFailure(confirm.reason());
            } catch (Exception ex) {
                row.recordFailure(ex.getMessage());
                break;                                    // broker trouble: stop this run, retry later
            }
        }
    }
}
```

### Worker

```java
@Component
public class EmailWorker {

    private final ProcessedCommandRepository processed;
    private final EmailSender sender;            // provider client with its own idempotency key support
    private final TemplateRenderer templates;

    // constructor omitted

    @RabbitListener(queues = "notifications.email", concurrency = "4-16")
    public void handle(NotificationCommand cmd) {
        if (processed.existsById(cmd.commandId())) return;            // duplicate
        Email email = templates.render(cmd.template(), cmd.variables());
        sender.send(cmd.recipient(), email, cmd.commandId().toString()); // provider dedup key
        processed.save(new ProcessedCommand(cmd.commandId()));
    }
}
```

Errors flow through the retry interceptor and `RepublishMessageRecoverer` configured in section 2.16; `InvalidTemplateException` and `MessageConversionException` are fatal and go straight to the DLQ.

### Key takeaways

- Quorum queues per channel with delivery limits, DLX and an alternate exchange for unrouted messages.
- Publish from an outbox with correlated confirms and mandatory returns.
- Workers deduplicate on `commandId` and pass it to providers as an idempotency key.

---

## 5.8 Kafka-Based Event Streaming

**Learning objectives**

- Apply a consistent Kafka configuration to all ShopSphere services.
- Add a streaming analytics service.

### Shared configuration (`application-kafka.yaml`)

```yaml
spring:
  kafka:
    bootstrap-servers: ${KAFKA_BOOTSTRAP_SERVERS}
    client-id: ${spring.application.name}
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.apache.kafka.common.serialization.StringSerializer   # outbox payloads are JSON strings
      acks: all
      compression-type: zstd
      properties:
        enable.idempotence: true
        linger.ms: 10
        max.block.ms: 10000
    consumer:
      group-id: ${spring.application.name}
      auto-offset-reset: earliest
      max-poll-records: 100
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.value.delegate.class: org.springframework.kafka.support.serializer.JacksonJsonDeserializer
        spring.json.value.default.type: com.shopsphere.common.events.EventEnvelope
        spring.json.use.type.headers: false
        spring.json.trusted.packages: com.shopsphere.*
        group.protocol: consumer
    listener:
      ack-mode: record
      concurrency: 3
      observation-enabled: true
    template:
      observation-enabled: true
```

Each service includes it with `spring.config.import: classpath:application-kafka.yaml` (from the shared library) or via the Config Server.

### Topics declared by owners

| Service | Declares |
| --- | --- |
| User | `shopsphere.user.events` (+ `-dlt`) |
| Order | `shopsphere.order.events`, `shopsphere.inventory.commands`, `shopsphere.payment.commands` |
| Inventory | `shopsphere.inventory.events` |
| Payment | `shopsphere.payment.events` |
| Each consumer | DLTs for the topics it consumes (`<topic>-dlt`, same partitions) |

### Analytics service with Kafka Streams

The analytics service runs the revenue-per-minute topology from section 3.24 plus a funnel metric:

```java
@Bean
KStream<String, EventEnvelope<JsonNode>> orderOutcomes(StreamsBuilder builder, JacksonJsonSerde<EventEnvelope<JsonNode>> serde) {
    KStream<String, EventEnvelope<JsonNode>> events = builder.stream("shopsphere.order.events", Consumed.with(Serdes.String(), serde));
    events.filter((k, e) -> Set.of("OrderConfirmed", "OrderRejected").contains(e.eventType()))
          .groupBy((k, e) -> e.eventType(), Grouped.with(Serdes.String(), serde))
          .windowedBy(TimeWindows.ofSizeWithNoGrace(Duration.ofMinutes(5)))
          .count(Materialized.as("order-outcomes-5m"))
          .toStream()
          .map((w, count) -> KeyValue.pair(w.key(), new OutcomeCount(w.key(), w.window().startTime(), count)))
          .to("shopsphere.analytics.order-outcomes", Produced.with(Serdes.String(), new JacksonJsonSerde<>(OutcomeCount.class)));
    return events;
}
```

A rising share of `OrderRejected` in a five-minute window is an early signal of payment or inventory problems, alerting faster than customer complaints.

### Key takeaways

- One shared Kafka configuration: reliable producers, safe deserialization, record acks, observations.
- Topic owners declare their topics; consumers declare their DLTs.
- Kafka Streams turns the same events into real-time business metrics.

---

## 5.9 Saga Pattern for Order Processing

**Learning objectives**

- Walk through the complete order saga, happy path and failures.
- Verify every failure mode has a defined outcome.

### Happy path

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant O as Order (orchestrator)
    participant K as Kafka
    participant I as Inventory
    participant P as Payment
    participant N as Notification
    C->>O: POST /api/orders
    O->>O: tx: order PENDING, saga RESERVING_STOCK, outbox: OrderCreated + ReserveStock
    O-->>C: 202 Accepted (PENDING)
    O->>K: ReserveStock (relay)
    K->>I: ReserveStock
    I->>K: StockReserved
    K->>O: StockReserved
    O->>O: tx: saga CHARGING_PAYMENT, outbox: ChargePayment
    O->>K: ChargePayment
    K->>P: ChargePayment
    P->>P: provider charge (idempotency key order-42)
    P->>K: PaymentCompleted
    K->>O: PaymentCompleted
    O->>O: tx: order CONFIRMED, saga CONFIRMED, outbox: OrderConfirmed
    O->>K: OrderConfirmed
    K->>N: OrderConfirmed
    N->>N: email + push via RabbitMQ
```

After confirmation, Inventory turns the reservation into a committed stock decrement when it sees `OrderConfirmed` (or when fulfilment ships it).

### Failure catalog

| Failure | Detection | Outcome |
| --- | --- | --- |
| Out of stock | `StockReservationFailed` | Order `REJECTED (OUT_OF_STOCK)`; customer notified |
| Payment declined | `PaymentFailed` | `ReleaseStock` → `StockReleased` → `REJECTED (PAYMENT_FAILED)` |
| Inventory down | Saga deadline (30 s) passes | `REJECTED (INVENTORY_TIMEOUT)` + `ReleaseStock` sent defensively; late `ReserveStock` blocked by the release record |
| Payment provider timeout | Payment queries provider; retries | Converges to completed or failed; orchestrator deadline (60 s) triggers compensation only if Payment never answers |
| Payment answers after compensation began | Reply arrives in `RELEASING_STOCK` | Ignored by state check; reconciliation job finds "payment completed, order rejected" and issues a `RefundPayment` |
| Kafka unavailable | Relay errors | Outbox rows accumulate; saga resumes when Kafka returns; deadlines extended by the timeout job only after commands are actually published |
| Order Service crash mid-saga | Restart | Saga state in DB; replies redelivered; dedup and state checks make it safe |
| Duplicate reply | Inbox | Ignored |
| Poison reply (cannot deserialize) | `ErrorHandlingDeserializer` | DLT `shopsphere.payment.events-dlt`; alert; saga times out to compensation |

Note the subtle timeout point: a deadline should count from when the command was **published**, not when it was written to the outbox, or a Kafka outage would time out every saga. Set the deadline when the relay marks the command published (or make deadlines generous compared with relay delay).

### Reconciliation

```sql
-- Payments completed for orders that ended rejected: must be refunded
SELECT p.order_id, p.provider_charge_id
  FROM payment p
 WHERE p.status = 'COMPLETED'
   AND p.order_id IN (SELECT order_id FROM order_status_view WHERE status = 'REJECTED');
```

A nightly job (or a stream join) catches what race conditions leave behind and issues refunds. Sagas are robust when every edge case either has a defined handler or is caught by reconciliation.

### Key takeaways

- The saga advances on replies; each step commits state and the next command atomically.
- Every failure mode needs a defined outcome: compensation, retry, ignore or reconcile.
- Start timeouts when commands are published, and reconcile payments against order outcomes.

---

## 5.10 Transactional Outbox Implementation

**Learning objectives**

- Package the outbox for reuse across ShopSphere services.
- Configure, monitor and clean it up.

### Module layout

```
shopsphere-messaging-common/
└── src/main/java/com/shopsphere/common/outbox/
    ├── OutboxEvent.java              # JPA entity (section 4.4 table)
    ├── OutboxRepository.java         # findUnpublishedForUpdate (SKIP LOCKED)
    ├── OutboxWriter.java             # Propagation.MANDATORY
    ├── OutboxRelay.java              # @Scheduled + ShedLock
    ├── OutboxCleanup.java            # deletes published rows older than retention
    ├── OutboxMetrics.java            # pending count, oldest age
    └── OutboxAutoConfiguration.java  # conditional beans, @EnableScheduling, ShedLock provider
```

```java
@AutoConfiguration
@ConditionalOnProperty(prefix = "shopsphere.outbox", name = "enabled", havingValue = "true", matchIfMissing = true)
@EnableScheduling
@EnableSchedulerLock(defaultLockAtMostFor = "PT1M")
@EnableConfigurationProperties(OutboxProperties.class)
public class OutboxAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    LockProvider lockProvider(DataSource dataSource) {
        return new JdbcTemplateLockProvider(JdbcTemplateLockProvider.Configuration.builder()
                .withJdbcTemplate(new JdbcTemplate(dataSource))
                .usingDbTime()
                .build());
    }

    @Bean OutboxWriter outboxWriter(OutboxRepository repo, JsonMapper mapper) { return new OutboxWriter(repo, mapper); }
    @Bean OutboxRelay outboxRelay(OutboxRepository repo, KafkaTemplate<String, String> kafka, TransactionTemplate tx) {
        return new OutboxRelay(repo, kafka, tx);
    }
    @Bean OutboxCleanup outboxCleanup(OutboxRepository repo, OutboxProperties props) { return new OutboxCleanup(repo, props); }
    @Bean OutboxMetrics outboxMetrics(OutboxRepository repo, MeterRegistry registry) { return new OutboxMetrics(repo, registry); }
}
```

Register it in `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`. Each service needs the outbox table and ShedLock's `shedlock` table, added by its own Flyway migration.

### Properties

```yaml
shopsphere:
  outbox:
    enabled: true
    poll-interval: 500ms
    batch-size: 100
    retention: 7d
```

### Metrics

```java
public class OutboxMetrics {
    public OutboxMetrics(OutboxRepository repo, MeterRegistry registry) {
        Gauge.builder("shopsphere.outbox.pending", repo, OutboxRepository::countUnpublished)
             .description("Outbox events not yet published").register(registry);
        Gauge.builder("shopsphere.outbox.oldest.age.seconds", repo,
                     r -> r.oldestUnpublishedCreatedAt().map(t -> Duration.between(t, Instant.now()).toSeconds()).orElse(0L))
             .description("Age of the oldest unpublished event").register(registry);
    }
}
```

```yaml
- alert: OutboxBacklog
  expr: max by (application) (shopsphere_outbox_oldest_age_seconds) > 60
  for: 5m
  labels: { severity: warning }
  annotations:
    summary: "{{ $labels.application }} outbox has events older than a minute: relay or broker problem"
```

### Cleanup

```java
@Scheduled(cron = "0 17 3 * * *")
@SchedulerLock(name = "outbox-cleanup")
@Transactional
public void cleanup() {
    repo.deletePublishedBefore(Instant.now().minus(props.retention()));
}
```

For very high volumes, partition the outbox table by day and drop partitions instead of deleting rows.

### Migrating to Debezium

When outbox volume or latency demands grow, replace the relay with Debezium (section 4.4): disable the relay with `shopsphere.outbox.enabled=false` (keeping the writer, via a separate property in a real implementation) and deploy the connector; the outbox table and writer stay unchanged.

### Key takeaways

- Package the outbox as a Spring Boot auto-configuration shared by all services.
- Monitor pending count and oldest age; alert when events stop flowing.
- Clean up published rows; switch to CDC later without changing producers.

---

## 5.11 Retry and DLQ Handling

**Learning objectives**

- Apply a consistent retry and dead-letter policy across ShopSphere.
- Operate DLQs and DLTs with runbooks.

### Policy

| Consumer | Broker | Retry | After retries |
| --- | --- | --- | --- |
| Saga participants and orchestrator | Kafka | Blocking, 3 attempts, 0.5 to 5 s (`DefaultErrorHandler`) | `<topic>-dlt`; saga timeout compensates |
| Projections (order history) | Kafka | Blocking, 5 attempts; pause container on DB outage | `<topic>-dlt` |
| Notification planner | Kafka | Non-blocking `@RetryableTopic`, 4 attempts, 2 s to 1 min | `<topic>-dlt` + `@DltHandler` alert |
| Notification workers | RabbitMQ | Stateless retry interceptor 3 attempts in-process, then broker redelivery up to delivery limit 5 | `notifications.<channel>.dlq` / retries-exhausted parking |
| Any consumer, poison message | Both | None (non-retryable) | Straight to DLT / DLQ |

### Classifying exceptions

```java
public final class ShopSphereExceptions {

    public static final List<Class<? extends Exception>> NON_RETRYABLE = List.of(
            InvalidEventException.class,
            UnsupportedEventVersionException.class,
            IllegalOrderTransitionException.class,
            InvalidTemplateException.class);

    private ShopSphereExceptions() { }
}
```

```java
@Bean
DefaultErrorHandler kafkaErrorHandler(KafkaTemplate<Object, Object> template) {
    DeadLetterPublishingRecoverer recoverer = new DeadLetterPublishingRecoverer(template,
            (r, ex) -> new TopicPartition(r.topic() + "-dlt", r.partition()));
    DefaultErrorHandler handler = new DefaultErrorHandler(recoverer, backOff(3, 500, 2.0, 5000));
    ShopSphereExceptions.NON_RETRYABLE.forEach(handler::addNotRetryableExceptions);
    return handler;
}
```

### DLT and DLQ runbook

| Step | Action |
| --- | --- |
| 1. Alert fires | DLT/DLQ arrival rate > 0 for 5 minutes |
| 2. Inspect | Kafbat UI (DLT records and `kafka_dlt-exception-*` headers) or RabbitMQ management (Get messages with requeue) |
| 3. Classify | Bug in consumer? Bad producer data? Missing reference data? Downstream outage? |
| 4. Fix | Deploy the consumer fix, correct the data, or wait for the dependency |
| 5. Replay | `DltReplayer` (section 3.21) or RabbitMQ shovel / replay endpoint (section 2.16), rate-limited |
| 6. Verify | Records processed, DLT drained, saga or notification outcomes correct |
| 7. Discard | Records that are truly invalid: archive with a reason, never silently delete |
| 8. Follow up | Add a test reproducing the failure; consider schema validation upstream |

### Key takeaways

- Blocking retries for order-sensitive flows, non-blocking for independent ones, none for poison messages.
- Classify non-retryable exceptions once and share them.
- Treat every dead letter as an incident with a runbook: inspect, fix, replay, verify.

---

## 5.12 End-to-End Async Testing

**Learning objectives**

- Test messaging code at unit, integration, contract and end-to-end levels.
- Use Testcontainers, Awaitility and trace assertions.

### Test pyramid for async systems

| Level | Tests | Tools |
| --- | --- | --- |
| Unit | Handlers, mappers, saga state machine, upcasters | JUnit, plain objects, no broker |
| Integration | A service with real Kafka/RabbitMQ and DB | Testcontainers, `@SpringBootTest`, Awaitility |
| Contract | Event schemas between producer and consumers | Schema Registry compatibility, Spring Cloud Contract messaging |
| Streams | Topologies | `TopologyTestDriver` |
| End to end | The whole saga across services | Docker Compose or Testcontainers with several services; sparingly |

### Unit testing the saga

```java
class OrderSagaOrchestratorTest {

    private final InMemorySagaRepository sagas = new InMemorySagaRepository();
    private final RecordingOutbox outbox = new RecordingOutbox();
    private final OrderSagaOrchestrator orchestrator = new OrderSagaOrchestrator(sagas, new InMemoryOrders(), outbox);

    @Test
    void paymentFailureReleasesStockThenRejects() {
        orchestrator.start(order(42), "corr-1");
        orchestrator.onReply(reply(42, "StockReserved"));
        orchestrator.onReply(reply(42, "PaymentFailed"));

        assertThat(sagas.get(42).getState()).isEqualTo(SagaState.RELEASING_STOCK);
        assertThat(outbox.lastCommand()).extracting(EventEnvelope::eventType).isEqualTo("ReleaseStock");

        orchestrator.onReply(reply(42, "StockReleased"));
        assertThat(sagas.get(42).getState()).isEqualTo(SagaState.REJECTED);
        assertThat(outbox.lastEvent()).extracting(EventEnvelope::eventType).isEqualTo("OrderRejected");
    }

    @Test
    void lateReplyAfterTerminalStateIsIgnored() {
        orchestrator.start(order(7), "corr-2");
        orchestrator.onReply(reply(7, "StockReservationFailed"));
        orchestrator.onReply(reply(7, "StockReserved"));             // late, contradictory

        assertThat(sagas.get(7).getState()).isEqualTo(SagaState.REJECTED);
        assertThat(outbox.commandsOfType("ChargePayment")).isEmpty();
    }
}
```

### Integration test with Kafka (Testcontainers)

```java
@SpringBootTest
@Testcontainers
class InventoryReservationIT {

    @Container @ServiceConnection
    static KafkaContainer kafka = new KafkaContainer("apache/kafka:4.2.1");

    @Container @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17");

    @Autowired KafkaTemplate<String, String> kafkaTemplate;
    @Autowired StockRepository stock;
    @Autowired ReservationRepository reservations;
    @Autowired ConsumerFactory<String, String> consumerFactory;

    @Test
    void reservesStockAndRepliesOnce_evenWhenCommandIsDuplicated() throws Exception {
        stock.save(new Stock("SKU-RED-MUG", 10));
        String command = json(reserveStockCommand(UUID.randomUUID(), 42L, "SKU-RED-MUG", 2));

        kafkaTemplate.send("shopsphere.inventory.commands", "42", command).get();
        kafkaTemplate.send("shopsphere.inventory.commands", "42", command).get();   // duplicate

        await().atMost(Duration.ofSeconds(15)).untilAsserted(() -> {
            assertThat(stock.findById("SKU-RED-MUG").orElseThrow().getAvailable()).isEqualTo(8);
            assertThat(reservations.findById(42L)).isPresent();
        });

        List<ConsumerRecord<String, String>> replies = readAll("shopsphere.inventory.events", Duration.ofSeconds(5));
        assertThat(replies).filteredOn(r -> r.value().contains("\"StockReserved\"")).hasSize(1);
    }
}
```

`@ServiceConnection` (Spring Boot 3.1+) wires the containers' connection details into `spring.kafka.bootstrap-servers` and the datasource automatically. In Testcontainers 2.x, the Kafka module class is `org.testcontainers.kafka.KafkaContainer`.

### Integration test with RabbitMQ

```java
@SpringBootTest
@Testcontainers
class EmailWorkerIT {

    @Container @ServiceConnection
    static RabbitMQContainer rabbit = new RabbitMQContainer("rabbitmq:4.4-management");

    @Autowired RabbitTemplate rabbitTemplate;
    @MockitoBean EmailSender sender;

    @Test
    void sendsOnceForDuplicateCommands() {
        NotificationCommand cmd = NotificationCommand.email("welcome", "ada@example.com",
                Map.of("firstName", "Ada"), false, "corr-1", UUID.randomUUID());

        rabbitTemplate.convertAndSend("notifications", cmd.routingKey(), cmd);
        rabbitTemplate.convertAndSend("notifications", cmd.routingKey(), cmd);

        await().atMost(Duration.ofSeconds(10)).untilAsserted(() ->
                verify(sender, times(1)).send(eq("ada@example.com"), any(), eq(cmd.commandId().toString())));
    }

    @Test
    void invalidTemplateGoesToDlq() {
        doThrow(new InvalidTemplateException("nope")).when(sender).send(any(), any(), any());
        rabbitTemplate.convertAndSend("notifications", "email.unknown.normal", someCommand());

        await().atMost(Duration.ofSeconds(10)).untilAsserted(() ->
                assertThat(rabbitTemplate.receive("notifications.email.dlq")).isNotNull());
    }
}
```

### Testing failures deliberately

| Scenario | How |
| --- | --- |
| Duplicates | Send the same message twice; assert one effect |
| Out-of-order events | Send version 3 before version 2; assert the projection keeps 3 |
| Poison message | Send invalid JSON; assert it reaches the DLT and later records still flow |
| Broker outage | `kafka.stop()` / Toxiproxy; assert the outbox accumulates, then drains after restart |
| Consumer crash mid-batch | Throw after the DB write but before commit; assert no duplicate effect on redelivery |
| Saga timeout | Do not start Payment; advance time (inject a `Clock`); assert compensation |

### Contract tests

- **Schema compatibility**: in CI, check producer schemas against the registry (section 3.23), or for JSON, validate example payloads against a JSON Schema published by the producer.
- **Consumer-driven**: Spring Cloud Contract messaging lets consumers define the event they expect; generated producer tests verify the producer emits it.

### End-to-end with tracing

A small suite runs the full stack (Compose or Testcontainers' `ComposeContainer`), places an order through the gateway, and waits for `CONFIRMED`. Asserting on the **trace** (via the tracing backend's API) verifies the whole path: one trace ID spans HTTP → Order → Kafka → Inventory → Kafka → Payment → Kafka → Order → Notification → RabbitMQ → worker. Keep this suite small; most confidence comes from the lower levels.

### Key takeaways

- Unit-test handlers and the saga state machine without brokers.
- Integration-test each service with Testcontainers and Awaitility, including duplicates and poison messages.
- Add contract checks for schemas and a few traced end-to-end tests.

---

# Appendix A: Spring Boot Property Cheat Sheet

### RabbitMQ (`spring.rabbitmq.*`)

| Property | Example | Purpose |
| --- | --- | --- |
| `host`, `port`, `username`, `password`, `virtual-host` | `rabbitmq`, `5672`, ..., `/shopsphere` | Connection |
| `addresses` | `rmq-1:5672,rmq-2:5672` | Cluster nodes |
| `ssl.enabled` | `true` | TLS |
| `publisher-confirm-type` | `correlated` | Publisher confirms |
| `publisher-returns` + `template.mandatory` | `true` | Unroutable message returns |
| `listener.simple.acknowledge-mode` | `auto` | Ack after the listener returns |
| `listener.simple.prefetch` | `20` | Unacked messages per consumer |
| `listener.simple.concurrency` / `max-concurrency` | `4` / `16` | Consumers per listener |
| `listener.simple.default-requeue-rejected` | `false` | Failed messages are dead-lettered, not requeued |
| `listener.simple.retry.enabled` | `true` | Stateless in-process retry |
| `listener.simple.retry.max-attempts`, `initial-interval`, `multiplier`, `max-interval` | `3`, `1s`, `2`, `10s` | Retry backoff |
| `listener.simple.observation-enabled`, `template.observation-enabled` | `true` | Tracing and metrics |

### Kafka (`spring.kafka.*`)

| Property | Example | Purpose |
| --- | --- | --- |
| `bootstrap-servers` | `kafka-1:9092,kafka-2:9092` | Cluster |
| `producer.acks` | `all` | Durability |
| `producer.properties.enable.idempotence` | `true` | No retry duplicates |
| `producer.compression-type` | `zstd` | Compression |
| `producer.properties.linger.ms`, `producer.batch-size` | `10`, `65536` | Batching |
| `producer.transaction-id-prefix` | `order-tx-${random.uuid}-` | Transactions |
| `consumer.group-id` | `${spring.application.name}` | Consumer group |
| `consumer.auto-offset-reset` | `earliest` | Start for new groups |
| `consumer.max-poll-records` | `100` | Records per poll |
| `consumer.isolation-level` | `read_committed` | Skip aborted transactional records |
| `consumer.value-deserializer` | `ErrorHandlingDeserializer` | Poison-safe deserialization |
| `consumer.properties.group.protocol` | `consumer` | KIP-848 rebalance protocol |
| `listener.ack-mode` | `record` | Commit after each record |
| `listener.concurrency` | `3` | Consumers per listener per instance |
| `listener.observation-enabled`, `template.observation-enabled` | `true` | Tracing and metrics |
| `streams.application-id` | `shopsphere-analytics` | Kafka Streams app |
| `admin.auto-create` | `false` in production if topics come from infrastructure tooling | Topic creation |

---

# Appendix B: Decision Guide

| Question | Choose |
| --- | --- |
| Does the caller need the answer to continue? | Yes → synchronous (with resilience); No → asynchronous |
| Is it a fact others may care about, or work for one service? | Fact → event (pub-sub); work → command (queue) |
| Must events be replayable or consumed by many services over time? | Kafka |
| Need per-message routing, priorities, per-message delays, simple work queues? | RabbitMQ |
| Must a DB change and a message be consistent? | Transactional outbox |
| Multi-service business transaction? | Saga: choreography for 2 to 4 steps, orchestration beyond |
| Strict per-entity ordering? | Kafka key by entity ID + blocking retries; RabbitMQ single active consumer |
| Messages that may never succeed? | Non-retryable classification + DLQ/DLT + runbook |
| Duplicates? | Always assume them: idempotent consumers |
| Schema shared by many teams? | Avro or Protobuf with Schema Registry, `FULL_TRANSITIVE` |
| Real-time aggregates from events? | Kafka Streams |
| Need full history as source of truth? | Event sourcing for that aggregate |

---

# Appendix C: Common Mistakes Across the Guide

| Mistake | Consequence | Section |
| --- | --- | --- |
| Dual writes (DB then publish) | Lost or phantom events | 4.4 |
| Non-idempotent consumers | Double charges, double emails | 4.9 |
| Plain deserializers without `ErrorHandlingDeserializer` | Poison record blocks a partition forever | 3.14 |
| Requeueing failed RabbitMQ messages forever | Hot loops, CPU burn | 2.15 |
| `acks=1` or `min.insync.replicas=1` | Data loss on failover | 3.12, 3.17 |
| Changing partition counts on keyed topics casually | Per-key ordering broken | 3.4 |
| Non-blocking retries on order-sensitive flows | Events applied out of order | 3.20 |
| Class-name type headers across services | Tight coupling, deserialization failures | 3.14 |
| Long processing beyond `max.poll.interval.ms` | Rebalance storms, duplicates | 3.13 |
| Sharing a consumer group between services | Each sees part of the events | 3.6 |
| Breaking schema changes without versions | Consumers fail in production | 4.13 |
| Timeouts counted from outbox write | Mass saga timeouts during broker outages | 5.9 |
| Ignoring DLQs | Silent data loss | 2.16, 5.11 |
| XA across services | Blocking, poor availability, unsupported by brokers | 4.14 |

---

# Sources and Further Reading

- Spring for Apache Kafka 4.0 release announcement: https://spring.io/blog/2025/11/18/spring-kafka-4
- Spring for Apache Kafka reference documentation: https://docs.spring.io/spring-kafka/reference/
- Spring AMQP reference documentation: https://docs.spring.io/spring-amqp/reference/
- Spring AMQP deprecated API list: https://docs.spring.io/spring-amqp/docs/current/api/deprecated-list.html
- Spring Boot reference, messaging (Kafka and AMQP): https://docs.spring.io/spring-boot/reference/messaging/index.html
- Spring Integration AMQP, delayed delivery: https://docs.spring.io/spring-integration/reference/amqp.html
- Apache Kafka documentation: https://kafka.apache.org/documentation/
- Apache Kafka 4.2 release announcement: https://kafka.apache.org/blog
- RabbitMQ documentation: https://www.rabbitmq.com/docs
- RabbitMQ release blog posts (4.3 and 4.4): https://www.rabbitmq.com/blog
- Kafbat UI: https://github.com/kafbat/kafka-ui
- Confluent Schema Registry documentation: https://docs.confluent.io/platform/current/schema-registry/index.html
- Debezium outbox event router: https://debezium.io/documentation/reference/transformations/outbox-event-router.html
- Testcontainers for Java: https://java.testcontainers.org/
- Chris Richardson, *Microservices Patterns* (sagas, outbox, idempotent consumers): https://microservices.io/patterns/
- Martin Kleppmann, *Designing Data-Intensive Applications* (logs, delivery semantics, consistency)

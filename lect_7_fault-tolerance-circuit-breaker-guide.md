# Fault Tolerance and Circuit Breakers in Spring Boot Microservices

*A senior architect's learning guide, using the ShopSphere e-commerce microservices as the running example. Checked against Spring Boot 4.1, Spring Framework 7, Spring Cloud 2025.1 and Resilience4j 2.x as of December 2026.*

---

## How to use this guide

This guide continues ShopSphere from the earlier guides: six Spring Boot services (User, Product, Inventory, Order, Payment, Notification), Config Server, Eureka, the Spring Cloud Gateway, and the Prometheus, Loki, Tempo and Grafana stack. Payment Service also calls an external card processor, which this guide calls **PayFast** (a fictional third-party API).

The guide has four parts:

| Part | Topic | Focus |
| --- | --- | --- |
| 1 | Fault tolerance in microservices | Concepts and every core pattern: timeout, retry, backoff, circuit breaker, bulkhead, rate limiting, fallback, degradation |
| 2 | Circuit breakers in Spring Boot | Resilience4j circuit breakers in depth, with Feign, RestClient and WebClient |
| 3 | Circuit breakers at the API gateway | Edge-level fault tolerance in Spring Cloud Gateway |
| 4 | Fault tolerance across microservices | Coordination, idempotency, databases, messaging, shutdown, chaos engineering and testing |

Every section follows the same shape: learning objectives, concepts and internals, ShopSphere code and configuration, common mistakes, exercises and key takeaways. Diagrams are Mermaid and render on GitHub, GitLab, IntelliJ, VS Code and most Markdown viewers.

### The failure you are designing against

Black Friday, 20:14. PayFast, the external card processor, starts answering in 25 seconds instead of 300 milliseconds. Here is what happens in a ShopSphere without fault tolerance:

```mermaid
sequenceDiagram
    autonumber
    participant C as Customers
    participant G as Gateway
    participant O as Order Service
    participant P as Payment Service
    participant F as PayFast (external)
    C->>G: thousands of checkouts
    G->>O: POST /orders
    O->>P: POST /payments
    P->>F: charge card
    Note over F: 25 s per response
    Note over P: all 200 Tomcat threads<br/>waiting on PayFast
    Note over O: all threads waiting on Payment
    Note over G: connections pile up<br/>product pages now slow too
    C->>G: customers retry (refresh)
    Note over C,F: 20:19: the whole shop is down<br/>because one external API got slow
```

Nothing crashed. One dependency became slow, and the slowness spread upstream until every service ran out of threads. By the end of this guide, the same event leaves checkout returning a clear "payments are delayed, try again shortly" in milliseconds, while browsing, search and carts keep working.

### Versions used

| Component | Version | Notes |
| --- | --- | --- |
| Java | 21 | |
| Spring Boot | 4.1.x | Boot 3.x differences called out inline |
| Spring Framework | 7.x | Built-in `@Retryable` and `@ConcurrencyLimit` |
| Spring Cloud | 2025.1.x (Oakwood) | Gateway, OpenFeign, Circuit Breaker |
| Resilience4j | 2.x | `resilience4j-spring-boot4` for Boot 4, `resilience4j-spring-boot3` for Boot 3 |
| Redis | 7.x / 8.x | Distributed rate limiting |
| RabbitMQ / Kafka | Current | Messaging failure handling |

### Three ways to add resilience in Spring

You will meet all three in real code. Knowing which is which avoids most configuration confusion.

| | Resilience4j Spring Boot integration | Spring Cloud CircuitBreaker | Spring Framework 7 built-ins |
| --- | --- | --- | --- |
| Artifact | `io.github.resilience4j:resilience4j-spring-boot4` (Boot 4) or `-spring-boot3` | `spring-cloud-starter-circuitbreaker-resilience4j` (blocking) or `-reactor-resilience4j` | Part of `spring-context` |
| Style | Annotations (`@CircuitBreaker`, `@Retry`, `@Bulkhead`, `@RateLimiter`, `@TimeLimiter`) | Programmatic `CircuitBreakerFactory`, plus integrations | Annotations (`@Retryable`, `@ConcurrencyLimit`) and `RetryTemplate` |
| Patterns | All Resilience4j modules | Circuit breaker, time limiter, bulkhead | Retry, concurrency limit only |
| Used by | Your service code | OpenFeign, Spring Cloud Gateway, HTTP service client groups | Your service code |
| Configuration | `resilience4j.*` properties | `resilience4j.*` properties, `Customizer` beans | Annotation attributes, placeholders |

This guide uses the Resilience4j annotations in service code, Spring Cloud CircuitBreaker where Feign and the gateway require it, and the Spring Framework built-ins where they are the simpler choice. Section 1.13 compares them in detail.

### Roadmap

| Part | Sections | You will be able to |
| --- | --- | --- |
| 1 | 1.1 to 1.15 | Explain failure in distributed systems and apply each resilience pattern in Spring Boot |
| 2 | 2.1 to 2.15 | Configure, tune, monitor and test Resilience4j circuit breakers on every client type |
| 3 | 3.1 to 3.13 | Protect the edge with gateway circuit breakers, retries, timeouts, rate limits and load shedding |
| 4 | 4.1 to 4.16 | Make the whole system resilient, from idempotent retries to dead letter queues and chaos experiments |

---

# Part 1: Fault Tolerance in Spring Boot Microservices

## 1.1 Introduction to Fault Tolerance

**Learning objectives**

- Define fault tolerance and distinguish fault, error and failure.
- Explain why failures are certain in a microservices system.
- Calculate how dependencies multiply unavailability.
- State the three goals of fault-tolerant design.

### What fault tolerance means

**Fault tolerance** is the ability of a system to keep providing acceptable service when some of its parts fail. "Acceptable" matters: a fault-tolerant system may run in a reduced mode, but it does not collapse.

Three words are often mixed up:

| Term | Meaning | ShopSphere example |
| --- | --- | --- |
| **Fault** | The underlying cause | A PayFast data centre loses a network link |
| **Error** | The incorrect internal state the fault produces | Payment Service's HTTP call hangs |
| **Failure** | The user-visible deviation from expected behavior | Customers cannot check out, or the whole shop stops responding |

Fault-tolerant design stops faults from becoming failures, or stops a small failure from becoming a large one.

### Why failure is certain

In the monolith, a method call either returned or threw. In ShopSphere, one checkout crosses the network about a dozen times. Each hop can fail in ways a method call cannot.

The fallacies of distributed computing, first listed at Sun Microsystems in the 1990s, are the assumptions that break first:

| Fallacy | Reality in ShopSphere |
| --- | --- |
| The network is reliable | Packets drop; connections reset during deployments |
| Latency is zero | Each hop adds milliseconds; a slow hop adds seconds |
| Bandwidth is infinite | Large product image responses saturate links during sales |
| The network is secure | Every call needs authentication (gateway guide, section 14) |
| Topology does not change | Instances move on every deploy and scale event |
| There is one administrator | PayFast is run by someone else, on their schedule |
| Transport cost is zero | Serialization and TLS cost CPU |
| The network is homogeneous | Java services, a Node BFF, a third-party API, three databases |

### Availability multiplies

If Order Service calls five services synchronously and each is 99.9% available, the chance that all five work at a given moment is:

```text
0.999 × 0.999 × 0.999 × 0.999 × 0.999 = 0.995   →   99.5%
```

| Availability | Downtime per year | Downtime per 30 days |
| --- | --- | --- |
| 99.9% | 8.8 hours | 43 minutes |
| 99.5% | 43.8 hours | 3.6 hours |

Five dependencies turned 43 minutes of monthly downtime into more than 3.5 hours, before counting Order Service's own failures. Fault tolerance is how you get back: if Notification failing no longer fails the order, it drops out of the multiplication.

### The three goals

```mermaid
flowchart LR
    F[A fault occurs] --> C[1. Contain<br/>keep it from spreading:<br/>timeouts, bulkheads, circuit breakers]
    C --> D[2. Degrade<br/>keep the important parts working:<br/>fallbacks, graceful degradation]
    D --> R[3. Recover<br/>return to normal automatically:<br/>retries, restarts, half-open probes,<br/>reconciliation]
```

1. **Contain.** A failing dependency must cost a bounded amount of time, threads and connections. Unbounded waiting is how one slow API took down the whole shop.
2. **Degrade.** When something is unavailable, offer the best remaining service: cached product data, "recommendations unavailable", a clear checkout error.
3. **Recover.** When the fault clears, return to normal without a human, and repair anything left half-done.

### Common mistakes

- Designing only for crashes. Slow dependencies cause more outages than dead ones.
- Treating fault tolerance as a library you add at the end, rather than decisions you make per dependency.
- Assuming third-party APIs meet their published SLAs.

### Exercises

1. List every network call made while placing an order in ShopSphere. Mark which ones, if they failed, should fail the order.
2. Compute end-to-end availability if Notification becomes asynchronous and Product data is cached. Assume 99.9% per service.

### Key takeaways

- Faults cause errors; fault tolerance stops errors becoming user-visible failures.
- In a distributed system, partial failure is normal and synchronous dependencies multiply unavailability.
- Design to contain, degrade and recover.

---

## 1.2 Fault Tolerance vs High Availability

**Learning objectives**

- Distinguish fault tolerance from high availability, and see why you need both.
- Use MTBF, MTTR, RTO and RPO correctly.
- Map ShopSphere's mechanisms to each concept.

### Two related ideas

**High availability (HA)** is about the **percentage of time a service is usable**, usually achieved by redundancy: several instances, several availability zones, database replicas, automatic failover.

**Fault tolerance (FT)** is about **behavior while something is failing**: whether a fault in one part is contained, whether the system degrades gracefully, and whether it recovers.

| | High availability | Fault tolerance |
| --- | --- | --- |
| Question | Is the service up? | Does it behave acceptably while parts fail? |
| Main tool | Redundancy and failover | Isolation and resilience patterns |
| Typical mechanisms | Multiple instances, load balancers, replicas, multi-zone | Timeouts, retries, circuit breakers, bulkheads, fallbacks |
| Measured by | Uptime percentage, SLA | Error rates and latency during incidents, blast radius |
| Fails when | All replicas fail together | A fault spreads beyond its component |
| Example | Three Payment instances in three zones | Order Service stays responsive when all three are slow |

They cover each other's gaps:

- **HA without FT**: three Payment instances are all healthy and running, all waiting on the slow PayFast. Redundancy does nothing against a shared slow dependency, and the slowness still spreads.
- **FT without HA**: Order Service handles Payment's failure gracefully, but there is only one Order instance, and a node failure takes checkout offline.

```mermaid
flowchart TB
    subgraph HA["High availability: redundancy"]
        LB[Load balancer] --> O1[order-service #1<br/>zone a]
        LB --> O2[order-service #2<br/>zone b]
        LB --> O3[order-service #3<br/>zone c]
    end
    subgraph FT["Fault tolerance: inside each instance"]
        T[Timeout] --> CB[Circuit breaker]
        CB --> BH[Bulkhead]
        BH --> FB[Fallback]
    end
    O1 -.-> FT
```

### Reliability vocabulary

| Term | Definition | ShopSphere use |
| --- | --- | --- |
| **MTBF** (mean time between failures) | Average time between incidents | Rises with better code, testing and capacity |
| **MTTR** (mean time to recovery) | Average time from failure to recovery | Falls with fault tolerance, alerting and automation |
| **Availability** | MTBF / (MTBF + MTTR) | Cutting MTTR is usually cheaper than raising MTBF |
| **RTO** (recovery time objective) | Maximum acceptable downtime after a disaster | Checkout: 15 minutes |
| **RPO** (recovery point objective) | Maximum acceptable data loss, as time | Orders: zero; product views analytics: 1 hour |
| **SLA / SLO / SLI** | Promise to customers / internal target / measurement | Observability guide, section 23 |

Most fault-tolerance patterns attack MTTR and blast radius: a circuit breaker turns a 30-minute cascading outage into a few minutes of degraded checkout that recovers on its own.

### Common mistakes

- Adding replicas to fix a problem caused by a shared slow dependency.
- Measuring only uptime, and missing that "up" services return errors or take 20 seconds.
- Setting RPO for orders without designing for it (synchronous replication, outbox, idempotent recovery).

### Exercises

1. For each ShopSphere service, write its HA mechanism and its main FT mechanism.
2. Set RTO and RPO for orders, payments, product catalog and notifications, and justify each.

### Key takeaways

- HA keeps the service up through redundancy; FT keeps it behaving well while parts fail.
- Redundancy does not help when all replicas share a failing dependency.
- Fault tolerance mainly reduces MTTR and blast radius.

---

## 1.3 Common Failure Scenarios in Microservices

**Learning objectives**

- Recognize the failure modes you must design for, including gray failures.
- Know how each one shows up in metrics and logs.
- Understand self-inflicted failures such as retry storms.

### The catalog

| Scenario | What happens | How it shows up | Main defenses |
| --- | --- | --- | --- |
| **Instance crash** | A process dies (bug, OOM kill, node failure) | Connection refused; `up == 0`; restart count | Redundancy, retries on another instance, restart policies |
| **Slow dependency** | A service or external API responds slowly | Rising latency, threads busy, pool waits | Timeouts, circuit breaker (slow calls), bulkheads |
| **Network partition** | Some services cannot reach others | Timeouts or resets between specific pairs | Timeouts, retries, circuit breakers, idempotency |
| **Overload** | More traffic than capacity | Latency climbs, then errors; CPU saturated | Rate limiting, load shedding, autoscaling, bulkheads |
| **Resource exhaustion** | Threads, connections, file handles or memory run out | `Connection is not available`, `Too many open files`, OOM | Bulkheads, pool sizing, timeouts, limits |
| **Bad deployment** | A new version is broken | Errors start at a deploy annotation | Canaries, health checks, fast rollback |
| **Bad configuration** | Wrong URL, timeout or flag | Errors after a config commit | Validation at startup, staged config rollout |
| **Dependency outage** | Database, broker or third party fully down | Errors on every call to it | Circuit breakers, fallbacks, queues, degraded mode |
| **Partial failure in a workflow** | Step 3 of 5 succeeds, step 4 fails | Orders stuck `PENDING`, stock reserved with no order | Sagas, compensation, reconciliation |
| **Retry storm** | Clients retry failed calls all at once | Traffic multiplies during an incident | Backoff with jitter, retry budgets, circuit breakers |
| **Thundering herd** | Many clients act at the same instant (cache expiry, recovery) | Load spike at a precise time | Jitter, request coalescing, slow start |
| **Poison message** | A message that always fails processing | Consumer stuck retrying one message | Retry limits, dead letter queues |
| **Duplicate delivery** | A message or request processed twice | Double charges, double emails | Idempotency keys, deduplication |
| **Clock skew** | Hosts disagree on time | Token expiry errors, out-of-order events | NTP, tolerances in validation |

### Gray failures

A **gray failure** is a component that is neither up nor down: it passes health checks but serves some requests badly. Examples:

- One of three Inventory instances has a full disk and fails only writes.
- PayFast succeeds for Visa but times out for Mastercard.
- A pod answers `/actuator/health` in 2 ms but business requests in 8 s because its connection pool is exhausted.

Gray failures defeat naive health checks and load balancers. They are caught by per-dependency metrics (error rate and latency per instance and per downstream), and contained by circuit breakers and timeouts, which judge real traffic rather than a health endpoint.

### Self-inflicted failures

Many outages are made worse by the system's own reactions:

```mermaid
flowchart LR
    A[Payment gets slow] --> B[Order times out<br/>and retries 3x]
    B --> C[Gateway times out<br/>and retries 3x]
    C --> D[Customers click<br/>'Pay' again]
    D --> E[Payment receives<br/>up to 9x+ traffic]
    E --> A
```

A retry policy that looks harmless at one layer can multiply load by an order of magnitude when every layer retries. Sections 1.6, 1.7 and 4.6 address this directly.

### Common mistakes

- Testing only "service is down", never "service is slow" or "service is wrong for some requests".
- Health checks that test the process, not its ability to do work.
- Adding retries at every layer independently.

### Exercises

1. For each scenario in the table, name the ShopSphere component most likely to experience it.
2. Describe a gray failure for Product Service and the metric that would reveal it.

### Key takeaways

- Slow, partial and gray failures are more common and more dangerous than clean crashes.
- Each failure mode has known defenses; most systems need all of them.
- Uncontrolled retries and synchronized clients turn small faults into large ones.

---

## 1.4 Resilience Patterns in Microservices

**Learning objectives**

- Map each resilience pattern to the problem it solves.
- See where in the request path each pattern belongs.
- Understand how patterns combine and in which order.

### The patterns at a glance

| Pattern | Solves | One-line idea | Section |
| --- | --- | --- | --- |
| **Timeout** | Unbounded waiting | Stop waiting after a deadline | 1.5 |
| **Retry** | Transient failures | Try again, a limited number of times | 1.6 |
| **Exponential backoff with jitter** | Retry storms, synchronized retries | Wait longer between retries, randomly | 1.7 |
| **Circuit breaker** | Repeatedly calling a failing dependency | Stop calling it for a while, then probe | 1.8, Part 2 |
| **Bulkhead** | One dependency exhausting shared resources | Give each dependency its own limited pool | 1.9 |
| **Rate limiter** | Too many calls, from callers or to providers | Allow at most N calls per period | 1.10 |
| **Fallback** | No answer from a dependency | Return an alternative answer | 1.11 |
| **Graceful degradation** | Partial loss of functionality | Turn off non-essential features, keep the core | 1.12 |
| **Load shedding** | Overload of a whole service | Reject excess requests early | 3.11 |
| **Idempotency** | Duplicates from retries | Make repeating an operation safe | 4.7 |
| **Asynchronous messaging** | Temporal coupling | Queue work; process when the consumer is available | 4.2 |
| **Health checks** | Routing to broken instances | Remove unhealthy instances from rotation | 4.9 |

### Where each pattern lives

```mermaid
flowchart LR
    C[Client] --> G
    subgraph G["API Gateway"]
        g1[Rate limiting<br/>per client]
        g2[Load shedding]
        g3[Timeout + circuit breaker<br/>per route]
        g4[Retry: idempotent only]
    end
    G --> O
    subgraph O["Order Service"]
        o1[Bulkhead per dependency]
        o2[Timeout]
        o3[Circuit breaker per dependency]
        o4[Retry with backoff]
        o5[Fallback / degradation]
    end
    O --> P[Payment Service]
    subgraph P2["Payment Service"]
        p1[Rate limiter toward PayFast quota]
        p2[Idempotency keys]
    end
    P --> P2
    P2 --> F[PayFast]
```

Each layer protects itself and the layer below it. The gateway protects the system from clients; each service protects itself from its dependencies.

### Combining patterns

Patterns are wrappers around a call, so their **order** changes behavior. Resilience4j's annotations apply them in this default order, outermost first:

```text
Retry ( CircuitBreaker ( RateLimiter ( TimeLimiter ( Bulkhead ( the call ) ) ) ) )
```

```mermaid
flowchart LR
    R[Retry] --> CB[CircuitBreaker] --> RL[RateLimiter] --> TL[TimeLimiter] --> BH[Bulkhead] --> CALL[HTTP call]
```

What this order means in practice:

- **Bulkhead innermost**: a call only takes a concurrency slot when it actually runs.
- **TimeLimiter inside the circuit breaker**: a timeout is recorded by the breaker as a failure.
- **Circuit breaker inside Retry**: each retry attempt is counted by the breaker, and when the breaker opens, retries stop being useful (configure Retry to ignore `CallNotPermittedException`; section 4.6).

You can change the order with `resilience4j.<module>.<module>AspectOrder` properties; higher values are applied further out. The default is the right choice for almost every case.

### Choosing patterns per dependency

| ShopSphere dependency | Timeout | Retry | Circuit breaker | Bulkhead | Fallback |
| --- | --- | --- | --- | --- | --- |
| Order → User (read) | 1 s | Yes, 2 retries | Yes | Yes | No: order needs a real user |
| Order → Product (read price) | 1 s | Yes | Yes | Yes | Cached price for display only, never for charging |
| Order → Inventory (reserve) | 2 s | Yes, with idempotency key | Yes | Yes | No: fail the order cleanly |
| Order → Payment (charge) | 3 s | Only with idempotency key, once | Yes | Yes | No: 503 with "not charged" when certain |
| Order → Notification | 1 s | Async via broker | Yes | Yes | Queue for later |
| Payment → PayFast | 5 s | Only on connect errors, with PayFast idempotency key | Yes | Yes | No |

### Common mistakes

- Applying the same configuration to every dependency.
- Adding patterns without deciding what the user should see when they trigger.
- Changing the decorator order without understanding the consequences.

### Exercises

1. Copy the table and extend it to every call in ShopSphere, including database and broker calls.
2. Explain what changes if Retry is placed inside the circuit breaker instead of outside it.

### Key takeaways

- Each pattern addresses a specific failure; most dependencies need several.
- Patterns are applied in layers across the request path.
- Decorator order matters: Retry, CircuitBreaker, RateLimiter, TimeLimiter, Bulkhead, call.

---

## 1.5 Timeout Pattern

**Learning objectives**

- Explain why every remote call needs a timeout, and which timeouts exist.
- Choose timeout values from latency data.
- Configure timeouts for RestClient, WebClient, Feign, JDBC and Resilience4j's TimeLimiter.
- Propagate deadlines across services.

### Why timeouts come first

Without a timeout, a call to a hung dependency waits indefinitely, holding a thread, a connection and memory. Under load, every thread ends up waiting, and the service stops answering everything, including requests that never touch the slow dependency. That is the Black Friday story at the start of this guide.

A timeout converts **unbounded** waiting into **bounded** waiting. It is the cheapest, most important resilience pattern, and every other pattern assumes it is in place.

### The timeouts that exist

```mermaid
sequenceDiagram
    participant O as Order Service
    participant Pool as Connection pool
    participant P as Payment Service
    O->>Pool: borrow connection
    Note over O,Pool: 1. connection-acquire timeout
    O->>P: TCP connect (+ TLS)
    Note over O,P: 2. connect timeout
    O->>P: send request
    P-->>O: ...first byte... last byte
    Note over O,P: 3. read / response timeout<br/>(between bytes, or whole response)
    Note over O: 4. overall deadline for the operation<br/>(TimeLimiter, includes retries)
```

| Timeout | Guards against | Typical value |
| --- | --- | --- |
| Connection acquire | All pooled connections busy | 100 to 500 ms |
| Connect | Host down, packets dropped, wrong address | 500 ms to 2 s |
| Read / response | Slow or hung server | p99 of the dependency × 2 to 3 |
| Overall deadline | Retries and multiple steps adding up | Sum of what the caller can afford |
| Database statement | Slow queries, lock waits | 1 to 5 s for OLTP |
| Database connection acquire | Pool exhausted | 1 to 3 s |
| Transaction | Long-running transactions holding locks | A few seconds |

A **read timeout** in most HTTP clients measures inactivity between packets, not total time. A server trickling one byte per second never trips it. That is why an overall response timeout or a TimeLimiter is also needed.

### Choosing values

Start from data, not guesses:

1. Measure the dependency's p99 latency from `http_client_requests_seconds` (observability guide, section 10).
2. Set the read timeout at 2 to 3 times that p99. Payment p99 is 900 ms, so 2.5 to 3 seconds.
3. Check that the caller's own budget allows it. If the gateway gives checkout 10 seconds and Order makes four sequential calls, each call must finish well within that (section 4.5).

A timeout that is too short fails healthy requests during normal variance. A timeout that is too long protects nothing.

### RestClient

Boot configures the HTTP client factory for builder-created clients from properties:

```yaml
spring:
  http:
    clients:                      # Boot 3.4/3.5: spring.http.client
      connect-timeout: 1s
      read-timeout: 2s
```

Per client, set them on the request factory:

```java
package com.shopsphere.order.config;

@Configuration
public class PaymentClientConfig {

    @Bean
    RestClient paymentRestClient(@LoadBalanced RestClient.Builder builder) {
        HttpClient jdkClient = HttpClient.newBuilder()
                .connectTimeout(Duration.ofSeconds(1))
                .build();
        JdkClientHttpRequestFactory factory = new JdkClientHttpRequestFactory(jdkClient);
        factory.setReadTimeout(Duration.ofSeconds(3));         // whole-response timeout for the JDK client

        return builder.baseUrl("http://payment-service")
                .requestFactory(factory)
                .build();
    }
}
```

With the JDK `HttpClient`, the read timeout set on the factory applies to the whole response, which avoids the trickling-bytes problem.

### WebClient

```java
@Bean
WebClient notificationWebClient(@LoadBalanced WebClient.Builder builder) {
    reactor.netty.http.client.HttpClient netty = reactor.netty.http.client.HttpClient.create()
            .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 1000)
            .responseTimeout(Duration.ofSeconds(2));            // time to receive the response
    return builder.baseUrl("http://notification-service")
            .clientConnector(new ReactorClientHttpConnector(netty))
            .build();
}

// Per call, an overall deadline on the reactive pipeline:
webClient.post().uri("/api/v1/notifications").bodyValue(req)
        .retrieve().toBodilessEntity()
        .timeout(Duration.ofSeconds(2));
```

### OpenFeign

```yaml
spring:
  cloud:
    openfeign:
      client:
        config:
          default:
            connect-timeout: 1000
            read-timeout: 2000
          inventory-service:
            read-timeout: 2000
```

### Databases

```yaml
spring:
  datasource:
    hikari:
      connection-timeout: 2000          # wait at most 2 s for a pooled connection
      validation-timeout: 1000
  jpa:
    properties:
      jakarta.persistence.query.timeout: 3000   # default statement timeout, ms
```

```java
@Transactional(timeout = 5)            // seconds; the transaction is rolled back if exceeded
public Order createPending(...) { ... }
```

### Resilience4j TimeLimiter

TimeLimiter puts a deadline on asynchronous calls (`CompletableFuture`, `CompletionStage`, `Mono`, `Flux`). It does not interrupt synchronous blocking code; for blocking HTTP calls, configure the HTTP client's timeouts.

```yaml
resilience4j:
  timelimiter:
    instances:
      productSearch:
        timeout-duration: 1500ms
        cancel-running-future: true
```

```java
@TimeLimiter(name = "productSearch", fallbackMethod = "emptySearch")
public CompletableFuture<List<ProductDto>> search(String query) {
    return CompletableFuture.supplyAsync(() -> productClient.search(query), searchExecutor);
}

private CompletableFuture<List<ProductDto>> emptySearch(String query, TimeoutException ex) {
    return CompletableFuture.completedFuture(List.of());
}
```

### Deadline propagation

If the gateway gives checkout 10 seconds and Order has already spent 7, a call to Payment with a 3-second timeout cannot succeed in time. Some systems propagate the remaining budget:

```java
// Gateway or first service sets an absolute deadline
request.getHeaders().set("X-Request-Deadline", String.valueOf(Instant.now().plusSeconds(10).toEpochMilli()));

// Each downstream call uses min(own timeout, remaining budget)
long remaining = deadlineMillis - System.currentTimeMillis();
if (remaining <= 50) throw new DeadlineExceededException();
Duration timeout = Duration.ofMillis(Math.min(3000, remaining - 50));
```

gRPC does this natively. With HTTP, it is a convention you implement; many systems instead keep timeouts strictly decreasing by depth (section 4.5), which achieves most of the benefit with no code.

### Common mistakes

- Relying on library defaults, several of which are infinite or very long.
- A read timeout without an overall timeout, defeated by trickling responses.
- Timeouts longer than the caller's own timeout, so work continues after the caller has given up.
- Using TimeLimiter on synchronous methods and expecting it to stop the blocked thread.

### Exercises

1. Add a 5-second sleep to Payment Service and measure Order's response time with and without timeouts.
2. Write a stub server that sends one byte per second and show which timeout catches it.
3. Set per-dependency timeouts for Order Service from measured p99 values.

### Key takeaways

- Every remote call needs connect and response timeouts, and operations need an overall deadline.
- Derive values from p99 latency and the caller's budget.
- TimeLimiter is for asynchronous calls; blocking clients need their own timeouts.

---

## 1.6 Retry Pattern

**Learning objectives**

- Decide which failures are worth retrying.
- Configure retries with Resilience4j and with Spring Framework 7's `@Retryable`.
- Understand retry amplification and how to bound it.

### When a retry helps

A retry helps only when the failure is **transient**: likely to succeed if tried again shortly.

| Retry | Do not retry |
| --- | --- |
| Connection refused or reset (instance just died; the next attempt goes elsewhere) | 400 Bad Request, 422 validation errors |
| 502, 503, 504 | 401, 403 |
| Read timeouts on **idempotent** operations | 404 Not Found |
| 429 Too Many Requests, after `Retry-After` | 409 Conflict (out of stock is a business answer) |
| Database deadlock or serialization failure | Deserialization errors (the response will be the same) |
| | Timeouts on non-idempotent operations without an idempotency key |

Retrying a non-idempotent call after a timeout can perform the operation twice. The first attempt may have succeeded; only its response was lost. Section 4.7 shows how idempotency keys make such retries safe.

### Resilience4j Retry

```xml
<dependency>
  <groupId>io.github.resilience4j</groupId>
  <artifactId>resilience4j-spring-boot4</artifactId>        <!-- Boot 3: resilience4j-spring-boot3 -->
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-aspectj</artifactId>       <!-- Boot 3: spring-boot-starter-aop -->
</dependency>
```

```yaml
resilience4j:
  retry:
    configs:
      default:
        max-attempts: 3                              # TOTAL attempts, including the first
        wait-duration: 200ms
        retry-exceptions:
          - java.io.IOException
          - org.springframework.web.client.ResourceAccessException
          - org.springframework.web.client.HttpServerErrorException
        ignore-exceptions:
          - com.shopsphere.common.error.BusinessException
          - io.github.resilience4j.circuitbreaker.CallNotPermittedException
    instances:
      userService:
        base-config: default
      productService:
        base-config: default
```

```java
package com.shopsphere.order.client.user;

@Component
public class UserClient {

    private final RestClient rest;

    public UserClient(@Qualifier("userRestClient") RestClient rest) {
        this.rest = rest;
    }

    @Retry(name = "userService")
    public UserDto getUser(long id) {
        return rest.get().uri("/api/v1/users/{id}", id)
                .retrieve()
                .onStatus(s -> s.value() == 404, (req, res) -> { throw new UserNotFoundException(id); })
                .body(UserDto.class);
    }
}
```

`UserNotFoundException` extends `BusinessException`, so a 404 is never retried. Retry works through a Spring proxy, so calling `getUser` from inside `UserClient` itself bypasses it, exactly like `@Transactional`.

Retry can also be decided on **results**, for clients that return error responses instead of throwing:

```java
@Bean
RetryConfigCustomizer productRetryOnResult() {
    return RetryConfigCustomizer.of("productService", builder ->
            builder.retryOnResult(result -> result instanceof ResponseEntity<?> r && r.getStatusCode().is5xxServerError()));
}
```

### Spring Framework 7 `@Retryable`

Spring Framework 7 brought retry into the core framework, so simple cases need no extra library:

```java
@Configuration
@EnableResilientMethods            // enables @Retryable and @ConcurrencyLimit
public class ResilienceConfig { }
```

```java
@Retryable(
        includes = { ResourceAccessException.class, HttpServerErrorException.class },
        maxRetries = 2,             // RETRIES after the first attempt: 3 attempts in total
        delay = 200,                // ms
        multiplier = 2,
        maxDelay = 2000,
        jitter = 50)
public UserDto getUser(long id) { ... }
```

Watch the counting difference: Resilience4j's `max-attempts` **includes** the first attempt; Spring's `maxRetries` **excludes** it. `max-attempts: 3` and `maxRetries = 2` mean the same thing. `@Retryable` also works on methods returning `Mono` or `Flux`.

| | Resilience4j `@Retry` | Spring Framework 7 `@Retryable` |
| --- | --- | --- |
| Count | `max-attempts` includes first call | `maxRetries` excludes first call |
| Configuration | Central YAML, per instance | Annotation attributes (placeholders supported) |
| Metrics | Micrometer metrics per instance | Retry events you can listen to |
| Combines with circuit breaker, bulkhead | Yes, same library and ordering | Use alongside Resilience4j carefully |
| Choose for | Calls that also need circuit breakers | Simple retries, especially without other patterns |

### Retry amplification

```mermaid
flowchart LR
    U[1 user click] --> G[Gateway<br/>3 attempts]
    G --> O[Order<br/>3 attempts each]
    O --> P[Payment<br/>3 attempts each]
    P --> X["PayFast receives up to<br/>3 × 3 × 3 = 27 calls"]
```

Rules that keep retries from becoming an attack on your own system:

- **Retry at one layer per hop.** Usually the client closest to the failing call.
- **Few attempts.** Two or three in total.
- **Backoff with jitter** (section 1.7).
- **Stop when the circuit is open.** Ignore `CallNotPermittedException`.
- **Retry budget.** Limit retries to a fraction of normal traffic (for example 10%), so an outage cannot multiply load. Envoy and gRPC support this natively; in Spring code, a rate limiter on the retry path does the job.

### Common mistakes

- Retrying every exception, including validation errors and 404s.
- Retrying non-idempotent POSTs after timeouts.
- Confusing `max-attempts` and `maxRetries`.
- Retries at every layer.
- Self-invocation bypassing the retry proxy.

### Exercises

1. Make User Service fail randomly 30% of the time and compare Order's error rate with and without retry.
2. Return 404 from User Service and confirm no retries happen (check `resilience4j_retry_calls_total`).
3. Configure the same policy with `@Retryable` and with Resilience4j, and compare attempt counts in logs.

### Key takeaways

- Retry only transient failures, and only operations that are safe to repeat.
- Resilience4j counts total attempts; Spring's `@Retryable` counts retries.
- Bound retries: one layer, few attempts, backoff, and none while the circuit is open.

---

## 1.7 Exponential Backoff

**Learning objectives**

- Explain why fixed retry intervals cause retry storms.
- Compute exponential backoff schedules with caps.
- Add jitter, and choose between jitter strategies.
- Configure backoff in Resilience4j, Spring Framework 7 and Reactor.

### The problem with fixed intervals

If 1 000 clients fail at the same moment and all retry after exactly 200 ms, the recovering service receives 1 000 requests in the same millisecond, fails again, and every client retries again 200 ms later. The retries stay synchronized and keep the service down.

```mermaid
flowchart TB
    subgraph fixed["Fixed 200 ms interval"]
        f1["t=0: 1000 fail"] --> f2["t=200: 1000 retry together"] --> f3["t=400: 1000 retry together"]
    end
    subgraph jitter["Exponential backoff + jitter"]
        j1["t=0: 1000 fail"] --> j2["t=0-200: retries spread out"] --> j3["t=0-400: spread wider"] --> j4["t=0-800: load stays smooth"]
    end
```

### Exponential backoff

Each wait is the previous one times a multiplier, up to a maximum:

```text
wait(n) = min(maxWait, initialWait × multiplier^(n-1))
```

With an initial wait of 200 ms, multiplier 2 and a cap of 2 s:

| Retry | Wait before it |
| --- | --- |
| 1 | 200 ms |
| 2 | 400 ms |
| 3 | 800 ms |
| 4 | 1 600 ms |
| 5 | 2 000 ms (capped) |

Growing waits give a struggling service more room to recover, and the cap keeps a single request from waiting forever.

### Jitter

Exponential backoff alone still synchronizes clients that failed together: they all wait 200, then 400, then 800 ms. **Jitter** randomizes the wait.

| Strategy | Wait | Effect |
| --- | --- | --- |
| None | `exp` | Synchronized retries |
| Full jitter | `random(0, exp)` | Best spreading; some retries happen almost immediately |
| Equal jitter | `exp/2 + random(0, exp/2)` | Spread, with a guaranteed minimum wait |
| Bounded jitter (Spring, Resilience4j) | `exp ± jitter` or `exp ± exp × factor` | Simple; predictable range |

Analyses published by AWS found full jitter gives the lowest total work for competing clients. Any jitter is far better than none.

### Resilience4j

```yaml
resilience4j:
  retry:
    instances:
      inventoryService:
        max-attempts: 4
        wait-duration: 200ms                     # initial wait
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2
        exponential-max-wait-duration: 2s        # cap
        enable-randomized-wait: true             # jitter
        randomized-wait-factor: 0.5              # each wait varies by ±50%
```

Recent Resilience4j versions accept exponential backoff and randomized wait together. If your version rejects the combination at startup, configure the interval function in code:

```java
@Bean
RetryConfigCustomizer inventoryBackoff() {
    return RetryConfigCustomizer.of("inventoryService", builder -> builder
            .maxAttempts(4)
            .intervalFunction(IntervalFunction.ofExponentialRandomBackoff(
                    Duration.ofMillis(200), 2.0, 0.5, Duration.ofSeconds(2))));
}
```

### Spring Framework 7

```java
@Retryable(maxRetries = 3, delay = 200, multiplier = 2, maxDelay = 2000, jitter = 100)
public ReservationDto reserve(ReserveStockRequest request) { ... }
```

Spring applies the jitter by adding or subtracting a random amount up to `jitter` from each computed delay, never going below the base delay or above `maxDelay`.

### Reactor (WebClient)

```java
webClient.get().uri("/api/v1/products/{sku}", sku)
        .retrieve().bodyToMono(ProductDto.class)
        .retryWhen(Retry.backoff(3, Duration.ofMillis(200))          // reactor.util.retry.Retry
                .maxBackoff(Duration.ofSeconds(2))
                .jitter(0.5)                                          // default is 0.5
                .filter(ex -> ex instanceof WebClientRequestException
                        || ex instanceof WebClientResponseException.ServiceUnavailable));
```

### Honor `Retry-After`

When a server returns 429 or 503 with `Retry-After`, it is telling you when to come back. Waiting at least that long beats any computed schedule:

```java
@Bean
RetryConfigCustomizer payFastHonorsRetryAfter() {
    return RetryConfigCustomizer.of("payFast", builder -> builder
            .intervalBiFunction((attempt, either) -> {
                if (either.isLeft() && either.getLeft() instanceof HttpClientErrorException.TooManyRequests tooMany) {
                    return Math.min(parseRetryAfterMillis(tooMany), 5_000L);   // honor the server, with a cap
                }
                return 500L * attempt;                                         // otherwise a simple growing wait
            }));
}
```

The `Either` passed in comes from Resilience4j's core utilities: the left side holds the exception, the right side the result. Keep a maximum: never wait longer than the caller can afford.

### Common mistakes

- Fixed intervals with many clients.
- Exponential backoff without a cap, producing waits of minutes.
- Backoff waits that exceed the caller's timeout, so the retry happens after the caller gave up.
- Ignoring `Retry-After`.

### Exercises

1. Simulate 500 clients retrying a recovering service with fixed waits, then with exponential backoff and full jitter. Plot requests per 100 ms.
2. Compute the worst-case total time of the Inventory retry policy above and compare it with Order's budget.
3. Implement `Retry-After` handling for 429s from a stub PayFast.

### Key takeaways

- Backoff gives a failing service room; jitter stops clients from retrying in lockstep.
- Always cap the wait and keep total retry time within the caller's deadline.
- Respect `Retry-After` when the server provides it.

---

## 1.8 Circuit Breaker Pattern

**Learning objectives**

- Explain what a circuit breaker does and why timeouts and retries are not enough.
- Describe its states at a high level.
- Know where Part 2 covers each detail.

### Why timeouts and retries are not enough

With a 3-second timeout, a dead Payment Service costs every checkout 3 seconds plus retries before failing. At 50 checkouts per second, that is 150 threads permanently tied up waiting for answers that will never come, and a dependency that never gets a quiet moment to recover.

A **circuit breaker** watches the outcomes of calls to a dependency. When too many fail or are too slow, it **opens**: further calls fail immediately, without touching the network. After a wait, it lets a few trial calls through. If they succeed, it **closes** again.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure or slow-call rate too high
    Open --> HalfOpen: wait duration elapsed
    HalfOpen --> Closed: trial calls succeed
    HalfOpen --> Open: trial calls fail
```

| Without circuit breaker | With circuit breaker |
| --- | --- |
| Every call waits for the full timeout | Calls fail in microseconds while open |
| Threads and connections tied up | Resources freed for healthy work |
| The failing service keeps receiving full load | It receives almost nothing until probes succeed |
| Users wait, then see an error | Users get a fast, deliberate fallback |

### Where to put one

Put a circuit breaker on the **client side of every remote dependency** that can fail: one per downstream service, or per external API. Order Service has five: `userService`, `productService`, `inventoryService`, `paymentService`, `notificationService`. The gateway has one per route (Part 3).

### Where Part 2 goes deeper

| Topic | Section |
| --- | --- |
| States, including disabled and forced states | 2.2 |
| Internal architecture and sliding windows | 2.3, 2.9 |
| Every configuration property and its default | 2.6 |
| Failure rate and slow-call rate | 2.7, 2.8 |
| Automatic reset and half-open behavior | 2.10 |
| Fallback methods | 2.11 |
| Events, metrics and alerts | 2.12 |
| Feign, RestClient, WebClient, HTTP interfaces | 2.13, 2.14 |
| Testing and failure simulation | 2.15 |

### Key takeaways

- A circuit breaker stops calling a failing dependency, saving resources and giving it time to recover.
- Place one per dependency on the calling side.
- Part 2 covers configuration, tuning and testing in depth.

---

## 1.9 Bulkhead Pattern

**Learning objectives**

- Explain how one dependency can exhaust resources shared by all requests.
- Compare semaphore and thread-pool bulkheads.
- Configure Resilience4j bulkheads and Spring Framework 7's `@ConcurrencyLimit`.
- Isolate connection pools per dependency.

### The idea

Ships are divided into watertight compartments, called bulkheads, so a breach floods one compartment instead of sinking the ship. In software, a **bulkhead** gives each dependency its own limited share of resources, so a slow dependency can exhaust only its own share.

```mermaid
flowchart TB
    subgraph without["Without bulkheads: one shared pool of 200 threads"]
        T1[200 Tomcat threads] --> PAY1[Payment: slow<br/>takes all 200]
        T1 -. none left .-> PROD1[Product calls]
        T1 -. none left .-> USR1[User calls]
    end
    subgraph with["With bulkheads"]
        T2[200 Tomcat threads] --> BP[Payment bulkhead: max 30]
        T2 --> BPR[Product bulkhead: max 60]
        T2 --> BU[User bulkhead: max 40]
        BP --> PAY2[Payment: slow<br/>30 waiting, rest rejected fast]
        BPR --> PROD2[Product: unaffected]
        BU --> USR2[User: unaffected]
    end
```

Even with timeouts, a dependency that takes the full 3 seconds per call can absorb most threads at high traffic. A bulkhead caps it.

### Two kinds of bulkhead

| | Semaphore bulkhead | Thread-pool bulkhead |
| --- | --- | --- |
| How | Counts concurrent calls on the caller's thread | Runs calls on a dedicated thread pool with a queue |
| Return type | Any | `CompletableFuture` / `CompletionStage` |
| Overhead | Very low | Thread handoff per call |
| Isolation | Limits concurrency; the caller's thread still blocks | Caller's thread is freed; true isolation of execution |
| Works with virtual threads | Yes, ideal | Unnecessary with virtual threads |
| Use | Default choice | Async execution with strict isolation |

### Resilience4j semaphore bulkhead

```yaml
resilience4j:
  bulkhead:
    instances:
      paymentService:
        max-concurrent-calls: 30     # at most 30 calls in flight
        max-wait-duration: 50ms      # wait briefly for a slot, then reject
      productService:
        max-concurrent-calls: 60
        max-wait-duration: 20ms
```

```java
@Bulkhead(name = "paymentService", fallbackMethod = "paymentBusy")
@CircuitBreaker(name = "paymentService")
public PaymentDto charge(String idempotencyKey, ChargeRequest request) {
    return paymentHttp.charge(idempotencyKey, request);
}

private PaymentDto paymentBusy(String idempotencyKey, ChargeRequest request, BulkheadFullException ex) {
    throw new ServiceBusyException("payment-service");      // mapped to 503 + Retry-After
}
```

When the bulkhead is full, `BulkheadFullException` is thrown immediately (after `max-wait-duration`). Sizing: concurrent calls needed ≈ requests per second × average latency in seconds. Payment at 40 checkouts/s × 0.5 s = 20 in flight normally; 30 leaves headroom.

### Thread-pool bulkhead

```yaml
resilience4j:
  thread-pool-bulkhead:
    instances:
      reportExport:
        core-thread-pool-size: 4
        max-thread-pool-size: 8
        queue-capacity: 20
        keep-alive-duration: 20ms
```

```java
@Bulkhead(name = "reportExport", type = Bulkhead.Type.THREADPOOL)
public CompletableFuture<Report> export(ReportRequest request) {
    return CompletableFuture.completedFuture(reportService.build(request));
}
```

### Spring Framework 7 `@ConcurrencyLimit`

For a simple concurrency cap without the rest of Resilience4j:

```java
@ConcurrencyLimit(20)               // requires @EnableResilientMethods
public PaymentDto charge(...) { ... }
```

Calls beyond the limit wait for a slot rather than failing fast, which makes it a throttle more than a fail-fast bulkhead. It is particularly useful with virtual threads, where thread pools no longer impose a natural limit.

### Isolate connection pools too

Each dependency should have its own HTTP connection pool, so a slow dependency cannot hold every connection. With Apache HttpClient 5:

```java
@Bean
RestClient paymentRestClient(@LoadBalanced RestClient.Builder builder) {
    PoolingHttpClientConnectionManager pool = PoolingHttpClientConnectionManagerBuilder.create()
            .setMaxConnTotal(40)
            .setMaxConnPerRoute(40)
            .setDefaultConnectionConfig(ConnectionConfig.custom()
                    .setConnectTimeout(Timeout.ofSeconds(1))
                    .setSocketTimeout(Timeout.ofSeconds(3))
                    .build())
            .build();
    CloseableHttpClient http = HttpClients.custom()
            .setConnectionManager(pool)
            .setDefaultRequestConfig(RequestConfig.custom()
                    .setConnectionRequestTimeout(Timeout.ofMilliseconds(200))   // pool acquire timeout
                    .setResponseTimeout(Timeout.ofSeconds(3))
                    .build())
            .build();
    return builder.baseUrl("http://payment-service")
            .requestFactory(new HttpComponentsClientHttpRequestFactory(http))
            .build();
}
```

The same idea applies to databases: one Hikari pool per database, sized for its own load.

### Common mistakes

- One bulkhead shared by all dependencies, which isolates nothing.
- Limits sized without measuring, either rejecting normal traffic or protecting nothing.
- Thread-pool bulkheads everywhere, adding overhead and context-propagation problems (MDC, security context, traces).
- Forgetting that `@ConcurrencyLimit` queues rather than rejects.

### Exercises

1. Make Payment slow (3 s) and load-test Order with 200 concurrent users. Measure Product-only requests with and without bulkheads.
2. Size each Order Service bulkhead from measured request rates and latencies.
3. Add `resilience4j_bulkhead_available_concurrent_calls` to a Grafana panel and watch it during the load test.

### Key takeaways

- Bulkheads cap the resources one dependency can consume, keeping the rest of the service alive.
- Use semaphore bulkheads by default; thread-pool bulkheads for isolated async work.
- Separate connection pools per dependency are bulkheads too.

---

## 1.10 Rate Limiting

**Learning objectives**

- Distinguish server-side rate limiting from client-side throttling.
- Compare token bucket, leaky bucket and window algorithms.
- Protect an external API quota with Resilience4j's RateLimiter.
- Handle 429 responses correctly.

### Two directions

| | Server-side (inbound) | Client-side (outbound) |
| --- | --- | --- |
| Protects | Your service from its callers | Your callers' relationship with a provider |
| ShopSphere example | Gateway limits logins per IP | Payment Service stays under PayFast's 100 requests per second |
| Response when exceeded | 429 Too Many Requests | Wait, queue, or fail fast before calling |
| Where | Gateway (section 3.10), or service | In the client of the provider |

### Algorithms

| Algorithm | How it works | Bursts | Notes |
| --- | --- | --- | --- |
| **Token bucket** | Tokens refill at a steady rate up to a capacity; each request takes one | Allowed up to capacity | Spring Cloud Gateway's Redis limiter |
| **Leaky bucket** | Requests enter a queue drained at a fixed rate | Smoothed out | Good for steady output to a provider |
| **Fixed window** | Count requests per window (for example per second) | Up to twice the limit at window edges | Simple; Resilience4j's model |
| **Sliding window log / counter** | Count over a rolling window | No edge bursts | More memory or approximation |

```mermaid
flowchart LR
    subgraph tb["Token bucket"]
        refill[refill rate] --> bucket[(tokens)]
        req1[request] --> take{token?}
        bucket --> take
        take -->|yes| ok1[proceed]
        take -->|no| rej1[reject / wait]
    end
    subgraph fw["Fixed window (Resilience4j)"]
        period["every limit-refresh-period:<br/>permissions reset to limit-for-period"] --> perm[(permissions)]
        req2[request] --> takep{permission?}
        perm --> takep
        takep -->|yes| ok2[proceed]
        takep -->|"no: wait up to timeout-duration"| rej2[RequestNotPermitted]
    end
```

### Protecting the PayFast quota

PayFast allows 100 requests per second per merchant account. Payment Service runs three instances, so each gets about 30 (leaving headroom). Section 4.8 shows a shared limit across instances.

```yaml
resilience4j:
  ratelimiter:
    instances:
      payFast:
        limit-for-period: 30          # permissions per period
        limit-refresh-period: 1s      # period length
        timeout-duration: 200ms       # how long a call may wait for a permission
```

```java
package com.shopsphere.payment.gateway;

@Component
public class PayFastClient {

    private final RestClient rest;

    public PayFastClient(@Qualifier("payFastRestClient") RestClient rest) {
        this.rest = rest;
    }

    @RateLimiter(name = "payFast", fallbackMethod = "quotaExhausted")
    @CircuitBreaker(name = "payFast")
    @Retry(name = "payFast")
    public PayFastChargeResponse charge(String idempotencyKey, PayFastChargeRequest request) {
        return rest.post().uri("/v2/charges")
                .header("Idempotency-Key", idempotencyKey)       // PayFast deduplicates retries
                .body(request)
                .retrieve()
                .body(PayFastChargeResponse.class);
    }

    private PayFastChargeResponse quotaExhausted(String key, PayFastChargeRequest req, RequestNotPermitted ex) {
        throw new ServiceBusyException("payfast");               // 503 + Retry-After to the caller
    }
}
```

If no permission becomes available within `timeout-duration`, Resilience4j throws `RequestNotPermitted`. Keep that wait short; a long wait just moves the queue into your threads.

### Handling 429 from a provider

When PayFast returns 429 anyway (another system shares the account, or the limit changed):

- Treat 429 as retryable, but **only after** the `Retry-After` delay (section 1.7).
- Do **not** count 429 as a circuit-breaker failure by default; the provider is healthy, you are just over quota. Add it to `ignore-exceptions` on the breaker, or handle it before the breaker sees it.
- Emit a metric and alert when 429s appear: it means your outbound limit is wrong.

### Common mistakes

- Per-instance limits that multiply when you scale out (section 4.8).
- Long `timeout-duration`, so threads queue inside the limiter.
- Counting 429s as failures and opening the circuit on a healthy provider.
- Rate limiting as a substitute for capacity planning.

### Exercises

1. Configure the `payFast` limiter, run 200 charges per second through one instance, and count `RequestNotPermitted`.
2. Make the PayFast stub return 429 with `Retry-After: 2` and verify the retry waits.
3. Scale Payment to five instances and explain what happens to the effective outbound rate.

### Key takeaways

- Inbound limits protect you from callers; outbound limits protect provider quotas.
- Token bucket allows bursts; fixed windows are simple; choose per need.
- Resilience4j's RateLimiter waits briefly for a permission, then fails fast with `RequestNotPermitted`.

---

## 1.11 Fallback Mechanisms

**Learning objectives**

- Choose an appropriate fallback type for each dependency.
- Write Resilience4j fallback methods with correct signatures.
- Keep fallbacks honest, cheap and observable.

### What a fallback is

A **fallback** is the alternative behavior when a call fails, times out, or is rejected by a circuit breaker, bulkhead or rate limiter. It decides what the caller receives instead of an exception.

| Fallback type | Description | ShopSphere example |
| --- | --- | --- |
| **Cached value** | Last known good response | Product details from Redis when Product Service is down |
| **Default value** | A safe, neutral answer | Empty recommendations list |
| **Alternative source** | Another service or replica | Read-only product replica; secondary payment provider |
| **Stub / static content** | Pre-built content | "Bestsellers" list from a static file |
| **Deferred work** | Accept now, do later | Queue the confirmation email in the outbox |
| **Fail fast with a clear message** | No substitute exists; explain | Checkout: "Payment is temporarily unavailable. You have not been charged." |

### Rules

1. **Never fake success for writes.** A fallback that returns a made-up order ID is worse than an error.
2. **Never return data that misleads.** An empty order history tells customers their orders vanished. Return 503 instead.
3. **Mark degraded data.** A cached product response carries `X-Served-From: cache`, so clients and logs know.
4. **Keep fallbacks cheap and local.** A fallback that calls another remote service can fail in the same way, and adds load during an incident.
5. **Do not fall back on business errors.** "Out of stock" (409) is a correct answer, not a failure to hide.
6. **Measure fallbacks.** A counter per fallback shows how often users get degraded responses.

### Resilience4j fallback methods

```java
package com.shopsphere.order.client.product;

@Component
public class ProductClient {

    private static final Logger log = LoggerFactory.getLogger(ProductClient.class);

    private final RestClient rest;
    private final ProductCache cache;
    private final MeterRegistry meters;

    public ProductClient(@Qualifier("productRestClient") RestClient rest, ProductCache cache, MeterRegistry meters) {
        this.rest = rest;
        this.cache = cache;
        this.meters = meters;
    }

    @CircuitBreaker(name = "productService", fallbackMethod = "fromCache")
    @Retry(name = "productService")
    public ProductDto getProduct(String sku) {
        ProductDto product = rest.get().uri("/api/v1/products/{sku}", sku)
                .retrieve()
                .onStatus(s -> s.value() == 404, (req, res) -> { throw new ProductNotFoundException(sku); })
                .body(ProductDto.class);
        cache.put(sku, product);                         // keep the fallback cache warm on success
        return product;
    }

    // Fallback for "circuit is open": no call was made
    private ProductDto fromCache(String sku, CallNotPermittedException ex) {
        return cachedOrFail(sku, "circuit open");
    }

    // Fallback for any other failure
    private ProductDto fromCache(String sku, Exception ex) {
        if (ex instanceof ProductNotFoundException nf) throw nf;     // business answer: rethrow
        return cachedOrFail(sku, ex.getClass().getSimpleName());
    }

    private ProductDto cachedOrFail(String sku, String reason) {
        meters.counter("shopsphere.fallback", "client", "product", "reason", reason).increment();
        return cache.get(sku)
                .map(p -> p.withStale(true))
                .orElseThrow(() -> new ServiceUnavailableException("product-service"));
    }
}
```

Fallback method rules in Resilience4j:

| Rule | Detail |
| --- | --- |
| Location | Same class as the protected method |
| Return type | Same as the protected method (or compatible, such as the same `Mono` type) |
| Parameters | Same parameters, in order, plus one exception parameter at the end |
| Overloads | Several fallbacks with different exception types are allowed; the most specific matching one is chosen |
| Exceptions | A fallback may throw; the exception propagates to the caller |

Configure ignored business exceptions on the circuit breaker too (section 2.7), so a 404 neither counts as a failure nor needs special handling in every fallback. The `instanceof` check above is a safety net.

### Fallbacks on stacked annotations

With `@Retry` and `@CircuitBreaker` on one method, each can have a fallback. Define it **on one annotation only**, normally the circuit breaker, as above. If both have fallbacks, the inner one runs first and the outer layer never sees a failure, which hides problems from metrics and retries.

### Common mistakes

- A fallback that returns `null` and pushes a `NullPointerException` elsewhere.
- Wrong fallback signature: Resilience4j fails at call time with "No fallback method match found".
- Fallbacks hiding business errors.
- Fallbacks with no metric, so degraded mode goes unnoticed for days.

### Exercises

1. Implement the product cache fallback and stop Product Service. Check responses are marked stale.
2. Add a second fallback for `BulkheadFullException` that returns 503 immediately instead of reading the cache.
3. Chart `shopsphere_fallback_total` by client and reason.

### Key takeaways

- Choose a fallback type per dependency; for writes, a clear error is often the only honest fallback.
- Resilience4j fallbacks live in the same class with the same signature plus an exception.
- Mark degraded responses, keep fallbacks local, and count them.

---

## 1.12 Graceful Degradation

**Learning objectives**

- Classify features by criticality.
- Design degraded modes for ShopSphere pages and flows.
- Use feature flags and kill switches to shed non-essential work.
- Compose pages so optional parts fail independently.

### From fallbacks to degraded modes

A fallback handles one call. **Graceful degradation** is a system-level decision: when capacity or dependencies are reduced, deliberately turn off less important features so the important ones keep working.

### Classify features

| Tier | Meaning | ShopSphere features |
| --- | --- | --- |
| **Critical** | The business stops without it | Browse products, cart, checkout, payment, order confirmation |
| **Important** | Valuable, but the core works without it | Search, stock indicators, order history |
| **Optional** | Nice to have | Recommendations, reviews, "customers also bought", personalised banners |

### Degraded modes

| Situation | Degraded behavior |
| --- | --- |
| Recommendation service down | Product page shows no recommendations section |
| Review service slow | Reviews load asynchronously, or "Reviews unavailable" |
| Search cluster overloaded | Category browsing only; search box shows a notice |
| Inventory slow | Hide exact stock counts; show "In stock" from cached data; still reserve at checkout |
| PayFast degraded | Checkout shows "Card payments are delayed"; offer PayPal if available |
| Overall overload | Shed optional tiers first (section 3.11), keep checkout |

### Composing a page with independent parts

The product page in a BFF or aggregating service fetches several parts. Critical parts must succeed; optional parts must not be able to fail the page:

```java
package com.shopsphere.bff.product;

@Service
public class ProductPageService {

    private final WebClient products;
    private final WebClient reviews;
    private final WebClient recommendations;

    // constructor omitted

    public Mono<ProductPage> page(String sku) {
        Mono<ProductDto> product = products.get().uri("/api/v1/products/{sku}", sku)
                .retrieve().bodyToMono(ProductDto.class)
                .timeout(Duration.ofSeconds(1));                                    // critical: errors propagate

        Mono<List<ReviewDto>> topReviews = reviews.get().uri("/api/v1/reviews?sku={sku}&limit=3", sku)
                .retrieve().bodyToFlux(ReviewDto.class).collectList()
                .timeout(Duration.ofMillis(300))
                .onErrorReturn(List.of());                                          // optional: degrade to empty

        Mono<List<ProductDto>> recs = recommendations.get().uri("/api/v1/recommendations/{sku}", sku)
                .retrieve().bodyToFlux(ProductDto.class).collectList()
                .timeout(Duration.ofMillis(200))
                .onErrorReturn(List.of());

        return Mono.zip(product, topReviews, recs)
                .map(t -> new ProductPage(t.getT1(), t.getT2(), t.getT3(),
                        t.getT2().isEmpty() || t.getT3().isEmpty()));               // degraded flag for the UI
    }
}
```

The three calls run in parallel. Optional parts have shorter timeouts, so they can never make the page slower than the critical call.

### Kill switches

A **kill switch** turns a feature off at runtime, without a deployment. Operators flip it during an incident to free capacity:

```java
@ConfigurationProperties("shopsphere.features")
@RefreshScope
public record FeatureFlags(boolean recommendations, boolean reviews, boolean exactStockCounts) { }
```

```yaml
# config-repo/application.yml
shopsphere:
  features:
    recommendations: true
    reviews: true
    exact-stock-counts: true
```

```java
Mono<List<ProductDto>> recs = flags.recommendations()
        ? fetchRecommendations(sku)
        : Mono.just(List.of());
```

Commit `recommendations: false`, call `/actuator/refresh` (or Spring Cloud Bus for all instances), and the feature stops calling its backend within seconds. Dedicated feature flag services (OpenFeature with a provider, Unleash, LaunchDarkly) add per-user targeting and audit trails.

### Brownouts

A **brownout** degrades optional features automatically when the system is under pressure, for example when p95 latency exceeds a threshold or a bulkhead is near full. It is a dial rather than a switch: show recommendations to 50% of requests, then 10%, then none. Start with manual kill switches; automate once you trust the signals.

### Tell the user

Degraded modes should be visible: "Recommendations are unavailable right now" is better than an empty space that looks like a bug. For checkout, say exactly what happened and whether money moved.

### Common mistakes

- No classification, so every feature is treated as critical.
- Optional calls with timeouts as long as critical ones.
- Kill switches that require a redeploy.
- Silent degradation that confuses users and support.

### Exercises

1. Classify every ShopSphere feature into the three tiers and agree it with "the business" (a classmate).
2. Implement the product page composition and stop the recommendation stub. Measure page latency.
3. Add the `recommendations` kill switch and toggle it at runtime under load.

### Key takeaways

- Decide in advance which features can be turned off, and in which order.
- Compose responses so optional parts fail independently with short timeouts.
- Kill switches and brownouts give operators control during incidents.

---

## 1.13 Fault Tolerance with Resilience4j

**Learning objectives**

- Describe Resilience4j's modules and core design.
- Set up Resilience4j in Spring Boot 4 and Boot 3.
- Configure a complete per-dependency resilience profile for Order Service.
- Use the programmatic API and the `Decorators` builder.
- Compare Resilience4j with Spring Cloud CircuitBreaker and Spring Framework's built-ins.

### Design

Resilience4j is a lightweight fault-tolerance library for Java, designed around functional composition. Each pattern is a **decorator** around a `Supplier`, `Callable`, `Function`, `CompletionStage` or Reactor type. Netflix Hystrix, its predecessor in the Spring world, is in maintenance mode and should not be used for new work.

| Module | Pattern | Key class | Exception when rejecting |
| --- | --- | --- | --- |
| `resilience4j-circuitbreaker` | Circuit breaker | `CircuitBreaker` | `CallNotPermittedException` |
| `resilience4j-retry` | Retry | `Retry` | (the last failure) |
| `resilience4j-bulkhead` | Semaphore and thread-pool bulkheads | `Bulkhead`, `ThreadPoolBulkhead` | `BulkheadFullException` |
| `resilience4j-ratelimiter` | Rate limiter | `RateLimiter` | `RequestNotPermitted` |
| `resilience4j-timelimiter` | Timeouts for async calls | `TimeLimiter` | `TimeoutException` |
| `resilience4j-cache` | Result caching | `Cache` | |
| `resilience4j-reactor` | Reactor operators | `CircuitBreakerOperator`, etc. | |
| `resilience4j-micrometer` | Metrics | | |
| `resilience4j-spring-boot4` / `-spring-boot3` | Annotations, properties, actuator | | |

Each module has the same structure:

```mermaid
flowchart LR
    CFG["Config<br/>(CircuitBreakerConfig)"] --> REG["Registry<br/>(CircuitBreakerRegistry)<br/>one per module"]
    REG --> INST["Named instance<br/>'paymentService'"]
    INST --> DEC["Decorates your call"]
    INST --> EVT["EventPublisher<br/>success, error, state change"]
    EVT --> MIC["Micrometer metrics,<br/>actuator, logs"]
```

Instances are created once per name and shared. All calls through `paymentService` contribute to the same state.

### Setup

```xml
<!-- Spring Boot 4 -->
<dependency>
  <groupId>io.github.resilience4j</groupId>
  <artifactId>resilience4j-spring-boot4</artifactId>
  <version>${resilience4j.version}</version>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-aspectj</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<!-- For Mono/Flux return types -->
<dependency>
  <groupId>io.github.resilience4j</groupId>
  <artifactId>resilience4j-reactor</artifactId>
  <version>${resilience4j.version}</version>
</dependency>
```

| | Spring Boot 4 | Spring Boot 3 |
| --- | --- | --- |
| Resilience4j integration | `resilience4j-spring-boot4` | `resilience4j-spring-boot3` |
| AOP starter | `spring-boot-starter-aspectj` | `spring-boot-starter-aop` |

Resilience4j is not in Spring Boot's dependency management. Set `resilience4j.version` in your parent POM, or import its BOM (`io.github.resilience4j:resilience4j-bom`). If you also use Spring Cloud CircuitBreaker, let Spring Cloud's BOM manage the version to keep them aligned.

### A complete profile for Order Service

```yaml
# config-repo/order-service.yml
resilience4j:

  circuitbreaker:
    configs:
      default:
        sliding-window-type: COUNT_BASED
        sliding-window-size: 50
        minimum-number-of-calls: 20
        failure-rate-threshold: 50
        slow-call-duration-threshold: 2s
        slow-call-rate-threshold: 80
        wait-duration-in-open-state: 20s
        permitted-number-of-calls-in-half-open-state: 5
        automatic-transition-from-open-to-half-open-enabled: true
        register-health-indicator: true
        record-exceptions:
          - java.io.IOException
          - java.util.concurrent.TimeoutException
          - org.springframework.web.client.ResourceAccessException
          - org.springframework.web.client.HttpServerErrorException
        ignore-exceptions:
          - com.shopsphere.common.error.BusinessException
    instances:
      userService:         { base-config: default }
      productService:      { base-config: default }
      inventoryService:    { base-config: default }
      paymentService:
        base-config: default
        slow-call-duration-threshold: 3s
        wait-duration-in-open-state: 30s
      notificationService: { base-config: default }

  retry:
    configs:
      default:
        max-attempts: 3
        wait-duration: 200ms
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2
        exponential-max-wait-duration: 1s
        retry-exceptions:
          - java.io.IOException
          - org.springframework.web.client.ResourceAccessException
          - org.springframework.web.client.HttpServerErrorException
        ignore-exceptions:
          - com.shopsphere.common.error.BusinessException
          - io.github.resilience4j.circuitbreaker.CallNotPermittedException
          - io.github.resilience4j.bulkhead.BulkheadFullException
    instances:
      userService:      { base-config: default }
      productService:   { base-config: default }
      inventoryService: { base-config: default }     # safe: reservations are idempotent by orderId
      paymentService:
        base-config: default
        max-attempts: 2                               # safe only because of the idempotency key

  bulkhead:
    instances:
      userService:         { max-concurrent-calls: 40, max-wait-duration: 20ms }
      productService:      { max-concurrent-calls: 60, max-wait-duration: 20ms }
      inventoryService:    { max-concurrent-calls: 40, max-wait-duration: 20ms }
      paymentService:      { max-concurrent-calls: 30, max-wait-duration: 50ms }
      notificationService: { max-concurrent-calls: 20, max-wait-duration: 0ms }

management:
  health:
    circuitbreakers:
      enabled: true
  endpoints:
    web:
      exposure:
        include: health,info,prometheus,circuitbreakers,circuitbreakerevents,retries,bulkheads
```

And the payment client, with all three patterns on one method:

```java
package com.shopsphere.order.client.payment;

@Component
public class ResilientPaymentClient {

    private final PaymentClient payments;               // HTTP interface from the microservices guide

    public ResilientPaymentClient(PaymentClient payments) {
        this.payments = payments;
    }

    @Retry(name = "paymentService")
    @CircuitBreaker(name = "paymentService", fallbackMethod = "paymentUnavailable")
    @Bulkhead(name = "paymentService")
    public PaymentDto charge(long orderId, ChargeRequest request) {
        return payments.charge("order-" + orderId, request);          // idempotency key from the order ID
    }

    private PaymentDto paymentUnavailable(long orderId, ChargeRequest request, CallNotPermittedException ex) {
        throw new PaymentNotAttemptedException(orderId);    // certain: no call was made
    }

    private PaymentDto paymentUnavailable(long orderId, ChargeRequest request, BulkheadFullException ex) {
        throw new PaymentNotAttemptedException(orderId);    // certain: no call was made
    }

    private PaymentDto paymentUnavailable(long orderId, ChargeRequest request, Exception ex) {
        throw new PaymentOutcomeUnknownException(orderId, ex);   // may have reached Payment: reconcile
    }
}
```

The distinction between "not attempted" and "outcome unknown" drives what Order Service does next: release stock and fail cleanly, or mark the order `PAYMENT_UNKNOWN` for reconciliation (section 4.4).

### Programmatic use

Annotations need Spring proxies. Programmatic decoration works anywhere, including inside lambdas and non-Spring classes:

```java
@Component
public class ProgrammaticInventoryClient {

    private final InventoryHttp http;
    private final CircuitBreaker breaker;
    private final io.github.resilience4j.retry.Retry retry;
    private final io.github.resilience4j.bulkhead.Bulkhead bulkhead;

    public ProgrammaticInventoryClient(InventoryHttp http,
                                       CircuitBreakerRegistry breakers,
                                       RetryRegistry retries,
                                       BulkheadRegistry bulkheads) {
        this.http = http;
        this.breaker = breakers.circuitBreaker("inventoryService");       // same instance as the annotations use
        this.retry = retries.retry("inventoryService");
        this.bulkhead = bulkheads.bulkhead("inventoryService");
    }

    public ReservationDto reserve(ReserveStockRequest request) {
        Supplier<ReservationDto> decorated = Decorators.ofSupplier(() -> http.reserve(request))
                .withBulkhead(bulkhead)                 // innermost
                .withCircuitBreaker(breaker)
                .withRetry(retry)                       // outermost
                .withFallback(List.of(CallNotPermittedException.class, BulkheadFullException.class),
                        ex -> { throw new InventoryUnavailableException(ex); })
                .decorate();
        return decorated.get();
    }
}
```

With `Decorators`, the order you call `with...` is inside-out: the first is applied closest to the call. Inject the registries from Spring so instances share configuration, metrics and state with the annotation-based ones.

### Choosing an integration

| Need | Use |
| --- | --- |
| Circuit breaker, retry, bulkhead, rate limiter in service code | Resilience4j annotations |
| Feign client circuit breakers | Spring Cloud CircuitBreaker (section 2.13) |
| Gateway route circuit breakers | Spring Cloud CircuitBreaker reactor starter (Part 3) |
| A simple retry or concurrency cap, no other patterns | Spring Framework 7 `@Retryable` / `@ConcurrencyLimit` |
| Non-Spring code, or full control | Resilience4j programmatic API |

### Common mistakes

- No AOP starter, so annotations are silently ignored.
- Annotations on private methods or self-invocations, which the proxy never sees.
- Different instance names in annotations and YAML (`paymentService` vs `payment-service`), so defaults apply instead of your configuration.
- Resilience4j and Spring Cloud CircuitBreaker versions that disagree.

### Exercises

1. Add the complete profile to Order Service and confirm every instance appears at `/actuator/circuitbreakers`.
2. Misspell one instance name in YAML and observe which configuration it gets.
3. Rewrite `ResilientPaymentClient` with the programmatic `Decorators` API.

### Key takeaways

- Resilience4j decorates calls with independent modules sharing one registry design.
- Use `resilience4j-spring-boot4` with the AspectJ starter on Boot 4.
- Configure per dependency, and distinguish "not attempted" from "outcome unknown" in fallbacks.

---

## 1.14 Exception Handling in Distributed Systems

**Learning objectives**

- Classify errors as business or technical, retryable or not.
- Translate downstream errors into your own exception hierarchy.
- Return consistent, safe error responses with Problem Details.
- Handle the third outcome: unknown.

### Three outcomes, not two

A local method returns or throws. A remote call has three outcomes:

| Outcome | Example | What you know |
| --- | --- | --- |
| Success | 201 Created | It happened |
| Definite failure | 400, 409, connection refused before sending | It did not happen (or was rejected) |
| **Unknown** | Read timeout, connection reset after sending, 504 | It may or may not have happened |

Unknown outcomes are where distributed systems lose money and data. Every write path needs an explicit answer for them: query the outcome, retry with an idempotency key, or reconcile later.

### Classify every error

| | Retryable | Not retryable |
| --- | --- | --- |
| **Technical** | Timeout, connection reset, 502/503/504, deadlock | Deserialization error, 401 from misconfigured credentials |
| **Business** | Rarely (for example "try again after stock replenishment") | Out of stock, validation failed, payment declined, not found |

Business errors are correct answers. They must never trip circuit breakers or be retried.

### A ShopSphere exception hierarchy

```java
package com.shopsphere.common.error;

public abstract class ShopSphereException extends RuntimeException {
    protected ShopSphereException(String message, Throwable cause) { super(message, cause); }
    public abstract HttpStatus status();
    public abstract String code();                        // stable, machine-readable
}

// Correct answers: never retried, never counted by circuit breakers
public abstract class BusinessException extends ShopSphereException {
    protected BusinessException(String message) { super(message, null); }
}

public class InsufficientStockException extends BusinessException {
    private final String sku;
    public InsufficientStockException(String sku) { super("Insufficient stock for " + sku); this.sku = sku; }
    public HttpStatus status() { return HttpStatus.CONFLICT; }
    public String code() { return "INSUFFICIENT_STOCK"; }
}

public class PaymentDeclinedException extends BusinessException {
    public PaymentDeclinedException(String reason) { super("Payment declined: " + reason); }
    public HttpStatus status() { return HttpStatus.PAYMENT_REQUIRED; }
    public String code() { return "PAYMENT_DECLINED"; }
}

// Technical problems with dependencies
public abstract class DependencyException extends ShopSphereException {
    private final String dependency;
    protected DependencyException(String dependency, String message, Throwable cause) {
        super(message, cause);
        this.dependency = dependency;
    }
    public String dependency() { return dependency; }
}

public class ServiceUnavailableException extends DependencyException {
    public ServiceUnavailableException(String dependency) { super(dependency, dependency + " unavailable", null); }
    public HttpStatus status() { return HttpStatus.SERVICE_UNAVAILABLE; }
    public String code() { return "DEPENDENCY_UNAVAILABLE"; }
}

public class PaymentOutcomeUnknownException extends DependencyException {
    public PaymentOutcomeUnknownException(long orderId, Throwable cause) {
        super("payment-service", "Payment outcome unknown for order " + orderId, cause);
    }
    public HttpStatus status() { return HttpStatus.ACCEPTED; }      // order accepted, being confirmed
    public String code() { return "PAYMENT_PENDING_CONFIRMATION"; }
}
```

### Translate at the client boundary

Downstream error formats must not leak into your domain. Each client converts them:

```java
@Bean
RestClient inventoryRestClient(@LoadBalanced RestClient.Builder builder, ObjectMapper mapper) {
    return builder.baseUrl("http://inventory-service")
            .defaultStatusHandler(HttpStatusCode::isError, (request, response) -> {
                ProblemDetail problem = readProblem(mapper, response);      // tolerate non-JSON bodies
                String code = problem != null ? (String) problem.getProperties().get("code") : null;
                int status = response.getStatusCode().value();
                if (status == 409 && "INSUFFICIENT_STOCK".equals(code)) {
                    throw new InsufficientStockException((String) problem.getProperties().get("sku"));
                }
                if (status == 404) throw new ProductNotFoundException(String.valueOf(problem));
                if (status >= 500) throw new HttpServerErrorException(response.getStatusCode());   // retryable
                throw new UnexpectedDependencyResponseException("inventory-service", status);
            })
            .build();
}
```

### Consistent responses

Every service returns Problem Details (RFC 9457) with a stable `code` and the trace ID:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);
    private final Tracer tracer;

    public GlobalExceptionHandler(Tracer tracer) { this.tracer = tracer; }

    @ExceptionHandler(ShopSphereException.class)
    ResponseEntity<ProblemDetail> handle(ShopSphereException ex) {
        if (ex instanceof DependencyException) {
            log.warn("Dependency problem: {}", ex.getMessage(), ex.getCause());
        }
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(ex.status(), publicMessage(ex));
        problem.setProperty("code", ex.code());
        traceId().ifPresent(id -> problem.setProperty("traceId", id));
        ResponseEntity.BodyBuilder response = ResponseEntity.status(ex.status());
        if (ex.status() == HttpStatus.SERVICE_UNAVAILABLE) {
            response.header(HttpHeaders.RETRY_AFTER, "10");
        }
        return response.body(problem);
    }

    @ExceptionHandler(Exception.class)
    ResponseEntity<ProblemDetail> unexpected(Exception ex) {
        log.error("Unexpected error", ex);
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR,
                "An unexpected error occurred");                    // no internals leaked
        problem.setProperty("code", "INTERNAL_ERROR");
        traceId().ifPresent(id -> problem.setProperty("traceId", id));
        return ResponseEntity.internalServerError().body(problem);
    }

    private Optional<String> traceId() {
        return Optional.ofNullable(tracer.currentSpan()).map(s -> s.context().traceId());
    }

    private String publicMessage(ShopSphereException ex) {
        return ex instanceof BusinessException ? ex.getMessage() : "A dependent service is temporarily unavailable";
    }
}
```

```json
{
  "type": "about:blank",
  "title": "Conflict",
  "status": 409,
  "detail": "Insufficient stock for KB-100",
  "code": "INSUFFICIENT_STOCK",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```

### How callers should react

| Status | Caller action |
| --- | --- |
| 400, 422 | Fix the request; do not retry |
| 401, 403 | Re-authenticate or stop; do not retry |
| 404 | Treat as absent; do not retry |
| 409 | Business conflict; show it to the user |
| 429 | Retry after `Retry-After` |
| 202 with a pending code | Poll or wait for a notification |
| 500 | Retry only if idempotent, with backoff |
| 502, 503, 504 | Retry if idempotent, with backoff; respect `Retry-After` |

### Common mistakes

- Returning 500 for business errors, which makes clients and circuit breakers treat them as outages.
- Leaking stack traces, internal hostnames or SQL in error bodies.
- Letting `HttpClientErrorException` from a downstream service bubble up as your own 500.
- Treating timeouts on writes as definite failures.

### Exercises

1. Implement the hierarchy and error translation for Inventory, and verify 409s are neither retried nor counted by the breaker.
2. Return an HTML error page from a stub and make sure your client still produces a sensible exception.
3. List every write call in ShopSphere and decide how each handles an unknown outcome.

### Key takeaways

- Remote calls have three outcomes: success, failure and unknown.
- Classify errors as business or technical; only technical ones are retried or counted by breakers.
- Translate downstream errors at the client, and return Problem Details with a stable code and trace ID.

---

## 1.15 Service Failure and Recovery Strategies

**Learning objectives**

- Describe the lifecycle of a failure from detection to recovery.
- Apply recovery strategies: restart, failover, rollback, retry later, compensation and reconciliation.
- Recover safely after an outage, without a thundering herd.

### The failure lifecycle

```mermaid
flowchart LR
    D[Detect<br/>health checks, metrics,<br/>alerts, breaker opens] --> I[Isolate<br/>circuit breaker, bulkhead,<br/>remove from rotation]
    I --> M[Mitigate<br/>fallback, degrade,<br/>shed load, roll back]
    M --> R[Recover<br/>restart, failover,<br/>half-open probes]
    R --> F[Repair<br/>reconcile, compensate,<br/>replay messages]
    F --> L[Learn<br/>review, add the missing<br/>signal or pattern]
```

Most of this guide's patterns automate the first four steps. The last two are where data is made consistent again and where the system gets better.

### Recovery strategies

| Strategy | When | ShopSphere example | Automated by |
| --- | --- | --- | --- |
| **Restart** | Process is broken (deadlock, OOM, corrupted state) | Inventory hangs after a memory leak | Liveness probe, Docker restart policy (section 4.10) |
| **Failover** | Instance, zone or database primary fails | PostgreSQL primary fails over to replica | Load balancer, Eureka, database HA |
| **Rollback** | A deployment caused it | Payment 2.3.0 raises errors | Deployment pipeline, canary analysis |
| **Retry later** | Dependency is temporarily down | Notification queued in outbox, sent when broker returns | Outbox relay, message broker |
| **Compensation** | Part of a workflow succeeded, part failed | Payment failed after stock reserved: release stock | Saga orchestrator (section 4.4) |
| **Reconciliation** | Outcome unknown, or compensation failed | Order `PAYMENT_UNKNOWN`: ask Payment what happened | Scheduled reconciliation job |
| **Replay** | Messages failed and were parked | DLQ messages replayed after a bug fix | DLQ tooling (section 4.13) |
| **Scale out** | Overload | Product Service under sale traffic | Autoscaler |

### Recovering without a thundering herd

The moment a dependency recovers is dangerous. Every client, queue and cache rushes back at once.

| Risk | Mitigation |
| --- | --- |
| All circuit breakers close together and send full traffic | Half-open state limits trial calls; staggered wait durations with `wait-interval-function-in-open-state` |
| All clients retry together | Backoff with jitter |
| Queued messages flood consumers | Consumer concurrency limits, prefetch limits |
| Cold caches send everything to the database | Cache warm-up, request coalescing, stale-while-revalidate |
| Restarted instances get full traffic before JIT warm-up | Readiness delays, load balancer slow start |

### A recovery runbook outline

Each critical dependency should have a short runbook:

1. **Signals**: which alert fires and which dashboard panel shows it.
2. **Confirm**: commands or queries to confirm the cause.
3. **Mitigate**: kill switches to flip, traffic to shift, or rollback command.
4. **Recover**: how the system recovers on its own, and what to do if it does not.
5. **Repair**: reconciliation jobs to run, DLQ to replay, data to check.
6. **Verify**: SLO graphs back to normal; stuck-state queries return zero.

### Common mistakes

- Automating detection and mitigation, but leaving repair as an unwritten manual task.
- Recovery that triggers a second outage through synchronized load.
- No record of what was compensated or reconciled, making audits impossible.

### Exercises

1. Write the runbook for "PayFast slow" using the outline.
2. Restart Product Service under load and observe latency of the first minute. Add a readiness delay and compare.
3. For each recovery strategy, identify the ShopSphere component that implements it, or note the gap.

### Key takeaways

- Failure handling runs from detection to repair and learning.
- Combine automatic recovery (restarts, failover, probes) with explicit repair (compensation, reconciliation, replay).
- Plan the recovery moment as carefully as the failure.

---

# Part 2: Circuit Breaker in Spring Boot

## 2.1 Introduction to Circuit Breaker Pattern

**Learning objectives**

- Explain the problem a circuit breaker solves and its origin.
- Describe its three benefits: fail fast, free resources, let dependencies recover.
- Decide when a circuit breaker is and is not the right tool.

### The electrical analogy

A household circuit breaker trips when too much current flows, protecting the wiring from fire. It does not fix the fault; it **isolates** it, and you reset it once the fault is gone. Michael Nygard popularized the software version in *Release It!* (2007): a wrapper around a remote call that trips when the call keeps failing.

### The problem

Order Service calls Payment Service. Payment's database has failed, and every charge takes the full 3-second timeout before failing.

```mermaid
sequenceDiagram
    participant O as Order Service
    participant P as Payment Service (broken)
    loop 50 checkouts per second
        O->>P: POST /payments
        Note over O,P: waits 3 s (timeout)
        P--xO: timeout
    end
    Note over O: 150 threads permanently waiting<br/>Payment still receives full load<br/>every customer waits 3 s for an error
```

A circuit breaker notices that, say, 50% of the last 50 calls failed, and **opens**:

```mermaid
sequenceDiagram
    participant O as Order Service
    participant CB as Circuit breaker (paymentService)
    participant P as Payment Service
    O->>CB: charge
    CB-->>O: CallNotPermittedException in ~0.01 ms
    Note over O: fallback: "Payment unavailable,<br/>you have not been charged" (503)
    Note over CB: after 30 s: half-open
    O->>CB: charge (trial)
    CB->>P: POST /payments
    P-->>CB: 201
    Note over CB: trial calls succeed: closed
```

### Three benefits

| Benefit | Effect in ShopSphere |
| --- | --- |
| **Fail fast** | Customers get an answer in milliseconds instead of 3 seconds |
| **Free resources** | Order's threads and connections serve other requests instead of waiting |
| **Let the dependency recover** | Payment receives almost no traffic while open, instead of being hammered during recovery |

### When to use one

| Use a circuit breaker | Do not rely on one |
| --- | --- |
| Calls to other services and external APIs | Purely local, in-memory operations |
| Dependencies that can be slow or down for seconds to minutes | Very low-traffic calls where windows never fill (consider timeouts and retries alone, or time-based windows) |
| Where a fast fallback or fast error is better than waiting | As a substitute for timeouts: the breaker needs timeouts to detect slowness |
| Expensive calls you want to stop during outages | To hide business errors |

### Common mistakes

- Expecting a breaker to fix the dependency. It protects the caller and gives the dependency room.
- Breakers without timeouts, so slow calls are never recorded as failures.
- One breaker shared by unrelated dependencies.

### Exercises

1. Run the "broken Payment" scenario with and without a breaker; compare Order's thread count and p95 latency.
2. List three ShopSphere calls where a breaker adds little, and explain why.

### Key takeaways

- A circuit breaker isolates a failing dependency: fail fast, free resources, allow recovery.
- It complements timeouts and retries; it does not replace them.

---

## 2.2 Circuit Breaker States (Closed, Open, Half-Open)

**Learning objectives**

- Describe each state and the transitions between them.
- Know Resilience4j's additional states: disabled, metrics-only and forced-open.
- Predict how calls are handled in every state.

### The three main states

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN: failure rate ≥ threshold<br/>or slow-call rate ≥ threshold<br/>(after minimum number of calls)
    OPEN --> HALF_OPEN: wait duration in open state elapsed
    HALF_OPEN --> CLOSED: trial calls below thresholds
    HALF_OPEN --> OPEN: trial calls at or above thresholds<br/>(or max wait in half-open elapsed)
    note right of CLOSED
        All calls pass through.
        Outcomes recorded in the sliding window.
    end note
    note right of OPEN
        All calls rejected immediately
        with CallNotPermittedException.
    end note
    note right of HALF_OPEN
        A limited number of trial calls pass.
        Others are rejected.
    end note
```

| State | Calls | Recording | Leaves when |
| --- | --- | --- | --- |
| **CLOSED** | Allowed | Every outcome goes into the sliding window | Failure or slow-call rate reaches its threshold, once `minimum-number-of-calls` have been recorded |
| **OPEN** | Rejected with `CallNotPermittedException` | Rejections counted as "not permitted" | `wait-duration-in-open-state` elapses |
| **HALF_OPEN** | Up to `permitted-number-of-calls-in-half-open-state` allowed; the rest rejected | Trial outcomes recorded separately | All trial calls complete: their failure rate decides CLOSED or OPEN |

### The transition from OPEN to HALF_OPEN

| `automatic-transition-from-open-to-half-open-enabled` | Behavior |
| --- | --- |
| `false` (default) | The breaker moves to half-open lazily, when the first call arrives after the wait duration |
| `true` | A scheduler moves it to half-open as soon as the wait elapses, so metrics and health show the change even with no traffic |

Turn it on: dashboards and health indicators then reflect reality, and low-traffic dependencies are not stuck in OPEN until someone calls them.

### Special states

Resilience4j adds three states for operations and testing:

| State | Behavior | Use |
| --- | --- | --- |
| **DISABLED** | Always allows calls; records no metrics; never changes state | Turn a breaker off without redeploying |
| **METRICS_ONLY** | Always allows calls; records metrics and events; never opens | Roll out a new breaker and observe what it *would* do |
| **FORCED_OPEN** | Always rejects calls; never changes state | Take a dependency out of use deliberately (maintenance, a known-bad provider) |

These states are entered only through explicit calls, and left the same way:

```java
CircuitBreaker payFast = registry.circuitBreaker("payFast");
payFast.transitionToForcedOpenState();     // stop calling PayFast now
payFast.transitionToMetricsOnlyState();    // observe only
payFast.transitionToDisabledState();
payFast.transitionToClosedState();         // back to normal operation
payFast.reset();                           // closed, with all metrics cleared
```

Expose these through a protected admin endpoint (section 2.10) so operators can force a breaker open during an incident.

### Common mistakes

- Leaving automatic transition off, so a quiet dependency looks "open" for hours.
- Forgetting a breaker in FORCED_OPEN or DISABLED after maintenance; alert on these states.
- Assuming half-open lets traffic gradually ramp up. It allows a fixed number of trial calls, then decides.

### Exercises

1. Drive a breaker through every state with a stub dependency and log each transition.
2. Put the `payFast` breaker in METRICS_ONLY for a day of synthetic traffic and decide whether its thresholds are right.

### Key takeaways

- CLOSED records, OPEN rejects, HALF_OPEN probes with a fixed number of calls.
- Enable automatic transition so state reflects time, not traffic.
- DISABLED, METRICS_ONLY and FORCED_OPEN are operational tools for rollout and incidents.

---

## 2.3 Circuit Breaker Architecture

**Learning objectives**

- Describe Resilience4j's circuit breaker components.
- Trace a call through permission check, execution, recording and evaluation.
- Decide how many breakers to create and where.

### Components

```mermaid
flowchart TB
    subgraph app["Order Service"]
        A["@CircuitBreaker aspect<br/>or Decorators"] --> CB
        REG["CircuitBreakerRegistry<br/>(configs + instances)"] --> CB
        subgraph CB["CircuitBreaker 'paymentService'"]
            SM["State machine<br/>CLOSED / OPEN / HALF_OPEN"]
            MET["Metrics<br/>sliding window"]
            EP["EventPublisher"]
        end
        EP --> MIC["Micrometer metrics"]
        EP --> ACT["Actuator endpoints,<br/>health indicator"]
        EP --> LOG["Your event consumers<br/>(logs, alerts)"]
    end
    CB --> HTTP["HTTP client → Payment Service"]
```

| Component | Responsibility |
| --- | --- |
| `CircuitBreakerConfig` | Immutable settings: thresholds, window, durations, recorded exceptions |
| `CircuitBreakerRegistry` | Creates and caches named instances; holds shared configs |
| `CircuitBreaker` | The named instance: state machine, metrics, event publisher |
| Sliding window metrics | Count- or time-based aggregation of recent outcomes (section 2.9) |
| `EventPublisher` | Emits events for every outcome and transition (section 2.12) |

### The life of one call

```mermaid
flowchart TD
    S[call arrives] --> P{tryAcquirePermission}
    P -->|"OPEN, or HALF_OPEN<br/>with no trial slot left"| R[throw CallNotPermittedException<br/>publish CallNotPermitted event]
    P -->|permitted| E[execute the call, measure duration]
    E --> O{outcome}
    O -->|success| SU{duration > slow threshold?}
    SU -->|yes| SS[record slow success]
    SU -->|no| SN[record success]
    O -->|exception| X{ignored exception?}
    X -->|yes| IG[release permission,<br/>record nothing]
    X -->|"recorded (or not in record list)"| RE{recorded exception?}
    RE -->|yes| FE[record failure<br/>slow failure if over threshold]
    RE -->|no| SN
    SS --> EV[evaluate thresholds]
    SN --> EV
    FE --> EV
    EV -->|exceeded| OP[transition to OPEN]
    EV -->|not exceeded| D[done]
```

Two details matter in practice:

- **Ignored exceptions are not counted at all**, neither as success nor failure.
- **If you list `record-exceptions`, any exception not in the list counts as a success** (unless ignored). Listing only `IOException` means a `NullPointerException` from a bug counts as success. Choose deliberately.

Permission checks are lock-free and take nanoseconds; a breaker adds negligible overhead to healthy calls.

### How many breakers

| Granularity | Example | Verdict |
| --- | --- | --- |
| One per service for all dependencies | `orderService` | Wrong: a Payment outage blocks User calls |
| **One per downstream dependency** | `paymentService`, `userService` | **Default choice** |
| One per dependency endpoint | `paymentService-charge`, `paymentService-refund` | When endpoints fail independently (different databases, different providers) |
| One per instance of a dependency | | Usually wrong; load balancer health handles instances |

Feign's default creates one breaker per client method (section 2.13). Decide whether that is what you want.

### Common mistakes

- `record-exceptions` listing too few types, so real failures count as successes.
- One breaker per method by accident, each with too little traffic to ever fill its window.
- Sharing a breaker across tenants or providers that fail independently.

### Exercises

1. Configure `record-exceptions: [java.io.IOException]` only, throw a `RuntimeException` from a stub, and observe the failure rate stay at 0%.
2. Draw the call flow for an ignored `InsufficientStockException`.

### Key takeaways

- A breaker is a named state machine with sliding-window metrics and an event publisher, held in a registry.
- Ignored exceptions are not recorded; unlisted exceptions count as successes when `record-exceptions` is set.
- Create one breaker per downstream dependency by default.

---

## 2.4 Introduction to Resilience4j

**Learning objectives**

- Explain why Resilience4j replaced Hystrix in the Spring ecosystem.
- Describe its design principles and integration points.

### From Hystrix to Resilience4j

Netflix Hystrix defined circuit breaking for a generation of Java services, with Spring Cloud Netflix integration. It isolated every call in a thread pool, which was heavy, and it entered maintenance mode around 2018. Spring Cloud removed it in favor of an abstraction, Spring Cloud CircuitBreaker, with Resilience4j as the main implementation.

| | Hystrix | Resilience4j |
| --- | --- | --- |
| Status | Maintenance only; do not use | Actively maintained |
| Execution model | Thread-pool isolation by default | Runs on the caller's thread; thread pools optional |
| Design | Command objects | Functional decorators |
| Patterns | Circuit breaker, bulkhead, fallback | Circuit breaker, retry, bulkhead, rate limiter, time limiter, cache |
| Reactive support | RxJava 1 | Reactor and RxJava 2/3 operators |
| Configuration | Archaius | Spring Boot properties, programmatic |
| Metrics | Hystrix dashboard | Micrometer (Prometheus, OTLP, ...) |

### Design principles

- **Lightweight.** Each module is a small jar with few dependencies.
- **Composable.** Use one pattern or stack several with `Decorators` or annotations.
- **Caller's thread by default.** No thread handoff unless you choose a thread-pool bulkhead or a time limiter on async calls.
- **Observable.** Every module publishes events and Micrometer metrics.

### Integration points

| Integration | What it gives |
| --- | --- |
| `resilience4j-spring-boot4` / `-spring-boot3` | Annotations, `resilience4j.*` properties, actuator endpoints, health indicators, metrics |
| `resilience4j-reactor` | Operators for `Mono` and `Flux`; annotation support for reactive return types |
| Spring Cloud CircuitBreaker | Vendor-neutral `CircuitBreakerFactory`, used by OpenFeign, Spring Cloud Gateway and HTTP service client groups |
| `resilience4j-micrometer` | Metric binders (pulled in by the Spring Boot module) |

### Key takeaways

- Resilience4j is the standard fault-tolerance library for Spring; Hystrix is obsolete.
- It is functional, lightweight, composable and observable.
- Spring Cloud CircuitBreaker uses it underneath for Feign, the gateway and HTTP service groups.

---

## 2.5 Resilience4j Dependencies and Configuration

**Learning objectives**

- Add the right dependencies for Boot 4, Boot 3 and Spring Cloud integrations.
- Understand how `configs`, `instances` and defaults combine.
- Enable actuator endpoints, health and metrics.

### Dependency matrix

| You want | Spring Boot 4 | Spring Boot 3 |
| --- | --- | --- |
| Annotations in service code | `io.github.resilience4j:resilience4j-spring-boot4` + `spring-boot-starter-aspectj` | `resilience4j-spring-boot3` + `spring-boot-starter-aop` |
| Reactive return types | + `resilience4j-reactor` | Same |
| Feign circuit breakers, blocking `CircuitBreakerFactory` | `spring-cloud-starter-circuitbreaker-resilience4j` | Same |
| Gateway, WebFlux `ReactiveCircuitBreakerFactory` | `spring-cloud-starter-circuitbreaker-reactor-resilience4j` | Same |
| Metrics and endpoints | `spring-boot-starter-actuator` (+ `micrometer-registry-prometheus`) | Same |

A service can use both the Resilience4j annotations and Spring Cloud CircuitBreaker (for Feign); they read the same `resilience4j.*` properties. Keep versions aligned through the Spring Cloud BOM.

```xml
<!-- order-service/pom.xml (Boot 4) -->
<dependencies>
  <dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot4</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aspectj</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-circuitbreaker-resilience4j</artifactId>   <!-- for Feign -->
  </dependency>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
  </dependency>
  <dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
  </dependency>
</dependencies>
```

### How configuration combines

```yaml
resilience4j:
  circuitbreaker:
    configs:
      default:                       # applies to every instance without its own base-config
        sliding-window-size: 50
        failure-rate-threshold: 50
      external-api:                  # a named shared config
        sliding-window-type: TIME_BASED
        sliding-window-size: 60
        wait-duration-in-open-state: 60s
    instances:
      paymentService:                # inherits "default", overrides one value
        slow-call-duration-threshold: 3s
      payFast:
        base-config: external-api    # inherits "external-api"
        minimum-number-of-calls: 10
```

Resolution order for an instance, lowest to highest priority:

1. Resilience4j built-in defaults (section 2.6).
2. `configs.default`.
3. `configs.<base-config>` if the instance names one.
4. The instance's own properties.
5. A `CircuitBreakerConfigCustomizer` bean for that instance name.

An instance used in code but absent from YAML gets `configs.default` (or built-in defaults). That is why a misspelled name silently runs with default settings.

### Customizers for what YAML cannot express

```java
@Configuration
public class CircuitBreakerCustomizers {

    @Bean
    CircuitBreakerConfigCustomizer paymentResultRecording() {
        return CircuitBreakerConfigCustomizer.of("paymentService", builder -> builder
                .recordResult(result -> result instanceof ResponseEntity<?> r
                        && r.getStatusCode().is5xxServerError()));
    }
}
```

### Actuator, health and metrics

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus,circuitbreakers,circuitbreakerevents
  health:
    circuitbreakers:
      enabled: true
  endpoint:
    health:
      show-details: when-authorized

resilience4j:
  circuitbreaker:
    configs:
      default:
        register-health-indicator: true
```

Micrometer metrics are registered automatically when Actuator and the Resilience4j Spring Boot module are present (section 2.12).

### Common mistakes

- The servlet circuit-breaker starter in a reactive gateway, or the reverse.
- Mismatched Resilience4j versions between the annotation module and Spring Cloud.
- Relying on built-in defaults, which are tuned for no particular system (100-call windows, 60-second open state).

### Exercises

1. Add the dependencies to Order Service and list the beans of type `CircuitBreakerRegistry` and `CircuitBreakerFactory` in the context.
2. Create the `external-api` config and two instances using it; verify effective values at `/actuator/circuitbreakers`.

### Key takeaways

- Annotations: `resilience4j-spring-boot4` plus AspectJ. Feign and gateway: Spring Cloud CircuitBreaker starters.
- Instances inherit from `configs.default` or a named `base-config`, then override.
- Customizer beans handle settings YAML cannot express, such as result predicates.

---

## 2.6 Circuit Breaker Configuration

**Learning objectives**

- Know every circuit breaker property, its default and its effect.
- Configure ShopSphere's breakers per dependency.
- Apply breakers with annotations and programmatically.

### All properties

| Property | Default | Meaning |
| --- | --- | --- |
| `failure-rate-threshold` | 50 | Percentage of recorded failures that opens the breaker |
| `slow-call-rate-threshold` | 100 | Percentage of slow calls that opens the breaker |
| `slow-call-duration-threshold` | 60 s | Calls longer than this count as slow |
| `sliding-window-type` | `COUNT_BASED` | `COUNT_BASED` (last N calls) or `TIME_BASED` (last N seconds) |
| `sliding-window-size` | 100 | N calls, or N seconds |
| `minimum-number-of-calls` | 100 | Calls needed before rates are evaluated |
| `wait-duration-in-open-state` | 60 s | Time in OPEN before moving to HALF_OPEN |
| `automatic-transition-from-open-to-half-open-enabled` | false | Transition on a timer rather than on the next call |
| `permitted-number-of-calls-in-half-open-state` | 10 | Trial calls in HALF_OPEN |
| `max-wait-duration-in-half-open-state` | 0 | Maximum time in HALF_OPEN before reopening; 0 waits for all trial calls |
| `record-exceptions` | empty (all exceptions recorded) | Exceptions counted as failures |
| `ignore-exceptions` | empty | Exceptions not recorded at all |
| `register-health-indicator` | false | Expose this breaker in `/actuator/health` |
| `event-consumer-buffer-size` | 100 | Events kept for `/actuator/circuitbreakerevents` |

The defaults are conservative: with 100-call windows and 100-call minimums, a low-traffic dependency may never open, and a 100% slow-call threshold with a 60-second slow threshold effectively disables slow-call detection. Always tune.

### ShopSphere breakers

| Instance | Window | Min calls | Failure % | Slow threshold | Slow % | Open for | Half-open trials |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `userService` | 50 calls | 20 | 50 | 1 s | 80 | 20 s | 5 |
| `productService` | 100 calls | 30 | 50 | 800 ms | 80 | 15 s | 10 |
| `inventoryService` | 50 calls | 20 | 50 | 1.5 s | 80 | 20 s | 5 |
| `paymentService` | 50 calls | 20 | 40 | 3 s | 60 | 30 s | 5 |
| `notificationService` | 30 calls | 10 | 50 | 1 s | 80 | 30 s | 3 |
| `payFast` (in Payment Service) | 60 s, time-based | 10 | 30 | 4 s | 50 | 60 s | 3 |

Payment opens at a lower failure rate because failed charges cost more, and stays open longer because payment providers tend to recover slowly.

### Annotation usage

```java
@CircuitBreaker(name = "inventoryService", fallbackMethod = "inventoryUnavailable")
public ReservationDto reserve(ReserveStockRequest request) {
    return inventoryHttp.reserve(request);
}
```

The annotation can also go on the class, applying the same breaker to every public method:

```java
@Component
@CircuitBreaker(name = "userService")
public class UserClient { ... }
```

### Programmatic configuration

Useful in tests, libraries and for breakers created dynamically:

```java
CircuitBreakerConfig config = CircuitBreakerConfig.custom()
        .slidingWindowType(SlidingWindowType.TIME_BASED)
        .slidingWindowSize(60)
        .minimumNumberOfCalls(10)
        .failureRateThreshold(30)
        .slowCallDurationThreshold(Duration.ofSeconds(4))
        .slowCallRateThreshold(50)
        .waitDurationInOpenState(Duration.ofSeconds(60))
        .automaticTransitionFromOpenToHalfOpenEnabled(true)
        .permittedNumberOfCallsInHalfOpenState(3)
        .recordExceptions(IOException.class, TimeoutException.class, HttpServerErrorException.class)
        .ignoreExceptions(BusinessException.class, HttpClientErrorException.TooManyRequests.class)
        .build();

CircuitBreaker payFast = registry.circuitBreaker("payFast", config);
```

### Common mistakes

- Using built-in defaults in production.
- The same thresholds for a critical payment dependency and an optional recommendation service.
- Class-level annotations that accidentally cover methods with different failure characteristics.

### Exercises

1. Configure the six breakers from the table and confirm each value at `/actuator/circuitbreakers`.
2. Justify each row of the table in one sentence, or change it.

### Key takeaways

- Every property has a default; the defaults are not tuned for any real system.
- Tune per dependency by criticality, traffic and latency profile.
- Use annotations in service code and the programmatic API for dynamic cases and tests.

---

## 2.7 Failure Rate Threshold

**Learning objectives**

- Compute the failure rate exactly as Resilience4j does.
- Decide precisely what counts as a failure, including HTTP responses that do not throw.
- Choose a threshold for a dependency.

### The calculation

```text
failure rate = failed calls / (successful calls + failed calls) × 100
```

Computed over the calls currently in the sliding window, and only once at least `minimum-number-of-calls` are recorded. Ignored calls are in neither count; rejected (not permitted) calls are not counted either.

**Worked example.** `sliding-window-size: 50`, `minimum-number-of-calls: 20`, `failure-rate-threshold: 50`.

| Calls so far | Failures | Rate | State |
| --- | --- | --- | --- |
| 10 | 10 | not evaluated (below 20) | CLOSED |
| 20 | 9 | 45% | CLOSED |
| 21 | 11 | 52% | **OPEN** |

Note that 10 straight failures at startup do not open the breaker: the minimum protects against judging on too few calls, at the cost of reacting slower at low traffic.

### Deciding what counts as a failure

```yaml
resilience4j:
  circuitbreaker:
    configs:
      default:
        record-exceptions:
          - java.io.IOException                                       # connect errors, resets
          - java.util.concurrent.TimeoutException
          - org.springframework.web.client.ResourceAccessException     # RestClient/RestTemplate I/O
          - org.springframework.web.client.HttpServerErrorException    # 5xx
          - org.springframework.web.reactive.function.client.WebClientRequestException
          - feign.RetryableException
        ignore-exceptions:
          - com.shopsphere.common.error.BusinessException              # 404, 409, declined...
          - org.springframework.web.client.HttpClientErrorException    # other 4xx: the caller's fault
```

List only classes that are on the service's classpath: an unknown class name in these lists fails at startup. Order Service uses RestClient, Feign and WebClient, so all of the above exist there.

| Response or exception | Count as | Why |
| --- | --- | --- |
| Connection refused, reset, timeout | Failure | The dependency is unhealthy or unreachable |
| 500, 502, 503, 504 | Failure | Server-side problem |
| 400, 404, 409, 422 | Ignored | The dependency answered correctly |
| 401, 403 | Ignored, but alert | Usually your credentials or configuration, not their outage |
| 429 | Ignored | Healthy provider; you are over quota (section 1.10) |
| Successful response that took 5 s | Slow call (section 2.8) | |

**Result-based failures.** Some clients return a response object instead of throwing on 5xx (for example `RestClient...toEntity()` with a status handler that does not throw, or `exchange()`). Record those results as failures:

```java
@Bean
CircuitBreakerConfigCustomizer recordServerErrorResponses() {
    return CircuitBreakerConfigCustomizer.of("productService", builder -> builder
            .recordResult(result -> result instanceof ResponseEntity<?> r && r.getStatusCode().is5xxServerError()));
}
```

**Predicates for complex rules.**

```java
builder.recordException(ex ->
        ex instanceof IOException
        || (ex instanceof HttpServerErrorException s && s.getStatusCode().value() != 501));   // 501 is a permanent "not implemented"
```

### Choosing the threshold

| Dependency profile | Threshold | Reasoning |
| --- | --- | --- |
| Critical and expensive to fail (payments) | 30 to 40% | Open early to protect customers and costs |
| Typical internal service | 50% | Balanced default |
| Noisy dependency with a good fallback (recommendations) | 50 to 70% | Fallback is cheap; avoid flapping |
| Very reliable, low baseline errors | Lower, such as 20% | A small rise is already abnormal |

Look at the dependency's normal error rate first. If it is 2% on a good day, a 10% threshold detects real trouble without false trips.

### Common mistakes

- Counting 4xx as failures: a burst of bad requests opens the circuit for everyone.
- Forgetting that unlisted exceptions count as successes when `record-exceptions` is set.
- Very low thresholds on dependencies with bursty error baselines, causing flapping.

### Exercises

1. Reproduce the worked example with a stub that fails on demand.
2. Return 409 from Inventory 100 times in a row and confirm the breaker stays closed.
3. Use `recordResult` so a `ResponseEntity` with 503 counts as a failure.

### Key takeaways

- Failure rate is failures over recorded calls in the window, evaluated after the minimum is reached.
- Record server-side and network failures; ignore business and client errors.
- Set the threshold from the dependency's normal error rate and criticality.

---

## 2.8 Slow Call Rate Threshold

**Learning objectives**

- Explain why slow calls matter as much as failures.
- Configure slow-call detection and align it with timeouts.

### Slow is the new down

A dependency answering every call successfully in 2.5 seconds, with a 3-second timeout, never fails. Without slow-call detection, the breaker stays closed while Order Service's threads are tied up. That is the brownout that started the Black Friday story.

```text
slow-call rate = calls slower than slow-call-duration-threshold / recorded calls × 100
```

The breaker opens when this rate reaches `slow-call-rate-threshold`, independently of the failure rate. A call that is both slow and failed counts in both.

### Configuration

```yaml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        slow-call-duration-threshold: 2s     # healthy p99 is ~900 ms
        slow-call-rate-threshold: 60         # open if 60% of calls are slow
```

### Aligning with timeouts

```mermaid
flowchart LR
    A["0"] --> B["healthy p99<br/>900 ms"]
    B --> C["slow-call threshold<br/>2 s"]
    C --> D["read timeout<br/>3 s"]
    D --> E["caller's deadline<br/>10 s"]
```

| Relationship | Why |
| --- | --- |
| Slow threshold > healthy p99 | Normal variance must not count as slow |
| Slow threshold < timeout | Otherwise slow calls time out first and only ever count as failures, which is fine but loses the early signal |
| Timeout < caller's deadline | Section 1.5 |

Slow-call detection lets the breaker react to **degradation** before calls start timing out.

### Common mistakes

- Leaving the default `slow-call-rate-threshold: 100` and 60-second threshold, which disables detection.
- A slow threshold below the healthy p99, opening the breaker under normal load.
- Ignoring slow-call metrics in dashboards.

### Exercises

1. Add a random 1.5 to 2.5-second delay to Payment and watch `resilience4j_circuitbreaker_slow_call_rate` until the breaker opens.
2. Set the slow threshold above the timeout and observe that only failures are recorded.

### Key takeaways

- Slow-call detection opens the breaker on degradation, not only on errors.
- Place the slow threshold between the healthy p99 and the timeout.

---

## 2.9 Sliding Window Configuration

**Learning objectives**

- Explain how count-based and time-based windows aggregate outcomes.
- Choose window type, size and minimum calls for different traffic levels.

### Count-based window

The last **N calls** are kept in a circular array. Each new outcome replaces the oldest. Totals are updated incrementally, so evaluation is constant-time.

```mermaid
flowchart LR
    subgraph ring["COUNT_BASED, size 10: last 10 calls"]
        c1[✓] --- c2[✓] --- c3[✗] --- c4[✓] --- c5[✗] --- c6[✓] --- c7[✗] --- c8[✗] --- c9[✗] --- c10[✓]
    end
    new["new call ✗"] -->|replaces oldest| c1
    ring --> rate["failure rate = 5/10 = 50%"]
```

### Time-based window

Outcomes from the last **N seconds** are aggregated into N buckets, one per epoch second. As time advances, the oldest bucket is evicted.

```mermaid
flowchart LR
    subgraph tw["TIME_BASED, size 5: last 5 seconds"]
        s1["t-4s<br/>12 ok, 1 fail"] --- s2["t-3s<br/>15 ok, 0 fail"] --- s3["t-2s<br/>9 ok, 6 fail"] --- s4["t-1s<br/>4 ok, 11 fail"] --- s5["now<br/>2 ok, 7 fail"]
    end
    tw --> rate2["failure rate = 25/67 = 37%"]
```

### Choosing

| | Count-based | Time-based |
| --- | --- | --- |
| Reacts to | The last N calls, however old | What happened recently |
| At high traffic | A small N covers a very short time; reacts fast, can be noisy | Stable |
| At low traffic | N calls may span hours, so old failures linger | Old data expires; the window may hold too few calls |
| Memory | N entries | N buckets |
| Use | Steady, moderate-to-high traffic | Variable or low traffic; external APIs |

### Sizing

| Traffic to the dependency | Suggested window | `minimum-number-of-calls` |
| --- | --- | --- |
| > 50 req/s | `COUNT_BASED`, 100 | 50 |
| 5 to 50 req/s | `COUNT_BASED`, 50 | 20 |
| 0.5 to 5 req/s | `TIME_BASED`, 60 s | 10 |
| < 0.5 req/s | `TIME_BASED`, 300 s, or rely on timeouts and retries | 5 |

`minimum-number-of-calls` is the trade-off between speed and confidence. With a minimum of 5, five bad calls in a quiet minute open the breaker; with 50, a low-traffic dependency may never open. In a time-based window, if fewer than the minimum calls fall inside the window, rates are not evaluated at all.

### Common mistakes

- Count-based windows on low-traffic dependencies, so a failure from an hour ago keeps the breaker near its threshold.
- Windows so small that two errors flip the breaker.
- Ignoring `minimum-number-of-calls` when reasoning about why a breaker did not open.

### Exercises

1. At 2 requests per second, compare how long it takes a count-based window of 100 and a time-based window of 60 s to open after a total outage.
2. Pick window settings for each ShopSphere dependency from measured request rates.

### Key takeaways

- Count-based windows remember the last N calls; time-based windows remember the last N seconds.
- Use count-based for steady traffic and time-based for low or variable traffic.
- `minimum-number-of-calls` controls how quickly and how confidently the breaker can open.

---

## 2.10 Automatic Circuit Reset

**Learning objectives**

- Configure how and when a breaker tries to recover.
- Use exponential open durations for dependencies that fail repeatedly.
- Reset and force breakers manually in a controlled way.

### The recovery cycle

```mermaid
sequenceDiagram
    participant CB as Breaker (paymentService)
    participant P as Payment Service
    Note over CB: OPEN at 20:14:00
    Note over CB: wait-duration-in-open-state: 30 s
    Note over CB: 20:14:30 → HALF_OPEN (automatic transition)
    CB->>P: trial call 1
    P-->>CB: 201
    CB->>P: trial calls 2 to 5
    P-->>CB: 4 × 201
    Note over CB: 0% failures in trials → CLOSED,<br/>sliding window cleared
```

| Property | Effect |
| --- | --- |
| `wait-duration-in-open-state` | How long to wait before probing |
| `automatic-transition-from-open-to-half-open-enabled` | Probe on a timer, not on the next call |
| `permitted-number-of-calls-in-half-open-state` | How many trial calls decide |
| `max-wait-duration-in-half-open-state` | Reopen if trials do not complete in time (0 = wait for all) |

Choose the wait from how the dependency recovers. A restarting internal service needs 10 to 30 seconds; a third-party incident often needs minutes. Too short a wait sends trial calls into a dependency that is still down; too long keeps you degraded after it recovered.

### Growing open durations

A dependency that recovers briefly and fails again causes flapping: open, half-open, closed, open again. Lengthen the open state each time it reopens:

```java
@Bean
CircuitBreakerConfigCustomizer payFastBackoffWhileOpen() {
    return CircuitBreakerConfigCustomizer.of("payFast", builder -> builder
            .waitIntervalFunctionInOpenState(
                    IntervalFunction.ofExponentialBackoff(Duration.ofSeconds(30), 2.0, Duration.ofMinutes(5))));
}
```

The first open lasts 30 s, the next 60 s, then 120 s, capped at 5 minutes. Recent versions also expose this through YAML properties on the breaker; the customizer works everywhere.

### Manual control, safely

Operators sometimes need to force a breaker open (a provider announced maintenance) or reset it after a fix. Expose a narrow, authenticated admin endpoint rather than letting people edit state ad hoc:

```java
package com.shopsphere.payment.admin;

@RestController
@RequestMapping("/admin/circuit-breakers")
@PreAuthorize("hasRole('OPS')")
public class CircuitBreakerAdminController {

    private static final Logger audit = LoggerFactory.getLogger("AUDIT");
    private final CircuitBreakerRegistry registry;

    public CircuitBreakerAdminController(CircuitBreakerRegistry registry) { this.registry = registry; }

    @PostMapping("/{name}/{action}")
    public Map<String, String> change(@PathVariable String name, @PathVariable String action, Principal who) {
        CircuitBreaker cb = registry.find(name)
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND));
        switch (action) {
            case "force-open" -> cb.transitionToForcedOpenState();
            case "close"      -> cb.transitionToClosedState();
            case "reset"      -> cb.reset();
            case "metrics-only" -> cb.transitionToMetricsOnlyState();
            default -> throw new ResponseStatusException(HttpStatus.BAD_REQUEST);
        }
        audit.info("Breaker {} -> {} by {}", name, action, who.getName());
        return Map.of("name", name, "state", cb.getState().name());
    }
}
```

The state lives in each instance's memory. With three Payment instances, call all three, or broadcast the change through Spring Cloud Bus. Alert on any breaker in `FORCED_OPEN` or `DISABLED` for longer than expected.

### Common mistakes

- Very short open durations, hammering a recovering dependency with trial calls.
- Flapping breakers with no backoff on the open duration.
- Manually forcing state on one instance and forgetting the others.

### Exercises

1. Make Payment fail for 45 seconds, then recover. Plot breaker state with 10 s and 30 s open durations.
2. Add exponential open durations for `payFast` and simulate a provider that recovers for 5 seconds every minute.
3. Implement the admin endpoint and audit log, and test it with an OPS user.

### Key takeaways

- The breaker waits, probes with a fixed number of trial calls, then closes or reopens.
- Choose the wait from how the dependency recovers; grow it for repeat offenders.
- Manual state changes are per instance; make them authenticated, audited and alerted.

---

## 2.11 Fallback Methods

**Learning objectives**

- Write fallback methods for every rejection and failure type.
- Use fallbacks with reactive and asynchronous return types.
- Avoid the common fallback traps specific to circuit breakers.

Section 1.11 covered fallback design. This section covers the mechanics with circuit breakers.

### One fallback per meaning

Different exceptions mean different things, so give them different fallbacks:

```java
@CircuitBreaker(name = "inventoryService", fallbackMethod = "reserveFallback")
public ReservationDto reserve(ReserveStockRequest request) {
    return inventory.reserve(request);
}

// Breaker open: Inventory was not called. Fail fast and clearly.
private ReservationDto reserveFallback(ReserveStockRequest request, CallNotPermittedException ex) {
    throw new InventoryUnavailableException("Inventory temporarily unavailable", ex);
}

// Business answer that passed through (ignored by the breaker, but fallbacks still see it): rethrow.
private ReservationDto reserveFallback(ReserveStockRequest request, InsufficientStockException ex) {
    throw ex;
}

// Anything else: the call may or may not have reached Inventory.
private ReservationDto reserveFallback(ReserveStockRequest request, Exception ex) {
    throw new InventoryOutcomeUnknownException(request.orderId(), ex);
}
```

Important: **ignored exceptions are not recorded by the breaker, but the fallback method is still invoked for them**, because the fallback catches whatever the protected method throws. Always rethrow business exceptions from a generic fallback, or provide a specific one as above.

### Resolution rules

- The fallback must be in the same class, with the same return type and parameters, plus one exception parameter last.
- With several candidates, Resilience4j picks the one whose exception type is the closest match.
- A fallback name that matches no signature fails at call time with an error about no matching fallback method; test every fallback path.

### Reactive and async

For `Mono`, `Flux` and `CompletableFuture`, the fallback returns the same type:

```java
@CircuitBreaker(name = "notificationService", fallbackMethod = "queueForLater")
public Mono<Void> send(NotificationRequest request) {
    return notificationWebClient.post().uri("/api/v1/notifications")
            .bodyValue(request).retrieve().toBodilessEntity().then();
}

private Mono<Void> queueForLater(NotificationRequest request, Throwable ex) {
    return Mono.fromRunnable(() -> outbox.save(OutboxMessage.notification(request)))
            .subscribeOn(Schedulers.boundedElastic())          // blocking JDBC off the event loop
            .then();
}
```

### Fallbacks and stacked annotations

When `@Retry` wraps `@CircuitBreaker` (the default order), put the fallback on the **circuit breaker** and let Retry see only the outcome after it:

```java
@Retry(name = "inventoryService")                         // no fallback here
@CircuitBreaker(name = "inventoryService", fallbackMethod = "reserveFallback")
public ReservationDto reserve(ReserveStockRequest request) { ... }
```

But note: if the breaker's fallback **returns a value**, Retry sees success and never retries. If it **throws** a translated exception, configure Retry to ignore the non-retryable ones (`InventoryUnavailableException` when the breaker is open) and to retry only genuinely transient ones. A common, simpler arrangement: put the fallback on `@Retry` (outermost), so retries happen first and the fallback runs only when everything is exhausted, and add `CallNotPermittedException` to Retry's `ignore-exceptions`.

| Fallback placed on | Retries happen? | Fallback runs when |
| --- | --- | --- |
| `@CircuitBreaker` (returns value) | No | First failure |
| `@CircuitBreaker` (throws translated exception) | Depends on Retry's exception lists | Each failed attempt |
| `@Retry` (outermost) | Yes | All attempts exhausted, or a non-retried exception |

### Common mistakes

- Generic fallbacks swallowing business exceptions.
- Fallbacks that return values on a method also annotated with `@Retry`, silently disabling retries.
- Blocking code in reactive fallbacks.
- Untested fallback signatures.

### Exercises

1. Implement the three inventory fallbacks and trigger each path with a stub.
2. Move the fallback from `@CircuitBreaker` to `@Retry` and compare attempt counts in `resilience4j_retry_calls_total`.
3. Implement the reactive notification fallback and confirm it writes to the outbox when Notification is down.

### Key takeaways

- Give each exception type a fallback that matches its meaning.
- Fallbacks run for ignored exceptions too; rethrow business errors.
- Decide deliberately which annotation holds the fallback when stacking.

---

## 2.12 Circuit Breaker Events and Monitoring

**Learning objectives**

- Consume circuit breaker events for logging and alerting.
- Use the actuator endpoints and health indicators.
- Chart breaker metrics in Grafana and alert on them.

### Events

| Event | Published when |
| --- | --- |
| `CircuitBreakerOnSuccessEvent` | A recorded call succeeded |
| `CircuitBreakerOnErrorEvent` | A recorded call failed |
| `CircuitBreakerOnIgnoredErrorEvent` | A call threw an ignored exception |
| `CircuitBreakerOnCallNotPermittedEvent` | A call was rejected |
| `CircuitBreakerOnStateTransitionEvent` | The state changed |
| `CircuitBreakerOnResetEvent` | The breaker was reset |
| `CircuitBreakerOnFailureRateExceededEvent` | The failure rate crossed the threshold |
| `CircuitBreakerOnSlowCallRateExceededEvent` | The slow-call rate crossed the threshold |

Log every state transition. It is the single most useful line during an incident:

```java
package com.shopsphere.common.resilience;

@Configuration
public class CircuitBreakerEventLogging {

    private static final Logger log = LoggerFactory.getLogger("RESILIENCE");

    @Bean
    RegistryEventConsumer<CircuitBreaker> circuitBreakerEventConsumer() {
        return new RegistryEventConsumer<>() {
            @Override
            public void onEntryAddedEvent(EntryAddedEvent<CircuitBreaker> added) {
                CircuitBreaker cb = added.getAddedEntry();
                cb.getEventPublisher()
                  .onStateTransition(e -> log.atWarn()
                          .setMessage("circuit breaker state change")
                          .addKeyValue("breaker", e.getCircuitBreakerName())
                          .addKeyValue("from", e.getStateTransition().getFromState())
                          .addKeyValue("to", e.getStateTransition().getToState())
                          .addKeyValue("failureRate", cb.getMetrics().getFailureRate())
                          .addKeyValue("slowCallRate", cb.getMetrics().getSlowCallRate())
                          .log())
                  .onCallNotPermitted(e -> log.debug("Call rejected by {}", e.getCircuitBreakerName()));
            }
            @Override public void onEntryRemovedEvent(EntryRemovedEvent<CircuitBreaker> removed) { }
            @Override public void onEntryReplacedEvent(EntryReplacedEvent<CircuitBreaker> replaced) { }
        };
    }
}
```

The Resilience4j Spring Boot module registers `RegistryEventConsumer` beans automatically, so every breaker, including ones created later, gets the listeners. Do not log every rejected call at `WARN`; at 50 requests per second that is 3 000 lines a minute.

### Actuator endpoints

| Endpoint | Shows |
| --- | --- |
| `GET /actuator/circuitbreakers` | Every breaker with state, failure rate, slow-call rate, buffered and failed call counts |
| `GET /actuator/circuitbreakerevents` | Recent events (buffer of `event-consumer-buffer-size`) |
| `GET /actuator/circuitbreakerevents/{name}` | Recent events for one breaker |
| `GET /actuator/health` | Breaker states, with `register-health-indicator: true` |

**Health and readiness.** By default in Resilience4j 2.x, an open breaker is reported in health details without turning the application's overall status `DOWN` (`allow-health-indicator-to-fail: false`). Keep it that way, and keep breaker health out of the readiness group. An open breaker to Payment means Payment is unhealthy, not Order Service; if Order became unready, the load balancer would remove every Order instance and turn a payment problem into a total outage (section 4.9).

### Metrics

| Prometheus metric | Tags | Meaning |
| --- | --- | --- |
| `resilience4j_circuitbreaker_state` | `name`, `state` | 1 for the current state, 0 for others |
| `resilience4j_circuitbreaker_calls_seconds_count` / `_sum` | `name`, `kind` (`successful`, `failed`, `ignored`) | Recorded call counts and durations |
| `resilience4j_circuitbreaker_not_permitted_calls_total` | `name` | Calls rejected |
| `resilience4j_circuitbreaker_failure_rate` | `name` | Current failure rate (-1 until evaluated) |
| `resilience4j_circuitbreaker_slow_call_rate` | `name` | Current slow-call rate |
| `resilience4j_circuitbreaker_buffered_calls` | `name`, `kind` | Calls in the sliding window |

### Grafana panels

| Panel | Query |
| --- | --- |
| Breaker state timeline | `max by (name, state) (resilience4j_circuitbreaker_state{application="order-service"})` as a state timeline |
| Failure rate per breaker | `max by (name) (resilience4j_circuitbreaker_failure_rate{application="order-service"})` (hide -1) |
| Rejected calls per second | `sum by (name) (rate(resilience4j_circuitbreaker_not_permitted_calls_total[5m]))` |
| Failed calls per second | `sum by (name) (rate(resilience4j_circuitbreaker_calls_seconds_count{kind="failed"}[5m]))` |
| Instances with breaker open | `count by (name) (resilience4j_circuitbreaker_state{state="open"} == 1)` |

Use `max` across instances for rates: if one Order instance sees 80% failures and two see 0%, an average hides the problem.

### Alerts

```yaml
groups:
  - name: circuit-breakers
    rules:
      - alert: CircuitBreakerOpen
        expr: max by (application, name) (resilience4j_circuitbreaker_state{state="open"}) == 1
        for: 2m
        labels: { severity: warning }
        annotations:
          summary: "{{ $labels.application }}: breaker {{ $labels.name }} open for 2 minutes"
          runbook_url: https://wiki.example.com/runbooks/circuit-breaker-open

      - alert: PaymentCircuitOpen
        expr: max by (application) (resilience4j_circuitbreaker_state{name="paymentService",state="open"}) == 1
        for: 1m
        labels: { severity: critical }
        annotations:
          summary: "Checkout cannot take payments: paymentService breaker open"

      - alert: CircuitBreakerFlapping
        expr: changes(resilience4j_circuitbreaker_state{state="open"}[15m]) > 6
        labels: { severity: warning }
        annotations:
          summary: "Breaker {{ $labels.name }} on {{ $labels.instance }} is flapping"

      - alert: CircuitBreakerForcedOrDisabled
        expr: max by (application, name) (resilience4j_circuitbreaker_state{state=~"forced_open|disabled"}) == 1
        for: 30m
        labels: { severity: warning }
        annotations:
          summary: "Breaker {{ $labels.name }} manually forced or disabled for 30 minutes"
```

The `state` label values are lowercase state names in the exported metric; confirm them in Prometheus before relying on the regex.

### Common mistakes

- Logging every rejected call at a high level.
- Breaker health in readiness, causing cascading unreadiness.
- Averaging failure rates across instances.
- No alert for breakers left forced open.

### Exercises

1. Add the event consumer and trigger a transition; find the log line in Loki.
2. Build the four Grafana panels and watch them while stopping and starting Payment.
3. Load the alert rules and trigger `PaymentCircuitOpen`.

### Key takeaways

- Log state transitions; count, but do not log, rejections.
- Use actuator endpoints for live inspection; keep breaker health out of readiness.
- Chart state, rates and rejections per breaker, and alert on open, flapping and forced states.

---

## 2.13 Circuit Breaker with Feign Client

**Learning objectives**

- Enable Spring Cloud CircuitBreaker for OpenFeign clients.
- Understand breaker naming and configure it per client or method.
- Write fallbacks and fallback factories.
- Avoid the time-limiter trap.

### Enabling it

```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-circuitbreaker-resilience4j</artifactId>
</dependency>
```

```yaml
spring:
  cloud:
    openfeign:
      circuitbreaker:
        enabled: true                   # default false: Feign clients are NOT protected until you set this
        alphanumeric-ids:
          enabled: true                 # default true: names usable as property keys
```

With this, every method of every Feign client is wrapped in a circuit breaker.

### Breaker names

By default, the name is built from the client interface and method signature: `InventoryClient#reserve(ReserveStockRequest)`. Property keys cannot contain `#`, `(` or `)`, so with alphanumeric IDs enabled, the name becomes `InventoryClientreserveReserveStockRequest`.

```yaml
resilience4j:
  circuitbreaker:
    instances:
      InventoryClientreserveReserveStockRequest:
        base-config: default
      InventoryClientreleaselong:
        base-config: default
```

One breaker per method is often too fine: each gets a fraction of the traffic, and a dead Inventory must fail separately on every method before all breakers open. Name breakers per client instead:

```java
@Bean
CircuitBreakerNameResolver feignBreakerPerClient() {
    return (feignClientName, target, method) -> feignClientName;    // "inventory-service"
}
```

```yaml
resilience4j:
  circuitbreaker:
    instances:
      inventory-service:
        base-config: default
```

### Fallback factory

`fallbackFactory` gives the fallback access to the cause, so it can distinguish an open circuit from a business error:

```java
package com.shopsphere.order.client.inventory;

@FeignClient(name = "inventory-service", fallbackFactory = InventoryClientFallbackFactory.class)
public interface InventoryClient {

    @PostMapping("/api/v1/inventory/reservations")
    ReservationDto reserve(@RequestBody ReserveStockRequest request);

    @DeleteMapping("/api/v1/inventory/reservations/{orderId}")
    void release(@PathVariable("orderId") long orderId);
}
```

```java
@Component
public class InventoryClientFallbackFactory implements FallbackFactory<InventoryClient> {

    @Override
    public InventoryClient create(Throwable cause) {
        return new InventoryClient() {
            @Override
            public ReservationDto reserve(ReserveStockRequest request) {
                if (cause instanceof BusinessException business) throw business;          // e.g. 409 decoded by ErrorDecoder
                if (cause instanceof CallNotPermittedException) {
                    throw new InventoryUnavailableException("Inventory circuit open", cause);
                }
                throw new InventoryOutcomeUnknownException(request.orderId(), cause);
            }

            @Override
            public void release(long orderId) {
                // Compensation must eventually happen: record it for the reconciliation job
                throw new CompensationPendingException("release stock for order " + orderId, cause);
            }
        };
    }
}
```

The fallback factory must be a Spring bean. Use `fallback = SomeClass.class` only when you do not need the cause; you usually do.

Make sure the client's `ErrorDecoder` (microservices guide, section 8.6) turns 409 into `InsufficientStockException`, and list `BusinessException` under the breaker's `ignore-exceptions`. Then a wave of out-of-stock answers does not open the breaker, and the fallback factory rethrows it unchanged.

### The time-limiter trap

Spring Cloud CircuitBreaker's Resilience4j implementation wraps calls in a **TimeLimiter whose default timeout is 1 second**, independent of Feign's `read-timeout`. With Feign configured for a 2-second read timeout, a 1.5-second call fails with a `TimeoutException` and counts as a breaker failure.

Fix it explicitly, using the breaker name:

```yaml
resilience4j:
  timelimiter:
    configs:
      default:
        timeout-duration: 3s             # longer than Feign's read timeout, so Feign's timeout decides
    instances:
      inventory-service:
        timeout-duration: 3s
```

Recent Spring Cloud versions also let you turn the time limiter off for blocking circuit breakers (`spring.cloud.circuitbreaker.resilience4j.disable-time-limiter=true`) and rely on the HTTP client's timeouts. Either way, decide; do not inherit the 1-second default.

### Retries with Feign

Feign's own `Retryer` is disabled by default in Spring Cloud OpenFeign (`Retryer.NEVER_RETRY`). Prefer Resilience4j retry in a wrapper, or a Spring `@Retryable` on the calling method, so retry and breaker ordering is explicit:

```java
@Component
public class InventoryGateway {
    private final InventoryClient client;
    public InventoryGateway(InventoryClient client) { this.client = client; }

    @Retry(name = "inventoryService")          // outside the Feign client's breaker
    public ReservationDto reserve(ReserveStockRequest request) {
        return client.reserve(request);
    }
}
```

### Common mistakes

- Forgetting `spring.cloud.openfeign.circuitbreaker.enabled=true`, so nothing is protected.
- Configuring `inventory-service` in YAML while the actual breaker names are per method.
- The 1-second time limiter failing healthy calls.
- Fallbacks that hide `InsufficientStockException`.

### Exercises

1. Enable Feign circuit breakers and list the breaker names at `/actuator/circuitbreakers`.
2. Add the per-client name resolver and confirm one breaker per client.
3. Add a 1.5-second delay to Inventory and observe failures with the default time limiter; then fix the configuration.

### Key takeaways

- Feign circuit breakers need the Spring Cloud CircuitBreaker starter and an explicit property.
- Default names are per method; resolve them per client for useful windows.
- Use fallback factories to see the cause, and configure the TimeLimiter deliberately.

---

## 2.14 Circuit Breaker with RestClient and WebClient

**Learning objectives**

- Protect RestClient calls with annotations or Spring Cloud's `CircuitBreakerFactory`.
- Protect WebClient calls with Resilience4j Reactor operators, annotations or `ReactiveCircuitBreakerFactory`.
- Know the options for HTTP interface clients.

### RestClient with annotations

The pattern used throughout Part 1: a client class whose public methods carry the annotations.

```java
@Component
public class ProductClient {

    private final RestClient rest;

    public ProductClient(@Qualifier("productRestClient") RestClient rest) { this.rest = rest; }

    @CircuitBreaker(name = "productService", fallbackMethod = "fallback")
    @Retry(name = "productService")
    public ProductDto getProduct(String sku) {
        return rest.get().uri("/api/v1/products/{sku}", sku).retrieve().body(ProductDto.class);
    }

    private ProductDto fallback(String sku, Exception ex) { ... }
}
```

### RestClient with Spring Cloud CircuitBreakerFactory

Programmatic, implementation-neutral, and convenient when a breaker name is computed at runtime:

```java
@Component
public class ProductCatalogClient {

    private final RestClient rest;
    private final org.springframework.cloud.client.circuitbreaker.CircuitBreaker breaker;

    public ProductCatalogClient(@Qualifier("productRestClient") RestClient rest,
                                CircuitBreakerFactory<?, ?> factory) {
        this.rest = rest;
        this.breaker = factory.create("productService");
    }

    public ProductDto getProduct(String sku) {
        return breaker.run(
                () -> rest.get().uri("/api/v1/products/{sku}", sku).retrieve().body(ProductDto.class),
                throwable -> {
                    if (throwable instanceof BusinessException b) throw b;
                    throw new ServiceUnavailableException("product-service");
                });
    }
}
```

This uses the same `resilience4j.circuitbreaker.instances.productService` configuration, and the same 1-second TimeLimiter default as Feign (section 2.13): configure `resilience4j.timelimiter.instances.productService` too.

### WebClient with Reactor operators

With `resilience4j-reactor`, decorate the pipeline directly. Operator order matters: operators applied later wrap earlier ones, so apply the breaker before the retry to keep Retry outermost.

```java
@Component
public class NotificationClient {

    private final WebClient web;
    private final CircuitBreaker breaker;
    private final io.github.resilience4j.retry.Retry retry;
    private final TimeLimiter timeLimiter;

    public NotificationClient(@Qualifier("notificationWebClient") WebClient web,
                              CircuitBreakerRegistry breakers, RetryRegistry retries, TimeLimiterRegistry limiters) {
        this.web = web;
        this.breaker = breakers.circuitBreaker("notificationService");
        this.retry = retries.retry("notificationService");
        this.timeLimiter = limiters.timeLimiter("notificationService");
    }

    public Mono<Void> send(NotificationRequest request) {
        return web.post().uri("/api/v1/notifications")
                .bodyValue(request)
                .retrieve()
                .toBodilessEntity()
                .then()
                .transformDeferred(TimeLimiterOperator.of(timeLimiter))      // innermost
                .transformDeferred(CircuitBreakerOperator.of(breaker))
                .transformDeferred(RetryOperator.of(retry))                  // outermost
                .onErrorResume(CallNotPermittedException.class, ex -> queueForLater(request));
    }
}
```

`transformDeferred` applies the operator per subscription, so each subscription gets a fresh permission check and timing.

### WebClient with annotations

Annotations work on methods returning `Mono` or `Flux` when `resilience4j-reactor` is on the classpath; Resilience4j applies the reactive operators for you:

```java
@CircuitBreaker(name = "notificationService", fallbackMethod = "queueForLater")
@TimeLimiter(name = "notificationService")
public Mono<Void> send(NotificationRequest request) { ... }
```

### WebClient with ReactiveCircuitBreakerFactory

```java
ReactiveCircuitBreaker cb = reactiveFactory.create("notificationService");
return cb.run(webCall, throwable -> queueForLater(request));
```

Requires the reactor Spring Cloud CircuitBreaker starter.

### HTTP interface clients

Three options for `@HttpExchange` interfaces such as `PaymentClient`:

| Option | How |
| --- | --- |
| Wrapper class with annotations | `ResilientPaymentClient` in section 1.13: simple and explicit |
| Spring Cloud CircuitBreaker for HTTP service groups | Recent Spring Cloud Commons versions decorate HTTP service client groups with circuit breakers automatically; disable with `spring.cloud.circuitbreaker.http-services.enabled=false` (blocking) or `...reactive-http-services.enabled=false`. Check the Spring Cloud Commons reference for fallback configuration of groups. |
| Interceptor on the underlying RestClient | Possible, but per-request breakers in interceptors are harder to reason about; prefer the first two |

### Choosing

| Client | Recommended |
| --- | --- |
| RestClient | Annotations on a client class |
| WebClient | Annotations on `Mono`-returning methods, or Reactor operators for full control |
| OpenFeign | Spring Cloud CircuitBreaker integration (section 2.13) |
| HTTP interface | Wrapper class with annotations, or Spring Cloud's group integration |
| RestTemplate | Annotations on a client class (and migrate to RestClient) |

### Common mistakes

- Applying Reactor operators in an order that puts Retry inside the breaker unintentionally.
- Using `transform` instead of `transformDeferred`, sharing state across subscriptions.
- Forgetting the time limiter defaults with `CircuitBreakerFactory`.
- Blocking calls inside reactive fallbacks.

### Exercises

1. Protect `ProductClient` with annotations and `ProductCatalogClient` with `CircuitBreakerFactory`; confirm both share the `productService` breaker state.
2. Swap the Reactor operator order in `NotificationClient` and explain the difference in retry metrics.
3. Wrap `PaymentClient` in a resilient class and compare it with the group integration.

### Key takeaways

- RestClient: annotate a client class, or use `CircuitBreakerFactory` programmatically.
- WebClient: Reactor operators with `transformDeferred`, annotations, or `ReactiveCircuitBreakerFactory`.
- HTTP interfaces: wrap them, or use Spring Cloud's HTTP service group integration.

---

## 2.15 Circuit Breaker Testing and Failure Simulation

**Learning objectives**

- Unit-test breaker configuration and state transitions.
- Integration-test clients against failing dependencies with WireMock.
- Simulate latency, errors and connection faults, and verify fallbacks and metrics.

### Unit tests: configuration and transitions

```java
class PaymentBreakerTest {

    private final CircuitBreakerConfig config = CircuitBreakerConfig.custom()
            .slidingWindowSize(10)
            .minimumNumberOfCalls(5)
            .failureRateThreshold(50)
            .waitDurationInOpenState(Duration.ofMillis(200))
            .permittedNumberOfCallsInHalfOpenState(2)
            .recordExceptions(ResourceAccessException.class)
            .ignoreExceptions(BusinessException.class)
            .build();

    @Test
    void opensAfterFailureRateIsExceeded() {
        CircuitBreaker cb = CircuitBreaker.of("payment", config);
        Supplier<String> failing = CircuitBreaker.decorateSupplier(cb, () -> {
            throw new ResourceAccessException("connection refused");
        });

        for (int i = 0; i < 5; i++) {
            assertThatThrownBy(failing::get).isInstanceOf(ResourceAccessException.class);
        }

        assertThat(cb.getState()).isEqualTo(CircuitBreaker.State.OPEN);
        assertThatThrownBy(failing::get).isInstanceOf(CallNotPermittedException.class);
    }

    @Test
    void businessErrorsDoNotOpenTheBreaker() {
        CircuitBreaker cb = CircuitBreaker.of("payment", config);
        Supplier<String> declined = CircuitBreaker.decorateSupplier(cb, () -> {
            throw new PaymentDeclinedException("card_expired");
        });

        for (int i = 0; i < 20; i++) {
            assertThatThrownBy(declined::get).isInstanceOf(PaymentDeclinedException.class);
        }

        assertThat(cb.getState()).isEqualTo(CircuitBreaker.State.CLOSED);
        assertThat(cb.getMetrics().getNumberOfBufferedCalls()).isZero();     // ignored: not recorded
    }

    @Test
    void closesAfterSuccessfulTrialCalls() throws InterruptedException {
        CircuitBreaker cb = CircuitBreaker.of("payment", config);
        cb.transitionToOpenState();

        Thread.sleep(250);                                                  // past the open wait
        Supplier<String> ok = CircuitBreaker.decorateSupplier(cb, () -> "201");

        ok.get();                                                           // first call moves it to HALF_OPEN
        assertThat(cb.getState()).isEqualTo(CircuitBreaker.State.HALF_OPEN);
        ok.get();                                                           // second trial call
        assertThat(cb.getState()).isEqualTo(CircuitBreaker.State.CLOSED);
    }
}
```

These tests run in milliseconds and pin down the behavior your configuration implies.

### Integration tests: real client, fake dependency

Use WireMock to make Payment fail in controlled ways, with the real Spring context, real annotations and real configuration. Eureka is disabled in the test, so Spring Cloud's simple discovery client maps the `payment-service` name to the WireMock server and the load-balanced client still works:

```java
@SpringBootTest(properties = {
        "spring.cloud.config.enabled=false",
        "eureka.client.enabled=false",
        "spring.cloud.discovery.client.simple.instances.payment-service[0].uri=${wiremock.server.baseUrl}",
        "resilience4j.circuitbreaker.instances.paymentService.minimum-number-of-calls=5",
        "resilience4j.circuitbreaker.instances.paymentService.slow-call-duration-threshold=1s",
        "resilience4j.circuitbreaker.instances.paymentService.sliding-window-size=10",
        "resilience4j.circuitbreaker.instances.paymentService.wait-duration-in-open-state=500ms",
        "resilience4j.retry.instances.paymentService.max-attempts=1"
})
@EnableWireMock
class ResilientPaymentClientIT {

    @Autowired ResilientPaymentClient payments;
    @Autowired CircuitBreakerRegistry breakers;

    @BeforeEach
    void reset() {
        breakers.circuitBreaker("paymentService").reset();      // breakers are singletons: isolate tests
        WireMock.reset();
    }

    @Test
    void opensOnServerErrorsAndThenFailsFastWithoutCallingPayment() {
        stubFor(post("/api/v1/payments").willReturn(serverError()));

        for (int i = 0; i < 5; i++) {
            long orderId = i;                                    // lambdas need an effectively final variable
            assertThatThrownBy(() -> payments.charge(orderId, charge()))
                    .isInstanceOf(PaymentOutcomeUnknownException.class);
        }

        assertThatThrownBy(() -> payments.charge(99, charge()))
                .isInstanceOf(PaymentNotAttemptedException.class);
        verify(5, postRequestedFor(urlEqualTo("/api/v1/payments")));     // the 6th never left the service
    }

    @Test
    void slowResponsesOpenTheBreaker() {
        stubFor(post("/api/v1/payments").willReturn(ok().withFixedDelay(1500)));   // above the 1 s test slow threshold, below the 3 s timeout
        // ... call 5 times, assert OPEN
    }

    @Test
    void connectionResetsAreRecordedAsFailures() {
        stubFor(post("/api/v1/payments").willReturn(aResponse().withFault(Fault.CONNECTION_RESET_BY_PEER)));
        // ... call 5 times, assert OPEN
    }

    @Test
    void recoversWhenPaymentComesBack() {
        stubFor(post("/api/v1/payments").inScenario("recovery").whenScenarioStateIs(STARTED)
                .willReturn(serviceUnavailable()).willSetStateTo("down"));
        // ... open the breaker, then switch the stub to 201 and use Awaitility:
        await().atMost(Duration.ofSeconds(3)).untilAsserted(() -> {
            payments.charge(7, charge());
            assertThat(breakers.circuitBreaker("paymentService").getState()).isEqualTo(CircuitBreaker.State.CLOSED);
        });
    }
}
```

WireMock gives you every failure shape you need:

| Failure | WireMock |
| --- | --- |
| 5xx | `serverError()`, `serviceUnavailable()` |
| Slow response | `.withFixedDelay(ms)`, `.withUniformRandomDelay(min, max)`, `.withLogNormalRandomDelay(median, sigma)` |
| Connection reset | `.withFault(Fault.CONNECTION_RESET_BY_PEER)` |
| Empty or garbage response | `Fault.EMPTY_RESPONSE`, `Fault.RANDOM_DATA_THEN_CLOSE`, `Fault.MALFORMED_RESPONSE_CHUNK` |
| Recover after N calls | Scenarios with states |

Always `reset()` breakers between tests: registries are singletons in the Spring context, and state leaks from one test to the next.

### Asserting metrics

```java
@Autowired MeterRegistry meters;

assertThat(meters.get("resilience4j.circuitbreaker.not.permitted.calls")
        .tag("name", "paymentService").counter().count()).isGreaterThan(0);
```

### Manual failure simulation

For demos and exploratory testing, run ShopSphere in Compose and degrade Payment:

| Simulation | How |
| --- | --- |
| Service down | `docker compose stop payment-service` |
| Service hung | `docker compose pause payment-service` (connections hang, no response) |
| Added latency | Toxiproxy between Order and Payment (section 4.16), or a debug flag in Payment that sleeps |
| Errors | A feature flag in Payment that returns 503 for a percentage of requests |

Then watch `/actuator/circuitbreakers`, the Grafana breaker panels, and customer-facing responses together.

### Common mistakes

- Tests that depend on execution order because breakers are not reset.
- Production timing values (60 s open state) in tests, making them slow; override in test properties.
- Testing only "down", never "slow" or "reset".
- Not verifying that an open breaker really stops outgoing calls.

### Exercises

1. Write the unit tests above and add one for the slow-call rate.
2. Complete the WireMock integration tests for slow responses, resets and recovery.
3. Run `docker compose pause payment-service` during a load test and compare behavior with and without the breaker.

### Key takeaways

- Unit-test configuration and transitions with `CircuitBreaker.of` and small windows.
- Integration-test the real client with WireMock: errors, latency, resets and recovery.
- Reset breakers between tests and verify that open breakers stop outgoing calls.

---

# Part 3: Circuit Breaker at API Gateway (Spring Cloud Gateway)

This part builds on the gateway guide (sections 16 to 20 there introduced rate limiting, circuit breakers, retries, fallbacks and error handling). Here the focus is fault tolerance itself: how the edge contains failures, how its mechanisms interact, and how to prove they work. Property names use the Spring Cloud 2025 prefix `spring.cloud.gateway.server.webflux`.

## 3.1 Introduction to Gateway-Level Fault Tolerance

**Learning objectives**

- Explain what fault tolerance at the gateway protects and what it cannot do.
- Describe the layered defenses at the edge.
- Divide responsibilities between gateway and services.

### Why the edge matters

The gateway is shared by every route. If one route's backend becomes slow, its requests hold gateway connections and memory. Without limits, the gateway degrades for all routes, and a Payment problem becomes a "the whole shop is slow" problem.

Fault tolerance at the gateway serves two goals:

1. **Protect the gateway and other routes** from one failing backend.
2. **Protect backends** from clients: abusive traffic, retry storms, overload.

### Layered defenses at the edge

```mermaid
flowchart LR
    C[Clients] --> L1
    subgraph gw["Spring Cloud Gateway"]
        L1["1. Rate limiting<br/>per client (Redis)"] --> L2["2. Load shedding<br/>global concurrency, by priority"]
        L2 --> L3["3. Circuit breaker<br/>per route"]
        L3 --> L4["4. Retry<br/>idempotent routes only"]
        L4 --> L5["5. Timeouts<br/>per route"]
    end
    L5 --> S[Services]
    L3 -. open .-> FB["Fallback<br/>cached data or honest 503"]
```

| Layer | Rejects | Status | Protects |
| --- | --- | --- | --- |
| Rate limiting | One client over its quota | 429 | Fairness; backends from abuse |
| Load shedding | Excess total load | 503 | Gateway and backends from overload |
| Circuit breaker | Calls to a failing route | Fallback or 503 | Gateway resources; the failing backend |
| Retry | (re-sends transient failures) | | Users from brief blips |
| Timeouts | Calls taking too long | 504 | Gateway connections and memory |

### What the gateway cannot know

- **Whether an operation is idempotent.** It sees `POST /orders`, not whether a retry would double-charge. Retry only methods that are safe by definition, or routes you know use idempotency keys.
- **Business meaning of errors.** A 409 from Inventory is a valid answer, not a failure. Count only 5xx and network errors.
- **Inner dependencies.** If Order's call to Payment fails, the gateway sees Order's response. Inner failures are each service's own responsibility (Part 4).

### Responsibilities

| Concern | Gateway | Service |
| --- | --- | --- |
| Per-client rate limits | Yes | Optional per-operation limits |
| Global overload protection | Yes (load shedding) | Bulkheads, concurrency limits |
| Breaker per route / per dependency | Per route | Per dependency |
| Retries | Idempotent GETs, connection failures | Per dependency, with idempotency keys |
| Fallback content | Cached public data, honest errors | Business-aware fallbacks |

### Key takeaways

- Gateway fault tolerance protects the gateway, its other routes, and the backends.
- Layers: rate limiting, load shedding, circuit breakers, careful retries, timeouts.
- The gateway does not know idempotency or business meaning; keep its rules conservative.

---

## 3.2 Circuit Breaker Filter in Spring Cloud Gateway

**Learning objectives**

- Explain how the `CircuitBreaker` filter works internally.
- Know every filter argument.
- Understand what counts as a failure at the gateway.

### How it works

The `CircuitBreaker` filter wraps the rest of the filter chain, including the downstream HTTP call, in a Spring Cloud `ReactiveCircuitBreaker` backed by Resilience4j.

```mermaid
sequenceDiagram
    participant F as CircuitBreaker filter
    participant RCB as ReactiveCircuitBreaker (ordersCB)
    participant CH as Rest of chain + NettyRoutingFilter
    participant O as order-service
    F->>RCB: run(chain.filter(exchange), fallback)
    alt breaker CLOSED or trial permitted
        RCB->>CH: subscribe (TimeLimiter applies)
        CH->>O: HTTP request
        O-->>CH: response
        alt status in statusCodes (e.g. 503)
            CH-->>RCB: error: counts as failure
            RCB-->>F: fallback, or the error
        else other status
            CH-->>RCB: success
            RCB-->>F: response passes through
        end
    else breaker OPEN
        RCB-->>F: CallNotPermittedException → fallback or 503
    end
```

### Arguments

| Argument | Meaning |
| --- | --- |
| `name` | Resilience4j instance name, shared by every route that uses it |
| `fallbackUri` | `forward:/path` to a fallback handler or route; optional |
| `statusCodes` | Response statuses that count as failures (by default only exceptions count) |
| `resumeWithoutError` | When `true` and no fallback is set, return the downstream response instead of an error when a listed status occurs |

```yaml
filters:
  - name: CircuitBreaker
    args:
      name: ordersCB
      fallbackUri: forward:/fallback/orders
      statusCodes:
        - 500
        - 502
        - 503
        - 504
```

### What counts as a failure

| Event | Counted | Gateway response without fallback |
| --- | --- | --- |
| Connection refused | Yes | 503 |
| Response timeout | Yes | 504 |
| TimeLimiter timeout | Yes | 504 |
| Status listed in `statusCodes` | Yes | The error (or the original response with `resumeWithoutError`) |
| 4xx not listed | No | Passed through |
| Breaker open | Rejected, not counted | 503 |

Without `statusCodes`, a backend returning 503 in 5 milliseconds never opens the breaker: the gateway successfully received a response. List the 5xx statuses that indicate backend trouble.

### Common mistakes

- No `statusCodes`, so fast 5xx responses never count.
- Listing 4xx codes, so bad requests open the breaker for everyone.
- Sharing one breaker name across unrelated routes.

### Key takeaways

- The filter wraps the whole downstream exchange in a Resilience4j reactive breaker.
- Exceptions always count; responses count only if their status is in `statusCodes`.
- One breaker name per backend route.

---

## 3.3 Integrating Resilience4j with API Gateway

**Learning objectives**

- Add the right dependencies to the reactive gateway.
- Configure breakers with properties or `Customizer` beans.
- Avoid the 1-second TimeLimiter trap.

### Dependency

```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-circuitbreaker-reactor-resilience4j</artifactId>
</dependency>
```

Use the **reactor** starter. The blocking starter does not integrate with the WebFlux gateway.

### Two ways to configure

**Properties** (preferred, externalized in Config Server):

```yaml
resilience4j:
  circuitbreaker:
    configs:
      default:
        sliding-window-type: COUNT_BASED
        sliding-window-size: 50
        minimum-number-of-calls: 20
        failure-rate-threshold: 50
        slow-call-duration-threshold: 3s
        slow-call-rate-threshold: 80
        wait-duration-in-open-state: 20s
        permitted-number-of-calls-in-half-open-state: 5
        automatic-transition-from-open-to-half-open-enabled: true
        record-exceptions:
          - java.io.IOException
          - java.util.concurrent.TimeoutException
          - org.springframework.cloud.gateway.support.TimeoutException
          - org.springframework.cloud.gateway.support.NotFoundException      # no instance available
  timelimiter:
    configs:
      default:
        timeout-duration: 5s
```

**Customizer beans** (programmatic defaults and per-breaker tweaks):

```java
@Configuration
public class GatewayCircuitBreakerConfig {

    @Bean
    Customizer<ReactiveResilience4JCircuitBreakerFactory> defaultBreakers() {
        return factory -> factory.configureDefault(id -> new Resilience4JConfigBuilder(id)
                .circuitBreakerConfig(CircuitBreakerConfig.custom()
                        .slidingWindowSize(50)
                        .minimumNumberOfCalls(20)
                        .failureRateThreshold(50)
                        .waitDurationInOpenState(Duration.ofSeconds(20))
                        .build())
                .timeLimiterConfig(TimeLimiterConfig.custom()
                        .timeoutDuration(Duration.ofSeconds(5))
                        .build())
                .build());
    }

    @Bean
    Customizer<ReactiveResilience4JCircuitBreakerFactory> ordersBreaker() {
        return factory -> factory.configure(builder -> builder
                .timeLimiterConfig(TimeLimiterConfig.custom().timeoutDuration(Duration.ofSeconds(10)).build()),
                "ordersCB");
    }
}
```

Pick one style per gateway. Mixing them makes the effective configuration hard to predict.

### The TimeLimiter trap, again

Every gateway circuit breaker runs under a TimeLimiter whose **default is 1 second**. Without configuration, any backend call slower than 1 second is cancelled with a 504 and counted as a failure, regardless of the route's response timeout. Under normal load, a slightly slow checkout route then opens its breaker.

Always set `resilience4j.timelimiter` for every gateway breaker, equal to or slightly above the route's response timeout (section 3.9).

### Common mistakes

- The blocking circuit-breaker starter in the reactive gateway.
- Not configuring the TimeLimiter.
- Configuring the same breaker in both YAML and a `Customizer`.

### Key takeaways

- Use `spring-cloud-starter-circuitbreaker-reactor-resilience4j`.
- Configure through `resilience4j.*` properties or `Customizer` beans, not both.
- Set the TimeLimiter for every breaker; its default is 1 second.

---

## 3.4 Circuit Breaker Configuration in Gateway

**Learning objectives**

- Configure per-route breakers for ShopSphere.
- Use the Java DSL where needed.
- Tune gateway breakers differently from service breakers.

### Per-route configuration

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: products
              uri: lb://product-service
              predicates:
                - Path=/api/v1/products/**
                - Method=GET,HEAD
              filters:
                - name: CircuitBreaker
                  args:
                    name: productsCB
                    fallbackUri: forward:/fallback/products
                    statusCodes: [500, 502, 503, 504]
              metadata:
                response-timeout: 2000

            - id: orders
              uri: lb://order-service
              predicates:
                - Path=/api/v1/orders/**
              filters:
                - name: CircuitBreaker
                  args:
                    name: ordersCB
                    fallbackUri: forward:/fallback/orders
                    statusCodes: [500, 502, 504]          # 503 from Order is an intentional "payment unavailable"
              metadata:
                response-timeout: 10000

            - id: users
              uri: lb://user-service
              predicates:
                - Path=/api/v1/users/**
              filters:
                - name: CircuitBreaker
                  args:
                    name: usersCB
                    statusCodes: [500, 502, 503, 504]
              metadata:
                response-timeout: 3000

resilience4j:
  circuitbreaker:
    instances:
      productsCB: { base-config: default, slow-call-duration-threshold: 1s }
      ordersCB:   { base-config: default, slow-call-duration-threshold: 6s, wait-duration-in-open-state: 30s }
      usersCB:    { base-config: default }
  timelimiter:
    instances:
      productsCB: { timeout-duration: 2s }
      ordersCB:   { timeout-duration: 10s }
      usersCB:    { timeout-duration: 3s }
```

Note the `ordersCB` status codes. Order Service itself returns 503 with a clear message when its own Payment breaker is open (Part 1). If the gateway counted that 503, the Order route's breaker would open because of a **Payment** problem, and customers would lose order history and tracking too. Count only statuses that mean "Order Service itself is unhealthy". Services can signal this explicitly with a response header, but the simplest rule is: count 503 only where the backend does not use it intentionally.

### Java DSL

```java
@Bean
RouteLocator resilientRoutes(RouteLocatorBuilder routes) {
    return routes.routes()
        .route("search", r -> r.path("/api/v1/search/**")
            .filters(f -> f.circuitBreaker(c -> c
                    .setName("searchCB")
                    .setFallbackUri("forward:/fallback/search")
                    .addStatusCode("500").addStatusCode("503")))
            .uri("lb://search-service"))
        .build();
}
```

### Gateway breakers vs service breakers

| | Gateway breaker | Service breaker |
| --- | --- | --- |
| Watches | The whole backend route, from the edge | One dependency of one service |
| Traffic | All clients' traffic to the route: windows fill fast | One service's calls |
| Typical window | Larger (100 calls), larger minimum | Smaller |
| Open duration | Moderate | Tuned per dependency |
| Fallback | Public cached data, honest error | Business-aware |

### Common mistakes

- Counting a backend's intentional 503s.
- One breaker for the whole gateway.
- Identical tuning for high-traffic catalog routes and low-traffic admin routes.

### Exercises

1. Configure the three route breakers and confirm them at `/actuator/circuitbreakers` on the gateway.
2. Open Order's Payment breaker and verify the gateway's `ordersCB` stays closed.

### Key takeaways

- Configure one breaker per route, with its own TimeLimiter.
- Count only statuses that mean the backend itself is unhealthy.
- Gateway windows can be larger because traffic is aggregated.

---

## 3.5 Gateway Fallback Routes

**Learning objectives**

- Choose between fallback controllers, fallback routes and static responses.
- Implement each for ShopSphere.

### Three kinds of fallback

```mermaid
flowchart TB
    CB[CircuitBreaker filter<br/>breaker open or call failed] -->|forward:/fallback/products| FC[Fallback controller<br/>inside the gateway]
    CB -->|forward:/products-readonly| FR[Fallback route<br/>another backend]
    FC --> CACHE[(Redis: cached<br/>product responses)]
    FC --> MSG[Honest 503<br/>with Retry-After]
    FR --> RO[product-service-readonly<br/>replica deployment]
```

| Type | Use when | ShopSphere example |
| --- | --- | --- |
| Fallback controller | Logic in the gateway: cache lookup, tailored error | Products from cache; orders 503 |
| Fallback route | Another backend can serve the request | Read-only replica of Product Service |
| Static response | Nothing better exists | Maintenance message |

### Fallback controller

```java
package com.shopsphere.gateway.fallback;

@RestController
@RequestMapping("/fallback")
public class FallbackController {

    private final ReactiveStringRedisTemplate redis;

    public FallbackController(ReactiveStringRedisTemplate redis) { this.redis = redis; }

    @GetMapping("/products/**")
    public Mono<ResponseEntity<String>> products(ServerWebExchange exchange) {
        String originalPath = originalPath(exchange);                       // e.g. /api/v1/products/KB-100
        return redis.opsForValue().get("product-cache:" + originalPath)
                .map(json -> ResponseEntity.ok()
                        .contentType(MediaType.APPLICATION_JSON)
                        .header("X-Served-From", "gateway-cache")
                        .body(json))
                .defaultIfEmpty(unavailable("Product information is temporarily unavailable"));
    }

    @RequestMapping("/orders")
    public Mono<ResponseEntity<String>> orders(ServerWebExchange exchange) {
        Throwable cause = exchange.getAttribute(ServerWebExchangeUtils.CIRCUITBREAKER_EXECUTION_EXCEPTION_ATTR);
        boolean notSent = cause instanceof CallNotPermittedException || cause instanceof java.net.ConnectException;
        String detail = notSent
                ? "Orders are temporarily unavailable. Nothing was submitted. Please try again shortly."
                : "We could not confirm your request. Please check your order history before trying again.";
        return Mono.just(unavailable(detail));
    }

    private static String originalPath(ServerWebExchange exchange) {
        Set<URI> uris = exchange.getAttributeOrDefault(ServerWebExchangeUtils.GATEWAY_ORIGINAL_REQUEST_URL_ATTR, Set.of());
        return uris.stream().findFirst().map(URI::getPath).orElse(exchange.getRequest().getPath().value());
    }

    private static ResponseEntity<String> unavailable(String detail) {
        String body = """
                {"type":"about:blank","title":"Service Unavailable","status":503,"detail":"%s"}""".formatted(detail);
        return ResponseEntity.status(HttpStatus.SERVICE_UNAVAILABLE)
                .header(HttpHeaders.RETRY_AFTER, "15")
                .contentType(MediaType.APPLICATION_PROBLEM_JSON)
                .body(body);
    }
}
```

A small global filter fills the cache on successful product responses (or Product Service publishes to it). The original path is read from the exchange attributes, because the forwarded request path is the fallback path.

### Fallback route

```yaml
routes:
  - id: products
    uri: lb://product-service
    predicates:
      - Path=/api/v1/products/**
    filters:
      - name: CircuitBreaker
        args:
          name: productsCB
          fallbackUri: forward:/products-readonly
  - id: products-readonly
    uri: lb://product-service-readonly
    predicates:
      - Path=/products-readonly
    filters:
      - name: FallbackHeaders
        args:
          executionExceptionTypeHeaderName: X-Fallback-Cause
```

The fallback route itself should have its own breaker or a strict timeout, so a failing fallback does not hang.

### Key takeaways

- Fallbacks are controllers in the gateway, alternative routes, or static responses.
- Read the original path and the failure cause from exchange attributes.
- Give fallback routes their own timeouts.

---

## 3.6 Fallback URI Configuration

**Learning objectives**

- Configure `fallbackUri` correctly and understand forwarding.
- Secure fallback paths and handle request bodies.

### Rules for `fallbackUri`

| Rule | Detail |
| --- | --- |
| Scheme | Only `forward:` is supported: it forwards inside the gateway |
| Target | A handler (controller) path, or the path of another route's predicate |
| Method | The forwarded request keeps the original method; map fallback handlers for the methods they serve (`@RequestMapping` for all) |
| Attributes | The exception is in `CIRCUITBREAKER_EXECUTION_EXCEPTION_ATTR` |
| Original URL | In `GATEWAY_ORIGINAL_REQUEST_URL_ATTR` |
| Headers | `FallbackHeaders` adds the exception type and message as request headers for fallback routes |

### Security

The forwarded request passes through the WebFlux handler again, including Spring Security. Permit the fallback paths, or the fallback itself returns 401:

```java
.pathMatchers("/fallback/**").permitAll()
```

Do not expose fallback paths as a public route; they exist only as forward targets. Requests to `/fallback/**` from outside should be blocked at the edge load balancer, or the controller should check that the circuit-breaker exception attribute is present.

### Request bodies

A failed `POST` may already have consumed its body while being sent downstream. Fallbacks for write routes should not try to read or re-send the body. They return an honest error. If a fallback route genuinely needs the body, cache it first with the `CacheRequestBody` filter, and understand the memory cost.

### Path variables

To pass the SKU to a fallback handler, either read the original URL (as in 3.5), or use a URI template variable captured by the route predicate:

```yaml
predicates:
  - Path=/api/v1/products/{sku}
filters:
  - name: CircuitBreaker
    args:
      name: productsCB
      fallbackUri: forward:/fallback/products/{sku}
```

Template support in `fallbackUri` varies between versions; reading the original URL from the attribute works everywhere.

### Common mistakes

- Using `http://` or `lb://` in `fallbackUri`.
- Fallback paths blocked by security.
- Fallback controllers mapped only for GET, so POST fallbacks return 405.

### Key takeaways

- `fallbackUri` accepts only `forward:` targets inside the gateway.
- Permit fallback paths in security but do not expose them publicly.
- Do not reuse request bodies in write fallbacks.

---

## 3.7 Handling Downstream Service Failures

**Learning objectives**

- Map each downstream failure to the gateway's response.
- Keep responses consistent and honest.
- Treat unknown outcomes for writes correctly.

### Failure to response mapping

| Downstream failure | Detected as | Breaker counts it | Response to client |
| --- | --- | --- | --- |
| No registered instances | `NotFoundException` (gateway) | Yes, if recorded | 503 + `Retry-After` |
| Connection refused | `ConnectException` | Yes | 503 (nothing was sent) |
| Connection reset mid-request | `IOException` | Yes | 502; outcome unknown for writes |
| Response timeout | `TimeoutException` | Yes | 504; outcome unknown for writes |
| 5xx listed in `statusCodes` | Error from the filter | Yes | Fallback, or the error |
| 5xx not listed | Normal response | No | Passed through unchanged |
| 4xx | Normal response | No | Passed through unchanged |
| Breaker open | `CallNotPermittedException` | Not counted | Fallback, or 503 |

The gateway error handler from the gateway guide (section 20) turns these exceptions into consistent Problem Details responses. Two additions for fault tolerance:

- **Add `Retry-After`** to every 503 the gateway generates, so well-behaved clients back off instead of hammering.
- **Distinguish "not sent" from "unknown"** for non-idempotent methods, as the orders fallback in 3.5 does.

### Honest client messaging for writes

```mermaid
flowchart TD
    F[POST /orders failed at gateway] --> Q{Did the request<br/>reach order-service?}
    Q -->|"No: breaker open,<br/>no instances, connect refused"| A["503: 'Nothing was submitted.<br/>Please try again.'"]
    Q -->|"Unknown: timeout,<br/>reset after sending"| B["504/502: 'We could not confirm.<br/>Check order history before retrying.'"]
    B --> C["Client retries with the same<br/>Idempotency-Key, or checks status"]
```

The best protection is an `Idempotency-Key` header sent by the client on every write. Then "retry with the same key" is always safe (section 4.7), and the client message can simply say "please retry".

### Key takeaways

- Each downstream failure has a distinct signal, breaker effect and client response.
- Add `Retry-After` to gateway-generated 503s.
- For writes, tell clients whether the request was not sent or the outcome is unknown.

---

## 3.8 Gateway Retry Filter

**Learning objectives**

- Configure gateway retries safely.
- Combine retries with circuit breakers and load balancing.

### Configuration

```yaml
- id: products
  uri: lb://product-service
  predicates:
    - Path=/api/v1/products/**
    - Method=GET,HEAD
  filters:
    - name: CircuitBreaker
      args: { name: productsCB, fallbackUri: "forward:/fallback/products", statusCodes: [500, 502, 503, 504] }
    - name: Retry
      args:
        retries: 2
        methods: GET,HEAD
        statuses: BAD_GATEWAY,SERVICE_UNAVAILABLE,GATEWAY_TIMEOUT
        exceptions: java.io.IOException, java.util.concurrent.TimeoutException
        backoff:
          firstBackoff: 50ms
          maxBackoff: 400ms
          factor: 2
          basedOnPreviousValue: false
```

### How retries interact with the rest

```mermaid
flowchart LR
    CB["CircuitBreaker<br/>(listed first: outer)"] --> R["Retry<br/>(listed second: inner)"]
    R --> LB["Load balancer<br/>picks instance per attempt"]
    LB --> I1[instance A: dead]
    LB --> I2[instance B: healthy]
```

| Interaction | Effect |
| --- | --- |
| Retry inside the breaker (breaker listed first) | The breaker sees one logical call; when open, no retries happen |
| Load balancer per attempt | Each retry usually reaches a different instance: effective against one dead instance |
| TimeLimiter | Covers the whole breaker call, including all retries and backoff: size it accordingly |
| Route response timeout | Applies to each attempt |

Worst-case time for the products route: 3 attempts × 2 s timeout + 50 ms + 100 ms backoff ≈ 6.2 s. With a 2-second TimeLimiter, the retries would be cut off; either raise the TimeLimiter for this breaker or keep retries for connection failures only (which fail fast).

### Safe retry rules at the gateway

- GET and HEAD only, unless the route enforces idempotency keys.
- Connection failures (`ConnectException`) are safe to retry for any method, because the request was never sent, but the `Retry` filter cannot distinguish them from resets after sending; keep POST out unless you are sure.
- Retry at the gateway **or** in the client app, not both, for the same failure.

### Key takeaways

- Retry only idempotent methods, with backoff, inside the circuit breaker.
- Retries pick a new instance each time through the load balancer.
- Size the TimeLimiter for all attempts, or retries are cancelled.

---

## 3.9 Gateway Request Timeouts

**Learning objectives**

- Configure global and per-route timeouts.
- Align gateway timeouts with TimeLimiters, clients and services.

### Configuration

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          httpclient:
            connect-timeout: 1000          # ms, global
            response-timeout: 5s           # global default
          routes:
            - id: orders
              uri: lb://order-service
              predicates:
                - Path=/api/v1/orders/**
              metadata:
                response-timeout: 10000    # ms, this route
                connect-timeout: 1000
```

### Alignment

| Layer | Products | Orders |
| --- | --- | --- |
| Client (browser, app) | 8 s | 15 s |
| Edge load balancer (Nginx) | 20 s | 20 s |
| Gateway route response timeout | 2 s | 10 s |
| Gateway TimeLimiter | 2 s (no retries) or 6.5 s (with retries) | 10 s |
| Service's own downstream calls | ≤ 1 s each | ≤ 3 s each |

Rules: the TimeLimiter is at least the route timeout times attempts; the edge load balancer waits longer than any gateway route; services finish their own work inside the gateway's timeout so they can answer cleanly.

### Timeouts and breakers

Each timeout is a recorded failure. A burst of timeouts opens the breaker, which then stops sending requests to the slow backend, and future requests fail in microseconds instead of waiting the full timeout. That is exactly the containment you want.

### Key takeaways

- Set connect and response timeouts globally, and per route through metadata.
- Keep TimeLimiter, route timeout, edge timeout and client timeout consistent.
- Timeouts feed the breaker; together they contain slow backends.

---

## 3.10 Gateway Rate Limiting with Redis

**Learning objectives**

- Apply Redis rate limits as a fault-tolerance mechanism.
- Choose keys and limits per route, and handle Redis failure.

The gateway guide (section 16) covers setup in detail. The fault-tolerance view:

### Why rate limiting is a resilience pattern

During an incident, clients retry, users refresh, and buggy apps loop. Rate limits cap how much load any single client can add, so a recovering backend is not flattened by its own users.

```yaml
- id: orders
  uri: lb://order-service
  predicates:
    - Path=/api/v1/orders/**
  filters:
    - name: RequestRateLimiter
      args:
        key-resolver: "#{@userKeyResolver}"
        redis-rate-limiter.replenishRate: 2       # 2 orders per second sustained
        redis-rate-limiter.burstCapacity: 5
    - name: CircuitBreaker
      args: { name: ordersCB, fallbackUri: "forward:/fallback/orders", statusCodes: [500, 502, 504] }
```

Place the rate limiter **before** the circuit breaker: rejected requests should not count toward the breaker's window or consume backend capacity.

### Keys and limits

| Route | Key | Limit | Purpose |
| --- | --- | --- | --- |
| `/auth/login` | Client IP | 5 burst, 1/s | Credential stuffing; login service protection |
| `/products/**` | Client IP | 100 burst, 50/s | Scraping |
| `/orders/**` | User ID | 5 burst, 2/s | Runaway clients; duplicate submissions |
| `/partner/**` | Partner ID | Contracted | Fairness between partners |

### When Redis fails

The Redis rate limiter fails **open**: if Redis is unreachable, requests are allowed. That keeps checkout online during a Redis outage, but removes protection exactly when you may be under stress. Monitor Redis, alert on rate-limiter errors in gateway logs, and consider a small in-memory limiter per instance as a coarse safety net for the most sensitive routes (login).

### Key takeaways

- Rate limits cap the load each client can add during incidents.
- Put them before circuit breakers.
- The Redis limiter fails open; monitor Redis and protect the most sensitive routes twice.

---

## 3.11 Gateway-Level Load Shedding

**Learning objectives**

- Distinguish load shedding from rate limiting.
- Implement priority-based load shedding with a global filter.
- Understand adaptive concurrency limits.

### Load shedding vs rate limiting

| | Rate limiting | Load shedding |
| --- | --- | --- |
| Question | Is this client asking too much? | Is the system as a whole overloaded? |
| Scope | Per key (IP, user, partner) | Global, per instance or per route class |
| Trigger | Client exceeds its quota | Concurrency or latency exceeds capacity |
| Response | 429 | 503 + `Retry-After` |
| Example | One bot sends 500 req/s | A flash sale sends 10× normal traffic from many real users |

Rate limits do not help when a million legitimate users arrive at once, each within their quota. Load shedding rejects the excess **early and cheaply**, so the requests that are accepted still complete quickly. Without it, all requests slow down together and most time out, which is worse for everyone.

```mermaid
flowchart LR
    subgraph noshed["Without shedding: 2000 req/s, capacity 1000"]
        a1[All 2000 accepted] --> a2[Queues grow] --> a3[Latency 30 s<br/>most requests time out]
    end
    subgraph shed["With shedding"]
        b1[1000 accepted] --> b2[Latency stays 200 ms]
        b3[1000 rejected in 1 ms<br/>503 + Retry-After] --> b4[Clients back off]
    end
```

### Priority-based shedding

Not all requests are equal. When overloaded, shed optional work first:

| Priority | Routes | Shed when in-flight exceeds |
| --- | --- | --- |
| Critical | `/orders/**`, `/payments/**`, `/auth/**`, `/cart/**` | 95% of capacity |
| Normal | `/products/**`, `/users/**` | 80% |
| Low | `/recommendations/**`, `/reviews/**`, `/search/suggest/**` | 60% |

Mark routes with metadata:

```yaml
routes:
  - id: orders
    uri: lb://order-service
    predicates: [ "Path=/api/v1/orders/**" ]
    metadata:
      priority: critical
  - id: recommendations
    uri: lb://recommendation-service
    predicates: [ "Path=/api/v1/recommendations/**" ]
    metadata:
      priority: low
```

And shed in a global filter that runs right after routing and before any expensive work:

```java
package com.shopsphere.gateway.shedding;

@Component
public class LoadSheddingGlobalFilter implements GlobalFilter, Ordered {

    private final AtomicInteger inFlight = new AtomicInteger();
    private final int capacity;
    private final Counter shed;

    public LoadSheddingGlobalFilter(@Value("${shopsphere.gateway.max-in-flight:2000}") int capacity,
                                    MeterRegistry meters) {
        this.capacity = capacity;
        this.shed = meters.counter("shopsphere.gateway.shed");
        Gauge.builder("shopsphere.gateway.in_flight", inFlight, AtomicInteger::get).register(meters);
    }

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        Route route = exchange.getAttribute(ServerWebExchangeUtils.GATEWAY_ROUTE_ATTR);
        String priority = route != null ? (String) route.getMetadata().getOrDefault("priority", "normal") : "normal";
        int limit = switch (priority) {
            case "critical" -> (int) (capacity * 0.95);
            case "low" -> (int) (capacity * 0.60);
            default -> (int) (capacity * 0.80);
        };

        int current = inFlight.incrementAndGet();
        if (current > limit) {
            inFlight.decrementAndGet();
            shed.increment();
            ServerHttpResponse response = exchange.getResponse();
            response.setStatusCode(HttpStatus.SERVICE_UNAVAILABLE);
            response.getHeaders().set(HttpHeaders.RETRY_AFTER, "5");
            return response.setComplete();
        }
        return chain.filter(exchange).doFinally(signal -> inFlight.decrementAndGet());
    }

    @Override
    public int getOrder() {
        return 10_001;            // after RouteToRequestUrlFilter (route known), before load balancing
    }
}
```

The route attribute is set during handler mapping, before global filters run, so it is available here. `doFinally` decrements on success, error and client cancellation, so the counter never leaks.

**Choosing capacity.** Load-test one gateway instance with realistic backends, find the in-flight count where latency starts climbing sharply, and set capacity a little below it. Re-measure after major changes. Per-instance limits scale naturally as you add gateway instances.

### Adaptive concurrency limits

A fixed capacity goes stale as backends change. **Adaptive** limiters adjust the limit continuously from observed latency, in the spirit of TCP congestion control: when latency rises above the baseline, shrink the limit; when it is stable, grow it. Netflix's `concurrency-limits` library implements algorithms such as Gradient and Vegas, and Envoy's adaptive concurrency filter does the same at the proxy layer. Start with a fixed limit and priorities; move to adaptive limits when traffic and backends change often.

### Other shedding layers

| Layer | Mechanism |
| --- | --- |
| CDN / WAF | Bot filtering, request caps before traffic reaches you |
| Edge load balancer | Connection limits, queue limits |
| Gateway | Priority-based concurrency limits (above) |
| Services | Bulkheads, `@ConcurrencyLimit`, Tomcat `max-threads` and `accept-count` |
| Autoscaling | Adds capacity, but takes minutes: shedding covers the gap |

### Common mistakes

- Relying on autoscaling alone; it reacts in minutes, overload hurts in seconds.
- Shedding after expensive work (authentication calls, body parsing) instead of before.
- Shedding critical routes at the same threshold as optional ones.
- 503s without `Retry-After`, inviting immediate retries.

### Exercises

1. Implement the filter and load-test the gateway beyond capacity with k6. Compare p95 latency of accepted requests with and without shedding.
2. Verify that recommendations are shed first and orders last.
3. Chart `shopsphere_gateway_in_flight` and `shopsphere_gateway_shed_total` in Grafana.

### Key takeaways

- Load shedding rejects excess load early so accepted requests stay fast.
- Shed by priority: optional features first, checkout last.
- Fixed limits are a start; adaptive limits follow changing capacity.

---

## 3.12 Gateway Circuit Breaker Monitoring

**Learning objectives**

- Monitor gateway breakers, retries, timeouts, rate limits and shedding together.
- Build the gateway resilience dashboard and alerts.

### What to watch

| Signal | Metric |
| --- | --- |
| Breaker state per route | `resilience4j_circuitbreaker_state{application="api-gateway"}` |
| Calls rejected by open breakers | `resilience4j_circuitbreaker_not_permitted_calls_total` |
| Failure and slow-call rates | `resilience4j_circuitbreaker_failure_rate`, `_slow_call_rate` |
| Timeouts per route | `spring_cloud_gateway_requests_seconds_count{httpStatusCode="504"}` |
| Fallback responses | `X-Served-From` counts via a custom counter, or status codes per route |
| Rate-limited requests | `spring_cloud_gateway_requests_seconds_count{httpStatusCode="429"}` |
| Shed requests | `shopsphere_gateway_shed_total` |
| In-flight requests | `shopsphere_gateway_in_flight` |

### Dashboard: "Gateway resilience"

| Row | Panels |
| --- | --- |
| Protection status | Breaker state timeline per route; open breaker count |
| Rejections | Not-permitted calls/s by breaker; 429/s by route; shed/s |
| Errors | 5xx and 504 per route; failure rate per breaker |
| Load | In-flight vs capacity; requests/s by priority |
| Latency | p95 per route, with breaker-open periods visible as annotations |

### Alerts

```yaml
groups:
  - name: gateway-resilience
    rules:
      - alert: GatewayRouteBreakerOpen
        expr: max by (name) (resilience4j_circuitbreaker_state{application="api-gateway",state="open"}) == 1
        for: 2m
        labels: { severity: critical }
        annotations:
          summary: "Gateway breaker {{ $labels.name }} open: route is failing fast"

      - alert: GatewayShedding
        expr: sum(rate(shopsphere_gateway_shed_total[5m])) > 5
        for: 5m
        labels: { severity: warning }
        annotations:
          summary: "Gateway is shedding load: capacity reached"

      - alert: GatewayTimeoutsHigh
        expr: |
          sum by (routeId) (rate(spring_cloud_gateway_requests_seconds_count{httpStatusCode="504"}[5m]))
          / sum by (routeId) (rate(spring_cloud_gateway_requests_seconds_count[5m])) > 0.02
        for: 5m
        labels: { severity: warning }
        annotations:
          summary: "More than 2% of {{ $labels.routeId }} requests time out at the gateway"
```

### Key takeaways

- Watch breakers, timeouts, rate limits and shedding on one dashboard.
- Alert on open route breakers, sustained shedding and timeout ratios.

---

## 3.13 Testing Gateway Failure Scenarios

**Learning objectives**

- Write automated tests for gateway breakers, fallbacks, timeouts, retries and rate limits.
- Run load tests that prove shedding and breakers work under pressure.

### Integration tests with WireMock and WebTestClient

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT, properties = {
        "spring.cloud.config.enabled=false",
        "eureka.client.enabled=false",
        "spring.cloud.discovery.client.simple.instances.product-service[0].uri=${wiremock.server.baseUrl}",
        "resilience4j.circuitbreaker.instances.productsCB.minimum-number-of-calls=5",
        "resilience4j.circuitbreaker.instances.productsCB.sliding-window-size=10",
        "resilience4j.circuitbreaker.instances.productsCB.wait-duration-in-open-state=1s",
        "resilience4j.timelimiter.instances.productsCB.timeout-duration=1s"
})
@AutoConfigureWebTestClient
@EnableWireMock
class GatewayResilienceIT {

    @Autowired WebTestClient client;
    @Autowired ReactiveResilience4JCircuitBreakerFactory factory;

    @BeforeEach
    void reset() {
        factory.getCircuitBreakerRegistry().getAllCircuitBreakers().forEach(CircuitBreaker::reset);
        WireMock.reset();
    }

    @Test
    void openBreakerServesFallbackWithoutCallingBackend() {
        stubFor(get(urlPathMatching("/api/v1/products/.*")).willReturn(serviceUnavailable()));

        for (int i = 0; i < 5; i++) {
            client.get().uri("/api/v1/products/KB-100").exchange().expectStatus().is5xxServerError();
        }

        client.get().uri("/api/v1/products/KB-100").exchange()
              .expectStatus().isEqualTo(HttpStatus.SERVICE_UNAVAILABLE)
              .expectHeader().exists(HttpHeaders.RETRY_AFTER);
        verify(5, getRequestedFor(urlPathMatching("/api/v1/products/.*")));
    }

    @Test
    void slowBackendTimesOutWith504() {
        stubFor(get(urlPathMatching("/api/v1/products/.*")).willReturn(ok().withFixedDelay(3000)));
        client.get().uri("/api/v1/products/KB-100").exchange()
              .expectStatus().isEqualTo(HttpStatus.GATEWAY_TIMEOUT);
    }

    @Test
    void retriesOnceOnConnectionResetThenSucceeds() {
        stubFor(get("/api/v1/products/KB-100").inScenario("flaky").whenScenarioStateIs(STARTED)
                .willReturn(aResponse().withFault(Fault.CONNECTION_RESET_BY_PEER)).willSetStateTo("ok"));
        stubFor(get("/api/v1/products/KB-100").inScenario("flaky").whenScenarioStateIs("ok")
                .willReturn(okJson("{\"sku\":\"KB-100\"}")));

        client.get().uri("/api/v1/products/KB-100").exchange().expectStatus().isOk();
        verify(2, getRequestedFor(urlEqualTo("/api/v1/products/KB-100")));
    }
}
```

The routes from sections 3.4 and 3.8 come from an `application-test.yml` in the gateway's test resources, since Config Server is disabled. The products fallback looks up Redis, so run these tests with the Testcontainers Redis shown next: with an empty cache the fallback returns 503, and after seeding a cached product it returns 200 with `X-Served-From: gateway-cache`.

### Rate limiting with Testcontainers Redis

```java
@Container
@ServiceConnection
static RedisContainer redis = new RedisContainer(DockerImageName.parse("redis:7.4"));

@Test
void loginIsRateLimitedPerIp() {
    stubFor(post("/api/v1/auth/login").willReturn(okJson("{}")));
    List<HttpStatusCode> statuses = IntStream.range(0, 10)
            .mapToObj(i -> client.post().uri("/api/v1/auth/login").exchange().returnResult(Void.class).getStatus())
            .toList();
    assertThat(statuses).contains(HttpStatus.TOO_MANY_REQUESTS);
}
```

`RedisContainer` is from the `com.redis:testcontainers-redis` module; a `GenericContainer` on port 6379 with `@ServiceConnection(name = "redis")` works too.

### Load tests with k6

```javascript
// load/gateway-overload.js
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  scenarios: {
    browse:   { executor: 'constant-arrival-rate', rate: 800, timeUnit: '1s', duration: '3m',
                preAllocatedVUs: 400, exec: 'browse' },
    checkout: { executor: 'constant-arrival-rate', rate: 50,  timeUnit: '1s', duration: '3m',
                preAllocatedVUs: 100, exec: 'checkout' },
    recs:     { executor: 'constant-arrival-rate', rate: 600, timeUnit: '1s', duration: '3m',
                preAllocatedVUs: 400, exec: 'recs' },
  },
  thresholds: {
    'http_req_duration{scenario:checkout}': ['p(95)<1500'],          // checkout stays fast
    'http_req_failed{scenario:checkout}': ['rate<0.02'],             // and mostly succeeds
  },
};

export function browse()   { http.get(`${__ENV.BASE}/api/v1/products/KB-100`); }
export function recs()     { http.get(`${__ENV.BASE}/api/v1/recommendations/KB-100`); }
export function checkout() {
  const res = http.post(`${__ENV.BASE}/api/v1/orders`, JSON.stringify({ sku: 'KB-100', quantity: 1 }),
      { headers: { 'Content-Type': 'application/json', Authorization: `Bearer ${__ENV.TOKEN}`,
                   'Idempotency-Key': `${__VU}-${__ITER}` } });
  check(res, { 'order accepted': r => r.status === 201 });
}
```

Run it against a gateway configured with a capacity below the combined load. The thresholds encode the goal: checkout stays healthy while recommendations are shed.

### Scenario matrix

| Scenario | Inject | Expected gateway behavior | Verified by |
| --- | --- | --- | --- |
| Backend down | Stop Product Service | Breaker opens; fallback from cache or 503 + `Retry-After` | Integration test, dashboard |
| Backend slow | 3 s delay | 504 at route timeout; breaker opens on slow calls | Integration test |
| One instance dead | Kill 1 of 3 instances | Retries reach healthy instances; few errors | Load test |
| Intentional 503 from Order | Open Order's Payment breaker | `ordersCB` stays closed; clients get Order's message | Manual test |
| Abusive client | 100 login attempts/s from one IP | 429s for that IP only | Integration test |
| Flash crowd | 3× capacity | Low-priority routes shed; checkout p95 within target | k6 thresholds |
| Redis down | Stop Redis | Rate limiter fails open; alert fires | Manual test, alert |

### Key takeaways

- Test breakers, fallbacks, timeouts and retries with WireMock and WebTestClient, resetting breakers between tests.
- Test rate limits against real Redis with Testcontainers.
- Prove shedding and breakers under load with k6 thresholds tied to your goals.

---

# Part 4: Fault Tolerance Across Microservices

Parts 1 to 3 protected individual calls and the edge. This part looks at the system as a whole: how failures travel between services, how retries and breakers coordinate across layers, and how databases, message brokers, restarts and shutdowns fit in. It ends with chaos engineering and end-to-end testing, which is how you find out whether all of it works together.

## 4.1 Inter-Service Communication Failures

**Learning objectives**

- Classify a failed call by the phase in which it failed.
- Decide whether the downstream service could have processed it.
- Map client exceptions from each HTTP client to those phases.

### The phases of a call

```mermaid
sequenceDiagram
    participant O as Order Service
    participant N as Network
    participant P as Payment Service
    Note over O: Phase 1: before sending<br/>DNS, no instances, pool exhausted,<br/>connect refused/timeout, breaker open
    O->>N: request bytes
    N->>P: request delivered
    Note over P: Phase 2: processing<br/>(charge may happen here)
    P-->>N: response bytes
    Note over O,N: Phase 3: waiting for or reading the response<br/>read timeout, connection reset
    N-->>O: response
    Note over O: Phase 4: after receiving<br/>5xx, 4xx, malformed body
```

| Phase | Examples | Could Payment have processed it? | Safe to retry a non-idempotent call? |
| --- | --- | --- | --- |
| 1. Before sending | No instances, connect refused, connect timeout, breaker open, bulkhead full | **No** | Yes |
| 2–3. In flight | Read timeout, connection reset after sending, gateway 504 | **Unknown** | Only with an idempotency key |
| 4. Response received | 5xx | Usually no, but a 500 after a partial commit is possible | Only with an idempotency key |
| 4. Response received | 4xx | No (rejected) | No: the request is wrong |

The middle row is the hard one, and it is common: every timeout is an unknown outcome. That is why idempotency (section 4.7) and reconciliation (section 4.4) exist.

### Client exceptions by phase

| Client | Before sending | In flight | Error response |
| --- | --- | --- | --- |
| RestClient / RestTemplate | `ResourceAccessException` wrapping `ConnectException`, `UnknownHostException` | `ResourceAccessException` wrapping `SocketTimeoutException` / `HttpTimeoutException` | `HttpServerErrorException`, `HttpClientErrorException` |
| WebClient | `WebClientRequestException` (connect failures) | `WebClientRequestException`, `TimeoutException` (from `.timeout()`), `ReadTimeoutException` | `WebClientResponseException.*` |
| OpenFeign | `RetryableException` (I/O) | `RetryableException` (read timeout) | `FeignException.*`, or your `ErrorDecoder`'s exceptions |
| Load balancer | "No instances available" exception before any connection | | |
| Resilience4j | `CallNotPermittedException`, `BulkheadFullException`, `RequestNotPermitted` | `TimeoutException` (TimeLimiter) | |

`ResourceAccessException` covers both "connect refused" and "read timeout", which have very different meanings. Inspect the cause when the difference matters:

```java
static boolean definitelyNotSent(Throwable ex) {
    Throwable cause = ex instanceof ResourceAccessException rae ? rae.getCause() : ex;
    return cause instanceof ConnectException
            || cause instanceof UnknownHostException
            || cause instanceof CallNotPermittedException
            || cause instanceof BulkheadFullException
            || cause instanceof RequestNotPermitted;
}
```

Connect *timeouts* also mean nothing was sent, but some clients surface them as generic timeouts. When in doubt, treat the outcome as unknown.

### Key takeaways

- Classify failures by phase: before sending, in flight, or after a response.
- In-flight failures have unknown outcomes; plan for them on every write.
- Know which exception each client throws in each phase.

---

## 4.2 Synchronous vs Asynchronous Failure Handling

**Learning objectives**

- Explain temporal coupling and how asynchronous messaging removes it.
- Compare how failures behave in synchronous and asynchronous designs.
- Decide which ShopSphere interactions should be asynchronous.

### Temporal coupling

In a synchronous call, both services must be available **at the same moment**. If Notification is down when the order is placed, the call fails. In an asynchronous design, Order Service publishes an `OrderConfirmed` event to a broker; Notification processes it whenever it is available.

```mermaid
flowchart LR
    subgraph sync["Synchronous"]
        O1[Order] -->|HTTP, must answer now| N1[Notification]
        N1 -. down .-> X1[order step fails<br/>or needs a fallback]
    end
    subgraph async["Asynchronous"]
        O2[Order] -->|publish event| B[(Broker)]
        B -->|deliver when ready| N2[Notification]
        N2 -. down .-> X2[messages wait in the queue<br/>delivered on recovery]
    end
```

### How failures behave

| | Synchronous (HTTP) | Asynchronous (messaging) |
| --- | --- | --- |
| Downstream down | Immediate failure for the caller | Messages queue up; processed later |
| Downstream slow | Caller waits (bounded by timeouts) | Queue grows; caller unaffected |
| Failure surfaces as | Exceptions, status codes | Growing queue depth, consumer lag, dead letters |
| Retries | Caller's responsibility, while the user waits | Broker or consumer retries, without a waiting user |
| Ordering | Natural (one call at a time) | Must be designed (partitions, keys) |
| Duplicates | From caller retries | Normal: at-least-once delivery |
| Consistency | Immediate answer | Eventual |
| Debugging | Request/response, one trace | Traces across producer and consumer, queue inspection |
| New failure points | | Broker availability, publishing, poison messages |

### Choosing per interaction

| Interaction | Style | Why |
| --- | --- | --- |
| Order → Product (price) | Sync | Needed now to compute the total |
| Order → Inventory (reserve) | Sync | Customer needs to know now whether it is in stock |
| Order → Payment (charge) | Sync (or async with "pending" UX) | The customer waits for confirmation |
| Order → Notification (email) | **Async** | Nobody waits for the email; failures must not fail the order |
| Order → Analytics | **Async** | Fire and forget, high volume |
| Payment → Order (late PayFast confirmations) | **Async** | PayFast webhooks arrive later |

A useful rule: **if the user is not waiting for the result, make it asynchronous.**

### Publishing reliably: the outbox

Publishing an event after committing an order has a gap: if the process dies between the commit and the publish, the event is lost; if you publish first and the commit fails, you announced an order that does not exist. The **transactional outbox** closes the gap:

```mermaid
sequenceDiagram
    participant O as Order Service
    participant DB as Order DB
    participant R as Outbox relay
    participant B as Broker
    O->>DB: BEGIN; insert order; insert outbox row; COMMIT
    loop every second
        R->>DB: select unpublished outbox rows
        R->>B: publish (with publisher confirms)
        B-->>R: confirmed
        R->>DB: mark rows published
    end
```

```java
@Transactional
public Order markPaid(long orderId, String paymentId) {
    Order order = orders.findById(orderId).orElseThrow();
    order.markPaid(paymentId);
    outbox.save(OutboxMessage.of("order.confirmed", order.getId(),
            new OrderConfirmed(order.getId(), order.getUserId(), order.getTotal())));   // same transaction
    return order;
}
```

```java
@Component
public class OutboxRelay {

    private final OutboxRepository outbox;
    private final RabbitTemplate rabbit;

    // constructor omitted

    @Scheduled(fixedDelay = 1000)
    @SchedulerLock(name = "outbox-relay", lockAtMostFor = "PT30S")     // ShedLock: one instance at a time
    public void publish() {
        for (OutboxMessage m : outbox.findTop100ByPublishedAtIsNullOrderByIdAsc()) {
            CorrelationData confirm = new CorrelationData(String.valueOf(m.getId()));
            rabbit.convertAndSend("shop.events", m.getType(), m.getPayload(), msg -> {
                msg.getMessageProperties().setMessageId(String.valueOf(m.getId()));     // for consumer dedup
                return msg;
            }, confirm);
            try {
                if (confirm.getFuture().get(5, TimeUnit.SECONDS).ack()) {
                    outbox.markPublished(m.getId(), Instant.now());
                } else {
                    break;                                      // broker refused: try again next run
                }
            } catch (Exception ex) {
                break;                                          // broker unreachable: rows stay unpublished
            }
        }
    }
}
```

The relay may publish a message twice (it crashes after publishing but before marking). That is fine, because consumers are idempotent (section 4.7). Change data capture (Debezium) is an alternative relay that reads the database log instead of polling.

### Key takeaways

- Synchronous calls couple availability in time; messaging removes that coupling.
- Asynchronous designs move failures into queues, lag and dead letters, with eventual consistency.
- Make interactions asynchronous when no one is waiting; publish through an outbox.

---

## 4.3 Service-to-Service Resilience

**Learning objectives**

- Apply a standard resilience profile to every outbound dependency.
- Share defaults across services without coupling their releases.
- Review a service's dependencies systematically.

### The standard client

Every outbound dependency in ShopSphere gets the same five protections, tuned per dependency:

```mermaid
flowchart LR
    CALL[Business code] --> R["Retry<br/>transient, idempotent only,<br/>backoff + jitter"]
    R --> CB["Circuit breaker<br/>per dependency"]
    CB --> BH["Bulkhead<br/>per dependency"]
    BH --> T["Timeouts<br/>connect, read, pool acquire"]
    T --> HTTP["HTTP client<br/>own connection pool"]
    CB -. open / failed .-> FB["Fallback or<br/>clear exception"]
```

### Order Service's dependency profile

| Dependency | Connect / read timeout | Retries | Breaker (window, failure %, open) | Bulkhead | Fallback |
| --- | --- | --- | --- | --- | --- |
| user-service | 500 ms / 1 s | 2 | 50 calls, 50%, 20 s | 40 | None: fail the order |
| product-service | 500 ms / 1 s | 2 | 100 calls, 50%, 15 s | 60 | Cached product for display; never for pricing |
| inventory-service | 500 ms / 2 s | 2 (idempotent by order ID) | 50 calls, 50%, 20 s | 40 | Fail cleanly |
| payment-service | 500 ms / 3 s | 1 (idempotency key) | 50 calls, 40%, 30 s | 30 | Not attempted vs unknown (section 1.13) |
| notification (broker) | n/a | Broker and outbox | n/a | n/a | Outbox holds messages |

Write a table like this for every service. It is the most useful single page in a service's documentation during an incident.

### Sharing defaults

Put shared defaults in Config Server's `application.yml`, so every service gets them, and override per service:

```yaml
# config-repo/application.yml  (shared by every service)
resilience4j:
  circuitbreaker:
    configs:
      default:
        sliding-window-size: 50
        minimum-number-of-calls: 20
        failure-rate-threshold: 50
        slow-call-rate-threshold: 80
        wait-duration-in-open-state: 20s
        automatic-transition-from-open-to-half-open-enabled: true
        permitted-number-of-calls-in-half-open-state: 5
        register-health-indicator: true
        ignore-exceptions:
          - com.shopsphere.common.error.BusinessException
  retry:
    configs:
      default:
        max-attempts: 3
        wait-duration: 200ms
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2
        exponential-max-wait-duration: 1s
        ignore-exceptions:
          - com.shopsphere.common.error.BusinessException
          - io.github.resilience4j.circuitbreaker.CallNotPermittedException
          - io.github.resilience4j.bulkhead.BulkheadFullException
```

Share code through a small, stable library that every service may use but none must upgrade in lockstep: the `BusinessException` hierarchy, the event-logging `RegistryEventConsumer` (section 2.12), and error translation helpers.

```java
// shopsphere-resilience-starter: auto-configuration registered in
// META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
@AutoConfiguration
@ConditionalOnClass(CircuitBreakerRegistry.class)
public class ShopSphereResilienceAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean(name = "circuitBreakerEventConsumer")
    RegistryEventConsumer<CircuitBreaker> circuitBreakerEventConsumer() {
        return new LoggingCircuitBreakerEventConsumer();
    }
}
```

### Dependency review checklist

For each outbound call, answer:

1. What is the connect, read and overall timeout, and does it fit the caller's budget?
2. Is the operation idempotent? If not, is there an idempotency key?
3. Which failures are retried, how many times, with what backoff?
4. Which breaker protects it, and what does the user see when it opens?
5. Which bulkhead limits it, and what happens when full?
6. Is there a meaningful fallback, or a clear error?
7. Which metrics and alerts show its health?

### Key takeaways

- Every outbound dependency gets timeouts, retry, breaker, bulkhead and a fallback decision.
- Document the profile per dependency; it is the incident reference.
- Share defaults through Config Server and a small optional library.

---

## 4.4 Distributed Failure Handling

**Learning objectives**

- Model a multi-service workflow as a state machine with explicit failure states.
- Implement compensation and reconciliation for the checkout saga.
- Make recovery idempotent and safe to run on many instances.

### Checkout as a state machine

The microservices guide (section 8.9) implemented checkout as an orchestrated saga. Here are its states, including the failure states that make recovery possible:

```mermaid
stateDiagram-v2
    [*] --> PENDING: order saved
    PENDING --> STOCK_RESERVED: inventory reserved
    PENDING --> FAILED: out of stock / inventory unavailable
    STOCK_RESERVED --> PAID: payment succeeded
    STOCK_RESERVED --> COMPENSATING: payment failed (definitely)
    STOCK_RESERVED --> PAYMENT_UNKNOWN: payment outcome unknown
    PAYMENT_UNKNOWN --> PAID: reconciliation finds charge
    PAYMENT_UNKNOWN --> COMPENSATING: reconciliation finds no charge
    COMPENSATING --> FAILED: stock released
    PAID --> CONFIRMED: confirmation queued (outbox)
    CONFIRMED --> [*]
    FAILED --> [*]
```

Every state is persisted before the next step. If Order Service crashes, the database says exactly where each order stopped.

### Compensation that cannot be lost

```java
@Service
public class CheckoutCompensation {

    private final OrderStore store;
    private final InventoryGateway inventory;

    // constructor omitted

    public void compensate(long orderId, String reason) {
        store.transition(orderId, OrderStatus.COMPENSATING, reason);     // persisted first
        try {
            inventory.release(orderId);                                  // idempotent on Inventory's side
            store.transition(orderId, OrderStatus.FAILED, reason);
        } catch (RuntimeException ex) {
            // Leave the order in COMPENSATING; the reconciliation job will retry the release.
            log.warn("Compensation for order {} deferred: {}", orderId, ex.toString());
        }
    }
}
```

Inventory's `release` returns success if the reservation does not exist (microservices guide, section 6.7), so repeating it is safe.

### Reconciliation

A scheduled job finds orders stuck in intermediate states and drives them to a final one:

```java
package com.shopsphere.order.recovery;

@Component
public class CheckoutReconciler {

    private static final Logger log = LoggerFactory.getLogger(CheckoutReconciler.class);
    private final OrderRepository orders;
    private final PaymentClient payments;
    private final CheckoutCompensation compensation;
    private final OrderStore store;

    // constructor omitted

    @Scheduled(fixedDelayString = "${shopsphere.reconcile.interval:60s}")
    @SchedulerLock(name = "checkout-reconciler", lockAtMostFor = "PT5M", lockAtLeastFor = "PT30S")
    public void reconcile() {
        Instant cutoff = Instant.now().minus(Duration.ofMinutes(2));          // give in-flight checkouts time

        for (Order order : orders.findStuck(List.of(OrderStatus.PAYMENT_UNKNOWN, OrderStatus.STOCK_RESERVED), cutoff)) {
            try {
                Optional<PaymentDto> payment = payments.findByIdempotencyKey("order-" + order.getId());
                if (payment.isPresent() && payment.get().succeeded()) {
                    store.markPaid(order.getId(), payment.get().id());          // charge exists: complete the order
                } else if (payment.isEmpty() || payment.get().failed()) {
                    compensation.compensate(order.getId(), "reconciled: no successful payment");
                }
                // payment still processing: leave it for the next run
            } catch (RuntimeException ex) {
                log.warn("Reconciliation of order {} failed, will retry: {}", order.getId(), ex.toString());
            }
        }

        for (Order order : orders.findStuck(List.of(OrderStatus.COMPENSATING), cutoff)) {
            compensation.compensate(order.getId(), "compensation retry");
        }
    }
}
```

Key properties:

- **Runs on one instance at a time** (ShedLock, backed by a table in the order database). Without it, three Order instances reconcile the same orders concurrently.
- **Asks the source of truth.** Payment Service exposes lookup by idempotency key; the reconciler never guesses.
- **Leaves uncertain cases alone** until they become certain.
- **Idempotent.** Running it twice produces the same result.
- **Observable.** Add a gauge of orders per state and alert when any intermediate state holds orders older than, say, 15 minutes.

```promql
max(shopsphere_orders_by_status{status=~"PAYMENT_UNKNOWN|COMPENSATING|STOCK_RESERVED", age="over_15m"}) > 0
```

### Key takeaways

- Model workflows as persisted state machines with explicit failure states.
- Compensations must be idempotent and must survive being deferred.
- A reconciliation job, run on one instance, drives every stuck workflow to a final state using the source of truth.

---

## 4.5 Cascading Failure Prevention

**Learning objectives**

- Explain the mechanisms by which failures cascade.
- Apply the full set of defenses as a checklist.
- Design call graphs that limit cascades.

### How cascades happen

```mermaid
flowchart BT
    PF["PayFast slow"] --> PS["Payment threads all waiting"]
    PS --> OS["Order threads waiting on Payment"]
    OS --> GW["Gateway connections waiting on Order"]
    GW --> ALL["Product, cart, login slow too<br/>(shared gateway and thread pools)"]
    OS --> RET["Retries at each layer<br/>multiply load on Payment"]
    RET --> PS
    ALL --> USR["Users refresh: more load"]
    USR --> GW
```

Four mechanisms drive cascades:

| Mechanism | Description | Defense |
| --- | --- | --- |
| **Resource exhaustion** | Waiting on a slow dependency consumes threads, connections and memory upstream | Timeouts, bulkheads, circuit breakers |
| **Load amplification** | Retries and user refreshes multiply traffic | Retry budgets, backoff with jitter, rate limits |
| **Shared fate** | Unrelated features share pools, instances or a gateway | Bulkheads, separate pools, priority shedding |
| **Unhealthy-instance spirals** | Survivors absorb the load of failed instances and fail too | Load shedding, autoscaling, capacity headroom |

### The prevention checklist

1. **Timeouts on every call, decreasing with depth.** Gateway 10 s > Order's calls 3 s > Payment's call to PayFast 2.5 s.
2. **Circuit breakers per dependency**, so a failing dependency costs microseconds, not seconds.
3. **Bulkheads per dependency**, so one dependency cannot consume all threads or connections.
4. **Retry at one layer**, with backoff, jitter and a budget; never retry while the breaker is open.
5. **Load shedding** at the gateway and concurrency limits in services, so overload is rejected rather than queued.
6. **Asynchronous messaging** for anything nobody waits for.
7. **Shallow synchronous call graphs.** Each extra synchronous hop multiplies latency and failure probability.
8. **Graceful degradation**, so optional features turn off before critical ones suffer.
9. **Capacity headroom**: run at no more than 60–70% of measured capacity, so losing one instance of three does not overload the rest.
10. **Health checks that do not cascade**: readiness never depends on another service's health (section 4.9).

### Timeout budget by depth

```mermaid
flowchart LR
    C["Client 15 s"] --> G["Gateway route 10 s"]
    G --> O["Order: total work ≤ 8 s<br/>Payment call 3 s"]
    O --> P["Payment: PayFast call 2.5 s"]
    P --> F["PayFast"]
```

Each layer gives up **before** its caller does, so it can still return a meaningful answer (a compensated failure, a clear message) instead of being cut off mid-work.

### Shallow graphs

| Shape | Availability with 99.9% per service | Latency |
| --- | --- | --- |
| Gateway → A → B → C → D (chain of 4) | 99.6% | Sum of all four |
| Gateway → A, which calls B, C, D in parallel | 99.6% for the critical path, but optional calls can degrade | Max of the three |
| Gateway → A, which reads replicated data from events | ~99.9% | One hop |

Replicating the data a service needs (for example, Order keeping product names and prices it received through events) removes synchronous dependencies entirely, at the cost of eventual consistency.

### Key takeaways

- Cascades come from resource exhaustion, load amplification, shared fate and overloaded survivors.
- Defend with the full checklist, not one pattern.
- Keep timeouts decreasing by depth and synchronous graphs shallow.

---

## 4.6 Retry and Circuit Breaker Coordination

**Learning objectives**

- Predict behavior for each ordering of retry and circuit breaker.
- Configure them to cooperate.
- Budget retries across layers and time.

### Order of decorators

| Arrangement | What happens | Verdict |
| --- | --- | --- |
| **Retry outside breaker** (Resilience4j default) | Each attempt is a separate breaker call and is recorded. Once open, each attempt fails instantly with `CallNotPermittedException`. | **Recommended**, with Retry ignoring `CallNotPermittedException` |
| Retry inside breaker | The breaker sees one call per logical operation, however many attempts it took. Retries continue against a failing dependency even when it should be avoided. | Rarely what you want |

```mermaid
sequenceDiagram
    participant R as Retry (outer)
    participant CB as Breaker (inner)
    participant P as Payment
    R->>CB: attempt 1
    CB->>P: call
    P--xCB: 503 (recorded failure)
    CB--xR: failure
    Note over R: backoff 200 ms
    R->>CB: attempt 2
    Note over CB: failure rate crossed threshold: OPEN
    CB--xR: CallNotPermittedException
    Note over R: ignored exception: stop retrying,<br/>return to caller immediately
```

### Configuration that cooperates

```yaml
resilience4j:
  retry:
    instances:
      paymentService:
        max-attempts: 2
        wait-duration: 300ms
        retry-exceptions:
          - org.springframework.web.client.ResourceAccessException
          - org.springframework.web.client.HttpServerErrorException
        ignore-exceptions:
          - io.github.resilience4j.circuitbreaker.CallNotPermittedException   # do not retry an open breaker
          - io.github.resilience4j.bulkhead.BulkheadFullException            # do not queue more load
          - com.shopsphere.common.error.BusinessException
  circuitbreaker:
    instances:
      paymentService:
        minimum-number-of-calls: 20
        failure-rate-threshold: 40
```

Each attempt counts in the breaker's window, so a retry policy of 3 attempts fills the window three times faster during an outage. That is fine (the breaker opens sooner), but remember it when sizing `minimum-number-of-calls`.

### Retry budget across layers

ShopSphere's checkout retries are deliberately sparse:

| Layer | Retries | On what |
| --- | --- | --- |
| Browser / app | 0 automatic; user may retry with the same `Idempotency-Key` | |
| Gateway, orders route | 0 | `POST` is not retried at the edge |
| Order → Payment | 1 | 5xx and I/O errors, with idempotency key `order-{id}` |
| Payment → PayFast | 1 | Connection failures only, with PayFast's own idempotency key |

Worst case: one user action produces at most 2 × 2 = 4 calls to PayFast, all deduplicated by idempotency keys. Compare that with the 27 calls from section 1.6.

### Time budget

Retries must fit inside the caller's deadline:

```text
Order → Payment: 2 attempts × 3 s read timeout + 300 ms backoff = 6.3 s
Gateway orders route timeout: 10 s                                 → fits, with ~3.7 s for Order's other work
```

If a TimeLimiter wraps the decorated call (for async methods, or via Spring Cloud CircuitBreaker), it must be at least this total, or it cancels the retry sequence.

### Key takeaways

- Keep Retry outside the breaker and make it ignore `CallNotPermittedException` and `BulkheadFullException`.
- Budget retries across all layers; most layers should retry nothing for writes.
- Total retry time must fit inside the caller's deadline and any TimeLimiter.

---

## 4.7 Idempotency in Retry Operations

**Learning objectives**

- Define idempotency and know which HTTP methods provide it.
- Implement idempotency keys for Payment Service, including concurrency handling.
- Make message consumers idempotent.

### Definitions

An operation is **idempotent** if performing it several times has the same effect as performing it once. Retries are only safe for idempotent operations.

| HTTP method | Idempotent by definition | Notes |
| --- | --- | --- |
| GET, HEAD, OPTIONS | Yes | Must have no side effects |
| PUT | Yes | Replaces a resource with the same state |
| DELETE | Yes | Deleting twice leaves it deleted (the second may return 404) |
| POST | **No** | Creates or triggers something each time |
| PATCH | Not necessarily | Depends on the patch semantics |

"Idempotent by definition" only holds if the implementation honors it. A `PUT /stock/KB-100 {"delta": -1}` is not idempotent, whatever the method says.

### Making POST idempotent with keys

The client generates a unique **idempotency key** per logical operation and sends it with every attempt. The server records the key with the result, and returns the stored result for repeats.

```mermaid
sequenceDiagram
    participant O as Order Service
    participant P as Payment Service
    participant DB as payments DB
    O->>P: POST /payments, Idempotency-Key: order-42
    P->>DB: insert key (IN_PROGRESS), unique constraint
    P->>P: charge via PayFast
    P->>DB: store response, status COMPLETED
    P--xO: (response lost: timeout)
    O->>P: POST /payments, Idempotency-Key: order-42 (retry)
    P->>DB: key exists, COMPLETED, same request hash
    P-->>O: stored 201 response (no second charge)
```

### Implementation in Payment Service

```sql
-- V3__idempotency_keys.sql
create table idempotency_keys (
    idempotency_key  varchar(100) primary key,
    request_hash     char(64)     not null,          -- SHA-256 of the canonical request body
    status           varchar(20)  not null,          -- IN_PROGRESS | COMPLETED
    response_status  int,
    response_body    text,
    created_at       timestamp    not null,
    updated_at       timestamp    not null
);
create index idx_idem_created on idempotency_keys (created_at);
```

```java
package com.shopsphere.payment.idempotency;

@Service
public class IdempotencyService {

    private final JdbcTemplate jdbc;

    public IdempotencyService(JdbcTemplate jdbc) { this.jdbc = jdbc; }

    /** Returns empty if the caller should proceed; otherwise the stored outcome to replay. */
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public Optional<StoredResponse> begin(String key, String requestHash) {
        try {
            jdbc.update("""
                insert into idempotency_keys (idempotency_key, request_hash, status, created_at, updated_at)
                values (?, ?, 'IN_PROGRESS', now(), now())""", key, requestHash);
            return Optional.empty();                                          // first time: proceed
        } catch (DuplicateKeyException exists) {
            Map<String, Object> row = jdbc.queryForMap(
                    "select request_hash, status, response_status, response_body from idempotency_keys where idempotency_key = ?",
                    key);
            if (!requestHash.equals(row.get("request_hash"))) {
                throw new IdempotencyKeyReuseException(key);                  // 422: same key, different request
            }
            if ("IN_PROGRESS".equals(row.get("status"))) {
                throw new RequestInProgressException(key);                    // 409 + Retry-After: concurrent duplicate
            }
            return Optional.of(new StoredResponse((Integer) row.get("response_status"), (String) row.get("response_body")));
        }
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void complete(String key, int status, String body) {
        jdbc.update("""
            update idempotency_keys set status = 'COMPLETED', response_status = ?, response_body = ?, updated_at = now()
            where idempotency_key = ?""", status, body, key);
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void abandon(String key) {
        jdbc.update("delete from idempotency_keys where idempotency_key = ? and status = 'IN_PROGRESS'", key);
    }
}
```

```java
@RestController
@RequestMapping("/api/v1/payments")
public class PaymentController {

    private final IdempotencyService idempotency;
    private final PaymentService payments;
    private final ObjectMapper mapper;

    // constructor omitted

    @PostMapping
    public ResponseEntity<String> charge(@RequestHeader("Idempotency-Key") @NotBlank String key,
                                         @Valid @RequestBody ChargeRequest request) {
        String hash = sha256(mapper.writeValueAsString(request));
        Optional<StoredResponse> stored = idempotency.begin(key, hash);
        if (stored.isPresent()) {
            return ResponseEntity.status(stored.get().status())
                    .header("Idempotent-Replayed", "true")
                    .contentType(MediaType.APPLICATION_JSON)
                    .body(stored.get().body());
        }
        try {
            PaymentDto payment = payments.charge(request, key);              // passes the key on to PayFast too
            String body = mapper.writeValueAsString(payment);
            idempotency.complete(key, 201, body);
            return ResponseEntity.status(HttpStatus.CREATED).contentType(MediaType.APPLICATION_JSON).body(body);
        } catch (PaymentDeclinedException declined) {
            String body = problemJson(declined);
            idempotency.complete(key, 402, body);                            // business outcome: also replayable
            return ResponseEntity.status(402).contentType(MediaType.APPLICATION_PROBLEM_JSON).body(body);
        } catch (RuntimeException technical) {
            idempotency.abandon(key);                                        // allow a later retry to try again
            throw technical;
        }
    }
}
```

Design decisions:

| Decision | Choice and reason |
| --- | --- |
| Concurrency | The primary key makes the insert atomic: two simultaneous requests cannot both proceed |
| Same key, different body | 422: the client has a bug; never return the other request's result |
| Duplicate while in progress | 409 with `Retry-After`; the client retries later and gets the stored result |
| Business outcomes (declined) | Stored and replayed: retrying a declined charge should not charge |
| Technical failures | Key removed so a retry can attempt again; PayFast's own key prevents a double charge if the first attempt actually reached it |
| Stuck `IN_PROGRESS` rows (crash mid-request) | A cleanup job treats rows older than a few minutes as abandoned, after checking PayFast for the outcome |
| Retention | Delete keys older than 24 to 72 hours, longer than any client would retry |

### Natural idempotency

Sometimes a business key already makes an operation idempotent, without a separate table:

- Inventory reservations are unique per `order_id` (microservices guide, section 6.7).
- `INSERT ... ON CONFLICT DO NOTHING` on a unique business column.
- Conditional updates: `update orders set status = 'PAID' where id = ? and status = 'STOCK_RESERVED'`.

### Idempotent consumers

Brokers deliver at least once, so consumers will see duplicates. Record processed message IDs in the **same transaction** as the side effect:

```java
@RabbitListener(queues = "notifications.order-confirmed")
@Transactional
public void onOrderConfirmed(OrderConfirmed event, @Header(AmqpHeaders.MESSAGE_ID) String messageId) {
    int inserted = jdbc.update(
            "insert into processed_messages (message_id, processed_at) values (?, now()) on conflict do nothing",
            messageId);
    if (inserted == 0) {
        return;                                           // duplicate: already handled
    }
    notifications.createOrderConfirmation(event);         // same transaction as the dedup record
}
```

`ON CONFLICT DO NOTHING` is PostgreSQL syntax; Notification Service uses MongoDB in ShopSphere, where the equivalent is a unique index on `messageId` and treating a duplicate-key error as "already processed". Sending the email itself is an external side effect that cannot join the transaction; record the send with a unique key per notification, and accept that a crash between sending and recording can, rarely, send twice.

### Key takeaways

- Retries are safe only for idempotent operations; POST needs idempotency keys.
- Store key, request hash, status and response; handle concurrent duplicates and key reuse explicitly.
- Prefer natural idempotency where a business key exists, and make every consumer idempotent.

---

## 4.8 Distributed Rate Limiting

**Learning objectives**

- Explain why per-instance limiters fail when you scale out.
- Implement a shared token bucket in Redis for an outbound quota.
- Choose between fail-open and fail-closed behavior.

### The problem with local limits

PayFast allows 100 requests per second for ShopSphere's account. Section 1.10 gave each Payment instance 30 per second. With three instances, the total is 90. Then autoscaling adds two more instances during a sale: the total becomes 150, PayFast returns 429s, and charges fail.

```mermaid
flowchart LR
    subgraph local["Per-instance limiters"]
        P1[payment #1<br/>30/s] --> F1[PayFast]
        P2[payment #2<br/>30/s] --> F1
        P3[payment #3<br/>30/s] --> F1
        P4[payment #4<br/>30/s] --> F1
        P5[payment #5<br/>30/s] --> F1
        F1 --> E1["150/s > 100/s quota: 429s"]
    end
    subgraph shared["Shared limiter in Redis"]
        Q1[payment #1] --> R[(Redis bucket<br/>95/s total)]
        Q2[payment #2] --> R
        Q3[payment #N] --> R
        R --> F2[PayFast ≤ 95/s]
    end
```

### Options

| Approach | Accuracy | Cost | When |
| --- | --- | --- | --- |
| Static share: quota / instance count | Breaks on scaling | None | Fixed instance count |
| Dynamic share: quota / instances from Eureka | Approximate; lags during scaling | Low | Moderate accuracy needs |
| **Shared bucket in Redis** | Accurate across instances | One Redis round trip per call | External quotas, strict limits |
| Library (Bucket4j with a Redis or JCache backend) | Accurate | Dependency | When you want a maintained implementation |
| Gateway or egress proxy enforcing it | Accurate | Infrastructure | All outbound traffic already goes through a proxy |

### A shared token bucket in Redis

A Lua script runs atomically inside Redis, so concurrent instances cannot over-consume:

```lua
-- src/main/resources/ratelimit/token_bucket.lua
-- KEYS[1]: bucket key   ARGV[1]: refill rate (tokens/s)   ARGV[2]: capacity   ARGV[3]: tokens requested
local rate      = tonumber(ARGV[1])
local capacity  = tonumber(ARGV[2])
local requested = tonumber(ARGV[3])

local t   = redis.call('TIME')                              -- Redis clock: no skew between instances
local now = tonumber(t[1]) * 1000 + math.floor(tonumber(t[2]) / 1000)

local state  = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(state[1])
local ts     = tonumber(state[2])
if tokens == nil then
  tokens = capacity
  ts = now
end

tokens = math.min(capacity, tokens + math.max(0, now - ts) * rate / 1000)

local allowed = 0
if tokens >= requested then
  tokens = tokens - requested
  allowed = 1
end

redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', now)
redis.call('PEXPIRE', KEYS[1], math.ceil(capacity / rate * 1000) * 2)
return allowed
```

```java
package com.shopsphere.payment.ratelimit;

@Component
public class RedisTokenBucket {

    private static final Logger log = LoggerFactory.getLogger(RedisTokenBucket.class);
    private final StringRedisTemplate redis;
    private final RedisScript<Long> script;
    private final Counter redisErrors;

    public RedisTokenBucket(StringRedisTemplate redis, MeterRegistry meters) {
        this.redis = redis;
        this.script = RedisScript.of(new ClassPathResource("ratelimit/token_bucket.lua"), Long.class);
        this.redisErrors = meters.counter("shopsphere.ratelimit.redis.errors");
    }

    /** @return true if the call may proceed */
    public boolean tryAcquire(String bucket, double ratePerSecond, int capacity, FailureMode onRedisError) {
        try {
            Long allowed = redis.execute(script, List.of("ratelimit:" + bucket),
                    String.valueOf(ratePerSecond), String.valueOf(capacity), "1");
            return allowed != null && allowed == 1L;
        } catch (DataAccessException ex) {
            redisErrors.increment();
            log.warn("Rate limiter unavailable for {}: {}", bucket, ex.toString());
            return onRedisError == FailureMode.OPEN;
        }
    }

    public enum FailureMode { OPEN, CLOSED }
}
```

```java
@Component
public class PayFastClient {

    private final RestClient rest;
    private final RedisTokenBucket bucket;
    private final io.github.resilience4j.ratelimiter.RateLimiter localFallbackLimiter;   // 20/s per instance

    // constructor omitted

    @CircuitBreaker(name = "payFast")
    @Retry(name = "payFast")
    public PayFastChargeResponse charge(String key, PayFastChargeRequest request) {
        boolean allowed = bucket.tryAcquire("payfast", 95, 95, RedisTokenBucket.FailureMode.CLOSED)
                || localFallbackLimiter.acquirePermission();          // Redis down: fall back to a safe local share
        if (!allowed) {
            throw new ServiceBusyException("payfast");                // 503 + Retry-After upstream
        }
        return rest.post().uri("/v2/charges").header("Idempotency-Key", key)
                .body(request).retrieve().body(PayFastChargeResponse.class);
    }
}
```

Configure `ServiceBusyException` as ignored by the `payFast` breaker and not retried: being over quota is not PayFast failing.

### Fail open or fail closed

| Mode | When Redis is unavailable | Choose for |
| --- | --- | --- |
| Fail open | Allow all calls | Inbound protection where availability matters more (gateway limits) |
| Fail closed | Reject all calls | Hard external quotas with penalties |
| **Fail to a local limit** | Each instance enforces a conservative share | Most outbound quotas: degraded but safe |

The PayFast client above uses the third option: if Redis is down, each instance falls back to 20 per second, which stays under the quota for up to four instances.

### Key takeaways

- Per-instance limits multiply as you scale; shared quotas need shared state.
- A Lua token bucket in Redis is atomic and uses Redis's clock.
- Decide explicitly what happens when Redis fails; a conservative local limit is often best.

---

## 4.9 Health Checks and Readiness Probes

**Learning objectives**

- Design health checks that support fault tolerance instead of undermining it.
- Decide which dependencies belong in readiness.
- Avoid health checks that cascade failures.

The observability guide (section 9) covered health indicators, groups and probes. This section is about the fault-tolerance decisions.

### Liveness, readiness and startup, from a resilience view

| Probe | Failure action | Resilience rule |
| --- | --- | --- |
| Liveness | Restart the container | Only internal, unrecoverable states. Never dependencies. |
| Readiness | Stop routing traffic to this instance | Only **hard, local** dependencies (this service's own database). Never other services. |
| Startup | Wait, then restart if it never starts | Generous budget, so slow starts are not killed |

### The cascading readiness anti-pattern

```mermaid
flowchart LR
    PAY["Payment Service<br/>unhealthy"] --> ORD["Order readiness checks Payment<br/>→ every Order instance unready"]
    ORD --> GW["Gateway readiness checks Order<br/>→ every gateway instance unready"]
    GW --> OUT["Whole shop offline,<br/>including browsing"]
```

If readiness included downstream services, a Payment outage would remove every Order instance from the load balancer, and then possibly every gateway instance. Instead:

- Order stays ready, and its **circuit breaker** handles Payment's absence with a clear 503 for checkout.
- Browsing, carts and order history keep working.

### What goes where

| Check | Liveness | Readiness | Neither (metrics and alerts) |
| --- | --- | --- | --- |
| Application state (deadlock detection, fatal init) | Yes | Yes | |
| Own database | No | Yes | |
| Own cache, if the service cannot work without it | No | Yes | |
| Other ShopSphere services | No | **No** | Yes, through breaker metrics |
| External APIs (PayFast) | No | **No** | Yes |
| Circuit breaker states | No | **No** | Yes |
| Message broker (consumer service) | No | Debatable: no for producers using an outbox | Yes |

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true
      group:
        liveness:
          include: livenessState
        readiness:
          include: readinessState, db
resilience4j:
  circuitbreaker:
    configs:
      default:
        register-health-indicator: true      # visible in /actuator/health details
        allow-health-indicator-to-fail: false   # an open breaker does not turn the app DOWN
```

### Readiness as a fault-tolerance tool

Readiness is also a lever you control:

- **During startup**, Boot reports `REFUSING_TRAFFIC` until the application is ready, so cold instances do not receive traffic (section 4.10 shows warm-up).
- **During shutdown**, Boot flips readiness back to `REFUSING_TRAFFIC` so the load balancer drains the instance (section 4.14).
- **During overload or maintenance**, publish `ReadinessState.REFUSING_TRAFFIC` from code to take one instance out of rotation without killing it.

### Key takeaways

- Liveness: internal state only. Readiness: own hard dependencies only.
- Never put other services, external APIs or breaker states into readiness.
- Use readiness deliberately for startup, shutdown and manual draining.

---

## 4.10 Service Recovery and Auto-Restart

**Learning objectives**

- Configure restart policies in Docker and Kubernetes.
- Make the JVM fail fast on unrecoverable states.
- Warm instances up before they take traffic after a restart.

### Restart policies

**Docker Compose:**

| Policy | Restarts when | Use |
| --- | --- | --- |
| `no` (default) | Never | One-off tasks |
| `on-failure[:max]` | The process exits non-zero | Jobs that should retry a few times |
| `always` | Always, including after daemon restart | Rarely; restarts even deliberately stopped containers on daemon restart |
| `unless-stopped` | Always, unless you stopped it | **Long-running services** |

```yaml
services:
  inventory-service:
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "curl -fs http://localhost:8083/actuator/health/liveness || exit 1"]
      interval: 10s
      retries: 3
```

Plain Docker restarts a container when its **process exits**, not when its health check fails; an unhealthy but running container is only marked unhealthy. Kubernetes liveness probes, Docker Swarm, or an orchestrator act on health. That is one reason the JVM should exit on fatal states, below.

**Kubernetes** restarts containers according to the pod's `restartPolicy` (`Always` for Deployments) and on liveness failures. Repeated crashes enter **CrashLoopBackOff**: the delay between restarts grows exponentially (starting at 10 seconds and capped at 5 minutes), which stops a broken instance from hammering its dependencies on every restart.

### Fail fast on fatal states

A JVM that is out of memory may limp along, failing requests at random. Exit instead, and let the platform restart a clean process:

```dockerfile
ENTRYPOINT ["java",
  "-XX:MaxRAMPercentage=75",
  "-XX:+ExitOnOutOfMemoryError",
  "-XX:+HeapDumpOnOutOfMemoryError",
  "-XX:HeapDumpPath=/tmp/heapdump.hprof",
  "-jar", "application.jar"]
```

Mount `/tmp` to a volume if you want to keep heap dumps after restart; delete them afterwards, because they contain secrets and personal data.

### Recovery without a stampede

A restarted instance is cold: JIT not optimized, caches empty, connection pools not filled. If it receives full traffic immediately, its first minute is slow, and if many instances restart together, the database receives a burst of connection attempts.

| Problem | Mitigation |
| --- | --- |
| Cold JIT and caches | Warm up before readiness (below) |
| Connection storm | Hikari `minimum-idle` modest; stagger restarts; `initialization-fail-timeout` behavior chosen deliberately (section 4.11) |
| Full traffic at once | Load balancer slow start (Nginx Plus, Envoy, AWS ALB support it); readiness after warm-up |
| Many instances restart together | Rolling restarts with `maxUnavailable` limits; PodDisruptionBudgets |
| Crash loops hammering dependencies | CrashLoopBackOff (Kubernetes), `on-failure:5` (Docker) |

**Warm-up before readiness.** Boot reports readiness `ACCEPTING_TRAFFIC` only after the application is ready, which is after all `ApplicationRunner` beans have finished. Warm-up code in a runner therefore delays traffic automatically:

```java
@Component
public class ProductCacheWarmup implements ApplicationRunner {

    private static final Logger log = LoggerFactory.getLogger(ProductCacheWarmup.class);
    private final ProductService products;

    public ProductCacheWarmup(ProductService products) { this.products = products; }

    @Override
    public void run(ApplicationArguments args) {
        long start = System.currentTimeMillis();
        try {
            products.topSellers(200).forEach(p -> products.getBySku(p.getSku()));   // fill caches, exercise hot paths
        } catch (RuntimeException ex) {
            log.warn("Warm-up incomplete, continuing: {}", ex.toString());           // never block startup forever
        }
        log.info("Warm-up finished in {} ms", System.currentTimeMillis() - start);
    }
}
```

Keep warm-up bounded (a time limit) and never let it fail startup; the startup probe budget must cover it.

### Self-healing in the registry

When an instance crashes, Eureka evicts it after missed heartbeats (microservices guide, section 9), and callers' retries reach other instances. When it comes back, it registers again. Combined with readiness, restart policies and breakers, most single-instance failures heal without a human.

### Key takeaways

- Use `unless-stopped` in Compose and rely on Kubernetes restarts with CrashLoopBackOff.
- Exit the JVM on out-of-memory errors rather than limping.
- Warm up before readiness, and avoid synchronized restarts.

---

## 4.11 Fault Tolerance in Database Connections

**Learning objectives**

- Configure HikariCP for failure scenarios: outages, failovers and slow queries.
- Retry transient database errors correctly, outside the transaction.
- Decide how services behave when the database is down at startup.

### HikariCP settings that matter for failures

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 10
      minimum-idle: 5
      connection-timeout: 2000         # wait at most 2 s for a pooled connection (default 30 s)
      validation-timeout: 1000         # connection liveness check
      max-lifetime: 1500000            # 25 min: below any DB, proxy or firewall idle cutoff
      keepalive-time: 300000           # 5 min: keep idle connections alive through proxies
      idle-timeout: 600000
      initialization-fail-timeout: 1   # see "database down at startup"
      leak-detection-threshold: 20000  # log connections held for > 20 s
```

| Setting | Failure it addresses |
| --- | --- |
| `connection-timeout` | Pool exhausted: fail in 2 s instead of 30 s, so threads are not tied up |
| `max-lifetime` | Connections silently dropped by firewalls, proxies or failovers; recycle before that |
| `keepalive-time` | Idle connections killed by network devices |
| `validation-timeout` | Broken connections detected quickly |
| `leak-detection-threshold` | Code that holds connections too long (a remote call inside a transaction) |
| `maximum-pool-size` | Bounded concurrency against the database: a bulkhead |

### Transient errors

Some database errors succeed on retry:

| Error | Spring exception | Retry? |
| --- | --- | --- |
| Deadlock | `CannotAcquireLockException`, `PessimisticLockingFailureException` | Yes |
| Serialization failure (SERIALIZABLE isolation) | `CannotSerializeTransactionException` | Yes |
| Optimistic lock conflict (`@Version`) | `ObjectOptimisticLockingFailureException` | Yes, re-reading the entity |
| Connection lost during failover | `TransientDataAccessResourceException`, `CannotGetJdbcConnectionException` | Yes, with backoff |
| Query timeout | `QueryTimeoutException` | Usually no: likely to time out again |
| Constraint violation | `DataIntegrityViolationException` | No |

Most transient errors are subclasses of `TransientDataAccessException`. **Retry the whole transaction**, never just the failed statement, and put the retry **outside** the transactional method, on a different bean:

```java
@Service
public class ReservationFacade {

    private final ReservationService reservations;        // has the @Transactional method

    public ReservationFacade(ReservationService reservations) { this.reservations = reservations; }

    @Retryable(includes = { TransientDataAccessException.class, ObjectOptimisticLockingFailureException.class },
               maxRetries = 3, delay = 50, multiplier = 2, jitter = 25)
    public Reservation reserve(ReserveStockRequest request) {
        return reservations.reserve(request);             // each attempt is a fresh transaction
    }
}
```

If `@Retryable` and `@Transactional` were on the same method, the retry might run inside the transaction that already failed and was marked rollback-only, depending on proxy ordering. Separate beans make the order unambiguous.

### Database down at startup

| `initialization-fail-timeout` | Behavior | Choose when |
| --- | --- | --- |
| `1` (default) | Startup fails immediately if no connection can be made | Orchestrated environments: the platform restarts the container with backoff until the database is up |
| `-1` | Startup continues without a connection; the pool connects when it can | You want the instance up (logs, metrics, health), unready until the database returns |

With `-1`, keep `db` in the readiness group so the instance receives no traffic until the database is reachable. Flyway migrations at startup need a database, so they run when the first connection succeeds; with Flyway enabled, a down database still fails startup.

### Failover and replicas

- **Primary failover** (managed PostgreSQL, MySQL with a proxy): connections to the old primary break. `max-lifetime`, validation and transient-error retries let the pool recover within seconds.
- **Read replicas** can serve reads when the primary is overloaded. Route with `AbstractRoutingDataSource` and `@Transactional(readOnly = true)`; read-your-own-writes needs care because replicas lag.
- **Circuit breakers on the database** are rarely needed: the pool size is already a bulkhead, and `connection-timeout` makes failures fast. Use a breaker for a secondary, optional database (an analytics store), not the primary one.

### Key takeaways

- Short connection timeouts, lifetimes below network cutoffs, keepalives and leak detection make the pool resilient.
- Retry transient errors by re-running the whole transaction from a separate bean.
- Choose deliberately between failing fast and starting unready when the database is down.

---

## 4.12 Message Queue Failure Handling

**Learning objectives**

- Identify failure points in producers, brokers and consumers.
- Configure reliable publishing and consuming with RabbitMQ and Kafka.
- Classify consumer errors as retryable or not.

### Where messaging fails

```mermaid
flowchart LR
    P[Producer] -->|"1. publish fails /<br/>lost before broker confirms"| B[(Broker)]
    B -->|"2. broker down /<br/>disk full"| B
    B -->|"3. delivered"| C[Consumer]
    C -->|"4. processing fails:<br/>transient or poison"| C
    C -->|"5. crash after processing,<br/>before ack: redelivery"| B
```

| Point | Risk | Defense |
| --- | --- | --- |
| 1. Publish | Message lost | Publisher confirms (RabbitMQ) / `acks=all` (Kafka); outbox |
| 2. Broker | Unavailable | Clustered broker; outbox keeps messages until it returns |
| 3. Delivery | Duplicate delivery | Idempotent consumers (section 4.7) |
| 4. Processing | Transient failure; poison message | Bounded retries with backoff; dead letter queue (section 4.13) |
| 5. Acknowledgement | Redelivery after crash | Acknowledge after processing; idempotency |

### RabbitMQ (Spring AMQP)

```yaml
spring:
  rabbitmq:
    host: rabbitmq
    publisher-confirm-type: correlated     # broker confirms each publish
    publisher-returns: true                # unroutable messages are returned, not dropped
    template:
      mandatory: true
    listener:
      simple:
        acknowledge-mode: auto             # ack after the listener returns, nack on exception
        prefetch: 20                       # limit unacked messages per consumer: backpressure
        concurrency: 2
        max-concurrency: 8
        default-requeue-rejected: false    # failed messages go to the DLQ, not back to the queue head
        retry:
          enabled: true                    # in-process retries before giving up
          max-attempts: 4
          initial-interval: 1s
          multiplier: 2
          max-interval: 10s
```

```java
@Component
public class OrderConfirmedListener {

    private final NotificationService notifications;

    public OrderConfirmedListener(NotificationService notifications) { this.notifications = notifications; }

    @RabbitListener(queues = "notifications.order-confirmed")
    public void handle(OrderConfirmed event, @Header(AmqpHeaders.MESSAGE_ID) String messageId) {
        try {
            notifications.sendOrderConfirmation(messageId, event);          // idempotent by messageId
        } catch (InvalidEmailAddressException poison) {
            throw new AmqpRejectAndDontRequeueException("Non-retryable: " + poison.getMessage(), poison);
        }
    }
}
```

`AmqpRejectAndDontRequeueException` skips the remaining retries and sends the message straight to the dead letter queue. Transient exceptions are retried up to `max-attempts`, then rejected without requeue, which also dead-letters them.

In-process retries block the consumer thread during backoff and lose their state if the instance restarts. For long backoffs, use delayed retry queues instead (section 4.13).

### Kafka (Spring for Apache Kafka)

```yaml
spring:
  kafka:
    producer:
      acks: all                            # all in-sync replicas must confirm
      properties:
        enable.idempotence: true           # no duplicates from producer retries
        delivery.timeout.ms: 120000
    consumer:
      enable-auto-commit: false            # Spring commits offsets after processing
      auto-offset-reset: earliest
      max-poll-records: 50
    listener:
      ack-mode: record
```

```java
@Configuration
public class KafkaErrorHandling {

    @Bean
    DefaultErrorHandler kafkaErrorHandler(KafkaTemplate<Object, Object> template) {
        DeadLetterPublishingRecoverer toDlt = new DeadLetterPublishingRecoverer(template);   // publishes to <topic>.DLT
        ExponentialBackOffWithMaxRetries backOff = new ExponentialBackOffWithMaxRetries(3);
        backOff.setInitialInterval(1000);
        backOff.setMultiplier(2.0);
        backOff.setMaxInterval(10000);
        DefaultErrorHandler handler = new DefaultErrorHandler(toDlt, backOff);
        handler.addNotRetryableExceptions(InvalidEmailAddressException.class,
                                          DeserializationException.class);          // poison: straight to DLT
        return handler;
    }
}
```

Spring Boot wires a single `CommonErrorHandler` bean into the auto-configured listener container factory. Kafka preserves order within a partition, so a message being retried blocks the messages behind it in that partition; for long backoffs, Spring Kafka's `@RetryableTopic` moves retries to separate retry topics without blocking.

### Error classification

| Error | Example | Action |
| --- | --- | --- |
| Transient | Email provider timeout, database deadlock | Retry with backoff |
| Poison (permanent) | Malformed JSON, invalid email address, unknown event version | No retry: dead letter immediately |
| Bug | `NullPointerException` in the consumer | Dead letter; fix the code; replay |
| Downstream outage | Email provider down for an hour | Pause the consumer, or let messages go to a delayed retry queue |

### Key takeaways

- Confirm publishes, acknowledge after processing, and make consumers idempotent.
- Bound in-process retries; classify poison messages and dead-letter them immediately.
- RabbitMQ: confirms, prefetch, retry then reject. Kafka: `acks=all`, idempotent producer, `DefaultErrorHandler` with a dead-letter recoverer.

---

## 4.13 Dead Letter Queues (DLQ)

**Learning objectives**

- Explain the role of a dead letter queue and delayed retry queues.
- Configure DLQs for RabbitMQ and Kafka.
- Operate a DLQ: alert, inspect, replay and park.

### What a DLQ is

A **dead letter queue** holds messages that could not be processed after the allowed retries. It keeps poison and repeatedly failing messages out of the main flow, so one bad message does not block everything behind it, and it keeps them safe for investigation and replay.

```mermaid
flowchart LR
    P[Order Service] --> X((shop.events))
    X --> Q[notifications.order-confirmed]
    Q --> C[Notification consumer]
    C -->|"transient failure:<br/>retry with backoff"| C
    C -->|"retries exhausted<br/>or poison"| DLX((notifications.dlx))
    DLX --> DLQ[notifications.dlq]
    DLQ --> ALERT[Alert on depth > 0]
    DLQ --> OPS[Inspect, fix, replay]
    OPS -->|replay| X
    OPS -->|"failed again N times"| PARK[notifications.parking-lot]
```

### RabbitMQ: queues, DLX and delayed retries

```java
package com.shopsphere.notification.messaging;

@Configuration
public class NotificationQueues {

    @Bean TopicExchange events()      { return new TopicExchange("shop.events"); }
    @Bean DirectExchange dlx()        { return new DirectExchange("notifications.dlx"); }
    @Bean DirectExchange retryX()     { return new DirectExchange("notifications.retry"); }

    @Bean
    Queue orderConfirmed() {
        return QueueBuilder.durable("notifications.order-confirmed")
                .deadLetterExchange("notifications.dlx")
                .deadLetterRoutingKey("notifications.dlq")
                .quorum()                                          // replicated queue
                .build();
    }

    @Bean
    Queue dlq() {
        return QueueBuilder.durable("notifications.dlq").quorum().build();
    }

    // Delayed retry: messages wait here for 60 s, then expire back to the main queue
    @Bean
    Queue retry60s() {
        return QueueBuilder.durable("notifications.retry.60s")
                .ttl(60_000)
                .deadLetterExchange("")                            // default exchange
                .deadLetterRoutingKey("notifications.order-confirmed")
                .build();
    }

    @Bean Binding mainBinding()  { return BindingBuilder.bind(orderConfirmed()).to(events()).with("order.confirmed"); }
    @Bean Binding dlqBinding()   { return BindingBuilder.bind(dlq()).to(dlx()).with("notifications.dlq"); }
    @Bean Binding retryBinding() { return BindingBuilder.bind(retry60s()).to(retryX()).with("retry.60s"); }
}
```

Two retry styles:

| Style | How | Use |
| --- | --- | --- |
| In-process retries (section 4.12) | Consumer retries with backoff, then rejects to the DLQ | Short transient failures (seconds) |
| Delayed retry queue | Consumer republishes the message to `notifications.retry.60s` with an attempt-count header; after the TTL it returns to the main queue | Longer outages (minutes) without blocking consumers |

```java
@RabbitListener(queues = "notifications.order-confirmed")
public void handle(Message message, OrderConfirmed event) {
    try {
        notifications.sendOrderConfirmation(message.getMessageProperties().getMessageId(), event);
    } catch (EmailProviderUnavailableException transientError) {
        int attempts = message.getMessageProperties().getHeader("x-attempts") == null ? 0
                : (Integer) message.getMessageProperties().getHeader("x-attempts");
        if (attempts >= 5) {
            throw new AmqpRejectAndDontRequeueException("Giving up after delayed retries", transientError);  // → DLQ
        }
        message.getMessageProperties().setHeader("x-attempts", attempts + 1);
        rabbit.send("notifications.retry", "retry.60s", message);          // come back in 60 s
    }
}
```

For this listener, disable in-process retries (`spring.rabbitmq.listener.simple.retry.enabled=false`) or give it its own container factory, so the two retry styles do not stack.

RabbitMQ adds an `x-death` header to dead-lettered messages, recording the queue, reason (`rejected`, `expired`) and count. It is the first thing to read when inspecting a DLQ.

### Kafka: dead letter topics

`DeadLetterPublishingRecoverer` (section 4.12) publishes failed records to `<topic>.DLT` by default, on the same partition number, with headers describing the exception, the original topic, partition and offset. Create the DLT with at least as many partitions as the original topic.

### Operating a DLQ

A DLQ that nobody watches is a slow data-loss mechanism.

| Practice | How |
| --- | --- |
| **Alert** | `rabbitmq_queue_messages{queue="notifications.dlq"} > 0` for 5 minutes (RabbitMQ Prometheus plugin), or DLT end-offset growth for Kafka |
| **Inspect** | Read `x-death` / exception headers; group by error type; link to traces via the message's trace context |
| **Fix** | Code bug: deploy the fix. Bad data: correct or discard. Downstream outage: wait for recovery |
| **Replay** | A protected admin endpoint or tool that moves messages back to the main exchange, in batches, with rate limiting |
| **Park** | Messages that fail again after replay go to a parking-lot queue for manual handling, so replays cannot loop forever |
| **Expire** | Define how long DLQ messages are kept, and what happens after (archive, delete) |

```java
@RestController
@RequestMapping("/admin/dlq")
@PreAuthorize("hasRole('OPS')")
public class DlqAdminController {

    private final RabbitTemplate rabbit;

    public DlqAdminController(RabbitTemplate rabbit) { this.rabbit = rabbit; }

    @PostMapping("/notifications/replay")
    public Map<String, Integer> replay(@RequestParam(defaultValue = "100") int max) {
        int moved = 0;
        Message m;
        while (moved < max && (m = rabbit.receive("notifications.dlq", 1000)) != null) {
            int replays = Optional.ofNullable((Integer) m.getMessageProperties().getHeader("x-replays")).orElse(0);
            m.getMessageProperties().setHeader("x-replays", replays + 1);
            if (replays >= 3) {
                rabbit.send("", "notifications.parking-lot", m);              // stop the loop
            } else {
                rabbit.send("shop.events", "order.confirmed", m);
            }
            moved++;
        }
        return Map.of("moved", moved);
    }
}
```

Because consumers are idempotent, replaying a message that was in fact already processed is harmless.

### Key takeaways

- DLQs isolate messages that keep failing, protecting the flow and preserving the data.
- Use in-process retries for short blips and delayed retry queues for longer outages.
- Alert on DLQ depth, inspect, fix, replay in controlled batches, and park repeat failures.

---

## 4.14 Graceful Shutdown

**Learning objectives**

- Describe the shutdown sequence of a Spring Boot service.
- Configure web servers, executors, schedulers and message listeners to drain.
- Align shutdown with Docker and Kubernetes timings.

### Why it matters

Every deployment, scale-down and node drain stops instances. Without graceful shutdown, each stop fails the requests in flight, abandons messages mid-processing, and leaves outbox rows unpublished. With dozens of deployments a day, that is a steady trickle of self-inflicted errors.

### The sequence

```mermaid
sequenceDiagram
    participant K as Platform (Kubernetes / Docker)
    participant LB as Load balancer / Eureka
    participant A as Spring Boot app
    K->>A: preStop hook (sleep 10 s)
    Note over LB: endpoints removed,<br/>traffic stops arriving
    K->>A: SIGTERM
    A->>A: readiness → REFUSING_TRAFFIC
    A->>LB: Eureka deregistration
    A->>A: web server stops accepting new requests
    A->>A: in-flight requests complete (up to the phase timeout)
    A->>A: SmartLifecycle beans stop:<br/>message listeners, schedulers, outbox relay
    A->>A: executors await running tasks
    A->>A: pools closed (DB, HTTP), telemetry flushed
    A-->>K: process exits
    Note over K: if still running after<br/>terminationGracePeriodSeconds: SIGKILL
```

### Configuration

```yaml
server:
  shutdown: graceful                       # the default since Spring Boot 3.4; set explicitly for clarity

spring:
  lifecycle:
    timeout-per-shutdown-phase: 25s        # per lifecycle phase; default 30 s
  task:
    execution:
      shutdown:
        await-termination: true            # @Async executor finishes running tasks
        await-termination-period: 20s
    scheduling:
      shutdown:
        await-termination: true            # @Scheduled jobs finish their current run
        await-termination-period: 20s
```

Message listener containers are lifecycle beans: on shutdown they stop consuming, finish the message in progress, and acknowledge it. Spring Kafka commits offsets for processed records; RabbitMQ containers wait for in-flight deliveries up to their shutdown timeout (a few seconds by default; raise it for slow handlers).

### Custom drain logic

```java
@Component
public class OutboxRelayLifecycle implements SmartLifecycle {

    private static final Logger log = LoggerFactory.getLogger(OutboxRelayLifecycle.class);
    private final OutboxRelay relay;
    private volatile boolean running;

    public OutboxRelayLifecycle(OutboxRelay relay) { this.relay = relay; }

    @Override public void start() { running = true; }

    @Override
    public void stop() {
        running = false;
        try {
            relay.publish();                        // one last flush of pending events
        } catch (RuntimeException ex) {
            log.warn("Final outbox flush failed; rows remain and will be published by another instance", ex);
        }
    }

    @Override public boolean isRunning() { return running; }

    @Override public int getPhase() { return Integer.MAX_VALUE - 100; }   // stops early, before pools close
}
```

Higher phases stop **first**. Code that needs the database or broker must stop before those resources close.

### Platform timings

| Setting | Value | Why |
| --- | --- | --- |
| Kubernetes `preStop` sleep | 5–10 s | Endpoints and load balancers stop routing before the app stops accepting |
| `spring.lifecycle.timeout-per-shutdown-phase` | 25 s | Longest normal request (checkout) plus margin |
| Kubernetes `terminationGracePeriodSeconds` | 40 s | preStop + all shutdown phases + margin; otherwise SIGKILL |
| Docker Compose `stop_grace_period` | 40 s | Docker's default is 10 s, then SIGKILL |
| Dockerfile `ENTRYPOINT` exec form | | Java must be PID 1 to receive SIGTERM (Docker guide, section 3.5) |

```yaml
services:
  order-service:
    stop_grace_period: 40s
```

### Verify it

Run a load test, then perform a rolling restart of Order Service. The target is zero failed requests. If there are failures, check in this order: preStop delay (requests arriving after shutdown began), grace period (SIGKILL), long requests exceeding the phase timeout, and clients not retrying idempotent requests that hit a closing connection.

### Key takeaways

- Graceful shutdown: stop receiving traffic, finish in-flight work, stop consumers and schedulers, flush, exit.
- Configure the web server, executors, schedulers and listeners, and add custom drains with `SmartLifecycle`.
- Align preStop, phase timeouts and grace periods so nothing is killed mid-work.

---

## 4.15 Chaos Engineering and Fault Injection

**Learning objectives**

- Explain the principles of chaos engineering.
- Design, run and learn from controlled experiments.
- Inject faults at application, network and infrastructure levels.

### Principles

Chaos engineering is the discipline of experimenting on a system to build confidence in its ability to withstand turbulent conditions. It treats resilience as a hypothesis to test, not a property to assume.

1. **Define steady state** as measurable outputs: checkout success rate, p95 latency, orders per minute.
2. **Hypothesize** that steady state continues during a specific failure.
3. **Introduce real-world events**: instance crashes, latency, errors, network partitions, dependency outages.
4. **Run in production-like conditions**, eventually in production, with the blast radius controlled.
5. **Automate** experiments so regressions are caught continuously.
6. **Minimize blast radius**: start small, have abort conditions, and stop immediately if steady state breaks badly.

### Experiment template

| Field | Example |
| --- | --- |
| Name | PayFast latency |
| Steady state | Checkout success ≥ 98%; browse p95 < 400 ms |
| Hypothesis | With 3 s added to PayFast responses, the `payFast` breaker opens within 60 s, checkout returns a clear 503 in < 500 ms, and browsing is unaffected |
| Fault | Toxiproxy latency toxic, 3 000 ms, on Payment → PayFast |
| Scope | Staging; 100% of Payment instances |
| Duration | 10 minutes |
| Abort if | Browse p95 > 1 s, or error rate on non-checkout routes > 1% |
| Observe | Breaker state, checkout latency and status codes, Order thread usage, gateway shed count |
| Result | (fill in) |
| Follow-ups | (fill in) |

### ShopSphere experiments

| Experiment | Fault | Expected result | Patterns exercised |
| --- | --- | --- | --- |
| Kill an instance | Stop 1 of 3 Inventory containers | Brief errors, retries reach others, Eureka evicts | Retries, discovery, redundancy |
| Slow dependency | 3 s latency on Payment | Payment breaker opens; checkout fails fast; browsing fine | Timeouts, breaker, bulkhead |
| Error burst | 50% 503s from Product | Breaker opens; cached product fallbacks served | Breaker, fallback |
| Database failover | Restart PostgreSQL primary | Few seconds of errors; pool recovers; no stuck orders | Hikari settings, transient retries, reconciliation |
| Broker outage | Stop RabbitMQ for 5 minutes | Orders succeed; outbox grows; emails delivered after recovery | Outbox, async |
| Redis outage | Stop Redis | Rate limiter fails open at gateway; PayFast falls back to local limit | Fail-open/local-limit decisions |
| Network partition | Block Order → Inventory | Orders fail cleanly with clear errors; no stock leaks | Timeouts, compensation |
| Flash crowd | 3× traffic | Low-priority routes shed; checkout within SLO | Load shedding, rate limits |
| Rolling restart under load | Restart all Order instances | Zero failed requests | Graceful shutdown, readiness |

### Tools

| Level | Tool | Faults |
| --- | --- | --- |
| Application | **Chaos Monkey for Spring Boot** (codecentric) | Latency, exceptions, killing the app, memory pressure, on chosen bean types |
| Network | **Toxiproxy** (Shopify) | Latency, bandwidth limits, timeouts, connection resets, between any two services |
| Container | **Pumba** | Kill, pause, stop containers; network delay and loss with `netem` |
| Kubernetes | **Chaos Mesh**, **LitmusChaos** | Pod kills, network chaos, I/O and time faults, scheduled experiments |
| Cloud | AWS Fault Injection Service, Azure Chaos Studio | Instance, zone and managed-service faults |
| Load | k6, Gatling | Traffic patterns to combine with faults |

### Chaos Monkey for Spring Boot

Add the dependency (use the release line that matches your Spring Boot generation; check the project's compatibility notes) and activate it only through a profile:

```xml
<dependency>
  <groupId>de.codecentric</groupId>
  <artifactId>chaos-monkey-spring-boot</artifactId>
  <version>${chaos-monkey.version}</version>
</dependency>
```

```yaml
# application-chaos-monkey.yml   (activate with SPRING_PROFILES_ACTIVE=...,chaos-monkey)
chaos:
  monkey:
    enabled: true
    watcher:
      rest-controller: false
      service: true              # attack @Service beans
      repository: false
    assaults:
      level: 5                   # attack roughly 1 in 5 matching calls
      latency-active: true
      latency-range-start: 1000
      latency-range-end: 3000
      exceptions-active: false
      kill-application-active: false
management:
  endpoint:
    chaosmonkey:
      enabled: true
  endpoints:
    web:
      exposure:
        include: health,info,prometheus,chaosmonkey
```

The `chaosmonkey` actuator endpoint lets you enable, disable and change assaults at runtime during an experiment. Never ship the profile active in production unless you are running a deliberate, approved experiment.

### Pumba for Docker

```bash
# Add 3 s delay to all traffic from the payment container for 2 minutes
docker run -it --rm -v /var/run/docker.sock:/var/run/docker.sock gaiaadm/pumba \
  netem --duration 2m --tc-image ghcr.io/alexei-led/pumba-debian-nettools delay --time 3000 shopsphere-payment-service-1

# Kill a random Inventory container every 60 s
docker run -it --rm -v /var/run/docker.sock:/var/run/docker.sock gaiaadm/pumba \
  --interval 60s --random kill "re2:^shopsphere-inventory-service"
```

### Game days

A **game day** is a scheduled session where the team runs experiments together, with everyone watching dashboards:

1. Pick two or three experiments; write hypotheses and abort conditions.
2. Announce the window; have a rollback ready.
3. Run each experiment; record observations in real time.
4. Compare results with hypotheses; note surprises.
5. File follow-ups: missing alerts, wrong thresholds, unclear runbooks.

The most valuable findings are rarely "the breaker did not open". They are "nobody noticed for 12 minutes" and "the runbook pointed at a dashboard that no longer exists".

### Key takeaways

- Chaos engineering tests resilience as a hypothesis against measurable steady state.
- Start in staging with a small blast radius and clear abort conditions; automate over time.
- Inject faults at application, network and infrastructure levels, and run game days.

---

## 4.16 End-to-End Resilience Testing

**Learning objectives**

- Build a resilience test strategy across unit, component, integration and system levels.
- Write integration tests with Testcontainers and Toxiproxy.
- Define resilience acceptance criteria and run them in CI.

### The resilience test pyramid

```mermaid
flowchart TB
    A["Game days and production chaos<br/>(rare, highest realism)"]
    B["System tests in staging<br/>k6 load + fault injection (Pumba, Chaos Monkey)"]
    C["Integration tests<br/>Testcontainers + Toxiproxy: real services, real network faults"]
    D["Component tests<br/>WireMock: one service, faked dependencies (section 2.15)"]
    E["Unit tests<br/>breaker/retry configuration, fallbacks, idempotency logic"]
    A --- B --- C --- D --- E
```

| Level | Answers | Speed | Runs |
| --- | --- | --- | --- |
| Unit | Does the configuration behave as intended? | Milliseconds | Every build |
| Component | Does this service handle errors, latency and resets from its dependencies? | Seconds | Every build |
| Integration | Do real services, databases and brokers survive network faults together? | Minutes | Every merge |
| System | Does the whole system meet its SLOs under load and failure? | Tens of minutes | Nightly, before releases |
| Game day | Do people, alerts and runbooks work? | Hours | Quarterly |

### Integration tests with Toxiproxy

Toxiproxy sits between services as a TCP proxy whose behavior you change from the test: add latency, cut connections, limit bandwidth.

```java
@SpringBootTest
@Testcontainers
class CheckoutResilienceIT {

    static Network network = Network.newNetwork();

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17").withNetwork(network);

    @Container
    static GenericContainer<?> payment = new GenericContainer<>("shopsphere/payment-service:test")
            .withNetwork(network).withNetworkAliases("payment").withExposedPorts(8085)
            .waitingFor(Wait.forHttp("/actuator/health/readiness").forPort(8085));

    @Container
    static ToxiproxyContainer toxiproxy = new ToxiproxyContainer("ghcr.io/shopify/toxiproxy:2.9.0")
            .withNetwork(network);

    static Proxy paymentProxy;

    @BeforeAll
    static void proxies() throws IOException {
        ToxiproxyClient client = new ToxiproxyClient(toxiproxy.getHost(), toxiproxy.getControlPort());
        paymentProxy = client.createProxy("payment", "0.0.0.0:8666", "payment:8085");
    }

    @DynamicPropertySource
    static void props(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
        registry.add("spring.cloud.discovery.client.simple.instances.payment-service[0].uri",
                () -> "http://" + toxiproxy.getHost() + ":" + toxiproxy.getMappedPort(8666));
    }

    @Autowired CheckoutService checkout;
    @Autowired OrderRepository orders;
    @Autowired CircuitBreakerRegistry breakers;

    @AfterEach
    void clean() throws IOException {
        for (Toxic toxic : paymentProxy.toxics().getAll()) toxic.remove();
        paymentProxy.enable();
        breakers.getAllCircuitBreakers().forEach(CircuitBreaker::reset);
    }

    @Test
    void slowPaymentOpensBreakerAndCheckoutFailsFastWithoutLeakingStock() throws IOException {
        paymentProxy.toxics().latency("slow", ToxicDirection.DOWNSTREAM, 4_000);

        List<Throwable> failures = IntStream.range(0, 30)
                .mapToObj(i -> catchThrowable(() -> checkout.placeOrder(orderFor(i))))
                .toList();

        assertThat(breakers.circuitBreaker("paymentService").getState()).isEqualTo(CircuitBreaker.State.OPEN);
        assertThat(failures).allMatch(Objects::nonNull);

        long started = System.nanoTime();
        catchThrowable(() -> checkout.placeOrder(orderFor(99)));
        assertThat(Duration.ofNanos(System.nanoTime() - started)).isLessThan(Duration.ofMillis(500));   // fails fast

        await().atMost(Duration.ofMinutes(3)).untilAsserted(() ->                                       // reconciliation
                assertThat(orders.countByStatusIn(List.of(OrderStatus.STOCK_RESERVED, OrderStatus.PAYMENT_UNKNOWN,
                        OrderStatus.COMPENSATING))).isZero());
    }

    @Test
    void paymentConnectionCutIsRetriedWithoutDoubleCharging() throws IOException {
        paymentProxy.toxics().resetPeer("reset-once", ToxicDirection.DOWNSTREAM, 0);
        // remove the toxic after the first attempt from another thread, place one order,
        // then assert exactly one payment exists for the order's idempotency key
    }
}
```

This test uses real Payment Service, real PostgreSQL and a real network fault, and it asserts the outcomes that matter: fast failure, an open breaker, and **no stock left reserved** after reconciliation. Testcontainers 2.x moved several modules to new packages; adjust imports to your version.

### System tests in staging

Combine load with faults and check the SLOs:

```javascript
// load/resilience-suite.js
export const options = {
  scenarios: {
    steady: { executor: 'constant-arrival-rate', rate: 200, timeUnit: '1s', duration: '15m',
              preAllocatedVUs: 300, exec: 'shop' },
  },
  thresholds: {
    'http_req_duration{route:browse}':  ['p(95)<400'],
    'http_req_failed{route:browse}':    ['rate<0.01'],
    'http_req_duration{route:checkout}': ['p(95)<2000'],
    'checks{check:checkout_clear_outcome}': ['rate>0.99'],      // 201, or a 503/409 with a problem body
  },
};
```

While it runs, a script injects faults on a schedule: at minute 3 add Payment latency, at minute 6 kill an Inventory instance, at minute 9 stop RabbitMQ for 2 minutes, at minute 12 roll-restart Order Service. The run passes only if every threshold holds throughout.

### Acceptance criteria

Write resilience requirements as testable statements:

| Requirement | Test |
| --- | --- |
| Browsing stays within SLO when Payment is down or slow | System test with Payment faults |
| Checkout fails within 500 ms with a clear message when the Payment breaker is open | Integration test |
| No order stays in an intermediate state longer than 10 minutes | Integration test + production alert |
| No payment is charged twice under retries and timeouts | Integration test with connection resets |
| A broker outage of 10 minutes loses no confirmations | System test; compare outbox and delivered counts |
| A rolling restart under load produces zero failed requests | System test |
| Losing one of three instances of any service keeps SLOs | System test with Pumba kills |

### Resilience checklist before production

- [ ] Every outbound call has connect, read and overall timeouts that decrease with depth.
- [ ] Every dependency has a circuit breaker, a bulkhead and a documented fallback or error.
- [ ] Retries target transient errors only, use backoff with jitter, run at one layer, and ignore open breakers.
- [ ] Every retried write uses an idempotency key; every consumer is idempotent.
- [ ] Business errors are never retried and never counted by breakers.
- [ ] Sagas persist state, compensate idempotently, and have a reconciliation job with alerts on stuck states.
- [ ] Readiness includes only local hard dependencies; liveness only internal state.
- [ ] Gateway has per-route breakers with TimeLimiters configured, rate limits and priority load shedding.
- [ ] Messaging uses confirms, an outbox, bounded retries and monitored dead letter queues.
- [ ] Graceful shutdown is configured and verified with a rolling restart under load.
- [ ] Shared quotas use shared limits with an explicit Redis-failure behavior.
- [ ] Breakers, retries, bulkheads, fallbacks, shedding and DLQs are on dashboards with alerts.
- [ ] Chaos experiments for the top failure modes have been run, and results recorded.

### Key takeaways

- Test resilience at every level, from configuration unit tests to game days.
- Use Testcontainers and Toxiproxy for real network faults in integration tests; assert outcomes, not just status codes.
- Express resilience requirements as testable acceptance criteria and run them continuously.

---

# Appendix A: Resilience4j defaults cheat sheet

**Circuit breaker**

| Property | Default |
| --- | --- |
| `failure-rate-threshold` | 50 |
| `slow-call-rate-threshold` | 100 |
| `slow-call-duration-threshold` | 60 s |
| `sliding-window-type` | `COUNT_BASED` |
| `sliding-window-size` | 100 |
| `minimum-number-of-calls` | 100 |
| `wait-duration-in-open-state` | 60 s |
| `automatic-transition-from-open-to-half-open-enabled` | false |
| `permitted-number-of-calls-in-half-open-state` | 10 |
| `max-wait-duration-in-half-open-state` | 0 (wait for all trial calls) |

**Retry**

| Property | Default |
| --- | --- |
| `max-attempts` | 3 (including the first call) |
| `wait-duration` | 500 ms |
| `enable-exponential-backoff` | false |
| `exponential-backoff-multiplier` | 1.5 |
| `enable-randomized-wait` | false |
| `randomized-wait-factor` | 0.5 |
| `retry-exceptions` | empty: all exceptions are retried |

**Bulkhead (semaphore)**

| Property | Default |
| --- | --- |
| `max-concurrent-calls` | 25 |
| `max-wait-duration` | 0 |

**Thread-pool bulkhead**

| Property | Default |
| --- | --- |
| `max-thread-pool-size` | Number of available processors |
| `core-thread-pool-size` | Available processors − 1 (at least 1) |
| `queue-capacity` | 100 |
| `keep-alive-duration` | 20 ms |

**Rate limiter**

| Property | Default |
| --- | --- |
| `limit-for-period` | 50 |
| `limit-refresh-period` | 500 ns |
| `timeout-duration` | 5 s |

**Time limiter**

| Property | Default |
| --- | --- |
| `timeout-duration` | 1 s |
| `cancel-running-future` | true |

These defaults are starting points for the library, not for your system. Section 2.6 explains why every production breaker should be tuned.

# Appendix B: Symptom to pattern

| Symptom | First pattern to check | Then |
| --- | --- | --- |
| Threads all waiting on one dependency | Timeouts (1.5) | Bulkhead (1.9), circuit breaker (Part 2) |
| Errors stay high after a dependency recovers | Retry storm: backoff with jitter (1.7) | Retry budget (4.6) |
| Duplicate charges or emails | Idempotency keys (4.7) | Idempotent consumers |
| Orders stuck `PENDING` | Reconciliation (4.4) | Outbox (4.2) |
| A slow route makes the whole gateway slow | Gateway timeouts and TimeLimiter (3.3, 3.9) | Route circuit breaker (3.4), load shedding (3.11) |
| Breaker opens under normal load | TimeLimiter default 1 s (2.13, 3.3) | Slow-call threshold vs p99 (2.8) |
| Breaker never opens despite failures | `statusCodes`, `record-exceptions`, `minimum-number-of-calls` (2.7, 2.9, 3.2) | Window type for low traffic |
| Business errors open breakers | `ignore-exceptions` (2.7) | Error translation (1.14) |
| Errors during every deployment | Graceful shutdown (4.14) | Readiness and preStop (4.9) |
| One bad message blocks a queue | Poison classification and DLQ (4.12, 4.13) | |
| 429s from a provider after scaling out | Distributed rate limiting (4.8) | |
| Whole shop offline when one service fails | Readiness depending on other services (4.9) | Cascading failure checklist (4.5) |

# Sources

Version-specific details were checked against these pages in December 2026:

- [Spring Framework reference: Resilience Features](https://docs.spring.io/spring-framework/reference/core/resilience.html): `@Retryable`, `@ConcurrencyLimit`, `@EnableResilientMethods`, defaults and jitter semantics
- [Core Spring Resilience Features (Spring blog)](https://spring.io/blog/2025/09/09/core-spring-resilience-features/): introduction of the built-in resilience annotations in Spring Framework 7
- [Maven Central: resilience4j-spring-boot4](https://central.sonatype.com/artifact/io.github.resilience4j/resilience4j-spring-boot4/): Resilience4j's Spring Boot 4 integration module
- [Spring Cloud Circuit Breaker reference (Spring Cloud Commons 5.0)](https://docs.spring.io/spring-cloud-commons/reference/5.0/spring-cloud-circuitbreaker.html): `CircuitBreakerFactory`, HTTP service client group integration and its properties
- [Spring Cloud Circuit Breaker Resilience4j starters](https://docs.spring.io/spring-cloud-circuitbreaker/reference/5.0/spring-cloud-circuitbreaker-resilience4j/starters.html): blocking and reactive starters
- [Spring Cloud OpenFeign configuration properties](https://docs.spring.io/spring-cloud-openfeign/reference/4.1/configprops.html): `spring.cloud.openfeign.circuitbreaker.*`
- [Chaos Monkey for Spring Boot documentation](https://codecentric.github.io/chaos-monkey-spring-boot/latest): dependency, watchers and assaults

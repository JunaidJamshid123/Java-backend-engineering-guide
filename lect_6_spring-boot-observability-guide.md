# Observability in Spring Boot: From Logs to Production Monitoring

*A senior architect's learning guide, using the ShopSphere e-commerce microservices as the running example. Checked against Spring Boot 4.1 and the Grafana stack as of November 2026.*

---

## How to use this guide

This guide continues the ShopSphere system from the microservices course: six Spring Boot services (User, Product, Inventory, Order, Payment, Notification), plus Config Server, Eureka and an API gateway. You will make that system observable, one layer at a time, until a single failed checkout can be followed from an alert, to a dashboard, to a trace, to the exact log line that explains it.

Every section follows the same shape: learning objectives, concepts and internals, ShopSphere code and configuration, common mistakes, exercises and key takeaways. Diagrams are written in Mermaid, which renders on GitHub, GitLab, IntelliJ, VS Code and most Markdown viewers.

### What you will build

```mermaid
flowchart LR
    subgraph apps["ShopSphere services"]
        O[Order Service]
        I[Inventory Service]
        P[Payment Service]
        U[User / Product / Notification]
    end

    subgraph collect["Collection"]
        AL[Grafana Alloy<br/>logs + OTLP gateway]
    end

    subgraph store["Storage"]
        PR[(Prometheus<br/>metrics)]
        LO[(Loki<br/>logs)]
        TE[(Tempo<br/>traces)]
    end

    subgraph act["Visualize and act"]
        GR[Grafana<br/>dashboards + explore]
        AM[Alertmanager<br/>Slack, email]
    end

    apps -- "/actuator/prometheus (scrape)" --> PR
    apps -- "stdout JSON logs" --> AL
    apps -- "OTLP spans" --> AL
    AL --> LO
    AL --> TE
    TE -- "span metrics" --> PR
    PR --> GR
    LO --> GR
    TE --> GR
    PR -- "alert rules" --> AM
```

### Versions used

| Component | Version in this guide | Notes |
| --- | --- | --- |
| Java | 21 | |
| Spring Boot | 4.1.x | Boot 3.x differences are called out inline |
| Micrometer | Managed by Boot | Metrics, Observation API, Tracing facade |
| Prometheus | 3.x (`prom/prometheus:v3.5.0`) | |
| Grafana | 12.x (`grafana/grafana:12.1.0`) | |
| Loki | 3.x (`grafana/loki:3.5.0`) | |
| Tempo | 2.8 (`grafana/tempo:2.8.1`) | |
| Grafana Alloy | 1.x (`grafana/alloy:v1.10.0`) | Replaces Promtail and Grafana Agent |
| Zipkin | 3.x (`openzipkin/zipkin:3`) | |
| Alertmanager | 0.28 (`prom/alertmanager:v0.28.1`) | |

Image tags are examples that existed when this guide was written. Pin every image to a specific version you have tested, and upgrade deliberately. Never run `latest` in anything you depend on.

### Boot 4 versus Boot 3 at a glance

You will meet both in real projects. These are the differences that affect this guide.

| Topic | Spring Boot 4.x | Spring Boot 3.x |
| --- | --- | --- |
| Web starter | `spring-boot-starter-webmvc` | `spring-boot-starter-web` |
| OpenTelemetry tracing | `spring-boot-starter-opentelemetry` | `micrometer-tracing-bridge-otel` + `opentelemetry-exporter-otlp` |
| OTLP trace endpoint | `management.opentelemetry.tracing.export.otlp.endpoint` | `management.otlp.tracing.endpoint` |
| Zipkin (Brave) | `spring-boot-starter-zipkin`, `management.tracing.export.zipkin.endpoint` | `micrometer-tracing-bridge-brave` + `zipkin-reporter-brave`, `management.zipkin.tracing.endpoint` |
| Structured logging | Built in | Built in from 3.4; before that, `logstash-logback-encoder` |
| Health classes | `org.springframework.boot.health.contributor.*` | `org.springframework.boot.actuate.health.*` |
| AOP for `@Timed`, `@Observed` | `spring-boot-starter-aspectj` | `spring-boot-starter-aop` |

### Roadmap

| Part | Sections | You will be able to |
| --- | --- | --- |
| I. Foundations | 1 to 2 | Explain what observability is and what each signal is for |
| II. Logging | 3 to 7 | Produce useful, structured, correlated logs |
| III. Health and metrics | 8 to 13 | Expose health and metrics, store them in Prometheus, chart them in Grafana |
| IV. Centralized logging | 14 to 16 | Ship every container's logs to Loki through Alloy, all in Docker |
| V. Distributed tracing | 17 to 21 | Trace requests across services with OpenTelemetry, Zipkin and Tempo, and jump between all three signals |
| VI. Operations | 22 to 23 | Alert on what matters and troubleshoot production incidents |

---

# Part I: Foundations

## 1. Introduction to observability

**Learning objectives**

- Define observability and distinguish it from monitoring.
- Explain why microservices make observability mandatory rather than optional.
- Describe the questions an observable ShopSphere must be able to answer.

### 1.1 Monitoring versus observability

**Monitoring** answers questions you predicted in advance. You decide that CPU above 90% matters, you build a check for it, and the check turns red. Monitoring is a set of known questions with pre-built answers.

**Observability** is the property of a system that lets you answer questions you did *not* predict, from the outside, using the data it already emits. The term comes from control theory: a system is observable if you can infer its internal state from its outputs.

| | Monitoring | Observability |
| --- | --- | --- |
| Question type | Known unknowns: "Is checkout latency above 2 s?" | Unknown unknowns: "Why are only orders with gift cards from Germany slow since 14:05?" |
| Typical output | Dashboards, threshold alerts | Ad hoc queries across rich, high-detail data |
| Data needed | Aggregates | Aggregates plus detailed events with context |
| Relationship | A subset of observability | Includes monitoring |

You need both. Monitoring tells you *that* something is wrong. Observability lets you find out *why* without shipping new code to add a log line.

### 1.2 Why the monolith got away without it

In the ShopSphere monolith, placing an order was one request, on one thread, in one process, writing one log file. A stack trace showed the whole story.

After the split, one checkout touches six processes, three databases and a dozen network hops. When a customer says "checkout was slow", the evidence is scattered:

```mermaid
sequenceDiagram
    autonumber
    participant C as Customer
    participant G as API Gateway
    participant O as Order
    participant U as User
    participant PR as Product
    participant I as Inventory
    participant PA as Payment
    C->>G: POST /api/v1/orders
    G->>O: forward
    O->>U: GET user
    O->>PR: GET product
    O->>I: POST reservation
    O->>PA: POST payment
    Note over PA: 2.8 s spent here.<br/>Which log file shows it?
    PA-->>O: 201
    O-->>G: 201
    G-->>C: 201 after 3.4 s
```

Without observability, you would SSH into six machines, grep six log files with clocks that disagree, and guess which lines belong to the same order. With observability, you open one trace and see that Payment spent 2.8 seconds waiting for a database lock.

### 1.3 Questions ShopSphere must answer

Use these as the acceptance test for everything you build in this guide.

1. Is the checkout working right now? (health, metrics)
2. How many orders per minute are succeeding, and how many fail, by reason? (business metrics)
3. What is the 95th-percentile checkout latency, and which service contributes most? (metrics, traces)
4. A customer reports order 9182 failed. What happened, step by step? (logs and traces, linked by an ID)
5. Error rate jumped at 14:05. What changed? (metrics, deployment markers, logs)
6. Is anything about to break? (saturation metrics, alerts)

### 1.4 The cost side

Observability data is not free. Every log line is written, shipped, indexed and stored. Every metric label value multiplies time series. Every trace consumes storage. A mature team treats telemetry like any other engineering resource: it decides what to collect, at what detail, for how long, and deletes what nobody uses. Sections 10, 14, 17 and 23 come back to this.

### Common mistakes

- Treating observability as a tool you buy rather than a property you design.
- Adding telemetry only after the first major incident.
- Collecting everything at maximum detail "just in case", then being unable to afford it.

### Exercises

1. For each of the six questions in 1.3, write which signal you would look at first and why.
2. Think of the last production bug you debugged. Which question could you not answer quickly, and what data would have answered it?

### Key takeaways

- Monitoring answers predicted questions; observability lets you answer new ones from existing data.
- Microservices scatter the evidence of one request across many processes, so observability is a requirement.
- Design telemetry deliberately, including its cost.

---

## 2. The three pillars of observability: logs, metrics, traces

**Learning objectives**

- Describe logs, metrics and traces, and the question each is best at.
- Compare their cost, cardinality and retention profiles.
- Explain why the real value comes from linking them.

### 2.1 The signals

```mermaid
flowchart TB
    subgraph M["Metrics: is something wrong?"]
        m1["Numbers aggregated over time<br/>orders_placed_total = 18 402<br/>p95 latency = 410 ms"]
    end
    subgraph T["Traces: where is it wrong?"]
        t1["One request's path across services<br/>Order 3.4 s -> Payment 2.8 s -> DB lock 2.7 s"]
    end
    subgraph L["Logs: why is it wrong?"]
        l1["Discrete events with detail<br/>ERROR Payment declined: card_expired orderId=9182"]
    end
    M -- "exemplar: a trace behind this spike" --> T
    T -- "traceId: logs for this request" --> L
    L -- "traceId: the whole request" --> T
```

**Logs** are timestamped records of discrete events, written by the application: "order 9182 created", "payment declined: card expired". They carry the most detail and context, and they are the most expensive per unit of information.

**Metrics** are numbers measured over time and aggregated: a counter of placed orders, a histogram of request durations, a gauge of heap usage. They are cheap to store and fast to query, because a million requests become a handful of numbers per time window. That aggregation also throws away the detail of individual requests.

**Traces** record the path of one request across services as a tree of **spans**. Each span is a timed operation, such as "Order Service handles POST /orders" or "Payment Service runs SELECT ... FOR UPDATE". Traces show where time went and where an error started.

### 2.2 Comparison

| | Logs | Metrics | Traces |
| --- | --- | --- | --- |
| Best question | Why did this specific thing happen? | Is the system healthy? Is it getting worse? | Where in the call chain is the time or the error? |
| Unit | Event | Aggregated number per time series | Request (tree of spans) |
| Volume driver | Number of events × size | Number of unique label combinations | Requests × spans per request × sampling rate |
| Query style | Search and filter text or fields | Math over time series (rates, percentiles) | Find by ID, by attributes, by duration |
| Typical retention | Days to weeks | Weeks to months, downsampled for years | Days |
| Alert on it? | Rarely; prefer metrics | Yes: primary alerting signal | Rarely; use derived metrics |
| ShopSphere tool | Logback → Alloy → Loki | Micrometer → Prometheus | Micrometer Tracing / OpenTelemetry → Tempo or Zipkin |

### 2.3 Cardinality: the concept that decides your bill

**Cardinality** is the number of distinct values a field can take. It matters differently per signal.

- **Metrics:** each unique combination of label values is a separate time series that the database stores and indexes forever (within retention). A `status` label with 5 values is fine. A `userId` label with 2 million values creates 2 million series and can take Prometheus down.
- **Logs (Loki):** labels are indexed, so they must be low-cardinality too. High-cardinality values such as `orderId` belong in the log line or in structured metadata, not in labels.
- **Traces:** high cardinality is the point. Every span can carry `order.id`, `user.id` and `sku`. That is why you use traces, not metrics, to ask questions about one specific order.

### 2.4 Beyond the three pillars

Two more signals are worth knowing:

- **Events** such as deployments and configuration changes. Shown as annotations on dashboards, they answer "what changed at 14:05?" more often than anything else.
- **Continuous profiling** samples CPU and memory allocation by stack frame in production (for example Grafana Pyroscope). It answers "which method is burning CPU?" This guide does not cover it in depth.

### 2.5 The real value: correlation

Three disconnected tools are three places to search. The design goal is to move between signals in one click, and every later section works toward it:

1. An **alert** fires on a metric: checkout error rate above 2%.
2. The **dashboard** shows the spike. An **exemplar** dot on the latency graph links to one slow trace.
3. The **trace** shows Payment Service failing. Its `traceId` links to the logs.
4. The **logs** for that `traceId` show `PaymentGatewayTimeoutException` with the gateway's response.

The glue is a shared identifier, the trace ID, present in every log line, attached to metric exemplars, and propagated across every HTTP call. Section 21 wires it end to end.

### Common mistakes

- Using logs as metrics: counting `ERROR` lines to compute an error rate instead of exporting a counter.
- Using metrics as logs: adding `orderId` as a metric label.
- Building each pillar in isolation, with no shared ID to join them.

### Exercises

1. For each of these, choose the signal: "how many payments failed in the last hour", "why did payment for order 9182 fail", "which service made checkout slow at 14:05".
2. Estimate the number of time series created by a metric labelled with `service` (6 values), `uri` (40 values), `method` (4 values) and `status` (8 values). Then add `userId` with 100 000 values.

### Key takeaways

- Metrics detect, traces locate, logs explain.
- Cardinality must be low in metric and log labels, and can be high in trace attributes and log content.
- A shared trace ID turns three tools into one investigation.

---

# Part II: Logging

## 3. Logging with SLF4J and Logback

**Learning objectives**

- Explain the facade and implementation split between SLF4J and Logback.
- Describe Logback's logger hierarchy, appenders, encoders and additivity.
- Write efficient, safe log statements, including exceptions and key-value pairs.
- Configure Logback the Spring Boot way with `logback-spring.xml`.

### 3.1 Facade and implementation

Java has several logging libraries. To avoid tying every library to one of them, the ecosystem uses a **facade**: an API your code calls, with the real work done by whatever implementation is on the classpath.

```mermaid
flowchart LR
    A["Your code<br/>log.info(...)"] --> B["SLF4J API<br/>(facade)"]
    S["Spring Framework<br/>(Commons Logging)"] --> B
    H["Hibernate<br/>(JBoss Logging)"] --> B
    B --> C["Logback<br/>(implementation)"]
    C --> D["ConsoleAppender"]
    C --> E["RollingFileAppender"]
    C --> F["Other appenders"]
```

- **SLF4J** is the API. You import `org.slf4j.Logger` and never touch Logback classes.
- **Logback** is the implementation. Spring Boot pulls it in through `spring-boot-starter-logging`, which every starter includes. It also routes `java.util.logging`, Commons Logging and Log4j API calls into SLF4J, so all libraries end up in one output.
- **Log4j2** is the main alternative implementation. Swap by excluding `spring-boot-starter-logging` and adding `spring-boot-starter-log4j2`. Your code does not change, which is the point of the facade.

### 3.2 Logback's model

| Concept | What it is | Example |
| --- | --- | --- |
| Logger | A named channel, usually the class name; named in a dot hierarchy | `com.shopsphere.order.domain.OrderService` |
| Level | The minimum severity a logger lets through | `INFO` |
| Appender | A destination for events | Console, rolling file, socket |
| Encoder / layout | Turns an event into bytes | A pattern, or JSON |
| Additivity | Whether events also flow to parent loggers' appenders | `true` by default |

Loggers inherit their level from the nearest configured ancestor. If you set `com.shopsphere` to `DEBUG`, every class under it logs at `DEBUG` unless a more specific logger says otherwise. The root logger is the top of the tree.

What happens on `log.debug(...)`:

1. Logback checks the logger's effective level. If `DEBUG` is disabled, it returns immediately. This check is very cheap.
2. It creates a logging event with timestamp, thread, logger name, message template, arguments and MDC (section 7).
3. It walks the appenders attached to this logger and, if additivity is on, to every ancestor up to root.
4. Each appender's encoder formats the event and writes it.

### 3.3 Writing log statements

```java
package com.shopsphere.order.domain;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

@Service
public class OrderService {

    private static final Logger log = LoggerFactory.getLogger(OrderService.class);   // 1

    public OrderResponse placeOrder(PlaceOrderRequest request) {
        log.info("Placing order for user {} sku {} qty {}",                             // 2
                request.userId(), request.sku(), request.quantity());
        try {
            // ...
        } catch (PaymentFailedException ex) {
            log.warn("Payment failed for order {}: {}", orderId, ex.getReason());       // 3
            throw ex;
        } catch (RuntimeException ex) {
            log.error("Unexpected failure placing order {}", orderId, ex);               // 4
            throw ex;
        }
    }
}
```

1. One static logger per class, named after the class. With Lombok, `@Slf4j` generates the same line.
2. **Parameterized messages.** The `{}` placeholders are filled only if the level is enabled. String concatenation (`"user " + id`) builds the string even when the line is discarded.
3. A business failure the system handles is `WARN`, with the reason, not the stack trace.
4. **Pass the exception as the last argument, with no placeholder for it.** SLF4J recognizes a trailing `Throwable` and prints the full stack trace. `log.error("Failed: " + ex)` or `log.error("Failed: {}", ex.getMessage())` loses the stack trace, which is the most useful part.

**Expensive arguments.** Placeholders avoid building the message, but not computing the arguments. If an argument is expensive, guard it or use a supplier:

```java
if (log.isDebugEnabled()) {
    log.debug("Cart contents: {}", cart.toDetailedString());
}

// SLF4J 2 fluent API: lazy and structured
log.atDebug()
   .setMessage("Cart contents")
   .addKeyValue("cart", () -> cart.toDetailedString())
   .log();
```

**Key-value pairs.** The SLF4J 2 fluent API attaches named fields to an event. With structured logging (section 6) they become JSON fields you can filter on, instead of text you must parse:

```java
log.atInfo()
   .setMessage("Order placed")
   .addKeyValue("orderId", order.getId())
   .addKeyValue("total", order.getTotal())
   .addKeyValue("items", order.getItems().size())
   .log();
```

### 3.4 What to log, and what never to log

| Log | Do not log |
| --- | --- |
| State transitions: order `PENDING` → `PAID` | Passwords, tokens, API keys, session IDs |
| Calls to external systems with outcome and duration | Full card numbers, CVV, bank details |
| Business decisions: "rejected: out of stock" | Personal data you are not allowed to retain: emails, addresses, phone numbers, unless policy permits and logs are protected accordingly |
| Unexpected exceptions with stack traces | Full request and response bodies by default |
| Startup configuration summaries (without secrets) | The same exception at every layer as it propagates |

Log an exception **once**, where it is handled. If every layer catches, logs and rethrows, one failure appears five times and looks like five problems.

### 3.5 Configuring Logback the Spring Boot way

For most needs, `application.yml` properties are enough (sections 4 and 5). When you need more, use **`logback-spring.xml`**, not `logback.xml`. Boot loads `logback-spring.xml` after its own environment is ready, so you get two extensions:

```xml
<!-- src/main/resources/logback-spring.xml -->
<configuration>
    <include resource="org/springframework/boot/logging/logback/defaults.xml"/>          <!-- 1 -->
    <include resource="org/springframework/boot/logging/logback/console-appender.xml"/>

    <springProperty scope="context" name="APP" source="spring.application.name"/>        <!-- 2 -->

    <springProfile name="dev">                                                           <!-- 3 -->
        <root level="INFO"><appender-ref ref="CONSOLE"/></root>
        <logger name="com.shopsphere" level="DEBUG"/>
    </springProfile>

    <springProfile name="!dev">
        <root level="INFO"><appender-ref ref="CONSOLE"/></root>
    </springProfile>
</configuration>
```

1. Reuses Boot's default patterns, colors and console appender, so you only customize what you need.
2. `<springProperty>` reads a value from the Spring `Environment`, including Config Server values.
3. `<springProfile>` switches configuration by active profile.

A plain `logback.xml` is loaded by Logback before Spring starts, so neither extension works there.

### Common mistakes

- Concatenating strings into log messages.
- Logging `ex.getMessage()` instead of passing `ex`, losing the stack trace.
- Two SLF4J bindings on the classpath (for example Logback and `slf4j-simple`). SLF4J warns at startup and picks one; check `mvn dependency:tree`.
- Logging the same exception at every layer.
- Logging secrets or personal data.

### Exercises

1. Add a static logger to `OrderService` and log each step of `placeOrder` at the right level.
2. Log an exception three ways: `+ ex`, `{}` with `ex.getMessage()`, and `ex` as the last argument. Compare outputs.
3. Use the fluent API to log `orderId`, `total` and `items` as key-value pairs. You will see them become JSON fields in section 6.

### Key takeaways

- Code against SLF4J; Logback is the default implementation, swappable without code changes.
- Use placeholders, pass exceptions last, and log each exception once.
- Use `logback-spring.xml` when properties are not enough.

---

## 4. Console-based and file-based logging

**Learning objectives**

- Configure console and file output, and file rotation, with Boot properties.
- Write a custom rolling and asynchronous appender.
- Explain why containers should log to the console only.

### 4.1 Console output

By default Boot logs to the console only, using this pattern:

```text
2026-11-16T10:15:42.317Z  INFO 1 --- [order-service] [nio-8084-exec-3] [4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7] c.s.order.domain.OrderService : Placing order for user 1 sku KB-100 qty 2
```

| Part | Meaning |
| --- | --- |
| Timestamp | ISO-8601, millisecond precision |
| `INFO` | Level |
| `1` | Process ID |
| `[order-service]` | `spring.application.name` |
| `[nio-8084-exec-3]` | Thread name |
| `[4bf9...-00f0...]` | Trace ID and span ID, when tracing is on (section 7) |
| `c.s.order.domain.OrderService` | Logger name, abbreviated |
| Message | Your text |

Change the pattern with `logging.pattern.console`, colors with `spring.output.ansi.enabled`, and turn console output off with `logging.console.enabled=false`.

### 4.2 File output and rotation

```yaml
logging:
  file:
    name: logs/order-service.log           # or logging.file.path: logs  (file named spring.log)
  logback:
    rollingpolicy:
      file-name-pattern: logs/order-service-%d{yyyy-MM-dd}.%i.log.gz
      max-file-size: 50MB                  # roll when the file reaches this size
      max-history: 14                      # keep 14 days of archives
      total-size-cap: 2GB                  # delete oldest archives beyond this
      clean-history-on-start: false
```

With these properties, Boot writes to both console and file, rolls the file daily or at 50 MB, compresses archives with gzip, and deletes old ones. Without `total-size-cap`, a log storm can fill the disk and take the service down with it.

### 4.3 A custom file appender

When you need different formats per destination, or an application-specific audit log, write the appender yourself:

```xml
<configuration>
    <include resource="org/springframework/boot/logging/logback/defaults.xml"/>
    <include resource="org/springframework/boot/logging/logback/console-appender.xml"/>

    <appender name="AUDIT_FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/audit.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <fileNamePattern>logs/audit-%d{yyyy-MM-dd}.%i.log.gz</fileNamePattern>
            <maxFileSize>20MB</maxFileSize>
            <maxHistory>90</maxHistory>
            <totalSizeCap>5GB</totalSizeCap>
        </rollingPolicy>
        <encoder>
            <pattern>%d{ISO8601} %X{traceId:-} %logger{0} %msg%n</pattern>
        </encoder>
    </appender>

    <appender name="ASYNC_AUDIT" class="ch.qos.logback.classic.AsyncAppender">
        <appender-ref ref="AUDIT_FILE"/>
        <queueSize>8192</queueSize>
        <discardingThreshold>0</discardingThreshold>   <!-- never drop audit events -->
        <neverBlock>false</neverBlock>
    </appender>

    <!-- Only the audit logger writes here, and it does not also go to the console -->
    <logger name="AUDIT" level="INFO" additivity="false">
        <appender-ref ref="ASYNC_AUDIT"/>
    </logger>

    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
    </root>
</configuration>
```

```java
private static final Logger audit = LoggerFactory.getLogger("AUDIT");

audit.info("REFUND orderId={} amount={} by={}", orderId, amount, operator);
```

**AsyncAppender** moves file I/O off the request thread into a queue. It improves latency under load, with trade-offs you must choose consciously:

| Setting | Effect |
| --- | --- |
| `queueSize` | Buffer size. Larger absorbs bursts, uses memory. |
| `discardingThreshold` | When the queue is this full, `TRACE`/`DEBUG`/`INFO` events are dropped. Default 20% remaining. `0` keeps all. |
| `neverBlock` | `true` drops events instead of blocking when the queue is full. Good for performance, bad for audit. |
| Lost on crash | Events still in the queue are lost if the JVM dies abruptly. |

### 4.4 Console versus file: which one, where

| Environment | Recommendation | Why |
| --- | --- | --- |
| Laptop | Console, human-readable pattern | You read it in the IDE |
| VM or bare metal, no log agent | File with rotation | Survives restarts; something must collect it |
| Docker, Kubernetes | **Console only**, JSON | The platform captures stdout; an agent ships it (sections 15 and 16) |

The twelve-factor principle applies: an application should not concern itself with routing or storing its output. It writes events to stdout, one per line; the environment collects them. Files inside a container are lost when the container is removed, invisible to `docker logs`, and fill the container's writable layer.

### Common mistakes

- File logging inside containers.
- No `total-size-cap`, then a full disk.
- `neverBlock=true` on an audit log that must not lose events.
- Writing logs to a path the non-root container user cannot write to; Logback prints an error at startup and the file stays empty.

### Exercises

1. Configure file logging with rotation at 1 MB, generate load, and watch files roll and compress.
2. Add the `AUDIT` logger and write refunds to it. Confirm refunds do not appear on the console.
3. Benchmark `POST /orders` with synchronous and asynchronous file appenders and compare p99 latency.

### Key takeaways

- Boot properties cover console, file and rotation; use XML for multiple destinations or special loggers.
- Always cap total log size.
- In containers, log to stdout and let the platform collect.

---

## 5. Log levels and logging configuration

**Learning objectives**

- Choose the right level for each kind of event.
- Configure levels per package, per group, per environment, and at runtime.

### 5.1 The levels

| Level | Use it for | ShopSphere example | Enabled in production? |
| --- | --- | --- | --- |
| `ERROR` | A failure that needs human attention; an operation could not complete and the system did not recover | Unexpected exception in checkout; reconciliation job crashed | Yes |
| `WARN` | Something unexpected that the system handled, or a sign of trouble ahead | Payment declined; retrying Inventory call; circuit breaker opened | Yes |
| `INFO` | Significant business and lifecycle events, at a rate you can afford | Order placed; service started; configuration loaded | Yes |
| `DEBUG` | Detail useful when diagnosing a problem | Computed total; resolved instance for `inventory-service` | Off; enable temporarily |
| `TRACE` | Very fine detail, often from libraries | Full HTTP headers; SQL bind parameters | Off |

A useful test for `ERROR`: if this line appears at 3 a.m., should someone be woken? If not, it is probably `WARN`. Teams that log every 404 as `ERROR` learn to ignore `ERROR`.

### 5.2 Configuring levels

```yaml
logging:
  level:
    root: INFO
    com.shopsphere: INFO
    com.shopsphere.order.client: DEBUG          # this package only
    org.hibernate.SQL: DEBUG                    # SQL statements
    org.hibernate.orm.jdbc.bind: TRACE          # bind parameter values (never in production)
    org.springframework.web: INFO
  group:
    shopsphere-clients: com.shopsphere.order.client, com.shopsphere.inventory.client
```

**Groups** name several packages at once, so `logging.level.shopsphere-clients=DEBUG` turns them all on. Boot predefines two:

| Group | Packages |
| --- | --- |
| `web` | `org.springframework.core.codec`, `http`, `web`, `boot.actuate.endpoint.web`, `boot.web.servlet.ServletContextInitializerBeans` |
| `sql` | `org.springframework.jdbc.core`, `org.hibernate.SQL`, `org.jooq.tools.LoggerListener` |

Levels can come from any property source (Chapter 7 of the microservices guide): environment variables (`LOGGING_LEVEL_COM_SHOPSPHERE=DEBUG`), the Config Server, or command-line arguments.

### 5.3 Changing levels at runtime

The Actuator `loggers` endpoint changes a level on a running instance without a restart:

```bash
# Current level
curl -s localhost:8084/actuator/loggers/com.shopsphere.order | jq

# Enable DEBUG for the order package
curl -X POST localhost:8084/actuator/loggers/com.shopsphere.order \
     -H 'Content-Type: application/json' -d '{"configuredLevel":"DEBUG"}'

# Reset to inherited
curl -X POST localhost:8084/actuator/loggers/com.shopsphere.order \
     -H 'Content-Type: application/json' -d '{"configuredLevel":null}'
```

The change applies to that one instance, in memory, until restart. With three instances you call all three. Put a reminder in your incident checklist to reset it: a forgotten `DEBUG` on a hot path can multiply log volume by ten.

### 5.4 Per-environment defaults

| Environment | Root | `com.shopsphere` | Format |
| --- | --- | --- | --- |
| dev | `INFO` | `DEBUG` | Human-readable, colored |
| test / CI | `WARN` | `INFO` | Human-readable |
| staging | `INFO` | `INFO` | JSON |
| prod | `INFO` | `INFO` | JSON |

Keep staging identical to production, so you test the logs you will actually rely on.

### Common mistakes

- `ERROR` for expected business outcomes, which drowns real errors.
- `DEBUG` left on in production after an incident.
- Turning on `TRACE` for a whole framework package and flooding the output.
- Setting levels in code instead of configuration.

### Exercises

1. Review every log statement in Order Service and justify its level against the table in 5.1.
2. Create a `shopsphere-clients` group and turn it to `DEBUG` with one environment variable in Docker Compose.
3. Change a level with the `loggers` endpoint while running a load test, and measure the log volume difference.

### Key takeaways

- `ERROR` means someone should act; `WARN` means handled but notable; `INFO` is the business story; `DEBUG` is temporary.
- Configure levels per package and group, from configuration, and change them at runtime when diagnosing.

---

## 6. Structured logging (JSON)

**Learning objectives**

- Explain why machines need structured logs.
- Enable Boot's built-in ECS, Logstash or GELF JSON output.
- Add fields, rename or exclude them, and write a custom format.

### 6.1 Why structure

A plain log line is text written for humans:

```text
2026-11-16T10:15:42.317Z  WARN 1 --- [order-service] [nio-8084-exec-3] c.s.o.d.OrderService : Payment failed for order 9182: card_expired
```

To answer "how many payments failed with `card_expired` in the last hour", a log system has to parse this with a regular expression, and the regex breaks the day someone rewords the message. Structured logging writes each event as one JSON object, with each piece of information in its own field:

```json
{"@timestamp":"2026-11-16T10:15:42.317Z","level":"WARN","thread_name":"nio-8084-exec-3","logger_name":"com.shopsphere.order.domain.OrderService","message":"Payment failed","orderId":9182,"reason":"card_expired","traceId":"4bf92f3577b34da6a3ce929d0e0e4736","spanId":"00f067aa0ba902b7","application":"order-service"}
```

Now the query is a field filter: `reason = "card_expired"`. Fields survive message rewording, numbers stay numbers, and multi-line stack traces stay inside one event instead of being split into separate lines by the collector.

### 6.2 Built-in structured logging

Since Spring Boot 3.4, JSON logging is built in. No extra dependency.

```yaml
logging:
  structured:
    format:
      console: logstash        # ecs | logstash | gelf | fully qualified class name
      # file: ecs              # format for the file appender, if you use one
```

| Format | Origin | Choose it when |
| --- | --- | --- |
| `ecs` | Elastic Common Schema | You use Elasticsearch and Kibana; you want a standard field naming scheme |
| `logstash` | Logstash JSON encoder | Widely understood flat format; works well with Loki and most tools |
| `gelf` | Graylog Extended Log Format | You use Graylog |

This guide uses `logstash` because its flat field names (`level`, `message`, `traceId`) are simple to query in Loki. Pick one format for the whole system so every service's logs share field names.

Use a profile so developers still get readable logs locally:

```yaml
# application.yml (packaged)
spring:
  config:
    activate:
      on-profile: docker
logging:
  structured:
    format:
      console: logstash
```

### 6.3 What goes into each event

Boot's structured formats include, automatically:

- Timestamp, level, thread, logger name, message.
- The stack trace of an attached exception, as a single string field.
- Every **MDC** entry (section 7), including `traceId` and `spanId` when tracing is active.
- Every key-value pair added with the SLF4J fluent API (section 3.3).
- Service metadata such as the application name, version and environment, depending on format.

So this code:

```java
log.atWarn()
   .setMessage("Payment failed")
   .addKeyValue("orderId", orderId)
   .addKeyValue("reason", ex.getReason())
   .log();
```

produces the JSON event shown in 6.1, with `orderId` and `reason` as top-level fields.

### 6.4 Customizing the JSON

```yaml
logging:
  structured:
    format:
      console: logstash
    json:
      add:
        environment: ${SHOPSPHERE_ENV:local}         # constant field on every event
        region: eu-west-1
      rename:
        logger_name: logger                          # shorter field name
      exclude: "@version"                            # drop a field you never use
    ecs:                                             # only used by the ecs format
      service:
        name: ${spring.application.name}
        version: ${APP_VERSION:dev}
        environment: ${SHOPSPHERE_ENV:local}
```

For full control, implement `StructuredLogFormatter`:

```java
package com.shopsphere.common.logging;

public class ShopSphereLogFormatter implements StructuredLogFormatter<ILoggingEvent> {

    private final JsonWriter<ILoggingEvent> writer = JsonWriter.<ILoggingEvent>of(members -> {
        members.add("ts", event -> Instant.ofEpochMilli(event.getTimeStamp()).toString());
        members.add("level", ILoggingEvent::getLevel);
        members.add("logger", ILoggingEvent::getLoggerName);
        members.add("msg", ILoggingEvent::getFormattedMessage);
        members.add("traceId", event -> event.getMDCPropertyMap().get("traceId")).whenNotNull();
        members.add("orderId", event -> event.getMDCPropertyMap().get("orderId")).whenNotNull();
    }).withNewLineAtEnd();

    @Override
    public String format(ILoggingEvent event) {
        return writer.writeToString(event);
    }
}
```

```yaml
logging:
  structured:
    format:
      console: com.shopsphere.common.logging.ShopSphereLogFormatter
```

Prefer the built-in formats unless a downstream system demands a specific schema.

### 6.5 Before Boot 3.4

Older applications use `net.logstash.logback:logstash-logback-encoder` with a `LogstashEncoder` in `logback-spring.xml`. It is mature and flexible; when you upgrade to 3.4 or later, switch to the built-in support and remove the dependency.

### 6.6 Reading JSON logs locally

JSON is hard to read raw. Pipe it through `jq`:

```bash
docker compose logs -f order-service --no-log-prefix | jq -r '"\(.["@timestamp"]) \(.level) \(.message) \(.orderId // "")"'
docker compose logs order-service --no-log-prefix | jq 'select(.level=="ERROR")'
```

### Common mistakes

- Different JSON formats in different services, so the same query does not work everywhere.
- Logging a whole object with `toString()` into the message instead of adding the fields you need.
- Pretty-printed (multi-line) JSON: collectors expect one event per line.
- Putting sensitive values into MDC or key-value pairs; they now appear in every event.

### Exercises

1. Enable `logstash` format in the `docker` profile for every service and compare an event with the plain format.
2. Add `orderId` and `reason` with the fluent API to the payment-failure log, and filter on them with `jq`.
3. Throw an exception and confirm the whole stack trace is one JSON field, not many lines.
4. Add `environment` and `version` fields with `logging.structured.json.add`.

### Key takeaways

- JSON logs turn text searching into field filtering, and survive message changes.
- Boot 3.4 and later supports ECS, Logstash and GELF with one property.
- MDC and fluent key-value pairs become fields automatically. Keep one format across the system.

---

## 7. Correlation IDs and MDC

**Learning objectives**

- Explain how MDC attaches context to every log line on a thread.
- Implement a correlation ID filter and propagate the ID to downstream services.
- Handle thread pools, `@Async` and reactive code, where MDC does not follow automatically.
- Use the trace ID as the correlation ID, and baggage for business context.

### 7.1 The problem

Order Service handles 200 concurrent requests. Their log lines interleave. Without a shared ID, you cannot tell which `"Payment failed"` belongs to which `"Placing order"`, let alone find the matching lines in Payment Service.

A **correlation ID** is a unique value assigned when a request enters the system, attached to every log line it produces, and passed along on every downstream call.

### 7.2 MDC: Mapped Diagnostic Context

MDC is a per-thread map maintained by the logging library. Everything you put in it is available to every log statement on that thread, and Boot includes it in every log event (section 6.3).

```java
MDC.put("orderId", "9182");
log.info("Reserving stock");        // event now carries orderId=9182
MDC.remove("orderId");
```

MDC uses a `ThreadLocal`. That has two consequences you must design for:

- **Clean up.** Tomcat reuses threads. If you put a value and never remove it, the next request on that thread inherits it, and logs lie.
- **It does not cross threads.** Work handed to an executor, an `@Async` method or a reactive pipeline runs on another thread with an empty MDC.

### 7.3 A correlation ID filter

If you are not using distributed tracing yet, write a filter. With tracing on, use the trace ID instead (7.5); the pattern is still worth understanding.

```java
package com.shopsphere.common.logging;

@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class CorrelationIdFilter extends OncePerRequestFilter {

    public static final String HEADER = "X-Correlation-Id";
    public static final String MDC_KEY = "correlationId";

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {
        String id = Optional.ofNullable(request.getHeader(HEADER))          // 1
                .filter(v -> v.matches("[A-Za-z0-9-]{8,64}"))                // 2
                .orElseGet(() -> UUID.randomUUID().toString());
        MDC.put(MDC_KEY, id);                                                // 3
        response.setHeader(HEADER, id);                                      // 4
        try {
            chain.doFilter(request, response);
        } finally {
            MDC.remove(MDC_KEY);                                             // 5
        }
    }
}
```

1. Reuse the caller's ID if there is one, so the chain keeps one ID across services.
2. Validate it. A header is user input; an unvalidated value can inject fake log lines or huge strings.
3. Store it for every log line on this thread.
4. Return it, so a customer or support agent can quote it.
5. Always remove it, even when the request throws.

**Propagate it** on every outbound call, using an interceptor on the client builder so no call is forgotten:

```java
@Bean
RestClientCustomizer correlationIdPropagation() {
    return builder -> builder.requestInterceptor((request, body, execution) -> {
        String id = MDC.get(CorrelationIdFilter.MDC_KEY);
        if (id != null) {
            request.getHeaders().set(CorrelationIdFilter.HEADER, id);
        }
        return execution.execute(request, body);
    });
}
```

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant O as Order
    participant I as Inventory
    C->>G: POST /orders
    Note over G: no header: generate id=7f3a...
    G->>O: X-Correlation-Id: 7f3a...
    Note over O: MDC correlationId=7f3a...<br/>every log line carries it
    O->>I: X-Correlation-Id: 7f3a... (interceptor)
    Note over I: MDC correlationId=7f3a...
    I-->>O: 201
    O-->>G: 201, X-Correlation-Id: 7f3a...
    G-->>C: 201, X-Correlation-Id: 7f3a...
```

### 7.4 Crossing thread boundaries

**Executors and `@Async`.** Copy MDC when the task is submitted, restore it when it runs:

```java
public class MdcTaskDecorator implements TaskDecorator {
    @Override
    public Runnable decorate(Runnable task) {
        Map<String, String> context = MDC.getCopyOfContextMap();     // captured on the submitting thread
        return () -> {
            Map<String, String> previous = MDC.getCopyOfContextMap();
            try {
                if (context != null) MDC.setContextMap(context); else MDC.clear();
                task.run();
            } finally {
                if (previous != null) MDC.setContextMap(previous); else MDC.clear();
            }
        };
    }
}

@Bean
ThreadPoolTaskExecutorCustomizer mdcPropagation() {
    return executor -> executor.setTaskDecorator(new MdcTaskDecorator());
}
```

With Micrometer Tracing, Boot can propagate the full observation context, which includes trace IDs in MDC, through its auto-configured executor: set `spring.task.execution.propagate-context=true`.

**Reactive code (WebClient, WebFlux).** A reactive pipeline hops threads constantly. Enable automatic context propagation with `spring.reactor.context-propagation=auto`, so Micrometer restores the observation context, and with it MDC, on each operator.

### 7.5 The trace ID is your correlation ID

Once distributed tracing is enabled (sections 17 to 20), Micrometer Tracing:

- reads or creates a W3C `traceparent` header on every incoming request,
- puts `traceId` and `spanId` into MDC automatically,
- propagates `traceparent` on every outgoing call made with builder-created clients,
- cleans up when the request ends.

That is everything the filter above does, using a standard every tool understands, and it connects logs to traces. **Use the trace ID as the correlation ID** and delete the custom filter. To give it to customers, return it in a response header:

```java
@Component
public class TraceIdResponseFilter extends OncePerRequestFilter {

    private final Tracer tracer;

    public TraceIdResponseFilter(Tracer tracer) { this.tracer = tracer; }

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {
        Span span = tracer.currentSpan();
        if (span != null) {
            res.setHeader("X-Trace-Id", span.context().traceId());
        }
        chain.doFilter(req, res);
    }
}
```

Boot's default console pattern already prints `[traceId-spanId]` when tracing is active, controlled by `logging.pattern.correlation`.

### 7.6 Baggage: business context across services

Sometimes you want a business key, such as the customer's tier or the order ID, on every log line in every service. **Baggage** is key-value data that travels with the trace context across process boundaries.

```yaml
management:
  tracing:
    baggage:
      remote-fields: order-id, customer-tier      # sent as HTTP headers to downstream services
      correlation:
        fields: order-id, customer-tier           # also copied into MDC on every service
```

```java
try (BaggageInScope scope = tracer.createBaggageInScope("order-id", order.getId().toString())) {
    inventoryClient.reserve(...);      // Inventory's logs now carry order-id too
    paymentClient.charge(...);
}
```

Baggage is sent on every downstream request. Keep it to a few small, non-sensitive values.

### Common mistakes

- `MDC.put` without `MDC.remove` in `finally`: context leaks to the next request on that thread.
- Expecting MDC to appear in `@Async` methods, executors or reactive code without propagation.
- Trusting an incoming correlation header without validation.
- Building a custom correlation scheme alongside tracing, so every line has two unrelated IDs.

### Exercises

1. Implement `CorrelationIdFilter` and the RestClient interceptor. Place an order and grep all services' logs for the ID.
2. Remove the `finally` block, run a load test, and find a log line carrying another request's ID.
3. Send the notification from an `@Async` method and observe the missing ID. Fix it with the task decorator.
4. After section 18, replace the filter with the trace ID and add `X-Trace-Id` to responses.

### Key takeaways

- MDC attaches context to every log line on a thread. Always clean it up; propagate it explicitly across threads.
- A correlation ID must be created once at the edge and passed on every hop.
- With tracing, the trace ID is the correlation ID, and baggage carries business keys.

---

# Part III: Health and metrics

## 8. Spring Boot Actuator

**Learning objectives**

- Explain Actuator's role as the application's observability surface.
- Expose the endpoints needed for health, metrics and logging, and nothing more.
- Secure Actuator and separate it from business traffic.

### 8.1 What Actuator provides

Actuator adds production-ready endpoints and the instrumentation behind them. For observability it is the switchboard: Micrometer metrics, Micrometer Tracing, health indicators, logger control and build information are all auto-configured through it.

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

```mermaid
flowchart LR
    subgraph app["order-service"]
        H[Health indicators<br/>db, diskSpace, custom]
        MR[MeterRegistry<br/>Micrometer]
        OR[ObservationRegistry]
        LG[Logging system]
    end
    subgraph ep["/actuator endpoints"]
        e1["/health, /health/liveness, /health/readiness"]
        e2["/metrics"]
        e3["/prometheus"]
        e4["/loggers"]
        e5["/info"]
    end
    H --> e1
    MR --> e2
    MR --> e3
    OR --> MR
    OR -- spans --> TR[Tracing exporter]
    LG --> e4
    e1 --> D[Docker / Kubernetes probes]
    e3 --> P[Prometheus]
    e4 --> OP[Operators]
```

### 8.2 Endpoints that matter for observability

| Endpoint | Purpose | Who calls it | Expose over HTTP? |
| --- | --- | --- | --- |
| `health` | Aggregate status; liveness and readiness groups | Load balancers, Docker, Kubernetes, Eureka | Yes |
| `info` | Build version, Git commit, custom info | Humans, deployment tooling | Yes |
| `prometheus` | All metrics in Prometheus text or OpenMetrics format | Prometheus | Yes, internal network only |
| `metrics` | Browse metrics by name and tag | Humans, debugging | Internal only |
| `loggers` | Read and change log levels | Operators | Internal, authenticated |
| `env`, `configprops` | Effective configuration (masked) | Operators | Internal, authenticated |
| `threaddump` | All thread stacks | Operators during incidents | Internal, authenticated |
| `heapdump` | Full heap snapshot | Operators | Avoid; contains secrets and personal data |

### 8.3 Configuration for ShopSphere

Put this in the Config Server's shared `application.yml`, so every service gets it:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus,metrics,loggers
  endpoint:
    health:
      probes:
        enabled: true                 # /health/liveness and /health/readiness
      show-details: when-authorized
      show-components: always         # component names, without details, for everyone
  info:
    env:
      enabled: true
    java:
      enabled: true
    git:
      mode: simple
  metrics:
    tags:
      application: ${spring.application.name}     # every metric gets application="order-service"

info:
  app:
    name: ${spring.application.name}
    version: ${APP_VERSION:dev}
```

The `application` common tag is essential. Without it, every service exports identical metric names and you cannot tell them apart in Prometheus beyond the scrape `job` and `instance` labels.

### 8.4 Separate port and security

```yaml
management:
  server:
    port: 9080        # Actuator on its own port; never routed by the API gateway
```

On a separate management port, Prometheus and probes reach Actuator inside the network while the public gateway only forwards the business port. Add Spring Security for anything beyond health and info:

```java
@Bean
@Order(1)
SecurityFilterChain actuatorChain(HttpSecurity http) throws Exception {
    http.securityMatcher(EndpointRequest.toAnyEndpoint())
        .authorizeHttpRequests(auth -> auth
            .requestMatchers(EndpointRequest.to("health", "info", "prometheus")).permitAll()
            .anyRequest().hasRole("OPS"))
        .httpBasic(Customizer.withDefaults());
    return http.build();
}
```

`prometheus` is left open here because it is only reachable on the internal network. If that is not guaranteed, protect it too and give Prometheus credentials (section 11.3).

### Common mistakes

- `include: "*"` on a port reachable from the internet.
- No `application` tag, so metrics from six services are mixed together.
- Changing the management port and forgetting to update Prometheus targets and health checks.

### Exercises

1. Apply the configuration above to all services through Config Server and verify each `/actuator` listing.
2. Move Actuator to port 9080 in one service and update its Compose health check.
3. Call `/actuator/info` and confirm it reports the Git commit (add the `git-commit-id-maven-plugin`).

### Key takeaways

- Actuator is where health, metrics, tracing and log control are wired.
- Expose a short explicit list, add an `application` tag to every metric, and keep management traffic internal.

---

## 9. Application health checks

**Learning objectives**

- Explain how health indicators aggregate into one status.
- Configure liveness and readiness groups correctly.
- Write a custom indicator, and wire health into Docker, Kubernetes and Eureka.

### 9.1 How health is computed

Each `HealthIndicator` bean reports a `Status` (`UP`, `DOWN`, `OUT_OF_SERVICE`, `UNKNOWN`) and optional details. The health endpoint asks every indicator in a group, then the `StatusAggregator` picks the most severe status, and the HTTP status mapper turns it into a response code.

| Aggregated status | HTTP | Meaning to a load balancer |
| --- | --- | --- |
| `UP` | 200 | Send traffic |
| `UNKNOWN` | 200 | Send traffic |
| `OUT_OF_SERVICE` | 503 | Remove from rotation |
| `DOWN` | 503 | Remove from rotation |

Boot auto-registers indicators for what it finds: `db` (a validation query per `DataSource`), `mongo`, `redis`, `diskSpace`, `ping`, `livenessState`, `readinessState`, and `discoveryComposite` when Eureka is present.

### 9.2 Liveness and readiness

| Probe | Question | On failure | Include |
| --- | --- | --- | --- |
| Liveness | Is this process broken beyond self-repair? | Restart the container | `livenessState` only |
| Readiness | Can it serve traffic right now? | Stop routing to it; no restart | `readinessState` plus hard dependencies |
| Startup (Kubernetes) | Has it finished starting? | Keep waiting, then restart | Usually the liveness endpoint, with a longer budget |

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
          show-details: always
```

**Never put a shared dependency in liveness.** If PostgreSQL blips and every Order Service instance's liveness depends on it, the orchestrator restarts all of them at once. The database recovers; your service is now cold-starting under full load.

**Decide hard versus soft dependencies.** Order Service cannot work without its database: readiness. It can still take orders while Notification Service is down: not in readiness, and arguably not a health indicator at all. A metric and an alert cover it better.

Boot changes these states itself. Readiness is `REFUSING_TRAFFIC` until the application is fully started; on graceful shutdown it flips back, so traffic drains before the process stops. You can change them in code too:

```java
@Component
public class MaintenanceSwitch {
    private final ApplicationEventPublisher events;
    public MaintenanceSwitch(ApplicationEventPublisher events) { this.events = events; }

    public void drain() {
        AvailabilityChangeEvent.publish(events, this, ReadinessState.REFUSING_TRAFFIC);
    }
}
```

### 9.3 A custom health indicator

```java
package com.shopsphere.payment.health;

import org.springframework.boot.health.contributor.Health;            // Boot 3: org.springframework.boot.actuate.health
import org.springframework.boot.health.contributor.HealthIndicator;

@Component("paymentGateway")
public class PaymentGatewayHealthIndicator implements HealthIndicator {

    private final PaymentGatewayClient gateway;

    public PaymentGatewayHealthIndicator(PaymentGatewayClient gateway) {
        this.gateway = gateway;
    }

    @Override
    public Health health() {
        long start = System.nanoTime();
        try {
            gateway.ping();                                  // a cheap call with a 500 ms timeout
            long ms = (System.nanoTime() - start) / 1_000_000;
            return Health.up().withDetail("latencyMs", ms).build();
        } catch (Exception ex) {
            return Health.down().withDetail("error", ex.getClass().getSimpleName()).build();
        }
    }
}
```

Rules for indicators:

- **Fast.** Health is called every few seconds by several callers. Give remote checks a short timeout.
- **Cheap.** Ping, do not run a business query.
- **No secrets in details.** Exception messages can contain connection strings.
- **Consider caching** an expensive result for a few seconds.

### 9.4 Wiring health into the platform

**Docker Compose:**

```yaml
order-service:
  healthcheck:
    test: ["CMD-SHELL", "curl -fs http://localhost:8084/actuator/health/readiness || exit 1"]
    interval: 10s
    timeout: 3s
    retries: 6
    start_period: 40s
```

**Kubernetes:**

```yaml
livenessProbe:
  httpGet: { path: /actuator/health/liveness, port: 9080 }
  periodSeconds: 10
  failureThreshold: 3
readinessProbe:
  httpGet: { path: /actuator/health/readiness, port: 9080 }
  periodSeconds: 5
  failureThreshold: 3
startupProbe:
  httpGet: { path: /actuator/health/liveness, port: 9080 }
  periodSeconds: 5
  failureThreshold: 30          # up to 150 s to start
```

**Eureka:** `eureka.client.healthcheck.enabled=true` makes the registered status follow the health endpoint, so callers stop receiving an instance whose database is down.

### 9.5 Health is not monitoring

A health endpoint is a binary snapshot for machines making routing decisions. It does not tell you that latency doubled or that 4% of payments fail. Export health as a metric too, so you can graph and alert on it: Prometheus' `up` metric covers "is the endpoint reachable", and Boot can export health status as a gauge if you register one from the `HealthEndpoint`.

### Common mistakes

- Database in liveness: mass restarts during a database blip.
- Slow indicators with no timeout: probes time out and healthy instances are killed.
- Optional dependencies in readiness: one non-critical outage removes every instance.
- Using health checks as the only monitoring.

### Exercises

1. Configure liveness and readiness groups for every service, deciding per dependency whether it is hard or soft.
2. Implement `PaymentGatewayHealthIndicator` with a toggleable fake and watch readiness go to 503 in `docker compose ps`.
3. Stop MySQL and observe which services become unready. Confirm none restart.

### Key takeaways

- Health aggregates indicators; the worst status wins and maps to 200 or 503.
- Liveness restarts, readiness reroutes. Dependencies belong only in readiness, and only hard ones.
- Health is for routing decisions; metrics are for monitoring.

---

## 10. Metrics with Micrometer

**Learning objectives**

- Explain Micrometer's registry and meter model, and dimensional metrics.
- Use every meter type correctly, with good names and safe tags.
- Use the Observation API to get metrics and traces from one instrumentation point.
- Configure histograms, percentiles and SLO buckets.

### 10.1 Micrometer in one picture

Micrometer is a vendor-neutral metrics facade, the SLF4J of metrics. You record measurements against a `MeterRegistry`; a registry implementation exports them to Prometheus, OTLP, Datadog, CloudWatch or others.

```mermaid
flowchart LR
    A[Your code<br/>counter.increment] --> R[MeterRegistry]
    B[Auto-instrumentation<br/>HTTP, JVM, Hikari, Tomcat,<br/>RestClient, Resilience4j] --> R
    O[Observation API] --> R
    R --> P[PrometheusMeterRegistry<br/>pull: /actuator/prometheus]
    R --> Q[OtlpMeterRegistry<br/>push: OTLP]
    R --> S[Other registries]
```

### 10.2 Dimensional metrics

A meter is identified by a **name** and a set of **tags** (key-value pairs). Each unique combination is one time series.

```text
http.server.requests{application=order-service, method=POST, uri=/api/v1/orders, status=201, outcome=SUCCESS}
http.server.requests{application=order-service, method=POST, uri=/api/v1/orders, status=409, outcome=CLIENT_ERROR}
```

You can then aggregate in any direction at query time: all requests, by status, by URI, by service. Note `uri` is the **template** `/api/v1/orders/{id}`, not the actual path; otherwise each order ID would be a new series.

### 10.3 Meter types

| Type | Measures | Example | Exported to Prometheus as |
| --- | --- | --- | --- |
| `Counter` | A count that only goes up | Orders placed | `shopsphere_orders_placed_total` |
| `Gauge` | A current value that goes up and down | Items in a queue, open carts | `shopsphere_carts_open` |
| `Timer` | Count, total time and maximum of events; optional histogram | Checkout duration | `_seconds_count`, `_seconds_sum`, `_seconds_max`, `_seconds_bucket` |
| `DistributionSummary` | Distribution of non-time values | Order value, items per order | `_count`, `_sum`, `_max`, `_bucket` |
| `LongTaskTimer` | Tasks currently running and how long | Nightly reconciliation job in progress | `_active_count`, `_duration_sum` |
| `FunctionCounter` / `FunctionTimer` | Values read from an existing object | Cache hit count from a cache library | Counter / timer |

**Counters versus gauges:** never use a gauge for something that only increases. Counters survive restarts correctly in queries (`rate()` handles resets); gauges of cumulative values do not.

### 10.4 Business metrics for ShopSphere

```java
package com.shopsphere.order.metrics;

@Component
public class OrderMetrics {

    private final MeterRegistry registry;
    private final Timer checkoutTimer;
    private final DistributionSummary orderValue;
    private final AtomicInteger pendingOrders = new AtomicInteger();

    public OrderMetrics(MeterRegistry registry) {
        this.registry = registry;

        this.checkoutTimer = Timer.builder("shopsphere.checkout.duration")       // 1
                .description("Time to place an order end to end")
                .publishPercentileHistogram()                                    // 2
                .serviceLevelObjectives(Duration.ofMillis(500), Duration.ofSeconds(1), Duration.ofSeconds(2))
                .register(registry);

        this.orderValue = DistributionSummary.builder("shopsphere.order.value")
                .baseUnit("eur")
                .description("Order total")
                .serviceLevelObjectives(25, 50, 100, 250, 500)
                .register(registry);

        Gauge.builder("shopsphere.orders.pending", pendingOrders, AtomicInteger::get)   // 3
                .description("Orders currently in PENDING state in this instance")
                .register(registry);
    }

    public void placed(String outcome, String paymentMethod) {                   // 4
        Counter.builder("shopsphere.orders.placed")
                .tag("outcome", outcome)                  // paid | out_of_stock | payment_failed | error
                .tag("payment_method", paymentMethod)     // card | paypal | gift_card
                .register(registry)                       // returns the existing counter if already registered
                .increment();
    }

    public <T> T timeCheckout(Supplier<T> work) { return checkoutTimer.record(work); }
    public void recordValue(BigDecimal total) { orderValue.record(total.doubleValue()); }
    public void pendingIncrement() { pendingOrders.incrementAndGet(); }
    public void pendingDecrement() { pendingOrders.decrementAndGet(); }
}
```

1. Names use dot notation; each registry converts them. Prometheus gets `shopsphere_checkout_duration_seconds`.
2. A percentile histogram exports buckets so Prometheus can compute any percentile across all instances (10.6).
3. A gauge holds a **reference** to a value and reads it at scrape time. Keep a strong reference to the `AtomicInteger`; if it is garbage-collected, the gauge reports `NaN`.
4. Tags take values from a small fixed set. Never `orderId`, `userId` or a free-text error message.

### 10.5 Naming and tagging rules

- **Prefix** business metrics with the system: `shopsphere.`.
- **Name the thing measured**, not the type: `shopsphere.orders.placed`, not `shopsphere.orders.counter`.
- **Units in base units**: seconds, bytes. Micrometer appends `_seconds`, `_bytes` for Prometheus.
- **Tags have bounded values.** As a rule of thumb, keep the product of all tag cardinalities for one metric in the low thousands.
- **Same tag keys across services** (`outcome`, `payment_method`), so dashboards work everywhere.

Common tags for every meter:

```yaml
management:
  metrics:
    tags:
      application: ${spring.application.name}
      environment: ${SHOPSPHERE_ENV:local}
```

Protect against accidental cardinality explosions with a `MeterFilter`:

```java
@Bean
MeterFilter limitUriTags() {
    return MeterFilter.maximumAllowableTags("http.server.requests", "uri", 100, MeterFilter.deny());
}
```

### 10.6 Percentiles: client-side versus histogram

Two ways to get "p95 latency":

| | `publishPercentiles(0.95)` | `publishPercentileHistogram()` |
| --- | --- | --- |
| Computed | In each application instance | In Prometheus, from buckets |
| Aggregate across instances | **No.** You cannot average percentiles | Yes: `histogram_quantile` over summed buckets |
| Cost | Few series | One series per bucket (about 70 by default, fewer with SLO buckets only) |
| Use | Single-instance debugging | Production, multi-instance services |

Enable histograms for HTTP server requests across all services:

```yaml
management:
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true
        http.client.requests: true
      slo:
        http.server.requests: 100ms, 250ms, 500ms, 1s, 2s
      maximum-expected-value:
        http.server.requests: 10s
```

### 10.7 What Boot instruments for you

| Area | Metrics |
| --- | --- |
| HTTP server | `http.server.requests` by `uri`, `method`, `status`, `outcome`, `exception` |
| HTTP clients (builder-created) | `http.client.requests` by `client.name`, `uri`, `method`, `status` |
| JVM | `jvm.memory.used`, `jvm.memory.max`, `jvm.gc.pause`, `jvm.threads.live`, `jvm.classes.loaded` |
| Process and system | `process.cpu.usage`, `system.cpu.usage`, `process.uptime`, `process.files.open` |
| Tomcat | `tomcat.threads.busy`, `tomcat.threads.config.max`, `tomcat.sessions.active.current` |
| Connection pool | `hikaricp.connections.active`, `.idle`, `.pending`, `.max`, `.usage` |
| Spring Data repositories | `spring.data.repository.invocations` |
| Logback | `logback.events` by `level`: a free error-rate signal |
| Resilience4j | `resilience4j.circuitbreaker.state`, `.calls`, `.failure.rate` |
| Executors, caches | `executor.*`, `cache.gets`, `cache.puts` (when registered) |

### 10.8 The Observation API: one instrumentation, metrics and traces

Spring Boot's instrumentation is built on Micrometer's **Observation API**. One observation produces a timer (metric) and, when tracing is on, a span. Use it for your own important operations instead of writing timers and spans separately:

```java
@Service
public class ReservationOrchestrator {

    private final ObservationRegistry observations;
    private final InventoryClient inventory;

    public ReservationOrchestrator(ObservationRegistry observations, InventoryClient inventory) {
        this.observations = observations;
        this.inventory = inventory;
    }

    public ReservationDto reserve(long orderId, String sku, int qty) {
        return Observation.createNotStarted("shopsphere.inventory.reserve", observations)
                .contextualName("reserve-stock")                       // span name
                .lowCardinalityKeyValue("sku.category", categoryOf(sku)) // tag on metric AND span
                .highCardinalityKeyValue("order.id", String.valueOf(orderId)) // span only
                .observe(() -> inventory.reserve(new ReserveStockRequest(orderId, sku, qty)));
    }
}
```

- **Low-cardinality** key-values go on both the metric and the span.
- **High-cardinality** key-values go on the span only, so you can search traces by `order.id` without creating a series per order.

The annotation form needs AOP on the classpath (`spring-boot-starter-aspectj` in Boot 4, `spring-boot-starter-aop` in Boot 3) and one property:

```yaml
management:
  observations:
    annotations:
      enabled: true
```

```java
@Observed(name = "shopsphere.payment.charge", contextualName = "charge-card")
public PaymentDto charge(ChargeRequest request) { ... }
```

### Common mistakes

- High-cardinality tags: `userId`, `orderId`, raw URLs, exception messages.
- Averaging per-instance percentiles in dashboards. The result is mathematically meaningless.
- Gauges over values that are garbage-collected, reporting `NaN`.
- Creating meters per request without `register` returning the cached instance (memory grows).
- Clients built with `new RestTemplate()`, which produce no `http.client.requests` metrics.

### Exercises

1. Implement `OrderMetrics` and call it from every outcome path of `placeOrder`.
2. Browse `/actuator/metrics/shopsphere.orders.placed?tag=outcome:paid` after a few orders.
3. Add a `userId` tag, place 1 000 orders from distinct users, and count the series at `/actuator/prometheus`. Remove it.
4. Wrap the reservation call in an `Observation` and confirm the new timer appears.

### Key takeaways

- Micrometer is a facade with dimensional meters; choose counter, gauge, timer or summary by what you measure.
- Tag values must be bounded. High-cardinality detail belongs in traces.
- Use histograms, not client-side percentiles, for services with more than one instance.
- The Observation API gives you a metric and a span from one instrumentation point.

---

## 11. Prometheus integration

**Learning objectives**

- Describe Prometheus' pull model, data model and storage.
- Expose metrics from Spring Boot and configure scraping, including service discovery.
- Write the PromQL queries you will use every day, and recording rules.

### 11.1 How Prometheus works

```mermaid
flowchart LR
    subgraph targets["Targets"]
        A["order-service<br/>/actuator/prometheus"]
        B["payment-service<br/>/actuator/prometheus"]
        C["inventory-service x3"]
    end
    SD["Service discovery<br/>static, Docker, Eureka, Kubernetes"] --> S
    S["Scraper<br/>every 15 s"] -- HTTP GET --> targets
    S --> TSDB[("Time-series database<br/>local disk")]
    TSDB --> Q[PromQL engine]
    Q --> G[Grafana]
    Q --> R[Rule evaluator]
    R -- recording rules --> TSDB
    R -- alerts --> AM[Alertmanager]
```

- **Pull model.** Prometheus calls each target's metrics endpoint on an interval. A target that stops answering is immediately visible: the synthetic metric `up` becomes `0`.
- **Data model.** Every series is a metric name plus labels, holding (timestamp, float) samples.
- **Storage.** A local time-series database, 15 days retention by default (`--storage.tsdb.retention.time`). For long-term, high-availability storage, Prometheus remote-writes to systems such as Grafana Mimir or Thanos.
- **Labels on scrape.** Prometheus adds `job` (the scrape job) and `instance` (host:port) to every series it scrapes.

### 11.2 Exposing metrics from Spring Boot

```xml
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

With Actuator and `prometheus` in the exposure list, `GET /actuator/prometheus` returns:

```text
# HELP shopsphere_orders_placed_total
# TYPE shopsphere_orders_placed_total counter
shopsphere_orders_placed_total{application="order-service",outcome="paid",payment_method="card"} 1842.0
shopsphere_orders_placed_total{application="order-service",outcome="out_of_stock",payment_method="card"} 37.0
# HELP http_server_requests_seconds
# TYPE http_server_requests_seconds histogram
http_server_requests_seconds_bucket{application="order-service",method="POST",outcome="SUCCESS",status="201",uri="/api/v1/orders",le="0.5"} 1790
http_server_requests_seconds_count{application="order-service",method="POST",outcome="SUCCESS",status="201",uri="/api/v1/orders"} 1842
http_server_requests_seconds_sum{application="order-service",method="POST",outcome="SUCCESS",status="201",uri="/api/v1/orders"} 512.43
```

If you use `spring-boot-starter-opentelemetry` (section 18) only for traces, it also brings an OTLP metrics registry that pushes metrics. Since Prometheus scrapes in this design, disable the push: `management.otlp.metrics.export.enabled=false`.

### 11.3 Scrape configuration

```yaml
# observability/prometheus/prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s
  external_labels:
    cluster: shopsphere-local

rule_files:
  - /etc/prometheus/rules/*.yml

alerting:
  alertmanagers:
    - static_configs:
        - targets: ["alertmanager:9093"]

scrape_configs:

  # Fixed services, by Compose service name
  - job_name: shopsphere-platform
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ["config-server:8888", "eureka-server:8761", "api-gateway:8080"]

  # Business services discovered from Eureka: scales automatically
  - job_name: shopsphere-services
    metrics_path: /actuator/prometheus
    eureka_sd_configs:
      - server: http://eureka-server:8761/eureka
        refresh_interval: 30s
    relabel_configs:
      - source_labels: [__meta_eureka_app_name]
        target_label: eureka_app
        action: replace

  # Prometheus itself
  - job_name: prometheus
    static_configs:
      - targets: ["localhost:9090"]
```

**Service discovery options:**

| Mechanism | Config | Use when |
| --- | --- | --- |
| `static_configs` | Fixed list | Few, fixed targets |
| `eureka_sd_configs` | Eureka server URL | ShopSphere-style Spring Cloud systems |
| `docker_sd_configs` | Docker socket, with label filters | Plain Docker hosts |
| `kubernetes_sd_configs` | Kubernetes API | Kubernetes (often via the Prometheus Operator's `ServiceMonitor`) |

If Actuator is on a separate management port, register it in Eureka metadata (`eureka.instance.metadata-map.management.port: 9080`) and relabel `__address__` to use it.

If `/actuator/prometheus` requires authentication, add `basic_auth` to the scrape job with a `password_file`, never an inline password.

### 11.4 PromQL essentials

Counters only increase, so you almost always look at their rate of change.

| Question | PromQL |
| --- | --- |
| Is every target up? | `up{job=~"shopsphere.*"}` |
| Requests per second, per service | `sum by (application) (rate(http_server_requests_seconds_count[5m]))` |
| Error ratio (5xx) per service | `sum by (application) (rate(http_server_requests_seconds_count{status=~"5.."}[5m])) / sum by (application) (rate(http_server_requests_seconds_count[5m]))` |
| p95 latency per service | `histogram_quantile(0.95, sum by (application, le) (rate(http_server_requests_seconds_bucket[5m])))` |
| Average latency | `sum(rate(http_server_requests_seconds_sum[5m])) / sum(rate(http_server_requests_seconds_count[5m]))` |
| Orders per minute, by outcome | `sum by (outcome) (rate(shopsphere_orders_placed_total[5m])) * 60` |
| Orders in the last hour | `sum(increase(shopsphere_orders_placed_total{outcome="paid"}[1h]))` |
| Heap used percentage | `sum by (instance) (jvm_memory_used_bytes{area="heap"}) / sum by (instance) (jvm_memory_max_bytes{area="heap"})` |
| Threads waiting for a DB connection | `max by (application) (hikaricp_connections_pending)` |
| Slowest downstream calls from Order | `histogram_quantile(0.95, sum by (client_name, le) (rate(http_client_requests_seconds_bucket{application="order-service"}[5m])))` |
| Open circuit breakers | `resilience4j_circuitbreaker_state{state="open"} == 1` |

Rules of thumb:

- `rate()` over counters, never raw counter values on a graph.
- The range (`[5m]`) should be at least four times the scrape interval.
- `sum by (...)` **before** `histogram_quantile`, and always keep `le` in the `by` clause.
- Apply `rate()` first, then `sum`. `rate(sum(...))` is wrong.

### 11.5 Recording rules

Expensive queries used on many dashboards and in alerts should be precomputed:

```yaml
# observability/prometheus/rules/recording.yml
groups:
  - name: shopsphere-recording
    interval: 30s
    rules:
      - record: application:http_requests:rate5m
        expr: sum by (application) (rate(http_server_requests_seconds_count[5m]))

      - record: application:http_errors:ratio5m
        expr: |
          sum by (application) (rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
          /
          sum by (application) (rate(http_server_requests_seconds_count[5m]))

      - record: application:http_latency:p95_5m
        expr: histogram_quantile(0.95, sum by (application, le) (rate(http_server_requests_seconds_bucket[5m])))
```

The naming convention `level:metric:operation` tells readers what was aggregated and how.

### 11.6 Running Prometheus

```yaml
prometheus:
  image: prom/prometheus:v3.5.0
  command:
    - --config.file=/etc/prometheus/prometheus.yml
    - --storage.tsdb.retention.time=15d
    - --web.enable-lifecycle                   # POST /-/reload to reload config
    - --web.enable-remote-write-receiver       # Tempo pushes span metrics here (section 20)
    - --enable-feature=exemplar-storage        # trace exemplars (section 21)
  volumes:
    - ./observability/prometheus:/etc/prometheus:ro
    - prometheus-data:/prometheus
  ports: ["9090:9090"]
```

Open `http://localhost:9090/targets` first. Every target should be `UP`. If not, the error column says why: connection refused, 404 (wrong path), 401 (authentication), or a timeout.

### Common mistakes

- Graphing raw counter values instead of `rate()`.
- `histogram_quantile` without `le` in the aggregation.
- Scraping `localhost:8084` from inside the Prometheus container.
- Short `rate` windows that produce gaps.
- Forgetting the Prometheus registry dependency, so `/actuator/prometheus` returns 404.

### Exercises

1. Add the registry to all services, start Prometheus, and get every target `UP`.
2. Switch the business services to Eureka discovery, scale Inventory to three, and watch three targets appear.
3. Write the queries for orders per minute by outcome and p95 checkout latency, and explain each function.
4. Add the recording rules and query them in the Prometheus UI.

### Key takeaways

- Prometheus pulls metrics on an interval, stores them locally, and evaluates rules.
- Use service discovery so scaling needs no config changes.
- `rate()` for counters, `histogram_quantile` over summed buckets for latency, recording rules for expensive queries.

---

## 12. Grafana installation and configuration

**Learning objectives**

- Run Grafana in Docker with persistent storage.
- Provision data sources and dashboards as code.
- Configure authentication and basic security.

### 12.1 What Grafana is

Grafana is a visualization and exploration front end. It stores no telemetry itself; it queries data sources such as Prometheus, Loki and Tempo, and adds dashboards, the Explore view, correlations between signals, and alerting.

### 12.2 Running Grafana

```yaml
grafana:
  image: grafana/grafana:12.1.0
  ports: ["3000:3000"]
  environment:
    GF_SECURITY_ADMIN_USER: admin
    GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_ADMIN_PASSWORD:-admin_dev_pw}
    GF_USERS_ALLOW_SIGN_UP: "false"
    GF_FEATURE_TOGGLES_ENABLE: traceqlEditor
  volumes:
    - grafana-data:/var/lib/grafana                                   # users, manual dashboards, settings
    - ./observability/grafana/provisioning:/etc/grafana/provisioning:ro
    - ./observability/grafana/dashboards:/var/lib/grafana/dashboards:ro
  depends_on: [prometheus, loki, tempo]
```

Open `http://localhost:3000` and log in. Every setting in `grafana.ini` can be overridden with an environment variable named `GF_<SECTION>_<KEY>`.

### 12.3 Provisioning: configuration as code

Clicking data sources into the UI works once and is lost on the next fresh environment. Provisioning files load at startup and keep every environment identical.

```text
observability/grafana/
├── provisioning/
│   ├── datasources/
│   │   └── datasources.yml
│   └── dashboards/
│       └── dashboards.yml
└── dashboards/
    ├── shopsphere-overview.json
    └── jvm-micrometer.json
```

```yaml
# provisioning/datasources/datasources.yml  (Section 21 adds the cross-signal links)
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    uid: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    jsonData:
      timeInterval: 15s          # match the scrape interval

  - name: Loki
    type: loki
    uid: loki
    access: proxy
    url: http://loki:3100

  - name: Tempo
    type: tempo
    uid: tempo
    access: proxy
    url: http://tempo:3200
```

```yaml
# provisioning/dashboards/dashboards.yml
apiVersion: 1
providers:
  - name: shopsphere
    folder: ShopSphere
    type: file
    disableDeletion: true
    allowUiUpdates: false        # changes must go through Git
    options:
      path: /var/lib/grafana/dashboards
```

Fixed `uid` values let dashboards and links refer to data sources reliably across environments.

### 12.4 Security basics

- Change the admin password; inject it from a secret, never commit it.
- Disable sign-up; use an identity provider (OAuth, SAML, LDAP) in shared environments.
- Use roles: Viewers for most people, Editors for dashboard owners, Admins for very few.
- Put Grafana behind TLS, and keep data sources on the internal network.
- Use service accounts with tokens, not personal credentials, for automation.

### Common mistakes

- No volume for `/var/lib/grafana`: users and manual changes disappear on restart.
- Data sources pointing at `localhost`, which inside the Grafana container is Grafana itself.
- Dashboards edited in the UI with `allowUiUpdates: false`, then lost; export them to JSON in Git.

### Exercises

1. Run Grafana with provisioning for the three data sources and confirm each passes "Save & test".
2. Delete the Grafana volume and restart. Confirm data sources and dashboards return automatically.
3. Create a Viewer user and verify they cannot edit dashboards.

### Key takeaways

- Grafana queries data sources; it stores dashboards and settings, not telemetry.
- Provision data sources and dashboards from files in Git.
- Use service names in URLs, persistent storage, and proper authentication.

---

## 13. Grafana dashboards and monitoring

**Learning objectives**

- Design dashboards around the RED and USE methods and business outcomes.
- Use variables, panel types and units correctly.
- Import community dashboards and build the ShopSphere overview.
- Avoid common dashboard anti-patterns.

### 13.1 What to put on a dashboard

Two proven methods tell you what to chart:

| Method | For | Measures |
| --- | --- | --- |
| **RED** | Request-driven services | **R**ate (requests/s), **E**rrors (failed requests/s or ratio), **D**uration (latency distribution) |
| **USE** | Resources: CPU, memory, pools, disks | **U**tilization, **S**aturation (queued work), **E**rrors |
| **Business** | The reason the system exists | Orders/min, revenue, payment success rate, stock-outs |

Google's four golden signals are latency, traffic, errors and saturation: RED plus saturation.

### 13.2 A dashboard hierarchy

```mermaid
flowchart TB
    A["ShopSphere overview<br/>business KPIs + RED per service<br/>(first screen in an incident)"] --> B["Service dashboard<br/>RED by endpoint, downstream calls,<br/>JVM, pools, circuit breakers"]
    B --> C["JVM / infrastructure<br/>heap, GC, threads, container CPU and memory"]
    B --> D["Explore<br/>ad hoc PromQL, LogQL, TraceQL"]
```

Start broad, click down. A dashboard with 60 panels is a wall nobody reads during an incident.

### 13.3 Variables

Variables turn one dashboard into one per service and instance:

| Variable | Type | Query |
| --- | --- | --- |
| `application` | Query (Prometheus) | `label_values(http_server_requests_seconds_count, application)` |
| `instance` | Query, depends on `$application` | `label_values(http_server_requests_seconds_count{application="$application"}, instance)` |
| `uri` | Query | `label_values(http_server_requests_seconds_count{application="$application"}, uri)` |

Use them in queries as `{application="$application", instance=~"$instance"}`. Enable "Include All" with the regex matcher `=~` for multi-select.

### 13.4 The ShopSphere overview dashboard

| Row | Panel | Type | Query | Unit / notes |
| --- | --- | --- | --- | --- |
| Business | Orders per minute | Stat with sparkline | `sum(rate(shopsphere_orders_placed_total{outcome="paid"}[5m])) * 60` | ops/min |
| Business | Order outcomes | Time series, stacked | `sum by (outcome) (rate(shopsphere_orders_placed_total[5m])) * 60` | Color `paid` green, failures red |
| Business | Payment success rate | Stat | `sum(rate(shopsphere_orders_placed_total{outcome="paid"}[15m])) / sum(rate(shopsphere_orders_placed_total{outcome=~"paid\|payment_failed"}[15m]))` | Percent (0.0-1.0); thresholds 0.97 / 0.95 |
| Business | p95 checkout time | Stat | `histogram_quantile(0.95, sum by (le) (rate(shopsphere_checkout_duration_seconds_bucket[5m])))` | seconds; threshold 1 s / 2 s |
| RED | Requests/s by service | Time series | `sum by (application) (rate(http_server_requests_seconds_count[5m]))` | req/s |
| RED | Error ratio by service | Time series | `application:http_errors:ratio5m` | Percent; threshold line at 1% |
| RED | p95 latency by service | Time series | `application:http_latency:p95_5m` | seconds |
| Saturation | DB connections pending | Time series | `max by (application) (hikaricp_connections_pending)` | Any sustained value above 0 is a problem |
| Saturation | Tomcat busy threads % | Time series | `sum by (application) (tomcat_threads_busy_threads) / sum by (application) (tomcat_threads_config_max_threads)` | Percent |
| Saturation | Heap used % | Time series | `sum by (application) (jvm_memory_used_bytes{area="heap"}) / sum by (application) (jvm_memory_max_bytes{area="heap"})` | Percent |
| Health | Targets down | Stat | `count(up{job=~"shopsphere.*"} == 0) or vector(0)` | Red if above 0 |
| Health | Open circuit breakers | Table | `resilience4j_circuitbreaker_state{state="open"} == 1` | |

### 13.5 Importing community dashboards

Grafana's dashboard library has ready-made dashboards for Micrometer metrics. Commonly used ones include "JVM (Micrometer)" (ID 4701) and "Spring Boot 3.x Statistics" (ID 19004). In Grafana: Dashboards → New → Import → enter the ID → choose the Prometheus data source. Then export the JSON to `observability/grafana/dashboards/` so it is provisioned from Git. Check that their metric names match your Micrometer version; community dashboards lag behind renames.

### 13.6 Annotations: what changed?

Mark deployments on every graph. The simplest way is to record a deployment with the Grafana HTTP API from your pipeline:

```bash
curl -s -X POST http://grafana:3000/api/annotations \
     -H "Authorization: Bearer $GRAFANA_TOKEN" -H 'Content-Type: application/json' \
     -d '{"tags":["deploy","order-service"],"text":"order-service 1.8.2 deployed"}'
```

Then add an annotation query on the dashboard filtering by tag `deploy`. A vertical line at 14:05 labelled "payment-service 2.3.0" answers most "what changed?" questions instantly.

### 13.7 Dashboard design rules

- **Units on every panel.** "0.42" means nothing; "420 ms" does.
- **Thresholds that match your alerts and SLOs**, so red on the dashboard means the same as a page.
- **Consistent colors**: errors are always red, the same service is the same color everywhere.
- **Percentiles, not averages, for latency.** An average hides the slow 5% that customers complain about.
- **Time range and refresh** sensible for the purpose: last 3 hours, refresh 30 s for an operations dashboard.
- **One question per panel**, with a title that states it: "Are payments failing?" beats "payments_total".
- **Dashboards in Git**, reviewed like code.

### Common mistakes

- Averages for latency; gauges of counters; panels without units.
- Dozens of panels on the first screen.
- Dashboards nobody owns, showing metrics that were renamed months ago.
- `rate()` windows shorter than the scrape interval allows, which produce empty graphs.

### Exercises

1. Build the overview dashboard from the table in 13.4, with an `application` variable on the RED row.
2. Import the JVM dashboard and provision it from JSON.
3. Generate load, then stop Inventory Service. Use only the dashboard to determine what broke, and time yourself.
4. Add deployment annotations from a script and redeploy a service.

### Key takeaways

- Chart RED for services, USE for resources, and the business outcomes above both.
- Build a hierarchy: one overview to start every investigation, details one click away.
- Units, thresholds, percentiles and dashboards-as-code separate useful dashboards from decoration.

---

# Part IV: Centralized logging

## 14. Centralized logging with Grafana Loki

**Learning objectives**

- Explain why logs must be centralized in a microservices system.
- Describe Loki's label-index design and how it differs from full-text indexing.
- Choose labels safely, and use structured metadata for high-cardinality fields.
- Write LogQL queries, including metrics computed from logs.
- Configure Loki storage and retention.

### 14.1 Why centralize

Six services, several instances each, containers that are replaced on every deployment. Logs on a container's stdout disappear with the container. Centralized logging collects every line into one store that outlives the containers, with one query language across all services.

### 14.2 How Loki is different

Traditional log systems (Elasticsearch, for example) build a full-text index of every word in every line. Searches are fast, and the index is often larger and more expensive than the logs themselves.

**Loki indexes only labels.** Log lines are compressed into chunks and stored cheaply, often in object storage. A query first uses labels to select a small set of streams, then scans those chunks.

```mermaid
flowchart LR
    subgraph in["Incoming log line"]
        L["labels: {service_name='order-service', level='WARN'}<br/>structured metadata: trace_id=4bf9...<br/>line: {...JSON...}"]
    end
    L --> D[Distributor]
    D --> I[Ingester<br/>builds chunks per stream]
    I --> IDX[("Index<br/>labels only (TSDB)")]
    I --> CH[("Chunks<br/>compressed lines<br/>filesystem / S3")]
    Q["Query: {service_name='order-service'} |= 'Payment failed'"] --> QR[Querier]
    QR -- "1. which streams?" --> IDX
    QR -- "2. scan those chunks" --> CH
```

| | Loki | Elasticsearch (ELK) |
| --- | --- | --- |
| Indexes | Labels only | Every field and word |
| Storage cost | Low; object storage friendly | High; index often exceeds raw size |
| Query speed for needle-in-haystack across all logs | Slower; scans chunks | Fast |
| Query speed when labels narrow the search | Fast | Fast |
| Operational effort | Lower | Higher (cluster tuning, shards, mappings) |
| Integration | Native with Grafana, Tempo, Prometheus label model | Kibana, Elastic APM |

### 14.3 Streams, labels and structured metadata

A **stream** is a unique set of labels. Each stream is stored separately. Labels therefore have the same cardinality rule as Prometheus labels.

| Put it in | Examples | Rule |
| --- | --- | --- |
| **Labels** (indexed) | `service_name`, `level`, `environment`, `container` | Few values; describes *where* the log came from |
| **Structured metadata** (stored with the line, not indexed) | `trace_id`, `span_id` | High cardinality, often filtered on; attached per line |
| **Log line** (JSON body) | `orderId`, `userId`, `reason`, `message`, stack trace | Everything else; extracted at query time with `| json` |

Making `orderId` a label would create one stream per order: millions of tiny streams, a huge index and very slow queries. Loki enforces limits and will reject writes that exceed them.

### 14.4 LogQL

A LogQL query has a **stream selector** and an optional **pipeline**.

```logql
{service_name="order-service", level="WARN"}           # stream selector: labels only
  |= "Payment failed"                                   # line filter: contains (fast)
  | json                                                # parse JSON fields into temporary labels
  | reason = "card_expired"                             # filter on a parsed field
  | line_format "{{.orderId}} {{.reason}} {{.message}}" # reshape output
```

| Need | LogQL |
| --- | --- |
| All errors from any ShopSphere service | `{service_name=~".+-service"} \| json \| level="ERROR"` |
| One order's story across services | `{service_name=~".+"} \| json \| orderId="9182"` |
| Everything for one trace | `{service_name=~".+"} \| trace_id="4bf92f3577b34da6a3ce929d0e0e4736"` |
| Exclude noise | `{service_name="order-service"} != "health"` |
| Regex line match | `{service_name="payment-service"} \|~ "timeout\|timed out"` |
| Error lines per second, by service (a metric from logs) | `sum by (service_name) (rate({service_name=~".+"} \| json \| level="ERROR" [5m]))` |
| Count of declines by reason in the last hour | `sum by (reason) (count_over_time({service_name="payment-service"} \| json \| message="Payment declined" [1h]))` |
| Top 5 noisiest services | `topk(5, sum by (service_name) (bytes_over_time({service_name=~".+"}[1h])))` |

Performance rules: narrow with labels first, then use line filters (`|=`, `!=`) before parsers (`| json`), because line filters are much cheaper.

If you configured `level` as a label in Alloy (section 15), filter `{level="ERROR"}` in the selector; if not, filter it after `| json`. The table shows the parsed form, which works either way.

### 14.5 Loki configuration

A single-binary Loki with filesystem storage is right for development and small systems:

```yaml
# observability/loki/loki-config.yaml
auth_enabled: false                 # single tenant; enable with a gateway in production

server:
  http_listen_port: 3100

common:
  instance_addr: 127.0.0.1
  path_prefix: /loki
  storage:
    filesystem:
      chunks_directory: /loki/chunks
      rules_directory: /loki/rules
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory

schema_config:
  configs:
    - from: 2024-01-01
      store: tsdb
      object_store: filesystem
      schema: v13                   # required for structured metadata
      index:
        prefix: index_
        period: 24h

limits_config:
  retention_period: 168h            # 7 days
  allow_structured_metadata: true
  max_label_names_per_series: 15

compactor:
  working_directory: /loki/compactor
  retention_enabled: true           # retention is enforced by the compactor
  delete_request_store: filesystem

ruler:
  alertmanager_url: http://alertmanager:9093     # log-based alerts, section 22
```

For production scale, run Loki in its simple-scalable or microservices mode with object storage (S3, GCS, Azure Blob), and set retention per tenant or per stream.

### 14.6 Getting logs into Loki

| Option | How | Verdict |
| --- | --- | --- |
| **Grafana Alloy** reading container stdout | Agent tails Docker or Kubernetes logs, parses, labels, pushes | Recommended; the application stays unaware of Loki (section 15) |
| OpenTelemetry logs over OTLP | App exports logs with `management.opentelemetry.logging.export.otlp.endpoint` to Alloy or a collector | Good when you standardize on OTLP for every signal |
| Loki Docker logging driver | Docker plugin pushes container logs directly | Works; a slow Loki can block containers; less flexible |
| Logback appender (for example loki4j) | Application pushes over HTTP | Couples the app to Loki; logs lost if the app dies before flushing |
| Promtail | Older agent | Deprecated in favor of Alloy; do not start new work with it |

### Common mistakes

- High-cardinality labels (`orderId`, `userId`, `traceId`): rejected writes and slow queries.
- Queries with only a regex selector over all services and a 7-day range: slow and expensive.
- Expecting retention without enabling it in the compactor.
- Shipping non-JSON logs, then writing fragile regex parsers.

### Exercises

1. Write the LogQL that shows every log line for order 9182 across all services.
2. Write a metric query for payment declines per minute by reason, and plot it in Grafana.
3. Explain, for each of `service_name`, `level`, `trace_id`, `orderId` and `sku`, whether it should be a label, structured metadata, or stay in the line.

### Key takeaways

- Loki indexes labels, not content, which makes it cheap. Labels must be low-cardinality.
- Use structured metadata for trace IDs and the JSON body for everything else.
- Narrow by labels, filter lines, then parse. Enable retention explicitly.

---

## 15. Log collection using Grafana Alloy

**Learning objectives**

- Explain what Alloy is and why it replaces Promtail and Grafana Agent.
- Read and write Alloy configuration: components, arguments, exports, pipelines.
- Collect Docker container logs, parse ShopSphere's JSON, set labels and structured metadata, and push to Loki.
- Use Alloy as an OTLP gateway for traces, and debug pipelines in its UI.

### 15.1 What Alloy is

Grafana Alloy is Grafana's telemetry collector: one agent that can collect logs, metrics, traces and profiles, process them, and send them anywhere. It is Grafana's distribution of the OpenTelemetry Collector combined with Prometheus-native components, and it is the successor to both Grafana Agent and Promtail.

In ShopSphere, Alloy does two jobs:

```mermaid
flowchart LR
    subgraph host["Docker host"]
        DS[(Docker socket)]
        C1[order-service<br/>stdout JSON]
        C2[payment-service<br/>stdout JSON]
        C3[...]
    end
    subgraph alloy["Grafana Alloy"]
        DD[discovery.docker] --> RL[discovery.relabel<br/>keep ShopSphere,<br/>set service_name]
        RL --> SRC[loki.source.docker]
        SRC --> PROC[loki.process<br/>parse JSON, level label,<br/>trace_id metadata]
        PROC --> LW[loki.write]
        OTLP[otelcol.receiver.otlp<br/>:4317 / :4318] --> BATCH[otelcol.processor.batch]
        BATCH --> EXP[otelcol.exporter.otlp]
    end
    DS --> DD
    C1 -. logs .-> SRC
    C2 -. logs .-> SRC
    C1 -- OTLP spans --> OTLP
    C2 -- OTLP spans --> OTLP
    LW --> LOKI[(Loki)]
    EXP --> TEMPO[(Tempo)]
```

### 15.2 Alloy configuration syntax

Alloy configuration is a set of **components**. Each has a type (such as `loki.write`), a label you choose (such as `"local"`), **arguments** you set, and **exports** other components can reference. Components connect by referencing each other's exports, forming a pipeline graph.

```alloy
// type          label
loki.write "local" {
  endpoint {
    url = "http://loki:3100/loki/api/v1/push"   // argument
  }
}
// Elsewhere: forward_to = [loki.write.local.receiver]   <- reference to an export
```

### 15.3 The ShopSphere Alloy configuration

```alloy
// observability/alloy/config.alloy

// ---------------------------------------------------------------
// LOGS: Docker containers -> parse -> Loki
// ---------------------------------------------------------------

// 1. Discover running containers through the Docker socket
discovery.docker "containers" {
  host = "unix:///var/run/docker.sock"
}

// 2. Keep only ShopSphere services, and derive labels from Compose metadata
discovery.relabel "shopsphere" {
  targets = discovery.docker.containers.targets

  rule {                                         // only containers labelled logging=alloy
    source_labels = ["__meta_docker_container_label_logging"]
    regex         = "alloy"
    action        = "keep"
  }
  rule {                                         // service_name = Compose service name
    source_labels = ["__meta_docker_container_label_com_docker_compose_service"]
    target_label  = "service_name"
  }
  rule {                                         // container name, without the leading slash
    source_labels = ["__meta_docker_container_name"]
    regex         = "/(.*)"
    target_label  = "container"
  }
}

// 3. Tail the selected containers' logs
loki.source.docker "shopsphere" {
  host       = "unix:///var/run/docker.sock"
  targets    = discovery.relabel.shopsphere.output
  labels     = { environment = "local" }
  forward_to = [loki.process.spring_json.receiver]
}

// 4. Parse Spring Boot's logstash-format JSON
loki.process "spring_json" {
  stage.json {
    expressions = {
      level     = "level",
      trace_id  = "traceId",
      span_id   = "spanId",
      timestamp = "\"@timestamp\"",
    }
  }

  stage.timestamp {                              // use the app's timestamp, not arrival time
    source = "timestamp"
    format = "RFC3339Nano"
  }

  stage.labels {                                 // low-cardinality: becomes an indexed label
    values = { level = "" }
  }

  stage.structured_metadata {                    // high-cardinality: stored, not indexed
    values = {
      trace_id = "",
      span_id  = "",
    }
  }

  forward_to = [loki.write.local.receiver]
}

// 5. Push to Loki
loki.write "local" {
  endpoint {
    url = "http://loki:3100/loki/api/v1/push"
  }
}

// ---------------------------------------------------------------
// TRACES: OTLP from services -> batch -> Tempo
// ---------------------------------------------------------------

otelcol.receiver.otlp "default" {
  grpc { endpoint = "0.0.0.0:4317" }
  http { endpoint = "0.0.0.0:4318" }

  output {
    traces = [otelcol.processor.batch.default.input]
  }
}

otelcol.processor.batch "default" {
  output {
    traces = [otelcol.exporter.otlp.tempo.input]
  }
}

otelcol.exporter.otlp "tempo" {
  client {
    endpoint = "tempo:4317"
    tls {
      insecure = true                            // plain gRPC inside the Compose network
    }
  }
}
```

Walking through the log pipeline:

1. `discovery.docker` lists containers and their metadata (name, labels, network) as targets.
2. `discovery.relabel` keeps only containers with the Compose label `logging: alloy`, and turns the Compose service name into the `service_name` label. Labels starting with `__` are internal and dropped after relabeling.
3. `loki.source.docker` follows each target's log stream through the Docker API.
4. `loki.process` parses the JSON. `level` becomes an indexed label (five values). `trace_id` and `span_id` become structured metadata, so Grafana can link a log line to its trace without creating a stream per trace. The JSON body is kept intact.
5. `loki.write` pushes batches to Loki, retrying on failure.

`@timestamp` must be quoted inside the expression because `@` is not valid in an unquoted JSON path.

### 15.4 Running Alloy

```yaml
alloy:
  image: grafana/alloy:v1.10.0
  command:
    - run
    - --server.http.listen-addr=0.0.0.0:12345
    - --storage.path=/var/lib/alloy/data
    - /etc/alloy/config.alloy
  volumes:
    - ./observability/alloy/config.alloy:/etc/alloy/config.alloy:ro
    - /var/run/docker.sock:/var/run/docker.sock:ro
    - alloy-data:/var/lib/alloy/data
  ports:
    - "12345:12345"     # Alloy UI
    - "4317:4317"       # OTLP gRPC (for apps running outside Compose)
    - "4318:4318"       # OTLP HTTP
  depends_on: [loki, tempo]
```

Mounting the Docker socket gives Alloy control of the Docker daemon, which is equivalent to root on the host. That is normal for log agents, but understand it, and in Kubernetes prefer reading pod logs from the node filesystem or the Kubernetes API.

### 15.5 Debugging Alloy

Open `http://localhost:12345`. The UI shows every component, its health, its arguments and exports, and a graph of how they connect. The **live debugging** view streams data as it passes through a component, which is the fastest way to see whether your JSON stage extracted `trace_id`.

| Symptom | Check |
| --- | --- |
| No logs in Loki at all | Alloy UI: is `loki.write` healthy? Alloy's own logs for push errors |
| Some services missing | Does the container have the `logging: alloy` label? Is it in `discovery.relabel`'s output? |
| `level` label missing | Is the service emitting JSON? `docker compose logs <svc>` |
| Timestamps wrong | Format in `stage.timestamp`; your app's time zone |
| Loki rejects writes | Too many labels or streams; look for high-cardinality labels |

Validate configuration before deploying: `alloy fmt config.alloy` formats it and reports syntax errors.

### Common mistakes

- Turning parsed high-cardinality fields into labels in `stage.labels`.
- Collecting every container on the host, including the observability stack itself, which can create feedback loops of log noise.
- Forgetting `tls { insecure = true }` for plain gRPC to Tempo, so the exporter fails the TLS handshake.
- Using the Alloy container's `localhost` to reach Loki.

### Exercises

1. Run Alloy with the configuration above and find Order Service logs in Grafana Explore with `{service_name="order-service"}`.
2. Use the live debugging view to watch events pass through `loki.process.spring_json`.
3. Add a `stage.drop` that discards `DEBUG` lines from Notification Service only.
4. Add `stage.labels` for `orderId`, observe the stream count grow in Loki, then remove it.

### Key takeaways

- Alloy is one agent for logs, metrics and traces, replacing Promtail and Grafana Agent.
- Pipelines are components wired by references: discover, relabel, source, process, write.
- Parse JSON, index only low-cardinality labels, put trace IDs in structured metadata.

---

## 16. Docker-based logging and monitoring

**Learning objectives**

- Understand Docker logging drivers and configure log rotation.
- Collect container resource metrics.
- Run the complete observability stack and ShopSphere together with Docker Compose.
- Verify every signal end to end.

### 16.1 How Docker handles container logs

Everything a container writes to stdout and stderr is captured by the Docker daemon and passed to a **logging driver**.

| Driver | Behavior | Notes |
| --- | --- | --- |
| `json-file` (default) | Writes JSON lines to `/var/lib/docker/containers/<id>/<id>-json.log` | `docker logs` works; **no rotation by default** |
| `local` | Compressed, rotated, efficient file format | `docker logs` works; good default for hosts |
| `journald`, `syslog`, `gelf`, `fluentd`, `awslogs` | Send to those systems | `docker logs` may not work with some |
| `loki` (plugin) | Pushes directly to Loki | See 14.6 trade-offs |

The default `json-file` driver never deletes logs unless configured. A chatty service will eventually fill the host disk. Configure rotation per service:

```yaml
x-logging: &default-logging
  driver: json-file
  options:
    max-size: "20m"      # rotate at 20 MB
    max-file: "5"        # keep 5 files: at most 100 MB per container
    tag: "{{.Name}}"
```

or for the whole host in `/etc/docker/daemon.json`:

```json
{ "log-driver": "json-file", "log-opts": { "max-size": "20m", "max-file": "5" } }
```

Useful commands:

```bash
docker compose logs -f --tail=100 order-service              # follow one service
docker compose logs --since=10m payment-service              # recent window
docker compose logs --no-log-prefix order-service | jq .     # pretty JSON
docker inspect --format '{{.LogPath}}' <container>           # where the file lives
```

### 16.2 Container resource metrics

JVM metrics tell you what Java sees; container metrics tell you what the kernel enforces. When a container is OOM-killed, the JVM never reports it. Add cAdvisor-style metrics through Alloy:

```alloy
// append to config.alloy

prometheus.exporter.cadvisor "docker" {
  docker_host      = "unix:///var/run/docker.sock"
  storage_duration = "5m"
}

prometheus.scrape "cadvisor" {
  targets         = prometheus.exporter.cadvisor.docker.targets
  scrape_interval = "15s"
  forward_to      = [prometheus.remote_write.local.receiver]
}

prometheus.remote_write "local" {
  endpoint {
    url = "http://prometheus:9090/api/v1/write"   // needs --web.enable-remote-write-receiver
  }
}
```

| Question | PromQL |
| --- | --- |
| Container memory vs limit | `container_memory_working_set_bytes{name=~".+-service.*"} / container_spec_memory_limit_bytes{name=~".+-service.*"}` |
| Container CPU cores used | `sum by (name) (rate(container_cpu_usage_seconds_total{name=~".+-service.*"}[5m]))` |
| Restarts (approximate, via start time changes) | `changes(container_start_time_seconds{name=~".+-service.*"}[1h])` |

Exact metric and label names depend on the cAdvisor version embedded in Alloy; check them in Prometheus' metric browser.

### 16.3 Project layout

```text
shopsphere/
├── compose.yaml                     # ShopSphere services (from the microservices guide)
├── compose.observability.yaml       # the stack below
└── observability/
    ├── alloy/config.alloy
    ├── loki/loki-config.yaml
    ├── tempo/tempo.yaml
    ├── prometheus/
    │   ├── prometheus.yml
    │   └── rules/
    │       ├── recording.yml
    │       └── alerts.yml
    ├── alertmanager/alertmanager.yml
    └── grafana/
        ├── provisioning/datasources/datasources.yml
        ├── provisioning/dashboards/dashboards.yml
        └── dashboards/*.json
```

Keeping the stack in a separate Compose file lets you start ShopSphere with or without it: `docker compose -f compose.yaml -f compose.observability.yaml up -d`. Compose merges both files into one project and one network, so service names resolve across them.

### 16.4 The observability stack

```yaml
# compose.observability.yaml
x-logging: &default-logging
  driver: json-file
  options: { max-size: "20m", max-file: "3" }

services:

  prometheus:
    image: prom/prometheus:v3.5.0
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.retention.time=15d
      - --web.enable-lifecycle
      - --web.enable-remote-write-receiver
      - --enable-feature=exemplar-storage
    volumes:
      - ./observability/prometheus:/etc/prometheus:ro
      - prometheus-data:/prometheus
    ports: ["9090:9090"]
    logging: *default-logging

  alertmanager:
    image: prom/alertmanager:v0.28.1
    command: ["--config.file=/etc/alertmanager/alertmanager.yml"]
    volumes:
      - ./observability/alertmanager:/etc/alertmanager:ro
    ports: ["9093:9093"]
    logging: *default-logging

  loki:
    image: grafana/loki:3.5.0
    command: ["-config.file=/etc/loki/loki-config.yaml"]
    volumes:
      - ./observability/loki/loki-config.yaml:/etc/loki/loki-config.yaml:ro
      - loki-data:/loki
    ports: ["3100:3100"]
    logging: *default-logging

  tempo-init:                                     # Tempo runs as UID 10001; fix volume ownership once
    image: busybox:1.36
    user: root
    command: ["sh", "-c", "chown -R 10001:10001 /var/tempo"]
    volumes: [tempo-data:/var/tempo]

  tempo:
    image: grafana/tempo:2.8.1
    command: ["-config.file=/etc/tempo/tempo.yaml"]
    volumes:
      - ./observability/tempo/tempo.yaml:/etc/tempo/tempo.yaml:ro
      - tempo-data:/var/tempo
    ports: ["3200:3200"]
    depends_on:
      tempo-init: { condition: service_completed_successfully }
    logging: *default-logging

  alloy:
    image: grafana/alloy:v1.10.0
    command:
      - run
      - --server.http.listen-addr=0.0.0.0:12345
      - --storage.path=/var/lib/alloy/data
      - /etc/alloy/config.alloy
    volumes:
      - ./observability/alloy/config.alloy:/etc/alloy/config.alloy:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - alloy-data:/var/lib/alloy/data
    ports: ["12345:12345", "4317:4317", "4318:4318"]
    depends_on: [loki, tempo, prometheus]
    logging: *default-logging

  grafana:
    image: grafana/grafana:12.1.0
    environment:
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_ADMIN_PASSWORD:-admin_dev_pw}
      GF_USERS_ALLOW_SIGN_UP: "false"
    volumes:
      - grafana-data:/var/lib/grafana
      - ./observability/grafana/provisioning:/etc/grafana/provisioning:ro
      - ./observability/grafana/dashboards:/var/lib/grafana/dashboards:ro
    ports: ["3000:3000"]
    depends_on: [prometheus, loki, tempo]
    logging: *default-logging

volumes:
  prometheus-data:
  loki-data:
  tempo-data:
  alloy-data:
  grafana-data:
```

### 16.5 Changes to each ShopSphere service

In `compose.yaml`, add the Alloy label, rotation, and the telemetry environment to every business service. Using the `x-service-env` anchor from the microservices guide:

```yaml
x-service-env: &service-env
  SPRING_PROFILES_ACTIVE: docker
  CONFIG_SERVER_URL: http://config-server:8888
  EUREKA_URL: http://eureka-server:8761/eureka
  MANAGEMENT_OPENTELEMETRY_TRACING_EXPORT_OTLP_ENDPOINT: http://alloy:4318/v1/traces   # section 18
  MANAGEMENT_TRACING_SAMPLING_PROBABILITY: "1.0"
  LOGGING_STRUCTURED_FORMAT_CONSOLE: logstash

x-service-labels: &service-labels
  logging: alloy

services:
  order-service:
    build: ./services/order-service
    environment: { <<: *service-env, SERVER_PORT: 8084 }
    labels: *service-labels
    logging: *default-logging
    # healthcheck, depends_on, mem_limit as before
```

### 16.6 Bring it up and verify

```bash
docker compose -f compose.yaml -f compose.observability.yaml up -d --build
docker compose -f compose.yaml -f compose.observability.yaml ps
```

Then check each signal in order. Do not move on until each step passes.

| Step | Where | Expected |
| --- | --- | --- |
| 1. Metrics scraped | `http://localhost:9090/targets` | Every ShopSphere target `UP` |
| 2. Logs collected | `http://localhost:12345` | All Alloy components healthy |
| 3. Logs stored | Grafana → Explore → Loki: `{service_name="order-service"}` | JSON lines, with `level` label |
| 4. Traces stored | Grafana → Explore → Tempo → Search, service `order-service` | Traces after placing an order |
| 5. Dashboards | Grafana → Dashboards → ShopSphere | Panels with data, no "No data" |
| 6. Rules loaded | `http://localhost:9090/rules` and `/alerts` | Recording and alert rules present |

Generate traffic with a small loop:

```bash
for i in $(seq 1 200); do
  curl -s -o /dev/null -X POST localhost:8080/api/v1/orders -H 'Content-Type: application/json' \
       -d "{\"userId\":$((RANDOM % 10 + 1)),\"sku\":\"KB-100\",\"quantity\":1}"
done
```

### Resource budget

The full stack adds roughly 1.5 to 2.5 GB of memory on a laptop, mostly Prometheus, Loki, Tempo and Grafana. If Docker Desktop is limited to 4 GB, raise it, or start only the pieces a chapter needs.

### Common mistakes

- No log rotation on `json-file`: the host disk fills.
- Running the observability stack and the services in different Compose projects without a shared network, so names do not resolve.
- Forgetting the Alloy label on a new service, so its logs silently go nowhere.
- Volume permission errors for Tempo or Loki: check `docker compose logs tempo` for "permission denied".

### Exercises

1. Bring up both Compose files and complete the verification table.
2. Set `max-size: 1m` on one service, generate logs, and watch `docker inspect` show rotated files.
3. Lower a service's `mem_limit` until it is OOM-killed. Find the evidence in container metrics, since the JVM logs nothing.
4. Add a seventh service and make all three signals work for it with labels and environment only.

### Key takeaways

- Docker captures stdout through a logging driver; always configure rotation.
- Container metrics reveal what the JVM cannot see, such as OOM kills.
- One Compose file for the stack, merged with the application file, gives every developer the production telemetry pipeline locally.

---

# Part V: Distributed tracing

## 17. Introduction to distributed tracing

**Learning objectives**

- Define traces, spans, span context and their relationships.
- Explain how context propagates across HTTP calls with W3C Trace Context.
- Describe head and tail sampling and their trade-offs.
- Know what Spring Boot instruments automatically.

### 17.1 Traces and spans

A **trace** is the full record of one request through the system. It is a tree of **spans**. A span is one timed unit of work with:

| Field | Example |
| --- | --- |
| Trace ID (shared by every span in the trace) | `4bf92f3577b34da6a3ce929d0e0e4736` |
| Span ID | `00f067aa0ba902b7` |
| Parent span ID | The span that caused this one; empty for the root |
| Name | `http post /api/v1/orders`, `charge-card` |
| Kind | `SERVER`, `CLIENT`, `INTERNAL`, `PRODUCER`, `CONSUMER` |
| Start time and duration | 10:15:42.317, 2 812 ms |
| Status | `OK`, `ERROR` |
| Attributes (tags) | `http.response.status_code=201`, `order.id=9182` |
| Events | `stock-reserved` at +312 ms; an exception with stack trace |
| Resource | `service.name=payment-service`, `host.name=...` |

One ShopSphere checkout, as a trace:

```mermaid
gantt
    title Trace 4bf92f35... POST /api/v1/orders (3.4 s)
    dateFormat x
    axisFormat %S.%L s
    section api-gateway
    http post /api/v1/orders            :0, 3400
    section order-service
    http post /api/v1/orders (server)   :20, 3360
    GET user-service (client)           :40, 120
    GET product-service (client)        :130, 200
    insert orders (jdbc)                :210, 240
    POST inventory reservation (client) :250, 360
    POST payment (client)               :370, 3220
    section payment-service
    http post /api/v1/payments (server) :380, 3210
    select ... for update (jdbc)        :400, 3100
```

The picture answers in seconds what logs cannot: 2.7 of the 3.4 seconds were spent waiting on one database statement in Payment Service.

### 17.2 Context propagation

For spans in different services to join one trace, the caller must pass the trace ID and its own span ID to the callee. The standard format is the **W3C Trace Context** `traceparent` header:

```text
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             │  │                                │                └ flags (01 = sampled)
             │  │                                └ parent span ID (the caller's span)
             │  └ trace ID
             └ version
```

```mermaid
sequenceDiagram
    participant O as Order Service
    participant P as Payment Service
    Note over O: SERVER span A (trace T)<br/>starts CLIENT span B
    O->>P: POST /payments<br/>traceparent: 00-T-B-01
    Note over P: extracts T and B<br/>SERVER span C, parent = B
    P-->>O: 201
    Note over O: ends span B
```

Spring Boot does this automatically for incoming requests and for outgoing calls made with `RestTemplate`, `RestClient`, `WebClient`, OpenFeign and HTTP Interfaces, **as long as the clients are built from Boot's auto-configured builders**. A `new RestTemplate()` creates no client span and sends no header: the trace breaks at that hop.

Older systems use Zipkin's **B3** headers (`X-B3-TraceId`, or the single `b3` header). Brave uses B3 by default, OpenTelemetry uses W3C. Mixed systems can propagate both: `management.tracing.propagation.type: w3c, b3`.

### 17.3 Sampling

Tracing every request in a high-traffic system is expensive. **Sampling** decides which traces to keep.

| Strategy | Decided | Pros | Cons |
| --- | --- | --- | --- |
| **Head sampling** (probability) | At the first service, propagated in the `sampled` flag | Simple, cheap, consistent across services | Discards errors and slow requests at the same rate as good ones |
| **Tail sampling** | In a collector, after the whole trace is seen | Keep 100% of errors and slow traces, a small percentage of the rest | Collector must buffer complete traces; more infrastructure |
| **Rate limiting** | At source, N traces per second | Predictable cost | Low-traffic endpoints may never be sampled in busy periods |

Spring Boot samples **10% by default**. Set `management.tracing.sampling.probability` to `1.0` in development to see everything. In production, a common pattern is head sampling at 100% in the services, with tail sampling in Alloy or an OpenTelemetry Collector keeping all errors and slow traces plus a few percent of the rest (section 18.6).

Because the decision is propagated, if the gateway decides "not sampled", no downstream service records the trace either, which keeps traces complete.

### 17.4 What Spring Boot instruments automatically

| Area | Spans created | Requires |
| --- | --- | --- |
| Incoming HTTP (MVC and WebFlux) | `SERVER` span per request | Actuator + a tracer |
| Outgoing HTTP | `CLIENT` span per call | Builder-created clients |
| Spring Cloud Gateway | Span per routed request | Gateway + tracer |
| Messaging (Kafka, RabbitMQ) | `PRODUCER` / `CONSUMER` spans | Observation enabled on templates and listeners |
| `@Scheduled` methods | Span per execution | Boot's scheduling observation |
| JDBC | Spans per query and connection | `datasource-micrometer-spring-boot` (third party) |
| MongoDB | Spans per command | Spring Data MongoDB observation support |
| Your code | Spans for what you choose | Observation API, `@Observed`, or the `Tracer` |

### Common mistakes

- Clients created with `new`, breaking propagation.
- Thinking tracing is "on" while sampling silently drops 90% of traces.
- Different propagation formats in different services, so traces split in two.
- Expecting traces to survive a hop through a thread pool without context propagation (section 7.4).

### Exercises

1. Draw the span tree for `placeOrder` from section 8.9 of the microservices guide, naming each span's kind.
2. Decode a `traceparent` header captured with `curl -v` between two services.
3. Explain why tail sampling needs to see all spans of a trace before deciding.

### Key takeaways

- A trace is a tree of spans sharing a trace ID; each span records timing, status and attributes.
- The `traceparent` header carries context across services; builder-created clients propagate it for you.
- Sampling controls cost. Boot defaults to 10%; tail sampling keeps the traces that matter.

---

## 18. Distributed tracing with OpenTelemetry

**Learning objectives**

- Describe the parts of OpenTelemetry: API, SDK, OTLP, Collector and semantic conventions.
- Choose between the Spring Boot starter, the OpenTelemetry Java agent and the OpenTelemetry community starter.
- Configure ShopSphere to export traces over OTLP, on Boot 4 and Boot 3.
- Create custom spans, attributes, events and baggage.
- Configure tail sampling in Alloy.

### 18.1 What OpenTelemetry is

OpenTelemetry (OTel) is a vendor-neutral standard and set of tools for producing and shipping telemetry, governed by the CNCF.

| Part | Role |
| --- | --- |
| API | Interfaces to create spans and metrics; what instrumented libraries call |
| SDK | Implementation: sampling, batching, exporting |
| OTLP | The wire protocol for traces, metrics and logs, over gRPC (port 4317) or HTTP (port 4318) |
| Collector | A standalone service that receives, processes and exports telemetry; Alloy is one distribution |
| Semantic conventions | Standard attribute names: `service.name`, `http.request.method`, `db.system` |

Its value is that instrumentation and backend are decoupled. ShopSphere sends OTLP; whether it lands in Tempo, Jaeger, a commercial vendor or all three is a collector configuration change.

### 18.2 Three ways to use OpenTelemetry in Spring Boot

| | Spring Boot starter (Micrometer + OTel) | OpenTelemetry Java agent | OTel community Spring Boot starter |
| --- | --- | --- | --- |
| How | Dependency; Micrometer Observation creates spans, bridged to the OTel SDK | `-javaagent:opentelemetry-javaagent.jar`, bytecode instrumentation | Dependency maintained by the OTel project |
| Instrumentation source | Spring's own observations | OTel's instrumentation of hundreds of libraries | OTel library instrumentation, Spring-configured |
| Code changes | None for standard paths | None | None |
| Coverage of non-Spring libraries | What Micrometer supports | Broadest | Broad |
| Attribute naming | Spring's conventions | OTel semantic conventions | OTel semantic conventions |
| Startup and overhead | Low | Higher startup time | Low |
| Native image (GraalVM) | Supported | Not supported | Supported |
| Supported by | Spring team | OTel community | OTel community |

This guide uses the **Spring Boot starter**: it is part of the Spring stack you already use, integrates with Micrometer metrics, MDC and the Observation API, and needs no agent in the container. Choose the agent when you need coverage of libraries Spring does not instrument, or a uniform setup across Java services that are not all Spring.

### 18.3 Configuration: Spring Boot 4

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-opentelemetry</artifactId>
</dependency>
```

This starter includes the OpenTelemetry API and SDK, Micrometer Tracing's OTel bridge, and OTLP exporters.

```yaml
# config-repo/application.yml (shared by every service)
management:
  tracing:
    sampling:
      probability: 1.0                       # development; see 18.6 for production
  opentelemetry:
    tracing:
      export:
        otlp:
          endpoint: http://alloy:4318/v1/traces    # OTLP over HTTP to Alloy
    resource-attributes:
      deployment.environment: ${SHOPSPHERE_ENV:local}
      service.version: ${APP_VERSION:dev}
  otlp:
    metrics:
      export:
        enabled: false                       # metrics are scraped by Prometheus instead
```

- `service.name` is set from `spring.application.name` automatically.
- Resource attributes are added to every span from this service.
- Boot also maps a subset of standard OTel environment variables, such as `OTEL_EXPORTER_OTLP_ENDPOINT`, to these properties, so platform teams can configure services the way they configure non-Spring ones.

Exporting **logs** over OTLP is also possible with additional configuration, including an OpenTelemetry Logback appender. ShopSphere ships logs through stdout and Alloy instead, which keeps applications independent of the logging backend and keeps `docker logs` working.

### 18.4 Configuration: Spring Boot 3

```xml
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
<dependency>
  <groupId>io.opentelemetry</groupId>
  <artifactId>opentelemetry-exporter-otlp</artifactId>
</dependency>
```

```yaml
management:
  tracing:
    sampling:
      probability: 1.0
  otlp:
    tracing:
      endpoint: http://alloy:4318/v1/traces
```

### 18.5 Custom spans, attributes and events

Prefer the **Observation API** (section 10.8): one call gives a timer and a span. Use the **Tracer API** when you need span-only features such as events or manual scoping:

```java
package com.shopsphere.payment.domain;

@Service
public class PaymentService {

    private final Tracer tracer;
    private final PaymentGatewayClient gateway;

    public PaymentService(Tracer tracer, PaymentGatewayClient gateway) {
        this.tracer = tracer;
        this.gateway = gateway;
    }

    public Payment charge(ChargeRequest request, String idempotencyKey) {
        Span span = tracer.nextSpan().name("charge-card").start();             // 1
        try (Tracer.SpanInScope scope = tracer.withSpan(span)) {               // 2
            span.tag("order.id", String.valueOf(request.orderId()));           // 3
            span.tag("payment.method", request.method());
            span.event("fraud-check-passed");                                  // 4
            GatewayResponse response = gateway.charge(request, idempotencyKey);
            span.tag("gateway.status", response.status());
            return Payment.from(response);
        } catch (RuntimeException ex) {
            span.error(ex);                                                    // 5
            throw ex;
        } finally {
            span.end();                                                        // 6
        }
    }
}
```

1. Creates a child of the current span (the incoming request's span).
2. Makes it current, so log lines inside carry its span ID and nested calls become its children.
3. Attributes: high cardinality is fine on spans.
4. An event is a timestamped marker inside the span.
5. Marks the span as an error and records the exception.
6. Always end spans, or they are never exported.

**Naming spans.** Use low-cardinality names that describe the operation: `charge-card`, `GET /api/v1/orders/{id}`. Put IDs in attributes, not names; a name per order defeats grouping in the trace UI.

**JDBC spans.** Boot does not trace JDBC by default. The third-party `net.ttddyy.observation:datasource-micrometer-spring-boot` starter adds spans for connections and queries, which is how you find the slow `SELECT ... FOR UPDATE` in 17.1.

### 18.6 Sampling in production

Head sampling in the services:

```yaml
management:
  tracing:
    sampling:
      probability: 0.1              # 10% of traces, decided at the edge and propagated
```

Or keep 100% at the source and tail-sample in Alloy, keeping every error and every slow trace:

```alloy
otelcol.processor.tail_sampling "default" {
  decision_wait = "10s"                       // wait for late spans of a trace

  policy {
    name = "errors"
    type = "status_code"
    status_code { status_codes = ["ERROR"] }
  }
  policy {
    name = "slow"
    type = "latency"
    latency { threshold_ms = 1000 }
  }
  policy {
    name = "baseline"
    type = "probabilistic"
    probabilistic { sampling_percentage = 5 }
  }

  output {
    traces = [otelcol.processor.batch.default.input]
  }
}
// then route otelcol.receiver.otlp output to otelcol.processor.tail_sampling.default.input
```

Tail sampling needs every span of a trace to reach the **same** Alloy instance. With several Alloy replicas, put a load-balancing exporter tier in front that routes by trace ID.

### 18.7 The collector: why not export straight to the backend?

Services can export directly to Tempo. A collector tier (Alloy here) is still worth having:

- Services know one address; backends can change without redeploying them.
- Batching, retries and buffering happen outside the application.
- Tail sampling, attribute redaction and enrichment happen in one place.
- One pipeline can fan out to several backends during a migration.

### Common mistakes

- Two tracer bridges on the classpath (Brave and OTel). Boot picks one and behavior is confusing; use exactly one.
- Endpoint without the `/v1/traces` path when using the HTTP exporter property, or the gRPC port (4317) with the HTTP exporter.
- Default 10% sampling in development, then "tracing does not work".
- Span names containing IDs.
- Leaving the OTLP metrics push enabled with no collector listening for metrics, producing export errors every minute.

### Exercises

1. Add the starter to every service, point it at Alloy, and find a checkout trace in Tempo containing spans from five services.
2. Add the `charge-card` span with `order.id` and an event, and find it by attribute in the trace UI.
3. Add `datasource-micrometer-spring-boot` to Inventory Service and confirm SQL spans appear under the reservation call.
4. Configure tail sampling, generate 500 orders with a few failures, and confirm every failed trace was kept.

### Key takeaways

- OpenTelemetry standardizes the API, the wire protocol (OTLP) and attribute names, decoupling apps from backends.
- On Boot 4, `spring-boot-starter-opentelemetry` plus one endpoint property traces every service.
- Use the Observation API for most custom instrumentation and the Tracer for span-specific detail.
- Sample at the head for simplicity, at the tail to keep what matters.

---

## 19. Distributed tracing with Zipkin

**Learning objectives**

- Describe Zipkin's architecture and where it still fits.
- Configure Spring Boot with Brave to report to Zipkin, on Boot 4 and Boot 3.
- Use the Zipkin UI to find and analyze traces.

### 19.1 Zipkin in context

Zipkin, created at Twitter, was one of the first open-source distributed tracing systems, and its data model and B3 headers shaped much of what followed. It is a single, easy-to-run server with a UI, an API and pluggable storage.

```mermaid
flowchart LR
    S1[order-service<br/>Brave] -- "HTTP JSON spans<br/>:9411/api/v2/spans" --> Z
    S2[payment-service<br/>Brave] --> Z
    subgraph Z["Zipkin server"]
        C[Collector] --> ST[(Storage<br/>in-memory, Elasticsearch,<br/>Cassandra, MySQL)]
        ST --> API[Query API]
        API --> UI[Web UI]
    end
```

| Choose Zipkin when | Choose Tempo (or another OTLP backend) when |
| --- | --- |
| You want the simplest possible tracing setup for learning or a small system | You use Grafana and want traces linked to Loki and Prometheus |
| You already run Zipkin and Brave | You want cheap object-storage-backed retention at scale |
| | You standardize on OpenTelemetry end to end |

### 19.2 Running Zipkin

```yaml
zipkin:
  image: openzipkin/zipkin:3
  ports: ["9411:9411"]
  # environment:
  #   STORAGE_TYPE: elasticsearch          # default is in-memory: traces vanish on restart
  #   ES_HOSTS: http://elasticsearch:9200
```

Open `http://localhost:9411`.

### 19.3 Configuring Spring Boot

**Spring Boot 4:**

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-zipkin</artifactId>
</dependency>
```

```yaml
management:
  tracing:
    sampling:
      probability: 1.0
    export:
      zipkin:
        endpoint: http://zipkin:9411/api/v2/spans
```

**Spring Boot 3:**

```xml
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-tracing-bridge-brave</artifactId>
</dependency>
<dependency>
  <groupId>io.zipkin.reporter2</groupId>
  <artifactId>zipkin-reporter-brave</artifactId>
</dependency>
```

```yaml
management:
  tracing:
    sampling:
      probability: 1.0
  zipkin:
    tracing:
      endpoint: http://zipkin:9411/api/v2/spans
```

Everything else in this guide (Observation API, `@Observed`, MDC correlation, baggage, the `Tracer` interface) works identically, because your code talks to Micrometer Tracing, not to Brave or OpenTelemetry. Switching tracers is a dependency and property change.

**OpenTelemetry to Zipkin.** OpenTelemetry has deprecated its Zipkin exporter, and Spring Boot's auto-configuration for it is scheduled for removal in Boot 4.2. If you want OpenTelemetry instrumentation with a Zipkin UI, either use Brave as above, or send OTLP to a collector or to Zipkin's OTLP ingestion module.

### 19.4 Using the Zipkin UI

1. **Find a trace:** filter by `serviceName=order-service`, `spanName`, minimum duration, or tags such as `error` or `http.status_code=500`.
2. **Trace view:** the waterfall of spans, with service, duration and tags. Click a span for its annotations and tags.
3. **Lookup by ID:** paste a trace ID from a log line or the `X-Trace-Id` response header.
4. **Dependencies:** a graph of which services call which, with call counts and errors, built from spans.

### Common mistakes

- In-memory storage in a shared environment: every restart erases history.
- Brave and OTel bridges on the classpath together.
- Endpoint without `/api/v2/spans`.

### Exercises

1. Switch Order and Payment Service to Brave and Zipkin, place an order, and find the trace by duration.
2. Open the dependencies view and compare it with the architecture diagram of ShopSphere.
3. Switch back to OpenTelemetry and Tempo by changing only dependencies and properties. Confirm no Java code changed.

### Key takeaways

- Zipkin is a simple, complete tracing server, still a good learning and small-system option.
- Boot 4 uses `spring-boot-starter-zipkin` with Brave; your instrumentation code is tracer-neutral.
- OpenTelemetry's Zipkin exporter is deprecated; for OTel, prefer an OTLP backend such as Tempo.

---

## 20. Distributed tracing with Grafana Tempo

**Learning objectives**

- Describe Tempo's architecture and why it is cheap to run at scale.
- Configure Tempo to receive OTLP, store traces and generate metrics from spans.
- Query traces with TraceQL.
- Use service graphs and span metrics in Grafana.

### 20.1 Tempo's design

Tempo stores traces in object storage (or local disk), indexed only by trace ID plus columnar block storage (Apache Parquet) that TraceQL can search. No separate search database such as Elasticsearch or Cassandra is required, which keeps cost low even with high volumes.

```mermaid
flowchart LR
    A[Alloy<br/>OTLP exporter] -- "OTLP gRPC :4317" --> D[Distributor]
    D --> I[Ingester<br/>recent traces, WAL]
    I --> B[("Blocks (Parquet)<br/>local disk or S3/GCS")]
    D --> MG[Metrics generator]
    MG -- "remote write<br/>span metrics, service graph" --> P[(Prometheus)]
    Q[Query frontend / querier] --> I
    Q --> B
    G[Grafana] -- "TraceQL, trace by ID" --> Q
    G --> P
```

### 20.2 Configuration

```yaml
# observability/tempo/tempo.yaml
stream_over_http_enabled: true

server:
  http_listen_port: 3200

distributor:
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: 0.0.0.0:4317        # must listen on all interfaces inside the container
        http:
          endpoint: 0.0.0.0:4318

ingester:
  max_block_duration: 5m

compactor:
  compaction:
    block_retention: 72h                # keep traces for 3 days

metrics_generator:
  registry:
    external_labels:
      source: tempo
  storage:
    path: /var/tempo/generator/wal
    remote_write:
      - url: http://prometheus:9090/api/v1/write
        send_exemplars: true
  traces_storage:
    path: /var/tempo/generator/traces

storage:
  trace:
    backend: local                      # s3 | gcs | azure in production
    wal:
      path: /var/tempo/wal
    local:
      path: /var/tempo/blocks

overrides:
  defaults:
    metrics_generator:
      processors: [service-graphs, span-metrics, local-blocks]
```

- **Receivers** accept OTLP. In ShopSphere, Alloy forwards to `tempo:4317`; services never talk to Tempo directly.
- **Retention** is enforced by the compactor.
- **Metrics generator** derives Prometheus metrics from spans and remote-writes them. Prometheus must run with `--web.enable-remote-write-receiver`.
- **`local-blocks`** enables TraceQL metrics queries over recent data.

### 20.3 Finding traces with TraceQL

TraceQL selects spans by their attributes and structure. Attributes are scoped: `resource.` (from the service), `span.` (on the span), or unscoped (either).

| Need | TraceQL |
| --- | --- |
| Slow checkouts | `{ resource.service.name = "order-service" && span.http.route = "/api/v1/orders" && duration > 2s }` |
| Any error in Payment | `{ resource.service.name = "payment-service" && status = error }` |
| A specific order | `{ span.order.id = "9182" }` |
| 5xx responses anywhere | `{ span.http.response.status_code >= 500 }` |
| Order traces where Payment was slow (structural) | `{ resource.service.name = "order-service" } >> { resource.service.name = "payment-service" && duration > 1s }` |
| Error rate of Payment spans over time (TraceQL metrics) | `{ resource.service.name = "payment-service" && status = error } \| rate()` |

Attribute names depend on the instrumentation. Spring's observations and OTel semantic conventions differ in places; open one trace first and read the exact attribute names before writing queries.

### 20.4 Service graphs and span metrics

The metrics generator turns traces into metrics you can chart and alert on, even for services that export no metrics of their own:

| Processor | Produces | Example metric |
| --- | --- | --- |
| `span-metrics` | Request count, errors and latency histogram per service and span name | `traces_spanmetrics_calls_total`, `traces_spanmetrics_latency_bucket` |
| `service-graphs` | Calls, failures and latency per caller → callee edge | `traces_service_graph_request_total`, `traces_service_graph_request_failed_total` |

In Grafana's Tempo data source, the **Service Graph** tab draws ShopSphere's live topology from these metrics: nodes per service, edges with request rate and error percentage. It is the architecture diagram, generated from reality.

### 20.5 Scaling Tempo

The single-binary mode used here is fine for development and small systems. In production, run Tempo in distributed mode (separate distributors, ingesters, queriers, compactors) with object storage, and size retention to cost: traces are mostly useful for days, not months. Long-term trends belong in span metrics stored in Prometheus.

### Common mistakes

- Receiver endpoints left at the default localhost binding inside the container, so nothing outside can send.
- Volume permissions: Tempo runs as UID 10001 and cannot write to a root-owned volume (the `tempo-init` service in 16.4 fixes this).
- Forgetting `--web.enable-remote-write-receiver`, so service graphs stay empty.
- Writing TraceQL with guessed attribute names.

### Exercises

1. Start Tempo with the configuration above, place orders, and open a trace by ID from a log line.
2. Write a TraceQL query for checkouts slower than 1 second where Payment returned an error.
3. Open the Service Graph and compare it with the target architecture. Stop Inventory Service and watch the edge turn red.
4. Chart `traces_spanmetrics_calls_total` for Payment and compare it with `http_server_requests_seconds_count` from Micrometer.

### Key takeaways

- Tempo stores traces cheaply in blocks, searchable with TraceQL, with no separate index database.
- Alloy forwards OTLP to Tempo; Tempo's metrics generator writes span metrics and service graphs to Prometheus.
- Read real attribute names from a trace before writing queries.

---

## 21. Logs, metrics and traces correlation

**Learning objectives**

- Link all three signals in Grafana: metrics to traces, traces to logs, logs to traces, traces to metrics.
- Enable exemplars end to end.
- Walk through an incident investigation using the links.

### 21.1 The links and what makes each work

```mermaid
flowchart LR
    M["Metrics (Prometheus)<br/>latency histogram"] -- "exemplar: trace_id<br/>on a histogram bucket" --> T
    T["Traces (Tempo)<br/>span with service.name"] -- "tracesToLogs:<br/>service_name + trace_id" --> L
    L["Logs (Loki)<br/>trace_id metadata"] -- "derived field:<br/>trace_id -> Tempo" --> T
    T -- "tracesToMetrics:<br/>service.name -> application" --> M
```

| Link | Mechanism | Requirement |
| --- | --- | --- |
| Metric → trace | **Exemplars**: a sample trace ID attached to a histogram bucket observation | Micrometer Prometheus registry + tracing; Prometheus `exemplar-storage` feature; Grafana `exemplarTraceIdDestinations` |
| Log → trace | **Derived field** on the trace ID | `trace_id` in structured metadata (or JSON); Loki data source configured |
| Trace → logs | **Trace to logs** query built from span attributes | Shared service label (`service.name` ↔ `service_name`) and `trace_id` in logs |
| Trace → metrics | **Trace to metrics** queries with span tags | `service.name` ↔ `application` mapping |

### 21.2 Exemplars

When Micrometer Tracing is active, Boot's Prometheus registry attaches the current trace ID to histogram and counter observations as **exemplars**. They are exposed in the OpenMetrics format, which Prometheus requests automatically.

```text
http_server_requests_seconds_bucket{application="order-service",uri="/api/v1/orders",le="4.0"} 1842 # {trace_id="4bf92f3577b34da6a3ce929d0e0e4736",span_id="00f067aa0ba902b7"} 3.41 1763288142.317
```

Prometheus stores them when started with `--enable-feature=exemplar-storage` (already set in 16.4). In a Grafana time-series panel, enable **Exemplars** in the query options: diamonds appear on the latency graph, and clicking one opens that exact trace.

### 21.3 The complete data source provisioning

```yaml
# observability/grafana/provisioning/datasources/datasources.yml
apiVersion: 1
datasources:

  - name: Prometheus
    type: prometheus
    uid: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    jsonData:
      timeInterval: 15s
      exemplarTraceIdDestinations:
        - name: trace_id                  # the exemplar label Micrometer writes
          datasourceUid: tempo

  - name: Loki
    type: loki
    uid: loki
    access: proxy
    url: http://loki:3100
    jsonData:
      derivedFields:
        - name: TraceID                   # from structured metadata set by Alloy
          matcherType: label
          matcherRegex: trace_id
          datasourceUid: tempo
          url: "$${__value.raw}"           # $$ escapes $ in provisioning files
          urlDisplayLabel: View trace

  - name: Tempo
    type: tempo
    uid: tempo
    access: proxy
    url: http://tempo:3200
    jsonData:
      tracesToLogsV2:
        datasourceUid: loki
        spanStartTimeShift: "-2m"
        spanEndTimeShift: "2m"
        filterByTraceID: true
        tags:
          - key: service.name             # span resource attribute
            value: service_name           # Loki label
      tracesToMetrics:
        datasourceUid: prometheus
        spanStartTimeShift: "-5m"
        spanEndTimeShift: "5m"
        tags:
          - key: service.name
            value: application
        queries:
          - name: Request rate
            query: "sum(rate(http_server_requests_seconds_count{$$__tags}[5m]))"
          - name: Error rate
            query: "sum(rate(http_server_requests_seconds_count{$$__tags,status=~\"5..\"}[5m]))"
      serviceMap:
        datasourceUid: prometheus
      nodeGraph:
        enabled: true
      lokiSearch:
        datasourceUid: loki
```

The label names line up only because earlier sections chose them consistently: Alloy sets `service_name` from the Compose service name, which matches `spring.application.name`, which becomes both the trace's `service.name` and the metrics' `application` tag. Name services identically everywhere, and this mapping is free.

### 21.4 An investigation, end to end

The scenario: at 14:05, the checkout p95 alert fires.

1. **Alert → dashboard.** The alert links to the ShopSphere overview. p95 checkout time jumped from 400 ms to 3.2 s; error ratio is unchanged. A deployment annotation shows `payment-service 2.3.0` at 14:02.
2. **Dashboard → trace.** Exemplar diamonds on the latency panel sit near 3 s. Click one; Tempo opens trace `4bf92f35...`.
3. **Trace → where.** The waterfall shows Order's call to Payment taking 2.8 s, and inside Payment a JDBC span `select ... for update` taking 2.7 s.
4. **Trace → logs.** "Logs for this span" opens Loki with `{service_name="payment-service"} | trace_id="4bf92f35..."`. One line: `WARN Lock wait on payments row for idempotency key order-9182`.
5. **Logs → scope.** Remove the trace filter and count: `sum(count_over_time({service_name="payment-service"} |= "Lock wait" [5m]))` shows the warnings started at 14:02.
6. **Conclusion.** Version 2.3.0 added a `SELECT ... FOR UPDATE` on the idempotency check, serializing concurrent payments. Roll back, then fix.

Time from alert to cause: a few minutes, without SSH, without guessing which log lines belong together.

### Common mistakes

- Different names for the same service in metrics, logs and traces, so every link opens an empty query.
- Exemplars not appearing: histogram disabled for the metric, exemplar storage feature off, or the panel's exemplar toggle off.
- Trace IDs only in the log message text and not as a field or metadata, so derived fields need fragile regexes.
- Clock skew between hosts making time-shifted queries miss the logs; keep NTP running.

### Exercises

1. Provision the data sources above and verify each link: exemplar → trace, trace → logs, log → trace, trace → metrics.
2. Reproduce the investigation: add a 2-second sleep in Payment behind a feature flag, turn it on, and follow the steps from the alert to the log line.
3. Rename one service in Compose only, and observe which links break and why.

### Key takeaways

- Exemplars link metrics to traces; trace IDs link traces and logs in both directions.
- The links work only when the service name and trace ID are consistent across all three signals.
- A correlated stack turns an incident into a few clicks: alert, graph, trace, log.

---

# Part VI: Operations

## 22. Alerting and notifications

**Learning objectives**

- Decide what deserves an alert, and what does not.
- Write Prometheus alert rules for ShopSphere, including SLO burn-rate alerts.
- Route, group, inhibit and silence alerts with Alertmanager, and notify Slack and email.
- Alert on logs with Loki, and know when to use Grafana-managed alerts.

### 22.1 Principles

An alert interrupts a human. Every alert must be **actionable**, **urgent** and **real**. Alert fatigue, where people learn to ignore alerts, is more dangerous than a missing alert.

| Do | Do not |
| --- | --- |
| Alert on **symptoms** users feel: errors, latency, failed checkouts | Alert on every **cause**: CPU 80%, one pod restarted |
| Use a `for:` duration so a single bad scrape does not page anyone | Fire on one sample |
| Attach a runbook link and a dashboard link | Send "Something is wrong with order-service" |
| Route by severity: page for `critical`, ticket or chat for `warning` | Page for everything |
| Review alerts monthly: delete ones nobody acted on | Let alerts accumulate |

Causes such as high CPU or a full pool are still worth watching. Put them on dashboards and as `warning` alerts to a chat channel, so they inform an investigation without waking someone.

### 22.2 The alerting pipeline

```mermaid
flowchart LR
    P[Prometheus<br/>evaluates rules every 15 s] -- "firing / resolved" --> AM
    LR[Loki ruler<br/>log-based rules] --> AM
    subgraph AM["Alertmanager"]
        G[Group<br/>by alertname, application] --> I[Inhibit<br/>suppress dependents]
        I --> S[Silence<br/>planned maintenance]
        S --> R[Route<br/>by severity, team]
    end
    R -- critical --> PG[Pager / phone]
    R -- critical, warning --> SL[Slack #shopsphere-alerts]
    R -- warning --> EM[Email digest]
```

An alert moves through three states: **inactive**, **pending** (condition true, waiting out `for:`), and **firing**.

### 22.3 Alert rules for ShopSphere

```yaml
# observability/prometheus/rules/alerts.yml
groups:
  - name: shopsphere-availability
    rules:

      - alert: ServiceDown
        expr: up{job=~"shopsphere.*"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "{{ $labels.instance }} is not responding to scrapes"
          description: "Prometheus has failed to scrape {{ $labels.instance }} ({{ $labels.job }}) for 1 minute."
          runbook_url: https://wiki.example.com/runbooks/service-down
          dashboard: http://localhost:3000/d/shopsphere-overview

      - alert: HighErrorRate
        expr: application:http_errors:ratio5m > 0.02
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "{{ $labels.application }} 5xx ratio is {{ $value | humanizePercentage }}"
          runbook_url: https://wiki.example.com/runbooks/high-error-rate

      - alert: HighLatencyP95
        expr: application:http_latency:p95_5m > 1
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "{{ $labels.application }} p95 latency is {{ $value | humanizeDuration }}"

  - name: shopsphere-business
    rules:

      - alert: CheckoutFailuresHigh
        expr: |
          sum(rate(shopsphere_orders_placed_total{outcome=~"payment_failed|error"}[10m]))
          /
          sum(rate(shopsphere_orders_placed_total[10m])) > 0.05
        for: 10m
        labels:
          severity: critical
        annotations:
          summary: "More than 5% of checkouts are failing"

      - alert: NoOrdersPlaced
        expr: sum(rate(shopsphere_orders_placed_total{outcome="paid"}[15m])) == 0
        for: 15m
        labels:
          severity: critical
        annotations:
          summary: "No successful orders in 15 minutes"
          description: "Either traffic stopped or checkout is broken. Check the gateway and Order Service."

  - name: shopsphere-saturation
    rules:

      - alert: DbPoolExhausted
        expr: max by (application) (hikaricp_connections_pending) > 0
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "{{ $labels.application }} has threads waiting for DB connections"

      - alert: HeapPressure
        expr: |
          sum by (application, instance) (jvm_memory_used_bytes{area="heap"})
          / sum by (application, instance) (jvm_memory_max_bytes{area="heap"}) > 0.9
        for: 15m
        labels:
          severity: warning
        annotations:
          summary: "{{ $labels.instance }} heap above 90% for 15 minutes"

      - alert: CircuitBreakerOpen
        expr: resilience4j_circuitbreaker_state{state="open"} == 1
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "Circuit breaker {{ $labels.name }} is open in {{ $labels.application }}"
```

Notes on these rules:

- **`NoOrdersPlaced`** catches what error-rate alerts miss: if the gateway is down, there are no errors in Order Service, just silence. Tune it for quiet hours, or compare against the same time last week.
- **Templates** in annotations (`{{ $labels.application }}`, `{{ $value }}`) make notifications self-explanatory.
- The rules reuse **recording rules** from section 11.5, keeping evaluation cheap.

### 22.4 SLO burn-rate alerts

Threshold alerts are blunt: 2% errors for 5 minutes may be noise for one service and a disaster for another. **Service level objectives** give a sharper tool.

Suppose the checkout SLO is **99.5% of checkouts succeed over 30 days**. The **error budget** is 0.5%. The **burn rate** is how fast you consume it: a burn rate of 1 uses exactly the budget in 30 days; a burn rate of 14.4 would use 2% of the monthly budget in one hour.

```yaml
      - alert: CheckoutErrorBudgetBurnFast
        expr: |
          (
            sum(rate(shopsphere_orders_placed_total{outcome=~"payment_failed|error"}[1h]))
            / sum(rate(shopsphere_orders_placed_total[1h]))
          ) > (14.4 * 0.005)
          and
          (
            sum(rate(shopsphere_orders_placed_total{outcome=~"payment_failed|error"}[5m]))
            / sum(rate(shopsphere_orders_placed_total[5m]))
          ) > (14.4 * 0.005)
        labels:
          severity: critical
        annotations:
          summary: "Checkout is burning its 30-day error budget 14x too fast"
```

The long window (1 hour) proves it is significant; the short window (5 minutes) proves it is still happening, so the alert resolves quickly after a fix. Add a slower pair (for example 6 hours and 30 minutes at a lower multiplier) as a `warning` for gradual degradation.

### 22.5 Alertmanager configuration

```yaml
# observability/alertmanager/alertmanager.yml
global:
  resolve_timeout: 5m
  smtp_smarthost: smtp.example.com:587
  smtp_from: alerts@shopsphere.example.com
  smtp_auth_username: alerts@shopsphere.example.com
  smtp_auth_password_file: /etc/alertmanager/secrets/smtp_password

route:
  receiver: slack-default
  group_by: [alertname, application]       # one notification per alert type per service
  group_wait: 30s                          # wait to batch alerts that start together
  group_interval: 5m                       # wait before sending updates to a group
  repeat_interval: 4h                      # re-notify if still firing
  routes:
    - matchers: [severity="critical"]
      receiver: oncall
      continue: true                       # also evaluate the next routes
    - matchers: [severity="warning"]
      receiver: email-team

receivers:
  - name: slack-default
    slack_configs:
      - api_url_file: /etc/alertmanager/secrets/slack_webhook
        channel: "#shopsphere-alerts"
        send_resolved: true
        title: '{{ .Status | toUpper }}: {{ .CommonLabels.alertname }} ({{ .CommonLabels.application }})'
        text: |
          {{ range .Alerts }}*{{ .Annotations.summary }}*
          {{ .Annotations.description }}
          Runbook: {{ .Annotations.runbook_url }}
          {{ end }}

  - name: oncall
    slack_configs:
      - api_url_file: /etc/alertmanager/secrets/slack_webhook
        channel: "#shopsphere-oncall"
        send_resolved: true
    # pagerduty_configs: / opsgenie_configs: for phone paging

  - name: email-team
    email_configs:
      - to: shopsphere-team@example.com
        send_resolved: true

inhibit_rules:
  - source_matchers: [alertname="ServiceDown"]          # if a service is down...
    target_matchers: [severity="warning"]               # ...suppress its warnings
    equal: [application]
```

- **Grouping** turns 30 instances failing at once into one notification.
- **Inhibition** stops a flood of symptoms from the same root cause.
- **Silences** (created in the Alertmanager UI at `:9093` or with `amtool`) mute matching alerts during planned maintenance, with an expiry and a comment.
- **Secrets** come from files (`api_url_file`, `smtp_auth_password_file`), mounted from Docker or Kubernetes secrets, never inline in Git.

Test the whole path before you need it:

```bash
amtool check-config alertmanager.yml
amtool alert add TestAlert severity=warning application=order-service \
       --annotation=summary="Test notification" --alertmanager.url=http://localhost:9093
```

### 22.6 Log-based alerts with Loki

Some conditions only exist in logs. Loki's ruler evaluates LogQL metric queries and sends alerts to the same Alertmanager:

```yaml
# observability/loki/rules/fake/shopsphere.yml   ("fake" is the tenant when auth is disabled)
groups:
  - name: shopsphere-logs
    rules:
      - alert: PaymentGatewayAuthFailures
        expr: sum(count_over_time({service_name="payment-service"} |= "401 Unauthorized" [5m])) > 5
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Payment gateway is rejecting our credentials"
```

Prefer a metric when you control the code: a counter `payment.gateway.errors{type="auth"}` is cheaper and more reliable than parsing log text.

### 22.7 Grafana-managed alerting

Grafana can also evaluate alert rules over any data source (Prometheus, Loki, Tempo span metrics), with **contact points** (Slack, email, PagerDuty, webhooks) and **notification policies** for routing, configured in the UI or provisioned from files.

| | Prometheus rules + Alertmanager | Grafana-managed alerts |
| --- | --- | --- |
| Rules live in | Git, next to Prometheus | Grafana (provisionable to Git) |
| Data sources | Prometheus only (Loki ruler for logs) | Any Grafana data source, including combinations |
| Keeps working if Grafana is down | Yes | No |
| Best for | Core infrastructure and service alerts | Cross-source alerts, teams that live in Grafana |

A common split: critical service alerts in Prometheus and Alertmanager, so alerting does not depend on the visualization layer; exploratory and cross-source alerts in Grafana.

### Common mistakes

- No `for:` duration: flapping alerts.
- Paging on causes (CPU, restarts) instead of symptoms.
- Alerts without runbooks, so the person woken at 3 a.m. starts from zero.
- Not testing the notification path until a real incident.
- Webhook URLs and passwords committed in `alertmanager.yml`.

### Exercises

1. Load the rules above, stop Inventory Service, and follow `ServiceDown` from pending to firing to a Slack (or webhook.site) notification.
2. Verify inhibition: with Inventory down, confirm its `warning` alerts are suppressed.
3. Implement the burn-rate alert, make Payment fail 10% of charges, and measure how long the alert takes to fire and to resolve after you fix it.
4. Write a runbook for `DbPoolExhausted`: what to check, in which order, with the exact queries.

### Key takeaways

- Alert on symptoms, with durations, runbooks and severities; watch causes on dashboards.
- Burn-rate alerts on SLOs are more precise than fixed thresholds.
- Alertmanager groups, inhibits, silences and routes; secrets come from files.
- Test the notification path regularly.

---

## 23. Production monitoring and troubleshooting

**Learning objectives**

- Define SLIs and SLOs for ShopSphere and connect them to dashboards and alerts.
- Follow a systematic troubleshooting method.
- Diagnose the common production failure patterns from their signals.
- Control telemetry cost and protect sensitive data.
- Review a service against a production observability checklist.

### 23.1 SLIs and SLOs

A **service level indicator (SLI)** is a measurement of user experience. A **service level objective (SLO)** is the target for it.

| User journey | SLI | SLO (30 days) | Source |
| --- | --- | --- | --- |
| Checkout | Ratio of checkouts that succeed (excluding customer errors such as out of stock) | 99.5% | `shopsphere_orders_placed_total` |
| Checkout speed | Ratio of checkouts completed under 2 s | 95% | `shopsphere_checkout_duration_seconds_bucket{le="2.0"}` |
| Product page | Ratio of `GET /products/{sku}` under 300 ms and not 5xx | 99% | `http_server_requests_seconds` for Product Service |
| Order confirmation email | Ratio of notifications sent within 5 minutes | 99% | Notification Service counter |

The checkout speed SLI is a ratio of buckets, which is why the SLO bucket at 2 s matters (section 10.6):

```promql
sum(rate(shopsphere_checkout_duration_seconds_bucket{le="2.0"}[30d]))
/
sum(rate(shopsphere_checkout_duration_seconds_count[30d]))
```

SLOs make decisions explicit. Budget left: ship features. Budget burning: prioritize reliability.

### 23.2 A troubleshooting method

Under pressure, follow the same steps every time.

```mermaid
flowchart TB
    A[1. Confirm impact<br/>SLO dashboards: who is affected, since when?] --> B[2. What changed?<br/>deploy annotations, config commits, traffic shape]
    B --> C[3. Locate<br/>RED per service, service graph, exemplars -> traces]
    C --> D[4. Explain<br/>logs for the failing traces; saturation metrics]
    D --> E{5. Mitigate first}
    E -->|recent deploy| F[Roll back]
    E -->|overload| G[Scale out / shed load]
    E -->|bad dependency| H[Circuit breaker, fallback, failover]
    F --> I[6. Verify recovery on the same SLO graphs]
    G --> I
    H --> I
    I --> J[7. Blameless review: fix root cause,<br/>add the missing signal or alert]
```

Mitigate before you fully understand. Rolling back a suspicious deployment at minute 5 is better than a perfect diagnosis at minute 50.

### 23.3 Failure patterns and their signals

| Symptom | Metrics to check | Trace pattern | Log pattern | Usual cause |
| --- | --- | --- | --- | --- |
| Latency up, errors flat | p95 per service; `http_client_requests` p95 per downstream | One child span dominates | Timeouts, retries | Slow dependency, lock contention, missing index |
| Errors up after a deploy | Error ratio per service with deploy annotation | Errors originate in one service | New exception type | Regression; roll back |
| Latency rises, then everything times out | `tomcat_threads_busy`, `hikaricp_connections_pending` rising | Spans waiting before work starts | `Connection is not available` | Pool or thread exhaustion; remote call inside a transaction |
| Sawtooth heap, rising floor, then restarts | `jvm_memory_used_bytes` after GC trending up; `jvm_gc_pause` growing | General slowness | `OutOfMemoryError`, or nothing (container OOM kill) | Memory leak; heap too small; unbounded cache |
| Container restarts, no Java errors | Container memory vs limit; restart count | Traces end abruptly | None | Kernel OOM kill (exit code 137) |
| One instance bad, others fine | Metrics by `instance` | Slow spans all on one host | Errors from one instance | Noisy neighbor, bad node, stale config |
| Intermittent connection errors after scaling down | `http_client_requests` errors by `client.name` | Client spans failing immediately | `Connection refused` to an old IP | Stale discovery caches (Eureka); needs retry on another instance |
| Checkout succeeds but orders stuck `PENDING` | `shopsphere_orders_pending` growing | Saga traces missing the final step | Errors in reconciliation job | Crash mid-saga; failed compensation |
| Gradual error-budget burn | Burn-rate warning; slow-window error ratio | Scattered failures | Occasional timeouts | Capacity creeping toward a limit |

### 23.4 Worked scenarios

**Scenario A: pool exhaustion.** p95 for Order Service climbs from 300 ms to 30 s over ten minutes. `hikaricp_connections_pending` rises to 40; active connections sit at the maximum of 10. A trace shows the `POST /orders` server span with a gap before any JDBC span. The thread dump (`/actuator/threaddump`) shows 40 threads waiting in `HikariPool.getConnection` and 10 threads holding connections while blocked in a `RestClient` call to Payment. Cause: a `@Transactional` method making a remote call. Mitigation: raise the pool temporarily and restart. Fix: move remote calls out of the transaction (microservices guide, section 8.9).

**Scenario B: slow dependency.** Error rates are flat, but checkout p95 doubles. `http_client_requests_seconds` p95 for `client.name=payment-service` doubled at the same time; Payment's own server p95 also doubled. The service graph shows the Payment → payment-gateway edge slow. Payment's logs show gateway latency warnings. The circuit breaker is not opening, because calls succeed slowly. Mitigation: lower the read timeout so slow calls fail and the breaker opens, and enable the fallback path. Long term: a slow-call rate threshold in the circuit breaker.

**Scenario C: memory leak.** Inventory restarts every 6 hours with no error log. Container memory metrics show working set climbing to the limit, then a restart; `jvm_memory_used_bytes{area="heap"}` after GC shows a rising floor. Take a heap dump from a staging replica with the same traffic (never expose `/actuator/heapdump` publicly), open it in Eclipse MAT, and find a static `Map` of reservations that is never pruned.

### 23.5 Telemetry cost and retention

| Signal | Main cost driver | Controls |
| --- | --- | --- |
| Metrics | Active series = cardinality | Remove unused metrics with `MeterFilter.deny`; limit tag values; drop series at scrape with `metric_relabel_configs`; recording rules for dashboards |
| Logs | Volume (bytes per day) | `INFO` in production; drop health-check and noisy library logs in Alloy; avoid logging payloads; shorter retention for `DEBUG` streams |
| Traces | Spans per second × retention | Head sampling; tail sampling that keeps errors and slow traces; fewer internal spans; short retention backed by span metrics |

A reasonable starting retention: metrics 15 to 30 days at full resolution (longer, downsampled, in long-term storage), logs 7 to 30 days, traces 3 to 7 days. Adjust to compliance requirements and real usage.

Measure the stack itself: Prometheus `prometheus_tsdb_head_series`, Loki ingestion rate per `service_name`, Tempo spans received per service. The noisiest service is usually the cheapest to fix.

### 23.6 Protecting sensitive data

Telemetry often ends up with wider access than production databases. Treat it accordingly.

- **Do not log** secrets, card data, or personal data you are not permitted to keep (section 3.4).
- **Mask at the source** when a field must be logged partially, for example the last four digits of a card.
- **Mask in the pipeline** as a safety net. Alloy can rewrite lines before they reach Loki:

  ```alloy
  loki.process "spring_json" {
    // ...existing stages...
    stage.replace {
      expression = "(\"email\":\"[^@\"]{0,2})[^@\"]*(@[^\"]+\")"
      replace    = "$1***$2"
    }
  }
  ```

- **Span attributes and baggage** are telemetry too; do not put personal data in them.
- **Restrict access** to Grafana data sources by team or folder, and set retention to what policy allows.

### 23.7 Production observability checklist

Per service:

- [ ] `spring.application.name` is set and identical to the Compose or Kubernetes service name.
- [ ] Logs are JSON on stdout, at `INFO`, with `traceId` and `spanId` on every line.
- [ ] No secrets or personal data in logs, span attributes or baggage.
- [ ] Actuator exposes `health`, `info`, `prometheus` (and `loggers` internally), on a management port, secured.
- [ ] Liveness checks only internal state; readiness includes hard dependencies only.
- [ ] Every metric carries an `application` tag; HTTP server and client histograms are enabled.
- [ ] Business metrics exist for the service's key outcomes, with bounded tags.
- [ ] Traces export over OTLP; all HTTP clients are builder-created; context propagates across async boundaries.
- [ ] Log rotation is configured on the container runtime.

For the system:

- [ ] Every service appears in Prometheus targets, Loki and Tempo, and the service graph matches the architecture.
- [ ] Data sources are provisioned with exemplar, trace-to-logs, log-to-trace and trace-to-metrics links.
- [ ] An overview dashboard with business KPIs and RED per service is the first link in every alert.
- [ ] Deployments are annotated on dashboards.
- [ ] SLOs are defined for key journeys, with burn-rate alerts.
- [ ] Every alert has a severity, a runbook and a tested notification path.
- [ ] Retention and sampling are set deliberately, and telemetry volume is monitored.
- [ ] The observability stack itself is monitored and runs with redundancy in production.

### 23.8 Capstone exercises

1. Run ShopSphere with the full stack. Place 1 000 orders under load and confirm every dashboard panel, link and alert behaves as described.
2. **Game day.** Have a partner inject one fault without telling you: a sleep in Payment, a stopped Inventory instance, a pool size of 2, a memory leak, or a bad configuration value. Diagnose it using only Grafana, and write a short incident review.
3. Define SLOs for the product page and order confirmation email, implement their SLIs, and add burn-rate alerts.
4. Reduce telemetry volume by 50% without losing any signal used by a dashboard or alert. Document each change and its saving.
5. Replace the Spring Boot OpenTelemetry starter in one service with the OpenTelemetry Java agent. Compare span names, attributes and startup time.

### Key takeaways

- SLIs and SLOs turn "is it working?" into numbers that drive alerts and priorities.
- Troubleshoot the same way every time: impact, change, locate, explain, mitigate, verify, review.
- Each failure pattern has a recognizable signature across metrics, traces and logs.
- Control cost through cardinality, volume and sampling; protect sensitive data at the source and in the pipeline.

---

# Appendix A: Property cheat sheet

| Purpose | Spring Boot 4.x | Spring Boot 3.x |
| --- | --- | --- |
| JSON console logs | `logging.structured.format.console=logstash` | Same (3.4+) |
| Extra JSON fields | `logging.structured.json.add.<key>=<value>` | Same (3.4+) |
| Log file and rotation | `logging.file.name`, `logging.logback.rollingpolicy.*` | Same |
| Correlation pattern | `logging.pattern.correlation` | Same |
| Expose endpoints | `management.endpoints.web.exposure.include` | Same |
| Probes | `management.endpoint.health.probes.enabled=true` | Same |
| Common metric tags | `management.metrics.tags.<key>=<value>` | Same |
| Histograms | `management.metrics.distribution.percentiles-histogram.<meter>=true` | Same |
| Observation annotations | `management.observations.annotations.enabled=true` | Same |
| Sampling | `management.tracing.sampling.probability` | Same |
| OTLP traces endpoint | `management.opentelemetry.tracing.export.otlp.endpoint` | `management.otlp.tracing.endpoint` |
| OTel resource attributes | `management.opentelemetry.resource-attributes.*` | `management.opentelemetry.resource-attributes.*` |
| Disable OTLP metrics push | `management.otlp.metrics.export.enabled=false` | Same |
| Zipkin endpoint | `management.tracing.export.zipkin.endpoint` | `management.zipkin.tracing.endpoint` |
| Propagation formats | `management.tracing.propagation.type=w3c,b3` | Same |
| Baggage | `management.tracing.baggage.remote-fields`, `...correlation.fields` | Same |
| Async context propagation | `spring.task.execution.propagate-context=true` | Same (3.3+) |
| Reactor context propagation | `spring.reactor.context-propagation=auto` | Same |

Property names evolve between minor versions. When a property seems to have no effect, check `/actuator/configprops` and the reference documentation for your exact version.

# Appendix B: Port reference

| Component | Port | Purpose |
| --- | --- | --- |
| Grafana | 3000 | UI |
| Prometheus | 9090 | UI, API, remote-write receiver |
| Alertmanager | 9093 | UI, API |
| Loki | 3100 | Push and query API |
| Tempo | 3200 | Query API (Grafana) |
| Tempo | 4317 / 4318 | OTLP gRPC / HTTP (internal; Alloy forwards here) |
| Alloy | 12345 | UI and debugging |
| Alloy | 4317 / 4318 | OTLP gRPC / HTTP from services |
| Zipkin | 9411 | UI and span ingestion |
| ShopSphere services | 8081 to 8086 | Business APIs and Actuator (or 9080 management port) |

# Sources

Version-specific details in this guide were checked against these pages in November 2026:

- [OpenTelemetry with Spring Boot (Spring blog, Nov 2025)](https://spring.io/blog/2025/11/18/opentelemetry-with-spring-boot/): `spring-boot-starter-opentelemetry` and OTLP export properties
- [Spring Boot 4.1 reference: Tracing](https://docs.spring.io/spring-boot/4.1/reference/actuator/tracing.html): sampling default, Zipkin starter, OTel-Zipkin deprecation
- [Spring Boot 4.2 reference: Observability](https://docs.spring.io/spring-boot/4.2/reference/actuator/observability.html): Observation API, annotations, context propagation
- [Spring Boot 4.1 reference: Logging](https://docs.spring.io/spring-boot/4.1/reference/features/logging.html): console, file and rotation
- [Spring Boot 3.4 configuration changelog](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.4-Configuration-Changelog/Building-On-Spring-Boot): structured logging properties
- [Monitor Docker containers with Grafana Alloy](https://grafana.com/docs/alloy/latest/monitor/monitor-docker-containers/): `discovery.docker`, `loki.source.docker`, cAdvisor components

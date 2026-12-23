# Mastering API Gateway in Spring Boot

*A senior architect's learning guide to Spring Cloud Gateway, using the ShopSphere e-commerce microservices as the running example. Checked against Spring Boot 4.1 and Spring Cloud 2025.1 as of November 2026.*

---

## How to use this guide

This guide continues the ShopSphere system from the microservices and observability guides: six Spring Boot services (User, Product, Inventory, Order, Payment, Notification), Config Server, Eureka, and the Grafana observability stack. Chapter 10 of the microservices guide introduced a minimal gateway with three routes. Here you build it into a production gateway: authenticated, rate-limited, resilient, observable and deployable.

Every section follows the same shape: learning objectives, concepts and internals, ShopSphere code and configuration, common mistakes, exercises and key takeaways. Diagrams are Mermaid and render on GitHub, GitLab, IntelliJ, VS Code and most Markdown viewers.

### The gateway you will build

```mermaid
flowchart LR
    subgraph clients["Clients"]
        W[Web SPA<br/>shop.example.com]
        M[Mobile app]
        A[Admin console]
    end

    subgraph gw["ShopSphere API Gateway (Spring Cloud Gateway)"]
        direction TB
        F1[CORS] --> F2[Correlation ID + logging]
        F2 --> F3[JWT validation<br/>Spring Security]
        F3 --> F4[Authorization rules]
        F4 --> F5[Rate limiting<br/>Redis]
        F5 --> F6[Route match<br/>predicates]
        F6 --> F7[Route filters<br/>rewrite, headers]
        F7 --> F8[Circuit breaker<br/>retry, timeout]
        F8 --> F9[Load balancer<br/>lb:// via Eureka]
    end

    subgraph svc["Internal network"]
        U[user-service]
        P[product-service]
        O[order-service]
        I[inventory-service]
        E[(Eureka)]
        R[(Redis)]
    end

    W --> F1
    M --> F1
    A --> F1
    F9 --> U
    F9 --> P
    F9 --> O
    F9 --> I
    F9 -. instances .- E
    F5 -. counters .- R
```

### Versions used

| Component | Version | Notes |
| --- | --- | --- |
| Java | 21 | |
| Spring Boot | 4.1.x | Boot 3.x differences are called out inline |
| Spring Cloud | 2025.1.x (Oakwood) | Includes Spring Cloud Gateway 5.0 |
| Spring Security | 7.x (managed by Boot 4) | |
| Resilience4j | Managed by Spring Cloud | Via `spring-cloud-starter-circuitbreaker-reactor-resilience4j` |
| Redis | 7.x or 8.x | Rate limiter storage |

### Naming changes you must know

Spring Cloud 2025.0 renamed the gateway artifacts and moved every configuration property. Most tutorials online still show the old names, and **old-prefix properties are not applied by the new starter**: your routes simply do not load and every request returns 404.

| | Old (Spring Cloud 2024 and earlier) | New (Spring Cloud 2025.0 and later) |
| --- | --- | --- |
| Reactive gateway starter | `spring-cloud-starter-gateway` | `spring-cloud-starter-gateway-server-webflux` |
| Servlet gateway starter | `spring-cloud-starter-gateway-mvc` | `spring-cloud-starter-gateway-server-webmvc` |
| Reactive property prefix | `spring.cloud.gateway.*` | `spring.cloud.gateway.server.webflux.*` |
| Servlet property prefix | `spring.cloud.gateway.mvc.*` | `spring.cloud.gateway.server.webmvc.*` |
| `X-Forwarded-*` handling | Trusted by default | **Off by default**; enable with `...trusted-proxies` |

This guide uses the **reactive (WebFlux) gateway**, the more feature-complete of the two. Section 3 compares them.

### Roadmap

| Part | Sections | You will be able to |
| --- | --- | --- |
| I. Foundations | 1 to 4 | Explain why gateways exist, how Spring Cloud Gateway works, and set one up |
| II. Routing | 5 to 8 | Route requests with predicates and transform them with built-in and custom filters |
| III. Discovery and load balancing | 9 to 10 | Route to services by name across many instances |
| IV. Security | 11 to 15 | Authenticate with JWT, authorize by role, propagate identity, configure CORS |
| V. Traffic protection | 16 to 20 | Rate-limit, break circuits, retry, time out, fall back and return clean errors |
| VI. Shaping the API | 21 to 22 | Modify requests and responses, version the API |
| VII. Operations | 23 to 26 | Log, monitor, trace, containerize and deploy the gateway |

---

# Part I: Foundations

## 1. Introduction to API Gateway

**Learning objectives**

- Explain the problems clients face when calling microservices directly.
- Describe what an API gateway does and does not do.
- Compare a gateway with a load balancer, a reverse proxy, a service mesh and a BFF.

### 1.1 Life without a gateway

ShopSphere's web app needs to show a product page, a cart and place orders. Without a gateway, the browser talks to each service directly:

```mermaid
flowchart LR
    B[Browser] -->|https://users.shop...:8081| U[user-service]
    B -->|https://products.shop...:8082| P[product-service]
    B -->|https://orders.shop...:8084| O[order-service]
    B -->|https://inventory.shop...:8083| I[inventory-service]
```

Problems appear immediately:

| Problem | Consequence |
| --- | --- |
| Clients know every service's address | Splitting or merging a service breaks every client; mobile apps cannot be updated instantly |
| Every service implements authentication, CORS, rate limiting, logging | Six slightly different implementations, six places to patch a vulnerability |
| Internal services are exposed to the internet | Larger attack surface; Inventory's admin endpoints are one port scan away |
| Chatty clients | A product page makes several cross-internet round trips |
| No single place to observe traffic | No overall request rate, error rate or latency for the public API |
| CORS everywhere | Each service must agree on allowed origins |

### 1.2 What a gateway is

An **API gateway** is a single entry point that sits between clients and backend services. Every external request goes through it. It routes the request to the right service and applies cross-cutting policies on the way in and out.

```mermaid
flowchart LR
    B[Browser / mobile] -->|https://api.shop.example.com| G[API Gateway]
    G --> U[user-service]
    G --> P[product-service]
    G --> O[order-service]
    G -. not routed .- I[inventory-service]
```

Responsibilities usually handled at the gateway:

| Category | Examples |
| --- | --- |
| Routing | Path, host, header and method based routing; path rewriting |
| Security | TLS termination, JWT validation, coarse authorization, CORS, blocking internal paths |
| Traffic management | Rate limiting, request size limits, load balancing, canary and weighted routing |
| Resilience | Timeouts, retries, circuit breakers, fallbacks |
| Transformation | Adding or removing headers, rewriting paths, light body changes |
| Observability | Access logs, correlation IDs, metrics per route, trace roots |

### 1.3 What a gateway should not do

A gateway that accumulates business logic becomes a new monolith that every team must change and deploy.

- **No business rules.** "Gold customers get free shipping" belongs in a service.
- **No data ownership.** The gateway has no database of orders or products.
- **No heavy aggregation by default.** Combining many service responses into one is a **Backend for Frontend (BFF)** concern, usually a separate service owned by the client team.
- **No fine-grained authorization.** "Can user 42 see order 9182?" needs order data, so Order Service decides. The gateway decides coarse things: is the token valid, is the caller an admin.

### 1.4 Gateway versus its neighbours

| Component | Layer | Main job | Relationship to the gateway |
| --- | --- | --- | --- |
| Load balancer (cloud LB, HAProxy) | L4 / L7 | Spread connections across instances | Usually sits in front of several gateway instances |
| Reverse proxy (Nginx) | L7 | Forward and cache HTTP; TLS | A gateway is a programmable reverse proxy with API-aware features |
| API gateway | L7, north-south | Edge policies for external API traffic | This guide |
| Service mesh (Istio, Linkerd) | L7, east-west | mTLS, retries and telemetry between services | Complements the gateway; handles internal traffic |
| BFF | Application | Client-specific aggregation and shaping | Sits behind the gateway, one per client type |
| API management (Apigee, Kong Enterprise) | Product | Gateway plus developer portal, keys, monetization | A broader commercial product |

**North-south** traffic crosses the system boundary (client to service). **East-west** traffic stays inside (Order Service to Inventory Service). ShopSphere's gateway handles north-south only; services call each other directly through Eureka, as in the microservices guide.

### Common mistakes

- Putting business logic or orchestration in gateway filters.
- Routing internal-only services through the public gateway.
- Treating the gateway as the only security layer, so services trust any request that reaches them.

### Exercises

1. List every endpoint of ShopSphere and classify it as public, authenticated, admin-only or internal-only.
2. For each problem in 1.1, name the gateway feature (and section of this guide) that solves it.

### Key takeaways

- A gateway is the single, policy-enforcing entry point for external traffic.
- It owns cross-cutting edge concerns, not business logic.
- It complements load balancers, meshes and BFFs rather than replacing them.

---

## 2. API Gateway Architecture

**Learning objectives**

- Describe the request lifecycle through a gateway.
- Compare single gateway, BFF and per-domain gateway topologies.
- Plan for high availability and the gateway as a potential bottleneck.

### 2.1 The request lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant G as Gateway
    participant S as Security
    participant RL as Rate limiter (Redis)
    participant LB as LoadBalancer (Eureka cache)
    participant O as order-service
    C->>G: POST /api/v1/orders + Bearer JWT
    G->>G: CORS check, correlation ID
    G->>S: validate JWT signature, expiry, roles
    S-->>G: authenticated principal
    G->>RL: take 1 token for user:42
    RL-->>G: allowed (remaining 19)
    G->>G: match route "orders" by predicates
    G->>G: pre filters: rewrite path, add headers
    G->>LB: choose instance of order-service
    LB-->>G: 10.0.3.17:8084
    G->>O: POST /api/v1/orders (timeout, circuit breaker)
    O-->>G: 201 Created
    G->>G: post filters: response headers, metrics
    G-->>C: 201 Created + X-Correlation-Id
```

Each step is a place where the request can be rejected early and cheaply: invalid CORS at step 2, bad token at 3, over limit at 5, no route at 7. Rejecting at the edge protects every service behind it.

### 2.2 Topologies

| Topology | Shape | Pros | Cons | Fits |
| --- | --- | --- | --- | --- |
| Single gateway | One gateway for all clients and services | Simple, one place for policy | Becomes a shared bottleneck for teams and config | Small and medium systems; ShopSphere |
| BFF | One gateway or BFF per client type (web, mobile, partner) | Each client gets a tailored API; teams own their BFF | More components; duplicated policy unless shared | Clients with very different needs |
| Per-domain gateways | One gateway per business domain, often behind an edge gateway | Domain teams own routing | More hops and moving parts | Large organizations |

```mermaid
flowchart TB
    subgraph single["Single gateway"]
        c1[Web] --> g1[Gateway]
        c2[Mobile] --> g1
        g1 --> s1[Services]
    end
    subgraph bff["Backend for Frontend"]
        c3[Web] --> b1[Web BFF]
        c4[Mobile] --> b2[Mobile BFF]
        b1 --> s2[Services]
        b2 --> s2
    end
```

Start with a single gateway. Introduce BFFs when one client's needs keep forcing changes that hurt another.

### 2.3 High availability and capacity

The gateway sits on the path of every request. If it is down, the whole shop is down.

- **Run at least two instances**, behind a cloud load balancer or Kubernetes Service.
- **Keep it stateless.** Session state, rate-limit counters and caches live in shared stores (Redis), so any instance can serve any request.
- **Use non-blocking I/O.** Spring Cloud Gateway on Netty serves thousands of concurrent connections with a few threads. A blocking call inside a filter destroys that advantage (section 8).
- **Fail fast downstream.** Timeouts and circuit breakers (sections 17 to 18) keep a slow service from tying up gateway resources.
- **Watch its own saturation.** CPU, event-loop latency, connection pool usage, and the latency it adds (section 24).

### 2.4 Where policies belong

| Policy | Gateway | Service |
| --- | --- | --- |
| TLS termination | Yes | mTLS internally, if required |
| Token signature and expiry | Yes | Yes again for zero-trust (section 14) |
| Coarse role checks (`/admin/**` needs ADMIN) | Yes | Optional |
| Ownership checks (user owns this order) | No | Yes |
| Rate limiting per client | Yes | Optional per-operation limits |
| Input validation of business fields | No | Yes |
| Timeouts and circuit breakers | Yes, per route | Yes, per dependency |

### Common mistakes

- A single gateway instance in production.
- Storing rate-limit counters in gateway memory, so limits multiply with instance count and reset on restart.
- Blocking calls in reactive filters.

### Exercises

1. Draw the request lifecycle for `GET /api/v1/products/KB-100` (public, no token) and mark which steps are skipped.
2. Decide whether ShopSphere's admin console should share the public gateway or have its own, and justify it.

### Key takeaways

- A request passes CORS, identity, rate limits, routing, filters, resilience and load balancing, in that order.
- Start with one gateway; split by client or domain when real friction appears.
- Run it stateless, redundant and non-blocking.

---

## 3. Introduction to Spring Cloud Gateway

**Learning objectives**

- Describe Spring Cloud Gateway's core concepts: route, predicate, filter.
- Explain its internal request handling on Netty and WebFlux.
- Choose between the WebFlux and WebMVC gateway, and between Spring Cloud Gateway and other gateways.

### 3.1 Core concepts

| Concept | Definition | ShopSphere example |
| --- | --- | --- |
| **Route** | An ID, a destination URI, a list of predicates and a list of filters | `orders`: `/api/v1/orders/**` → `lb://order-service` |
| **Predicate** | A condition on the request; all must match for the route to apply | `Path=/api/v1/orders/**`, `Method=GET,POST` |
| **Filter** | Code that modifies the request before forwarding or the response after | `AddRequestHeader`, `CircuitBreaker`, `RequestRateLimiter` |
| **Global filter** | A filter applied to every route | Correlation ID, logging, load balancing |

### 3.2 How it works inside

Spring Cloud Gateway (WebFlux flavor) is a Spring Boot application running on **Reactor Netty**. It does not use Tomcat or the servlet API.

```mermaid
flowchart TB
    N[Reactor Netty server] --> WF[WebFlux DispatcherHandler<br/>+ WebFilters: Security, CORS]
    WF --> RPHM[RoutePredicateHandlerMapping<br/>finds the first route whose predicates match]
    RPHM --> FWH[FilteringWebHandler<br/>builds the filter chain]
    FWH --> CH["Ordered chain:<br/>global filters + route filters"]
    CH --> NRF[NettyRoutingFilter<br/>sends the request with Reactor Netty HttpClient]
    NRF --> DS[Downstream service]
    DS --> NWRF[NettyWriteResponseFilter<br/>writes the response back]
    NWRF --> CH2[Post-processing in reverse order]
```

1. Reactor Netty accepts the connection on an event-loop thread.
2. WebFlux's `WebFilter`s run first. Spring Security and CORS are `WebFilter`s, so they run before any routing.
3. `RoutePredicateHandlerMapping` evaluates routes in order and picks the first whose predicates all match. No match means 404.
4. `FilteringWebHandler` combines the matched route's filters with all global filters and sorts them by order.
5. Filters run in order. Code before `chain.filter(exchange)` is the **pre** phase; code that runs when the returned `Mono` completes is the **post** phase.
6. `ReactiveLoadBalancerClientFilter` resolves `lb://` URIs to a real instance. `NettyRoutingFilter` sends the request without blocking. `NettyWriteResponseFilter` streams the response back.

Because nothing blocks, a handful of event-loop threads (one per CPU core by default) handle thousands of in-flight requests. The flip side: **any blocking call on those threads stalls every request on that thread.**

### 3.3 WebFlux gateway versus WebMVC gateway

Spring Cloud Gateway comes in two flavors with the same concepts.

| | Server WebFlux | Server WebMVC |
| --- | --- | --- |
| Starter | `spring-cloud-starter-gateway-server-webflux` | `spring-cloud-starter-gateway-server-webmvc` |
| Runtime | Reactor Netty, non-blocking | Servlet container (Tomcat), blocking, works well with virtual threads |
| Programming model | `Mono`/`Flux`, `GlobalFilter`, `GatewayFilterFactory` | Servlet functions, `HandlerFilterFunction` |
| Feature maturity | Longest history; widest filter set | Newer; catching up |
| Redis rate limiter | Built in | Bucket4j-based filter |
| Spring Security | WebFlux security (`SecurityWebFilterChain`) | Servlet security (`SecurityFilterChain`) |
| Choose when | You want the full feature set and maximum concurrency | Your team prefers imperative code and servlet tooling |

This guide uses **WebFlux**. The concepts transfer directly; the API differs.

### 3.4 Spring Cloud Gateway versus other gateways

| Gateway | Strengths | Consider it when |
| --- | --- | --- |
| Spring Cloud Gateway | Java and Spring native; Eureka, Config, Security, Resilience4j, Micrometer integration; custom filters in Java | Your services and team are Spring-based |
| Kong, Apache APISIX | Nginx/OpenResty performance; plugin ecosystems; admin APIs | Polyglot organization, ops-team-owned gateway |
| Envoy-based (Envoy Gateway, Istio ingress) | Very high performance, Kubernetes-native config | Kubernetes-first platforms, service mesh users |
| Cloud managed (AWS API Gateway, Azure APIM, Google Apigee) | No servers to run; usage plans, developer portals | Serverless backends, external partner APIs |
| Nginx | Simple, fast reverse proxy | Static routing without API-aware policies |

### Common mistakes

- Adding `spring-boot-starter-webmvc` to a WebFlux gateway. With both on the classpath, Boot starts a servlet application and the reactive gateway does not run as intended.
- Following a pre-2025 tutorial and using old property prefixes.
- Assuming a gateway on WebFlux is fast regardless of what filters do.

### Exercises

1. Explain in your own words what happens between Netty receiving a request and `NettyRoutingFilter` sending it.
2. Choose a gateway technology for a company with Spring, Node and Go services on Kubernetes, and justify it.

### Key takeaways

- Routes combine predicates (when) and filters (what to do); global filters apply everywhere.
- The WebFlux gateway is non-blocking end to end; blocking inside it is the cardinal sin.
- Use the new starter names and the `spring.cloud.gateway.server.webflux` prefix.

---

## 4. Gateway Setup and Configuration

**Learning objectives**

- Create the gateway project with the right dependencies.
- Configure routes in YAML and with the Java DSL.
- Externalize gateway configuration in Config Server and refresh routes at runtime.
- Inspect routes with the Actuator gateway endpoint.

### 4.1 Project setup

```xml
<!-- infrastructure/api-gateway/pom.xml (parent: the ShopSphere parent POM with the Spring Cloud BOM) -->
<artifactId>api-gateway</artifactId>

<dependencies>
  <dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-gateway-server-webflux</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-config</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
  </dependency>
  <!-- Added in later sections: security, redis reactive, circuit breaker, prometheus, opentelemetry -->

  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
  </dependency>
</dependencies>
```

Do **not** add `spring-boot-starter-webmvc` (or `spring-boot-starter-web` on Boot 3).

```java
package com.shopsphere.gateway;

@SpringBootApplication
public class ApiGatewayApplication {
    public static void main(String[] args) {
        SpringApplication.run(ApiGatewayApplication.class, args);
    }
}
```

No `@EnableXxx` annotation is needed; the starter auto-configures the gateway.

### 4.2 Local bootstrap configuration

```yaml
# infrastructure/api-gateway/src/main/resources/application.yml
spring:
  application:
    name: api-gateway
  config:
    import: "configserver:${CONFIG_SERVER_URL:http://localhost:8888}"
server:
  port: 8080
```

Everything else lives in Config Server, so routes can change without rebuilding the gateway image.

### 4.3 Routes in YAML

```yaml
# config-repo/api-gateway.yml
spring:
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: products
              uri: http://localhost:8082           # replaced by lb://product-service in section 9
              predicates:
                - Path=/api/v1/products/**
            - id: orders
              uri: http://localhost:8084
              predicates:
                - Path=/api/v1/orders/**
                - Method=GET,POST
              filters:
                - AddRequestHeader=X-Gateway, shopsphere

management:
  endpoints:
    web:
      exposure:
        include: health,info,gateway,prometheus,metrics
```

Shortcut syntax (`Path=/api/v1/orders/**`) is compact. The fully expanded syntax names each argument and is clearer for complex filters:

```yaml
            - id: orders
              uri: http://localhost:8084
              predicates:
                - name: Path
                  args:
                    patterns: /api/v1/orders/**
              filters:
                - name: AddRequestHeader
                  args:
                    name: X-Gateway
                    value: shopsphere
```

### 4.4 Routes in Java

The Java DSL gives type safety, IDE completion and access to filters that need code, such as body modification.

```java
package com.shopsphere.gateway.config;

@Configuration
public class RoutesConfig {

    @Bean
    RouteLocator shopRoutes(RouteLocatorBuilder routes) {
        return routes.routes()
                .route("products", r -> r
                        .path("/api/v1/products/**")
                        .uri("http://localhost:8082"))
                .route("orders", r -> r
                        .path("/api/v1/orders/**")
                        .and().method(HttpMethod.GET, HttpMethod.POST)
                        .filters(f -> f.addRequestHeader("X-Gateway", "shopsphere"))
                        .uri("http://localhost:8084"))
                .build();
    }
}
```

| | YAML / properties | Java DSL |
| --- | --- | --- |
| Change without rebuild | Yes, via Config Server and refresh | No |
| Type safety | No; typos found at startup or runtime | Yes |
| Custom logic in predicates or filters | Through registered factories | Inline lambdas |
| Readability for operators | High | Needs Java |
| Use for | Most routes | Routes needing code (body rewriting, complex conditions) |

You can combine them: YAML routes and `RouteLocator` beans are merged.

### 4.5 Inspecting and refreshing routes

The Actuator `gateway` endpoint shows the live configuration:

```bash
curl -s localhost:8080/actuator/gateway/routes | jq            # all routes with predicates and filters
curl -s localhost:8080/actuator/gateway/routes/orders | jq     # one route
curl -s localhost:8080/actuator/gateway/globalfilters | jq     # global filters and their order
curl -s localhost:8080/actuator/gateway/routefilters | jq      # available filter factories
curl -s -X POST localhost:8080/actuator/gateway/refresh        # reload route definitions
```

When a route change is committed to the config repository, `POST /actuator/refresh` re-reads configuration and the gateway rebuilds its routes from the new properties. The gateway endpoint can also create and delete routes at runtime; keep that disabled or strictly protected in production, because routes should come from version-controlled configuration.

Protect these endpoints: put Actuator on a management port that the public load balancer does not expose (section 26).

### 4.6 Global HTTP client settings

The gateway's outgoing calls use a shared Reactor Netty `HttpClient`, configured once:

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          httpclient:
            connect-timeout: 2000            # ms
            response-timeout: 5s             # whole-response timeout per request
            pool:
              type: ELASTIC
              max-idle-time: 30s             # close idle connections before the server or a proxy does
              max-life-time: 5m
```

Section 18 covers per-route timeouts.

### Common mistakes

- Properties under `spring.cloud.gateway.routes` with the new starter: routes are silently ignored.
- Two routes whose predicates overlap, with the more general one first: it wins.
- No `max-idle-time`: stale pooled connections closed by a downstream load balancer cause sporadic "connection reset" errors.
- Exposing the gateway Actuator endpoint publicly.

### Exercises

1. Create the gateway project, define the `products` and `orders` routes in Config Server, and call both through port 8080.
2. Define the same routes with the Java DSL instead, then delete them. Compare the two styles.
3. Change a route's path in the config repository, refresh, and confirm the change with `/actuator/gateway/routes`.
4. Deliberately use the old `spring.cloud.gateway.routes` prefix and observe the 404s.

### Key takeaways

- The gateway is a Spring Boot app with `spring-cloud-starter-gateway-server-webflux`, and no servlet starter.
- Define routes in YAML (externalized, refreshable) or Java (type-safe, programmable).
- Inspect live routes with `/actuator/gateway/routes`, and configure the shared HTTP client's timeouts and pool.

---

# Part II: Routing

## 5. Routing and Route Configuration

**Learning objectives**

- Design the full ShopSphere route table.
- Control route ordering and avoid shadowed routes.
- Use path rewriting, default filters, route metadata and special URI schemes.

### 5.1 Anatomy of a route

```yaml
- id: orders                         # unique; appears in logs, metrics and actuator
  uri: lb://order-service            # where to send it: http(s)://, lb://, ws(s)://, lb:ws://, forward:
  order: 0                           # lower runs first; default 0, ties keep declaration order
  predicates:                        # ALL must match
    - Path=/api/v1/orders/**
  filters:                           # applied in order, after default filters
    - RemoveRequestHeader=Cookie
  metadata:                          # free-form; also used for per-route timeouts
    response-timeout: 8000
    owner: checkout-team
```

### 5.2 The ShopSphere route table

| Route ID | Public path | Destination | Who may call | Notes |
| --- | --- | --- | --- | --- |
| `auth` | `/api/v1/auth/**` | `lb://user-service` | Anyone | Login, refresh; strict rate limit |
| `users` | `/api/v1/users/**` | `lb://user-service` | Authenticated | |
| `products` | `/api/v1/products/**` (GET) | `lb://product-service` | Anyone | Cache-friendly, generous rate limit |
| `products-admin` | `/api/v1/products/**` (POST, PUT, DELETE) | `lb://product-service` | `ADMIN` | Same path, different method |
| `orders` | `/api/v1/orders/**` | `lb://order-service` | Authenticated | Circuit breaker, longer timeout |
| `inventory-admin` | `/api/v1/admin/inventory/**` | `lb://inventory-service` → `/api/v1/inventory/**` | `ADMIN` | Path rewritten |
| *(none)* | Payment, Notification | | Nobody externally | Internal only; no route at all |

Payment and Notification have no route. A request for `/api/v1/payments` gets a 404 from the gateway. The safest way to protect an internal API is to never route to it.

### 5.3 Route ordering

The first route whose predicates all match wins. Routes are sorted by `order`, then by declaration order.

```yaml
routes:
  - id: products-admin              # must come first: more specific (method restriction)
    uri: lb://product-service
    order: -1
    predicates:
      - Path=/api/v1/products/**
      - Method=POST,PUT,PATCH,DELETE
  - id: products
    uri: lb://product-service
    predicates:
      - Path=/api/v1/products/**
      - Method=GET,HEAD
```

If `products` matched every method and came first, `products-admin` would never be reached, and admin-only security attached to it would never apply. Make predicates mutually exclusive where you can, and order specific routes before general ones regardless.

### 5.4 Path rewriting

Public URLs and internal URLs do not have to match.

| Filter | Input path | Config | Forwarded path |
| --- | --- | --- | --- |
| `StripPrefix` | `/shop/api/v1/orders/9` | `StripPrefix=1` | `/api/v1/orders/9` |
| `PrefixPath` | `/orders/9` | `PrefixPath=/api/v1` | `/api/v1/orders/9` |
| `RewritePath` | `/api/v1/admin/inventory/KB-100` | `RewritePath=/api/v1/admin/inventory/(?<rest>.*), /api/v1/inventory/${rest}` | `/api/v1/inventory/KB-100` |
| `SetPath` | `/api/v1/users/me` | predicate `Path=/api/v1/users/{segment}`, filter `SetPath=/api/v1/profiles/{segment}` | `/api/v1/profiles/me` |

In YAML, `${rest}` must be written as `$\{rest}` when your YAML processor would otherwise try to resolve it as a Spring property placeholder:

```yaml
filters:
  - RewritePath=/api/v1/admin/inventory/(?<rest>.*), /api/v1/inventory/$\{rest}
```

### 5.5 Default filters

Filters every route needs go under `default-filters`, instead of repeating them:

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          default-filters:
            - DedupeResponseHeader=Access-Control-Allow-Origin Access-Control-Allow-Credentials, RETAIN_FIRST
            - RemoveRequestHeader=X-User-Id                    # never trust a client-supplied identity header
            - RemoveRequestHeader=X-User-Roles
            - SecureHeaders
          routes:
            - ...
```

### 5.6 Special URI schemes

| Scheme | Use |
| --- | --- |
| `http://`, `https://` | A fixed address |
| `lb://service-name` | Resolve through Spring Cloud LoadBalancer (section 10) |
| `ws://`, `wss://`, `lb:ws://service-name` | WebSocket proxying, for example live order-status updates |
| `forward:/path` | Forward to a handler inside the gateway itself, such as a fallback controller (section 19) |
| `no://op` | A route that never forwards; filters must produce the response |

### Common mistakes

- Overlapping routes where a general route shadows a specific one.
- Routing internal services "for convenience".
- Forgetting that `RewritePath` uses Java regex: unescaped special characters change the meaning.
- Duplicate route IDs, which overwrite each other.

### Exercises

1. Implement the full route table in Config Server with `http://localhost` URIs for now.
2. Swap the order of `products` and `products-admin`, make `products` match all methods, and observe the admin route being shadowed.
3. Implement the `inventory-admin` rewrite and verify the forwarded path in Inventory's access log.

### Key takeaways

- A route is ID, URI, order, predicates, filters and metadata. First match wins.
- Specific routes before general ones; internal APIs get no route.
- Use `RewritePath`, `StripPrefix`, `PrefixPath` and `SetPath` to decouple public URLs from internal ones.

---

## 6. Route Predicates

**Learning objectives**

- Use every built-in predicate and combine them.
- Implement weighted routing for canary releases.
- Write a custom predicate factory.

### 6.1 Built-in predicates

| Predicate | Matches when | Example |
| --- | --- | --- |
| `Path` | The path matches one of the patterns | `Path=/api/v1/orders/**,/api/v1/carts/**` |
| `Method` | The HTTP method is in the list | `Method=GET,HEAD` |
| `Host` | The `Host` header matches a pattern | `Host=api.shop.example.com,**.shop.example.com` |
| `Header` | A header exists and matches a regex | `Header=X-API-Version, 2` |
| `Query` | A query parameter exists (and optionally matches) | `Query=preview, true` |
| `Cookie` | A cookie exists and matches a regex | `Cookie=beta, enabled` |
| `After` / `Before` / `Between` | Request time relative to instants | `After=2026-11-27T00:00:00+01:00[Europe/Berlin]` |
| `RemoteAddr` | Client IP in a CIDR range | `RemoteAddr=10.0.0.0/8` |
| `XForwardedRemoteAddr` | Original client IP from `X-Forwarded-For` in a range | `XForwardedRemoteAddr=203.0.113.0/24` |
| `Weight` | The request falls in this route's share of a weight group | `Weight=order-canary, 10` |

Path patterns:

| Pattern | Matches |
| --- | --- |
| `/api/v1/orders` | Exactly that path |
| `/api/v1/orders/*` | One more segment: `/api/v1/orders/9` |
| `/api/v1/orders/**` | Any depth below, and `/api/v1/orders` itself |
| `/api/v1/users/{id}` | One segment, captured as `id` for `SetPath` and filters |

All predicates of a route are combined with AND. For OR, use multiple patterns in one predicate (`Path=/a/**,/b/**`) or separate routes. In the Java DSL you can use `.and()`, `.or()` and `.negate()`.

### 6.2 Real-world uses in ShopSphere

**Black Friday landing.** Route the deals endpoint to a pre-scaled deployment only during the sale:

```yaml
- id: deals-black-friday
  uri: lb://product-service-deals
  order: -10
  predicates:
    - Path=/api/v1/products/deals/**
    - Between=2026-11-27T00:00:00+01:00[Europe/Berlin], 2026-11-30T23:59:59+01:00[Europe/Berlin]
```

**Internal admin access by network.**

```yaml
- id: inventory-admin
  uri: lb://inventory-service
  predicates:
    - Path=/api/v1/admin/inventory/**
    - XForwardedRemoteAddr=10.20.0.0/16      # office VPN range
```

`RemoteAddr` sees the immediate peer, which behind a load balancer is the load balancer. `XForwardedRemoteAddr` reads `X-Forwarded-For`; since Spring Cloud 2025.0 forwarded headers are only trusted from proxies listed in `trusted-proxies` (section 26). Combine network checks with authentication, never instead of it.

### 6.3 Weighted routing for canary releases

Send 10% of order traffic to a new version and 90% to the stable one:

```yaml
- id: orders-stable
  uri: lb://order-service
  predicates:
    - Path=/api/v1/orders/**
    - Weight=orders, 90
- id: orders-canary
  uri: lb://order-service-v2
  predicates:
    - Path=/api/v1/orders/**
    - Weight=orders, 10
```

```mermaid
flowchart LR
    G[Gateway] -->|90%| S[order-service<br/>stable]
    G -->|10%| C[order-service-v2<br/>canary]
    C -. compare error rate, p95 .-> D{Healthy?}
    D -->|yes| UP[Raise to 25%, 50%, 100%]
    D -->|no| DOWN[Set canary weight to 0]
```

The split is random per request, so one user can bounce between versions. If versions are incompatible for a session, route canaries by a header or cookie set for a cohort of users instead.

### 6.4 A custom predicate factory

ShopSphere's mobile app sends `X-Client-Platform: ios|android`. Route old app versions to a compatibility service:

```java
package com.shopsphere.gateway.predicate;

@Component
public class MinAppVersionRoutePredicateFactory
        extends AbstractRoutePredicateFactory<MinAppVersionRoutePredicateFactory.Config> {   // 1

    public MinAppVersionRoutePredicateFactory() {
        super(Config.class);
    }

    @Override
    public List<String> shortcutFieldOrder() {
        return List.of("below");                                                            // 2
    }

    @Override
    public Predicate<ServerWebExchange> apply(Config config) {
        return exchange -> {
            String version = exchange.getRequest().getHeaders().getFirst("X-App-Version");
            return version != null && compare(version, config.getBelow()) < 0;              // 3
        };
    }

    private static int compare(String a, String b) {
        int[] x = Arrays.stream(a.split("\\.")).mapToInt(Integer::parseInt).toArray();
        int[] y = Arrays.stream(b.split("\\.")).mapToInt(Integer::parseInt).toArray();
        for (int i = 0; i < Math.max(x.length, y.length); i++) {
            int xi = i < x.length ? x[i] : 0, yi = i < y.length ? y[i] : 0;
            if (xi != yi) return Integer.compare(xi, yi);
        }
        return 0;
    }

    @Validated
    public static class Config {
        @NotBlank private String below;
        public String getBelow() { return below; }
        public void setBelow(String below) { this.below = below; }
    }
}
```

1. The class name minus `RoutePredicateFactory` is the predicate's name in YAML: `MinAppVersion`.
2. Enables the shortcut form `MinAppVersion=4.0.0`.
3. Predicates must be fast and non-blocking: header checks, not database lookups.

```yaml
- id: orders-legacy-app
  uri: lb://order-compat-service
  order: -5
  predicates:
    - Path=/api/v1/orders/**
    - MinAppVersion=4.0.0
```

A malformed version header would throw `NumberFormatException` here; in real code, catch it and return `false`.

### Common mistakes

- Using `RemoteAddr` behind a load balancer and matching the load balancer's IP.
- Weighted routing for stateful flows where a user must stay on one version.
- Heavy logic or I/O inside predicates, which run for every request against every candidate route.
- Time predicates without a zone, interpreted differently than intended.

### Exercises

1. Add a `Host` predicate so only `api.shop.example.com` is routed, and test it with `curl -H 'Host: ...'`.
2. Configure a 90/10 canary for Order Service and send 1 000 requests; count how many reach each version.
3. Implement `MinAppVersion` with safe parsing and unit-test it with `MockServerWebExchange`.

### Key takeaways

- Predicates decide whether a route applies; all predicates of a route must match.
- `Weight` predicates give you canary releases without extra infrastructure.
- Custom predicates are small factories named `XxxRoutePredicateFactory`; keep them fast.

---

## 7. Gateway Filters (Pre and Post Filters)

**Learning objectives**

- Explain the pre and post phases and how filter order determines execution.
- Use the most important built-in filters.
- Read a filter chain and predict the result.

### 7.1 Pre and post phases

A filter receives the exchange and the rest of the chain. Code before calling the chain is the **pre** phase. Code chained after the returned `Mono` is the **post** phase. Pre phases run in ascending order; post phases unwind in the reverse order.

```mermaid
sequenceDiagram
    participant N as Netty
    participant A as Filter A (order -100)
    participant B as Filter B (order 0)
    participant R as NettyRoutingFilter
    participant S as Service
    N->>A: pre A
    A->>B: pre B
    B->>R: route
    R->>S: HTTP request
    S-->>R: HTTP response
    R-->>B: post B
    B-->>A: post A
    A-->>N: response to client
```

```java
GatewayFilter timing = (exchange, chain) -> {
    long start = System.nanoTime();                           // PRE
    return chain.filter(exchange)
            .then(Mono.fromRunnable(() -> {                   // POST
                long ms = (System.nanoTime() - start) / 1_000_000;
                exchange.getResponse().getHeaders().add("X-Response-Time-Ms", String.valueOf(ms));
            }));
};
```

That post code has a trap: by the time `then` runs, the response may already be **committed** (headers sent to the client), and adding headers fails. To change response headers reliably, register before the response commits:

```java
GatewayFilter timing = (exchange, chain) -> {
    long start = System.nanoTime();
    exchange.getResponse().beforeCommit(() -> {
        long ms = (System.nanoTime() - start) / 1_000_000;
        exchange.getResponse().getHeaders().add("X-Response-Time-Ms", String.valueOf(ms));
        return Mono.empty();
    });
    return chain.filter(exchange);
};
```

### 7.2 Built-in filters you will use

| Filter | What it does | Example |
| --- | --- | --- |
| `AddRequestHeader` / `AddResponseHeader` | Add a header | `AddRequestHeader=X-Gateway, shopsphere` |
| `SetRequestHeader` / `SetResponseHeader` | Replace a header | `SetResponseHeader=Cache-Control, no-store` |
| `RemoveRequestHeader` / `RemoveResponseHeader` | Remove a header | `RemoveResponseHeader=X-Powered-By` |
| `MapRequestHeader` | Copy one header's value into another | `MapRequestHeader=X-Request-Id, X-Correlation-Id` |
| `AddRequestParameter` | Add a query parameter | `AddRequestParameter=channel, web` |
| `StripPrefix`, `PrefixPath`, `RewritePath`, `SetPath` | Path changes | Section 5.4 |
| `RewriteResponseHeader` | Regex replace inside a response header | Rewrite internal hostnames in `Location` |
| `RewriteLocationResponseHeader` | Fix `Location` headers on redirects | |
| `DedupeResponseHeader` | Remove duplicate header values | CORS headers set by gateway and service |
| `SecureHeaders` | Add security headers (HSTS, `X-Content-Type-Options`, frame options...) | |
| `RequestSize` | Reject bodies over a limit with 413 | `RequestSize=2MB` |
| `RequestHeaderSize` | Reject oversized headers with 431 | |
| `SetStatus` | Force a response status | |
| `RedirectTo` | Return a redirect | `RedirectTo=301, https://shop.example.com` |
| `RequestRateLimiter` | Rate limiting | Section 16 |
| `CircuitBreaker` | Circuit breaker with fallback | Section 17 |
| `Retry` | Retry failed requests | Section 18 |
| `ModifyRequestBody` / `ModifyResponseBody` | Transform bodies (Java DSL) | Section 21 |
| `CacheRequestBody` | Cache the body so it can be read more than once | |
| `LocalResponseCache` | Cache responses in gateway memory | Product catalog GETs |
| `TokenRelay` | Forward the OAuth2 access token of a logged-in user | Section 14 |
| `PreserveHostHeader` | Send the original `Host` downstream | |
| `FallbackHeaders` | Add exception details to a forwarded fallback request | Section 19 |

### 7.3 Reading a filter chain

```yaml
default-filters:
  - RemoveRequestHeader=X-User-Id
  - SecureHeaders
routes:
  - id: inventory-admin
    uri: lb://inventory-service
    predicates:
      - Path=/api/v1/admin/inventory/**
    filters:
      - RewritePath=/api/v1/admin/inventory/(?<rest>.*), /api/v1/inventory/$\{rest}
      - AddRequestHeader=X-Admin-Request, true
      - RequestSize=1MB
```

For `PUT /api/v1/admin/inventory/KB-100` with an `X-User-Id: 1` header (an attempted spoof):

1. `X-User-Id` is removed (default filter).
2. Path becomes `/api/v1/inventory/KB-100`.
3. `X-Admin-Request: true` is added.
4. A body over 1 MB is rejected with 413 before anything is forwarded.
5. Global filters resolve `lb://inventory-service` to an instance and send the request.
6. On the way back, `SecureHeaders` adds security headers to the response.

Default filters and route filters are merged and sorted by order; filters without an explicit order keep their configured sequence, with default filters first.

### Common mistakes

- Adding response headers after the response is committed.
- Forgetting `RemoveRequestHeader` for identity headers that downstream services trust.
- `ModifyResponseBody` on large or streaming responses: it buffers the whole body in memory.

### Exercises

1. Add `SecureHeaders` and `RemoveResponseHeader=X-Powered-By` as default filters and inspect the response headers with `curl -I`.
2. Add `RequestSize=1KB` to the orders route and send a large body. Note the status code.
3. Write the timing filter both ways (post with `then`, and `beforeCommit`) and observe when the header is missing.

### Key takeaways

- Pre logic runs before `chain.filter`, post logic after it, in reverse order.
- Use `beforeCommit` to change response headers safely.
- The built-in filter set covers most needs; know it before writing custom code.

---

## 8. Custom Filters and Global Filters

**Learning objectives**

- Write a configurable route filter with `AbstractGatewayFilterFactory`.
- Write a `GlobalFilter` and place it correctly among the built-in global filters.
- Read and mutate requests safely, use exchange attributes, and avoid blocking.
- Test filters with `WebTestClient`.

### 8.1 Two kinds of custom filter

| | `GatewayFilterFactory` | `GlobalFilter` |
| --- | --- | --- |
| Applies to | Routes that list it (or `default-filters`) | Every routed request |
| Configurable per route | Yes, through a `Config` class | No (global configuration only) |
| Name in YAML | Class name minus `GatewayFilterFactory` | Not referenced |
| Use for | Optional behavior: require an API key on partner routes | Universal behavior: correlation IDs, logging, metrics |

### 8.2 A custom route filter: API keys for partner routes

ShopSphere exposes a product feed to partners, authenticated with an API key header instead of a user JWT.

```java
package com.shopsphere.gateway.filter;

@Component
public class ApiKeyGatewayFilterFactory
        extends AbstractGatewayFilterFactory<ApiKeyGatewayFilterFactory.Config> {

    private final PartnerKeyStore keys;                                          // 1

    public ApiKeyGatewayFilterFactory(PartnerKeyStore keys) {
        super(Config.class);
        this.keys = keys;
    }

    @Override
    public List<String> shortcutFieldOrder() {
        return List.of("header");
    }

    @Override
    public GatewayFilter apply(Config config) {
        return (exchange, chain) -> {
            String key = exchange.getRequest().getHeaders().getFirst(config.getHeader());
            return keys.findPartner(key)                                         // 2: Mono<Partner>
                    .flatMap(partner -> {
                        ServerHttpRequest mutated = exchange.getRequest().mutate()  // 3
                                .headers(h -> {
                                    h.remove(config.getHeader());                // do not leak the key downstream
                                    h.set("X-Partner-Id", partner.id());
                                })
                                .build();
                        return chain.filter(exchange.mutate().request(mutated).build());
                    })
                    .switchIfEmpty(Mono.defer(() -> reject(exchange)));         // 4
        };
    }

    private Mono<Void> reject(ServerWebExchange exchange) {
        exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
        return exchange.getResponse().setComplete();
    }

    public static class Config {
        private String header = "X-API-Key";
        public String getHeader() { return header; }
        public void setHeader(String header) { this.header = header; }
    }
}
```

1. `PartnerKeyStore` returns a `Mono`: it might check a Redis cache or an in-memory map loaded at startup. It must not block.
2. A missing or unknown key yields an empty `Mono`.
3. Requests are immutable; `mutate()` builds a modified copy. Remove the key so downstream services never see secrets they do not need.
4. `Mono.defer` delays building the rejection until it is actually needed.

```yaml
- id: partner-feed
  uri: lb://product-service
  predicates:
    - Path=/partner/v1/feed/**
  filters:
    - ApiKey=X-Partner-Key
    - RewritePath=/partner/v1/feed/(?<rest>.*), /api/v1/products/feed/$\{rest}
```

Store hashes of API keys, not the keys, and compare in constant time (`MessageDigest.isEqual`).

### 8.3 A global filter: request timing and route tagging

```java
package com.shopsphere.gateway.filter;

@Component
public class RequestTimingGlobalFilter implements GlobalFilter, Ordered {

    private static final Logger log = LoggerFactory.getLogger(RequestTimingGlobalFilter.class);

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        long start = System.nanoTime();
        return chain.filter(exchange)
                .doFinally(signal -> {                                                    // runs on success, error and cancel
                    Route route = exchange.getAttribute(ServerWebExchangeUtils.GATEWAY_ROUTE_ATTR);
                    URI target = exchange.getAttribute(ServerWebExchangeUtils.GATEWAY_REQUEST_URL_ATTR);
                    HttpStatusCode status = exchange.getResponse().getStatusCode();
                    log.atInfo()
                       .setMessage("gateway request")
                       .addKeyValue("route", route != null ? route.getId() : "none")
                       .addKeyValue("method", exchange.getRequest().getMethod().name())
                       .addKeyValue("path", exchange.getRequest().getPath().value())
                       .addKeyValue("target", target != null ? target.toString() : "")
                       .addKeyValue("status", status != null ? status.value() : 0)
                       .addKeyValue("durationMs", (System.nanoTime() - start) / 1_000_000)
                       .addKeyValue("signal", signal.toString())
                       .log();
                });
    }

    @Override
    public int getOrder() {
        return Ordered.HIGHEST_PRECEDENCE + 10;          // pre phase first, post phase last
    }
}
```

`doFinally` fires even when the client disconnects (`CANCEL`) or a downstream error occurs, so no request goes unlogged.

### 8.4 Filter order and the built-in global filters

Your global filter's `getOrder()` decides where it runs relative to the gateway's own:

| Built-in global filter | Approximate order | Role |
| --- | --- | --- |
| `RemoveCachedBodyFilter` | `HIGHEST_PRECEDENCE` | Cleans up cached bodies |
| `AdaptCachedBodyGlobalFilter` | `HIGHEST_PRECEDENCE + 1000` | Supports cached request bodies |
| `NettyWriteResponseFilter` | -1 | Writes the response (its post phase) |
| `ForwardPathFilter` | 0 | Handles `forward:` paths |
| `RouteToRequestUrlFilter` | 10 000 | Builds the target URL from the route URI |
| `ReactiveLoadBalancerClientFilter` | 10 150 | Resolves `lb://` to an instance |
| `WebsocketRoutingFilter` | `LOWEST_PRECEDENCE - 1` | Proxies WebSockets |
| `NettyRoutingFilter` | `LOWEST_PRECEDENCE` | Sends the HTTP request |

Check the current list and orders on your version with `GET /actuator/gateway/globalfilters`.

Rules of thumb:

- **Before 0**: authentication-like checks, correlation IDs, logging. They see the original request.
- **Between 10 000 and 10 150**: you see the target URL but not yet the chosen instance.
- **After 10 150**: you see the resolved instance in `GATEWAY_REQUEST_URL_ATTR`.

### 8.5 Useful exchange attributes

| Attribute (in `ServerWebExchangeUtils`) | Holds |
| --- | --- |
| `GATEWAY_ROUTE_ATTR` | The matched `Route` |
| `GATEWAY_REQUEST_URL_ATTR` | The final target URI (after load balancing) |
| `GATEWAY_ORIGINAL_REQUEST_URL_ATTR` | The original request URIs |
| `URI_TEMPLATE_VARIABLES_ATTRIBUTE` | Path variables captured by `Path=/users/{id}` |
| `CIRCUITBREAKER_EXECUTION_EXCEPTION_ATTR` | The exception that triggered a fallback |

You can also store your own values with `exchange.getAttributes().put(...)` to pass data between filters.

### 8.6 Never block

Filters run on Netty event-loop threads. A JDBC query, a `RestTemplate` call, `Thread.sleep` or `Mono.block()` freezes that thread and every request queued on it.

| Instead of | Use |
| --- | --- |
| `RestTemplate` / `RestClient` | `WebClient` (reactive), returning `Mono` |
| JDBC | R2DBC, reactive Redis, or a cache loaded at startup |
| A blocking library you cannot avoid | `Mono.fromCallable(() -> lib.call()).subscribeOn(Schedulers.boundedElastic())` |

Detect blocking in development with **BlockHound**, which throws when a blocking call happens on a non-blocking thread.

### 8.7 Testing filters

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT,
        properties = {
            "spring.cloud.gateway.server.webflux.routes[0].id=test",
            "spring.cloud.gateway.server.webflux.routes[0].uri=${wiremock.server.baseUrl}",
            "spring.cloud.gateway.server.webflux.routes[0].predicates[0]=Path=/partner/**",
            "spring.cloud.gateway.server.webflux.routes[0].filters[0]=ApiKey=X-Partner-Key",
            "spring.cloud.config.enabled=false",
            "eureka.client.enabled=false"
        })
@EnableWireMock
class ApiKeyFilterTest {

    @Autowired WebTestClient client;

    @Test
    void rejectsMissingKey() {
        client.get().uri("/partner/feed").exchange().expectStatus().isUnauthorized();
    }

    @Test
    void forwardsWithPartnerHeaderAndWithoutKey() {
        stubFor(get("/partner/feed").willReturn(ok("[]")));
        client.get().uri("/partner/feed").header("X-Partner-Key", "test-key")
              .exchange().expectStatus().isOk();
        verify(getRequestedFor(urlEqualTo("/partner/feed"))
                .withHeader("X-Partner-Id", equalTo("acme"))
                .withoutHeader("X-Partner-Key"));
    }
}
```

The WireMock Spring Boot integration (`org.wiremock.integrations:wiremock-spring-boot`) provides `@EnableWireMock` and the `wiremock.server.baseUrl` property. Stub `PartnerKeyStore` with a test bean that maps `test-key` to partner `acme`.

### Common mistakes

- Blocking calls in filters.
- Global filters ordered after `NettyRoutingFilter`, so their pre phase runs after the request was sent.
- Mutating headers on the original request instead of `mutate()`: `UnsupportedOperationException`.
- Forwarding secrets (API keys, cookies) to services that do not need them.
- Forgetting `doFinally` and missing logs for cancelled requests.

### Exercises

1. Implement `ApiKeyGatewayFilterFactory` with an in-memory hashed key store and the `partner-feed` route.
2. Implement `RequestTimingGlobalFilter`, then change its order to `LOWEST_PRECEDENCE` and observe what breaks.
3. Add `Thread.sleep(200)` in a filter, load-test with 200 concurrent requests, and compare throughput with the non-blocking version.
4. Write the WebTestClient tests in 8.7.

### Key takeaways

- Route filters are configurable factories named `XxxGatewayFilterFactory`; global filters implement `GlobalFilter` and `Ordered`.
- Order determines what a filter sees: before 0 for edge checks, after 10 150 for the resolved instance.
- Mutate requests through `mutate()`, keep everything non-blocking, and test with WebTestClient and WireMock.

---

# Part III: Discovery and load balancing

## 9. Service Discovery with Eureka

**Learning objectives**

- Route to services by name with `lb://` URIs resolved through Eureka.
- Use, restrict or avoid the discovery locator that creates routes automatically.
- Tune registry freshness for the gateway.

### 9.1 From addresses to names

Every route so far used `http://localhost:808x`. In production, instances come and go. Replace each URI with the service name:

```yaml
routes:
  - id: orders
    uri: lb://order-service           # resolved per request by Spring Cloud LoadBalancer
    predicates:
      - Path=/api/v1/orders/**
```

```mermaid
sequenceDiagram
    participant G as Gateway
    participant LBF as ReactiveLoadBalancerClientFilter
    participant C as Local registry cache
    participant E as Eureka Server
    participant O as order-service instance
    E-->>C: registry delta every 30 s (background)
    G->>LBF: route URI lb://order-service
    LBF->>C: instances of order-service
    C-->>LBF: [10.0.3.17:8084, 10.0.3.18:8084]
    LBF->>LBF: choose (round robin)
    LBF->>O: http://10.0.3.18:8084/api/v1/orders
```

The Eureka Server is not on the request path. The gateway resolves names from its local copy of the registry, refreshed in the background.

### 9.2 Gateway Eureka settings

```yaml
# config-repo/api-gateway.yml
eureka:
  client:
    service-url:
      defaultZone: ${EUREKA_URL:http://localhost:8761/eureka}
    registry-fetch-interval-seconds: 10     # fresher view for the edge (default 30)
    healthcheck:
      enabled: true
  instance:
    prefer-ip-address: true
```

The gateway registers itself too. It does not need to for routing, but it makes the gateway discoverable to Prometheus' Eureka discovery (section 24). Lowering the fetch interval for the gateway alone shortens the window in which it sends traffic to a dead instance, at little cost.

### 9.3 The discovery locator

The gateway can create one route per registered service automatically:

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          discovery:
            locator:
              enabled: true
              lower-case-service-id: true
```

Now `GET /order-service/api/v1/orders/9` is routed to `lb://order-service/api/v1/orders/9` (the service-name prefix is stripped).

This is convenient in development and **dangerous in production**: every service registered in Eureka, including Payment, Notification, Config Server and Eureka itself, becomes reachable from the internet. If you use it, restrict it to services that opt in through metadata:

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          discovery:
            locator:
              enabled: true
              lower-case-service-id: true
              include-expression: metadata['gateway.exposed'] == 'true'
```

```yaml
# in product-service's configuration
eureka:
  instance:
    metadata-map:
      gateway.exposed: "true"
```

For ShopSphere, explicit routes are the right choice: the public API is defined deliberately, in one reviewed file, and path rewrites and per-route policies are easy to attach.

### 9.4 Other discovery backends

The `lb://` mechanism works with any Spring Cloud `ReactiveDiscoveryClient`: Consul, Zookeeper, or Kubernetes (`spring-cloud-starter-kubernetes-client`). On Kubernetes many teams skip client-side discovery and point routes at Service DNS names (`http://order-service.shop.svc.cluster.local:8084`), letting kube-proxy balance.

### Common mistakes

- Enabling the discovery locator without an include expression in production.
- `lb://` with a name that does not match `spring.application.name` exactly; the error is `503` with "Unable to find instance for ...".
- `prefer-ip-address` off, so instances register container hostnames the gateway cannot resolve.

### Exercises

1. Convert every route to `lb://`. Scale Product Service to three instances and confirm responses come from all three.
2. Enable the discovery locator without restrictions and list everything now reachable. Then add the include expression.
3. Stop all Inventory instances and call the admin route. Note the status and message.

### Key takeaways

- `lb://service-name` routes by name; the gateway resolves it from a local registry cache.
- Explicit routes define the public API; the discovery locator exposes everything unless restricted.
- Tune the gateway's registry fetch interval separately from other services.

---

## 10. Load Balancing with Spring Cloud LoadBalancer

**Learning objectives**

- Explain how Spring Cloud LoadBalancer selects an instance.
- Configure caching, health checks, and algorithms globally and per service.
- Use sticky, zone-aware and hint-based selection when needed.

### 10.1 How it works

```mermaid
flowchart LR
    R[lb://order-service] --> LB[ReactorServiceInstanceLoadBalancer<br/>RoundRobin by default]
    LB --> S1[ServiceInstanceListSupplier chain]
    S1 --> D[DiscoveryClient<br/>instances from Eureka]
    D --> H[Health-check filter<br/>optional]
    H --> Z[Zone / hint filters<br/>optional]
    Z --> CA[Caching<br/>Caffeine]
    CA --> LB
    LB --> I[Chosen instance]
```

- A **`ServiceInstanceListSupplier`** produces the candidate instances. Suppliers are chained: discovery, then optional filters (health, zone, hints), then a cache.
- A **`ReactorServiceInstanceLoadBalancer`** picks one candidate. `RoundRobinLoadBalancer` is the default; `RandomLoadBalancer` is built in.
- Each service ID gets its own child application context with its own configuration, so you can tune services separately.

### 10.2 Caching

Without a cache, every request asks the discovery client for instances. Add Caffeine and Boot uses it automatically:

```xml
<dependency>
  <groupId>com.github.ben-manes.caffeine</groupId>
  <artifactId>caffeine</artifactId>
</dependency>
```

```yaml
spring:
  cloud:
    loadbalancer:
      cache:
        ttl: 15s           # how long an instance list is reused
        capacity: 256
```

Without Caffeine, a simple default cache is used and a warning is logged at startup. Total staleness is roughly Eureka's server cache, plus the gateway's registry fetch interval, plus this TTL. Keep the sum small for the gateway.

### 10.3 Choosing the algorithm and filters globally

```yaml
spring:
  cloud:
    loadbalancer:
      configurations: health-check        # default | zone-preference | health-check |
                                          # request-based-sticky-session | same-instance-preference | weighted
      health-check:
        interval: 10s
        path:
          default: /actuator/health/readiness
```

| Configuration | Behavior | Use when |
| --- | --- | --- |
| `default` | All discovered instances, round robin | Most cases |
| `health-check` | Periodically calls each instance's health path and drops failing ones | You want faster removal than the registry provides |
| `zone-preference` | Prefers instances in the same zone as the gateway | Multi-zone deployments, to save latency and cross-zone cost |
| `same-instance-preference` | Reuses the previously chosen instance while it is available | Caches warmed per instance |
| `request-based-sticky-session` | Picks the instance named in a cookie | Legacy stateful backends |
| `weighted` | Uses instance weights from metadata | Mixed instance sizes, gradual shifts |

With Eureka already removing `DOWN` instances, `health-check` mainly helps in the gap between an instance failing and the registry noticing.

### 10.4 Per-service configuration

```java
package com.shopsphere.gateway.loadbalancer;

// Deliberately NOT annotated with @Configuration: it is loaded only into the child context for one service
public class InventoryLoadBalancerConfig {

    @Bean
    ServiceInstanceListSupplier inventoryInstances(ConfigurableApplicationContext context) {
        return ServiceInstanceListSupplier.builder()
                .withDiscoveryClient()
                .withHealthChecks()
                .withCaching()
                .build(context);
    }

    @Bean
    ReactorLoadBalancer<ServiceInstance> inventoryLoadBalancer(Environment env,
                                                               LoadBalancerClientFactory factory) {
        String name = env.getProperty(LoadBalancerClientFactory.PROPERTY_NAME);
        return new RandomLoadBalancer(
                factory.getLazyProvider(name, ServiceInstanceListSupplier.class), name);
    }
}
```

```java
@Configuration
@LoadBalancerClients({
    @LoadBalancerClient(name = "inventory-service", configuration = InventoryLoadBalancerConfig.class)
})
public class LoadBalancerConfig { }
```

If `InventoryLoadBalancerConfig` were annotated with `@Configuration` and picked up by component scanning, its beans would apply to every service.

### 10.5 Hint-based routing

Instances can declare a hint in metadata, and requests can ask for it:

```yaml
# inventory-service canary instances
eureka:
  instance:
    metadata-map:
      hint: canary
```

```yaml
# gateway
spring:
  cloud:
    loadbalancer:
      hint-header-name: X-LB-Hint
```

With a hint-based supplier in the chain (`.withHints()`), a request carrying `X-LB-Hint: canary` goes to canary instances, and others go to instances without a matching hint. Combined with a cookie set for internal staff, this gives a canary only employees see.

### 10.6 Load balancing and retries

When a request fails, the gateway's `Retry` filter (section 18) re-runs the filter chain, and the load balancer picks again. With round robin, the retry usually lands on a different instance, which is exactly what you want when one instance died.

### Common mistakes

- No Caffeine: discovery lookups on every request and a startup warning.
- A per-service config class annotated `@Configuration` and scanned, silently applying to all services.
- Sticky sessions as a substitute for making services stateless.
- Assuming the load balancer knows instance load; round robin is blind to how busy an instance is.

### Exercises

1. Add Caffeine and the `health-check` configuration. Freeze one Product instance with `docker pause` and measure how long until the gateway stops sending it traffic.
2. Configure random selection for Inventory only and confirm other services still use round robin.
3. Register one Inventory instance with `hint: canary` and route a request to it with `X-LB-Hint`.

### Key takeaways

- Spring Cloud LoadBalancer builds candidate lists from a chain of suppliers and picks with round robin by default.
- Add Caffeine caching; use health checks for faster failure detection.
- Configure services individually with `@LoadBalancerClient`, keeping those classes out of component scanning.

---

# Part IV: Security

## 11. JWT Authentication at API Gateway

**Learning objectives**

- Explain JWT structure, signing algorithms and validation.
- Issue RS256 tokens from User Service and publish a JWKS endpoint.
- Configure the gateway as an OAuth2 resource server that validates tokens.
- Understand token lifetimes, refresh and revocation trade-offs.

### 11.1 Why authenticate at the gateway

Rejecting unauthenticated requests at the edge means invalid traffic never reaches a service. It also gives one consistent authentication behavior for the whole public API. Services still validate tokens themselves (section 14); the gateway is the first line, not the only one.

### 11.2 JWT in one page

A JSON Web Token is three Base64URL-encoded parts separated by dots: header, payload (claims), signature.

```text
eyJhbGciOiJSUzI1NiIsImtpZCI6InNob3AtMjAyNi0xMSJ9 . eyJpc3MiOiJodHRwOi8vdXNlci1zZXJ2aWNlIiwic3ViIjoiNDIiLCJyb2xlcyI6WyJDVVNUT01FUiJdLCJleHAiOjE3NjMyOTAwMDB9 . <signature>
```

```json
// header
{ "alg": "RS256", "kid": "shop-2026-11", "typ": "JWT" }

// payload
{
  "iss": "http://user-service",
  "sub": "42",
  "aud": ["shopsphere-api"],
  "email": "amy@example.com",
  "roles": ["CUSTOMER"],
  "iat": 1763289100,
  "exp": 1763290000,
  "jti": "9b1d..."
}
```

| Claim | Meaning | Validated by the gateway |
| --- | --- | --- |
| `iss` | Who issued it | Must equal the configured issuer |
| `sub` | The user | Becomes the principal name |
| `aud` | Who it is for | Should include the gateway's audience |
| `exp`, `nbf`, `iat` | Validity window | Must not be expired, with small clock skew allowance |
| `roles` (custom) | Authorities | Mapped to Spring authorities (section 12) |
| `jti` | Unique token ID | Used for denylisting, if you need revocation |

The payload is **encoded, not encrypted**. Anyone can read it. Never put secrets or sensitive personal data in a JWT.

**Signing algorithms:**

| | HS256 (shared secret) | RS256 / ES256 (key pair) |
| --- | --- | --- |
| Signs with | Secret key | Private key (only the issuer) |
| Verifies with | The same secret | Public key (anyone) |
| Key distribution | Every verifier holds the secret, and could forge tokens | Verifiers fetch public keys from a JWKS endpoint |
| Key rotation | Coordinated change everywhere | Publish a new key with a new `kid`; verifiers pick it up |
| Use | Single-application demos | Microservices; this guide |

### 11.3 Who issues tokens?

| Option | How | Choose when |
| --- | --- | --- |
| Dedicated authorization server (Keycloak, Spring Authorization Server, Auth0, Okta, Entra ID) | OAuth2/OIDC flows; the gateway trusts its issuer | Production systems; SSO; social login; MFA. **Recommended.** |
| User Service issues tokens itself | A login endpoint signs JWTs; a JWKS endpoint publishes public keys | Learning; simple first-party apps |

This section implements the second option, so every moving part is visible. Switching to an authorization server later changes **one property** in the gateway: the issuer URI. Nothing else in sections 11 to 15 changes.

### 11.4 Issuing tokens in User Service

```xml
<!-- services/user-service/pom.xml -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-security-oauth2-resource-server</artifactId>   <!-- Boot 3: spring-boot-starter-oauth2-resource-server -->
</dependency>
```

The resource-server starter brings Nimbus JOSE, which provides both `JwtEncoder` and `JwtDecoder`.

```java
package com.shopsphere.user.auth;

@Configuration
public class TokenConfig {

    @Bean
    RSAKey signingKey(TokenProperties props) throws Exception {
        // Production: load from a keystore or secret manager (props.keystore...).
        // Development: generate at startup. Tokens become invalid on restart.
        KeyPairGenerator generator = KeyPairGenerator.getInstance("RSA");
        generator.initialize(2048);
        KeyPair pair = generator.generateKeyPair();
        return new RSAKey.Builder((RSAPublicKey) pair.getPublic())
                .privateKey((RSAPrivateKey) pair.getPrivate())
                .keyID(props.keyId())                                   // e.g. "shop-2026-11"
                .build();
    }

    @Bean
    JwtEncoder jwtEncoder(RSAKey key) {
        return new NimbusJwtEncoder(new ImmutableJWKSet<>(new JWKSet(key)));
    }
}
```

```java
@Service
public class TokenService {

    private final JwtEncoder encoder;
    private final TokenProperties props;

    public TokenService(JwtEncoder encoder, TokenProperties props) {
        this.encoder = encoder;
        this.props = props;
    }

    public TokenResponse issue(User user) {
        Instant now = Instant.now();
        JwtClaimsSet claims = JwtClaimsSet.builder()
                .issuer(props.issuer())                                  // "http://user-service"
                .audience(List.of("shopsphere-api"))
                .subject(String.valueOf(user.getId()))
                .issuedAt(now)
                .expiresAt(now.plus(props.accessTokenTtl()))             // 15 minutes
                .id(UUID.randomUUID().toString())
                .claim("email", user.getEmail())
                .claim("roles", user.getRoles())                         // ["CUSTOMER"] or ["ADMIN"]
                .build();
        JwsHeader header = JwsHeader.with(SignatureAlgorithm.RS256).keyId(props.keyId()).build();
        String token = encoder.encode(JwtEncoderParameters.from(header, claims)).getTokenValue();
        return new TokenResponse(token, "Bearer", props.accessTokenTtl().toSeconds());
    }
}

public record TokenResponse(String accessToken, String tokenType, long expiresIn) { }
```

```java
@RestController
@RequestMapping("/api/v1/auth")
public class AuthController {

    private final UserCredentialsService credentials;
    private final TokenService tokens;
    private final RSAKey signingKey;

    // constructor omitted

    @PostMapping("/login")
    public TokenResponse login(@Valid @RequestBody LoginRequest request) {
        User user = credentials.authenticate(request.email(), request.password());  // BCrypt check; throws 401
        return tokens.issue(user);
    }

    @GetMapping("/.well-known/jwks.json")
    public Map<String, Object> jwks() {
        return new JWKSet(signingKey.toPublicJWK()).toJSONObject();               // public key only
    }
}
```

`credentials.authenticate` compares the password with a BCrypt hash using `PasswordEncoder.matches`, and throws a generic "invalid credentials" error for both unknown emails and wrong passwords, so attackers cannot enumerate accounts.

### 11.5 The gateway as a resource server

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-security-oauth2-resource-server</artifactId>
</dependency>
```

```yaml
# config-repo/api-gateway.yml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          jwk-set-uri: http://user-service:8081/api/v1/auth/.well-known/jwks.json
          issuer-uri:                                  # leave empty with a jwk-set-uri-only setup
          audiences: shopsphere-api
```

With an authorization server such as Keycloak, replace both with one line, and Spring discovers the JWKS URI from the issuer's metadata:

```yaml
          issuer-uri: https://auth.shop.example.com/realms/shopsphere
```

On the gateway's reactive stack, the auto-configured `ReactiveJwtDecoder`:

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway (BearerTokenAuthenticationFilter)
    participant D as NimbusReactiveJwtDecoder
    participant K as JWKS endpoint
    C->>G: Authorization: Bearer eyJ...
    G->>D: decode(token)
    D->>D: parse header, find kid
    alt kid not in cache
        D->>K: GET jwks.json
        K-->>D: public keys
    end
    D->>D: verify signature, exp, nbf, iss, aud
    D-->>G: Jwt (claims)
    G->>G: convert to JwtAuthenticationToken with authorities
    G-->>C: continue to authorization rules and routing
```

Keys are cached; the JWKS endpoint is called on startup or when a token arrives with an unknown `kid`, which is how key rotation works without restarts.

### 11.6 Login through the gateway

The `auth` route is public; login itself is how a client obtains a token:

```bash
TOKEN=$(curl -s -X POST localhost:8080/api/v1/auth/login -H 'Content-Type: application/json' \
         -d '{"email":"amy@example.com","password":"S3cure-pass!"}' | jq -r .accessToken)

curl -s localhost:8080/api/v1/orders -H "Authorization: Bearer $TOKEN"
curl -s -o /dev/null -w '%{http_code}\n' localhost:8080/api/v1/orders          # 401 without a token
```

### 11.7 Token lifetime, refresh and revocation

JWTs are validated without contacting the issuer, which makes them fast and scalable, and also means **a valid token cannot easily be revoked before it expires**.

| Decision | Recommendation |
| --- | --- |
| Access token lifetime | Short: 5 to 15 minutes |
| Getting new access tokens | A refresh token (long-lived, stored securely, checked against a database on use, rotated on every use) |
| Revoking a compromised session | Revoke the refresh token; the access token dies within minutes |
| Immediate revocation (account banned) | A denylist of `jti` values or a "tokens issued before" timestamp per user, checked in a gateway filter against Redis |
| Storage in browsers | Prefer a BFF with HTTP-only cookies (section 14.5) over storing tokens in `localStorage` |

### Common mistakes

- HS256 with the same secret copied into every service.
- Long-lived access tokens (days) with no revocation path.
- Not validating `iss` and `aud`, so tokens issued for another application are accepted.
- Sensitive data in the payload.
- Logging the `Authorization` header.

### Exercises

1. Implement login and JWKS in User Service, configure the gateway, and confirm 401 without a token and 200 with one.
2. Decode a token at the command line (`cut -d. -f2 | base64 -d`) and confirm the claims.
3. Restart User Service (new dev key) and call with an old token. Explain the 401.
4. Replace User Service's issuer with Keycloak in Docker, changing only `issuer-uri` in the gateway.

### Key takeaways

- JWTs carry signed claims; RS256 with a JWKS endpoint lets every verifier check them without sharing secrets.
- The gateway becomes a resource server with one dependency and a JWKS or issuer URI.
- Keep access tokens short-lived and plan for refresh and revocation.

---

## 12. Authorization and Role-Based Access Control

**Learning objectives**

- Map JWT claims to Spring Security authorities.
- Write path- and method-based authorization rules for every route.
- Implement a custom reactive authorization rule.
- Decide which checks belong in the gateway and which in services.

### 12.1 From claims to authorities

Spring Security's default converter reads the `scope` or `scp` claim and prefixes values with `SCOPE_`. ShopSphere puts roles in a `roles` claim, so configure the mapping:

```java
package com.shopsphere.gateway.security;

@Configuration
public class JwtAuthoritiesConfig {

    @Bean
    Converter<Jwt, Mono<AbstractAuthenticationToken>> jwtAuthenticationConverter() {
        JwtGrantedAuthoritiesConverter roles = new JwtGrantedAuthoritiesConverter();
        roles.setAuthoritiesClaimName("roles");        // read the "roles" claim
        roles.setAuthorityPrefix("ROLE_");             // ADMIN -> ROLE_ADMIN, for hasRole("ADMIN")

        JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(roles);
        converter.setPrincipalClaimName("sub");
        return new ReactiveJwtAuthenticationConverterAdapter(converter);
    }
}
```

Keycloak puts realm roles under `realm_access.roles`. For nested claims, write a small converter that reads the map and returns `SimpleGrantedAuthority` instances.

### 12.2 Authorization rules

```java
@Bean
SecurityWebFilterChain gatewaySecurity(ServerHttpSecurity http,
        Converter<Jwt, Mono<AbstractAuthenticationToken>> jwtConverter) {
    return http
        .authorizeExchange(ex -> ex
            // Public
            .pathMatchers(HttpMethod.OPTIONS, "/**").permitAll()                         // CORS preflight
            .pathMatchers("/api/v1/auth/**").permitAll()
            .pathMatchers(HttpMethod.GET, "/api/v1/products/**").permitAll()
            .pathMatchers("/actuator/health/**", "/actuator/info").permitAll()
            // Admin
            .pathMatchers(HttpMethod.POST, "/api/v1/products/**").hasRole("ADMIN")
            .pathMatchers(HttpMethod.PUT, "/api/v1/products/**").hasRole("ADMIN")
            .pathMatchers(HttpMethod.DELETE, "/api/v1/products/**").hasRole("ADMIN")
            .pathMatchers("/api/v1/admin/**").hasRole("ADMIN")
            .pathMatchers("/actuator/**").hasRole("OPS")
            // Customers
            .pathMatchers("/api/v1/orders/**", "/api/v1/users/**").hasAnyRole("CUSTOMER", "ADMIN")
            // Everything else: deny
            .anyExchange().denyAll())
        .oauth2ResourceServer(rs -> rs.jwt(jwt -> jwt.jwtAuthenticationConverter(jwtConverter)))
        .csrf(ServerHttpSecurity.CsrfSpec::disable)
        .build();
}
```

Rules are evaluated top to bottom; the first match decides. Ending with `denyAll()` means a new route is unreachable until someone writes a rule for it. That is safer than `authenticated()`, which would silently expose any newly added route to every logged-in user.

| Status | Meaning |
| --- | --- |
| 401 Unauthorized | No token, or an invalid or expired token |
| 403 Forbidden | Valid token, insufficient authority |

### 12.3 A custom authorization rule

ShopSphere suspends accounts by adding `"status": "SUSPENDED"` to new tokens. Block suspended users from placing orders while still letting them read their order history:

```java
@Component
public class ActiveAccountAuthorizationManager implements ReactiveAuthorizationManager<AuthorizationContext> {

    @Override
    public Mono<AuthorizationResult> authorize(Mono<Authentication> authentication, AuthorizationContext ctx) {
        return authentication
                .filter(Authentication::isAuthenticated)
                .filter(auth -> auth instanceof JwtAuthenticationToken)
                .map(auth -> ((JwtAuthenticationToken) auth).getToken().getClaimAsString("status"))
                .map(status -> (AuthorizationResult) new AuthorizationDecision(!"SUSPENDED".equals(status)))
                .defaultIfEmpty(new AuthorizationDecision(false));
    }
}
```

```java
.pathMatchers(HttpMethod.POST, "/api/v1/orders/**").access(activeAccountManager)
```

Place this rule above the general `/api/v1/orders/**` rule. Spring Security 6.4 introduced `authorize(...)`; on older 6.x versions, implement `check(...)` returning `Mono<AuthorizationDecision>` instead.

### 12.4 Gateway versus service authorization

| Check | Where | Why |
| --- | --- | --- |
| Token valid | Gateway and services | Defense in depth |
| Role for a URL family (`/admin/**` needs ADMIN) | Gateway, and services for sensitive operations | Cheap, uniform, stops obvious abuse at the edge |
| Account status in the token | Gateway | Claim available without lookups |
| Ownership ("order 9182 belongs to user 42") | **Service only** | Needs the order's data |
| Business rules ("refunds over 500 EUR need a supervisor") | **Service only** | Business logic |

In Order Service, ownership is checked with method security:

```java
@PreAuthorize("hasRole('ADMIN') or @orderAccess.isOwner(#orderId, authentication)")
@GetMapping("/{orderId}")
public OrderResponse get(@PathVariable Long orderId) { ... }
```

### Common mistakes

- Roles in the token, but the default converter looks for `scope`, so `hasRole` never matches and everything is 403.
- `hasRole("ROLE_ADMIN")`: `hasRole` adds the prefix itself; use `hasRole("ADMIN")` or `hasAuthority("ROLE_ADMIN")`.
- Ending with `anyExchange().authenticated()` or `permitAll()`, exposing new routes accidentally.
- Ownership checks attempted in the gateway with extra service calls per request.

### Exercises

1. Configure the role converter and rules, then test as anonymous, CUSTOMER and ADMIN against every route. Record 200, 401 or 403 in a table.
2. Add a new route with no rule and confirm `denyAll` blocks it.
3. Implement `ActiveAccountAuthorizationManager` and test with a suspended user's token.

### Key takeaways

- Map your roles claim to authorities explicitly, with the `ROLE_` prefix for `hasRole`.
- Write rules from specific to general and end with `denyAll()`.
- The gateway does coarse, claim-based authorization; services check ownership and business rules.

---

## 13. Spring Security Integration

**Learning objectives**

- Explain how reactive Spring Security fits into the gateway's request processing.
- Configure stateless security: no sessions, no CSRF for token APIs, JSON error responses.
- Access the authenticated user in gateway filters.
- Test secured routes.

### 13.1 Where security runs

Spring Security on WebFlux is a `WebFilter` (`WebFilterChainProxy`) that runs **before** the gateway's route matching and filters.

```mermaid
flowchart LR
    N[Netty] --> CORS[CorsWebFilter]
    CORS --> SEC["WebFilterChainProxy<br/>(SecurityWebFilterChain)"]
    SEC -->|authenticated + authorized| GW[Gateway handler mapping<br/>route filters, global filters]
    SEC -->|401 / 403| ERR[Error response]
    GW --> SVC[Downstream service]
```

Consequences:

- Security decisions use the **original** request path, before `RewritePath`.
- A rejected request never reaches routing, rate limiting or load balancing.
- Gateway filters can read the authenticated principal, because security already ran.

### 13.2 The complete security configuration

```java
package com.shopsphere.gateway.security;

@Configuration
@EnableWebFluxSecurity
public class SecurityConfig {

    @Bean
    SecurityWebFilterChain gatewaySecurity(ServerHttpSecurity http,
            Converter<Jwt, Mono<AbstractAuthenticationToken>> jwtConverter,
            ProblemAuthenticationEntryPoint entryPoint,
            ProblemAccessDeniedHandler deniedHandler,
            ActiveAccountAuthorizationManager activeAccount) {
        return http
            .securityContextRepository(NoOpServerSecurityContextRepository.getInstance())   // 1 stateless
            .csrf(ServerHttpSecurity.CsrfSpec::disable)                                     // 2
            .httpBasic(ServerHttpSecurity.HttpBasicSpec::disable)
            .formLogin(ServerHttpSecurity.FormLoginSpec::disable)
            .cors(Customizer.withDefaults())                                                // 3 section 15
            .headers(h -> h.contentSecurityPolicy(csp -> csp.policyDirectives("default-src 'none'")))
            .authorizeExchange(ex -> ex
                .pathMatchers(HttpMethod.OPTIONS, "/**").permitAll()
                .pathMatchers("/api/v1/auth/**").permitAll()
                .pathMatchers(HttpMethod.GET, "/api/v1/products/**").permitAll()
                .pathMatchers("/actuator/health/**", "/actuator/info", "/fallback/**").permitAll()
                .pathMatchers(HttpMethod.POST, "/api/v1/orders/**").access(activeAccount)
                .pathMatchers(HttpMethod.POST, "/api/v1/products/**").hasRole("ADMIN")
                .pathMatchers(HttpMethod.PUT, "/api/v1/products/**").hasRole("ADMIN")
                .pathMatchers(HttpMethod.DELETE, "/api/v1/products/**").hasRole("ADMIN")
                .pathMatchers("/api/v1/admin/**").hasRole("ADMIN")
                .pathMatchers("/actuator/**").hasRole("OPS")
                .pathMatchers("/api/v1/orders/**", "/api/v1/users/**").hasAnyRole("CUSTOMER", "ADMIN")
                .anyExchange().denyAll())
            .oauth2ResourceServer(rs -> rs
                .jwt(jwt -> jwt.jwtAuthenticationConverter(jwtConverter))
                .authenticationEntryPoint(entryPoint))                                      // 4
            .exceptionHandling(e -> e
                .authenticationEntryPoint(entryPoint)
                .accessDeniedHandler(deniedHandler))
            .build();
    }
}
```

1. No server-side session: each request is authenticated from its token. This keeps gateway instances stateless.
2. CSRF protects cookie-authenticated browsers. A bearer token in a header is not sent automatically by browsers, so CSRF does not apply. If you use cookies (the BFF pattern in 14.5), keep CSRF on.
3. Lets Spring Security answer CORS preflight requests before authentication (section 15).
4. Custom entry point and denied handler return Problem Details JSON instead of empty bodies.

```java
@Component
public class ProblemAuthenticationEntryPoint implements ServerAuthenticationEntryPoint {

    private final ObjectMapper mapper;     // Jackson 3 on Boot 4: tools.jackson.databind.ObjectMapper

    public ProblemAuthenticationEntryPoint(ObjectMapper mapper) { this.mapper = mapper; }

    @Override
    public Mono<Void> commence(ServerWebExchange exchange, AuthenticationException ex) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.UNAUTHORIZED,
                "Missing or invalid access token");
        problem.setInstance(URI.create(exchange.getRequest().getPath().value()));
        ServerHttpResponse response = exchange.getResponse();
        response.setStatusCode(HttpStatus.UNAUTHORIZED);
        response.getHeaders().setContentType(MediaType.APPLICATION_PROBLEM_JSON);
        response.getHeaders().set(HttpHeaders.WWW_AUTHENTICATE, "Bearer");
        byte[] body = mapper.writeValueAsBytes(problem);
        return response.writeWith(Mono.just(response.bufferFactory().wrap(body)));
    }
}
```

`ProblemAccessDeniedHandler` is identical with `ServerAccessDeniedHandler`, status 403 and detail "Insufficient permissions". Do not echo the underlying exception message; it can reveal why a token failed, which helps attackers.

### 13.3 Reading the user in a filter

```java
@Component
public class UserContextGlobalFilter implements GlobalFilter, Ordered {

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        return exchange.getPrincipal()
                .filter(p -> p instanceof JwtAuthenticationToken)
                .cast(JwtAuthenticationToken.class)
                .map(auth -> {
                    // use auth.getName(), auth.getToken().getClaimAsString("email"), auth.getAuthorities()
                    exchange.getAttributes().put("shopsphere.userId", auth.getName());
                    return exchange;
                })
                .defaultIfEmpty(exchange)
                .flatMap(chain::filter);
    }

    @Override
    public int getOrder() { return -50; }
}
```

In reactive code, use `exchange.getPrincipal()` or `ReactiveSecurityContextHolder.getContext()`. The servlet `SecurityContextHolder` is thread-local and is empty here.

### 13.4 Testing security

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureWebTestClient
class GatewaySecurityTest {

    @Autowired WebTestClient client;

    @Test
    void ordersRequireAuthentication() {
        client.get().uri("/api/v1/orders").exchange().expectStatus().isUnauthorized();
    }

    @Test
    void customerCannotCreateProducts() {
        client.mutateWith(mockJwt().authorities(new SimpleGrantedAuthority("ROLE_CUSTOMER")))
              .post().uri("/api/v1/products").exchange()
              .expectStatus().isForbidden();
    }

    @Test
    void adminPassesSecurity() {
        client.mutateWith(mockJwt().authorities(new SimpleGrantedAuthority("ROLE_ADMIN")))
              .post().uri("/api/v1/products").exchange()
              .expectStatus().value(s -> assertThat(s).isNotIn(401, 403));   // downstream may be absent in the test
    }
}
```

`mockJwt()` comes from `SecurityMockServerConfigurers` in `spring-security-test` (on Boot 4, `spring-boot-starter-security-test`). It bypasses token decoding, so tests need no JWKS server.

### Common mistakes

- Servlet security classes (`HttpSecurity`, `SecurityFilterChain`) in a WebFlux gateway: they are ignored.
- Writing rules against rewritten paths; security sees the original path.
- Leaving default session-based security context, so each gateway instance creates sessions.
- Empty 401 bodies that clients cannot interpret, or detailed ones that reveal validation internals.

### Exercises

1. Implement the full configuration with Problem Details responses, and compare the 401 body with the default.
2. Write the three tests in 13.4 and add one per rule in your route table.
3. Implement `UserContextGlobalFilter` and log the user ID on each request.

### Key takeaways

- Reactive Spring Security runs as a `WebFilter` before gateway routing, on the original path.
- Configure it stateless, without CSRF for bearer-token APIs, with JSON error responses.
- Read the principal reactively in filters, and test rules with `mockJwt()`.

---

## 14. Token Propagation

**Learning objectives**

- Compare the ways identity can reach downstream services.
- Relay the JWT and validate it again in services (zero trust).
- Add trusted identity headers safely, if you choose that pattern.
- Propagate tokens on service-to-service calls and use client credentials for background work.
- Understand `TokenRelay` and the BFF pattern.

### 14.1 Options

```mermaid
flowchart TB
    subgraph A["A. Relay the JWT (recommended)"]
        a1[Gateway validates] -->|Authorization: Bearer JWT| a2[Service validates again]
    end
    subgraph B["B. Identity headers"]
        b1[Gateway validates,<br/>strips client headers] -->|X-User-Id, X-User-Roles| b2[Service trusts headers]
    end
    subgraph C["C. Token exchange"]
        c1[Gateway exchanges user token] -->|new internal token,<br/>narrow audience| c2[Service validates]
    end
```

| | A. Relay JWT | B. Identity headers | C. Token exchange |
| --- | --- | --- | --- |
| Service validates cryptographically | Yes | No | Yes |
| If an attacker reaches a service directly | Still needs a valid token | **Can impersonate anyone** unless the network is locked down | Still needs a valid token |
| Service complexity | Resource server config | Read headers | Resource server config |
| Extra infrastructure | None | Strict network isolation or mTLS | Authorization server supporting RFC 8693 |
| Use | Default choice | Only with enforced isolation between gateway and services | High-security environments, narrow scopes per service |

### 14.2 Option A: relay and re-validate

The gateway forwards the `Authorization` header unchanged by default. Each service then becomes a resource server with the same JWKS configuration:

```yaml
# config-repo/application.yml (shared by all business services)
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          jwk-set-uri: http://user-service:8081/api/v1/auth/.well-known/jwks.json
          audiences: shopsphere-api
```

```java
// order-service (servlet stack)
@Bean
SecurityFilterChain api(HttpSecurity http) throws Exception {
    return http
        .authorizeHttpRequests(a -> a
            .requestMatchers("/actuator/health/**").permitAll()
            .anyRequest().authenticated())
        .oauth2ResourceServer(rs -> rs.jwt(Customizer.withDefaults()))
        .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .csrf(AbstractHttpConfigurer::disable)
        .build();
}
```

This is **zero trust**: no service assumes a request is safe because of where it came from.

### 14.3 Option B: identity headers, done safely

If you use headers, three rules are mandatory:

1. The gateway **removes** any incoming `X-User-*` headers (the `RemoveRequestHeader` default filters from section 5.5).
2. The gateway sets them from the validated token.
3. Services are reachable **only** from the gateway (network policy, security groups, or mTLS).

```java
@Component
public class IdentityHeadersGlobalFilter implements GlobalFilter, Ordered {

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        return exchange.getPrincipal()
                .filter(JwtAuthenticationToken.class::isInstance)
                .cast(JwtAuthenticationToken.class)
                .map(auth -> exchange.mutate().request(r -> r.headers(h -> {
                    h.set("X-User-Id", auth.getName());
                    h.set("X-User-Roles", auth.getAuthorities().stream()
                            .map(GrantedAuthority::getAuthority).collect(Collectors.joining(",")));
                })).build())
                .defaultIfEmpty(exchange)
                .flatMap(chain::filter);
    }

    @Override
    public int getOrder() { return -40; }
}
```

ShopSphere uses **option A** for authentication and may add `X-User-Id` as a convenience for logging, never as the basis of an access decision.

### 14.4 Service-to-service propagation

When Order Service calls Inventory and Payment on the user's behalf, it should pass the user's token on, so those services see who the user is:

```java
// order-service
@Bean
RestClientCustomizer bearerTokenPropagation() {
    return builder -> builder.requestInterceptor((request, body, execution) -> {
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        if (auth instanceof JwtAuthenticationToken jwtAuth) {
            request.getHeaders().setBearerAuth(jwtAuth.getToken().getTokenValue());
        }
        return execution.execute(request, body);
    });
}
```

Because `SecurityContextHolder` is thread-local, this works on the request thread. For `@Async` or other executors, wrap the executor with `DelegatingSecurityContextAsyncTaskExecutor`; for WebClient in reactive code, read `ReactiveSecurityContextHolder` instead.

**Background work has no user.** The reconciliation job from the microservices guide runs on a schedule. It authenticates as itself with the OAuth2 **client credentials** grant against an authorization server, receiving a token with a service identity and limited scopes (`spring-boot-starter-security-oauth2-client` with `OAuth2ClientHttpRequestInterceptor` on RestClient). With ShopSphere's simple token issuer, add a separate machine-credentials login endpoint, or move to a real authorization server, which is one more reason to do so.

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant O as Order
    participant I as Inventory
    C->>G: Bearer USER_JWT
    G->>G: validate
    G->>O: Bearer USER_JWT
    O->>O: validate
    O->>I: Bearer USER_JWT (interceptor)
    I->>I: validate; sees user 42
    Note over O,I: Scheduled job: Bearer SERVICE_JWT<br/>(client credentials)
```

### 14.5 TokenRelay and the BFF pattern

For browser apps, storing tokens in JavaScript-accessible storage exposes them to cross-site scripting. The **Backend for Frontend** pattern keeps tokens on the server:

1. The browser logs in through the gateway, which acts as an OAuth2 **client** (`oauth2Login()`), using the authorization code flow with PKCE.
2. The gateway stores tokens in its server-side session (shared through Spring Session with Redis, to stay stateless across instances) and gives the browser an HTTP-only, `SameSite` session cookie.
3. On each API call, the `TokenRelay` filter looks up the user's access token, refreshes it if needed, and adds it as `Authorization: Bearer` to the downstream request.

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          default-filters:
            - TokenRelay=
```

This requires `spring-boot-starter-security-oauth2-client` and `oauth2Login()` in the security configuration, and **CSRF protection must stay on**, because the browser now authenticates with a cookie. It is a different gateway mode from the resource-server mode used in this guide; many teams run a BFF gateway for the web app and a resource-server gateway for mobile and partner clients.

### Common mistakes

- Identity headers without stripping client-supplied ones: trivial impersonation.
- Services that skip validation because "the gateway already did it", while still reachable on the network.
- Losing the security context on async threads, so downstream calls go out without a token.
- Using a user's token for scheduled jobs (it expires, and the job acts as that user).

### Exercises

1. Make Order and Inventory resource servers, place an order through the gateway, then call Inventory directly with and without a token.
2. Add the RestClient interceptor and confirm Inventory's logs show the user's `sub`.
3. Implement identity headers, send a forged `X-User-Id` from curl, and confirm the gateway replaces it.

### Key takeaways

- Relay the JWT and validate it again in every service; that is zero trust.
- Identity headers are acceptable only with stripping and enforced network isolation.
- Propagate the user's token on calls made for the user; use client credentials for work done by the system.
- For browsers, a BFF with `TokenRelay` keeps tokens out of JavaScript.

---

## 15. CORS Configuration

**Learning objectives**

- Explain the same-origin policy, CORS, and preflight requests.
- Configure CORS once, at the gateway, in a way that works with Spring Security.
- Avoid duplicate headers and overly permissive policies.

### 15.1 What CORS is

Browsers block JavaScript on `https://shop.example.com` from reading responses from `https://api.shop.example.com`, because the origins differ (scheme, host or port). **Cross-Origin Resource Sharing** lets the server declare which origins may read its responses.

For "non-simple" requests (methods other than GET/HEAD/POST, custom headers such as `Authorization`, or JSON content types), the browser first sends a **preflight** `OPTIONS` request:

```mermaid
sequenceDiagram
    participant B as Browser (shop.example.com)
    participant G as Gateway (api.shop.example.com)
    B->>G: OPTIONS /api/v1/orders<br/>Origin: https://shop.example.com<br/>Access-Control-Request-Method: POST<br/>Access-Control-Request-Headers: authorization, content-type
    G-->>B: 200<br/>Access-Control-Allow-Origin: https://shop.example.com<br/>Access-Control-Allow-Methods: GET, POST, ...<br/>Access-Control-Allow-Headers: authorization, content-type<br/>Access-Control-Max-Age: 3600
    B->>G: POST /api/v1/orders<br/>Authorization: Bearer ...
    G-->>B: 201<br/>Access-Control-Allow-Origin: https://shop.example.com
```

CORS is enforced by the **browser**. It does not protect your API from curl, scripts or other servers; it protects users' browsers from malicious pages reading responses with their credentials.

### 15.2 Configure it once, at the gateway

Because Spring Security runs before the gateway, a preflight request carries no token and would be rejected with 401 unless security handles CORS first. Define one `CorsConfigurationSource` and enable it in the security chain (as `.cors(Customizer.withDefaults())` in section 13.2 does):

```java
package com.shopsphere.gateway.security;

@Configuration
@EnableConfigurationProperties(CorsProperties.class)
public class CorsConfig {

    @Bean
    CorsConfigurationSource corsConfigurationSource(CorsProperties props) {
        CorsConfiguration cors = new CorsConfiguration();
        cors.setAllowedOrigins(props.allowedOrigins());       // exact origins, from configuration
        cors.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"));
        cors.setAllowedHeaders(List.of("Authorization", "Content-Type", "X-Correlation-Id", "Idempotency-Key"));
        cors.setExposedHeaders(List.of("X-Correlation-Id", "X-RateLimit-Remaining", "Retry-After"));
        cors.setAllowCredentials(false);                       // bearer tokens, not cookies
        cors.setMaxAge(Duration.ofHours(1));                   // cache preflight results

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();  // reactive variant
        source.registerCorsConfiguration("/api/**", cors);
        return source;
    }
}

@ConfigurationProperties("shopsphere.cors")
record CorsProperties(List<String> allowedOrigins) { }
```

```yaml
# config-repo/api-gateway.yml
shopsphere:
  cors:
    allowed-origins:
      - https://shop.example.com
      - https://admin.shop.example.com
---
spring:
  config:
    activate:
      on-profile: dev
shopsphere:
  cors:
    allowed-origins:
      - http://localhost:3000
      - http://localhost:5173
```

Use the reactive `org.springframework.web.cors.reactive.UrlBasedCorsConfigurationSource`, not the servlet one.

**Without Spring Security**, the gateway's own property-based configuration works:

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          globalcors:
            add-to-simple-url-handler-mapping: true      # also answer preflights that match no route
            cors-configurations:
              '[/api/**]':
                allowed-origins: "https://shop.example.com"
                allowed-methods: GET,POST,PUT,PATCH,DELETE,OPTIONS
                allowed-headers: Authorization,Content-Type
                max-age: 3600
```

Use one mechanism, not both.

### 15.3 Services must not add CORS headers

If Order Service also adds `Access-Control-Allow-Origin`, the response carries the header twice and browsers reject it. Remove CORS configuration from all services, and keep a safety net at the gateway:

```yaml
default-filters:
  - DedupeResponseHeader=Access-Control-Allow-Origin Access-Control-Allow-Credentials, RETAIN_FIRST
```

### 15.4 Rules for safe CORS

| Do | Do not |
| --- | --- |
| List exact origins per environment | `allowedOrigins("*")` with credentials (forbidden by browsers, and Spring rejects it) |
| Use `allowedOriginPatterns` only for controlled wildcards like `https://*.shop.example.com` | Reflect the request's `Origin` back blindly |
| Expose only headers clients need | Expose internal headers |
| Set `maxAge` to reduce preflights | Forget that preflights count toward rate limits |

### Common mistakes

- Preflight blocked with 401 because security runs before CORS handling.
- CORS configured in the gateway and in services, producing duplicate headers.
- Wildcard origins in production.
- Testing CORS with curl and concluding it works; only a browser enforces it.

### Exercises

1. Serve a static page from `http://localhost:3000` that calls `POST /api/v1/orders` with a token. Make it fail, then fix it with the configuration above.
2. Add a CORS header in Order Service and observe the duplicate-header error in the browser console. Then add `DedupeResponseHeader`.
3. Inspect a preflight with the browser's network tab and match each response header to your configuration.

### Key takeaways

- CORS is browser-enforced permission for cross-origin reads; preflights ask before the real request.
- Configure it once, at the gateway, through Spring Security so preflights are answered before authentication.
- Exact origins per environment, no CORS in services, deduplicate as a safety net.

---

# Part V: Traffic protection

## 16. Rate Limiting with Redis

**Learning objectives**

- Explain why gateways rate-limit and how the token bucket algorithm works.
- Configure the Redis rate limiter per route with user, IP and API-key keys.
- Understand its behavior when Redis fails, and its response headers.

### 16.1 Why rate limit

| Threat or problem | Example | What the limit protects |
| --- | --- | --- |
| Abuse | Credential stuffing against `/auth/login` | Accounts and User Service |
| Scraping | A bot downloading the whole catalog every minute | Product Service and database |
| Accidents | A buggy mobile release retrying in a tight loop | Every service behind the gateway |
| Fairness | One partner consuming all capacity | Other partners |
| Cost | Calls that trigger paid third-party APIs | The budget |

### 16.2 Token bucket

Each key (a user, an IP, an API key) has a bucket of tokens.

```mermaid
flowchart LR
    R[Refill: replenishRate tokens per second] --> B[(Bucket<br/>max = burstCapacity)]
    Q[Request costs requestedTokens] --> D{Enough tokens?}
    B --> D
    D -->|yes: take tokens| A[Forward request<br/>X-RateLimit-Remaining]
    D -->|no| X[429 Too Many Requests]
```

| Parameter | Meaning | ShopSphere example |
| --- | --- | --- |
| `replenishRate` | Tokens added per second: the sustained rate | 10 |
| `burstCapacity` | Bucket size: the largest burst allowed | 20 |
| `requestedTokens` | Cost of one request | 1 (or more for expensive endpoints) |

For a limit below one request per second, use cost: `replenishRate=1`, `requestedTokens=60`, `burstCapacity=60` allows one request per minute.

Spring Cloud Gateway runs the bucket logic as a **Lua script inside Redis**, so the check-and-decrement is atomic, and all gateway instances share one bucket per key. An in-memory limiter would give each instance its own bucket, effectively multiplying the limit by the instance count.

### 16.3 Setup

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-redis-reactive</artifactId>
</dependency>
```

```yaml
spring:
  data:
    redis:
      host: ${REDIS_HOST:localhost}
      port: 6379
      password: ${REDIS_PASSWORD:}
      timeout: 500ms
```

### 16.4 Key resolvers

The key decides **whose** bucket a request uses.

```java
package com.shopsphere.gateway.ratelimit;

@Configuration
public class RateLimitConfig {

    @Bean
    @Primary
    KeyResolver userKeyResolver() {                                           // authenticated routes
        return exchange -> exchange.getPrincipal()
                .map(p -> "user:" + p.getName());
        // an empty Mono (anonymous) means "no key": rejected when deny-empty-key is true
    }

    @Bean
    KeyResolver ipKeyResolver() {                                             // public routes
        return exchange -> Mono.just("ip:" + clientIp(exchange));
    }

    @Bean
    KeyResolver partnerKeyResolver() {                                        // partner routes
        return exchange -> Mono.justOrEmpty(exchange.getRequest().getHeaders().getFirst("X-Partner-Id"))
                .map(id -> "partner:" + id);
    }

    private static String clientIp(ServerWebExchange exchange) {
        // With trusted-proxies configured (section 26), the gateway resolves the real client address.
        InetSocketAddress remote = exchange.getRequest().getRemoteAddress();
        return remote != null ? remote.getAddress().getHostAddress() : "unknown";
    }
}
```

Never take the client IP from a raw `X-Forwarded-For` header without validating which proxies added it. A client can send any value and give itself a fresh bucket on every request.

### 16.5 Per-route limits

```yaml
routes:
  - id: auth
    uri: lb://user-service
    predicates:
      - Path=/api/v1/auth/**
    filters:
      - name: RequestRateLimiter
        args:
          key-resolver: "#{@ipKeyResolver}"
          redis-rate-limiter.replenishRate: 1          # 5 login attempts, then 1 per second
          redis-rate-limiter.burstCapacity: 5
          redis-rate-limiter.requestedTokens: 1

  - id: products
    uri: lb://product-service
    predicates:
      - Path=/api/v1/products/**
      - Method=GET,HEAD
    filters:
      - name: RequestRateLimiter
        args:
          key-resolver: "#{@ipKeyResolver}"
          redis-rate-limiter.replenishRate: 50
          redis-rate-limiter.burstCapacity: 100

  - id: orders
    uri: lb://order-service
    predicates:
      - Path=/api/v1/orders/**
    filters:
      - name: RequestRateLimiter
        args:
          key-resolver: "#{@userKeyResolver}"
          redis-rate-limiter.replenishRate: 5
          redis-rate-limiter.burstCapacity: 10
          redis-rate-limiter.requestedTokens: 1
```

`#{@ipKeyResolver}` is a SpEL reference to the bean by name.

Global behavior:

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          filter:
            request-rate-limiter:
              deny-empty-key: true          # no key -> reject
              empty-key-status-code: 403
```

### 16.6 Responses and headers

Allowed responses carry:

| Header | Meaning |
| --- | --- |
| `X-RateLimit-Remaining` | Tokens left in the bucket |
| `X-RateLimit-Replenish-Rate` | Configured refill rate |
| `X-RateLimit-Burst-Capacity` | Configured bucket size |
| `X-RateLimit-Requested-Tokens` | Cost of this request |

Rejected requests get **429 Too Many Requests** with an empty body. Section 20 shows how to return a Problem Details body with `Retry-After`. Expose `X-RateLimit-Remaining` through CORS (section 15) so web clients can back off gracefully.

### 16.7 When Redis is down

The Redis rate limiter **fails open**: if Redis cannot be reached, it logs an error and allows the request. That keeps the shop online during a Redis outage, at the cost of no protection during it. Monitor Redis, and alert when rate-limiter errors appear in the gateway logs. If failing closed is required (for example on a paid partner API), write a custom `RateLimiter` that denies on error.

### 16.8 Layered limits

Rate limiting at the gateway handles per-client fairness. It does not replace:

- **Edge protection** (CDN or WAF) against large distributed floods that would overwhelm the gateway itself.
- **Service-side concurrency limits** (bulkheads) that protect a service from total load regardless of who sends it.

### Common mistakes

- In-memory limits with multiple gateway instances.
- Keying on a spoofable `X-Forwarded-For`.
- One global limit for everything: login, catalog and checkout have very different patterns.
- Not exposing rate-limit headers, so clients cannot back off.
- Assuming failures are impossible because the limiter "never blocked anything": check it fails open.

### Exercises

1. Run Redis in Docker, add the three limits, and send 30 login attempts in a loop. Count 200s and 429s.
2. Run two gateway instances and confirm the limit is shared, by checking `X-RateLimit-Remaining` across both.
3. Stop Redis and send requests. Confirm they pass and find the error in the logs.
4. Inspect Redis keys while limiting (`redis-cli --scan --pattern 'request_rate_limiter*'`).

### Key takeaways

- Token buckets allow bursts up to `burstCapacity` and a sustained `replenishRate`.
- Redis with an atomic Lua script gives limits shared across all gateway instances.
- Choose the key per route: IP for public, user for authenticated, partner ID for partners. The limiter fails open.

---

## 17. Circuit Breaker with Resilience4j

**Learning objectives**

- Explain why a gateway needs circuit breakers and how their states work.
- Configure the `CircuitBreaker` filter with Resilience4j per route.
- Understand the interplay with Resilience4j's time limiter.
- Monitor circuit breaker state.

### 17.1 Why at the gateway

When Order Service becomes slow, every request to it holds a gateway connection and memory until it times out. Clients retry. Load rises. Soon the gateway itself struggles, and with it the product catalog, login, everything. A circuit breaker notices the failure rate and **stops sending requests to the failing service for a while**, failing fast instead.

### 17.2 States

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure or slow-call rate above threshold<br/>within the sliding window
    Open --> HalfOpen: wait-duration-in-open-state elapsed
    HalfOpen --> Closed: trial calls succeed
    HalfOpen --> Open: trial calls fail
    note right of Open
        Requests fail immediately
        (or go to the fallback)
    end note
```

### 17.3 Setup

```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-circuitbreaker-reactor-resilience4j</artifactId>
</dependency>
```

Use the **reactor** variant in the WebFlux gateway.

```yaml
routes:
  - id: orders
    uri: lb://order-service
    predicates:
      - Path=/api/v1/orders/**
    filters:
      - name: CircuitBreaker
        args:
          name: ordersCB                          # Resilience4j instance name
          fallbackUri: forward:/fallback/orders   # section 19
          statusCodes:                            # also count these responses as failures
            - 500
            - 502
            - 503
            - 504
```

Without `statusCodes`, only exceptions (connection refused, timeouts) count as failures. A downstream that returns 503 quickly would never open the circuit.

```yaml
resilience4j:
  circuitbreaker:
    configs:
      default:
        sliding-window-type: COUNT_BASED
        sliding-window-size: 20
        minimum-number-of-calls: 10            # do not judge on fewer calls
        failure-rate-threshold: 50             # percent
        slow-call-duration-threshold: 3s
        slow-call-rate-threshold: 80           # open if 80% of calls are slower than 3 s
        wait-duration-in-open-state: 15s
        permitted-number-of-calls-in-half-open-state: 5
        automatic-transition-from-open-to-half-open-enabled: true
        record-exceptions:
          - java.io.IOException
          - java.util.concurrent.TimeoutException
          - org.springframework.cloud.gateway.support.TimeoutException
    instances:
      ordersCB:
        base-config: default
        wait-duration-in-open-state: 30s
      productsCB:
        base-config: default
  timelimiter:
    configs:
      default:
        timeout-duration: 5s
    instances:
      ordersCB:
        timeout-duration: 10s                  # checkout is allowed to be slower
      productsCB:
        timeout-duration: 2s
```

### 17.4 The time limiter trap

The gateway's circuit breaker runs every call under a Resilience4j **TimeLimiter**, whose default timeout is **1 second**. Without configuring it, any request slower than 1 s is cancelled and counted as a failure, regardless of the route's response timeout. Symptoms: legitimate slow requests (a large order, a report) fail with 504 and the circuit opens under normal load.

Always set `resilience4j.timelimiter` for each circuit breaker instance, and keep it consistent with the route's response timeout (section 18). When both apply, the shorter one wins.

### 17.5 What counts, what does not

| Outcome | Counts as failure? |
| --- | --- |
| Connection refused, reset, DNS failure | Yes (exception) |
| Timeout | Yes |
| 5xx listed in `statusCodes` | Yes |
| 4xx (validation errors, not found, out of stock 409) | **No**: the service is healthy, the request was bad |
| Slow success above `slow-call-duration-threshold` | Counted toward the slow-call rate |

Never add 4xx codes to `statusCodes`. A wave of bad client requests would open the circuit for everyone.

### 17.6 Monitoring

With Actuator and Micrometer, circuit breaker state and call counts are exported automatically:

| Metric | Use |
| --- | --- |
| `resilience4j_circuitbreaker_state{name="ordersCB",state="open"}` | 1 when open; alert on it |
| `resilience4j_circuitbreaker_calls_seconds_count{kind="failed"}` | Failure rate |
| `resilience4j_circuitbreaker_not_permitted_calls_total` | Requests rejected while open |
| `resilience4j_circuitbreaker_failure_rate` | Current failure percentage |

Expose the `circuitbreakers` Actuator endpoint internally to see live state during incidents.

### Common mistakes

- Not configuring the time limiter: 1-second default timeouts.
- `statusCodes` missing, so fast 5xx responses never open the circuit.
- One circuit breaker for all routes: a Product outage blocks orders.
- Counting 4xx as failures.
- The servlet Resilience4j starter in a reactive gateway.

### Exercises

1. Add circuit breakers to `orders` and `products`. Stop Order Service, send 30 requests, and watch the state change in `/actuator/circuitbreakers`.
2. Add a 2-second sleep in Product Service and observe the slow-call rate open the circuit.
3. Remove the time limiter configuration, add a 1.5-second sleep, and observe the failures.
4. Chart `resilience4j_circuitbreaker_state` in Grafana.

### Key takeaways

- A circuit breaker fails fast for an unhealthy route, protecting the gateway and the service.
- Configure one breaker per route, count 5xx with `statusCodes`, never 4xx.
- Always configure the TimeLimiter, which otherwise cancels calls after 1 second.

---

## 18. Retry and Timeout Mechanisms

**Learning objectives**

- Configure connect and response timeouts globally and per route.
- Configure the `Retry` filter safely, with backoff and idempotency in mind.
- Align timeouts across client, gateway, circuit breaker and service.

### 18.1 Timeouts

Two timeouts apply to every downstream call:

| Timeout | Covers | Global property | Per-route metadata |
| --- | --- | --- | --- |
| Connect | Establishing the TCP connection | `spring.cloud.gateway.server.webflux.httpclient.connect-timeout` (ms) | `connect-timeout` (ms) |
| Response | From sending the request until the response arrives | `spring.cloud.gateway.server.webflux.httpclient.response-timeout` (duration) | `response-timeout` (ms; `-1` disables) |

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          httpclient:
            connect-timeout: 1000
            response-timeout: 5s
          routes:
            - id: orders
              uri: lb://order-service
              predicates:
                - Path=/api/v1/orders/**
              metadata:
                response-timeout: 10000        # checkout runs a saga: allow 10 s
                connect-timeout: 1000
            - id: products
              uri: lb://product-service
              predicates:
                - Path=/api/v1/products/**
              metadata:
                response-timeout: 2000
```

A response timeout produces **504 Gateway Timeout**. A connect failure produces 502 or 503.

### 18.2 Aligning timeouts

Timeouts must shrink as you go deeper, or outer layers give up while inner ones are still working:

```mermaid
flowchart LR
    C["Client<br/>timeout 15 s"] --> G["Gateway route orders<br/>response 10 s, TimeLimiter 10 s"]
    G --> O["Order Service<br/>HTTP client timeouts 2-3 s per call"]
    O --> P["Payment Service<br/>gateway call 2 s"]
```

| Layer | ShopSphere value | Rule |
| --- | --- | --- |
| Client (web/mobile) | 15 s | Longer than the gateway |
| Gateway route response timeout | 10 s | Longer than the service's worst normal case |
| Resilience4j TimeLimiter | 10 s | Equal to the route timeout |
| Order Service downstream calls | 2 to 3 s each | Shorter, so Order can compensate and answer before the gateway gives up |

### 18.3 The Retry filter

```yaml
- id: products
  uri: lb://product-service
  predicates:
    - Path=/api/v1/products/**
    - Method=GET,HEAD
  filters:
    - name: Retry
      args:
        retries: 2                                  # up to 3 attempts in total
        methods: GET,HEAD                           # idempotent only
        series: SERVER_ERROR                        # retry on 5xx...
        statuses: BAD_GATEWAY,SERVICE_UNAVAILABLE   # ...or only these
        exceptions: java.io.IOException, java.util.concurrent.TimeoutException
        backoff:
          firstBackoff: 50ms
          maxBackoff: 500ms
          factor: 2
          basedOnPreviousValue: false
```

| Argument | Default | Meaning |
| --- | --- | --- |
| `retries` | 3 | Retries after the first attempt |
| `methods` | `GET` | Methods eligible for retry |
| `series` | `SERVER_ERROR` | Status series that trigger a retry |
| `statuses` | none | Specific statuses that trigger a retry |
| `exceptions` | `IOException`, `TimeoutException` | Exceptions that trigger a retry |
| `backoff` | disabled | Exponential delay between attempts |

Because a retry re-runs the filter chain including load balancing, the next attempt usually goes to a **different instance**, which is what makes gateway retries effective after an instance crash.

### 18.4 Retry safely

- **Only idempotent requests.** Retrying `POST /orders` after a timeout can create two orders if the first one actually succeeded. ShopSphere's Order API accepts an `Idempotency-Key` header; only with such a key is retrying a POST safe, and then it is better done by the client, which knows the key.
- **Backoff.** Immediate retries hit a struggling service again at the worst moment.
- **Retry budget.** Retries multiply load. Three retries at the gateway plus three in Order Service is up to 16 calls for one click. Retry at one layer per hop, with small counts.
- **Retry inside the circuit breaker, not around it.** Filter order matters: with `CircuitBreaker` listed before `Retry`, the breaker sees one call that internally retried; when the breaker is open, no retries happen at all.

```yaml
filters:
  - name: CircuitBreaker
    args: { name: productsCB, fallbackUri: forward:/fallback/products }
  - name: Retry
    args: { retries: 2, methods: GET, backoff: { firstBackoff: 50ms, maxBackoff: 500ms, factor: 2 } }
```

- **Response timeout per attempt.** Each attempt gets the route's response timeout, but the TimeLimiter covers the whole circuit-breaker call including retries. Size it for all attempts, or keep retries few and fast.

### Common mistakes

- Retrying POST, PUT or PATCH without idempotency keys.
- No backoff.
- Retries at every layer.
- Retries outside the circuit breaker, so an open circuit still sees retried calls.
- A TimeLimiter shorter than retries plus backoff, cancelling the retry sequence.

### Exercises

1. Configure per-route timeouts and confirm a 504 for a request that exceeds the products timeout.
2. Kill one of three Product instances abruptly and send requests with and without the Retry filter. Compare error counts.
3. Add Retry to `POST /orders` with a payment step that times out after succeeding, and observe duplicate orders. Then remove it.

### Key takeaways

- Set connect and response timeouts globally, and override per route with metadata.
- Timeouts shrink with depth: client > gateway > service > its dependencies.
- Retry only idempotent requests, with backoff, at one layer, inside the circuit breaker.

---

## 19. Fallback Mechanisms

**Learning objectives**

- Route circuit-breaker failures to fallback handlers inside the gateway.
- Return honest degraded responses, cached data, or alternative routes.
- Pass failure details to fallbacks.

### 19.1 What a fallback should do

A fallback is what the client receives when a route is unavailable. It must be honest.

| Route | Good fallback | Bad fallback |
| --- | --- | --- |
| `GET /products/{sku}` | Cached product data, marked stale | An empty product |
| `GET /products` (listing) | Cached listing or a curated static list | `[]`, which looks like "no products" |
| `POST /orders` | **503** with `Retry-After` and a clear message | 200 with a fake order ID |
| `GET /orders` (history) | 503 with a message to try later | An empty history, which alarms customers |

Never pretend a write succeeded.

### 19.2 A fallback controller in the gateway

```java
package com.shopsphere.gateway.fallback;

@RestController
@RequestMapping("/fallback")
public class FallbackController {

    private static final Logger log = LoggerFactory.getLogger(FallbackController.class);

    private final ProductCache productCache;          // reactive Redis cache of recent product responses

    public FallbackController(ProductCache productCache) {
        this.productCache = productCache;
    }

    @RequestMapping("/orders")
    public Mono<ResponseEntity<ProblemDetail>> orders(ServerWebExchange exchange) {
        Throwable cause = exchange.getAttribute(ServerWebExchangeUtils.CIRCUITBREAKER_EXECUTION_EXCEPTION_ATTR);
        log.warn("Orders fallback: {}", cause != null ? cause.toString() : "circuit open");
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.SERVICE_UNAVAILABLE,
                "Checkout is temporarily unavailable. Your card has not been charged. Please try again shortly.");
        problem.setTitle("Service temporarily unavailable");
        return Mono.just(ResponseEntity.status(HttpStatus.SERVICE_UNAVAILABLE)
                .header(HttpHeaders.RETRY_AFTER, "30")
                .contentType(MediaType.APPLICATION_PROBLEM_JSON)
                .body(problem));
    }

    @GetMapping("/products/{sku}")
    public Mono<ResponseEntity<String>> product(@PathVariable String sku) {
        return productCache.get(sku)
                .map(json -> ResponseEntity.ok()
                        .header("X-Served-From", "cache")
                        .header(HttpHeaders.WARNING, "110 - \"Response is stale\"")
                        .contentType(MediaType.APPLICATION_JSON)
                        .body(json))
                .defaultIfEmpty(ResponseEntity.status(HttpStatus.SERVICE_UNAVAILABLE).build());
    }
}
```

The `/orders` message says the card was **not charged**. That is only true because the circuit breaker short-circuits before the request reaches Order Service, or the request failed to connect. If a request timed out **after** reaching Order Service, the outcome is unknown; in that case the message must not promise anything. Use the cause attribute to tell the cases apart: `CallNotPermittedException` (circuit open) or a connect failure means "not processed"; a timeout means "unknown".

Make sure security permits `/fallback/**` (section 13.2 does), because the forwarded request passes through the handler again.

`forward:/fallback/products` forwards to the same path for all products. To keep the SKU, use the route's path variable: `fallbackUri: forward:/fallback/products/{segment}` with `Path=/api/v1/products/{segment}`. Gateway versions differ in template support; test it on yours.

### 19.3 Fallback to another route

The fallback URI can point to a route instead of a controller, for example a read replica deployment or a static content service:

```yaml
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
    - name: FallbackHeaders                   # adds exception type and message headers
      args:
        executionExceptionTypeHeaderName: X-Fallback-Exception
```

`FallbackHeaders` passes the failure reason to the fallback service, which can log or vary its response.

### 19.4 Caching for fallbacks

A fallback cache must be filled while things are healthy. Options:

- **`LocalResponseCache` filter**: caches GET responses in gateway memory for a short time; simple, per instance.
- **Write-through on success**: a filter that stores successful product responses in Redis with a TTL, read by the fallback controller.
- **Upstream caching**: a CDN in front of public product GETs often removes the need for gateway fallbacks entirely.

### Common mistakes

- Returning 200 with empty or fake data for writes or listings.
- Promising "not charged" when the request may have been processed.
- Fallback endpoints blocked by security.
- Fallbacks that call the same failing service.

### Exercises

1. Implement the orders and products fallbacks. Stop Order Service and confirm a 503 with `Retry-After`.
2. Fill a Redis product cache on successful responses, stop Product Service, and confirm stale responses are served with `X-Served-From: cache`.
3. Distinguish circuit-open from timeout in the orders fallback and return different messages.

### Key takeaways

- Fallbacks give clients a deliberate, honest degraded response.
- Reads can fall back to cached or alternative data; writes return 503 with `Retry-After`.
- Use the execution exception to know whether the request reached the service.

---

## 20. Custom Error Handling

**Learning objectives**

- Know which errors the gateway produces and their default responses.
- Replace them with consistent Problem Details JSON including a correlation ID.
- Map gateway, network and resilience exceptions to correct status codes.

### 20.1 Errors the gateway produces

| Situation | Default status | Typical cause |
| --- | --- | --- |
| No route matches | 404 | Wrong path or method; internal API requested |
| No instances for `lb://` service | 503 | All instances down or not registered yet |
| Connection refused or reset | 502 or 500 | Instance died; stale registry |
| Response timeout | 504 | Slow downstream |
| Circuit open, no fallback | 503 | Failing downstream |
| Rate limited | 429 | Too many requests |
| Body or header too large | 413 / 431 | `RequestSize` / `RequestHeaderSize` |
| Not authenticated / not authorized | 401 / 403 | Section 13 |

Out of the box, WebFlux renders these with its default error attributes (timestamp, path, status, error, requestId), and some (429, 413) have empty bodies. Clients then deal with a different error shape from the gateway than from services, which already return Problem Details.

### 20.2 A global error handler

```java
package com.shopsphere.gateway.error;

@Component
@Order(-2)                                       // before Boot's DefaultErrorWebExceptionHandler (order -1)
public class GatewayErrorHandler implements ErrorWebExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(GatewayErrorHandler.class);
    private final ObjectMapper mapper;

    public GatewayErrorHandler(ObjectMapper mapper) { this.mapper = mapper; }

    @Override
    public Mono<Void> handle(ServerWebExchange exchange, Throwable ex) {
        ServerHttpResponse response = exchange.getResponse();
        if (response.isCommitted()) {
            return Mono.error(ex);                                   // too late to change anything
        }

        HttpStatus status = resolveStatus(ex);
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(status, publicMessage(status));
        problem.setInstance(URI.create(exchange.getRequest().getPath().value()));
        Route route = exchange.getAttribute(ServerWebExchangeUtils.GATEWAY_ROUTE_ATTR);
        if (route != null) problem.setProperty("route", route.getId());
        String correlationId = exchange.getRequest().getHeaders().getFirst("X-Correlation-Id");
        if (correlationId != null) problem.setProperty("correlationId", correlationId);

        if (status.is5xxServerError()) {
            log.warn("Gateway error {} on {}: {}", status.value(),
                    exchange.getRequest().getPath(), ex.toString());
        }

        response.setStatusCode(status);
        response.getHeaders().setContentType(MediaType.APPLICATION_PROBLEM_JSON);
        if (status == HttpStatus.SERVICE_UNAVAILABLE) {
            response.getHeaders().set(HttpHeaders.RETRY_AFTER, "10");
        }
        byte[] body = mapper.writeValueAsBytes(problem);
        return response.writeWith(Mono.just(response.bufferFactory().wrap(body)));
    }

    private HttpStatus resolveStatus(Throwable ex) {
        if (ex instanceof ResponseStatusException rse) return HttpStatus.valueOf(rse.getStatusCode().value());
        if (ex instanceof org.springframework.cloud.gateway.support.NotFoundException) return HttpStatus.SERVICE_UNAVAILABLE;
        if (ex instanceof io.github.resilience4j.circuitbreaker.CallNotPermittedException) return HttpStatus.SERVICE_UNAVAILABLE;
        if (ex instanceof java.util.concurrent.TimeoutException
                || ex instanceof org.springframework.cloud.gateway.support.TimeoutException) return HttpStatus.GATEWAY_TIMEOUT;
        if (ex instanceof java.net.ConnectException
                || ex instanceof io.netty.channel.ConnectTimeoutException) return HttpStatus.BAD_GATEWAY;
        return HttpStatus.INTERNAL_SERVER_ERROR;
    }

    private String publicMessage(HttpStatus status) {
        return switch (status) {
            case NOT_FOUND -> "No API resource matches this path and method";
            case SERVICE_UNAVAILABLE -> "The service is temporarily unavailable. Please retry shortly.";
            case GATEWAY_TIMEOUT -> "The service did not respond in time";
            case BAD_GATEWAY -> "The service could not be reached";
            case PAYLOAD_TOO_LARGE -> "The request body is too large";
            default -> status.getReasonPhrase();
        };
    }
}
```

Points to note:

- **`@Order(-2)`** puts it ahead of Boot's default handler.
- **Committed responses** cannot be rewritten; return the error and let the connection close.
- **Public messages are generic.** Internal hostnames, IPs and exception messages stay in logs.
- The gateway's `NotFoundException` means "no instance found" and maps to 503, not 404. A missing route arrives as a `ResponseStatusException` with 404.

### 20.3 Statuses set without an exception

Some filters set the status directly instead of throwing: the rate limiter sets 429, `RequestSize` sets 413. To give those a body, add a small global filter that decorates responses before commit:

```java
@Component
public class EmptyErrorBodyFilter implements GlobalFilter, Ordered {

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        ServerHttpResponse original = exchange.getResponse();
        ServerHttpResponseDecorator decorated = new ServerHttpResponseDecorator(original) {
            @Override
            public Mono<Void> setComplete() {                       // called when a filter ends the response without a body
                HttpStatusCode status = getStatusCode();
                if (status != null && status.value() == 429) {
                    getHeaders().setContentType(MediaType.APPLICATION_PROBLEM_JSON);
                    getHeaders().set(HttpHeaders.RETRY_AFTER, "1");
                    byte[] body = """
                        {"type":"about:blank","title":"Too Many Requests","status":429,\
                        "detail":"Rate limit exceeded. Slow down and retry after the indicated delay."}"""
                        .getBytes(StandardCharsets.UTF_8);
                    return writeWith(Mono.just(bufferFactory().wrap(body)));
                }
                return super.setComplete();
            }
        };
        return chain.filter(exchange.mutate().response(decorated).build());
    }

    @Override
    public int getOrder() { return -3; }              // wraps the response before the rate limiter runs
}
```

### 20.4 Downstream errors

Errors returned by services (400, 409, 500 with Problem Details) pass through the gateway unchanged by default, which is what you want: services own their error content. Only intervene to strip internal detail if a legacy service leaks stack traces, using `ModifyResponseBody` on that route (section 21) or, better, fixing the service.

### Common mistakes

- Handler ordered after Boot's default, so it never runs.
- Exception messages or internal URLs in error bodies.
- Mapping "no instance" to 404, which tells clients the resource does not exist.
- Rewriting healthy downstream error responses into generic gateway errors, losing useful validation messages.

### Exercises

1. Implement `GatewayErrorHandler` and trigger each status: unknown path, all instances stopped, timeout, circuit open.
2. Add the 429 body filter and verify the response with a burst of login attempts.
3. Compare the shape of a gateway 503 with a service's 409 and confirm both are Problem Details.

### Key takeaways

- The gateway creates its own errors: 404, 429, 502, 503, 504.
- A single `ErrorWebExceptionHandler` at order -2 returns consistent Problem Details with a correlation ID.
- Map exceptions to the right status, keep messages generic, and let downstream errors pass through.

---

# Part VI: Shaping the API

## 21. Request and Response Modification

**Learning objectives**

- Modify headers, query parameters and paths declaratively.
- Transform request and response bodies with the Java DSL, understanding the cost.
- Read a request body in a custom filter, and cache responses.

### 21.1 Declarative changes

Most modifications need no code:

```yaml
- id: products
  uri: lb://product-service
  predicates:
    - Path=/api/v1/products/**
    - Method=GET,HEAD
  filters:
    - AddRequestParameter=channel, web                       # tell the service where traffic came from
    - MapRequestHeader=X-Request-Id, X-Correlation-Id         # accept a common alternative header name
    - RemoveRequestHeader=Cookie                              # catalog does not need cookies
    - RemoveResponseHeader=X-Internal-Node                    # do not leak topology
    - SetResponseHeader=Cache-Control, public, max-age=60     # let CDNs and browsers cache
    - RewriteResponseHeader=Location, http://product-service:8082, https://api.shop.example.com
```

`SetRequestHeader` always overwrites. To set a header only when the client did not send one, write a small filter (`exchange.getRequest().getHeaders().containsKey(...)`).

### 21.2 Modifying the request body

ShopSphere's old mobile app sends orders as `{"product":"KB-100","qty":2}`, while Order Service expects `{"sku":"KB-100","quantity":2}`. Translate at the edge for that one route while the app is phased out:

```java
@Bean
RouteLocator legacyOrderRoutes(RouteLocatorBuilder routes) {
    return routes.routes()
        .route("orders-legacy-mobile", r -> r
            .path("/api/v1/orders")
            .and().method(HttpMethod.POST)
            .and().header("X-App-Version", "3\\..*")
            .filters(f -> f.modifyRequestBody(
                    LegacyOrderRequest.class,                 // read the body as this type
                    PlaceOrderRequest.class,                  // write it as this type
                    MediaType.APPLICATION_JSON_VALUE,
                    (exchange, legacy) -> Mono.just(
                            new PlaceOrderRequest(legacy.userId(), legacy.product(), legacy.qty()))))
            .uri("lb://order-service"))
        .build();
}

record LegacyOrderRequest(Long userId, String product, int qty) { }
record PlaceOrderRequest(Long userId, String sku, int quantity) { }
```

The filter reads the whole body into memory, converts it with the configured codecs, applies the function, re-serializes it and fixes `Content-Length`.

### 21.3 Modifying the response body

Product Service returns `internalCost` for the admin console. The public catalog route must never show it:

```java
.route("products-public", r -> r
    .path("/api/v1/products/**")
    .and().method(HttpMethod.GET)
    .filters(f -> f.modifyResponseBody(
            Map.class, Map.class,
            (exchange, body) -> {
                if (body != null) {
                    body.remove("internalCost");
                    body.remove("supplierId");
                }
                return Mono.justOrEmpty(body);
            }))
    .uri("lb://product-service"))
```

This works, and it is the wrong long-term fix: the field should not leave Product Service on a public endpoint. Use response rewriting as a **temporary shield** while the service is fixed.

### 21.4 Body modification costs

| Concern | Detail |
| --- | --- |
| Memory | The full body is buffered. Large uploads or downloads can exhaust memory. Limit with `spring.codec.max-in-memory-size` (default 256 KB) and `RequestSize`. |
| Latency | Nothing streams to the client until the whole downstream response is read and rewritten. |
| CPU | Parse and serialize on every request. |
| Correctness | Compressed responses must be decompressed first; streaming (server-sent events) cannot be rewritten this way. |

Rewrite bodies only on small JSON payloads, on specific routes, and plan to remove the rewrite.

### 21.5 Reading the body in a custom filter

A request body is a stream that can be read only once. To inspect it, for example to verify a webhook signature from a payment provider, cache it first:

```yaml
- id: payment-webhooks
  uri: lb://payment-service
  predicates:
    - Path=/webhooks/payments
  filters:
    - name: CacheRequestBody
      args:
        bodyClass: java.lang.String
    - WebhookSignature=X-Provider-Signature
```

```java
// inside WebhookSignatureGatewayFilterFactory.apply(...)
return (exchange, chain) -> {
    String body = exchange.getAttribute(ServerWebExchangeUtils.CACHED_REQUEST_BODY_ATTR);
    String signature = exchange.getRequest().getHeaders().getFirst(config.getHeader());
    if (body == null || signature == null || !verifier.isValid(body, signature)) {   // HMAC, constant-time compare
        exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
        return exchange.getResponse().setComplete();
    }
    return chain.filter(exchange);
};
```

### 21.6 Response caching

For public, frequently requested GETs, the `LocalResponseCache` filter caches responses in each gateway instance's memory:

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          filter:
            local-response-cache:
              enabled: true
              size: 50MB
              time-to-live: 30s
          routes:
            - id: products
              # ...
              filters:
                - LocalResponseCache=30s,20MB
```

It respects `Cache-Control` from the service, never caches responses to authenticated requests by default, and requires Caffeine. A CDN in front of the gateway is usually a better place for public caching.

### Common mistakes

- `ModifyResponseBody` on large or streamed responses.
- Using the gateway to hide fields permanently instead of fixing the service.
- Reading the request body twice without `CacheRequestBody`.
- Caching personalized responses.

### Exercises

1. Implement the legacy order translation and test with an old-format request.
2. Strip `internalCost` from public product responses, then fix Product Service and remove the rewrite.
3. Implement HMAC webhook verification with `CacheRequestBody`.

### Key takeaways

- Header, parameter and path changes are declarative and cheap.
- Body rewriting buffers everything; use it sparingly and temporarily.
- Cache request bodies before reading them; cache only public responses.

---

## 22. API Versioning

**Learning objectives**

- Compare versioning strategies and choose one for ShopSphere.
- Route versions at the gateway, including to separate deployments.
- Deprecate and sunset old versions with standard headers.

### 22.1 When you need a new version

Most API changes should not need one. Adding an optional field or a new endpoint is backward compatible, as long as clients ignore unknown fields (the tolerant reader from the microservices guide). A new version is needed only for **breaking changes**: removing or renaming fields, changing types or meanings, changing required inputs.

### 22.2 Strategies

| Strategy | Example | Pros | Cons |
| --- | --- | --- | --- |
| URI path | `/api/v2/orders` | Visible, cacheable, trivially routable, easy to test in a browser | Version is part of the resource URI |
| Header | `X-API-Version: 2` | Clean URIs | Invisible in links; caches need `Vary` |
| Media type | `Accept: application/vnd.shopsphere.order.v2+json` | Fine-grained per representation | Most complex for clients and tooling |
| Query parameter | `/api/orders?version=2` | Simple | Easy to omit; muddles caching |

ShopSphere uses **URI path versioning** for public APIs: it is the easiest for clients, CDNs and the gateway.

### 22.3 Routing versions

**Same service, both versions.** The service exposes `/api/v1/...` and `/api/v2/...`; the gateway routes both paths to it. Nothing special is needed. Spring Framework 7 also adds first-class API versioning support in controllers, letting one handler mapping declare which versions it serves.

**Separate deployments.** Version 2 of Order Service is a new deployment while v1 still runs:

```yaml
- id: orders-v1
  uri: lb://order-service
  predicates:
    - Path=/api/v1/orders/**
  filters:
    - AddResponseHeader=Deprecation, @1767225600                        # RFC 9745: deprecated since 2026-01-01
    - AddResponseHeader=Sunset, Wed, 30 Jun 2027 23:59:59 GMT           # RFC 8594: removal date
    - AddResponseHeader=Link, <https://developer.shop.example.com/migrate-orders-v2>; rel="deprecation"
- id: orders-v2
  uri: lb://order-service-v2
  predicates:
    - Path=/api/v2/orders/**
```

**Header-based version selection on one public URL:**

```yaml
- id: orders-v2-by-header
  uri: lb://order-service-v2
  order: -1
  predicates:
    - Path=/api/orders/**
    - Header=X-API-Version, 2
  filters:
    - RewritePath=/api/orders/(?<rest>.*), /api/v2/orders/$\{rest}
- id: orders-default-v1
  uri: lb://order-service
  predicates:
    - Path=/api/orders/**
  filters:
    - RewritePath=/api/orders/(?<rest>.*), /api/v1/orders/$\{rest}
    - SetResponseHeader=Vary, X-API-Version
```

A request without the header gets v1, the default. Choose the default deliberately: defaulting to the latest version breaks every client that never set the header.

### 22.4 The lifecycle of a version

```mermaid
flowchart LR
    A["v2 released<br/>v1 still default"] --> B["v1 deprecated<br/>Deprecation + Sunset headers<br/>docs, emails to partners"]
    B --> C["Monitor v1 usage<br/>per client, per route"]
    C --> D{v1 traffic near zero<br/>or sunset date passed?}
    D -->|no| C
    D -->|yes| E["v1 returns 410 Gone<br/>for a period"]
    E --> F["v1 route and code removed"]
```

Measure before removing: the gateway's `spring_cloud_gateway_requests_seconds_count{routeId="orders-v1"}` tells you exactly how much v1 traffic remains (section 24). When the time comes, replace the v1 route with one that answers 410 Gone and a link to the migration guide, rather than letting it fall through to a 404.

### Common mistakes

- Creating a new version for additive changes.
- Defaulting header-based versioning to the newest version.
- Removing an old version without measuring its traffic.
- Versioning internal service-to-service APIs at the gateway; they do not pass through it.

### Exercises

1. Add `orders-v2` pointing at a copy of Order Service with a renamed field, and keep v1 working.
2. Add deprecation headers to v1 and check them with `curl -I`.
3. Build a Grafana panel of requests per route for v1 and v2.

### Key takeaways

- Version only for breaking changes; prefer additive evolution.
- Path versioning is the simplest for public APIs and easiest to route.
- Deprecate with `Deprecation`, `Sunset` and `Link` headers, measure usage, then retire with 410.

---

# Part VII: Operations

## 23. Request Logging and Correlation IDs

**Learning objectives**

- Produce one structured access-log line per request at the gateway.
- Create or validate a correlation ID at the edge and pass it downstream and back to the client.
- Handle MDC correctly in a reactive application.

### 23.1 The gateway is where the story starts

Every external request enters through the gateway, so it is the right place to:

- assign the identifier that every downstream log line will carry,
- write the authoritative access log of the public API (who called what, result, duration),
- return the identifier to the client so support can find the request.

### 23.2 A correlation ID filter

With distributed tracing enabled (section 25), the trace ID is the primary correlation ID. Many organizations still want a separate, client-visible request ID, for example to accept one from a partner. This filter does both jobs safely:

```java
package com.shopsphere.gateway.logging;

@Component
public class CorrelationIdGlobalFilter implements GlobalFilter, Ordered {

    public static final String HEADER = "X-Correlation-Id";
    public static final String ATTR = "shopsphere.correlationId";
    private static final Pattern VALID = Pattern.compile("[A-Za-z0-9-]{8,64}");

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String incoming = exchange.getRequest().getHeaders().getFirst(HEADER);
        String id = (incoming != null && VALID.matcher(incoming).matches())
                ? incoming
                : UUID.randomUUID().toString();                                  // 1

        exchange.getAttributes().put(ATTR, id);                                  // 2
        exchange.getResponse().beforeCommit(() -> {                              // 3
            exchange.getResponse().getHeaders().set(HEADER, id);
            return Mono.empty();
        });

        ServerHttpRequest request = exchange.getRequest().mutate()
                .headers(h -> h.set(HEADER, id))                                 // 4
                .build();
        return chain.filter(exchange.mutate().request(request).build());
    }

    @Override
    public int getOrder() {
        return Ordered.HIGHEST_PRECEDENCE;                                       // first in, last out
    }
}
```

1. Accept a well-formed incoming ID, otherwise generate one. Never accept arbitrary strings into logs.
2. Store it on the exchange for other filters and the error handler.
3. Return it to the client on every response, including errors.
4. Forward it, so the services' correlation filters (observability guide, section 7) reuse it.

Security's 401 and 403 responses are produced by a `WebFilter` before any gateway global filter runs, so they will not carry the header from this filter. If you need it on every response, implement the same logic as a `WebFilter` with a high precedence instead.

### 23.3 A structured access log

The `RequestTimingGlobalFilter` from section 8.3, extended with identity and correlation:

```java
@Component
public class AccessLogGlobalFilter implements GlobalFilter, Ordered {

    private static final Logger access = LoggerFactory.getLogger("ACCESS");

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        long start = System.nanoTime();
        return chain.filter(exchange).doFinally(signal -> {
            ServerHttpRequest req = exchange.getRequest();
            Route route = exchange.getAttribute(ServerWebExchangeUtils.GATEWAY_ROUTE_ATTR);
            URI target = exchange.getAttribute(ServerWebExchangeUtils.GATEWAY_REQUEST_URL_ATTR);
            HttpStatusCode status = exchange.getResponse().getStatusCode();
            exchange.getPrincipal().map(Principal::getName).defaultIfEmpty("anonymous")
                .subscribe(user -> access.atInfo()
                    .setMessage("request")
                    .addKeyValue("correlationId", exchange.getAttribute(CorrelationIdGlobalFilter.ATTR))
                    .addKeyValue("method", req.getMethod().name())
                    .addKeyValue("path", req.getPath().value())
                    .addKeyValue("route", route != null ? route.getId() : "none")
                    .addKeyValue("upstream", target != null ? target.getHost() + ":" + target.getPort() : "")
                    .addKeyValue("status", status != null ? status.value() : 0)
                    .addKeyValue("durationMs", (System.nanoTime() - start) / 1_000_000)
                    .addKeyValue("user", user)
                    .addKeyValue("clientIp", req.getRemoteAddress() != null
                            ? req.getRemoteAddress().getAddress().getHostAddress() : "")
                    .addKeyValue("userAgent", req.getHeaders().getFirst(HttpHeaders.USER_AGENT))
                    .addKeyValue("outcome", signal.toString())
                    .log());
        });
    }

    @Override
    public int getOrder() { return Ordered.HIGHEST_PRECEDENCE + 1; }
}
```

With `logging.structured.format.console=logstash`, each request becomes one JSON line, ready for Alloy and Loki (observability guide, sections 6 and 15):

```json
{"@timestamp":"2026-11-16T10:15:42.317Z","level":"INFO","logger_name":"ACCESS","message":"request","correlationId":"7f3a2c1e-...","method":"POST","path":"/api/v1/orders","route":"orders","upstream":"10.0.3.18:8084","status":201,"durationMs":412,"user":"42","clientIp":"203.0.113.7","traceId":"4bf92f3577b34da6a3ce929d0e0e4736","spanId":"00f067aa0ba902b7"}
```

**Never log** `Authorization` headers, cookies, API keys, or request and response bodies at the gateway. Bodies may contain passwords (login) and payment data.

Reactor Netty also has a built-in access log, enabled with the JVM flag `-Dreactor.netty.http.server.accessLogEnabled=true`. It is fast but knows nothing about routes or users; the filter above is more useful.

### 23.4 MDC in a reactive gateway

MDC is thread-local, and a reactive request hops between threads. Two consequences:

- Values you `MDC.put` in a filter are **not** reliably present in log lines written later on other threads.
- Micrometer Tracing can restore `traceId` and `spanId` into MDC for each operator when automatic context propagation is on:

```yaml
spring:
  reactor:
    context-propagation: auto
```

That is why the access log above passes the correlation ID explicitly as a key-value pair rather than relying on MDC, while `traceId` appears automatically through tracing. Keep custom per-request values as explicit fields or exchange attributes.

### Common mistakes

- Trusting any incoming correlation header value.
- Logging tokens, cookies or bodies.
- Relying on `MDC.put` in reactive filters.
- Logging only successes; `doFinally` catches errors and cancellations too.

### Exercises

1. Implement both filters, place an order, and find the gateway access line and the Order Service lines with the same correlation ID in Loki.
2. Send a malformed `X-Correlation-Id` (300 characters) and confirm a new one is generated.
3. Build a Loki query for the 10 slowest gateway requests in the last hour by `durationMs`.

### Key takeaways

- Create or validate the correlation ID at the edge, forward it, and return it to the client.
- Write one structured access-log line per request with route, status, duration, user and IDs.
- In reactive code, pass values explicitly; let tracing restore trace IDs into MDC.

---

## 24. API Gateway Monitoring with Prometheus and Grafana

**Learning objectives**

- Export gateway metrics: per-route requests, latency, errors, rate limiting, circuit breakers and connection pools.
- Build a gateway dashboard and alerts.
- Measure the latency the gateway adds.

### 24.1 Setup

```xml
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          metrics:
            enabled: true                    # per-route request metrics
          httpclient:
            pool:
              metrics: true                  # Reactor Netty connection pool metrics
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus,gateway,circuitbreakers
  metrics:
    tags:
      application: ${spring.application.name}
    distribution:
      percentiles-histogram:
        spring.cloud.gateway.requests: true
        http.server.requests: true
```

### 24.2 Gateway metrics

| Metric (Prometheus name) | Tags | Tells you |
| --- | --- | --- |
| `spring_cloud_gateway_requests_seconds_count`, `_sum`, `_bucket` | `routeId`, `routeUri`, `outcome`, `status`, `httpStatusCode`, `httpMethod` | Requests, latency and errors **per route**, including time spent downstream |
| `http_server_requests_seconds_*` | `uri`, `status`, `method` | All requests handled by the gateway, including 401s, 404s and 429s that never matched or passed a route |
| `resilience4j_circuitbreaker_state` | `name`, `state` | Which breakers are open |
| `resilience4j_circuitbreaker_not_permitted_calls_total` | `name` | Calls rejected by open breakers |
| `reactor_netty_connection_provider_active_connections`, `_pending_connections`, `_idle_connections` | `name`, `remote.address` | Outgoing pool usage per downstream |
| `jvm_*`, `process_cpu_usage`, `system_cpu_usage` | | Gateway resource usage |

Rate-limited requests appear as `status="429"` / `httpStatusCode="429"` on the request metrics.

### 24.3 Queries

| Question | PromQL |
| --- | --- |
| Requests per second per route | `sum by (routeId) (rate(spring_cloud_gateway_requests_seconds_count[5m]))` |
| 5xx ratio per route | `sum by (routeId) (rate(spring_cloud_gateway_requests_seconds_count{httpStatusCode=~"5.."}[5m])) / sum by (routeId) (rate(spring_cloud_gateway_requests_seconds_count[5m]))` |
| p95 latency per route | `histogram_quantile(0.95, sum by (routeId, le) (rate(spring_cloud_gateway_requests_seconds_bucket[5m])))` |
| Rate-limited requests per second, per route | `sum by (routeId) (rate(spring_cloud_gateway_requests_seconds_count{httpStatusCode="429"}[5m]))` |
| Authentication failures per second | `sum(rate(http_server_requests_seconds_count{application="api-gateway",status="401"}[5m]))` |
| Requests matching no route | `sum(rate(http_server_requests_seconds_count{application="api-gateway",status="404"}[5m]))` |
| Open circuit breakers | `resilience4j_circuitbreaker_state{application="api-gateway",state="open"} == 1` |
| Pending connections to downstreams | `sum by (remote_address) (reactor_netty_connection_provider_pending_connections)` |
| v1 traffic remaining (section 22) | `sum(rate(spring_cloud_gateway_requests_seconds_count{routeId="orders-v1"}[1h]))` |

Exact Reactor Netty metric and tag names vary slightly between versions; confirm them in Prometheus' metric browser.

### 24.4 Latency added by the gateway

Compare the gateway's view of a route with the service's own server latency for the same path:

```promql
histogram_quantile(0.95, sum by (le) (rate(spring_cloud_gateway_requests_seconds_bucket{routeId="orders"}[5m])))
-
histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket{application="order-service", uri=~"/api/v1/orders.*"}[5m])))
```

Subtracting percentiles is an approximation, but a stable gap of a few milliseconds is normal; a growing gap points to gateway saturation (CPU, event loop, connection pool) or network trouble between gateway and service. Traces (section 25) give the exact figure per request.

### 24.5 Dashboard

| Row | Panels |
| --- | --- |
| Traffic | Requests/s by route (stacked); requests/s by status class |
| Errors | 5xx ratio by route; 401, 403, 404, 429 rates |
| Latency | p50, p95, p99 by route (with exemplars); added latency |
| Protection | Open circuit breakers (state timeline); not-permitted calls; 429 by route |
| Saturation | CPU, heap, pending downstream connections, active connections per downstream |
| Instances | `up` per gateway instance; requests/s per instance (should be even) |

Provision it as JSON alongside the ShopSphere dashboards (observability guide, section 12).

### 24.6 Alerts

```yaml
groups:
  - name: api-gateway
    rules:
      - alert: GatewayInstanceDown
        expr: up{application="api-gateway"} == 0
        for: 1m
        labels: { severity: critical }
        annotations:
          summary: "Gateway instance {{ $labels.instance }} is down"

      - alert: GatewayRouteErrors
        expr: |
          sum by (routeId) (rate(spring_cloud_gateway_requests_seconds_count{httpStatusCode=~"5.."}[5m]))
          / sum by (routeId) (rate(spring_cloud_gateway_requests_seconds_count[5m])) > 0.05
        for: 5m
        labels: { severity: critical }
        annotations:
          summary: "Route {{ $labels.routeId }} returns 5xx for more than 5% of requests"

      - alert: GatewayCircuitOpen
        expr: resilience4j_circuitbreaker_state{application="api-gateway",state="open"} == 1
        for: 2m
        labels: { severity: warning }
        annotations:
          summary: "Circuit breaker {{ $labels.name }} is open at the gateway"

      - alert: GatewayRateLimitSpike
        expr: sum(rate(spring_cloud_gateway_requests_seconds_count{httpStatusCode="429"}[5m])) > 50
        for: 10m
        labels: { severity: warning }
        annotations:
          summary: "Sustained rate limiting: possible abuse or a misbehaving client"

      - alert: GatewayAuthFailureSpike
        expr: sum(rate(http_server_requests_seconds_count{application="api-gateway",status="401"}[5m])) > 20
        for: 10m
        labels: { severity: warning }
        annotations:
          summary: "Many authentication failures: possible credential stuffing or key rotation problem"
```

### Common mistakes

- Only service metrics, so 401s, 404s and 429s, which never reach services, are invisible.
- High-cardinality tags: never tag gateway metrics with user ID or full path.
- Ignoring the gateway's own saturation.
- Uneven traffic across gateway instances going unnoticed (a load balancer misconfiguration).

### Exercises

1. Enable metrics and build the dashboard. Generate traffic including 401s, 429s and an open circuit.
2. Measure added latency with the query in 24.4 and with a trace, and compare.
3. Load the alert rules and trigger `GatewayRateLimitSpike` with a burst script.

### Key takeaways

- `spring_cloud_gateway_requests_seconds` gives per-route traffic, errors and latency; `http_server_requests_seconds` catches what never reached a route.
- Monitor protection mechanisms (429, open circuits) and the gateway's own saturation.
- Alert on route error ratios, open circuits, auth failures and instance health.

---

## 25. Distributed Tracing through API Gateway

**Learning objectives**

- Make the gateway the root of every trace.
- Configure tracing on the reactive stack, including context propagation.
- Return the trace ID to clients and handle incoming trace headers from untrusted callers.

### 25.1 Why the gateway matters for tracing

The gateway is where most traces should **start**. Its span covers everything the client experienced: authentication, rate limiting, routing and the downstream call. Without it, traces start at Order Service and the time spent at the edge is invisible.

```mermaid
gantt
    title Trace rooted at the gateway (POST /api/v1/orders, 430 ms)
    dateFormat x
    axisFormat %L ms
    section api-gateway
    http post /api/v1/orders (server)        :0, 430
    jwt validation + rate limit              :2, 9
    route orders (client to order-service)   :10, 425
    section order-service
    http post /api/v1/orders (server)        :14, 420
    calls to user, product, inventory, payment :20, 400
```

### 25.2 Configuration

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-opentelemetry</artifactId>
</dependency>
```

```yaml
management:
  tracing:
    sampling:
      probability: 1.0                      # sampling is decided HERE for the whole trace
  opentelemetry:
    tracing:
      export:
        otlp:
          endpoint: http://alloy:4318/v1/traces
  otlp:
    metrics:
      export:
        enabled: false

spring:
  reactor:
    context-propagation: auto               # restore trace context (and MDC) across reactive operators
  cloud:
    gateway:
      server:
        webflux:
          observability:
            enabled: true                   # gateway observations for routed requests
```

With this, the gateway:

1. creates a server span for each incoming request (continuing an incoming `traceparent` if present),
2. creates client spans for the routed downstream call,
3. injects `traceparent` into the forwarded request,
4. puts `traceId` and `spanId` into the log context.

On Boot 3, use `micrometer-tracing-bridge-otel` and `opentelemetry-exporter-otlp` with `management.otlp.tracing.endpoint` (observability guide, section 18.4).

### 25.3 The gateway decides sampling

The sampling decision made at the root is propagated in the `traceparent` flags and respected downstream. Configure sampling at the gateway; services can keep `probability: 1.0` and simply follow the gateway's decision for traced requests. If you use tail sampling in Alloy, sample 100% at the gateway and let the collector decide.

### 25.4 Return the trace ID to clients

```java
@Component
public class TraceIdResponseWebFilter implements WebFilter, Ordered {

    private final Tracer tracer;

    public TraceIdResponseWebFilter(Tracer tracer) { this.tracer = tracer; }

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, WebFilterChain chain) {
        exchange.getResponse().beforeCommit(() -> Mono.deferContextual(ctx -> {
            Span span = tracer.currentSpan();
            if (span != null) {
                exchange.getResponse().getHeaders().set("X-Trace-Id", span.context().traceId());
            }
            return Mono.empty();
        }));
        return chain.filter(exchange);
    }

    @Override
    public int getOrder() { return Ordered.HIGHEST_PRECEDENCE + 5; }
}
```

Being a `WebFilter`, it covers security errors too. Show the trace ID on the client's error screen ("Reference: 4bf92f35..."), and support can open the trace directly in Tempo.

If `tracer.currentSpan()` returns null in your setup at commit time, read the trace ID earlier in the filter (before `chain.filter`) and capture it in a variable instead.

### 25.5 Incoming trace headers from the internet

The gateway continues any `traceparent` it receives. From public clients this has drawbacks: a client can force sampling (`-01` flag) on every request, inflating tracing costs, or inject trace IDs that collide with others. Options:

- Accept it, if trace volume is controlled by tail sampling and IDs are random.
- Strip `traceparent`, `tracestate` and `b3` at the outer load balancer (Nginx, cloud LB) so the gateway always starts a fresh trace for public traffic, while trusting it from partners on a separate entry point.

A `RemoveRequestHeader` gateway filter is too late for this: the gateway's server span has already been created from the header by the time route filters run.

### 25.6 Reading gateway traces

In Tempo (observability guide, section 20), useful TraceQL for the gateway:

| Need | TraceQL |
| --- | --- |
| Slow requests through the gateway | `{ resource.service.name = "api-gateway" && duration > 1s }` |
| Rejected at the gateway (never reached a service) | `{ resource.service.name = "api-gateway" && span.http.response.status_code = 429 }` |
| Gateway calls that timed out | `{ resource.service.name = "api-gateway" && status = error && span.http.response.status_code = 504 }` |

Check real attribute names in one trace before relying on these.

### Common mistakes

- No tracing at the gateway, so traces start downstream and edge time is invisible.
- Missing `spring.reactor.context-propagation=auto`, so log lines lack trace IDs.
- Different sampling settings at gateway and services, causing confusion about missing traces.
- Expecting a route filter to strip incoming `traceparent` before the server span starts.

### Exercises

1. Enable tracing in the gateway and confirm traces in Tempo now start with an `api-gateway` span.
2. Add `X-Trace-Id` to responses and open a trace from the ID returned by a failed request.
3. Measure how much of a 430 ms checkout is spent in the gateway itself.

### Key takeaways

- The gateway should be the root of every trace; it decides sampling.
- On the reactive stack, enable automatic context propagation for trace IDs in logs.
- Return the trace ID to clients, and decide deliberately whether to trust incoming trace headers.

---

## 26. Dockerization and Production Deployment

**Learning objectives**

- Build a production image for the gateway.
- Run several gateway instances behind a load balancer with Redis, Eureka and Config Server in Docker Compose.
- Configure trusted proxies, management ports, graceful shutdown, limits and TLS.
- Deploy on Kubernetes with probes, autoscaling and disruption budgets.

### 26.1 The image

```dockerfile
# infrastructure/api-gateway/Dockerfile
# syntax=docker/dockerfile:1

FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /workspace
COPY pom.xml .
COPY infrastructure/api-gateway/pom.xml infrastructure/api-gateway/
RUN --mount=type=cache,target=/root/.m2 mvn -q -pl infrastructure/api-gateway -am dependency:go-offline
COPY infrastructure/api-gateway/src infrastructure/api-gateway/src
RUN --mount=type=cache,target=/root/.m2 mvn -q -pl infrastructure/api-gateway -am package -DskipTests

FROM eclipse-temurin:21-jre AS extract
WORKDIR /workspace
COPY --from=build /workspace/infrastructure/api-gateway/target/*.jar application.jar
RUN java -Djarmode=tools -jar application.jar extract --layers --destination extracted

FROM eclipse-temurin:21-jre
RUN apt-get update && apt-get install -y --no-install-recommends curl \
 && rm -rf /var/lib/apt/lists/* && useradd --system --uid 1001 spring
WORKDIR /application
COPY --from=extract /workspace/extracted/dependencies/ ./
COPY --from=extract /workspace/extracted/spring-boot-loader/ ./
COPY --from=extract /workspace/extracted/snapshot-dependencies/ ./
COPY --from=extract /workspace/extracted/application/ ./
USER spring
EXPOSE 8080 9080
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=70", "-jar", "application.jar"]
```

The build context is the repository root (`docker build -f infrastructure/api-gateway/Dockerfile .`) so the parent POM is available.

Netty uses **direct (off-heap) memory** for buffers. That is why `MaxRAMPercentage` is 70 here rather than 75: leave headroom for direct memory, metaspace and threads. If the container is OOM-killed under load with a healthy heap, cap direct memory explicitly with `-XX:MaxDirectMemorySize`.

### 26.2 Production configuration

```yaml
# config-repo/api-gateway-prod.yml
server:
  port: 8080
  shutdown: graceful                                   # finish in-flight requests on SIGTERM
  max-http-request-header-size: 16KB
  http2:
    enabled: true

spring:
  lifecycle:
    timeout-per-shutdown-phase: 25s
  codec:
    max-in-memory-size: 512KB                          # cap for body modification and caching
  cloud:
    gateway:
      server:
        webflux:
          trusted-proxies: 10\.0\.\d{1,3}\.\d{1,3}      # only trust X-Forwarded-* from the load balancer subnet
          httpclient:
            connect-timeout: 1000
            response-timeout: 5s
            pool:
              max-idle-time: 30s
              max-life-time: 5m
              metrics: true
          discovery:
            locator:
              enabled: false

management:
  server:
    port: 9080                                         # never exposed by the public load balancer
  endpoint:
    gateway:
      access: read-only                                # no route creation or deletion at runtime
    health:
      probes:
        enabled: true

logging:
  structured:
    format:
      console: logstash
```

**Trusted proxies.** Behind a load balancer, the gateway's peer is the load balancer. To know the real client IP (for rate limiting, `XForwardedRemoteAddr` and logs), the gateway must read `X-Forwarded-For`, but only from the load balancer. Since Spring Cloud 2025.0, forwarded headers are ignored unless `trusted-proxies` matches the sender. Set it to your load balancer's address range, never to `.*`.

**TLS.** Terminate TLS at the load balancer (or ingress) in most setups, and run plain HTTP inside the private network, or mTLS if your policy requires encryption in transit internally. If the gateway terminates TLS itself, configure `server.ssl.bundle` with an SSL bundle.

### 26.3 Docker Compose: two gateways behind Nginx

```yaml
# additions to compose.yaml
services:

  redis:
    image: redis:7.4
    command: ["redis-server", "--requirepass", "${REDIS_PASSWORD:-redis_dev_pw}"]
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "${REDIS_PASSWORD:-redis_dev_pw}", "ping"]
      interval: 5s
      retries: 10

  api-gateway-1: &gateway
    build:
      context: .
      dockerfile: infrastructure/api-gateway/Dockerfile
    image: shopsphere/api-gateway:1.0.0
    environment:
      SPRING_PROFILES_ACTIVE: docker,prod
      CONFIG_SERVER_URL: http://config-server:8888
      EUREKA_URL: http://eureka-server:8761/eureka
      REDIS_HOST: redis
      REDIS_PASSWORD: ${REDIS_PASSWORD:-redis_dev_pw}
      SPRING_CLOUD_GATEWAY_SERVER_WEBFLUX_TRUSTED_PROXIES: 172\.\d+\.\d+\.\d+   # Docker bridge range
    labels:
      logging: alloy
    mem_limit: 768m
    healthcheck:
      test: ["CMD-SHELL", "curl -fs http://localhost:9080/actuator/health/readiness || exit 1"]
      interval: 10s
      timeout: 3s
      retries: 6
      start_period: 40s
    depends_on:
      config-server: { condition: service_healthy }
      eureka-server: { condition: service_healthy }
      redis: { condition: service_healthy }

  api-gateway-2:
    <<: *gateway

  edge:
    image: nginx:1.27
    ports:
      - "8080:80"                    # the only public entry point
    volumes:
      - ./infrastructure/edge/nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      api-gateway-1: { condition: service_healthy }
      api-gateway-2: { condition: service_healthy }
```

```nginx
# infrastructure/edge/nginx.conf
events {}
http {
  upstream gateways {
    server api-gateway-1:8080 max_fails=3 fail_timeout=10s;
    server api-gateway-2:8080 max_fails=3 fail_timeout=10s;
    keepalive 64;
  }
  server {
    listen 80;
    client_max_body_size 2m;
    location / {
      proxy_pass http://gateways;
      proxy_http_version 1.1;
      proxy_set_header Connection "";
      proxy_set_header Host $host;
      proxy_set_header X-Forwarded-For $remote_addr;      # overwrite, do not append client-supplied values
      proxy_set_header X-Forwarded-Proto $scheme;
      proxy_set_header traceparent "";                    # section 25.5: start fresh traces for public traffic
      proxy_read_timeout 20s;                             # longer than the gateway's longest route timeout
    }
  }
}
```

```mermaid
flowchart LR
    C[Clients] -->|:8080| N[Nginx edge<br/>TLS, X-Forwarded-For]
    N --> G1[api-gateway-1]
    N --> G2[api-gateway-2]
    G1 --> R[(Redis<br/>rate limits)]
    G2 --> R
    G1 -.-> E[(Eureka)]
    G2 -.-> E
    G1 --> S[Services]
    G2 --> S
    P[Prometheus] -->|:9080/actuator/prometheus| G1
    P --> G2
```

Business services now publish no host ports at all. Only Nginx is reachable from outside, and it reaches only the gateways.

### 26.4 Kubernetes

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-gateway
spec:
  replicas: 3
  selector:
    matchLabels: { app: api-gateway }
  template:
    metadata:
      labels: { app: api-gateway }
    spec:
      terminationGracePeriodSeconds: 40
      containers:
        - name: api-gateway
          image: registry.example.com/shopsphere/api-gateway:1.0.0
          ports:
            - { name: http, containerPort: 8080 }
            - { name: management, containerPort: 9080 }
          env:
            - { name: SPRING_PROFILES_ACTIVE, value: "kubernetes,prod" }
            - name: REDIS_PASSWORD
              valueFrom: { secretKeyRef: { name: gateway-secrets, key: redis-password } }
          resources:
            requests: { cpu: "500m", memory: "768Mi" }
            limits: { memory: "768Mi" }
          readinessProbe:
            httpGet: { path: /actuator/health/readiness, port: management }
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /actuator/health/liveness, port: management }
            periodSeconds: 10
          startupProbe:
            httpGet: { path: /actuator/health/liveness, port: management }
            periodSeconds: 5
            failureThreshold: 30
          lifecycle:
            preStop:
              exec: { command: ["sh", "-c", "sleep 10"] }   # let the load balancer stop routing first
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-gateway
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: api-gateway }
  minReplicas: 3
  maxReplicas: 12
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: { type: Utilization, averageUtilization: 60 }
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api-gateway
spec:
  minAvailable: 2
  selector:
    matchLabels: { app: api-gateway }
```

- **Readiness** removes a pod from the Service while it starts or drains; Boot flips readiness to refusing traffic on shutdown.
- **`preStop` sleep** covers the delay before kube-proxy and the ingress stop sending traffic to a terminating pod.
- **HPA on CPU** fits a non-blocking gateway, whose CPU grows with request rate.
- **PodDisruptionBudget** keeps at least two gateways during node maintenance.
- On Kubernetes you may replace Eureka with Kubernetes discovery (section 9.4) and Config Server with ConfigMaps; the gateway code does not change.

### 26.5 Rolling out gateway changes safely

The gateway is shared by every team, so its changes carry more risk than most:

1. Route changes go through pull requests in the config repository, with tests that load the configuration and assert each route's predicates and security rules.
2. Deploy to staging with production-like traffic replay.
3. Roll out gradually: one instance first (a canary at the load balancer), watch the gateway dashboard, then the rest.
4. Keep the previous image and configuration commit ready for instant rollback.

### 26.6 Production checklist

Configuration:

- [ ] New starter and `spring.cloud.gateway.server.webflux.*` prefix; no servlet web starter on the classpath.
- [ ] Explicit routes only; discovery locator disabled or restricted; internal services have no routes.
- [ ] Specific routes ordered before general ones; security rules end with `denyAll()`.
- [ ] Default filters strip client-supplied identity headers and add security headers.

Security:

- [ ] JWT validation with issuer and audience checks; short-lived access tokens; RS256/ES256 with JWKS.
- [ ] Services validate tokens too (zero trust); identity headers never used as the basis of access decisions.
- [ ] CORS configured once, with exact origins per environment.
- [ ] Actuator on a management port, gateway endpoint read-only, no sensitive endpoints public.
- [ ] `trusted-proxies` limited to the load balancer range.
- [ ] No tokens, cookies or bodies in logs.

Resilience:

- [ ] Connect and response timeouts set globally and per route, aligned with client and service timeouts.
- [ ] Circuit breaker per route, with `statusCodes` and a configured TimeLimiter.
- [ ] Retries only for idempotent methods, with backoff, inside the circuit breaker.
- [ ] Honest fallbacks: cached reads, 503 with `Retry-After` for writes.
- [ ] Redis-backed rate limits per route with spoof-proof keys; Redis monitored.

Operations:

- [ ] At least two instances behind a load balancer; stateless; graceful shutdown with readiness draining.
- [ ] Memory limits with headroom for Netty direct memory.
- [ ] Structured access logs with correlation and trace IDs, shipped to Loki.
- [ ] Per-route metrics, dashboard and alerts; gateway is the root of every trace.
- [ ] Consistent Problem Details error responses.
- [ ] Gradual rollouts and fast rollback for gateway changes.

### 26.7 Capstone exercises

1. Run the full Compose setup with two gateways behind Nginx. Kill one gateway during a load test and measure failed requests (target: zero after the first few seconds).
2. Write an automated test suite that loads the production route configuration and asserts, for every public path, the expected route, status for anonymous/customer/admin, and rate limit headers.
3. Run a chaos session: stop Product Service, make Payment slow, stop Redis, and expire the JWKS key. For each, document what the client sees, which dashboard panel shows it, and which alert fires.
4. Deploy the gateway to a local Kubernetes cluster (kind or minikube) with the manifests above and perform a rolling update under load.

### Key takeaways

- Build a layered, non-root image and leave memory headroom for Netty.
- Run several stateless gateway instances behind a load balancer, with Redis for shared limits and `trusted-proxies` for real client IPs.
- Use readiness, graceful shutdown and `preStop` delays for zero-downtime deploys, and roll gateway changes out gradually.

---

# Appendix A: Property cheat sheet

| Purpose | Property (Spring Cloud 2025.x, WebFlux gateway) |
| --- | --- |
| Routes | `spring.cloud.gateway.server.webflux.routes[n].id / uri / predicates / filters / metadata / order` |
| Default filters | `spring.cloud.gateway.server.webflux.default-filters` |
| Discovery locator | `spring.cloud.gateway.server.webflux.discovery.locator.enabled`, `.lower-case-service-id`, `.include-expression` |
| Global CORS (without Spring Security) | `spring.cloud.gateway.server.webflux.globalcors.cors-configurations` |
| Connect / response timeout | `spring.cloud.gateway.server.webflux.httpclient.connect-timeout`, `.response-timeout` |
| Per-route timeouts | route `metadata.connect-timeout`, `metadata.response-timeout` (ms) |
| Connection pool | `spring.cloud.gateway.server.webflux.httpclient.pool.*` |
| Trusted proxies | `spring.cloud.gateway.server.webflux.trusted-proxies` |
| Rate limiter empty key | `spring.cloud.gateway.server.webflux.filter.request-rate-limiter.deny-empty-key` |
| Local response cache | `spring.cloud.gateway.server.webflux.filter.local-response-cache.*` |
| Metrics | `spring.cloud.gateway.server.webflux.metrics.enabled` |
| Observability | `spring.cloud.gateway.server.webflux.observability.enabled` |
| Load balancer cache | `spring.cloud.loadbalancer.cache.ttl`, `.capacity` |
| Load balancer mode | `spring.cloud.loadbalancer.configurations` |
| JWT validation | `spring.security.oauth2.resourceserver.jwt.issuer-uri` or `.jwk-set-uri`, `.audiences` |
| Redis | `spring.data.redis.host`, `.port`, `.password`, `.timeout` |
| Reactor context propagation | `spring.reactor.context-propagation=auto` |

For Spring Cloud 2024.x and earlier, replace `spring.cloud.gateway.server.webflux` with `spring.cloud.gateway`, and use `spring-cloud-starter-gateway`. On Boot 3, the security starter is `spring-boot-starter-oauth2-resource-server`.

# Appendix B: Filter and predicate quick reference

| Need | Use |
| --- | --- |
| Match by path, method, host, header, query, cookie, time, IP | `Path`, `Method`, `Host`, `Header`, `Query`, `Cookie`, `After`/`Before`/`Between`, `RemoteAddr`/`XForwardedRemoteAddr` |
| Canary split | `Weight` |
| Change the forwarded path | `StripPrefix`, `PrefixPath`, `RewritePath`, `SetPath` |
| Headers | `AddRequestHeader`, `SetRequestHeader`, `RemoveRequestHeader`, `MapRequestHeader`, response equivalents, `DedupeResponseHeader`, `SecureHeaders` |
| Limits | `RequestRateLimiter`, `RequestSize`, `RequestHeaderSize` |
| Resilience | `CircuitBreaker`, `Retry`, `FallbackHeaders` |
| Bodies | `ModifyRequestBody`, `ModifyResponseBody`, `CacheRequestBody` |
| Caching | `LocalResponseCache` |
| Identity | `TokenRelay` (BFF mode) |

# Sources

Version-specific details were checked against these pages in November 2026:

- [Spring Cloud 2025.0 Release Notes](https://github.com/spring-cloud/spring-cloud-release/wiki/Spring-Cloud-2025.0-Release-Notes): new gateway starter names, property prefixes, trusted proxies
- [Spring Cloud 2025.1.2 release announcement](https://spring.io/blog/2026/06/11/spring-cloud-2025-1-2-aka-oakwood-has-been-released/): compatibility with Spring Boot 4.0 and 4.1
- [OpenRewrite: Rename Spring Boot 4.0 starters](https://docs.openrewrite.org/recipes/java/spring/boot4/renamedeprecatedstartersmanagedversions): `spring-boot-starter-security-oauth2-resource-server` and related renames
- [Maven Central: spring-boot-starter-oauth2-resource-server 4.1.0](https://central.sonatype.com/artifact/org.springframework.boot/spring-boot-starter-oauth2-resource-server): deprecation in favor of the security-namespaced starter
- [OpenTelemetry with Spring Boot (Spring blog)](https://spring.io/blog/2025/11/18/opentelemetry-with-spring-boot/): tracing configuration used in section 25

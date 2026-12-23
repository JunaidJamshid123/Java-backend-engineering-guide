# Spring Framework and Spring Boot Fundamentals

### IoC, dependency injection, beans, auto-configuration, configuration, lifecycle, AOP, Actuator, logging and tooling

> **Who this guide is for:** Java developers who know core Java (see the Core Java guide) and want a deep understanding of how Spring and Spring Boot work, before building microservices (the later guides in this series).
>
> **How to use it:** each part starts with learning objectives. Every section explains the theory, shows runnable code and ends with key takeaways. Exercises close each part. The running example is **ShopSphere**, the online shop used throughout the series.

---

## Versions used

| Component | Version (December 2026) | Notes |
| --- | --- | --- |
| Java | 21 or 25 (LTS) | Spring Boot 4 requires Java 17+ |
| Spring Framework | 7.1 | Jakarta EE 11 baseline |
| Spring Boot | 4.2 | Released November 2026 |
| Build | Maven 3.9+ (Gradle 8.14+/9 also supported) | Examples use Maven |
| Embedded servers | Tomcat (default), Jetty | Undertow support was removed in Spring Boot 4 |

### What changed in Spring Boot 4 (and why older tutorials look different)

| Topic | Spring Boot 3.x | Spring Boot 4.x |
| --- | --- | --- |
| Auto-configuration | One big `spring-boot-autoconfigure` jar | **Modular**: one focused module per technology (`spring-boot-webmvc`, `spring-boot-jdbc`...) |
| Web starter | `spring-boot-starter-web` | `spring-boot-starter-webmvc` (old name deprecated) |
| AOP starter | `spring-boot-starter-aop` | `spring-boot-starter-aspectj` |
| HTTP client auto-configuration | Included with web | Separate `spring-boot-starter-restclient` |
| JSON | Jackson 2 (`com.fasterxml.jackson`) | Jackson 3 (`tools.jackson`) |
| Null safety | Spring's own annotations | JSpecify annotations |
| Embedded servers | Tomcat, Jetty, Undertow | Tomcat, Jetty (Undertow removed: no Servlet 6.1 support) |
| Test support | One `spring-boot-starter-test` | Per-technology test starters (`spring-boot-starter-webmvc-test`...) |
| `RestTemplate` | Mainstream | Deprecated direction in Spring Framework 7.1 / Boot 4.2; use `RestClient` |

"Classic" starters that bundle all modules exist as a temporary migration aid. This guide uses the Spring Boot 4 names and notes the 3.x equivalents.

---

## Roadmap

| Part | Topic | Part | Topic |
| --- | --- | --- | --- |
| 1 | Introduction to Spring | 9 | Profiles and environments |
| 2 | Core and the IoC container | 10 | Application lifecycle |
| 3 | Dependency injection | 11 | Embedded servers |
| 4 | Beans and scopes | 12 | Layered architecture |
| 5 | Annotations reference | 13 | AOP |
| 6 | Introduction to Spring Boot | 14 | Actuator |
| 7 | Auto-configuration and starters | 15 | Logging |
| 8 | Configuration | 16 | DevTools, Lombok, MapStruct, Maven |

---

# Part 1: Introduction to Spring Framework

**Learning objectives:** explain what Spring is and the problems it solves; describe its architecture and ecosystem; distinguish Spring, Spring Boot and Spring MVC; understand inversion of control and dependency injection.

## 1.1 What is the Spring Framework?

The **Spring Framework** is an open-source application framework for Java. At its heart is an **IoC container** that creates your objects, wires them together and manages their lifecycle. Around that core, Spring offers modules for web applications, data access, transactions, messaging, security integration, testing and more.

It was created by Rod Johnson (first released 2003, version 1.0 in 2004) as a lighter alternative to the heavyweight J2EE/EJB model, and is now maintained by the Spring team at Broadcom.

```mermaid
flowchart TB
    APP["Your code<br/>(plain Java classes: POJOs)"] --> CONT["Spring IoC container<br/>creates, wires, configures, manages beans"]
    CONT --> WEB["Web (MVC / WebFlux)"]
    CONT --> DATA["Data access + transactions"]
    CONT --> AOP["AOP (cross-cutting concerns)"]
    CONT --> TEST["Testing support"]
    CONT --> INTEG["Integration: messaging, scheduling, caching"]
```

| Characteristic | Meaning |
| --- | --- |
| Non-invasive | Your classes are plain Java objects; they don't extend framework classes |
| Container-managed | Spring creates and connects objects (beans) |
| Modular | Use only the modules you need |
| Declarative | Transactions, security, caching via annotations instead of boilerplate |
| Testable | Code designed for DI is easy to unit-test without Spring |

### Key takeaways

- Spring is a Java application framework built around an IoC container.
- It manages object creation and wiring and adds web, data, transaction and integration support.
- Application code stays plain Java (POJOs).

---

## 1.2 Why Do We Need Spring?

Enterprise applications repeatedly need the same infrastructure: object wiring, configuration, transactions, database access, web request handling, security, scheduling, testing. Spring provides it once, consistently, so you focus on business logic.

| Need | Without Spring | With Spring |
| --- | --- | --- |
| Creating and wiring objects | Manual `new` everywhere, factory classes | Container creates and injects |
| Configuration per environment | Hand-written loaders | Profiles, property sources, type-safe binding |
| Transactions | `conn.setAutoCommit(false)`, commit/rollback in every method | `@Transactional` |
| Database access | JDBC boilerplate, resource closing | `JdbcClient`, Spring Data repositories |
| Web endpoints | Servlets, manual parsing | `@RestController`, automatic JSON |
| Cross-cutting concerns (logging, security, metrics) | Copy-pasted code | AOP, filters, interceptors |
| Testing | Hard to replace dependencies | Inject fakes; test slices |

### Key takeaways

- Spring supplies reusable infrastructure for common enterprise needs.
- It removes boilerplate for wiring, transactions, data and web.
- Developers concentrate on business logic.

---

## 1.3 Problems with Traditional Java Applications

### Tight coupling

```java
public class OrderService {
    private final OrderRepository repository = new JdbcOrderRepository();          // hard-wired
    private final PaymentGateway payments = new StripePaymentGateway("sk_live_...");  // hard-wired + secret in code
    private final EmailSender emails = new SmtpEmailSender("smtp.shop.example", 587);

    public void placeOrder(Order order) {
        Connection conn = null;
        try {
            conn = DriverManager.getConnection("jdbc:postgresql://prod-db/shop", "shop", "secret");
            conn.setAutoCommit(false);
            repository.save(conn, order);
            payments.charge(order);
            conn.commit();
            emails.sendConfirmation(order);
        } catch (Exception e) {
            try { if (conn != null) conn.rollback(); } catch (SQLException ignored) { }
            throw new RuntimeException(e);
        } finally {
            try { if (conn != null) conn.close(); } catch (SQLException ignored) { }
        }
    }
}
```

| Problem | Consequence |
| --- | --- |
| `new` inside the class | Can't swap Stripe for PayPal or a test fake without editing the class |
| Configuration in code | Different environments need code changes |
| Infrastructure mixed with logic | Transactions and resource handling obscure the business rule |
| Hard to test | Unit tests hit a real database and payment provider |
| Duplication | Every service repeats connection and transaction code |
| Object lifecycle scattered | Who creates, shares and closes objects is unclear |

### The historical context: EJB 2

Early J2EE (EJB 2.x) required home/remote interfaces, deployment descriptors, container-specific APIs and a heavy application server just to run a business method. Spring showed that plain objects plus dependency injection and AOP achieve the same goals far more simply; later Java EE versions adopted many of these ideas.

### Key takeaways

- Traditional code hard-wires dependencies, configuration and infrastructure into business classes.
- This causes tight coupling, poor testability and duplicated boilerplate.
- Spring addresses this with IoC, DI, externalized configuration and declarative services.

---

## 1.4 Spring Framework Architecture

```mermaid
flowchart TB
    subgraph web["Web"]
        MVC["spring-webmvc<br/>(Servlet stack)"]
        FLUX["spring-webflux<br/>(reactive stack)"]
        WEBC["spring-web<br/>(HTTP abstractions, RestClient)"]
        WS["spring-websocket"]
    end
    subgraph data["Data access / integration"]
        JDBC[spring-jdbc]
        TX[spring-tx]
        ORM["spring-orm (JPA/Hibernate)"]
        R2[spring-r2dbc]
        JMS[spring-jms]
        MSG[spring-messaging]
    end
    subgraph aop["AOP"]
        SAOP[spring-aop]
        ASPECTS["spring-aspects (AspectJ)"]
    end
    subgraph core["Core container"]
        BEANS[spring-beans]
        CORE[spring-core]
        CTX["spring-context<br/>(ApplicationContext, events, scheduling)"]
        EXPR["spring-expression (SpEL)"]
    end
    TEST["spring-test"]
    web --> core
    data --> core
    aop --> core
    TEST --> core
```

| Layer | Modules | Responsibility |
| --- | --- | --- |
| Core container | `spring-core`, `spring-beans`, `spring-context`, `spring-expression` | IoC, DI, resources, events, SpEL |
| AOP | `spring-aop`, `spring-aspects` | Proxies, aspects |
| Data access | `spring-jdbc`, `spring-tx`, `spring-orm`, `spring-r2dbc` | JDBC helpers, transactions, ORM integration |
| Messaging | `spring-messaging`, `spring-jms` | Message abstractions, JMS |
| Web | `spring-web`, `spring-webmvc`, `spring-webflux`, `spring-websocket` | HTTP, MVC, reactive web, WebSocket |
| Test | `spring-test` | `TestContext` framework, MockMvc |

Everything rests on the **core container**: other modules are beans managed by it.

### Key takeaways

- Spring is layered: core container at the bottom, AOP, data, messaging and web on top.
- `spring-context` provides the `ApplicationContext`, the heart of a Spring application.
- Use only the modules you need; Spring Boot starters select them for you.

---

## 1.5 Spring Ecosystem and Modules

Beyond the core framework, the Spring portfolio covers most enterprise needs:

| Project | Purpose |
| --- | --- |
| **Spring Boot** | Opinionated, auto-configured, production-ready applications |
| Spring Data (JPA, JDBC, MongoDB, Redis, Elasticsearch...) | Repositories and data access |
| Spring Security | Authentication and authorization |
| Spring Cloud | Distributed systems: gateway, config server, service discovery, resilience |
| Spring Batch | Batch processing |
| Spring Integration | Enterprise integration patterns |
| Spring for Apache Kafka / Spring AMQP | Messaging |
| Spring Session | Distributed HTTP sessions |
| Spring GraphQL | GraphQL APIs |
| Spring Authorization Server (now part of Spring Security 7) | OAuth 2.0 / OIDC server |
| Spring Modulith | Modular monoliths with verified module boundaries |
| Spring AI | AI model integration (chat, embeddings, vector stores) |
| Spring Shell, Spring Statemachine, Spring HATEOAS... | Specialized needs |

```mermaid
flowchart LR
    BOOT[Spring Boot] --> FW[Spring Framework]
    DATA[Spring Data] --> FW
    SEC[Spring Security] --> FW
    CLOUD[Spring Cloud] --> BOOT
    BATCH[Spring Batch] --> FW
    KAFKA[Spring Kafka] --> FW
    AI[Spring AI] --> BOOT
```

Spring Boot manages compatible versions of these projects through its dependency management, so they work together.

### Key takeaways

- The Spring ecosystem spans data, security, cloud, batch, messaging, AI and more.
- All build on the Spring Framework core; Spring Boot ties them together with auto-configuration.
- Boot's dependency management keeps versions compatible.

---

## 1.6 Spring Framework vs. Spring Boot

| | Spring Framework | Spring Boot |
| --- | --- | --- |
| What | The programming model and container (IoC, DI, MVC, transactions) | An opinionated way to build Spring applications quickly |
| Configuration | You configure everything explicitly (Java config or XML) | Auto-configuration based on the classpath and properties |
| Dependencies | Choose and align versions yourself | Starters + managed versions |
| Server | Deploy a WAR to an external servlet container | Embedded server; run `java -jar` |
| Production features | Build yourself | Actuator: health, metrics, info |
| Relationship | Foundation | Built **on top of** Spring Framework |

```java
// Plain Spring: you declare infrastructure yourself
@Configuration
@EnableWebMvc
@ComponentScan("com.shopsphere")
public class WebConfig {
    @Bean DataSource dataSource() { /* create pool, set URL, user, password */ return null; }
    @Bean PlatformTransactionManager txManager(DataSource ds) { return new DataSourceTransactionManager(ds); }
    // plus web.xml or a WebApplicationInitializer, a servlet container, Jackson setup, ...
}

// Spring Boot: dependencies + properties; infrastructure is auto-configured
@SpringBootApplication
public class ShopApplication {
    public static void main(String[] args) { SpringApplication.run(ShopApplication.class, args); }
}
```

Spring Boot doesn't replace Spring: it **configures** Spring for you, and you can still override any piece.

### Key takeaways

- Spring Framework provides the core features; Spring Boot provides conventions, auto-configuration and packaging.
- Boot removes most setup code and adds production features.
- Everything Boot configures can be customized or replaced.

---

## 1.7 Spring vs. Spring Boot vs. Spring MVC

| | Spring (Framework) | Spring MVC | Spring Boot |
| --- | --- | --- | --- |
| Scope | Whole framework | One web module of the framework | Application bootstrap and configuration layer |
| Purpose | IoC, DI, AOP, data, web... | Build web apps and REST APIs on the Servlet API | Quickly create production-ready Spring apps |
| Key concepts | ApplicationContext, beans | `DispatcherServlet`, controllers, handler mappings, view resolvers | Starters, auto-configuration, embedded server, Actuator |
| Can be used alone? | Yes | Needs Spring core | Needs Spring Framework |

```mermaid
flowchart TB
    BOOT["Spring Boot<br/>auto-configures everything below"] --> MVC
    MVC["Spring MVC<br/>DispatcherServlet, @Controller"] --> CORE
    BOOT --> CORE["Spring Framework core<br/>IoC container, DI, AOP"]
    BOOT --> SERVER["Embedded Tomcat/Jetty"]
    MVC --> SERVLET["Servlet API"]
    SERVER --> SERVLET
```

### How a request flows in Spring MVC

```mermaid
sequenceDiagram
    participant C as Client
    participant DS as DispatcherServlet
    participant HM as HandlerMapping
    participant CT as @RestController
    participant MC as HttpMessageConverter (Jackson)
    C->>DS: GET /api/products/42
    DS->>HM: which handler?
    HM-->>DS: ProductController.get(42)
    DS->>CT: invoke
    CT-->>DS: ProductDto
    DS->>MC: serialize to JSON
    MC-->>C: 200 OK with JSON body
```

### Key takeaways

- Spring MVC is the Servlet-based web module of Spring Framework.
- Spring Boot auto-configures Spring MVC (and much more) and embeds the server.
- A typical REST API uses all three: Boot for setup, MVC for HTTP, the core for DI.

---

## 1.8 Understanding Inversion of Control (IoC)

**Inversion of Control** means that the **framework**, not your code, controls object creation and the flow of program assembly. Your classes declare what they need; the container decides how to provide it.

```mermaid
flowchart LR
    subgraph traditional["Traditional control"]
        OS1[OrderService] -->|"new JdbcOrderRepository()"| R1[Repository]
        OS1 -->|"new StripeGateway()"| P1[PaymentGateway]
    end
    subgraph ioc["Inversion of Control"]
        C[Spring container] -->|creates| R2[Repository]
        C -->|creates| P2[PaymentGateway]
        C -->|"creates and injects R2, P2"| OS2[OrderService]
    end
```

| Traditional | IoC |
| --- | --- |
| The class creates its dependencies | The container creates and supplies them |
| The class controls lifecycle | The container controls lifecycle |
| Configuration inside classes | Configuration outside (annotations, Java config, properties) |

IoC is a general principle ("Don't call us, we'll call you"). Other forms: template methods (frameworks call your overridden methods), event listeners, callbacks. **Dependency injection** is the specific IoC form Spring uses for wiring objects.

### Key takeaways

- IoC moves control over object creation and wiring from your code to the container.
- It's a general principle; dependency injection is how Spring applies it.
- Classes become simpler and independent of concrete implementations.

---

## 1.9 Understanding Dependency Injection (DI)

**Dependency injection** supplies an object's dependencies from the outside, typically through its constructor.

```java
public interface PaymentGateway { PaymentResult charge(Order order); }

@Service
public class OrderService {
    private final OrderRepository repository;
    private final PaymentGateway payments;

    public OrderService(OrderRepository repository, PaymentGateway payments) {   // dependencies injected
        this.repository = repository;
        this.payments = payments;
    }

    @Transactional
    public Order placeOrder(Order order) {
        Order saved = repository.save(order);
        payments.charge(saved);
        return saved;
    }
}

// Unit test: no Spring needed
@Test
void placesOrder() {
    var repo = new InMemoryOrderRepository();
    var fakePayments = new FakePaymentGateway();
    var service = new OrderService(repo, fakePayments);
    service.placeOrder(sampleOrder());
    assertThat(fakePayments.charges()).hasSize(1);
}
```

| Benefit | Why |
| --- | --- |
| Loose coupling | `OrderService` depends on the `PaymentGateway` interface, not Stripe |
| Testability | Pass fakes or mocks in tests |
| Flexibility | Swap implementations by configuration |
| Clear dependencies | The constructor lists everything the class needs |

Part 3 covers DI in depth.

### Key takeaways

- DI passes dependencies in from outside, usually via constructors.
- Depend on interfaces; the container chooses implementations.
- DI makes classes testable without the framework.

---

## 1.10 Benefits of Using Spring

| Benefit | How Spring delivers it |
| --- | --- |
| Loose coupling | IoC and DI |
| Less boilerplate | Templates (`JdbcClient`), Spring Data repositories, auto-configuration |
| Declarative services | `@Transactional`, `@Cacheable`, `@Async`, `@Scheduled`, `@PreAuthorize`, `@Retryable` (Spring Framework 7) |
| Testability | DI, `spring-test`, test slices, Testcontainers integration |
| Consistent programming model | Same patterns across web, data, messaging |
| Production readiness | Actuator, metrics, health, observability (Boot) |
| Huge ecosystem and community | Integrations for almost everything |
| Portability | Runs on any JVM, containers, cloud; native images with GraalVM |
| Long-term stability | Predictable releases, long support, backward compatibility |

### Key takeaways

- Spring offers decoupling, less boilerplate, declarative services and strong testing support.
- Spring Boot adds fast setup and production features.
- Its ecosystem and stability make it the dominant Java enterprise framework.

---

## Part 1 exercises

1. Take the tightly coupled `OrderService` from section 1.3 and list every reason it's hard to test.
2. Refactor it by hand (no Spring) so all dependencies come through the constructor; write a unit test with fakes.
3. Draw the request flow of `GET /api/orders/7` through Boot, MVC and your controller.
4. List five Spring ecosystem projects ShopSphere would use and why.

---

# Part 2: Spring Core and the IoC Container

**Learning objectives:** understand what the IoC container does; compare `BeanFactory` and `ApplicationContext`; follow the bean lifecycle; configure beans with XML, Java and annotations; use component scanning and programmatic registration; hook into initialization, destruction, events and container extension points.

## 2.1 Understanding the IoC Container

The **IoC container** reads **configuration metadata** (annotations, Java config, XML), creates **beans** (objects it manages), injects their dependencies and manages their lifecycle.

```mermaid
flowchart LR
    POJO["Your classes<br/>(POJOs)"] --> CONT
    META["Configuration metadata<br/>@Component, @Bean, XML"] --> CONT
    CONT["Spring container<br/>(ApplicationContext)"] --> READY["Fully configured system<br/>ready to use"]
```

| Responsibility | Example |
| --- | --- |
| Instantiate beans | Create `OrderService` |
| Resolve and inject dependencies | Pass `OrderRepository` into its constructor |
| Apply configuration | Bind `shop.currency=EUR` |
| Manage scopes | One shared `OrderService` (singleton) |
| Run lifecycle callbacks | `@PostConstruct`, `@PreDestroy` |
| Apply proxies (AOP) | Wrap `OrderService` for `@Transactional` |

```java
// Starting a container without Spring Boot
try (var context = new AnnotationConfigApplicationContext(ShopConfig.class)) {
    OrderService orders = context.getBean(OrderService.class);
    orders.placeOrder(sampleOrder());
}   // closing the context destroys singletons
```

### Key takeaways

- The container turns configuration metadata and classes into a wired object graph.
- It creates, injects, configures, proxies and destroys beans.
- `ApplicationContext` is the container you use in practice.

---

## 2.2 BeanFactory vs. ApplicationContext

```mermaid
classDiagram
    BeanFactory <|-- ListableBeanFactory
    BeanFactory <|-- HierarchicalBeanFactory
    ListableBeanFactory <|-- ApplicationContext
    HierarchicalBeanFactory <|-- ApplicationContext
    ApplicationContext <|-- ConfigurableApplicationContext
    ConfigurableApplicationContext <|.. AnnotationConfigApplicationContext
    ConfigurableApplicationContext <|.. GenericApplicationContext
    class ApplicationContext {
        +getEnvironment()
        +publishEvent()
        +getMessage()
        +getResource()
    }
```

| Feature | `BeanFactory` | `ApplicationContext` |
| --- | --- | --- |
| Bean creation and DI | ✓ | ✓ |
| Singleton instantiation | Lazy (on first `getBean`) | **Eager** at startup (fail fast) |
| Automatic `BeanPostProcessor`/`BeanFactoryPostProcessor` registration | Manual | Automatic |
| Events (`ApplicationEvent`) | ✗ | ✓ |
| Internationalization (`MessageSource`) | ✗ | ✓ |
| Resource loading (`classpath:`, `file:`) | ✗ | ✓ |
| `Environment` (profiles, properties) | ✗ | ✓ |
| AOP auto-proxying, `@Transactional`, annotation processing | Needs manual setup | ✓ |

`BeanFactory` is the low-level core; `ApplicationContext` is a superset for real applications. Spring Boot creates an `ApplicationContext` (for example `AnnotationConfigServletWebServerApplicationContext` for servlet web apps).

### Key takeaways

- `BeanFactory` is the basic DI container; `ApplicationContext` adds events, i18n, resources, environment and automatic post-processing.
- `ApplicationContext` eagerly creates singletons, surfacing configuration errors at startup.
- Always use an `ApplicationContext` (Boot does this for you).

---

## 2.3 Spring Beans and Their Lifecycle

A **bean** is an object created and managed by the container.

```mermaid
flowchart TD
    A["1. Bean definition loaded<br/>(scan, @Bean, XML)"] --> B["2. BeanFactoryPostProcessors<br/>may modify definitions"]
    B --> C["3. Instantiation<br/>(constructor, with constructor injection)"]
    C --> D["4. Populate properties<br/>(setter/field injection)"]
    D --> E["5. Aware callbacks<br/>BeanNameAware, ApplicationContextAware..."]
    E --> F["6. BeanPostProcessor<br/>postProcessBeforeInitialization"]
    F --> G["7. Initialization<br/>@PostConstruct → afterPropertiesSet() → initMethod"]
    G --> H["8. BeanPostProcessor<br/>postProcessAfterInitialization<br/>(AOP proxies created here)"]
    H --> I["9. Bean ready for use"]
    I --> J["10. Context closes:<br/>@PreDestroy → destroy() → destroyMethod"]
```

```java
@Component
public class InventoryCache implements BeanNameAware, InitializingBean, DisposableBean {

    private final ProductRepository products;
    private final Map<String, Integer> stock = new ConcurrentHashMap<>();

    public InventoryCache(ProductRepository products) {          // 3. instantiation + constructor injection
        this.products = products;
        System.out.println("constructor");
    }

    @Override public void setBeanName(String name) { System.out.println("aware: " + name); }   // 5

    @PostConstruct
    void warmUp() { System.out.println("@PostConstruct"); products.findAll().forEach(p -> stock.put(p.sku(), p.stock())); }

    @Override public void afterPropertiesSet() { System.out.println("afterPropertiesSet"); }  // 7

    @PreDestroy
    void flush() { System.out.println("@PreDestroy"); }

    @Override public void destroy() { System.out.println("destroy"); }                       // 10
}
```

Output on startup and shutdown:

```
constructor
aware: inventoryCache
@PostConstruct
afterPropertiesSet
... application runs ...
@PreDestroy
destroy
```

Destruction callbacks run only for singletons (the container doesn't track prototype instances after creation).

### Key takeaways

- Beans go through definition, instantiation, injection, aware callbacks, post-processing, initialization, use and destruction.
- AOP proxies are created by `BeanPostProcessor`s after initialization.
- Prefer `@PostConstruct`/`@PreDestroy` over the Spring-specific interfaces.

---

## 2.4 Bean Configuration Approaches

| Approach | How | Typical use today |
| --- | --- | --- |
| **Annotation-based** | `@Component`, `@Service`... + component scanning | Your own classes (most common) |
| **Java-based** | `@Configuration` classes with `@Bean` methods | Third-party classes, explicit wiring, conditional setup |
| XML-based | `<bean>` elements in XML files | Legacy applications |
| Programmatic | `BeanRegistrar` (Spring Framework 7), `GenericApplicationContext.registerBean` | Dynamic registration, frameworks |

```mermaid
flowchart LR
    ANN["@Component classes"] --> DEF[Bean definitions]
    JAVA["@Configuration + @Bean"] --> DEF
    XML["applicationContext.xml"] --> DEF
    PROG["BeanRegistrar / registerBean"] --> DEF
    DEF --> CONT[ApplicationContext]
```

All approaches produce the same thing: **bean definitions** in the container. They can be mixed (e.g. `@ImportResource` to bring legacy XML into a Java-configured app).

### Key takeaways

- Annotations for your classes, Java config for third-party or explicit wiring, XML for legacy.
- Every approach yields bean definitions; they can be combined.
- Spring Boot applications use annotations and Java config almost exclusively.

---

## 2.5 XML-Based Configuration

```xml
<!-- src/main/resources/applicationContext.xml -->
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           https://www.springframework.org/schema/beans/spring-beans.xsd
                           http://www.springframework.org/schema/context
                           https://www.springframework.org/schema/context/spring-context.xsd">

    <context:property-placeholder location="classpath:shop.properties"/>

    <bean id="orderRepository" class="com.shopsphere.order.JdbcOrderRepository">
        <constructor-arg ref="dataSource"/>
    </bean>

    <bean id="paymentGateway" class="com.shopsphere.payment.StripePaymentGateway">
        <property name="apiKey" value="${stripe.api-key}"/>          <!-- setter injection -->
        <property name="timeoutMs" value="3000"/>
    </bean>

    <bean id="orderService" class="com.shopsphere.order.OrderService"
          init-method="init" destroy-method="close" scope="singleton">
        <constructor-arg ref="orderRepository"/>                       <!-- constructor injection -->
        <constructor-arg ref="paymentGateway"/>
    </bean>
</beans>
```

```java
try (var ctx = new ClassPathXmlApplicationContext("applicationContext.xml")) {
    OrderService service = ctx.getBean("orderService", OrderService.class);
}
```

| Pros | Cons |
| --- | --- |
| Configuration separate from code | Verbose, not type-safe (class names as strings) |
| Change wiring without recompiling | Refactoring tools miss it |
| Familiar in legacy systems | Largely replaced by Java config |

In Spring Boot, legacy XML can be imported with `@ImportResource("classpath:legacy-context.xml")` during migrations.

### Key takeaways

- XML declares beans with `<bean>`, `<constructor-arg>` and `<property>`.
- It's verbose and not type-safe; new code uses annotations and Java config.
- `@ImportResource` bridges legacy XML into modern apps.

---

## 2.6 Java-Based Configuration

`@Configuration` classes declare beans with `@Bean` methods: type-safe, refactorable, and able to contain logic.

```java
@Configuration
public class PaymentConfig {

    @Bean
    public PaymentGateway paymentGateway(PaymentProperties props, RestClient.Builder builder) {   // parameters are injected
        RestClient client = builder.baseUrl(props.baseUrl()).build();
        return new StripePaymentGateway(client, props.apiKey());
    }

    @Bean(initMethod = "start", destroyMethod = "stop")
    public FraudScoringClient fraudScoringClient() {
        return new FraudScoringClient(Duration.ofSeconds(2));
    }

    @Bean
    public OrderService orderService(OrderRepository repository, PaymentGateway paymentGateway) {
        return new OrderService(repository, paymentGateway);
    }
}
```

### Full vs lite mode

| | `@Configuration` (full, `proxyBeanMethods = true`) | `@Configuration(proxyBeanMethods = false)` or `@Bean` in `@Component` (lite) |
| --- | --- | --- |
| Class | CGLIB-proxied subclass | Plain class |
| Calling one `@Bean` method from another | Returns the **same singleton** | Creates a **new object** (plain method call) |
| Startup cost | Slightly higher | Lower (Boot's own auto-configurations use lite mode) |

```java
@Configuration
public class AppConfig {
    @Bean public Clock clock() { return Clock.systemUTC(); }
    @Bean public PromotionService promotions() { return new PromotionService(clock()); }   // same Clock bean (full mode)
}
```

Prefer method **parameters** for dependencies; then lite mode works the same and intent is clearer.

### Key takeaways

- `@Configuration` + `@Bean` declare beans in type-safe Java code.
- `@Bean` method parameters are injected by the container.
- Full mode proxies inter-bean method calls; lite mode doesn't, so prefer parameters.

---

## 2.7 Annotation-Based Configuration

Annotate your classes with **stereotypes** and let Spring discover them:

```java
@Repository
public class JdbcProductRepository implements ProductRepository {
    private final JdbcClient jdbc;
    public JdbcProductRepository(JdbcClient jdbc) { this.jdbc = jdbc; }
    public Optional<Product> findBySku(String sku) {
        return jdbc.sql("SELECT * FROM products WHERE sku = :sku").param("sku", sku).query(Product.class).optional();
    }
}

@Service
public class CatalogService {
    private final ProductRepository products;
    public CatalogService(ProductRepository products) { this.products = products; }   // single constructor: no @Autowired needed
}

@RestController
@RequestMapping("/api/products")
public class ProductController {
    private final CatalogService catalog;
    public ProductController(CatalogService catalog) { this.catalog = catalog; }
}
```

| Annotation | Purpose |
| --- | --- |
| `@Component`, `@Service`, `@Repository`, `@Controller`, `@RestController` | Register the class as a bean |
| `@Autowired`, `@Qualifier`, `@Primary`, `@Value` | Influence injection |
| `@Scope`, `@Lazy` | Scope and initialization |
| `@PostConstruct`, `@PreDestroy` | Lifecycle |
| `@Configuration`, `@Bean`, `@ComponentScan`, `@Import` | Configuration |

Part 5 is a complete reference for these annotations.

### Key takeaways

- Stereotype annotations register your classes as beans through component scanning.
- Constructor injection needs no annotation when there's a single constructor.
- Annotations keep configuration close to code.

---

## 2.8 Component Scanning

**Component scanning** searches packages for classes annotated with `@Component` (or annotations meta-annotated with it) and registers them as beans.

```java
@Configuration
@ComponentScan(basePackages = "com.shopsphere")              // scan this package and subpackages
public class ShopConfig { }

@ComponentScan(
    basePackageClasses = ShopApplication.class,               // type-safe alternative to strings
    excludeFilters = @ComponentScan.Filter(type = FilterType.REGEX, pattern = "com\\.shopsphere\\.legacy\\..*"),
    includeFilters = @ComponentScan.Filter(type = FilterType.ANNOTATION, classes = Plugin.class))
```

```mermaid
flowchart TB
    APP["@SpringBootApplication<br/>com.shopsphere.ShopApplication"] -->|scans| P1[com.shopsphere.order]
    APP -->|scans| P2[com.shopsphere.product]
    APP -->|scans| P3[com.shopsphere.payment]
    X["com.other.lib<br/>(NOT scanned)"]
```

`@SpringBootApplication` includes `@ComponentScan` for its **own package and subpackages**. That's why the main class belongs in the root package (`com.shopsphere`). Classes outside it aren't found unless you add packages or `@Import` them.

| Filter type | Matches by |
| --- | --- |
| `ANNOTATION` | Annotation present |
| `ASSIGNABLE_TYPE` | Class or its subtypes |
| `REGEX`, `ASPECTJ` | Class name patterns |
| `CUSTOM` | Your `TypeFilter` |

Scanning happens at startup; Spring can use a precomputed index or AOT processing to speed it up.

### Key takeaways

- Component scanning registers annotated classes from given packages and subpackages.
- Put the `@SpringBootApplication` class in the root package.
- Use include/exclude filters to control what's registered.

---

## 2.9 Bean Registration

Ways to register beans, from most to least common:

| Method | Example |
| --- | --- |
| Stereotype + scanning | `@Service class OrderService` |
| `@Bean` method | `@Bean PaymentGateway paymentGateway()` |
| `@Import` | `@Import({PaymentConfig.class, AuditService.class})` |
| `BeanRegistrar` (Spring Framework 7) | Programmatic, AOT-friendly registration |
| `GenericApplicationContext.registerBean` | Functional registration |
| `BeanDefinitionRegistryPostProcessor` | Framework-level dynamic registration |
| `ImportBeanDefinitionRegistrar` / `ImportSelector` | Used by `@Enable...` annotations |

### Programmatic registration with `BeanRegistrar` (Spring Framework 7)

```java
public class NotificationBeans implements BeanRegistrar {
    @Override
    public void register(BeanRegistry registry, Environment env) {
        registry.registerBean("emailSender", SmtpEmailSender.class);
        if (env.matchesProfiles("prod")) {
            registry.registerBean("smsSender", TwilioSmsSender.class,
                    spec -> spec.supplier(ctx -> new TwilioSmsSender(ctx.bean(TwilioProperties.class))));
        }
    }
}

@Configuration
@Import(NotificationBeans.class)
public class NotificationConfig { }
```

### Functional registration

```java
var ctx = new GenericApplicationContext();
ctx.registerBean(Clock.class, Clock::systemUTC);
ctx.registerBean(PromotionService.class, () -> new PromotionService(ctx.getBean(Clock.class)));
ctx.refresh();
```

Bean names default to the decapitalized class name (`orderService`) for scanned components and to the method name for `@Bean` methods.

### Key takeaways

- Most beans are registered by scanning or `@Bean` methods; `@Import` pulls in configuration explicitly.
- Spring Framework 7's `BeanRegistrar` enables programmatic, conditional registration.
- Default bean names come from the class or method name.

---

## 2.10 Bean Initialization and Destruction Callbacks

| Mechanism | Initialization | Destruction | Notes |
| --- | --- | --- | --- |
| Jakarta annotations (preferred) | `@PostConstruct` | `@PreDestroy` | `jakarta.annotation.*` |
| `@Bean` attributes | `@Bean(initMethod = "start")` | `@Bean(destroyMethod = "stop")` | For third-party classes you can't annotate |
| Spring interfaces | `InitializingBean.afterPropertiesSet()` | `DisposableBean.destroy()` | Couples code to Spring |
| Inferred destroy | — | `close()`/`shutdown()` called automatically for `@Bean`s | Default `destroyMethod = "(inferred)"` |
| `SmartLifecycle` | `start()` after all beans are ready | `stop()` before destruction, ordered by phase | For background components (consumers, schedulers) |

```java
@Component
public class ExchangeRateCache {

    private final ExchangeRateClient client;
    private final ScheduledExecutorService refresher = Executors.newSingleThreadScheduledExecutor();
    private volatile Map<String, BigDecimal> rates = Map.of();

    public ExchangeRateCache(ExchangeRateClient client) { this.client = client; }

    @PostConstruct
    void init() {                                       // dependencies are injected by now
        rates = client.fetchAll();
        refresher.scheduleWithFixedDelay(() -> rates = client.fetchAll(), 5, 5, TimeUnit.MINUTES);
    }

    @PreDestroy
    void shutdown() {                                   // release resources on context close
        refresher.shutdownNow();
    }
}
```

**Don't** do heavy or failure-prone work in constructors or `@PostConstruct` if the app should start even when a dependency is down (e.g. remote calls): consider lazy loading or doing it in an `ApplicationRunner`/`SmartLifecycle` with retries.

### Key takeaways

- Use `@PostConstruct`/`@PreDestroy` for your classes and `initMethod`/`destroyMethod` for third-party ones.
- `@Bean` close/shutdown methods are inferred automatically.
- `SmartLifecycle` controls start/stop ordering of background components.

---

## 2.11 ApplicationContext Events

The `ApplicationContext` is an **event bus**: beans publish events; listeners react, decoupling components.

### Custom events

```java
public record OrderPlacedEvent(long orderId, String customerEmail, BigDecimal total) { }   // any object (Spring 4.2+)

@Service
public class OrderService {
    private final ApplicationEventPublisher events;
    private final OrderRepository orders;

    public OrderService(ApplicationEventPublisher events, OrderRepository orders) {
        this.events = events; this.orders = orders;
    }

    @Transactional
    public Order place(Order order) {
        Order saved = orders.save(order);
        events.publishEvent(new OrderPlacedEvent(saved.id(), saved.email(), saved.total()));
        return saved;
    }
}

@Component
public class OrderNotifications {
    @EventListener
    public void onOrderPlaced(OrderPlacedEvent e) {                    // synchronous, same thread
        System.out.println("Send confirmation to " + e.customerEmail());
    }

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT) // only if the transaction commits
    public void afterCommit(OrderPlacedEvent e) { /* e.g. trigger shipping */ }

    @Async                                                             // asynchronous (needs @EnableAsync)
    @EventListener(condition = "#e.total > 1000")                      // SpEL filter
    public void bigOrder(OrderPlacedEvent e) { /* notify sales team */ }
}
```

### Built-in context events

| Event | When |
| --- | --- |
| `ContextRefreshedEvent` | Context initialized or refreshed |
| `ContextStartedEvent` / `ContextStoppedEvent` | `start()` / `stop()` called |
| `ContextClosedEvent` | Context closing |
| Spring Boot events | `ApplicationStartingEvent` ... `ApplicationReadyEvent` (section 10.8) |

```mermaid
sequenceDiagram
    participant S as OrderService
    participant P as ApplicationEventPublisher
    participant L1 as OrderNotifications
    participant L2 as LoyaltyPoints
    S->>P: publishEvent(OrderPlacedEvent)
    P->>L1: onOrderPlaced
    P->>L2: onOrderPlaced
    Note over P: synchronous by default, @Async or @TransactionalEventListener change timing
```

In-process events are lost if the JVM crashes; for cross-service or guaranteed delivery, use the transactional outbox and a broker (see the async messaging guide). Spring Modulith adds persistent event publication on top of these events.

### Key takeaways

- Publish any object as an event; consume with `@EventListener`.
- Listeners are synchronous by default; use `@Async` or `@TransactionalEventListener` to change timing.
- In-memory events decouple components within one application, not across services.

---

## 2.12 BeanFactoryPostProcessor and BeanPostProcessor

These are the container's two main **extension points**.

```mermaid
flowchart LR
    DEFS[Bean definitions] --> BFPP["BeanFactoryPostProcessor<br/>modify DEFINITIONS<br/>(before any bean is created)"]
    BFPP --> INST[Instantiate beans]
    INST --> BPP["BeanPostProcessor<br/>modify / wrap INSTANCES<br/>(before and after init)"]
    BPP --> READY[Ready beans]
```

| | `BeanFactoryPostProcessor` | `BeanPostProcessor` |
| --- | --- | --- |
| Operates on | Bean **definitions** (metadata) | Bean **instances** |
| When | After definitions load, before instantiation | Around each bean's initialization |
| Examples in Spring | `PropertySourcesPlaceholderConfigurer` (resolves `${...}`), `ConfigurationClassPostProcessor` (processes `@Configuration`) | `AutowiredAnnotationBeanPostProcessor` (`@Autowired`), `CommonAnnotationBeanPostProcessor` (`@PostConstruct`), AOP auto-proxy creators |

### BeanPostProcessor example: timing proxies for `@Timed` beans

```java
@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.TYPE)
public @interface LogExecutionTime { }

@Component
public class LogExecutionTimePostProcessor implements BeanPostProcessor {
    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) {
        if (!bean.getClass().isAnnotationPresent(LogExecutionTime.class)) return bean;
        ProxyFactory factory = new ProxyFactory(bean);
        factory.addAdvice((MethodInterceptor) invocation -> {
            long start = System.nanoTime();
            try { return invocation.proceed(); }
            finally {
                System.out.printf("%s.%s took %d µs%n", beanName, invocation.getMethod().getName(),
                        (System.nanoTime() - start) / 1000);
            }
        });
        return factory.getProxy();                     // the container now hands out the proxy
    }
}
```

### BeanFactoryPostProcessor example: inspect or adjust definitions

```java
@Component
public class LazyReportsPostProcessor implements BeanFactoryPostProcessor {
    @Override
    public void postProcessBeanFactory(ConfigurableListableBeanFactory factory) {
        for (String name : factory.getBeanDefinitionNames()) {
            BeanDefinition def = factory.getBeanDefinition(name);
            if (def.getBeanClassName() != null && def.getBeanClassName().contains(".report.")) {
                def.setLazyInit(true);                 // make all report beans lazy
            }
        }
    }
}
```

| Rule | Why |
| --- | --- |
| Declare `BeanFactoryPostProcessor` `@Bean` methods as `static` | They must be created before other beans; static avoids instantiating the configuration class early |
| `BeanPostProcessor`s are created early | Beans they depend on aren't eligible for all post-processing (Spring logs "not eligible for getting processed by all BeanPostProcessors") |
| Application code rarely needs these | Prefer AOP (Part 13) or configuration properties |

### Key takeaways

- `BeanFactoryPostProcessor` changes bean definitions before creation; `BeanPostProcessor` changes or wraps instances.
- Many Spring features (`@Autowired`, `@PostConstruct`, AOP, placeholders) are implemented through them.
- Use them for framework-level customization; prefer higher-level features in application code.

---

## Part 2 exercises

1. Start an `AnnotationConfigApplicationContext` without Spring Boot and retrieve a bean.
2. Configure the same three beans with XML, Java config and annotations; compare.
3. Log every lifecycle callback of a bean (constructor, aware, `@PostConstruct`, `afterPropertiesSet`, `@PreDestroy`, `destroy`).
4. Publish an `OrderPlacedEvent` and handle it with a synchronous and a `@TransactionalEventListener`; roll back the transaction and observe the difference.
5. Write a `BeanPostProcessor` that logs the name of every bean wrapped in a proxy.

---

# Part 3: Dependency Injection (DI)

**Learning objectives:** apply constructor, setter and field injection and choose correctly; use `@Autowired`, `@Qualifier`, `@Primary` and `@Value`; handle multiple implementations; understand and resolve circular dependencies; follow DI best practices.

## 3.1 What is Dependency Injection?

**Dependency injection** is a design pattern in which an object receives the objects it depends on (its **dependencies**) from an external source rather than creating them itself.

```mermaid
flowchart LR
    subgraph without["Without DI"]
        A1[CheckoutService] -->|creates| B1[StripeGateway]
        A1 -->|creates| C1[SmtpMailer]
    end
    subgraph with["With DI"]
        INJ[Injector / container] -->|provides| A2[CheckoutService]
        B2["PaymentGateway<br/>(StripeGateway)"] --> INJ
        C2["Mailer<br/>(SmtpMailer)"] --> INJ
    end
```

| Term | Meaning |
| --- | --- |
| Dependency | An object another object needs (`PaymentGateway` for `CheckoutService`) |
| Client | The object that uses dependencies |
| Injector | Who provides them (Spring container, or a test) |
| Injection point | Constructor, setter or field |

DI implements the **Dependency Inversion Principle**: high-level modules depend on abstractions, not concrete low-level modules (section 12.8).

### Key takeaways

- DI provides dependencies from outside instead of creating them inside.
- Clients depend on abstractions; the injector chooses implementations.
- Spring is the injector in Spring applications; tests can be injectors too.

---

## 3.2 Constructor Injection

```java
@Service
public class CheckoutService {
    private final CartRepository carts;                  // final: must be set, can't change
    private final PaymentGateway payments;
    private final Clock clock;

    public CheckoutService(CartRepository carts, PaymentGateway payments, Clock clock) {
        this.carts = carts;
        this.payments = payments;
        this.clock = clock;
    }
}
```

| Advantage | Why |
| --- | --- |
| Immutability | Fields can be `final` |
| Required dependencies enforced | Object can't exist without them |
| Testable without Spring | `new CheckoutService(fakeCarts, fakePayments, fixedClock)` |
| Visible design smells | A constructor with 8 parameters signals too many responsibilities |
| Fails fast | Missing beans fail at startup |

Since Spring 4.3, a class with a **single constructor** doesn't need `@Autowired`. With Lombok, `@RequiredArgsConstructor` generates the constructor for `final` fields.

### Key takeaways

- Constructor injection makes dependencies explicit, required and immutable.
- No `@Autowired` is needed for a single constructor.
- It's the recommended default.

---

## 3.3 Setter Injection

```java
@Service
public class ReportService {
    private ReportFormatter formatter = new PlainTextFormatter();     // sensible default

    @Autowired(required = false)                                      // optional dependency
    public void setFormatter(ReportFormatter formatter) {
        this.formatter = formatter;
    }
}
```

| Use when | Drawbacks |
| --- | --- |
| The dependency is **optional** with a default | Object may be used before setters run (partially initialized) |
| Reconfiguration after creation is genuinely needed | Fields can't be `final` |
| Breaking rare circular dependencies (last resort) | Dependencies are less visible |

For optional dependencies, alternatives often read better: `ObjectProvider<ReportFormatter>` or `Optional<ReportFormatter>` in the constructor.

```java
public ReportService(ObjectProvider<ReportFormatter> formatter) {
    this.formatter = formatter.getIfAvailable(PlainTextFormatter::new);
}
```

### Key takeaways

- Setter injection suits optional, changeable dependencies.
- It allows partially initialized objects and non-final fields.
- `ObjectProvider`/`Optional` constructor parameters are often a better way to express optionality.

---

## 3.4 Field Injection

```java
@Service
public class LegacyOrderService {
    @Autowired private OrderRepository orders;        // injected via reflection
    @Autowired private PaymentGateway payments;
}
```

| Looks convenient | But |
| --- | --- |
| Least code | Can't make fields `final` |
| | Hidden dependencies: not visible in the API |
| | Requires Spring (or reflection) to test; `new LegacyOrderService()` leaves nulls |
| | Easy to accumulate too many dependencies unnoticed |
| | NPEs if used outside the container |

Field injection is acceptable in **test classes** (`@Autowired MockMvc mvc;`) and sometimes in configuration classes, but not in production components.

### Key takeaways

- Field injection uses reflection on private fields.
- It hides dependencies and hurts testability and immutability.
- Avoid it in production code; it's fine in tests.

---

## 3.5 Constructor vs. Setter vs. Field Injection

| Criterion | Constructor | Setter | Field |
| --- | --- | --- | --- |
| Immutability (`final`) | ✓ | ✗ | ✗ |
| Required dependencies enforced | ✓ | ✗ | ✗ |
| Optional dependencies | Via `Optional`/`ObjectProvider` | ✓ natural | ✓ (`required = false`) |
| Testability without Spring | ✓ | ✓ (call setters) | ✗ (reflection) |
| Visibility of dependencies | ✓ | Partial | ✗ |
| Circular dependency handling | Fails fast (good signal) | Can resolve | Can resolve |
| Recommended | **Default** | Optional deps | Tests only |

```mermaid
flowchart TD
    Q{Is the dependency required?} -->|yes| CTOR[Constructor injection]
    Q -->|no| OPT{Default available?}
    OPT -->|yes| SET["Setter or ObjectProvider in constructor"]
    OPT -->|no| PROV["Optional / ObjectProvider in constructor"]
```

### Key takeaways

- Constructor injection is the default for required dependencies.
- Setter injection or `ObjectProvider` handle optional ones.
- Field injection belongs in tests only.

---

## 3.6 @Autowired Annotation

`@Autowired` marks an injection point that Spring resolves **by type**.

```java
@Component
public class Examples {
    private final PriceCalculator calculator;

    @Autowired                                                    // optional on a single constructor
    public Examples(PriceCalculator calculator) { this.calculator = calculator; }

    @Autowired
    public void configure(TaxRules rules, CurrencyConverter converter) { }   // any method with parameters

    @Autowired(required = false)
    private AuditLogger audit;                                     // null if no bean exists

    @Autowired
    private List<DiscountRule> rules;                              // ALL beans of the type, ordered by @Order

    @Autowired
    private Map<String, PaymentGateway> gatewaysByName;            // bean name → bean
}
```

### Resolution algorithm

```mermaid
flowchart TD
    A["Find beans matching the type"] --> B{How many?}
    B -->|0| C{"required?"}
    C -->|yes| ERR1["NoSuchBeanDefinitionException"]
    C -->|no| NULL["null / skip / Optional.empty()"]
    B -->|1| OK[Inject it]
    B -->|many| D{"@Qualifier matches one?"}
    D -->|yes| OK
    D -->|no| E{"exactly one @Primary?"}
    E -->|yes| OK
    E -->|no| F{"a bean name matches the parameter/field name?"}
    F -->|yes| OK
    F -->|no| ERR2["NoUniqueBeanDefinitionException"]
```

JSR-330 `@jakarta.inject.Inject` works similarly (without `required`).

### Key takeaways

- `@Autowired` injects by type into constructors, methods and fields.
- Collections and maps receive all matching beans.
- Ambiguity is resolved by `@Qualifier`, then `@Primary`, then name matching.

---

## 3.7 @Qualifier Annotation

When several beans share a type, `@Qualifier` selects one by name or by a custom qualifier.

```java
public interface NotificationSender { void send(String to, String message); }

@Component("emailSender")
public class EmailSender implements NotificationSender { public void send(String to, String m) { } }

@Component("smsSender")
public class SmsSender implements NotificationSender { public void send(String to, String m) { } }

@Service
public class ShippingNotifier {
    private final NotificationSender sender;

    public ShippingNotifier(@Qualifier("smsSender") NotificationSender sender) {
        this.sender = sender;
    }
}
```

### Custom qualifier annotations (type-safe)

```java
@Qualifier
@Retention(RetentionPolicy.RUNTIME)
@Target({ ElementType.FIELD, ElementType.PARAMETER, ElementType.TYPE, ElementType.METHOD })
public @interface Channel {
    Type value();
    enum Type { EMAIL, SMS, PUSH }
}

@Component @Channel(Channel.Type.EMAIL)
public class EmailSender implements NotificationSender { /* ... */ }

@Service
public class InvoiceService {
    public InvoiceService(@Channel(Channel.Type.EMAIL) NotificationSender sender) { /* ... */ }
}
```

### Key takeaways

- `@Qualifier` picks a specific bean when several match the type.
- Qualify by bean name, or better by custom qualifier annotations.
- Qualifiers on the injection point must match qualifiers on the bean.

---

## 3.8 @Primary Annotation

`@Primary` marks the **default** bean when several candidates exist.

```java
@Configuration
public class ClockConfig {
    @Bean @Primary
    public Clock systemClock() { return Clock.systemUTC(); }      // used unless otherwise qualified

    @Bean
    public Clock berlinClock() { return Clock.system(ZoneId.of("Europe/Berlin")); }
}

@Service
public class PromotionService {
    public PromotionService(Clock clock) { }                                       // gets systemClock
}

@Service
public class StoreHoursService {
    public StoreHoursService(@Qualifier("berlinClock") Clock clock) { }            // qualifier overrides primary
}
```

| | `@Primary` | `@Qualifier` |
| --- | --- | --- |
| Declared on | The bean | The injection point (and optionally the bean) |
| Effect | Default choice | Explicit choice |
| Precedence | Lower | Higher |

`@Fallback` (Spring Framework 6.2+) is the opposite: a bean used only if no other candidate is available.

### Key takeaways

- `@Primary` makes one bean the default among several of the same type.
- `@Qualifier` at an injection point overrides `@Primary`.
- `@Fallback` marks a bean used only when nothing else matches.

---

## 3.9 @Value Annotation

`@Value` injects values from properties, environment variables or SpEL expressions.

```java
@Service
public class ShippingService {

    private final BigDecimal freeShippingThreshold;
    private final String warehouse;
    private final List<String> countries;
    private final Duration timeout;

    public ShippingService(
            @Value("${shop.shipping.free-threshold:50.00}") BigDecimal freeShippingThreshold,   // with default
            @Value("${shop.shipping.warehouse}") String warehouse,                             // required
            @Value("${shop.shipping.countries:DE,FR,NL}") List<String> countries,               // comma-separated → List
            @Value("${shop.shipping.timeout:5s}") Duration timeout) {                           // converted to Duration
        this.freeShippingThreshold = freeShippingThreshold;
        this.warehouse = warehouse;
        this.countries = countries;
        this.timeout = timeout;
    }

    @Value("#{${shop.shipping.max-weight-kg:30} * 1000}")          // SpEL: arithmetic on a property
    private int maxWeightGrams;

    @Value("#{systemProperties['user.region'] ?: 'EU'}")           // SpEL with Elvis operator
    private String region;
}
```

| Syntax | Meaning |
| --- | --- |
| `${key}` | Property placeholder (fails if missing) |
| `${key:default}` | With default |
| `#{expression}` | SpEL expression |
| `#{@beanName.method()}` | Call a bean in SpEL |

For groups of related settings, prefer `@ConfigurationProperties` (section 8.4), which is type-safe, validated and documented.

### Key takeaways

- `@Value` injects property values (with defaults) and SpEL results.
- Spring converts strings to numbers, lists, durations and more.
- Use `@ConfigurationProperties` for structured configuration.

---

## 3.10 Handling Multiple Implementations

ShopSphere supports several payment providers. Strategies:

```java
public interface PaymentGateway {
    String provider();                     // "stripe", "paypal", "invoice"
    PaymentResult charge(Order order);
}

@Component class StripeGateway implements PaymentGateway { public String provider() { return "stripe"; } /*...*/ }
@Component class PayPalGateway implements PaymentGateway { public String provider() { return "paypal"; } /*...*/ }
@Component class InvoiceGateway implements PaymentGateway { public String provider() { return "invoice"; } /*...*/ }
```

### 1. Inject all and select at runtime (strategy pattern)

```java
@Service
public class PaymentRouter {
    private final Map<String, PaymentGateway> byProvider;

    public PaymentRouter(List<PaymentGateway> gateways) {
        this.byProvider = gateways.stream().collect(Collectors.toMap(PaymentGateway::provider, g -> g));
    }

    public PaymentResult pay(Order order) {
        PaymentGateway gw = byProvider.get(order.paymentMethod());
        if (gw == null) throw new IllegalArgumentException("Unsupported payment method " + order.paymentMethod());
        return gw.charge(order);
    }
}
```

### 2. Choose one by configuration

```java
@Configuration
public class PaymentConfig {
    @Bean
    @ConditionalOnProperty(name = "shop.payment.provider", havingValue = "stripe", matchIfMissing = true)
    PaymentGateway stripe() { return new StripeGateway(); }

    @Bean
    @ConditionalOnProperty(name = "shop.payment.provider", havingValue = "paypal")
    PaymentGateway paypal() { return new PayPalGateway(); }
}
```

### 3. Default plus explicit picks

`@Primary` on the common one, `@Qualifier` where a specific one is needed (sections 3.7 and 3.8).

### 4. Ordered chain

```java
@Component @Order(1) class FraudCheckRule implements OrderRule { }
@Component @Order(2) class StockRule implements OrderRule { }

public OrderValidator(List<OrderRule> rules) { /* applied in @Order order */ }
```

| Situation | Strategy |
| --- | --- |
| Choose per request | Inject `List`/`Map`, route at runtime |
| Choose per environment | Conditional beans or profiles |
| One default, occasional exceptions | `@Primary` + `@Qualifier` |
| Apply all in sequence | `List` with `@Order` |

### Key takeaways

- Inject `List` or `Map` of implementations to choose at runtime.
- Use conditions or profiles to activate one implementation per environment.
- Combine `@Primary`, `@Qualifier` and `@Order` for defaults, explicit choices and ordering.

---

## 3.11 Circular Dependencies

A **circular dependency** occurs when beans depend on each other directly or indirectly.

```java
@Service
public class OrderService {
    public OrderService(CustomerService customers) { }     // needs CustomerService
}

@Service
public class CustomerService {
    public CustomerService(OrderService orders) { }        // needs OrderService
}
```

```
***************************
APPLICATION FAILED TO START
***************************
The dependencies of some of the beans in the application context form a cycle:
┌─────┐
|  orderService defined in file [.../OrderService.class]
↑     ↓
|  customerService defined in file [.../CustomerService.class]
└─────┘
```

```mermaid
flowchart LR
    O[OrderService] --> C[CustomerService]
    C --> O
```

Since Spring Boot 2.6, circular references are **prohibited by default** (`spring.main.allow-circular-references=false`). That's intentional: cycles indicate a design problem.

### Fixes (best first)

| Fix | How |
| --- | --- |
| **Redesign**: extract the shared logic | Move what both need into a third service (`CustomerOrderHistoryService`) |
| Use events | `OrderService` publishes `OrderPlacedEvent`; `CustomerService` listens (no direct reference) |
| Depend on a narrower interface | Break the cycle at an abstraction |
| `@Lazy` on one injection point | Injects a lazy proxy; resolves the cycle at first use (hides the smell) |
| `ObjectProvider<T>` | Look up the other bean when needed |
| Setter injection | Spring can resolve singleton setter cycles if allowed (not recommended) |

```java
@Service
public class CustomerService {
    private final ObjectProvider<OrderService> orders;      // looked up lazily
    public CustomerService(ObjectProvider<OrderService> orders) { this.orders = orders; }
    public int orderCount(long customerId) { return orders.getObject().countFor(customerId); }
}
```

### Key takeaways

- Circular dependencies fail at startup by default in Spring Boot, which flags a design issue.
- Fix them by extracting shared logic or using events.
- `@Lazy` and `ObjectProvider` are workarounds, not designs.

---

## 3.12 Best Practices for Dependency Injection

| Practice | Why |
| --- | --- |
| Constructor injection with `final` fields | Required, immutable, testable |
| Depend on interfaces for things that vary (gateways, senders) | Swappable implementations, easy fakes |
| Don't create interfaces for everything | Single-implementation services can be concrete classes |
| Keep constructors small (≤ 4–5 dependencies) | More signals too many responsibilities |
| No logic in constructors beyond assignment and validation | Startup stays fast and predictable |
| Avoid `ApplicationContext.getBean()` in business code (service locator) | Hides dependencies |
| Avoid static access to beans | Breaks testability |
| Inject configuration as typed objects (`@ConfigurationProperties`) | Validation, clarity |
| Inject `Clock` instead of calling `Instant.now()` | Testable time |
| No circular dependencies | Clear layering |
| Use `@Qualifier` with custom annotations rather than strings | Type safety |
| Prefer `ObjectProvider` for optional or lazy dependencies | Explicit intent |

```java
// Testable design: everything injected, including time
@Service
public class CouponService {
    private final CouponRepository coupons;
    private final Clock clock;

    public CouponService(CouponRepository coupons, Clock clock) {
        this.coupons = coupons;
        this.clock = clock;
    }

    public boolean isValid(String code) {
        return coupons.findByCode(code)
                .map(c -> c.expiresAt().isAfter(Instant.now(clock)))
                .orElse(false);
    }
}
```

### Key takeaways

- Constructor injection, small constructors, interfaces where variation exists.
- Avoid service locators, static access and circular dependencies.
- Inject configuration and time as dependencies for testability.

---

## Part 3 exercises

1. Write `CheckoutService` three times with constructor, setter and field injection; write a plain unit test for each and compare.
2. Register three `NotificationSender` implementations and inject them via `@Qualifier`, a custom qualifier annotation, `@Primary` and a `Map`.
3. Create a circular dependency, read the startup error, then fix it by publishing an event.
4. Inject a `Duration`, a `List<String>` and a SpEL-computed value with `@Value`; then move them into a `@ConfigurationProperties` record.

---

# Part 4: Spring Beans and Bean Scopes

**Learning objectives:** define beans and how the container manages them; use every built-in scope correctly, including web scopes; create a custom scope; choose lazy or eager initialization; understand naming and conditional registration.

## 4.1 What is a Spring Bean?

A **Spring bean** is any object instantiated, assembled and managed by the Spring container. Each bean has a **bean definition** describing how to create it.

| Bean definition property | Example |
| --- | --- |
| Class (or factory method) | `com.shopsphere.order.OrderService` / `@Bean orderService()` |
| Name and aliases | `orderService` |
| Scope | `singleton` |
| Constructor arguments / properties | `OrderRepository`, `PaymentGateway` |
| Lazy initialization | `false` |
| Init / destroy methods | `init`, `close` |
| Primary, qualifiers, depends-on | `@Primary`, `@DependsOn("flyway")` |

```java
// A bean: managed by Spring
@Service
public class OrderService { }

// NOT a bean: created by your own code; Spring doesn't inject or proxy it
OrderService manual = new OrderService();     // @Transactional, @Autowired etc. have no effect here
```

Beans are the unit Spring can inject, configure, proxy (transactions, security, caching) and observe. Domain objects such as `Order` entities or DTOs are usually **not** beans; they're created per request or loaded from the database.

### Key takeaways

- A bean is an object whose creation and lifecycle are managed by the container.
- Bean definitions specify class, scope, dependencies and callbacks.
- Spring features like `@Transactional` work only on beans obtained from the container.

---

## 4.2 Bean Registration and Management

```java
try (var ctx = new AnnotationConfigApplicationContext(ShopConfig.class)) {
    // Retrieval
    OrderService byType = ctx.getBean(OrderService.class);
    OrderService byName = ctx.getBean("orderService", OrderService.class);
    Map<String, PaymentGateway> all = ctx.getBeansOfType(PaymentGateway.class);
    ObjectProvider<AuditLogger> optional = ctx.getBeanProvider(AuditLogger.class);

    // Introspection
    String[] names = ctx.getBeanDefinitionNames();
    boolean exists = ctx.containsBean("orderService");
    boolean singleton = ctx.isSingleton("orderService");
    Class<?> type = ctx.getType("orderService");
    String[] withAnnotation = ctx.getBeanNamesForAnnotation(Service.class);
}
```

| Management aspect | Container behavior |
| --- | --- |
| Creation order | Dependencies first; `@DependsOn` forces ordering without injection |
| Sharing | Per scope (one per container for singletons) |
| Proxies | Created when AOP features apply |
| Overriding | Defining two beans with the same name fails in Spring Boot (`spring.main.allow-bean-definition-overriding=false`) |
| Destruction | Reverse dependency order on context close |

Calling `getBean` in application code is a service-locator anti-pattern; inject instead. Introspection is useful in tests and diagnostics (or via the Actuator `beans` endpoint, section 14.7).

### Key takeaways

- The container registers, retrieves, orders, shares, proxies and destroys beans.
- Duplicate bean names fail fast in Spring Boot.
- Prefer injection over `getBean` lookups.

---

## 4.3 Singleton Scope

**Singleton** (the default): **one instance per Spring container**, shared by every injection point.

```java
@Service                                   // singleton by default
public class ProductCatalog {
    private final Map<String, Product> cache = new ConcurrentHashMap<>();   // shared by all threads!
}
```

```mermaid
flowchart LR
    C1[OrderController] --> S["ProductCatalog<br/>(single instance)"]
    C2[CartService] --> S
    C3[SearchService] --> S
```

| Point | Detail |
| --- | --- |
| Spring singleton ≠ GoF singleton | One per container, not per JVM/classloader; nothing stops `new` |
| Created eagerly | At context startup (unless lazy) |
| Thread safety | Singletons are shared by concurrent requests: keep them **stateless** or use thread-safe state |
| Destruction | Container calls destroy callbacks on shutdown |

```java
// BUG: request-specific state in a singleton
@Service
public class PriceCalculator {
    private BigDecimal runningTotal = BigDecimal.ZERO;      // shared between concurrent requests!
    public BigDecimal add(BigDecimal price) { runningTotal = runningTotal.add(price); return runningTotal; }
}
```

### Key takeaways

- Singleton is the default: one shared instance per container.
- Singletons must be stateless or thread-safe.
- Most services, repositories and controllers are singletons.

---

## 4.4 Prototype Scope

**Prototype:** a **new instance every time** the bean is requested (injected or looked up).

```java
@Component
@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
public class ImportJob {
    private final List<String> errors = new ArrayList<>();      // per-instance state is fine
    private int processed;
    public void run(Path file) { /* ... */ }
}
```

### The singleton-holds-prototype trap

```java
@Service
public class ImportService {
    private final ImportJob job;                       // injected ONCE when ImportService is created
    public ImportService(ImportJob job) { this.job = job; }   // every call reuses the same "prototype"!
}
```

Fixes:

```java
@Service
public class ImportService {
    private final ObjectProvider<ImportJob> jobs;
    public ImportService(ObjectProvider<ImportJob> jobs) { this.jobs = jobs; }

    public void importFile(Path file) {
        ImportJob job = jobs.getObject();              // new instance per call
        job.run(file);
    }
}

// Or a lookup method (Spring generates the implementation)
@Service
public abstract class ImportService2 {
    @Lookup
    protected abstract ImportJob newJob();
}
```

| | Singleton | Prototype |
| --- | --- | --- |
| Instances | One per container | One per request for the bean |
| Created | At startup | On each request |
| Destroy callbacks | Called | **Not called** (container doesn't track them) |
| State | Must be thread-safe | Can hold per-use state |

### Key takeaways

- Prototype creates a fresh instance on every lookup or injection.
- Injecting a prototype into a singleton happens once; use `ObjectProvider` or `@Lookup` for fresh instances.
- The container doesn't destroy prototypes; clean them up yourself.

---

## 4.5 Request Scope

**Request scope** (web applications): one instance **per HTTP request**.

```java
@Component
@RequestScope                       // = @Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class RequestContext {
    private final String requestId = UUID.randomUUID().toString();
    private String customerId;
    public String requestId() { return requestId; }
    public void setCustomerId(String id) { this.customerId = id; }
    public String customerId() { return customerId; }
}

@Service
public class AuditService {                        // singleton
    private final RequestContext ctx;              // actually a scoped PROXY
    public AuditService(RequestContext ctx) { this.ctx = ctx; }
    public void record(String action) {
        log.info("[{}] customer={} action={}", ctx.requestId(), ctx.customerId(), action);   // resolves to this request's instance
    }
}
```

### Scoped proxies

A singleton is created once, but a request-scoped bean exists per request. Spring injects a **proxy** that, on every call, looks up the instance bound to the current request.

```mermaid
flowchart LR
    AS["AuditService (singleton)"] --> PX["RequestContext proxy"]
    PX -->|"request A"| RA["RequestContext for A"]
    PX -->|"request B"| RB["RequestContext for B"]
```

Calling a request-scoped bean outside a request (e.g. in a `@Scheduled` job or a new thread) throws `IllegalStateException: No thread-bound request found`.

### Key takeaways

- Request scope gives one bean instance per HTTP request.
- Inject it into singletons through a scoped proxy (the default with `@RequestScope`).
- It works only on request-handling threads.

---

## 4.6 Session Scope

**Session scope:** one instance **per HTTP session** (per user across requests).

```java
@Component
@SessionScope
public class RecentlyViewed implements Serializable {             // sessions may be serialized/replicated
    private final Deque<String> skus = new ArrayDeque<>();

    public void add(String sku) {
        skus.remove(sku);
        skus.addFirst(sku);
        if (skus.size() > 10) skus.removeLast();
    }

    public List<String> list() { return List.copyOf(skus); }
}
```

| Consideration | Detail |
| --- | --- |
| Stateful server | Requires sticky sessions or a shared store (Spring Session with Redis/JDBC) to scale |
| Memory | Each active session holds its instance |
| Serialization | Store only serializable, small data |
| Concurrency | Parallel requests from one user share the instance |
| REST APIs | Usually stateless: store such data client-side or in a database/cache keyed by user |

### Key takeaways

- Session scope stores one instance per user session.
- Scaling requires session replication or a shared store.
- Stateless APIs usually avoid session-scoped beans.

---

## 4.7 Application Scope

**Application scope:** one instance per **`ServletContext`** (the web application).

```java
@Component
@ApplicationScope
public class MaintenanceBanner {
    private volatile String message;           // shared by all users and requests
    public void set(String m) { this.message = m; }
    public Optional<String> get() { return Optional.ofNullable(message); }
}
```

| | Singleton | Application |
| --- | --- | --- |
| One per | `ApplicationContext` | `ServletContext` |
| Visible as a `ServletContext` attribute | No | Yes |
| Difference matters when | — | Several Spring contexts share one web application (rare with Boot) |

In typical Spring Boot applications (one context, one servlet context), application and singleton scope behave the same.

### Key takeaways

- Application scope is one instance per `ServletContext`.
- It's exposed as a servlet context attribute.
- In Spring Boot it's practically equivalent to singleton.

---

## 4.8 WebSocket Scope

**WebSocket scope:** one instance per **WebSocket session** (STOMP over WebSocket with Spring Messaging).

```java
@Component
@Scope(scopeName = "websocket", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class LiveCartSession {
    private final List<String> items = new ArrayList<>();

    @PostConstruct void opened() { log.info("WebSocket session started"); }
    @PreDestroy void closed() { log.info("WebSocket session ended"); }      // called when the session ends

    public void add(String sku) { items.add(sku); }
}

@Controller
public class LiveCartController {
    private final LiveCartSession session;
    public LiveCartController(LiveCartSession session) { this.session = session; }

    @MessageMapping("/cart.add")
    @SendToUser("/queue/cart")
    public List<String> add(String sku) {
        session.add(sku);
        return List.copyOf(session.items());
    }
}
```

Use it for state tied to a live connection (collaborative carts, live auctions). It only works for beans accessed from message-handling methods of that session.

### Key takeaways

- WebSocket scope gives one instance per WebSocket (STOMP) session.
- Destruction callbacks run when the session closes.
- Use scoped proxies to inject it into controllers.

---

## 4.9 Custom Bean Scopes

Implement `org.springframework.beans.factory.config.Scope` and register it.

### Example: tenant scope (one instance per shop tenant)

```java
public final class TenantContext {
    private static final ThreadLocal<String> CURRENT = new ThreadLocal<>();
    public static void set(String tenant) { CURRENT.set(tenant); }
    public static String get() { return CURRENT.get(); }
    public static void clear() { CURRENT.remove(); }
}

public class TenantScope implements Scope {
    private final Map<String, Map<String, Object>> beansByTenant = new ConcurrentHashMap<>();

    @Override
    public Object get(String name, ObjectFactory<?> factory) {
        String tenant = Objects.requireNonNull(TenantContext.get(), "No tenant bound");
        return beansByTenant.computeIfAbsent(tenant, t -> new ConcurrentHashMap<>())
                .computeIfAbsent(name, n -> factory.getObject());
    }

    @Override
    public Object remove(String name) {
        Map<String, Object> beans = beansByTenant.get(TenantContext.get());
        return beans == null ? null : beans.remove(name);
    }

    @Override public void registerDestructionCallback(String name, Runnable callback) { }   // simplified
    @Override public Object resolveContextualObject(String key) { return null; }
    @Override public String getConversationId() { return TenantContext.get(); }
}

@Configuration
public class ScopeConfig {
    @Bean
    static CustomScopeConfigurer tenantScopeConfigurer() {       // static: it's a BeanFactoryPostProcessor
        CustomScopeConfigurer configurer = new CustomScopeConfigurer();
        configurer.addScope("tenant", new TenantScope());
        return configurer;
    }
}

@Component
@Scope(scopeName = "tenant", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class TenantSettings { /* tax rules, currency, branding per tenant */ }
```

A servlet filter sets `TenantContext` from the request (subdomain or header) and clears it in `finally`. Spring also ships `SimpleThreadScope` (one instance per thread), not registered by default.

### Key takeaways

- Custom scopes implement `Scope.get` to store instances by your own context key.
- Register them with `CustomScopeConfigurer` (a static `@Bean`).
- Pair them with scoped proxies and careful context cleanup.

---

## 4.10 Lazy vs. Eager Initialization

| | Eager (default for singletons) | Lazy |
| --- | --- | --- |
| Created | At startup | On first use |
| Configuration errors | Found at startup (fail fast) | Found later, possibly in production traffic |
| Startup time | Longer | Shorter |
| First request latency | Normal | Slower (bean created then) |

```java
@Service
@Lazy                                           // this bean is created on first use
public class PdfInvoiceRenderer { /* loads fonts, templates: expensive */ }

@Service
public class InvoiceService {
    public InvoiceService(@Lazy PdfInvoiceRenderer renderer) { }   // lazy proxy at the injection point
}
```

```yaml
spring:
  main:
    lazy-initialization: true          # all beans lazy (e.g. in development for faster restarts)
```

Global lazy initialization speeds up startup but hides wiring errors until runtime and makes first requests slow; use it in development, not usually in production. For faster production startup, consider class data sharing / AOT caches or GraalVM native images.

### Key takeaways

- Singletons are eager by default, which surfaces configuration errors at startup.
- `@Lazy` defers creation of expensive or rarely used beans.
- Global lazy initialization trades startup speed for later failures and slower first requests.

---

## 4.11 Bean Naming and Lifecycle

### Naming rules

| Registration | Default name | Custom |
| --- | --- | --- |
| `@Component class OrderService` | `orderService` | `@Service("orders")` |
| `@Component class URLResolver` | `URLResolver` (two leading capitals kept) | |
| `@Bean PaymentGateway stripeGateway()` | `stripeGateway` | `@Bean(name = {"stripe", "defaultGateway"})` (aliases) |
| Nested class `Outer.Inner` | `outer.Inner` | |
| XML | `id` attribute | `name` for aliases |

Names matter for `@Qualifier("...")`, `Map<String, T>` injection, conditional annotations and debugging.

### Lifecycle summary by scope

| Scope | Created | Destroyed |
| --- | --- | --- |
| singleton | Container startup (or first use if lazy) | Container shutdown |
| prototype | Every request | Never by the container |
| request | First use in a request | End of request |
| session | First use in a session | Session invalidation/timeout |
| application | First use | Servlet context shutdown |
| websocket | First use in a WebSocket session | WebSocket session end |

Section 2.3 details the callback order within a bean's lifecycle.

### Key takeaways

- Bean names default to the decapitalized class name or the `@Bean` method name.
- Names and aliases support qualifiers and map injection.
- Each scope defines when instances are created and destroyed.

---

## 4.12 Conditional Bean Creation

Beans can be registered only when conditions hold.

### `@Profile`

```java
@Configuration
public class MailConfig {
    @Bean @Profile("dev")
    MailSender loggingMailSender() { return new LoggingMailSender(); }    // logs instead of sending

    @Bean @Profile("!dev")
    MailSender smtpMailSender(MailProperties props) { return new SmtpMailSender(props); }
}
```

### `@Conditional` with a custom condition (core Spring)

```java
public class OnLinuxCondition implements Condition {
    @Override
    public boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata) {
        return context.getEnvironment().getProperty("os.name", "").toLowerCase().contains("linux");
    }
}

@Bean
@Conditional(OnLinuxCondition.class)
FileWatcher inotifyWatcher() { return new InotifyWatcher(); }
```

### Spring Boot conditions

```java
@Bean
@ConditionalOnProperty(prefix = "shop.features", name = "recommendations", havingValue = "true")
RecommendationService recommendationService() { return new RecommendationService(); }

@Bean
@ConditionalOnMissingBean(CacheManager.class)             // only if the user didn't define one
CacheManager simpleCacheManager() { return new ConcurrentMapCacheManager(); }

@Bean
@ConditionalOnClass(name = "com.stripe.Stripe")           // only if the Stripe SDK is on the classpath
PaymentGateway stripeGateway() { return new StripeGateway(); }
```

| Mechanism | Condition based on |
| --- | --- |
| `@Profile` | Active profiles |
| `@Conditional(Condition)` | Any custom logic |
| `@ConditionalOnProperty` | Property value |
| `@ConditionalOnClass` / `OnMissingClass` | Classpath |
| `@ConditionalOnBean` / `OnMissingBean` | Other beans |
| `@ConditionalOnWebApplication`, `OnExpression`, `OnResource`, `OnJava`, `OnCloudPlatform`... | Environment specifics |

Part 7 explains how Spring Boot's auto-configuration uses these conditions.

### Key takeaways

- `@Profile` and `@Conditional` register beans only when conditions match.
- Spring Boot adds rich conditions on properties, classes and existing beans.
- Conditional beans implement feature flags and environment-specific wiring.

---

## Part 4 exercises

1. Inject a prototype bean into a singleton and show the same instance is reused; fix it with `ObjectProvider`.
2. Create a request-scoped `RequestContext` populated by a filter and log its request ID from a singleton service.
3. Implement and register a custom `tenant` scope; prove each tenant gets its own instance.
4. Turn on global lazy initialization, introduce a wiring error in a rarely used bean and observe when it fails.

---

# Part 5: Spring Annotations

**Learning objectives:** use each core Spring annotation correctly, knowing where it applies, what it does and common pitfalls. This part is a reference; earlier parts explain the concepts in depth.

```mermaid
flowchart TB
    subgraph stereotypes["Stereotypes (register beans)"]
        COMP["@Component"] --> SVC["@Service"]
        COMP --> REPO["@Repository"]
        COMP --> CTRL["@Controller"]
        CTRL --> RC["@RestController"]
        COMP --> CONF["@Configuration"]
    end
    subgraph wiring["Injection"]
        AW["@Autowired"]
        QU["@Qualifier"]
        PR["@Primary"]
        VA["@Value"]
    end
    subgraph config["Configuration"]
        BEAN["@Bean"]
        CS["@ComponentScan"]
        PS["@PropertySource"]
    end
    subgraph lifecycle["Scope and lifecycle"]
        SC["@Scope"]
        LZ["@Lazy"]
        PC["@PostConstruct"]
        PD["@PreDestroy"]
    end
```

## 5.1 @Component

The generic stereotype: marks a class as a Spring-managed bean found by component scanning.

```java
@Component
public class SkuGenerator {
    public String next(String prefix) { return prefix + "-" + ThreadLocalRandom.current().nextInt(100_000, 999_999); }
}

@Component("slugify")                        // custom bean name
public class SlugService { }
```

| Applies to | Classes |
| --- | --- |
| Effect | Bean definition registered during scanning |
| Use | Utility/infrastructure components that aren't services, repositories or controllers |

Custom stereotypes can be built by meta-annotating with `@Component`:

```java
@Target(ElementType.TYPE) @Retention(RetentionPolicy.RUNTIME)
@Component
public @interface PaymentProvider { String value() default ""; }
```

### Key takeaways

- `@Component` registers a class as a bean through scanning.
- Other stereotypes are specializations of it.
- Meta-annotate with `@Component` to define your own stereotypes.

---

## 5.2 @Service

A `@Component` specialization for the **service layer**: business logic, transactions, orchestration.

```java
@Service
public class OrderService {
    private final OrderRepository orders;
    private final InventoryClient inventory;

    public OrderService(OrderRepository orders, InventoryClient inventory) {
        this.orders = orders;
        this.inventory = inventory;
    }

    @Transactional
    public Order place(PlaceOrderCommand cmd) {
        inventory.reserve(cmd.items());
        return orders.save(Order.from(cmd));
    }
}
```

Functionally identical to `@Component` today; it documents intent and lets tools and pointcuts target the service layer (`within(@org.springframework.stereotype.Service *)`).

### Key takeaways

- `@Service` marks business-logic beans.
- It behaves like `@Component` but communicates the layer.
- Transactions typically live on service methods.

---

## 5.3 @Repository

A `@Component` specialization for the **data access layer**. It also enables **exception translation**: persistence exceptions (JPA, JDBC) are converted into Spring's `DataAccessException` hierarchy.

```java
@Repository
public class JdbcOrderRepository implements OrderRepository {
    private final JdbcClient jdbc;
    public JdbcOrderRepository(JdbcClient jdbc) { this.jdbc = jdbc; }

    public Optional<Order> findById(long id) {
        return jdbc.sql("SELECT * FROM orders WHERE id = :id").param("id", id).query(Order.class).optional();
    }
}
```

| Exception thrown by the driver/ORM | Translated to |
| --- | --- |
| Unique constraint violation | `DuplicateKeyException` |
| Database unreachable | `DataAccessResourceFailureException` |
| Optimistic locking failure | `OptimisticLockingFailureException` |

Spring Data repository interfaces (`interface OrderRepository extends JpaRepository<Order, Long>`) don't need `@Repository`; Spring Data creates and registers them.

### Key takeaways

- `@Repository` marks data access beans and enables exception translation.
- Callers handle technology-neutral `DataAccessException`s.
- Spring Data interfaces are registered automatically.

---

## 5.4 @Controller

Marks a Spring MVC controller that handles web requests, typically returning **view names** (server-side rendering with Thymeleaf, for example).

```java
@Controller
@RequestMapping("/shop")
public class StorefrontController {
    private final CatalogService catalog;
    public StorefrontController(CatalogService catalog) { this.catalog = catalog; }

    @GetMapping("/products/{sku}")
    public String product(@PathVariable String sku, Model model) {
        model.addAttribute("product", catalog.get(sku));
        return "product-detail";                     // view name → templates/product-detail.html
    }

    @GetMapping("/api/ping")
    @ResponseBody                                   // write the return value to the body instead
    public String ping() { return "pong"; }
}
```

### Key takeaways

- `@Controller` handles requests and usually returns view names.
- `@ResponseBody` on a method writes the return value directly to the response.
- For REST APIs, use `@RestController`.

---

## 5.5 @RestController

`@RestController` = `@Controller` + `@ResponseBody` on every method: return values are serialized (JSON by default) into the response body.

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {
    private final CatalogService catalog;
    public ProductController(CatalogService catalog) { this.catalog = catalog; }

    @GetMapping
    public List<ProductDto> list(@RequestParam(defaultValue = "0") int page) { return catalog.page(page); }

    @GetMapping("/{sku}")
    public ProductDto get(@PathVariable String sku) { return catalog.get(sku); }

    @PostMapping
    public ResponseEntity<ProductDto> create(@Valid @RequestBody CreateProductRequest req) {
        ProductDto created = catalog.create(req);
        return ResponseEntity.created(URI.create("/api/products/" + created.sku())).body(created);
    }

    @DeleteMapping("/{sku}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable String sku) { catalog.delete(sku); }
}
```

| `@Controller` | `@RestController` |
| --- | --- |
| Returns views by default | Returns data (JSON) |
| HTML applications | REST APIs |

### Key takeaways

- `@RestController` combines `@Controller` and `@ResponseBody`.
- Return DTOs or `ResponseEntity` for full control of status and headers.
- It's the standard for REST APIs.

---

## 5.6 @Configuration

Marks a class as a source of bean definitions (`@Bean` methods). It's itself a `@Component`, so it's found by scanning.

```java
@Configuration(proxyBeanMethods = false)          // lite mode: faster, use parameters for dependencies
@EnableScheduling
@EnableConfigurationProperties(ShopProperties.class)
public class ShopConfig {

    @Bean
    Clock clock() { return Clock.systemUTC(); }

    @Bean
    CouponService couponService(CouponRepository repo, Clock clock) {
        return new CouponService(repo, clock);
    }
}
```

`@Enable...` annotations (scheduling, async, caching, method security) usually sit on configuration classes. Full vs lite mode is explained in section 2.6.

### Key takeaways

- `@Configuration` classes declare beans with `@Bean` methods.
- They're components themselves and often carry `@Enable...` annotations.
- Prefer lite mode with method parameters for dependencies.

---

## 5.7 @Bean

Declares a bean produced by a factory method, typically in a `@Configuration` class. Ideal for **third-party classes** you can't annotate.

```java
@Bean(name = "auditExecutor", destroyMethod = "shutdown")
@Description("Executor for asynchronous audit writes")
public ExecutorService auditExecutor() {
    return Executors.newFixedThreadPool(4, Thread.ofPlatform().name("audit-", 0).factory());
}

@Bean
@Primary
@Scope("prototype")
@Lazy
@Order(1)
@ConditionalOnMissingBean
public ObjectMapper customMapper() { /* ... */ return null; }   // attributes combine as needed
```

| Attribute | Purpose |
| --- | --- |
| `name` / `value` | Bean name(s) and aliases |
| `initMethod`, `destroyMethod` | Lifecycle methods (destroy inferred for `close`/`shutdown`) |
| `autowireCandidate` | `false` excludes it from autowiring by type |
| `defaultCandidate` (6.2+) | `false`: only injected when explicitly qualified |
| `bootstrap` (6.2+) | Background initialization |

Method parameters are resolved from the container. `@Bean` methods that return `BeanFactoryPostProcessor`s must be `static`.

### Key takeaways

- `@Bean` turns a method's return value into a bean.
- Use it for third-party objects and explicit construction logic.
- Combine with `@Primary`, `@Scope`, `@Lazy` and conditions as needed.

---

## 5.8 @ComponentScan

Tells Spring which packages to scan for components.

```java
@Configuration
@ComponentScan(
    basePackages = { "com.shopsphere.order", "com.shopsphere.payment" },
    excludeFilters = @ComponentScan.Filter(type = FilterType.ANNOTATION, classes = Experimental.class))
public class OrderModuleConfig { }
```

| Attribute | Purpose |
| --- | --- |
| `basePackages` / `value` | Packages to scan (with subpackages) |
| `basePackageClasses` | Type-safe package markers |
| `includeFilters` / `excludeFilters` | Fine-grained selection |
| `useDefaultFilters` | `false` to scan only what include filters specify |
| `lazyInit` | Make scanned beans lazy |

`@SpringBootApplication` already includes `@ComponentScan` on its package; add `@ComponentScan` only for packages outside that tree (or better, `@Import` specific configuration).

### Key takeaways

- `@ComponentScan` specifies scanned packages and filters.
- Spring Boot applications scan from the main class's package automatically.
- Prefer a well-placed main class over long lists of packages.

---

## 5.9 @Autowired

Marks injection points for by-type injection (details in section 3.6).

```java
@Service
public class ReportService {
    private final ReportRepository reports;

    public ReportService(ReportRepository reports) { this.reports = reports; }   // no @Autowired needed

    @Autowired(required = false)                                                  // optional dependency via setter
    void setExporters(List<ReportExporter> exporters) { }
}
```

| Placement | Notes |
| --- | --- |
| Constructor | Required only if the class has several constructors |
| Setter / any method | Called after construction |
| Field | Tests only |
| `required = false` | Skip if no bean exists |

### Key takeaways

- `@Autowired` requests injection by type.
- Unnecessary on single constructors.
- Use `required = false`, `Optional` or `ObjectProvider` for optional dependencies.

---

## 5.10 @Qualifier

Narrows injection candidates by name or by a custom qualifier (section 3.7).

```java
public OrderService(@Qualifier("stripeGateway") PaymentGateway payments) { }

@Bean @Qualifier("reporting")
DataSource reportingDataSource() { /* read replica */ return null; }

public ReportRepository(@Qualifier("reporting") DataSource ds) { }
```

### Key takeaways

- `@Qualifier` selects among beans of the same type.
- It can be placed on beans and on injection points.
- Custom qualifier annotations add type safety.

---

## 5.11 @Primary

Marks the default bean among several candidates (section 3.8).

```java
@Bean @Primary
DataSource writeDataSource() { return null; }       // injected unless a qualifier asks for another

@Bean
DataSource readReplicaDataSource() { return null; }
```

Only one bean per type should be `@Primary`; two cause `NoUniqueBeanDefinitionException`.

### Key takeaways

- `@Primary` sets the default implementation.
- Qualifiers override it.
- Keep exactly one primary per type.

---

## 5.12 @Value

Injects property values, defaults and SpEL expressions (section 3.9).

```java
@Value("${shop.name}") String shopName;
@Value("${shop.page-size:20}") int pageSize;
@Value("${shop.supported-currencies}") Set<String> currencies;       // "EUR,USD,GBP"
@Value("#{T(java.time.Duration).ofMinutes(${shop.cart-ttl-minutes:30})}") Duration cartTtl;
@Value("classpath:templates/invoice.html") Resource invoiceTemplate; // resources too
```

### Key takeaways

- `@Value` injects single values with optional defaults.
- It supports type conversion, SpEL and resources.
- Group related settings with `@ConfigurationProperties` instead.

---

## 5.13 @PropertySource

Adds a `.properties` file to the `Environment` (core Spring).

```java
@Configuration
@PropertySource("classpath:payment.properties")
@PropertySource(value = "file:/etc/shopsphere/overrides.properties", ignoreResourceNotFound = true)
public class PaymentConfig { }
```

| Fact | Detail |
| --- | --- |
| Supports | `.properties` by default; YAML needs a custom `PropertySourceFactory` |
| Precedence | Lower than Spring Boot's `application.properties`, environment variables, command-line args |
| Repeatable | Yes (multiple annotations) |

In Spring Boot, prefer `application.yml`/`application.properties`, profile files and `spring.config.import`; `@PropertySource` is mainly for library code or legacy setups.

### Key takeaways

- `@PropertySource` registers additional property files with the environment.
- It has low precedence in Spring Boot and doesn't load YAML by default.
- Prefer Boot's configuration files and `spring.config.import`.

---

## 5.14 @Scope

Sets a bean's scope (Part 4).

```java
@Component @Scope("prototype") class ImportJob { }
@Component @Scope(value = WebApplicationContext.SCOPE_REQUEST, proxyMode = ScopedProxyMode.TARGET_CLASS) class RequestContext { }
@Bean @Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE) ReportBuilder reportBuilder() { return new ReportBuilder(); }
```

| Value | Scope |
| --- | --- |
| `singleton` (default) | One per container |
| `prototype` | New per lookup |
| `request`, `session`, `application`, `websocket` | Web scopes (shortcuts: `@RequestScope`, `@SessionScope`, `@ApplicationScope`) |
| custom | Registered scopes |

`proxyMode` (`TARGET_CLASS` or `INTERFACES`) creates scoped proxies for injecting shorter-lived beans into longer-lived ones.

### Key takeaways

- `@Scope` chooses a bean's lifecycle and sharing.
- Use the shortcut annotations for web scopes.
- Scoped proxies bridge scopes safely.

---

## 5.15 @Lazy

Defers bean creation until first use (section 4.10).

```java
@Lazy @Service class ReportGenerator { }                        // lazy bean
public InvoiceService(@Lazy PdfRenderer renderer) { }            // lazy injection point (proxy)
@Configuration @Lazy class ReportingConfig { }                   // all beans in this config lazy
@Lazy(false) @Service class MustStartEagerly { }                 // override global lazy init
```

### Key takeaways

- `@Lazy` delays creation until first use.
- On injection points it injects a lazy proxy.
- `@Lazy(false)` forces eager creation when global lazy init is on.

---

## 5.16 @PostConstruct

`jakarta.annotation.PostConstruct`: runs once after dependency injection, before the bean is used.

```java
@Component
public class TaxRuleCache {
    private final TaxRuleRepository repo;
    private volatile Map<String, BigDecimal> rates = Map.of();

    public TaxRuleCache(TaxRuleRepository repo) { this.repo = repo; }

    @PostConstruct
    void load() {
        rates = repo.findAll().stream().collect(Collectors.toMap(TaxRule::country, TaxRule::rate));
    }
}
```

| Rule | Detail |
| --- | --- |
| Signature | No parameters, `void`, any visibility, not static |
| Timing | After all injection; before AOP proxies are created (calling `@Transactional` methods on `this` won't be transactional) |
| Exceptions | Fail bean creation, so the application fails to start |
| Package | `jakarta.annotation` (Spring Boot 4 no longer recognizes `javax.annotation`) |

### Key takeaways

- `@PostConstruct` runs initialization after injection.
- Self-calls inside it bypass proxies (no transactions).
- Use the `jakarta.annotation` package.

---

## 5.17 @PreDestroy

`jakarta.annotation.PreDestroy`: runs before the container destroys the bean (singletons, and request/session/websocket beans at the end of their scope).

```java
@Component
public class BatchExporter {
    private final ExecutorService pool = Executors.newFixedThreadPool(2);

    @PreDestroy
    void shutdown() throws InterruptedException {
        pool.shutdown();
        if (!pool.awaitTermination(20, TimeUnit.SECONDS)) pool.shutdownNow();
    }
}
```

Not called for prototype beans, or when the JVM is killed (`SIGKILL`, crash). Combine with graceful shutdown (section 10.10) so in-flight work completes.

### Key takeaways

- `@PreDestroy` releases resources on context shutdown.
- It doesn't run for prototypes or forced kills.
- Keep it quick and idempotent.

---

## Part 5 exercises

1. Create a custom stereotype `@PaymentProvider` meta-annotated with `@Component` and use it on three gateways.
2. Write a REST controller and an MVC controller returning the same product, one as JSON and one as a view.
3. Load `payment.properties` with `@PropertySource` and override one value via an environment variable; explain the result.
4. Demonstrate that a `@Transactional` method called from `@PostConstruct` isn't transactional, then fix it with an `ApplicationRunner`.

---

# Part 6: Introduction to Spring Boot

**Learning objectives:** explain what Spring Boot is and why it exists; describe its architecture and features; understand convention over configuration, starters, auto-configuration and embedded servers; create, structure and run a first application with Spring Initializr and the CLI.

## 6.1 What is Spring Boot?

**Spring Boot** is a project that makes it easy to create **stand-alone, production-grade Spring applications** that you can "just run". It takes an opinionated view of the Spring platform and third-party libraries, so most applications need minimal configuration.

| Pillar | What it gives you |
| --- | --- |
| Starters | Curated dependency sets (`spring-boot-starter-webmvc`) |
| Auto-configuration | Beans configured from the classpath and properties |
| Embedded servers | Tomcat/Jetty inside your jar |
| Externalized configuration | Properties, YAML, env vars, profiles |
| Production features | Actuator: health, metrics, info, observability |
| Packaging | Executable jars, container images, native images |

### Key takeaways

- Spring Boot creates stand-alone, production-ready Spring apps with minimal setup.
- It's built on Spring Framework, not a replacement.
- Starters, auto-configuration, embedded servers and Actuator are its core features.

---

## 6.2 Why Spring Boot?

| Pain point (plain Spring) | Spring Boot solution |
| --- | --- |
| Choosing compatible versions of dozens of libraries | Dependency management (BOM) via the parent/plugin |
| Writing configuration for DataSource, MVC, Jackson, transactions... | Auto-configuration |
| Packaging a WAR, installing and configuring an app server | Embedded server, `java -jar` |
| Environment-specific configuration | Profiles, externalized configuration |
| Building health checks, metrics endpoints | Actuator |
| Long setup before writing business code | Initializr: working project in seconds |
| Containerization | `spring-boot:build-image`, layered jars |

```mermaid
flowchart LR
    subgraph before["Plain Spring setup"]
        A[Choose libraries + versions] --> B[Write config classes]
        B --> C[Configure server + deploy WAR]
        C --> D[Add monitoring]
        D --> E[Business code]
    end
    subgraph boot["Spring Boot"]
        F[start.spring.io] --> G[Business code]
    end
```

### Key takeaways

- Spring Boot removes setup, version management and deployment friction.
- Developers start with business code immediately.
- Defaults are production-sensible and overridable.

---

## 6.3 Spring Boot Architecture

```mermaid
flowchart TB
    APP["Your application<br/>@SpringBootApplication, controllers, services"]
    subgraph boot["Spring Boot"]
        SA["SpringApplication<br/>bootstrap, environment, context creation"]
        AC["Auto-configuration modules<br/>spring-boot-webmvc, spring-boot-jdbc, ..."]
        STARTERS["Starters<br/>dependency descriptors"]
        ACT["Actuator"]
        WS["Embedded web server support<br/>Tomcat / Jetty"]
        EXT["Externalized configuration<br/>Environment, @ConfigurationProperties"]
    end
    subgraph fw["Spring Framework"]
        CTX[ApplicationContext]
        MVC[Spring MVC]
        TX[Transactions]
    end
    APP --> SA
    SA --> EXT
    SA --> CTX
    AC --> CTX
    STARTERS -.->|pull in| AC
    WS --> MVC
    ACT --> CTX
```

| Layer | Role |
| --- | --- |
| Your code | Business logic, configuration overrides |
| Spring Boot | Bootstrapping, auto-configuration, configuration binding, server, Actuator |
| Spring Framework | IoC container, MVC, transactions, AOP |
| Libraries | Tomcat, Jackson, Hibernate, HikariCP, Logback... |
| JVM | Runtime |

### Key takeaways

- Boot sits between your code and Spring Framework, wiring libraries automatically.
- `SpringApplication` bootstraps; auto-configuration modules supply beans.
- Starters are dependency descriptors that bring in libraries and their auto-configuration.

---

## 6.4 Spring Boot Features and Advantages

| Feature | Benefit |
| --- | --- |
| Auto-configuration | Sensible defaults, less code |
| Starters | Consistent, compatible dependencies |
| Embedded servers | Simple deployment, container-friendly |
| Externalized configuration with relaxed binding | Same artifact everywhere |
| Profiles | Environment-specific settings |
| Actuator | Health, metrics, info, observability |
| Logging defaults | Logback with sensible patterns, structured logging |
| Testing support | Slices (`@WebMvcTest`, `@DataJpaTest`), Testcontainers integration |
| DevTools | Fast restarts in development |
| Docker Compose and Testcontainers support | Local services auto-started and wired |
| Virtual threads | One property: `spring.threads.virtual.enabled=true` |
| Native images and AOT | Fast startup, small footprint with GraalVM |
| Container images | `spring-boot:build-image` with Buildpacks |

| Advantage | Trade-off to know |
| --- | --- |
| Productivity | "Magic" can be confusing: learn to read the conditions report (section 7.9) |
| Consistency | Opinionated defaults may not fit unusual needs: override them |
| Production readiness | Many dependencies; keep up with upgrades |

### Key takeaways

- Boot offers auto-configuration, starters, embedded servers, configuration, Actuator, testing and packaging.
- Defaults are overridable at every level.
- Understanding auto-configuration demystifies the "magic".

---

## 6.5 Convention over Configuration

Spring Boot assumes sensible **conventions**; you configure only what differs.

| Convention | Default | Override |
| --- | --- | --- |
| Web server port | 8080 | `server.port` |
| Embedded server | Tomcat | Exclude Tomcat, add Jetty |
| JSON library | Jackson | Add Gson + `spring.http.converters.preferred-json-mapper` |
| Configuration file | `application.properties` / `.yml` in `src/main/resources` | `spring.config.location`, `spring.config.import` |
| Static web content | `src/main/resources/static` | `spring.web.resources.static-locations` |
| Templates | `src/main/resources/templates` | Template engine properties |
| Component scan root | Package of the main class | `@SpringBootApplication(scanBasePackages = ...)` |
| DataSource | Embedded H2 if on classpath, else from `spring.datasource.*` | Properties or your own `DataSource` bean |
| Connection pool | HikariCP | `spring.datasource.type` |
| Logging | Logback, INFO, console | `logging.*` |

Defining your own bean usually makes the auto-configured one **back off** (`@ConditionalOnMissingBean`).

### Key takeaways

- Boot provides defaults for common decisions; you override only differences.
- Defining your own bean replaces the auto-configured one.
- Conventions make projects consistent and quick to understand.

---

## 6.6 Spring Boot Starters

A **starter** is a dependency descriptor bundling libraries (and their auto-configuration) for a capability.

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-webmvc</artifactId>     <!-- Boot 3: spring-boot-starter-web -->
</dependency>
```

| Starter (Boot 4 names) | Brings |
| --- | --- |
| `spring-boot-starter-webmvc` | Spring MVC, embedded Tomcat, Jackson, validation-ready |
| `spring-boot-starter-webflux` | Reactive web, Netty |
| `spring-boot-starter-data-jpa` | Spring Data JPA, Hibernate, HikariCP |
| `spring-boot-starter-jdbc` | `JdbcClient`, HikariCP |
| `spring-boot-starter-validation` | Bean Validation (Hibernate Validator) |
| `spring-boot-starter-security` | Spring Security |
| `spring-boot-starter-actuator` | Production endpoints |
| `spring-boot-starter-restclient` | `RestClient` (and `RestTemplate`) auto-configuration |
| `spring-boot-starter-aspectj` | AOP with AspectJ annotations (Boot 3: `-aop`) |
| `spring-boot-starter-cache`, `-data-redis`, `-kafka`, `-amqp`, `-mail`, `-thymeleaf`... | Respective technologies |
| `spring-boot-starter-test` / `-webmvc-test` / `-data-jpa-test` | Testing (JUnit, AssertJ, Mockito, slice support) |

All starter versions are managed by Spring Boot; you don't specify versions. Section 7.5 explains how starters relate to auto-configuration.

### Key takeaways

- Starters bundle the libraries for a capability with compatible versions.
- Boot 4 uses modular, explicitly named starters (`webmvc`, `restclient`, `aspectj`).
- Add starters; avoid managing individual library versions.

---

## 6.7 Spring Boot Auto-Configuration

**Auto-configuration** creates beans based on what's on the classpath, which beans already exist and which properties are set.

```mermaid
flowchart LR
    CP["Classpath has<br/>spring-webmvc + Tomcat + Jackson"] --> AC{Auto-configuration conditions}
    PROPS["Properties<br/>server.port=8081"] --> AC
    USER["Your beans<br/>(custom ObjectMapper?)"] --> AC
    AC --> B1[DispatcherServlet]
    AC --> B2[Tomcat on 8081]
    AC --> B3["JSON converters<br/>(using your mapper if defined)"]
```

```java
// Example: adding spring-boot-starter-jdbc + PostgreSQL driver + these properties
// spring.datasource.url=jdbc:postgresql://localhost:5432/shop
// automatically creates: HikariDataSource, JdbcTemplate, JdbcClient, DataSourceTransactionManager
@Service
public class ReportService {
    private final JdbcClient jdbc;                 // available without any configuration class
    public ReportService(JdbcClient jdbc) { this.jdbc = jdbc; }
}
```

Part 7 explains the mechanism in depth.

### Key takeaways

- Auto-configuration creates infrastructure beans from classpath, properties and existing beans.
- Your own beans take precedence.
- It's conditional configuration, not magic: inspect it with the conditions report.

---

## 6.8 Spring Boot Embedded Servers

Instead of deploying a WAR to an external server, Spring Boot **embeds** the server in your application.

| | Traditional deployment | Embedded server |
| --- | --- | --- |
| Artifact | WAR | Executable JAR |
| Server | Installed and configured separately | Library inside the app |
| Start | Deploy to server | `java -jar app.jar` |
| Configuration | Server config files | `server.*` properties |
| Containers/cloud | Extra layer | Natural fit |

Supported in Spring Boot 4: **Tomcat** (default with `webmvc`), **Jetty**, and **Netty** (default with `webflux`). Part 11 covers configuration.

### Key takeaways

- Spring Boot packages the web server inside the application.
- Run with `java -jar`; configure with `server.*` properties.
- Tomcat is the default servlet server; Jetty is the alternative.

---

## 6.9 Spring Boot CLI Overview

The **Spring Boot CLI** is a command-line tool, mainly used to bootstrap projects from Spring Initializr.

```bash
# Install (SDKMAN!)
sdk install springboot
spring version

# Create a project
spring init --list                                       # available dependencies and options
spring init --build=maven --java-version=21 \
  --dependencies=webmvc,data-jpa,validation,actuator,postgresql \
  --group-id=com.shopsphere --artifact-id=catalog-service catalog-service

# Encode a password for Spring Security
spring encodepassword secret

# Interactive shell with tab completion
spring shell
```

| Command | Purpose |
| --- | --- |
| `init` | Generate a project via start.spring.io |
| `encodepassword` | Encode a password with Spring Security's delegating encoder |
| `shell` | Embedded shell with completion |
| `version`, `help` | Info |

Older versions could run Groovy scripts directly (`spring run app.groovy`); that capability was removed in Spring Boot 3, so the CLI today is primarily a project generator.

### Key takeaways

- The CLI creates projects from the terminal with `spring init`.
- It also encodes passwords and offers a shell.
- Running Groovy scripts is no longer supported.

---

## 6.10 Spring Boot Project Structure

```
catalog-service/
├── pom.xml                          # build definition (or build.gradle.kts)
├── mvnw, mvnw.cmd, .mvn/            # Maven wrapper (fixed Maven version)
├── compose.yaml                     # optional: local services (PostgreSQL, Redis)
└── src/
    ├── main/
    │   ├── java/com/shopsphere/catalog/
    │   │   ├── CatalogApplication.java          # @SpringBootApplication, root package
    │   │   ├── product/
    │   │   │   ├── ProductController.java
    │   │   │   ├── ProductService.java
    │   │   │   ├── ProductRepository.java
    │   │   │   └── Product.java
    │   │   └── config/
    │   │       └── CatalogProperties.java
    │   └── resources/
    │       ├── application.yml                  # configuration
    │       ├── application-dev.yml              # profile-specific
    │       ├── db/migration/V1__init.sql        # Flyway migrations
    │       ├── static/                          # static web files
    │       └── templates/                       # view templates (Thymeleaf)
    └── test/
        ├── java/com/shopsphere/catalog/
        │   ├── CatalogApplicationTests.java
        │   └── product/ProductControllerTest.java
        └── resources/application-test.yml
```

| Rule | Why |
| --- | --- |
| Main class in the root package | Component scanning covers all subpackages |
| Feature subpackages | Cohesion (section 12.9) |
| Configuration in `src/main/resources` | On the classpath at runtime |
| Tests mirror main packages | Package-private access, clear mapping |

### Key takeaways

- Standard Maven/Gradle layout with the main class in the root package.
- Resources hold configuration, migrations, static files and templates.
- Tests mirror the main package structure.

---

## 6.11 Spring Initializr

**Spring Initializr** (start.spring.io) generates ready-to-run Spring Boot projects.

| Option | ShopSphere choice |
| --- | --- |
| Project | Maven |
| Language | Java |
| Spring Boot | 4.2.x |
| Group / Artifact | `com.shopsphere` / `catalog-service` |
| Packaging | Jar |
| Java | 21 or 25 |
| Dependencies | Spring Web MVC, Spring Data JPA, PostgreSQL Driver, Validation, Actuator, DevTools, Lombok, Docker Compose Support, Testcontainers |

Ways to use it:

| Client | How |
| --- | --- |
| Website | start.spring.io → Generate → unzip |
| IntelliJ IDEA | New Project → Spring Boot |
| VS Code | Spring Boot Extension Pack → "Spring Initializr: Create a Maven Project" |
| CLI | `spring init ...` (section 6.9) |
| HTTP | `curl https://start.spring.io/starter.zip -d dependencies=webmvc,actuator -d javaVersion=21 -o app.zip` |

"Explore" previews the generated files before downloading; "Share" creates a link to the exact configuration for your team.

### Key takeaways

- Initializr generates a working project with chosen dependencies and versions.
- It's available on the web, in IDEs, the CLI and via HTTP.
- Start every new service from it to get correct, current defaults.

---

## 6.12 Creating Your First Spring Boot Application

### 1. The application class

```java
package com.shopsphere.catalog;

@SpringBootApplication
public class CatalogApplication {
    public static void main(String[] args) {
        SpringApplication.run(CatalogApplication.class, args);
    }
}
```

### 2. A record, a service and a controller

```java
package com.shopsphere.catalog.product;

public record Product(String sku, String name, BigDecimal price) { }

@Service
public class ProductService {
    private final Map<String, Product> products = new ConcurrentHashMap<>(Map.of(
            "MUG-1", new Product("MUG-1", "Red mug", new BigDecimal("12.90")),
            "PEN-2", new Product("PEN-2", "Blue pen", new BigDecimal("2.50"))));

    public List<Product> all() { return List.copyOf(products.values()); }

    public Product get(String sku) {
        Product p = products.get(sku);
        if (p == null) throw new ResponseStatusException(HttpStatus.NOT_FOUND, "Unknown product " + sku);
        return p;
    }
}

@RestController
@RequestMapping("/api/products")
public class ProductController {
    private final ProductService service;
    public ProductController(ProductService service) { this.service = service; }

    @GetMapping public List<Product> all() { return service.all(); }
    @GetMapping("/{sku}") public Product one(@PathVariable String sku) { return service.get(sku); }
}
```

### 3. Configuration

```yaml
# src/main/resources/application.yml
spring:
  application:
    name: catalog-service
server:
  port: 8081
```

### 4. Run and test

```bash
./mvnw spring-boot:run
curl http://localhost:8081/api/products/MUG-1
# {"sku":"MUG-1","name":"Red mug","price":12.90}
./mvnw package && java -jar target/catalog-service-0.0.1-SNAPSHOT.jar
```

```
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::                (v4.2.0)

INFO  c.s.catalog.CatalogApplication : Started CatalogApplication in 1.412 seconds
INFO  o.s.b.tomcat.TomcatWebServer   : Tomcat started on port 8081 (http) with context path '/'
```

### 5. First test

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class CatalogApplicationTests {
    @Autowired RestTestClient client;          // Spring Framework 7 test client

    @Test
    void returnsProduct() {
        client.get().uri("/api/products/MUG-1").exchange()
              .expectStatus().isOk()
              .expectBody(Product.class).value(p -> assertThat(p.name()).isEqualTo("Red mug"));
    }
}
```

### Key takeaways

- A Boot app needs a `@SpringBootApplication` class, components and optional configuration.
- Run with `spring-boot:run` or `java -jar`.
- Test the full application with `@SpringBootTest` and an HTTP test client.

---

## 6.13 Spring Boot Application Entry Point

```java
public static void main(String[] args) {
    SpringApplication.run(CatalogApplication.class, args);
}
```

`SpringApplication.run`:

1. Creates a `SpringApplication` with `CatalogApplication` as the primary source.
2. Prepares the `Environment` (properties, profiles, command-line args).
3. Prints the banner.
4. Creates the right `ApplicationContext` type (servlet web, reactive web, or non-web).
5. Loads bean definitions (component scan, auto-configuration).
6. Refreshes the context: creates beans, starts the embedded server.
7. Calls `ApplicationRunner`/`CommandLineRunner` beans.
8. Returns the running `ConfigurableApplicationContext`.

### Customizing

```java
public static void main(String[] args) {
    SpringApplication app = new SpringApplication(CatalogApplication.class);
    app.setBannerMode(Banner.Mode.OFF);
    app.setAdditionalProfiles("local");
    app.addListeners(new StartupLogger());
    app.run(args);
}

// Fluent builder: parent/child contexts, web type
new SpringApplicationBuilder(CatalogApplication.class)
        .web(WebApplicationType.SERVLET)
        .profiles("local")
        .run(args);
```

Part 10 details the startup process.

### Key takeaways

- `SpringApplication.run` prepares the environment, creates and refreshes the context, starts the server and runs runners.
- Customize via `SpringApplication` or `SpringApplicationBuilder`.
- The returned context can be closed to stop the app.

---

## 6.14 Understanding @SpringBootApplication

`@SpringBootApplication` is a composed annotation:

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@SpringBootConfiguration          // a @Configuration: the class can declare @Bean methods
@EnableAutoConfiguration          // turn on auto-configuration
@ComponentScan(excludeFilters = { /* TypeExcludeFilter, AutoConfigurationExcludeFilter */ })
public @interface SpringBootApplication { }
```

```mermaid
flowchart TB
    SBA["@SpringBootApplication"] --> SBC["@SpringBootConfiguration<br/>(@Configuration)"]
    SBA --> EAC["@EnableAutoConfiguration<br/>loads auto-configuration modules"]
    SBA --> CS["@ComponentScan<br/>this package + subpackages"]
```

| Attribute | Purpose |
| --- | --- |
| `exclude`, `excludeName` | Disable specific auto-configurations |
| `scanBasePackages`, `scanBasePackageClasses` | Scan other packages |
| `proxyBeanMethods` | Full vs lite configuration mode |

```java
@SpringBootApplication(
        exclude = DataSourceAutoConfiguration.class,                     // no DataSource for this app
        scanBasePackages = { "com.shopsphere.catalog", "com.shopsphere.shared" })
public class CatalogApplication { }
```

Keep `@Bean` methods out of the main class in larger apps (put them in dedicated `@Configuration` classes) so test slices don't load them unexpectedly.

### Key takeaways

- `@SpringBootApplication` = `@SpringBootConfiguration` + `@EnableAutoConfiguration` + `@ComponentScan`.
- Its attributes exclude auto-configurations and adjust scanning.
- Keep the main class minimal and in the root package.

---

## Part 6 exercises

1. Generate a `catalog-service` with Initializr (web, CLI and IDE) and compare the results.
2. Build the first application from section 6.12 and change the port and application name.
3. Exclude `DataSourceAutoConfiguration` and observe what changes at startup.
4. Customize `SpringApplication` to disable the banner and add a default profile.

---

# Part 7: Auto-Configuration and Starters

**Learning objectives:** explain how auto-configuration works internally; use `@EnableAutoConfiguration` and the conditional annotations; understand starters; build a custom starter; exclude and debug auto-configuration with the conditions report.

## 7.1 What is Auto-Configuration?

**Auto-configuration** is Spring Boot's mechanism for automatically creating beans your application probably needs, based on:

1. **Classpath**: which libraries are present.
2. **Existing beans**: what you've already defined.
3. **Properties**: what you've configured.

An auto-configuration is an ordinary `@Configuration` class (annotated `@AutoConfiguration`) whose beans are guarded by **conditions**.

```java
// Simplified version of what Spring Boot does for DataSources
@AutoConfiguration(before = SqlInitializationAutoConfiguration.class)
@ConditionalOnClass({ DataSource.class, EmbeddedDatabaseType.class })    // JDBC on classpath?
@EnableConfigurationProperties(DataSourceProperties.class)               // bind spring.datasource.*
public class DataSourceAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean(DataSource.class)                           // only if you didn't define one
    @ConditionalOnProperty(name = "spring.datasource.url")
    HikariDataSource dataSource(DataSourceProperties props) {
        return props.initializeDataSourceBuilder().type(HikariDataSource.class).build();
    }
}
```

| Principle | Meaning |
| --- | --- |
| Non-invasive | Auto-configuration backs off when you define your own beans |
| Conditional | Activated only if conditions match |
| Ordered | Runs after your configuration is processed |
| Overridable | Properties tune it; exclusions disable it |

### Key takeaways

- Auto-configuration is conditional `@Configuration` driven by classpath, beans and properties.
- It backs off when you provide your own beans.
- It's the core of Spring Boot's "just works" experience.

---

## 7.2 How Auto-Configuration Works Internally

```mermaid
sequenceDiagram
    participant SA as SpringApplication
    participant CCP as ConfigurationClassPostProcessor
    participant AIS as AutoConfigurationImportSelector
    participant F as AutoConfiguration.imports files
    participant COND as Condition evaluator
    participant BF as BeanFactory
    SA->>CCP: refresh context, process configuration classes
    CCP->>CCP: process YOUR @Configuration and scanned components first
    CCP->>AIS: @EnableAutoConfiguration → deferred import
    AIS->>F: read META-INF/spring/...AutoConfiguration.imports from every jar
    F-->>AIS: candidate class names (hundreds)
    AIS->>AIS: remove exclusions, apply quick class-based filters
    AIS->>COND: evaluate @Conditional... on each class and @Bean method
    COND-->>AIS: matches / non-matches (recorded for the report)
    AIS->>BF: register bean definitions of matching configurations
```

### Step by step

1. `@SpringBootApplication` includes `@EnableAutoConfiguration`, which imports `AutoConfigurationImportSelector`.
2. It's a **deferred** import selector: it runs after your configuration classes are processed, so it knows which beans you defined.
3. It loads candidate class names from every jar's `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` file.
4. Exclusions (`exclude`, `spring.autoconfigure.exclude`) are removed.
5. Fast filtering (precomputed metadata about `@ConditionalOnClass`) removes candidates whose required classes are absent, without loading them.
6. Remaining classes are sorted (`before`/`after` attributes, `@AutoConfigureOrder`).
7. Conditions on each class and each `@Bean` method are evaluated; results are recorded in the `ConditionEvaluationReport`.
8. Matching bean definitions are registered.

```
# Example content of an AutoConfiguration.imports file (one class per line)
org.springframework.boot.jdbc.autoconfigure.DataSourceAutoConfiguration
org.springframework.boot.jdbc.autoconfigure.JdbcTemplateAutoConfiguration
org.springframework.boot.jdbc.autoconfigure.JdbcClientAutoConfiguration
```

### Spring Boot 4: modular auto-configuration

In Boot 4, auto-configurations live in **technology-specific modules** (e.g. `spring-boot-jdbc`, `spring-boot-webmvc`) instead of one `spring-boot-autoconfigure` jar. Each module has its own imports file, so only modules on the classpath contribute candidates. Package names changed accordingly (for example `org.springframework.boot.jdbc.autoconfigure`), and auto-configuration classes are not public API: exclude them by class, but don't extend or reference their internals.

### Key takeaways

- `@EnableAutoConfiguration` loads candidates from `AutoConfiguration.imports` files after your own configuration.
- Candidates are filtered, ordered and evaluated against conditions.
- Boot 4 splits auto-configuration into modules, so only present technologies are considered.

---

## 7.3 @EnableAutoConfiguration

```java
@SpringBootApplication                         // includes @EnableAutoConfiguration
public class ShopApplication { }

// Equivalent, explicit form
@SpringBootConfiguration
@EnableAutoConfiguration(exclude = { /* ... */ })
@ComponentScan
public class ShopApplication { }
```

| Detail | Notes |
| --- | --- |
| Use once | Typically on the main class (via `@SpringBootApplication`) |
| Package | The annotated class's package is registered via `@AutoConfigurationPackage`; used by JPA entity scanning and Spring Data repository scanning |
| Attributes | `exclude`, `excludeName` |
| Property switch | `spring.boot.enableautoconfiguration=false` disables it entirely |

Test slices like `@WebMvcTest` use `@ImportAutoConfiguration` to load only a relevant subset.

### Key takeaways

- `@EnableAutoConfiguration` turns auto-configuration on and is part of `@SpringBootApplication`.
- It records the base package used for entity and repository scanning.
- Test slices import selected auto-configurations instead.

---

## 7.4 Conditional Annotations

### @ConditionalOnClass / @ConditionalOnMissingClass

```java
@AutoConfiguration
@ConditionalOnClass(name = "io.lettuce.core.RedisClient")        // only if Lettuce is on the classpath
public class LettuceConnectionConfiguration { }

@Bean
@ConditionalOnMissingClass("com.fasterxml.jackson.databind.ObjectMapper")
JsonCodec fallbackCodec() { return new SimpleJsonCodec(); }
```

### @ConditionalOnMissingBean

```java
@Bean
@ConditionalOnMissingBean                                       // type inferred from the return type
public RestClient.Builder restClientBuilder() { return RestClient.builder(); }

@Bean
@ConditionalOnMissingBean(name = "taskExecutor")
public ThreadPoolTaskExecutor taskExecutor() { return new ThreadPoolTaskExecutor(); }
```

This is what makes auto-configuration **back off**: define your own bean and the default disappears.

### @ConditionalOnBean

```java
@Bean
@ConditionalOnBean(DataSource.class)                           // only if a DataSource exists
public DataSourceHealthIndicator dbHealthIndicator(DataSource ds) { return new DataSourceHealthIndicator(ds); }
```

Bean conditions depend on registration order: they're reliable in auto-configuration classes (which run after user configuration) but **not** recommended in your regular `@Configuration` classes.

### @ConditionalOnProperty

```java
@Bean
@ConditionalOnProperty(prefix = "shop.cache", name = "enabled", havingValue = "true", matchIfMissing = true)
public CacheManager cacheManager() { return new ConcurrentMapCacheManager("products"); }
```

| Attribute | Meaning |
| --- | --- |
| `prefix` + `name` | Property key(s) |
| `havingValue` | Required value (default: present and not `false`) |
| `matchIfMissing` | Match when the property isn't set |

`@ConditionalOnBooleanProperty` (Boot 3.5+) is a shorter form for boolean flags.

### Other conditions

| Annotation | Matches when |
| --- | --- |
| `@ConditionalOnWebApplication(type = SERVLET)` / `OnNotWebApplication` | Web app type |
| `@ConditionalOnResource("classpath:banner.txt")` | Resource exists |
| `@ConditionalOnExpression("${a} and ${b}")` | SpEL true |
| `@ConditionalOnJava(JavaVersion.TWENTY_ONE)` | JVM version |
| `@ConditionalOnSingleCandidate(DataSource.class)` | Exactly one (or one primary) candidate |
| `@ConditionalOnCloudPlatform(KUBERNETES)` | Running on that platform |
| `@ConditionalOnThreading(Threading.VIRTUAL)` | Virtual threads enabled |

```mermaid
flowchart TD
    A[Auto-configuration class candidate] --> B{"@ConditionalOnClass met?"}
    B -->|no| SKIP[Skipped: recorded as negative match]
    B -->|yes| C{"@ConditionalOnProperty met?"}
    C -->|no| SKIP
    C -->|yes| D["evaluate each @Bean method"]
    D --> E{"@ConditionalOnMissingBean: user bean exists?"}
    E -->|yes| BACKOFF[Back off: use user bean]
    E -->|no| CREATE[Create default bean]
```

### Key takeaways

- Conditions check classpath, beans, properties and environment.
- `@ConditionalOnMissingBean` lets your beans override defaults.
- Bean conditions are reliable only in auto-configuration classes.

---

## 7.5 Starter Dependencies

A starter has **no code**; it's a POM declaring dependencies. In Boot 4, a typical starter pulls in the libraries **and** the auto-configuration module for that technology.

```mermaid
flowchart TB
    S["spring-boot-starter-webmvc"] --> S0["spring-boot-starter<br/>(core, logging, YAML)"]
    S --> J["spring-boot-starter-jackson"]
    S --> T["spring-boot-starter-tomcat"]
    S --> M["spring-boot-webmvc<br/>(auto-configuration module)"]
    M --> SW["spring-webmvc + spring-web"]
    T --> TE["tomcat-embed-core"]
    J --> JK["Jackson 3"]
```

```bash
./mvnw dependency:tree -Dincludes=org.springframework.boot      # see what a starter brings in
```

| Naming | Owner |
| --- | --- |
| `spring-boot-starter-*` | Official Spring Boot starters |
| `*-spring-boot-starter` | Third-party starters (e.g. `mybatis-spring-boot-starter`) |

### Boot 3 → Boot 4 starter changes (selection)

| Boot 3 | Boot 4 |
| --- | --- |
| `spring-boot-starter-web` | `spring-boot-starter-webmvc` |
| `spring-boot-starter-aop` | `spring-boot-starter-aspectj` |
| `spring-boot-starter-web-services` | `spring-boot-starter-webservices` |
| `RestClient` came with web | Add `spring-boot-starter-restclient` |
| Flyway: `flyway-core` + auto-config built in | `spring-boot-starter-flyway` |
| One `spring-boot-starter-test` | Plus technology test starters such as `spring-boot-starter-webmvc-test` |

### Key takeaways

- Starters are dependency bundles: libraries plus the matching auto-configuration module.
- Inspect them with `dependency:tree`.
- Boot 4 renamed several starters and split out technologies into their own starters.

---

## 7.6 Custom Starters

ShopSphere services all need the same audit logging. Package it as a starter.

### Module layout

```
shopsphere-audit-spring-boot/
├── shopsphere-audit-spring-boot-autoconfigure/     # code + auto-configuration
└── shopsphere-audit-spring-boot-starter/           # POM only: depends on autoconfigure + libraries
```

(Simple starters can combine both in one module.)

### Properties

```java
@ConfigurationProperties(prefix = "shopsphere.audit")
public record AuditProperties(
        @DefaultValue("true") boolean enabled,
        @DefaultValue("shopsphere-audit") String topic,
        @DefaultValue({"password", "cardNumber"}) List<String> maskedFields) { }
```

### The service

```java
public class AuditLogger {
    private final AuditProperties props;
    private final Logger log = LoggerFactory.getLogger("AUDIT");

    public AuditLogger(AuditProperties props) { this.props = props; }

    public void record(String actor, String action, Map<String, Object> details) {
        Map<String, Object> masked = new LinkedHashMap<>(details);
        props.maskedFields().forEach(f -> masked.computeIfPresent(f, (k, v) -> "***"));
        log.info("actor={} action={} details={}", actor, action, masked);
    }
}
```

### The auto-configuration

```java
@AutoConfiguration
@ConditionalOnClass(AuditLogger.class)
@ConditionalOnBooleanProperty(name = "shopsphere.audit.enabled", matchIfMissing = true)
@EnableConfigurationProperties(AuditProperties.class)
public class AuditAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean                       // let services override it
    public AuditLogger auditLogger(AuditProperties props) {
        return new AuditLogger(props);
    }
}
```

### Registration file

```
# src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
com.shopsphere.audit.autoconfigure.AuditAutoConfiguration
```

### Configuration metadata (IDE auto-completion)

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-configuration-processor</artifactId>
  <optional>true</optional>
</dependency>
```

### Testing the auto-configuration

```java
class AuditAutoConfigurationTest {
    private final ApplicationContextRunner runner = new ApplicationContextRunner()
            .withConfiguration(AutoConfigurations.of(AuditAutoConfiguration.class));

    @Test
    void createsAuditLoggerByDefault() {
        runner.run(ctx -> assertThat(ctx).hasSingleBean(AuditLogger.class));
    }

    @Test
    void backsOffWhenDisabled() {
        runner.withPropertyValues("shopsphere.audit.enabled=false")
              .run(ctx -> assertThat(ctx).doesNotHaveBean(AuditLogger.class));
    }

    @Test
    void backsOffWhenUserDefinesBean() {
        runner.withBean(AuditLogger.class, () -> new AuditLogger(new AuditProperties(true, "t", List.of())))
              .run(ctx -> assertThat(ctx).hasSingleBean(AuditLogger.class));
    }
}
```

| Rule | Why |
| --- | --- |
| Use `@ConditionalOnMissingBean` on every bean | Users can override |
| Don't use component scanning in auto-configurations | Uncontrolled bean registration |
| Use a unique property prefix | Avoid clashes |
| Name third-party starters `xyz-spring-boot-starter` | `spring-boot-*` is reserved for official ones |
| Test with `ApplicationContextRunner` | Fast, isolated condition tests |

### Key takeaways

- A custom starter = auto-configuration module + starter POM.
- Register auto-configurations in `AutoConfiguration.imports`, guard beans with conditions.
- Test conditions with `ApplicationContextRunner`.

---

## 7.7 Excluding Auto-Configuration

```java
@SpringBootApplication(exclude = { DataSourceAutoConfiguration.class })
public class NotificationApplication { }

@SpringBootApplication(excludeName = "org.springframework.boot.jdbc.autoconfigure.DataSourceAutoConfiguration")
public class OtherApplication { }      // by name when the class isn't on the compile classpath
```

```yaml
spring:
  autoconfigure:
    exclude:
      - org.springframework.boot.jdbc.autoconfigure.DataSourceAutoConfiguration
      - org.springframework.boot.security.autoconfigure.UserDetailsServiceAutoConfiguration
```

| Approach | When |
| --- | --- |
| Remove the starter/dependency | Best: if you don't need the technology at all |
| Define your own bean | Replace one default bean (auto-configuration backs off) |
| Properties | Tune behavior |
| `exclude` | Disable an auto-configuration whose dependency must stay on the classpath |

Since auto-configuration class packages changed in Boot 4, check the conditions report or Boot documentation for current fully qualified names.

### Key takeaways

- Exclude via annotation attributes or `spring.autoconfigure.exclude`.
- Prefer removing dependencies or overriding beans when possible.
- Verify class names in Boot 4's new module packages.

---

## 7.8 Debugging Auto-Configuration

| Tool | How |
| --- | --- |
| Debug mode | `--debug` flag or `debug=true`: prints the conditions report at startup |
| Logging | `logging.level.org.springframework.boot.autoconfigure=DEBUG` |
| Actuator `conditions` endpoint | `GET /actuator/conditions` (JSON report) |
| Actuator `beans` endpoint | Which beans exist and their dependencies |
| Actuator `configprops` / `env` | Effective property values |
| Startup failure analyzers | Readable "APPLICATION FAILED TO START" messages with suggested actions |
| IDE | IntelliJ shows auto-configured beans and navigation |

```bash
java -jar shop.jar --debug
# or
./mvnw spring-boot:run -Dspring-boot.run.arguments=--debug
```

### Typical questions and answers

| Question | Look at |
| --- | --- |
| Why wasn't my DataSource created? | Negative matches for `DataSourceAutoConfiguration` |
| Why is Boot ignoring my property? | `configprops`/`env` endpoints: typo, wrong prefix, overridden by higher-precedence source |
| Which bean is injected? | `beans` endpoint |
| Why do I get two beans? | Conditions report + your configuration |

### Key takeaways

- `--debug` prints why each auto-configuration matched or not.
- Actuator's `conditions`, `beans`, `configprops` and `env` endpoints expose the same info at runtime.
- Failure analyzers explain common startup errors.

---

## 7.9 Auto-Configuration Report

Running with `--debug` prints the **conditions evaluation report**:

```
============================
CONDITIONS EVALUATION REPORT
============================

Positive matches:
-----------------
   DataSourceAutoConfiguration matched:
      - @ConditionalOnClass found required classes 'javax.sql.DataSource', 'org.springframework.jdbc.datasource.embedded.EmbeddedDatabaseType' (OnClassCondition)

   JacksonAutoConfiguration matched:
      - @ConditionalOnClass found required class 'tools.jackson.databind.json.JsonMapper' (OnClassCondition)

Negative matches:
-----------------
   MongoAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.mongodb.client.MongoClient' (OnClassCondition)

   CacheAutoConfiguration:
      Did not match:
         - @ConditionalOnBean (types: org.springframework.cache.interceptor.CacheAspectSupport; SearchStrategy: all) did not find any beans (OnBeanCondition)

Exclusions:
-----------
   org.springframework.boot.security.autoconfigure.UserDetailsServiceAutoConfiguration

Unconditional classes:
----------------------
   org.springframework.boot.autoconfigure.context.PropertyPlaceholderAutoConfiguration
```

| Section | Meaning |
| --- | --- |
| Positive matches | Applied, with the conditions that passed |
| Negative matches | Skipped, with the failing condition |
| Exclusions | Explicitly excluded |
| Unconditional classes | Always applied |

`CacheAutoConfiguration` not matching above means caching isn't enabled: `@EnableCaching` is missing.

### Key takeaways

- The report lists positive and negative matches, exclusions and unconditional configurations.
- Each entry states the exact condition that passed or failed.
- It's the first place to look when Boot "doesn't do what you expect".

---

## Part 7 exercises

1. Run an app with `--debug` and explain three positive and three negative matches.
2. Define your own `RestClient.Builder` bean and show the auto-configured one backs off.
3. Build the `shopsphere-audit` starter, use it in two services, and test it with `ApplicationContextRunner`.
4. Exclude `DataSourceAutoConfiguration` with a property and confirm via the `conditions` endpoint.

---

# Part 8: Project Configuration

**Learning objectives:** write configuration in properties and YAML; bind type-safe configuration with `@ConfigurationProperties`; understand externalized configuration, environment variables, command-line arguments and property precedence; validate configuration; handle secrets safely.

## 8.1 application.properties

```properties
# src/main/resources/application.properties
spring.application.name=order-service
server.port=8082

spring.datasource.url=jdbc:postgresql://localhost:5432/orders
spring.datasource.username=orders
spring.datasource.password=${DB_PASSWORD}

shop.orders.max-items=50
shop.orders.payment-timeout=10s
shop.orders.supported-currencies=EUR,USD,GBP
shop.orders.notification.email-enabled=true

# Placeholders and defaults
shop.orders.support-email=support@${shop.domain:shopsphere.example}

logging.level.com.shopsphere=DEBUG
```

| Feature | Example |
| --- | --- |
| Key-value pairs | `server.port=8082` |
| Placeholders | `${DB_PASSWORD}` |
| Defaults | `${shop.domain:shopsphere.example}` |
| Lists | `a,b,c` or `list[0]=a` |
| Multi-document (Boot 2.4+) | `#---` separator with `spring.config.activate.on-profile` |
| Random values | `${random.uuid}`, `${random.int(1000)}` |

### Key takeaways

- `application.properties` uses flat key-value pairs.
- Placeholders reference other properties and environment variables, with defaults.
- It's loaded automatically from the classpath.

---

## 8.2 application.yml

```yaml
# src/main/resources/application.yml
spring:
  application:
    name: order-service
  datasource:
    url: jdbc:postgresql://localhost:5432/orders
    username: orders
    password: ${DB_PASSWORD}

server:
  port: 8082

shop:
  orders:
    max-items: 50
    payment-timeout: 10s
    supported-currencies: [EUR, USD, GBP]
    notification:
      email-enabled: true
    shipping-rates:                      # map
      DE: 4.90
      FR: 7.90

---
spring:
  config:
    activate:
      on-profile: prod
server:
  port: 8080
```

| YAML pitfall | Example | Fix |
| --- | --- | --- |
| Indentation with tabs | Parse error | Use spaces only |
| Unquoted special values | `country: NO` becomes `false` in some YAML versions; `version: 1.10` becomes `1.1` | Quote: `"NO"`, `"1.10"` |
| Leading zeros | `zip: 01234` read as octal/number | Quote it |
| Duplicate keys | Later silently wins or error | Keep one |

### Key takeaways

- YAML expresses nested configuration hierarchically and supports lists and maps naturally.
- `---` separates documents (often per profile).
- Quote ambiguous values and never use tabs.

---

## 8.3 Properties vs. YAML

| | `.properties` | `.yml` |
| --- | --- | --- |
| Structure | Flat, repeated prefixes | Hierarchical |
| Lists and maps | `list[0]=a` or comma-separated | Native syntax |
| Readability for deep config | Lower | Higher |
| Multi-document files | `#---` | `---` |
| `@PropertySource` support | Yes | No (without a custom factory) |
| Type pitfalls | Few (all strings) | Implicit typing (`NO`, `1.10`) |
| Tools (grep, env var mapping) | Easy | Slightly harder |
| Precedence if both exist | `.properties` wins over `.yml` in the same location | |

Pick one format per project for consistency. YAML is common in Boot projects and Kubernetes environments.

### Key takeaways

- Both formats feed the same `Environment`.
- YAML is more readable for nested data; properties are simpler and unambiguous.
- Don't mix them in one project without reason.

---

## 8.4 Configuration Properties

`@ConfigurationProperties` binds a group of properties to a typed object.

```java
@ConfigurationProperties(prefix = "shop.orders")
@Validated
public record OrderProperties(
        @Min(1) @Max(500) int maxItems,
        @NotNull Duration paymentTimeout,
        @NotEmpty List<@Pattern(regexp = "[A-Z]{3}") String> supportedCurrencies,
        @Valid Notification notification,
        Map<String, BigDecimal> shippingRates,
        @DefaultValue("support@shopsphere.example") @Email String supportEmail) {

    public record Notification(@DefaultValue("true") boolean emailEnabled,
                               @DefaultValue("false") boolean smsEnabled) { }
}

@SpringBootApplication
@ConfigurationPropertiesScan             // registers all @ConfigurationProperties in the package tree
public class OrderApplication { }

@Service
public class OrderLimits {
    private final OrderProperties props;
    public OrderLimits(OrderProperties props) { this.props = props; }

    public void check(int items) {
        if (items > props.maxItems()) throw new IllegalArgumentException("Max " + props.maxItems() + " items");
    }
}
```

### Relaxed binding

| Property source | Format | Binds to `maxItems` |
| --- | --- | --- |
| `.properties`/`.yml` | `shop.orders.max-items` (kebab case, recommended) | ✓ |
| | `shop.orders.maxItems`, `shop.orders.max_items` | ✓ |
| Environment variable | `SHOP_ORDERS_MAXITEMS` | ✓ |
| System property | `-Dshop.orders.max-items=80` | ✓ |

### Type conversion

| Type | Example values |
| --- | --- |
| `Duration` | `10s`, `5m`, `PT10S`, `500ms` |
| `DataSize` | `10MB`, `512KB` |
| `Period` | `7d`, `P1M` |
| Enums | `express`, `EXPRESS` |
| `List`, `Set`, `Map` | YAML lists/maps or comma-separated |

The `spring-boot-configuration-processor` dependency generates metadata for IDE auto-completion of your properties.

### Key takeaways

- `@ConfigurationProperties` binds a prefix to an immutable, typed record.
- Relaxed binding accepts kebab case, camel case and environment variable style.
- Durations, sizes, lists and maps convert automatically.

---

## 8.5 @Value vs. @ConfigurationProperties

| Feature | `@Value` | `@ConfigurationProperties` |
| --- | --- | --- |
| Granularity | Single value | Group of related values |
| Type safety | Per field | Whole structured object |
| Relaxed binding | Limited (use kebab case keys) | Full |
| Validation (JSR-380) | No | Yes (`@Validated`) |
| Metadata / IDE completion | No | Yes |
| SpEL | Yes | No |
| Immutability | Constructor parameters | Records/constructor binding |
| Testability | Individual values | Construct the record directly |
| Best for | One-off values, SpEL | Feature configuration |

```java
// @Value scattered across classes
@Value("${shop.orders.max-items}") int maxItems;
@Value("${shop.orders.payment-timeout}") Duration timeout;

// @ConfigurationProperties: one cohesive, validated object
public OrderService(OrderProperties props) { }
```

### Key takeaways

- Use `@ConfigurationProperties` for groups of settings; it's typed, validated and documented.
- Use `@Value` for single values or SpEL.
- Avoid scattering the same key across many `@Value` annotations.

---

## 8.6 Custom Configuration Classes

Combine properties with `@Configuration` to build beans from configuration.

```java
@ConfigurationProperties(prefix = "shop.payment")
public record PaymentProperties(
        @NotBlank String provider,
        @NotNull URI baseUrl,
        @NotBlank String apiKey,
        @DefaultValue("3s") Duration connectTimeout,
        @DefaultValue("10s") Duration readTimeout) { }

@Configuration(proxyBeanMethods = false)
@EnableConfigurationProperties(PaymentProperties.class)
public class PaymentClientConfig {

    @Bean
    RestClient paymentRestClient(RestClient.Builder builder, PaymentProperties props) {
        var settings = HttpClientSettings.defaults()
                .withConnectTimeout(props.connectTimeout())
                .withReadTimeout(props.readTimeout());
        return builder
                .baseUrl(props.baseUrl().toString())
                .defaultHeader(HttpHeaders.AUTHORIZATION, "Bearer " + props.apiKey())
                .requestFactory(ClientHttpRequestFactoryBuilder.detect().build(settings))
                .build();
    }
}
```

### Mutable class style (JavaBean binding)

```java
@ConfigurationProperties(prefix = "shop.search")
public class SearchProperties {
    private int pageSize = 20;                                     // default via field initializer
    private final Highlight highlight = new Highlight();
    public int getPageSize() { return pageSize; }
    public void setPageSize(int pageSize) { this.pageSize = pageSize; }
    public Highlight getHighlight() { return highlight; }
    public static class Highlight {
        private boolean enabled = true;
        public boolean isEnabled() { return enabled; }
        public void setEnabled(boolean enabled) { this.enabled = enabled; }
    }
}
```

Third-party classes can be bound with `@Bean @ConfigurationProperties(prefix = "...")` on a factory method.

### Key takeaways

- Bind properties into records, then build beans from them in `@Configuration` classes.
- JavaBean-style classes with getters/setters also work.
- `@Bean` + `@ConfigurationProperties` binds properties to third-party objects.

---

## 8.7 Externalized Configuration

The same artifact runs in every environment; configuration comes from outside.

```mermaid
flowchart LR
    JAR["order-service.jar<br/>(same build)"] --> DEV["dev: application-dev.yml<br/>local DB"]
    JAR --> TEST["test: env vars from CI"]
    JAR --> PROD["prod: Kubernetes ConfigMap + Secret<br/>env vars, mounted files"]
```

### Config file locations (loaded in this order; later wins)

| Location | Example |
| --- | --- |
| Classpath root | `classpath:/application.yml` |
| Classpath `/config` | `classpath:/config/application.yml` |
| Current directory | `./application.yml` |
| `./config/` | `./config/application.yml` |
| `./config/*/` subdirectories | `./config/db/application.yml` |

### Importing extra sources

```yaml
spring:
  config:
    import:
      - optional:file:./secrets.yml                     # optional: no failure if missing
      - optional:configtree:/etc/config/                # Kubernetes mounted files: each file = one property
      - optional:configserver:http://config:8888        # Spring Cloud Config
```

```bash
java -jar app.jar --spring.config.location=optional:classpath:/,optional:file:/etc/shop/
java -jar app.jar --spring.config.additional-location=file:/etc/shop/override.yml
```

### Key takeaways

- Build once, configure per environment from outside the artifact.
- Boot searches several file locations; later ones override earlier ones.
- `spring.config.import` adds files, config trees and config servers.

---

## 8.8 Environment Variables

Environment variables override file-based properties. Boot maps them with relaxed binding:

| Property | Environment variable |
| --- | --- |
| `spring.datasource.url` | `SPRING_DATASOURCE_URL` |
| `shop.orders.max-items` | `SHOP_ORDERS_MAXITEMS` (remove dashes, dots → underscores, uppercase) |
| `shop.servers[0]` | `SHOP_SERVERS_0_` |
| `shop.shipping-rates.DE` (map key) | `SHOP_SHIPPINGRATES_DE` (map keys become lowercase; prefer `SPRING_APPLICATION_JSON` for case-sensitive keys) |

```yaml
# Kubernetes Deployment excerpt
env:
  - name: SPRING_PROFILES_ACTIVE
    value: prod
  - name: SPRING_DATASOURCE_URL
    value: jdbc:postgresql://orders-db:5432/orders
  - name: SPRING_DATASOURCE_PASSWORD
    valueFrom:
      secretKeyRef: { name: orders-db, key: password }
```

```bash
# Docker / shell
export SHOP_ORDERS_MAXITEMS=80
SPRING_APPLICATION_JSON='{"shop":{"orders":{"max-items":80}}}' java -jar app.jar
```

### Key takeaways

- Environment variables override files and follow uppercase-underscore naming.
- They're the standard way to configure containers.
- `SPRING_APPLICATION_JSON` passes structured configuration in one variable.

---

## 8.9 Command-Line Arguments

```bash
java -jar order-service.jar --server.port=9090 --spring.profiles.active=staging --shop.orders.max-items=100
./mvnw spring-boot:run -Dspring-boot.run.arguments="--server.port=9090 --debug"
```

| Fact | Detail |
| --- | --- |
| Syntax | `--key=value` |
| Precedence | Higher than files and environment variables (but below test properties) |
| Disable | `SpringApplication.setAddCommandLineProperties(false)` |
| Access raw args | `ApplicationArguments` bean (section 10.7) |
| System properties | `java -Dserver.port=9090 -jar app.jar` (slightly lower precedence than `--` args) |

Avoid passing secrets on the command line: they're visible in process listings (`ps`).

### Key takeaways

- `--key=value` arguments override almost everything else.
- Useful for quick overrides and scripts.
- Don't pass secrets as arguments.

---

## 8.10 Default and Custom Properties

### Spring Boot's own properties

Hundreds of documented properties configure Boot features: `server.*`, `spring.datasource.*`, `spring.jpa.*`, `management.*`, `logging.*`, `spring.threads.virtual.enabled`... Your IDE completes them from Boot's metadata.

### Default properties set in code

```java
SpringApplication app = new SpringApplication(ShopApplication.class);
app.setDefaultProperties(Map.of("server.port", "8085", "shop.region", "EU"));   // lowest precedence
app.run(args);
```

### Your own (custom) properties

```yaml
shop:
  region: EU
  features:
    recommendations: true
    gift-wrapping: false
```

| Guideline | Why |
| --- | --- |
| Use your own prefix (`shop.*`) | Avoid clashes with Spring properties |
| Kebab case keys | Canonical form for relaxed binding |
| Bind with `@ConfigurationProperties` | Typed, validated, documented |
| Provide defaults in the record | Minimal required configuration |
| Generate metadata | IDE completion and documentation |

### Key takeaways

- Boot offers extensive built-in properties; your app adds its own under a custom prefix.
- `setDefaultProperties` provides lowest-precedence defaults in code.
- Custom properties should be typed, defaulted and documented.

---

## 8.11 Property Precedence

When a key is defined in several places, the **higher** source wins. Simplified order (highest first):

| Rank | Source |
| --- | --- |
| 1 | DevTools global settings (`~/.config/spring-boot/`) when DevTools is active |
| 2 | `@TestPropertySource`, `@SpringBootTest(properties = ...)`, `@DynamicPropertySource` |
| 3 | Command-line arguments (`--key=value`) |
| 4 | `SPRING_APPLICATION_JSON` |
| 5 | Servlet config/context init parameters, JNDI |
| 6 | Java system properties (`-Dkey=value`) |
| 7 | OS environment variables |
| 8 | `random.*` property source |
| 9 | Profile-specific config files **outside** the jar (`./config/application-prod.yml`) |
| 10 | Profile-specific config files **inside** the jar |
| 11 | Application config files **outside** the jar |
| 12 | Application config files **inside** the jar |
| 13 | `@PropertySource` on `@Configuration` classes |
| 14 | Default properties (`SpringApplication.setDefaultProperties`) |

```mermaid
flowchart TB
    T["Test properties"] --> CLI["Command-line args"]
    CLI --> ENV["System properties, then env vars"]
    ENV --> PEXT["Profile files outside jar"]
    PEXT --> PINT["Profile files inside jar"]
    PINT --> AEXT["application.yml outside jar"]
    AEXT --> AINT["application.yml inside jar"]
    AINT --> PS["@PropertySource"]
    PS --> DEF["Default properties"]
    note["Higher in this chain wins"]
```

### Worked example

```yaml
# application.yml (inside jar)
server.port: 8080
# application-prod.yml (inside jar)
server.port: 80
```

```bash
SERVER_PORT=8443 java -jar app.jar --spring.profiles.active=prod
# → 8443 (env var beats profile file); add --server.port=9000 → 9000
```

The Actuator `env` endpoint shows each property's source, so you can see which one won.

### Key takeaways

- Command-line args and env vars override files; profile files override default files.
- Outside-jar files override inside-jar files.
- Use `/actuator/env` to see where a value came from.

---

## 8.12 Configuration Validation

Fail fast at startup when configuration is invalid, rather than at the first request.

```java
@ConfigurationProperties(prefix = "shop.payment")
@Validated
public record PaymentProperties(
        @NotBlank String provider,
        @NotNull @URL String baseUrl,                              // Hibernate Validator constraint
        @NotBlank @Size(min = 20) String apiKey,
        @NotNull @DurationMin(seconds = 1) @DurationMax(seconds = 30) Duration timeout,
        @Valid @NotNull Retry retry) {

    public record Retry(@Min(0) @Max(10) int maxAttempts,
                        @NotNull Duration backoff) { }
}
```

Requires `spring-boot-starter-validation`. A violation stops startup:

```
***************************
APPLICATION FAILED TO START
***************************
Description:
Binding to target [Bindable@... type = PaymentProperties] failed:

    Property: shop.payment.timeout
    Value: "PT1M"
    Reason: must be shorter than or equal to 30 seconds

Action:
Update your application's configuration
```

Custom cross-field rules can use a `@AssertTrue` method or a compact constructor in the record:

```java
public record Window(Duration min, Duration max) {
    public Window {
        if (min.compareTo(max) > 0) throw new IllegalArgumentException("min must not exceed max");
    }
}
```

### Key takeaways

- `@Validated` + Bean Validation constraints check configuration at startup.
- Nested objects need `@Valid`.
- Invalid configuration fails fast with a clear message.

---

## 8.13 Handling Sensitive Configuration Values

| Do | Don't |
| --- | --- |
| Inject secrets from environment variables, mounted files (`configtree:`) or a secret manager | Commit passwords or API keys to Git |
| Use Kubernetes Secrets, Vault (Spring Cloud Vault), AWS Secrets Manager, Azure Key Vault | Put secrets in command-line arguments |
| Use placeholders without defaults for secrets (`${DB_PASSWORD}`), so missing values fail | Provide real default secrets in `application.yml` |
| Keep local dev secrets in `.env`/ignored files or Docker Compose | Log configuration objects containing secrets |
| Rotate secrets; prefer short-lived credentials (IAM roles, workload identity) | Share one secret across all environments |
| Rely on Actuator sanitization and restrict `env`/`configprops` exposure | Expose `/actuator/env` publicly |

```yaml
spring:
  config:
    import: optional:configtree:/run/secrets/          # /run/secrets/spring.datasource.password → property
  datasource:
    password: ${DB_PASSWORD}                            # no default: fails if missing
management:
  endpoint:
    env:
      show-values: never                                # Boot 3+: values hidden by default (NEVER), WHEN_AUTHORIZED, ALWAYS
```

```java
// Don't leak secrets via toString
public record PaymentProperties(String provider, String apiKey) {
    @Override public String toString() { return "PaymentProperties[provider=" + provider + ", apiKey=***]"; }
}
```

The Spring Security guide in this series covers secret management in more depth.

### Key takeaways

- Keep secrets out of source control and command lines.
- Load them from env vars, mounted secret files or a secret manager.
- Hide them in logs and Actuator output.

---

## Part 8 exercises

1. Convert an `application.properties` file to YAML; watch out for the `NO` and `1.10` pitfalls.
2. Create a validated `OrderProperties` record and make startup fail with a clear message for an invalid value.
3. Set the same property in `application.yml`, a profile file, an env var and a command-line arg; predict and verify the result with `/actuator/env`.
4. Load a database password from a mounted file via `configtree:`.

---

# Part 9: Profiles and Environment Management

**Learning objectives:** use profiles to separate dev, test and prod; write profile-specific beans and files; activate profiles in different ways; use profile groups; manage environment-specific configuration safely.

## 9.1 Understanding Spring Profiles

A **profile** is a named set of configuration and beans that is active only in certain environments.

```mermaid
flowchart TB
    BASE["application.yml<br/>(shared defaults)"]
    BASE --> DEV["profile: dev<br/>H2 / local Postgres, debug logs, fake payments"]
    BASE --> TEST["profile: test<br/>Testcontainers, test data"]
    BASE --> PROD["profile: prod<br/>real DB from secrets, JSON logs, real payments"]
```

| Profiles control | Example |
| --- | --- |
| Which config files load | `application-prod.yml` |
| Which beans exist | `@Profile("dev") FakePaymentGateway` |
| Property values | `logging.level.root` per environment |

Without any active profile, the `default` profile is active.

### Key takeaways

- Profiles group configuration and beans per environment.
- They select config files and conditional beans.
- The `default` profile applies when none is active.

---

## 9.2 Development, Testing and Production Profiles

| Aspect | `dev` | `test` | `prod` |
| --- | --- | --- | --- |
| Database | Local Postgres via Docker Compose | Testcontainers | Managed DB, credentials from secrets |
| Payments | Fake gateway | Mock/WireMock | Real provider |
| Email | Logged, not sent | Captured (GreenMail) | Real SMTP/SES |
| Logging | Human-readable, DEBUG for app | WARN, focused | Structured JSON, INFO |
| Actuator | All endpoints exposed locally | As needed | Only health/info/prometheus |
| Caching | Disabled or short TTL | Disabled | Enabled |
| DevTools | Active | Inactive | Not packaged |

```yaml
# application.yml (shared)
spring:
  application:
    name: order-service
shop:
  orders:
    max-items: 50
---
spring.config.activate.on-profile: dev
logging.level.com.shopsphere: DEBUG
shop.payment.provider: fake
management.endpoints.web.exposure.include: "*"
---
spring.config.activate.on-profile: prod
logging.structured.format.console: ecs
shop.payment.provider: stripe
management.endpoints.web.exposure.include: health,info,prometheus
```

### Key takeaways

- Typical profiles are `dev`, `test` and `prod` (plus `staging`, `local`, cloud-specific).
- They differ in infrastructure, integrations, logging and exposure.
- Shared defaults live in the base file; profiles override differences.

---

## 9.3 @Profile Annotation

```java
public interface PaymentGateway { PaymentResult charge(Order order); }

@Component
@Profile("prod")
class StripePaymentGateway implements PaymentGateway { /* real API calls */ }

@Component
@Profile({ "dev", "test" })                           // either profile
class FakePaymentGateway implements PaymentGateway {
    public PaymentResult charge(Order order) { return PaymentResult.approved("fake-" + order.id()); }
}

@Configuration
@Profile("!prod")                                     // any environment except prod
class DemoDataConfig {
    @Bean ApplicationRunner seed(ProductRepository repo) { return args -> repo.saveAll(DemoData.products()); }
}

@Component
@Profile("prod & eu")                                 // expressions: &, |, !
class GdprAuditor { }
```

| Expression | Active when |
| --- | --- |
| `"dev"` | dev active |
| `{"dev","test"}` | dev or test |
| `"!prod"` | prod not active |
| `"prod & eu"` | both active |
| `"prod \| staging"` | either active |

### Key takeaways

- `@Profile` registers beans or whole configurations only for certain profiles.
- Profile expressions support NOT, AND and OR.
- Pair a real implementation with a fake one for local development.

---

## 9.4 Profile-Specific Configuration Files

```
src/main/resources/
├── application.yml            # always loaded
├── application-dev.yml        # loaded when 'dev' is active
├── application-test.yml
└── application-prod.yml
```

```yaml
# application-dev.yml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/orders
    username: dev
    password: dev
  docker:
    compose:
      enabled: true
logging:
  level:
    org.hibernate.SQL: DEBUG
```

```yaml
# application-prod.yml
spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USER}
    password: ${DB_PASSWORD}
server:
  shutdown: graceful
logging:
  structured:
    format:
      console: ecs
```

| Rule | Detail |
| --- | --- |
| Profile files override the base file | `application-prod.yml` beats `application.yml` |
| Multiple active profiles | Later profile in the list wins on conflicts |
| Same in multi-document files | `spring.config.activate.on-profile` in a `---` section |
| Can't activate profiles from a profile-specific file | Use groups instead |

### Key takeaways

- `application-{profile}.yml` loads only when that profile is active and overrides the base file.
- With several active profiles, the last one wins.
- Multi-document YAML is an alternative to separate files.

---

## 9.5 Activating Profiles

| Method | Example |
| --- | --- |
| Property in `application.yml` (default) | `spring.profiles.active: dev` (overridden by higher sources) |
| Environment variable | `SPRING_PROFILES_ACTIVE=prod` |
| Command-line argument | `java -jar app.jar --spring.profiles.active=prod,eu` |
| JVM system property | `-Dspring.profiles.active=staging` |
| Maven plugin | `./mvnw spring-boot:run -Dspring-boot.run.profiles=dev` |
| Programmatically | `app.setAdditionalProfiles("local")` |
| Tests | `@ActiveProfiles("test")` |
| Default when none set | `spring.profiles.default=dev` |
| Always add a profile | `spring.profiles.include=audit` (in the base file) |

```java
@SpringBootTest
@ActiveProfiles("test")
class OrderServiceIT { }
```

```java
@Component
public class ProfileLogger implements ApplicationRunner {
    private final Environment env;
    public ProfileLogger(Environment env) { this.env = env; }
    public void run(ApplicationArguments args) {
        log.info("Active profiles: {}", Arrays.toString(env.getActiveProfiles()));
    }
}
```

Boot also logs `The following 1 profile is active: "prod"` at startup.

### Key takeaways

- Activate profiles via env vars, command-line args, properties, the Maven plugin or tests.
- In containers, `SPRING_PROFILES_ACTIVE` is standard.
- `spring.profiles.default` sets a fallback; `@ActiveProfiles` selects profiles in tests.

---

## 9.6 Environment-Specific Beans

Beyond `@Profile`, choose beans by environment with properties or conditions, which are often more flexible.

```java
@Configuration
public class StorageConfig {

    @Bean
    @Profile("dev")
    FileStorage localStorage() { return new LocalDiskStorage(Path.of("build/uploads")); }

    @Bean
    @Profile("prod")
    FileStorage s3Storage(S3Client s3, StorageProperties props) { return new S3Storage(s3, props.bucket()); }

    @Bean
    @ConditionalOnProperty(name = "shop.storage.type", havingValue = "azure")    // feature-based switch
    FileStorage azureStorage() { return new AzureBlobStorage(); }
}

// Reading the environment programmatically (rarely needed)
@Service
public class BannerService {
    private final Environment env;
    public BannerService(Environment env) { this.env = env; }
    public boolean showTestBanner() { return env.matchesProfiles("dev | staging"); }
}
```

| Prefer | When |
| --- | --- |
| `@Profile` | Whole environment differences (fake vs real infrastructure) |
| `@ConditionalOnProperty` | A specific setting or feature flag, independent of environment names |
| Properties only | Same bean, different values |

Too many profile-conditional beans make environments diverge; aim for the **same beans with different configuration** wherever possible.

### Key takeaways

- Use `@Profile` for infrastructure differences and properties for feature switches.
- Prefer configuration differences over bean differences.
- `Environment.matchesProfiles` checks profiles programmatically.

---

## 9.7 External Configuration Management

For many services and environments, centralize configuration outside the application.

| Option | How it works |
| --- | --- |
| Kubernetes ConfigMaps and Secrets | Env vars or mounted files (`configtree:`); see the Docker/Kubernetes guide |
| Spring Cloud Config Server | Git-backed config served over HTTP; `spring.config.import=configserver:` |
| HashiCorp Vault | Secrets via Spring Cloud Vault |
| Cloud services | AWS Parameter Store/Secrets Manager, Azure App Configuration/Key Vault, GCP Secret Manager (Spring Cloud AWS/Azure/GCP) |
| Consul KV | Spring Cloud Consul Config |

```mermaid
flowchart LR
    GIT["Git repo<br/>order-service-prod.yml"] --> CS[Config Server]
    VAULT[Vault] --> SVC
    CS --> SVC["order-service<br/>spring.config.import=configserver:"]
    K8S["ConfigMap + Secret"] --> SVC
```

```yaml
spring:
  application:
    name: order-service
  config:
    import:
      - optional:configserver:http://config-server:8888
      - optional:configtree:/etc/secrets/
```

### Key takeaways

- Externalize configuration in ConfigMaps/Secrets, a config server or cloud stores.
- `spring.config.import` plugs these sources into the Environment.
- Keep secrets in a secret store, not in Git-backed config.

---

## 9.8 Profile Groups

A **profile group** activates several profiles under one name.

```yaml
spring:
  profiles:
    group:
      prod:
        - proddb
        - prodmq
        - json-logging
      dev:
        - localdb
        - fake-payments
```

```bash
java -jar app.jar --spring.profiles.active=prod
# Active profiles: prod, proddb, prodmq, json-logging
```

| Benefit | Example |
| --- | --- |
| Fine-grained building blocks | `proddb` reused by `prod` and `staging` |
| One switch per environment | Operators set only `prod` |
| Replaces activation inside profile files | Activating profiles from `application-prod.yml` isn't allowed |

### Key takeaways

- Profile groups expand one profile into several.
- Compose environments from small, reusable profiles.
- Define groups in the base configuration file.

---

## 9.9 Environment Variables and Profiles

| Pattern | Example |
| --- | --- |
| Select the profile from the environment | `SPRING_PROFILES_ACTIVE=prod` in the Deployment |
| Supply environment-specific values | `SPRING_DATASOURCE_URL`, `SHOP_PAYMENT_APIKEY` |
| Profile file references env vars | `url: ${DB_URL}` in `application-prod.yml` |
| Defaults for local runs | `url: ${DB_URL:jdbc:postgresql://localhost:5432/orders}` (dev only) |

```yaml
# docker-compose.yaml (local)
services:
  order-service:
    image: shopsphere/order-service:1.4.0
    environment:
      SPRING_PROFILES_ACTIVE: dev
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/orders
      SHOP_PAYMENT_PROVIDER: fake
```

Twelve-factor guidance: store config in the environment. Profiles then define **structure and defaults**, and env vars supply environment-specific **values** and secrets.

### Key takeaways

- Activate profiles and inject values through environment variables in containers.
- Profile files reference env vars instead of hard-coding environment values.
- Never give production secrets a default value.

---

## 9.10 Separating Development and Production Configurations

| Practice | Reason |
| --- | --- |
| Base file holds safe, shared defaults | Everything runs with minimal setup |
| Production values come from env/secret stores | No prod secrets in the repository |
| Don't activate `dev` by default in the packaged jar for prod | Avoid accidental fake payments in prod (use `spring.profiles.default=dev` only if your deploy always sets a profile) |
| Fail fast when prod config is missing | Placeholders without defaults, validation |
| Keep environments as similar as possible | Same database engine (Postgres via Docker Compose/Testcontainers, not H2) |
| Restrict dangerous features to dev | DevTools, `ddl-auto=create`, open Actuator, H2 console |
| Review profile-specific beans | Each is a code path untested in other environments |
| Test the prod profile wiring in CI | `@SpringBootTest` with `prod` profile and Testcontainers |

```yaml
# application.yml
spring:
  jpa:
    hibernate:
      ddl-auto: validate          # safe default; Flyway owns the schema
  profiles:
    default: dev                  # local runs without flags use dev
---
spring.config.activate.on-profile: prod
spring:
  datasource:
    url: ${DB_URL}                # fails if unset
```

### Key takeaways

- Keep shared defaults safe and production values external.
- Make missing production configuration fail fast.
- Keep dev and prod as similar as possible; limit dangerous features to dev.

---

## Part 9 exercises

1. Create `dev`, `test` and `prod` profiles with a fake and a real payment gateway.
2. Define a `prod` profile group of `proddb`, `prodmq` and `json-logging`, and verify the active profiles at startup.
3. Activate profiles with five different methods; list their precedence.
4. Make production startup fail when `DB_URL` is missing; make dev startup succeed without it.

---

# Part 10: Application Lifecycle

**Learning objectives:** follow Spring Boot startup step by step; understand `SpringApplication`, context initialization and bean creation; run startup code with runners; react to lifecycle events; shut down gracefully.

## 10.1 Spring Boot Startup Process

```mermaid
flowchart TD
    A["main(): SpringApplication.run"] --> B["Create SpringApplication<br/>detect web type, load initializers + listeners"]
    B --> C["ApplicationStartingEvent"]
    C --> D["Prepare Environment<br/>property sources, profiles, config files"]
    D --> E["ApplicationEnvironmentPreparedEvent"]
    E --> F["Print banner"]
    F --> G["Create ApplicationContext<br/>(servlet / reactive / plain)"]
    G --> H["ApplicationContextInitializers run"]
    H --> I["ApplicationContextInitializedEvent"]
    I --> J["Load sources (primary class)"]
    J --> K["ApplicationPreparedEvent"]
    K --> L["refresh(): process config, auto-configuration,<br/>create beans, start web server"]
    L --> M["ApplicationStartedEvent"]
    M --> N["Call ApplicationRunner + CommandLineRunner"]
    N --> O["ApplicationReadyEvent<br/>(ready for traffic)"]
    L -.->|exception| P["ApplicationFailedEvent<br/>failure analyzers print report"]
```

| Phase | What happens |
| --- | --- |
| Bootstrap | Detect web application type from the classpath, load `SpringApplication` listeners/initializers from `META-INF/spring.factories` |
| Environment | Assemble property sources (section 8.11), activate profiles |
| Context creation | Pick context class, apply initializers |
| Refresh | Configuration class processing, auto-configuration, bean instantiation, embedded server start |
| Post-refresh | Runners, readiness |

You can record startup steps with `app.setApplicationStartup(new BufferingApplicationStartup(2048))` and view them via the Actuator `startup` endpoint.

### Key takeaways

- Startup goes through bootstrap, environment preparation, context creation, refresh, runners and readiness.
- Events are published at each stage.
- Failures trigger `ApplicationFailedEvent` and readable failure analysis.

---

## 10.2 SpringApplication Class

`SpringApplication` bootstraps and launches a Spring application from `main`.

```java
public static void main(String[] args) {
    SpringApplication app = new SpringApplication(ShopApplication.class);
    app.setWebApplicationType(WebApplicationType.SERVLET);      // SERVLET, REACTIVE, NONE
    app.setBannerMode(Banner.Mode.LOG);
    app.setLazyInitialization(false);
    app.setAdditionalProfiles("eu");
    app.setDefaultProperties(Map.of("shop.region", "EU"));
    app.addListeners((ApplicationListener<ApplicationReadyEvent>) e -> log.info("ready"));
    app.addInitializers(ctx -> ctx.getEnvironment().setDefaultProfiles("dev"));
    app.setApplicationStartup(new BufferingApplicationStartup(2048));
    ConfigurableApplicationContext ctx = app.run(args);
}
```

| Configuration via properties | Equivalent |
| --- | --- |
| `spring.main.web-application-type=none` | `setWebApplicationType(NONE)` |
| `spring.main.banner-mode=off` | `setBannerMode(OFF)` |
| `spring.main.lazy-initialization=true` | `setLazyInitialization(true)` |
| `spring.main.keep-alive=true` | Keep JVM alive for non-web apps with virtual threads |

Use `WebApplicationType.NONE` for batch jobs and CLI tools; the app exits after runners complete (unless something keeps it alive).

```java
// Exit with an exit code (batch jobs)
System.exit(SpringApplication.exit(SpringApplication.run(BatchApplication.class, args)));
```

### Key takeaways

- `SpringApplication` configures web type, banner, profiles, listeners, initializers and defaults.
- Many settings are also available as `spring.main.*` properties.
- `SpringApplication.exit` returns exit codes for batch-style apps.

---

## 10.3 Application Context Initialization

During `refresh()`, the `ApplicationContext` goes through fixed steps (in `AbstractApplicationContext.refresh`):

```mermaid
sequenceDiagram
    participant C as ApplicationContext
    participant BF as BeanFactory
    C->>C: prepareRefresh (validate required properties)
    C->>BF: obtain/prepare BeanFactory
    C->>BF: invoke BeanFactoryPostProcessors (process @Configuration, scan, auto-config, resolve placeholders)
    C->>BF: register BeanPostProcessors
    C->>C: initMessageSource, initApplicationEventMulticaster
    C->>C: onRefresh (Spring Boot creates the embedded web server here)
    C->>C: registerListeners
    C->>BF: finishBeanFactoryInitialization (instantiate all non-lazy singletons)
    C->>C: finishRefresh (start Lifecycle beans, start accepting requests, publish ContextRefreshedEvent)
```

| Step | Relevance |
| --- | --- |
| BeanFactoryPostProcessors | Component scanning and auto-configuration happen here |
| BeanPostProcessors registered | So they can process all following beans |
| `onRefresh` | Web server created (not yet accepting requests) |
| Instantiate singletons | Your beans, with DI and callbacks |
| `finishRefresh` | `SmartLifecycle` beans start (e.g. web server starts listening, message listeners start) |

### Key takeaways

- Refresh processes definitions, registers post-processors, creates the server, instantiates singletons and starts lifecycle beans.
- Auto-configuration runs inside the bean factory post-processing step.
- The server starts accepting requests in `finishRefresh` via `SmartLifecycle`.

---

## 10.4 Bean Creation and Dependency Injection

When singletons are instantiated, Spring resolves the dependency graph:

```mermaid
flowchart BT
    DS[DataSource] --> REPO[OrderRepository]
    REPO --> SVC[OrderService]
    PAY[PaymentGateway] --> SVC
    SVC --> CTRL[OrderController]
```

1. To create `OrderController`, Spring needs `OrderService`.
2. To create `OrderService`, it needs `OrderRepository` and `PaymentGateway`; it creates those first (depth-first).
3. Each bean goes through the lifecycle (section 2.3): instantiation, injection, aware callbacks, `@PostConstruct`, post-processing (proxies).
4. The finished bean is cached in the singleton registry and injected into dependents.

| Failure | Message |
| --- | --- |
| No bean of required type | `Parameter 0 of constructor in OrderService required a bean of type 'PaymentGateway' that could not be found.` plus suggested action |
| Several candidates | `required a single bean, but 2 were found` |
| Cycle | `The dependencies of some of the beans in the application context form a cycle` |
| Exception in constructor/`@PostConstruct` | `BeanCreationException` with root cause |

### Key takeaways

- Spring builds the dependency graph depth-first, creating dependencies before dependents.
- Every bean passes through the full lifecycle before injection.
- Startup failures name the missing, ambiguous or cyclic dependency.

---

## 10.5 Application Runners

Runners execute code **after the context is fully started and before the app is marked ready**.

| | `CommandLineRunner` | `ApplicationRunner` |
| --- | --- | --- |
| Method | `run(String... args)` | `run(ApplicationArguments args)` |
| Arguments | Raw strings | Parsed: option and non-option args |
| Use | Simple scripts | Options parsing |

Common uses: seeding demo data, warming caches, validating external connectivity, one-off CLI tasks.

```java
@Component
@Order(1)                                         // runners run in @Order order
class CacheWarmer implements ApplicationRunner {
    public void run(ApplicationArguments args) { /* warm caches */ }
}
```

An exception thrown from a runner fails startup. Long-running work in runners delays readiness; start background work asynchronously if needed.

### Key takeaways

- Runners run once after startup, before the app is ready.
- `ApplicationRunner` gives parsed arguments; `CommandLineRunner` gives raw strings.
- Order them with `@Order`; exceptions abort startup.

---

## 10.6 CommandLineRunner

```java
@Component
@Profile("dev")
public class DemoDataLoader implements CommandLineRunner {
    private final ProductRepository products;
    public DemoDataLoader(ProductRepository products) { this.products = products; }

    @Override
    public void run(String... args) {
        if (products.count() == 0) {
            products.saveAll(List.of(
                    new Product("MUG-1", "Red mug", new BigDecimal("12.90")),
                    new Product("PEN-2", "Blue pen", new BigDecimal("2.50"))));
            log.info("Loaded demo products");
        }
    }
}

// As a lambda bean
@Bean
CommandLineRunner printArgs() {
    return args -> log.info("Started with args {}", Arrays.toString(args));
}
```

### Key takeaways

- `CommandLineRunner` receives raw `String[]` arguments.
- It's ideal for seeding data or simple startup tasks.
- Declare it as a class or a lambda `@Bean`.

---

## 10.7 ApplicationRunner

```java
@Component
public class ImportRunner implements ApplicationRunner {
    private final ProductImporter importer;
    public ImportRunner(ProductImporter importer) { this.importer = importer; }

    @Override
    public void run(ApplicationArguments args) {
        // java -jar app.jar --import=products.csv --dry-run extra.txt
        if (args.containsOption("import")) {
            String file = args.getOptionValues("import").getFirst();     // "products.csv"
            boolean dryRun = args.containsOption("dry-run");               // true
            List<String> rest = args.getNonOptionArgs();                   // ["extra.txt"]
            importer.importFile(Path.of(file), dryRun);
        }
    }
}
```

`ApplicationArguments` is also a bean you can inject anywhere.

### Key takeaways

- `ApplicationRunner` exposes parsed options and non-option arguments.
- It suits CLI-style operations such as imports or migrations.
- Inject `ApplicationArguments` wherever arguments are needed.

---

## 10.8 Application Events and Listeners

| Event (in order) | When | Typical use |
| --- | --- | --- |
| `ApplicationStartingEvent` | Start of `run`, before anything else | Very early setup (no beans yet) |
| `ApplicationEnvironmentPreparedEvent` | Environment ready, context not created | Inspect/modify configuration |
| `ApplicationContextInitializedEvent` | Context created, initializers called, no beans loaded | |
| `ApplicationPreparedEvent` | Bean definitions loaded, before refresh | |
| `ContextRefreshedEvent` | Context refreshed | |
| `WebServerInitializedEvent` | Web server started | Discover the actual port |
| `ApplicationStartedEvent` | Refreshed, before runners | |
| `AvailabilityChangeEvent` (LivenessState.CORRECT) | Right after started | |
| `ApplicationReadyEvent` | After runners: ready for traffic | Start consumers, announce readiness |
| `AvailabilityChangeEvent` (ReadinessState.ACCEPTING_TRAFFIC) | Ready | Kubernetes readiness probe |
| `ApplicationFailedEvent` | Startup exception | Alerting |
| `ContextClosedEvent` | Shutdown | Cleanup |

```java
@Component
public class StartupListeners {

    @EventListener(ApplicationReadyEvent.class)
    public void ready(ApplicationReadyEvent e) {
        log.info("Ready after {}", e.getTimeTaken());
    }

    @EventListener
    public void port(WebServerInitializedEvent e) {
        log.info("Listening on port {}", e.getWebServer().getPort());
    }

    @EventListener
    public void availability(AvailabilityChangeEvent<ReadinessState> e) {
        log.info("Readiness: {}", e.getState());
    }
}
```

Events fired **before** the context exists (starting, environment prepared) can't be received by `@EventListener` beans; register those listeners with `SpringApplication.addListeners(...)` or in `META-INF/spring.factories`.

```java
// Change readiness at runtime (e.g. during maintenance)
AvailabilityChangeEvent.publish(eventPublisher, this, ReadinessState.REFUSING_TRAFFIC);
```

### Key takeaways

- Spring Boot publishes events across startup, readiness, failure and shutdown.
- Early events need listeners registered on `SpringApplication`.
- Availability events drive Kubernetes liveness and readiness probes.

---

## 10.9 Application Startup and Shutdown

### Shutdown sequence

```mermaid
sequenceDiagram
    participant OS as OS / Kubernetes
    participant JVM as JVM shutdown hook
    participant CTX as ApplicationContext
    participant WS as Web server
    participant B as Beans
    OS->>JVM: SIGTERM
    JVM->>CTX: close()
    CTX->>CTX: publish ContextClosedEvent
    CTX->>CTX: readiness → REFUSING_TRAFFIC
    CTX->>WS: SmartLifecycle stop: graceful shutdown (stop new requests, finish active)
    CTX->>B: stop other SmartLifecycle beans (by phase, reverse order)
    CTX->>B: destroy singletons: @PreDestroy, DisposableBean, destroyMethod
    CTX-->>JVM: closed, JVM exits
```

| Trigger | Result |
| --- | --- |
| `SIGTERM` (Ctrl+C, `docker stop`, Kubernetes pod deletion) | Shutdown hook closes context gracefully |
| `SIGKILL` (`kill -9`, OOM kill, timeout exceeded) | Immediate death: no callbacks |
| `SpringApplication.exit(ctx)` / `ctx.close()` | Programmatic shutdown |
| Actuator `shutdown` endpoint | HTTP-triggered (disabled by default; secure it if enabled) |

Spring Boot registers the JVM shutdown hook automatically (`spring.main.register-shutdown-hook=true`).

### Key takeaways

- Shutdown closes the context: event, readiness change, lifecycle stop, bean destruction.
- `SIGTERM` allows graceful shutdown; `SIGKILL` skips everything.
- The shutdown hook is registered automatically.

---

## 10.10 Graceful Shutdown

**Graceful shutdown** stops accepting new requests and lets in-flight requests finish within a timeout. It's **enabled by default** since Spring Boot 3.4.

```yaml
server:
  shutdown: graceful                       # default since Boot 3.4; "immediate" disables it
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s        # max wait per lifecycle phase (default 30s)
```

```mermaid
sequenceDiagram
    participant K as Kubernetes
    participant LB as Service / LB
    participant APP as order-service
    K->>APP: preStop hook (sleep 5–10 s)
    K->>LB: remove pod from endpoints (in parallel)
    K->>APP: SIGTERM
    APP->>APP: stop accepting connections
    APP->>APP: finish in-flight requests (up to 30s)
    APP->>APP: stop consumers, close pools, @PreDestroy
    APP-->>K: exit 0
    Note over K,APP: terminationGracePeriodSeconds must exceed preStop + shutdown timeout
```

| Server | Graceful behavior |
| --- | --- |
| Tomcat, Jetty | Stop accepting requests at the network layer, wait for active ones |
| Reactor Netty | Same for reactive apps |

```yaml
# Kubernetes Deployment excerpt
spec:
  terminationGracePeriodSeconds: 45
  containers:
    - name: order-service
      lifecycle:
        preStop:
          sleep:
            seconds: 10          # let the load balancer stop routing first
```

Also make background work shutdown-aware: message listeners stop consuming (Spring Kafka/AMQP containers are `SmartLifecycle`), executors finish or interrupt tasks, scheduled jobs check for interruption.

### Key takeaways

- Graceful shutdown (default since Boot 3.4) finishes in-flight requests before stopping.
- Configure `spring.lifecycle.timeout-per-shutdown-phase` and Kubernetes grace periods together.
- Add a `preStop` delay so load balancers stop routing before shutdown.

---

## 10.11 Lifecycle Callbacks

| Level | Callback | Runs |
| --- | --- | --- |
| Bean | `@PostConstruct`, `afterPropertiesSet`, `initMethod` | After injection |
| Bean | `@PreDestroy`, `destroy`, `destroyMethod` | On context close |
| Component lifecycle | `SmartLifecycle.start()/stop()` | After all singletons are created / before destruction, ordered by `getPhase()` |
| Application | Runners | After refresh, before ready |
| Application | Events (`ApplicationReadyEvent`, `ContextClosedEvent`) | At lifecycle milestones |

### SmartLifecycle example: a background poller

```java
@Component
public class OutboxRelay implements SmartLifecycle {
    private final OutboxRepository outbox;
    private final MessagePublisher publisher;
    private volatile boolean running;
    private Thread worker;

    public OutboxRelay(OutboxRepository outbox, MessagePublisher publisher) {
        this.outbox = outbox; this.publisher = publisher;
    }

    @Override
    public void start() {                               // after ALL beans are ready
        running = true;
        worker = Thread.ofVirtual().name("outbox-relay").start(() -> {
            while (running) {
                outbox.fetchBatch(100).forEach(publisher::publish);
                try { Thread.sleep(500); } catch (InterruptedException e) { return; }
            }
        });
    }

    @Override
    public void stop() {                                // during graceful shutdown, before destruction
        running = false;
        worker.interrupt();
    }

    @Override public boolean isRunning() { return running; }
    @Override public int getPhase() { return Integer.MAX_VALUE - 100; }   // start late, stop early
}
```

| Choose | For |
| --- | --- |
| `@PostConstruct` | Initializing the bean's own state |
| `SmartLifecycle` | Starting/stopping background activity in a controlled order |
| Runner | One-time startup tasks |
| `ApplicationReadyEvent` listener | Actions once fully ready |

### Key takeaways

- Bean callbacks handle individual bean state; `SmartLifecycle` handles background components.
- Runners and events hook into application milestones.
- `SmartLifecycle` phases control start and stop order during graceful shutdown.

---

## Part 10 exercises

1. Log every Spring Boot application event in order (register early listeners via `SpringApplication`).
2. Write an `ApplicationRunner` that imports a CSV when `--import=file.csv` is given and exits with a code afterwards.
3. Run an app with a slow endpoint, send `SIGTERM` during a request and observe graceful shutdown.
4. Implement a `SmartLifecycle` poller and verify it stops before beans are destroyed.

---

# Part 11: Embedded Servers

**Learning objectives:** understand how embedded servers work in Spring Boot; compare Tomcat, Jetty and (historical) Undertow; configure ports, context paths, HTTPS, HTTP/2, connections and threads.

## 11.1 Introduction to Embedded Servers

An **embedded server** runs as a library inside your application process instead of hosting your application as a separately installed server.

```mermaid
flowchart LR
    subgraph trad["Traditional"]
        TS["Tomcat installation"] --> W1[app1.war]
        TS --> W2[app2.war]
    end
    subgraph emb["Embedded"]
        J1["order-service.jar<br/>app + Tomcat library"]
        J2["catalog-service.jar<br/>app + Jetty library"]
    end
```

| Benefit | Detail |
| --- | --- |
| Self-contained | One artifact, one process |
| Version control | Server version managed by Boot's dependency management |
| Configuration as code/properties | `server.*` |
| Container-friendly | One process per container |
| Independent upgrades | Each service chooses its server |

| Spring Boot 4 web stacks | Default server |
| --- | --- |
| Servlet (`spring-boot-starter-webmvc`) | Tomcat; Jetty alternative |
| Reactive (`spring-boot-starter-webflux`) | Reactor Netty; Tomcat, Jetty alternatives |

WAR deployment to an external servlet container is still possible (extend `SpringBootServletInitializer`) but rarely used for new services.

### Key takeaways

- Embedded servers run inside the application process.
- They make services self-contained and container-friendly.
- Tomcat is the default for servlet apps; Netty for reactive apps.

---

## 11.2 Embedded Tomcat

**Apache Tomcat** is the default servlet container with `spring-boot-starter-webmvc`. Spring Boot 4 uses Tomcat 11 (Servlet 6.1).

```yaml
server:
  port: 8080
  tomcat:
    threads:
      max: 200                         # max worker threads (default 200)
      min-spare: 10
    max-connections: 8192              # max connections accepted (default 8192)
    accept-count: 100                  # OS queue when all connections are busy
    connection-timeout: 20s
    max-swallow-size: 2MB
    accesslog:
      enabled: true
      pattern: '%h %l %u %t "%r" %s %b %D'
    remoteip:
      remote-ip-header: x-forwarded-for
      protocol-header: x-forwarded-proto
```

```java
// Programmatic customization
@Component
public class TomcatCustomizer implements WebServerFactoryCustomizer<TomcatServletWebServerFactory> {
    @Override
    public void customize(TomcatServletWebServerFactory factory) {
        factory.addConnectorCustomizers(connector -> connector.setProperty("relaxedQueryChars", "[]|"));
    }
}
```

With `spring.threads.virtual.enabled=true`, Tomcat handles each request on a virtual thread, so the `threads.max` limit no longer bounds concurrency (see the Core Java guide on virtual threads).

### Key takeaways

- Tomcat is the default embedded servlet container.
- Tune threads, connections, timeouts and access logs via `server.tomcat.*`.
- Virtual threads remove the worker-thread bottleneck for blocking I/O.

---

## 11.3 Embedded Jetty

**Eclipse Jetty** is the alternative servlet container (Jetty 12.1 in Boot 4). Switch by excluding Tomcat:

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-webmvc</artifactId>
  <exclusions>
    <exclusion>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-tomcat</artifactId>
    </exclusion>
  </exclusions>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-jetty</artifactId>
</dependency>
```

```yaml
server:
  jetty:
    threads:
      max: 200
      min: 8
      idle-timeout: 60s
    connection-idle-timeout: 30s
    max-http-response-header-size: 16KB
```

| Jetty strengths | Notes |
| --- | --- |
| Small footprint, highly modular | Popular in embedded/IoT and some cloud setups |
| Good HTTP/2 and WebSocket support | |
| Used by many tools (e.g. some build servers) | Familiar to some teams |

### Key takeaways

- Swap Tomcat for Jetty by excluding the Tomcat starter and adding the Jetty starter.
- Configure via `server.jetty.*`.
- Choose based on team familiarity and specific needs; both are production-grade.

---

## 11.4 Embedded Undertow (Removed in Spring Boot 4)

**Undertow** (from Red Hat/JBoss) was supported as a third embedded servlet server in Spring Boot 1.x to 3.x, valued for low memory use and non-blocking internals.

| Spring Boot version | Undertow |
| --- | --- |
| 1.x – 3.x | Supported (`spring-boot-starter-undertow`, `server.undertow.*`) |
| 4.x | **Removed**: Undertow doesn't support the Servlet 6.1 baseline |

```xml
<!-- Spring Boot 3.x only: this starter no longer exists in Boot 4 -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-undertow</artifactId>
</dependency>
```

**Migrating an Undertow service to Boot 4:** remove the Undertow starter and `server.undertow.*` properties; use Tomcat (default) or Jetty; re-tune thread/connection settings with `server.tomcat.*` or `server.jetty.*`; load-test, since performance characteristics differ.

### Key takeaways

- Undertow was an embedded server option up to Spring Boot 3.x.
- Spring Boot 4 removed it because it doesn't support Servlet 6.1.
- Migrate Undertow services to Tomcat or Jetty.

---

## 11.5 How Spring Boot Starts the Embedded Server

```mermaid
sequenceDiagram
    participant SA as SpringApplication
    participant CTX as ServletWebServerApplicationContext
    participant F as TomcatServletWebServerFactory (auto-configured)
    participant WS as TomcatWebServer
    participant DS as DispatcherServlet
    SA->>CTX: refresh()
    CTX->>CTX: onRefresh: createWebServer()
    CTX->>F: getWebServer(initializers)
    F->>F: apply WebServerFactoryCustomizers (server.* properties)
    F->>WS: create Tomcat, connector, context (not yet accepting)
    CTX->>CTX: register servlets, filters (DispatcherServlet, security filter chain)
    CTX->>CTX: instantiate remaining singletons
    CTX->>WS: finishRefresh: WebServerStartStopLifecycle.start()
    WS-->>CTX: listening on port 8080
    CTX->>CTX: publish ServletWebServerInitializedEvent
```

1. Boot detects the web application type (servlet classes present → servlet).
2. It creates a `ServletWebServerApplicationContext`.
3. Auto-configuration provides a `ServletWebServerFactory` (Tomcat or Jetty) based on the classpath.
4. Customizers apply `server.*` properties and your `WebServerFactoryCustomizer`s.
5. In `onRefresh`, the factory creates the server; servlets and filters (`DispatcherServlet`, filters as beans) are registered.
6. After all beans are created, a lifecycle bean starts the connector so the port accepts connections.

Registering your own servlets or filters:

```java
@Bean
FilterRegistrationBean<RequestIdFilter> requestIdFilter() {
    var reg = new FilterRegistrationBean<>(new RequestIdFilter());
    reg.addUrlPatterns("/api/*");
    reg.setOrder(Ordered.HIGHEST_PRECEDENCE);
    return reg;
}
```

### Key takeaways

- A web server factory bean (auto-configured per classpath) creates the server during context refresh.
- `server.*` properties are applied through customizers.
- The port opens only after all beans are created.

---

## 11.6 Server Configuration

| Property | Purpose | Default |
| --- | --- | --- |
| `server.port` | HTTP port | 8080 |
| `server.address` | Bind address | All interfaces |
| `server.servlet.context-path` | Base path | `/` |
| `server.shutdown` | `graceful` / `immediate` | graceful (Boot 3.4+) |
| `server.compression.enabled` | Gzip responses | false |
| `server.http2.enabled` | HTTP/2 | false |
| `server.error.include-stacktrace` | Stack traces in error responses | never |
| `server.error.include-message` | Exception messages in error responses | never |
| `server.forward-headers-strategy` | Honor `X-Forwarded-*` behind proxies | none (native on some platforms) |
| `server.max-http-request-header-size` | Header size limit | 8KB |
| `spring.servlet.multipart.max-file-size` | Upload limit | 1MB |
| `server.servlet.session.timeout` | Session timeout | 30m |

```yaml
server:
  port: 8080
  compression:
    enabled: true
    mime-types: application/json,text/html,text/css,application/javascript
    min-response-size: 2KB
  forward-headers-strategy: framework      # behind a load balancer / API gateway
  error:
    include-message: never                 # don't leak internals
    include-stacktrace: never
```

### Key takeaways

- `server.*` properties configure ports, paths, compression, HTTP/2, error details and limits.
- Use forward-header handling behind proxies.
- Keep error details hidden in production.

---

## 11.7 Changing the Server Port

```yaml
server:
  port: 8082
```

| Method | Example |
| --- | --- |
| Property file | `server.port=8082` |
| Environment variable | `SERVER_PORT=8082` |
| Command line | `--server.port=8082` |
| Random free port | `server.port=0` (useful in tests and for multiple local instances) |
| Disable HTTP server | `spring.main.web-application-type=none` |
| Separate management port | `management.server.port=9090` (Actuator on another port) |

```java
// Find the actual port when using port 0
@EventListener
void onServer(WebServerInitializedEvent e) { log.info("Port: {}", e.getWebServer().getPort()); }

// In tests
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class ApiIT {
    @LocalServerPort int port;
}
```

### Key takeaways

- Change the port with `server.port` via any property source.
- Port 0 chooses a random free port; read it from the web server event or `@LocalServerPort`.
- Actuator can use a separate management port.

---

## 11.8 Context Path Configuration

The **context path** is the URL prefix for the whole application.

```yaml
server:
  servlet:
    context-path: /orders              # all endpoints under /orders
spring:
  mvc:
    servlet:
      path: /                          # DispatcherServlet path within the context
```

| Config | Controller `@GetMapping("/api/items")` URL |
| --- | --- |
| Default | `http://host:8080/api/items` |
| `context-path: /orders` | `http://host:8080/orders/api/items` |

In microservices behind an API gateway, it's common to keep the context path at `/` and let the gateway route by prefix (see the API gateway guide); mixing both often causes double prefixes.

### Key takeaways

- `server.servlet.context-path` prefixes every URL in the app.
- Prefer root context paths behind gateways that route by prefix.
- Generated links and redirects respect the context path automatically.

---

## 11.9 HTTP and HTTPS Configuration

### HTTPS with SSL bundles (Boot 3.1+)

```yaml
spring:
  ssl:
    bundle:
      pem:
        web-server:
          keystore:
            certificate: file:/etc/tls/tls.crt
            private-key: file:/etc/tls/tls.key
          reload-on-update: true            # hot reload when cert-manager rotates certificates
server:
  port: 8443
  ssl:
    bundle: web-server
  http2:
    enabled: true                           # HTTP/2 over TLS (h2)
```

```yaml
# Alternative: a PKCS12 keystore
spring:
  ssl:
    bundle:
      jks:
        web-server:
          keystore:
            location: classpath:keystore.p12
            password: ${KEYSTORE_PASSWORD}
            type: PKCS12
```

```bash
# Self-signed certificate for local development
keytool -genkeypair -alias shop -keyalg RSA -keysize 2048 -storetype PKCS12 \
  -keystore keystore.p12 -validity 365 -dname "CN=localhost"
```

| Deployment pattern | Where TLS terminates |
| --- | --- |
| Behind a load balancer / ingress / gateway | At the edge; app serves HTTP internally (common) |
| Service mesh (Istio, Linkerd) | Sidecar handles mTLS between services |
| Direct exposure or zero-trust requirement | In the app with SSL bundles |

When TLS terminates at a proxy, set `server.forward-headers-strategy=framework` so the app knows the original scheme was HTTPS (for redirects and generated links).

### Key takeaways

- SSL bundles configure certificates (PEM or keystore) with hot reload.
- HTTP/2 is enabled with `server.http2.enabled`.
- TLS often terminates at the edge or mesh; configure forwarded headers accordingly.

---

## 11.10 Connection and Thread Settings

```mermaid
flowchart LR
    C["Clients"] --> Q["OS accept queue<br/>accept-count"]
    Q --> CONN["Accepted connections<br/>max-connections"]
    CONN --> TP["Worker threads<br/>threads.max<br/>(or virtual threads)"]
    TP --> APP["Your controller"]
```

| Setting (Tomcat) | Meaning | Tuning hint |
| --- | --- | --- |
| `server.tomcat.threads.max` | Max concurrent requests being processed (platform threads) | Size for blocking I/O; irrelevant with virtual threads |
| `server.tomcat.threads.min-spare` | Threads kept ready | |
| `server.tomcat.max-connections` | Open connections (including idle keep-alive) | Raise for many idle clients |
| `server.tomcat.accept-count` | Queue when `max-connections` reached | Beyond it, connections are refused |
| `server.tomcat.connection-timeout` | Time to wait for the request after connect | |
| `server.tomcat.keep-alive-timeout` | Idle keep-alive time | |
| `server.tomcat.max-keep-alive-requests` | Requests per connection | |

```yaml
spring:
  threads:
    virtual:
      enabled: true          # requests on virtual threads (Java 21+)
server:
  tomcat:
    max-connections: 10000
    accept-count: 200
    connection-timeout: 5s
```

| Rule of thumb | Why |
| --- | --- |
| Size thread pools and DB connection pools together | 200 threads with 10 DB connections means requests queue for connections |
| With virtual threads, limit downstream concurrency explicitly | Connection pools, bulkheads, semaphores (see the fault-tolerance guide) |
| Load-test with realistic latency | Defaults suit most apps; tune with data |
| Watch metrics | `tomcat.threads.busy`, `tomcat.connections.current`, `hikaricp.connections.pending` |

### Key takeaways

- Requests pass through the accept queue, connection limit and worker threads.
- Virtual threads remove the worker-thread limit but not downstream limits.
- Tune with load tests and Actuator metrics.

---

## Part 11 exercises

1. Switch a service from Tomcat to Jetty and compare startup logs and memory use.
2. Run with `server.port=0` and print the chosen port; write a `RANDOM_PORT` test.
3. Configure HTTPS with a self-signed PEM certificate and enable HTTP/2; verify with `curl -v --http2 -k`.
4. Load-test an endpoint with a 200 ms blocking call using platform threads, then virtual threads; compare throughput.

---

# Part 12: Application Structure and Layered Architecture

**Learning objectives:** structure a Spring Boot application into controller, service and repository layers; design entities and DTOs; apply separation of concerns and dependency inversion; choose package-by-feature; follow the request flow; apply clean code practices.

## 12.1 Standard Spring Boot Application Structure

```mermaid
flowchart TB
    CLIENT[HTTP client] --> C["Controller layer<br/>HTTP, validation, DTO mapping"]
    C --> S["Service layer<br/>business rules, transactions"]
    S --> R["Repository layer<br/>persistence"]
    R --> DB[(Database)]
    S --> EXT["Clients / adapters<br/>payment, email, other services"]
    C -.->|DTOs| CLIENT
    S -.->|domain entities| R
```

```
com.shopsphere.order
├── OrderApplication.java
├── order/
│   ├── OrderController.java         # web layer
│   ├── OrderService.java            # business layer
│   ├── OrderRepository.java         # persistence layer
│   ├── Order.java                   # entity
│   ├── OrderItem.java
│   ├── OrderStatus.java
│   └── dto/
│       ├── CreateOrderRequest.java
│       └── OrderResponse.java
├── payment/
│   ├── PaymentGateway.java          # port (interface)
│   └── StripePaymentGateway.java    # adapter
├── common/
│   ├── error/GlobalExceptionHandler.java
│   └── config/ClockConfig.java
```

| Layer | Responsibility | Must not |
| --- | --- | --- |
| Controller | HTTP mapping, input validation, DTO conversion, status codes | Contain business rules or access repositories directly |
| Service | Business logic, transactions, orchestration | Know about HTTP (`HttpServletRequest`, `ResponseEntity`) |
| Repository | Data access | Contain business decisions |
| Entity/domain | State and invariants | Depend on web or infrastructure |

### Key takeaways

- A typical Boot app has controller, service and repository layers plus domain and DTO types.
- Each layer has a single responsibility and calls only the layer below.
- Packages group these per feature.

---

## 12.2 Controller Layer

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    private final OrderService orders;
    private final OrderMapper mapper;

    public OrderController(OrderService orders, OrderMapper mapper) {
        this.orders = orders;
        this.mapper = mapper;
    }

    @PostMapping
    public ResponseEntity<OrderResponse> create(@Valid @RequestBody CreateOrderRequest request,
                                                @AuthenticationPrincipal Jwt jwt) {
        Order order = orders.placeOrder(jwt.getSubject(), mapper.toCommand(request));
        return ResponseEntity.created(URI.create("/api/orders/" + order.getId()))
                             .body(mapper.toResponse(order));
    }

    @GetMapping("/{id}")
    public OrderResponse get(@PathVariable long id) {
        return mapper.toResponse(orders.get(id));
    }

    @GetMapping
    public Page<OrderResponse> list(@RequestParam(defaultValue = "0") int page,
                                    @RequestParam(defaultValue = "20") @Max(100) int size) {
        return orders.list(PageRequest.of(page, size)).map(mapper::toResponse);
    }
}

@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(OrderNotFoundException.class)
    ProblemDetail notFound(OrderNotFoundException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, e.getMessage());   // RFC 9457
    }

    @ExceptionHandler(InsufficientStockException.class)
    ProblemDetail conflict(InsufficientStockException e) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, e.getMessage());
        pd.setProperty("sku", e.sku());
        return pd;
    }
}
```

| Do | Don't |
| --- | --- |
| Keep controllers thin: validate, delegate, map | Put `if` business rules here |
| Use DTOs for input and output | Expose JPA entities directly |
| Centralize error handling (`@RestControllerAdvice`, `ProblemDetail`) | Catch and format errors in each method |
| Return proper status codes | Return 200 with an error body |

### Key takeaways

- Controllers translate HTTP to method calls and back.
- They validate input, delegate to services and map DTOs.
- Centralize error handling with `@RestControllerAdvice` and `ProblemDetail`.

---

## 12.3 Service Layer

```java
@Service
@Transactional(readOnly = true)                          // default for reads
public class OrderService {
    private final OrderRepository orders;
    private final InventoryClient inventory;
    private final PaymentGateway payments;
    private final ApplicationEventPublisher events;
    private final Clock clock;

    public OrderService(OrderRepository orders, InventoryClient inventory, PaymentGateway payments,
                        ApplicationEventPublisher events, Clock clock) {
        this.orders = orders; this.inventory = inventory; this.payments = payments;
        this.events = events; this.clock = clock;
    }

    @Transactional                                       // write transaction
    public Order placeOrder(String customerId, PlaceOrderCommand cmd) {
        if (cmd.items().isEmpty()) throw new EmptyOrderException();
        inventory.reserve(cmd.items());                  // business rule: stock first
        Order order = Order.create(customerId, cmd.items(), Instant.now(clock));
        orders.save(order);
        events.publishEvent(new OrderPlacedEvent(order.getId(), customerId, order.total()));
        return order;
    }

    public Order get(long id) {
        return orders.findById(id).orElseThrow(() -> new OrderNotFoundException(id));
    }

    public Page<Order> list(Pageable pageable) { return orders.findAll(pageable); }
}
```

| Service responsibility | Example |
| --- | --- |
| Business rules and workflows | Reserve stock, then create order |
| Transaction boundaries | `@Transactional` |
| Orchestrating repositories and clients | Inventory, payment |
| Publishing domain events | `OrderPlacedEvent` |
| Throwing domain exceptions | `OrderNotFoundException` |

Keep services free of HTTP types so they're reusable from controllers, message listeners, schedulers and tests.

### Key takeaways

- Services hold business logic and transaction boundaries.
- They orchestrate repositories, external clients and events.
- They're independent of web concerns.

---

## 12.4 Repository Layer

```java
// Spring Data JPA repository
public interface OrderRepository extends JpaRepository<Order, Long> {

    List<Order> findByCustomerIdAndStatusOrderByCreatedAtDesc(String customerId, OrderStatus status);   // derived query

    @Query("select o from Order o join fetch o.items where o.id = :id")                                  // avoid N+1
    Optional<Order> findWithItems(@Param("id") long id);

    @Modifying
    @Query("update Order o set o.status = :status where o.id = :id")
    int updateStatus(@Param("id") long id, @Param("status") OrderStatus status);

    boolean existsByCustomerIdAndStatus(String customerId, OrderStatus status);
}

// Hand-written repository with JdbcClient for reporting queries
@Repository
public class OrderReportRepository {
    private final JdbcClient jdbc;
    public OrderReportRepository(JdbcClient jdbc) { this.jdbc = jdbc; }

    public List<DailyRevenue> revenueSince(LocalDate from) {
        return jdbc.sql("""
                SELECT created_at::date AS day, SUM(total) AS revenue
                FROM orders WHERE created_at >= :from GROUP BY day ORDER BY day
                """).param("from", from).query(DailyRevenue.class).list();
    }
}
```

| Repository rule | Why |
| --- | --- |
| One repository per aggregate root | Consistent boundaries |
| Expose domain types, not `ResultSet`s | Encapsulation |
| No business decisions | Keep rules in services/domain |
| Paginate large results | Memory and performance |
| Watch N+1 queries | Fetch joins, entity graphs, projections |

### Key takeaways

- Repositories encapsulate data access; Spring Data generates most of it.
- Use derived queries, `@Query`, or `JdbcClient` for custom SQL.
- Keep repositories free of business logic.

---

## 12.5 Entity and Model Layer

```java
@Entity
@Table(name = "orders")
public class Order {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String customerId;

    @Enumerated(EnumType.STRING)
    private OrderStatus status;

    private Instant createdAt;

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();

    @Version
    private long version;                                  // optimistic locking

    protected Order() { }                                  // for JPA

    public static Order create(String customerId, List<OrderLine> lines, Instant now) {
        Order o = new Order();
        o.customerId = customerId;
        o.status = OrderStatus.PLACED;
        o.createdAt = now;
        lines.forEach(l -> o.addItem(l.sku(), l.quantity(), l.unitPrice()));
        return o;
    }

    public void addItem(String sku, int qty, BigDecimal price) {
        if (status != OrderStatus.PLACED) throw new IllegalStateException("Order is not modifiable");
        items.add(new OrderItem(this, sku, qty, price));
    }

    public void cancel() {                                 // behavior + invariant, not just a setter
        if (status == OrderStatus.SHIPPED) throw new IllegalStateException("Shipped orders can't be cancelled");
        status = OrderStatus.CANCELLED;
    }

    public BigDecimal total() {
        return items.stream().map(OrderItem::lineTotal).reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    public Long getId() { return id; }
    public OrderStatus getStatus() { return status; }
    public List<OrderItem> getItems() { return Collections.unmodifiableList(items); }
}
```

| Guideline | Why |
| --- | --- |
| Put invariants and behavior in entities (`cancel()`) | Rich domain model; rules can't be bypassed |
| Avoid public setters for everything | Uncontrolled state changes |
| Use `@Version` | Detect concurrent updates |
| Store enums as strings | Reordering enum constants won't corrupt data |
| Don't use Lombok `@Data` on entities | `equals/hashCode/toString` on lazy relations cause bugs |
| Entities aren't DTOs | Separate API shape from persistence shape |

### Key takeaways

- Entities model persistent domain state and enforce invariants.
- Prefer behavior methods over setters.
- Keep entities separate from API DTOs.

---

## 12.6 DTO (Data Transfer Object) Layer

DTOs define the **API contract**: what goes in and out over HTTP (or messaging), independent of internal models.

```java
public record CreateOrderRequest(
        @NotEmpty @Size(max = 50) List<@Valid Line> items,
        @NotNull @Valid Address shippingAddress) {

    public record Line(@NotBlank String sku, @Min(1) @Max(99) int quantity) { }
    public record Address(@NotBlank String street, @NotBlank String city,
                          @Pattern(regexp = "[A-Z]{2}") String country) { }
}

public record OrderResponse(long id, String status, BigDecimal total, Instant createdAt, List<LineResponse> items) {
    public record LineResponse(String sku, int quantity, BigDecimal lineTotal) { }
}
```

| Why DTOs | Example problem avoided |
| --- | --- |
| Stable API independent of DB schema | Renaming a column doesn't break clients |
| Security | Clients can't set `status` or `id` (mass assignment) |
| No accidental data exposure | Internal fields (cost price, internal notes) not serialized |
| Avoid lazy-loading/serialization issues | No `LazyInitializationException` or infinite recursion |
| Validation per use case | Create vs update requests differ |

Mapping between entities and DTOs: hand-written mappers, records with static factories, or **MapStruct** (section 16.5).

### Key takeaways

- DTOs (ideally records) define API input/output separately from entities.
- They prevent mass assignment, leaks and serialization problems.
- Validate request DTOs with Bean Validation.

---

## 12.7 Separation of Concerns

Each part of the system handles one concern and knows as little as possible about others.

| Concern | Where it lives |
| --- | --- |
| HTTP and JSON | Controllers, DTOs, exception handlers |
| Business rules | Services, domain entities |
| Persistence | Repositories, JPA mappings |
| Integration (payments, email) | Adapters behind interfaces |
| Cross-cutting (logging, security, transactions, metrics) | AOP, filters, Spring Security, Micrometer |
| Configuration | `@ConfigurationProperties`, profiles |

```java
// Mixed concerns: hard to test and change
@PostMapping("/orders")
public String create(HttpServletRequest req) throws Exception {
    String body = req.getReader().lines().collect(Collectors.joining());
    // parse JSON by hand, open JDBC connection, compute totals, send email, build JSON response...
    return "{...}";
}
```

```java
// Separated: each class has one reason to change
@PostMapping
public ResponseEntity<OrderResponse> create(@Valid @RequestBody CreateOrderRequest req) { /* delegate */ return null; }
```

### Key takeaways

- Separate HTTP, business, persistence, integration and cross-cutting concerns.
- Each class should have one reason to change.
- Spring's layers and AOP make the separation natural.

---

## 12.8 Dependency Inversion Principle

**High-level modules shouldn't depend on low-level modules; both should depend on abstractions.**

```mermaid
flowchart TB
    subgraph bad["Without DIP"]
        OS1[OrderService] --> SG1[StripeClient SDK]
    end
    subgraph good["With DIP"]
        OS2[OrderService] --> PG["PaymentGateway<br/>(interface owned by the domain)"]
        SA[StripePaymentAdapter] -.implements.-> PG
        PA[PayPalPaymentAdapter] -.implements.-> PG
        SA --> SDK[Stripe SDK]
    end
```

```java
// Port defined in the order/payment domain, in domain terms
public interface PaymentGateway {
    PaymentResult charge(Money amount, PaymentMethod method, String idempotencyKey);
}

// Adapter: infrastructure detail
@Component
@Profile("prod")
class StripePaymentAdapter implements PaymentGateway {
    private final RestClient stripe;
    StripePaymentAdapter(RestClient stripePaymentClient) { this.stripe = stripePaymentClient; }
    public PaymentResult charge(Money amount, PaymentMethod method, String key) { /* map to Stripe API */ return null; }
}
```

| Benefit | Example |
| --- | --- |
| Swap providers | Stripe → Adyen without touching `OrderService` |
| Test easily | Fake gateway in unit tests |
| Domain language stays clean | No vendor types in business code |

This is the foundation of **hexagonal (ports and adapters)** and **clean architecture**.

### Key takeaways

- Business code depends on interfaces it owns; infrastructure implements them.
- Spring's DI wires adapters to ports.
- DIP enables swapping implementations and testing in isolation.

---

## 12.9 Package by Layer vs. Package by Feature

```
Package by layer                       Package by feature
com.shopsphere                         com.shopsphere
├── controller/                        ├── order/
│   ├── OrderController                │   ├── OrderController
│   ├── ProductController              │   ├── OrderService
│   └── CustomerController             │   ├── OrderRepository
├── service/                           │   └── Order
│   ├── OrderService                   ├── product/
│   ├── ProductService                 │   ├── ProductController
│   └── CustomerService                │   ├── ProductService
├── repository/                        │   └── ...
│   └── ...                            └── customer/
└── model/                                 └── ...
```

| | Package by layer | Package by feature |
| --- | --- | --- |
| Cohesion | Low: one feature spread across packages | High: one feature in one package |
| Visibility | Everything must be `public` | Package-private classes possible |
| Navigation | Jump across packages for one change | Change stays in one package |
| Scaling | Packages grow huge | Features scale independently |
| Extracting a microservice | Hard | Easier: the package is the candidate |
| Familiarity | Common in tutorials | Recommended for real apps |

```java
// Package by feature lets you hide internals
package com.shopsphere.order;

public class OrderService { }                     // public API of the module
class OrderPricing { }                            // package-private: invisible to other features
interface OrderRepository extends JpaRepository<Order, Long> { }   // package-private repository
```

**Spring Modulith** can verify that feature modules only use each other's public APIs:

```java
@Test
void verifyModules() {
    ApplicationModules.of(ShopApplication.class).verify();
}
```

### Key takeaways

- Package by feature groups everything for one capability together.
- It improves cohesion, encapsulation and future service extraction.
- Spring Modulith can enforce module boundaries.

---

## 12.10 Application Flow

Full flow of `POST /api/orders` through a ShopSphere service:

```mermaid
sequenceDiagram
    participant Client
    participant Filter as Filters (security, request id)
    participant DS as DispatcherServlet
    participant Ctrl as OrderController
    participant Svc as OrderService (transactional proxy)
    participant Inv as InventoryClient
    participant Repo as OrderRepository
    participant DB as PostgreSQL
    participant L as Event listener
    Client->>Filter: POST /api/orders + JWT + JSON
    Filter->>Filter: authenticate, add request id to MDC
    Filter->>DS: forward
    DS->>Ctrl: deserialize to CreateOrderRequest, validate
    Ctrl->>Svc: placeOrder(customerId, command)
    Svc->>Svc: proxy begins transaction
    Svc->>Inv: reserve(items) via RestClient
    Inv-->>Svc: reserved
    Svc->>Repo: save(order)
    Repo->>DB: INSERT orders, order_items
    Svc->>L: publish OrderPlacedEvent
    Svc->>Svc: proxy commits transaction
    L-->>L: AFTER_COMMIT listener sends confirmation
    Svc-->>Ctrl: Order
    Ctrl-->>DS: ResponseEntity 201 + OrderResponse
    DS-->>Client: 201 Created JSON
```

| Stage | Spring component |
| --- | --- |
| Security, logging, CORS | Servlet filters (Spring Security filter chain) |
| Routing | `DispatcherServlet`, handler mappings |
| JSON → object, validation | `HttpMessageConverter` (Jackson), `@Valid` |
| Business logic + transaction | Service with `@Transactional` proxy |
| Data access | Spring Data repository, Hibernate, HikariCP |
| Error mapping | `@RestControllerAdvice` |
| Object → JSON | Message converters |

### Key takeaways

- Requests pass filters, the dispatcher, controller, transactional service, repositories and back.
- Each step is a Spring component you can customize.
- Errors anywhere are translated centrally into HTTP responses.

---

## 12.11 Clean Code Practices

| Practice | Example |
| --- | --- |
| Meaningful names | `placeOrder`, not `process`; `OrderPlacedEvent`, not `Event1` |
| Small, focused methods | One level of abstraction per method |
| Constructor injection, immutable fields | Section 3.2 |
| Records for DTOs, events and value objects | `record Money(BigDecimal amount, Currency currency)` |
| No magic numbers | `@ConfigurationProperties` or constants |
| Specific exceptions | `OrderNotFoundException` rather than `RuntimeException("not found")` |
| Don't swallow exceptions | Log with context or rethrow |
| Validate at the boundary | DTO validation in controllers, invariants in entities |
| Avoid `Optional` fields and parameters | Use it for return values |
| Consistent formatting and static analysis | Spotless, Checkstyle, Error Prone, Sonar |
| Tests at every level | Unit, slice (`@WebMvcTest`, `@DataJpaTest`), integration (Testcontainers) |
| Keep `@Transactional` on services, public methods | Proxies only intercept external public calls |
| Document APIs | springdoc-openapi |

```java
// Before
public double calc(List<Item> l, String c) {
    double t = 0;
    for (Item i : l) t += i.p * i.q;
    if (c != null && c.equals("SUMMER10")) t = t * 0.9;
    return t;
}

// After
public Money totalWithDiscount(List<OrderLine> lines, Optional<Coupon> coupon) {
    Money subtotal = lines.stream().map(OrderLine::lineTotal).reduce(Money.ZERO_EUR, Money::add);
    return coupon.map(c -> c.applyTo(subtotal)).orElse(subtotal);
}
```

### Key takeaways

- Clear names, small methods and specific types make Spring apps maintainable.
- Use `BigDecimal`/`Money` for currency, records for data, specific exceptions for errors.
- Back structure with automated tests and static analysis.

---

## Part 12 exercises

1. Restructure a package-by-layer project into package-by-feature and make repositories package-private.
2. Replace an exposed entity in a controller with request/response DTOs; show the mass-assignment issue it prevents.
3. Introduce a `PaymentGateway` port with Stripe and fake adapters; write a unit test using the fake.
4. Add a `ProblemDetail`-based global exception handler and test it with `@WebMvcTest`.

---

# Part 13: Spring AOP

**Learning objectives:** understand cross-cutting concerns and AOP terminology; write aspects with all advice types; use pointcut expressions; understand proxy-based AOP and its limitations; apply AOP in real use cases.

## 13.1 Introduction to AOP

**Aspect-Oriented Programming (AOP)** modularizes behavior that cuts across many classes (logging, security, transactions, metrics) into separate units called **aspects**, instead of scattering it through business code.

```mermaid
flowchart LR
    subgraph without["Without AOP"]
        A1["OrderService.place:<br/>log + metrics + tx + logic"]
        A2["PaymentService.charge:<br/>log + metrics + tx + logic"]
    end
    subgraph with["With AOP"]
        B1["OrderService.place: logic"]
        B2["PaymentService.charge: logic"]
        ASP["Aspects: logging, metrics, transactions"] -.applied to.-> B1
        ASP -.applied to.-> B2
    end
```

Spring itself uses AOP for `@Transactional`, `@Cacheable`, `@Async`, `@PreAuthorize`, `@Retryable` and `@Observed`. Add AspectJ annotation support with:

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-aspectj</artifactId>    <!-- Boot 3: spring-boot-starter-aop -->
</dependency>
```

### Key takeaways

- AOP extracts cross-cutting behavior into aspects.
- Spring's declarative features are implemented with AOP.
- Add the AspectJ starter to write your own aspects with annotations.

---

## 13.2 Cross-Cutting Concerns

| Concern | Why it cuts across |
| --- | --- |
| Logging and tracing | Needed in many services |
| Performance metrics | Timing many methods |
| Transactions | All writing service methods |
| Security / authorization | Many operations |
| Caching | Many read methods |
| Auditing | Many state changes |
| Retry, rate limiting | Calls to external systems |
| Exception translation | All repositories |
| Multi-tenancy context | Every data access |

```java
// Scattered concern (before AOP)
public Order place(PlaceOrderCommand cmd) {
    long start = System.nanoTime();
    log.info("place called with {}", cmd);
    try {
        // business logic...
        return order;
    } finally {
        meterRegistry.timer("order.place").record(System.nanoTime() - start, TimeUnit.NANOSECONDS);
    }
}
```

### Key takeaways

- Cross-cutting concerns appear in many classes but aren't their main purpose.
- Implementing them inline causes duplication and clutter.
- AOP centralizes them.

---

## 13.3 Aspect, Advice, Join Point and Pointcut

| Term | Meaning | Example |
| --- | --- | --- |
| **Aspect** | A module of cross-cutting behavior | `PerformanceAspect` class |
| **Join point** | A point during execution where an aspect can apply; in Spring AOP always a **method execution** | `OrderService.place(..)` running |
| **Pointcut** | Expression selecting join points | `execution(* com.shopsphere..*Service.*(..))` |
| **Advice** | Code run at selected join points, with a timing | `@Around`, `@Before`... |
| **Target** | The object being advised | `OrderService` instance |
| **Proxy** | Object wrapping the target to apply advice | CGLIB subclass of `OrderService` |
| **Weaving** | Linking aspects with targets | Spring: at runtime via proxies; AspectJ: compile/load time |
| **Introduction** | Adding interfaces to existing classes | `@DeclareParents` (rare) |

```mermaid
flowchart LR
    CALLER[Caller] --> PROXY["Proxy"]
    PROXY --> ADV["Advice runs<br/>(selected by pointcut)"]
    ADV --> TARGET["Target method<br/>(join point)"]
    TARGET --> ADV
    ADV --> PROXY
    PROXY --> CALLER
```

### Key takeaways

- An aspect contains advice; pointcuts choose join points where advice runs.
- Spring AOP join points are method executions on beans.
- Weaving happens at runtime through proxies.

---

## 13.4 @Aspect and @Around Advice

`@Around` wraps the method: it decides whether, when and how the target runs, and can change arguments, return values and exceptions.

```java
@Aspect
@Component
public class PerformanceAspect {
    private static final Logger log = LoggerFactory.getLogger(PerformanceAspect.class);
    private final MeterRegistry meters;

    public PerformanceAspect(MeterRegistry meters) { this.meters = meters; }

    @Around("within(@org.springframework.stereotype.Service *)")
    public Object time(ProceedingJoinPoint pjp) throws Throwable {
        String name = pjp.getSignature().getDeclaringType().getSimpleName() + "." + pjp.getSignature().getName();
        long start = System.nanoTime();
        String outcome = "success";
        try {
            return pjp.proceed();                                 // call the target (MUST be called and returned)
        } catch (Throwable t) {
            outcome = t.getClass().getSimpleName();
            throw t;                                              // don't swallow
        } finally {
            long nanos = System.nanoTime() - start;
            meters.timer("service.method", "method", name, "outcome", outcome).record(nanos, TimeUnit.NANOSECONDS);
            if (nanos > 500_000_000) log.warn("Slow call {} took {} ms", name, nanos / 1_000_000);
        }
    }
}
```

### Annotation-driven aspect

```java
@Target(ElementType.METHOD) @Retention(RetentionPolicy.RUNTIME)
public @interface Idempotent { String key(); }

@Aspect
@Component
public class IdempotencyAspect {
    private final IdempotencyStore store;
    public IdempotencyAspect(IdempotencyStore store) { this.store = store; }

    @Around("@annotation(idempotent)")                             // binds the annotation instance
    public Object once(ProceedingJoinPoint pjp, Idempotent idempotent) throws Throwable {
        String key = evaluateKey(idempotent.key(), pjp);           // e.g. SpEL over arguments
        Optional<Object> previous = store.find(key);
        if (previous.isPresent()) return previous.get();
        Object result = pjp.proceed();
        store.save(key, result);
        return result;
    }

    private String evaluateKey(String expression, ProceedingJoinPoint pjp) { /* SpEL evaluation */ return expression; }
}
```

| `@Around` mistakes | Effect |
| --- | --- |
| Forgetting `proceed()` | Target never runs |
| Not returning `proceed()`'s result | Caller gets `null` |
| Catching and swallowing exceptions | Failures hidden, transactions may commit |

### Key takeaways

- `@Aspect` + `@Component` define an aspect bean.
- `@Around` wraps calls via `ProceedingJoinPoint.proceed()`.
- Always return the result and rethrow exceptions unless you intend otherwise.

---

## 13.5 @Before and @After Advice

```java
@Aspect
@Component
public class AuditAspect {

    @Before("execution(* com.shopsphere.order.OrderService.cancel(..)) && args(orderId, ..)")
    public void beforeCancel(JoinPoint jp, long orderId) {                // runs before; can't stop the call (except by throwing)
        log.info("User {} cancelling order {}", currentUser(), orderId);
    }

    @After("execution(* com.shopsphere..*Service.*(..))")                 // like finally: success or exception
    public void after(JoinPoint jp) {
        MDC.remove("operation");
    }
}
```

| Advice | Runs | Can prevent the call? | Sees result/exception? |
| --- | --- | --- | --- |
| `@Before` | Before method | Only by throwing | No |
| `@After` | After method, always (finally) | No | No |
| `@AfterReturning` | After success | No | Result |
| `@AfterThrowing` | After exception | No | Exception |
| `@Around` | Wraps | Yes | Both |

`JoinPoint` gives access to the signature (`getSignature()`), arguments (`getArgs()`), target (`getTarget()`) and proxy (`getThis()`).

### Key takeaways

- `@Before` runs before the method; `@After` runs afterwards regardless of outcome.
- Use the least powerful advice that does the job.
- `JoinPoint` provides method and argument details.

---

## 13.6 @AfterReturning and @AfterThrowing Advice

```java
@Aspect
@Component
public class OrderEventsAspect {

    @AfterReturning(pointcut = "execution(* com.shopsphere.order.OrderService.placeOrder(..))", returning = "order")
    public void afterPlaced(Order order) {                     // only when the method returns normally
        log.info("Order {} placed, total {}", order.getId(), order.total());
    }

    @AfterThrowing(pointcut = "within(com.shopsphere..*)", throwing = "ex")
    public void onError(JoinPoint jp, DataAccessException ex) { // only for this exception type (and subclasses)
        log.error("Data access failure in {}", jp.getSignature().toShortString(), ex);
    }
}
```

| Detail | Behavior |
| --- | --- |
| `returning` parameter type | Advice runs only if the return value matches the type |
| `throwing` parameter type | Advice runs only for matching exception types |
| Modify return value | Not possible in `@AfterReturning` (use `@Around`) |
| Suppress exception | Not possible in `@AfterThrowing` (use `@Around`) |

### Key takeaways

- `@AfterReturning` reacts to successful results; `@AfterThrowing` to exceptions.
- Parameter types filter which results/exceptions trigger the advice.
- Neither can change the outcome; use `@Around` for that.

---

## 13.7 Pointcut Expressions

| Designator | Matches | Example |
| --- | --- | --- |
| `execution` | Method signatures | `execution(public * com.shopsphere..*Service.*(..))` |
| `within` | All methods in types/packages | `within(com.shopsphere.order..*)` |
| `@annotation` | Methods with an annotation | `@annotation(com.shopsphere.audit.Audited)` |
| `@within` | Methods in types with an annotation | `@within(org.springframework.stereotype.Repository)` |
| `args` | Argument types (and binding) | `args(java.lang.Long, ..)` |
| `@args` | Arguments whose types carry an annotation | `@args(com.shopsphere.Sensitive)` |
| `this` / `target` | Proxy / target type | `target(com.shopsphere.payment.PaymentGateway)` |
| `bean` (Spring-only) | Bean names | `bean(*Service)` |

### `execution` syntax

```
execution( modifiers? return-type declaring-type? method-name(params) throws? )

execution(* *(..))                                         any method
execution(public * *(..))                                  any public method
execution(* com.shopsphere.order.OrderService.*(..))       any method of OrderService
execution(* com.shopsphere..*.find*(..))                   find* methods in any subpackage
execution(* *(String, ..))                                 first parameter String
execution(java.util.List com.shopsphere..*Repository.*(..))   returning List
```

| Wildcard | Meaning |
| --- | --- |
| `*` | Any single element (type, name, package segment) |
| `..` in packages | Any number of subpackages |
| `..` in parameters | Any number of parameters |

### Named, reusable pointcuts

```java
@Aspect
@Component
public class Pointcuts {
    @Pointcut("within(com.shopsphere..*)")
    public void inShop() { }

    @Pointcut("within(@org.springframework.stereotype.Service *)")
    public void serviceLayer() { }

    @Pointcut("@annotation(com.shopsphere.audit.Audited)")
    public void audited() { }

    @Pointcut("inShop() && serviceLayer() && !audited()")      // combine with &&, ||, !
    public void unauditedServices() { }
}

@Aspect
@Component
class TracingAspect {
    @Around("com.shopsphere.aop.Pointcuts.serviceLayer()")
    Object trace(ProceedingJoinPoint pjp) throws Throwable { return pjp.proceed(); }
}
```

Prefer annotation-based pointcuts (`@annotation(...)`) for opt-in behavior: they're explicit and survive refactoring better than name patterns.

### Key takeaways

- `execution`, `within`, `@annotation` and `bean` are the most used designators.
- Wildcards `*` and `..` match names, packages and parameters.
- Name and combine pointcuts; prefer annotation-based ones for clarity.

---

## 13.8 Proxy-Based AOP

Spring AOP applies aspects by wrapping beans in **proxies** created by a `BeanPostProcessor` at startup.

```mermaid
flowchart LR
    CTRL[OrderController] -->|calls| PX["OrderService PROXY<br/>(CGLIB subclass)"]
    PX -->|advice chain: tx, metrics, audit| T["OrderService target"]
    T -->|"this.helper() — internal call"| T
```

| Proxy type | When | Notes |
| --- | --- | --- |
| CGLIB (subclass) | Default in Spring Boot (`spring.aop.proxy-target-class=true`) | Can't proxy `final` classes/methods |
| JDK dynamic proxy | Target implements interfaces and CGLIB disabled | Only interface methods |

### Limitations

| Limitation | Example | Workaround |
| --- | --- | --- |
| **Self-invocation** bypasses the proxy | `this.placeOrder()` inside the same class: no transaction, no aspect | Move method to another bean; inject self lazily; or use AspectJ weaving |
| Only public (and protected/package for CGLIB) non-final methods | `private` `@Transactional` method ignored | Make it public on a bean |
| Only Spring beans | `new OrderService()` has no aspects | Get beans from the container |
| Only method execution join points | No field access or constructor join points | Full AspectJ |
| Small runtime overhead | Extra calls per invocation | Usually negligible |

```java
@Service
public class OrderService {
    public void placeAll(List<PlaceOrderCommand> cmds) {
        cmds.forEach(this::place);                   // self-invocation: @Transactional on place() is IGNORED
    }

    @Transactional
    public void place(PlaceOrderCommand cmd) { }
}
```

**Full AspectJ** (compile-time or load-time weaving) removes these limitations but adds build complexity; most applications stay with proxies.

### Key takeaways

- Spring AOP uses runtime proxies (CGLIB by default in Boot).
- Internal `this.` calls, private/final methods and non-beans aren't advised.
- AspectJ weaving lifts the limits at the cost of complexity.

---

## 13.9 AOP Use Cases

| Use case | Typically done with |
| --- | --- |
| Transactions | `@Transactional` (built-in) |
| Caching | `@Cacheable`, `@CacheEvict` |
| Security | `@PreAuthorize` (method security) |
| Retry and concurrency limits | `@Retryable`, `@ConcurrencyLimit` (Spring Framework 7 resilience) |
| Async execution | `@Async` |
| Observability | `@Observed`, `@Timed`, `@Counted` (Micrometer) |
| Auditing | Custom `@Audited` aspect |
| Logging entry/exit | Custom aspect (sparingly) |
| Idempotency | Custom `@Idempotent` aspect |
| Feature flags | Custom aspect checking a flag |
| Multi-tenancy | Aspect setting tenant filters |

### Example: auditing with a custom annotation

```java
@Target(ElementType.METHOD) @Retention(RetentionPolicy.RUNTIME)
public @interface Audited { String action(); }

@Aspect
@Component
public class AuditingAspect {
    private final AuditLogger audit;
    public AuditingAspect(AuditLogger audit) { this.audit = audit; }

    @AfterReturning("@annotation(audited)")
    public void audit(JoinPoint jp, Audited audited) {
        String user = Optional.ofNullable(SecurityContextHolder.getContext().getAuthentication())
                              .map(Authentication::getName).orElse("system");
        audit.record(user, audited.action(), Map.of("args", Arrays.toString(jp.getArgs())));
    }
}

@Service
public class ProductAdminService {
    @Audited(action = "PRODUCT_PRICE_CHANGED")
    public void changePrice(String sku, BigDecimal newPrice) { /* ... */ }
}
```

| When not to use AOP | Why |
| --- | --- |
| Core business logic | Hidden behavior surprises readers |
| Things that need to be visible in the method | Explicit code is clearer |
| Performance-critical tight loops | Proxy overhead |

### Key takeaways

- Spring's declarative annotations cover the most common AOP needs.
- Write custom aspects for auditing, idempotency and similar opt-in behavior.
- Keep business logic explicit, not hidden in aspects.

---

## Part 13 exercises

1. Write a `@Timed`-like aspect that records a Micrometer timer for every service method.
2. Implement `@Audited` with `@AfterReturning` and log the current user.
3. Demonstrate the self-invocation problem with `@Transactional` and fix it by extracting a bean.
4. Write pointcuts for: all repository methods, all methods returning `Optional`, all methods with a `Long` first argument.

---

# Part 14: Spring Boot Actuator

**Learning objectives:** add Actuator; use the health, info, metrics, env and beans endpoints; configure exposure; write custom health and info contributors; secure endpoints; understand monitoring basics.

## 14.1 Introduction to Spring Boot Actuator

**Actuator** adds production-ready features to monitor and manage an application: health checks, metrics, environment and configuration insight, loggers, thread dumps and more, over HTTP or JMX.

```mermaid
flowchart LR
    APP["order-service + Actuator"] -->|/actuator/health/liveness, readiness| K8S[Kubernetes probes]
    APP -->|/actuator/prometheus| PROM[Prometheus] --> GRAF[Grafana]
    APP -->|OTLP traces/metrics| OTEL[OpenTelemetry collector]
    APP -->|/actuator/info, loggers, env| OPS[Operators / admin UI]
```

| Endpoint | Purpose |
| --- | --- |
| `health` | Up/down status and component details |
| `info` | Build, git, Java, OS and custom info |
| `metrics` | Micrometer metrics browser |
| `prometheus` | Metrics in Prometheus format (needs registry dependency) |
| `env`, `configprops` | Effective configuration (values sanitized) |
| `beans`, `conditions`, `mappings` | Beans, auto-configuration report, request mappings |
| `loggers` | View and **change** log levels at runtime |
| `threaddump`, `heapdump` | Diagnostics |
| `startup` | Startup step timings |
| `scheduledtasks`, `caches`, `httpexchanges`, `sbom` | Specialized insight |
| `shutdown` | Shut down the app (disabled by default) |

### Key takeaways

- Actuator exposes operational endpoints for health, metrics, config and diagnostics.
- It integrates with Kubernetes, Prometheus and OpenTelemetry.
- Endpoints are accessible over HTTP (under `/actuator`) or JMX.

---

## 14.2 Actuator Dependencies

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

<!-- Prometheus scrape endpoint -->
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>

<!-- Optional: OpenTelemetry export (traces, metrics, logs) -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-opentelemetry</artifactId>
</dependency>
```

Add build and git info for the `info` endpoint:

```xml
<plugin>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-maven-plugin</artifactId>
  <executions>
    <execution><goals><goal>build-info</goal></goals></execution>
  </executions>
</plugin>
<plugin>
  <groupId>io.github.git-commit-id</groupId>
  <artifactId>git-commit-id-maven-plugin</artifactId>
</plugin>
```

By default, only the `health` endpoint is exposed over HTTP; you must opt in to every other endpoint.

### Key takeaways

- Add `spring-boot-starter-actuator`; add Micrometer registries for metric backends.
- Build-info and git plugins enrich the `info` endpoint.
- Only `health` is exposed over HTTP by default.

---

## 14.3 Health Endpoint

```bash
curl localhost:8080/actuator/health
# {"status":"UP"}
```

```yaml
management:
  endpoint:
    health:
      show-details: when-authorized        # never (default) | when-authorized | always
      show-components: always
      roles: OPS
      probes:
        enabled: true                      # auto-enabled on Kubernetes
      group:
        readiness:
          include: readinessState, db, redis
  health:
    diskspace:
      threshold: 1GB
```

```json
{
  "status": "UP",
  "components": {
    "db": { "status": "UP", "details": { "database": "PostgreSQL", "validationQuery": "isValid()" } },
    "diskSpace": { "status": "UP", "details": { "free": 52000000000, "threshold": 1073741824 } },
    "livenessState": { "status": "UP" },
    "readinessState": { "status": "UP" },
    "redis": { "status": "UP", "details": { "version": "7.4.0" } }
  }
}
```

| Status | HTTP code | Meaning |
| --- | --- | --- |
| `UP` | 200 | Healthy |
| `DOWN` | 503 | Unhealthy |
| `OUT_OF_SERVICE` | 503 | Taken out deliberately |
| `UNKNOWN` | 200 | Can't determine |

### Kubernetes probes

| Endpoint | Probe | Contains |
| --- | --- | --- |
| `/actuator/health/liveness` | livenessProbe | Only `livenessState`: is the JVM/app broken? |
| `/actuator/health/readiness` | readinessProbe | `readinessState` + dependencies you choose |

Don't include external dependencies (database, other services) in **liveness**: a database outage would make Kubernetes restart every pod, which doesn't fix the database.

### Key takeaways

- `/actuator/health` aggregates auto-configured indicators (db, disk, redis...).
- Configure detail visibility and health groups.
- Use separate liveness and readiness groups; keep dependencies out of liveness.

---

## 14.4 Info Endpoint

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, info
  info:
    env:
      enabled: true          # expose info.* properties
    java:
      enabled: true
    os:
      enabled: true
    git:
      mode: simple           # or full
info:
  app:
    name: ${spring.application.name}
    description: ShopSphere order service
    team: checkout
```

```json
{
  "app": { "name": "order-service", "description": "ShopSphere order service", "team": "checkout" },
  "build": { "artifact": "order-service", "version": "1.4.0", "time": "2026-12-10T09:14:22Z" },
  "git": { "branch": "main", "commit": { "id": "a1b2c3d", "time": "2026-12-10T08:55:01Z" } },
  "java": { "version": "25.0.1", "vendor": { "name": "Eclipse Adoptium" } }
}
```

| Contributor | Enabled by default | Source |
| --- | --- | --- |
| `build` | Yes, if `META-INF/build-info.properties` exists | `build-info` goal |
| `git` | Yes, if `git.properties` exists | git-commit-id plugin |
| `env` | No | `info.*` properties |
| `java`, `os`, `process`, `ssl` | No | Runtime |

### Key takeaways

- `/actuator/info` shows build, git, Java, OS and custom information.
- Enable contributors explicitly; build/git need build plugins.
- Useful for "which version is running where?"

---

## 14.5 Metrics Endpoint

Actuator uses **Micrometer**, a vendor-neutral metrics facade (like SLF4J for metrics).

```bash
curl localhost:8080/actuator/metrics
# {"names":["http.server.requests","jvm.memory.used","hikaricp.connections.active","process.cpu.usage", ...]}

curl "localhost:8080/actuator/metrics/http.server.requests?tag=uri:/api/orders&tag=status:201"
```

| Auto-configured metric families | Examples |
| --- | --- |
| HTTP server/client | `http.server.requests`, `http.client.requests` |
| JVM | `jvm.memory.used`, `jvm.gc.pause`, `jvm.threads.live` |
| System/process | `system.cpu.usage`, `process.uptime` |
| Connection pools | `hikaricp.connections.active`, `.pending` |
| Server | `tomcat.sessions.active.current`, `tomcat.threads.busy` |
| Caches, Kafka, RabbitMQ, executors, logback | When present |

### Custom metrics

```java
@Service
public class CheckoutMetrics {
    private final Counter ordersPlaced;
    private final DistributionSummary orderValue;

    public CheckoutMetrics(MeterRegistry registry) {
        this.ordersPlaced = Counter.builder("shop.orders.placed")
                .description("Orders placed").tag("channel", "web").register(registry);
        this.orderValue = DistributionSummary.builder("shop.orders.value")
                .baseUnit("EUR").publishPercentiles(0.5, 0.95).register(registry);
    }

    public void recordOrder(BigDecimal total) {
        ordersPlaced.increment();
        orderValue.record(total.doubleValue());
    }
}

// Or declaratively
@Timed(value = "shop.checkout.duration", histogram = true)
public Order checkout(Cart cart) { /* ... */ return null; }
```

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, info, metrics, prometheus
  metrics:
    tags:
      application: ${spring.application.name}       # common tag on every metric
    distribution:
      percentiles-histogram:
        http.server.requests: true
```

Avoid high-cardinality tags (user IDs, order IDs): each value creates a new time series. The observability guide covers metrics, tracing and dashboards in depth.

### Key takeaways

- Micrometer powers Actuator metrics with many auto-configured meters.
- Add counters, timers and distribution summaries for business metrics.
- Expose `prometheus` for scraping; keep tag cardinality low.

---

## 14.6 Environment Endpoint

```bash
curl localhost:8080/actuator/env
curl localhost:8080/actuator/env/server.port
```

```json
{
  "property": { "source": "systemEnvironment", "value": "8082" },
  "activeProfiles": ["prod"],
  "propertySources": [
    { "name": "commandLineArgs", "property": null },
    { "name": "systemEnvironment", "property": { "value": "8082", "origin": "System Environment Property \"SERVER_PORT\"" } },
    { "name": "Config resource 'class path resource [application.yml]'", "property": { "value": "8080", "origin": "class path resource [application.yml] - 5:9" } }
  ]
}
```

| Fact | Detail |
| --- | --- |
| Shows | All property sources in precedence order with origins |
| Sanitization | Values are hidden by default (`management.endpoint.env.show-values=never`) |
| Show values | `when-authorized` (with roles) or `always` (dev only) |
| Related | `configprops` shows bound `@ConfigurationProperties` |

Ideal for answering "why does my app use this value?" (section 8.11).

### Key takeaways

- `/actuator/env` lists property sources, origins and the winning value.
- Values are masked by default; reveal them only to authorized users.
- Never expose it publicly.

---

## 14.7 Beans Endpoint

```bash
curl localhost:8080/actuator/beans | jq '.contexts.application.beans.orderService'
```

```json
{
  "aliases": [],
  "scope": "singleton",
  "type": "com.shopsphere.order.OrderService",
  "resource": "file [.../OrderService.class]",
  "dependencies": ["orderRepository", "inventoryClient", "paymentGateway", "applicationEventPublisher", "clock"]
}
```

Related diagnostic endpoints:

| Endpoint | Answers |
| --- | --- |
| `beans` | Which beans exist, their scope, type and dependencies |
| `conditions` | Why auto-configurations applied or not |
| `mappings` | Which URLs map to which controller methods |
| `configprops` | Bound configuration properties |
| `scheduledtasks` | Scheduled jobs |

### Key takeaways

- `/actuator/beans` shows every bean with scope, type and dependencies.
- Combine with `conditions` and `mappings` for debugging wiring and routing.
- Useful in development; restrict in production.

---

## 14.8 Configuring Actuator Endpoints

```yaml
management:
  endpoints:
    web:
      base-path: /actuator                    # default
      exposure:
        include: health, info, prometheus      # or "*"
        exclude: env, beans
    access:
      default: read-only                       # Boot 3.4+: none | read-only | unrestricted
  endpoint:
    health:
      show-details: when-authorized
    loggers:
      access: unrestricted                     # allow POST to change log levels
    shutdown:
      access: none
  server:
    port: 9090                                 # separate management port (not exposed via ingress)
```

| Concept | Meaning |
| --- | --- |
| **Access** (`none`, `read-only`, `unrestricted`) | Whether the endpoint exists and which operations are allowed (replaces older `enabled` flags) |
| **Exposure** | Whether it's reachable over HTTP or JMX |
| Base path / port | Where it's served |

### Changing a log level at runtime

```bash
curl -X POST localhost:9090/actuator/loggers/com.shopsphere.order \
     -H 'Content-Type: application/json' -d '{"configuredLevel":"DEBUG"}'
```

### Custom endpoint

```java
@Component
@Endpoint(id = "featureflags")
public class FeatureFlagsEndpoint {
    private final FeatureFlags flags;
    public FeatureFlagsEndpoint(FeatureFlags flags) { this.flags = flags; }

    @ReadOperation
    public Map<String, Boolean> all() { return flags.all(); }                       // GET /actuator/featureflags

    @WriteOperation
    public void set(@Selector String name, boolean enabled) { flags.set(name, enabled); }   // POST /actuator/featureflags/{name}
}
```

### Key takeaways

- Exposure controls reachability; access controls what operations are allowed.
- Expose only what you need; consider a separate management port.
- Custom endpoints use `@Endpoint` with read/write operations.

---

## 14.9 Custom Health Indicators

```java
@Component("paymentProvider")                                  // component name in health output
public class PaymentProviderHealthIndicator implements HealthIndicator {
    private final RestClient paymentRestClient;

    public PaymentProviderHealthIndicator(RestClient paymentRestClient) { this.paymentRestClient = paymentRestClient; }

    @Override
    public Health health() {
        try {
            long start = System.nanoTime();
            paymentRestClient.get().uri("/v1/health").retrieve().toBodilessEntity();
            return Health.up().withDetail("latencyMs", (System.nanoTime() - start) / 1_000_000).build();
        } catch (Exception e) {
            return Health.down(e).withDetail("provider", "stripe").build();
        }
    }
}
```

```json
"paymentProvider": { "status": "UP", "details": { "latencyMs": 84 } }
```

| Guideline | Why |
| --- | --- |
| Keep checks fast; use timeouts | Health endpoints are called frequently |
| Cache expensive checks | Avoid hammering dependencies |
| Decide which group it belongs to | Readiness yes; liveness usually no |
| Consider whether a dependency failure should fail readiness | If the service can degrade gracefully (fallbacks), maybe report `UP` with details |
| Custom statuses | `Health.status("DEGRADED")` with `management.endpoint.health.status.order` and HTTP mapping |

```yaml
management:
  endpoint:
    health:
      group:
        readiness:
          include: readinessState, db, paymentProvider
```

### Key takeaways

- Implement `HealthIndicator` to report on custom dependencies.
- Keep checks quick, time-limited and in the right health group.
- Avoid putting external dependencies into liveness.

---

## 14.10 Custom Info Endpoints

```java
@Component
public class CatalogInfoContributor implements InfoContributor {
    private final ProductRepository products;
    private final FeatureFlags flags;

    public CatalogInfoContributor(ProductRepository products, FeatureFlags flags) {
        this.products = products; this.flags = flags;
    }

    @Override
    public void contribute(Info.Builder builder) {
        builder.withDetail("catalog", Map.of(
                "productCount", products.count(),
                "features", flags.enabledNames(),
                "region", "EU"));
    }
}
```

```json
{ "catalog": { "productCount": 1834, "features": ["recommendations"], "region": "EU" } }
```

Keep info cheap and non-sensitive; anyone with access to `/actuator/info` sees it.

### Key takeaways

- `InfoContributor` adds custom details to `/actuator/info`.
- Combine static `info.*` properties with dynamic contributors.
- Expose only harmless information.

---

## 14.11 Securing Actuator Endpoints

| Risk | Example |
| --- | --- |
| Information disclosure | `env`, `configprops`, `beans`, `mappings` reveal internals |
| Sensitive data | `heapdump` contains secrets and user data in memory |
| Unauthorized changes | `loggers` POST, `shutdown`, custom write operations |

```java
@Configuration
public class ActuatorSecurityConfig {

    @Bean
    @Order(1)
    SecurityFilterChain actuatorChain(HttpSecurity http) throws Exception {
        http.securityMatcher(EndpointRequest.toAnyEndpoint())
            .authorizeHttpRequests(auth -> auth
                .requestMatchers(EndpointRequest.to(HealthEndpoint.class, InfoEndpoint.class)).permitAll()
                .requestMatchers(EndpointRequest.to("prometheus")).hasRole("MONITORING")
                .anyRequest().hasRole("OPS"))
            .httpBasic(Customizer.withDefaults());
        return http.build();
    }
}
```

| Defense | How |
| --- | --- |
| Minimal exposure | `exposure.include: health, info, prometheus` |
| Separate management port | `management.server.port=9090`, not routed by ingress/gateway |
| Authentication + roles | Spring Security chain for `EndpointRequest` |
| Hide details | `show-details: when-authorized`, `show-values: never` |
| Disable dangerous endpoints | `heapdump`, `shutdown` access `none` in prod |
| Network policy | Only Prometheus/monitoring namespace can reach the port |

### Key takeaways

- Actuator can leak sensitive information and allow changes; secure it.
- Expose few endpoints, use a separate port, require roles.
- Keep `heapdump`, `env` values and `shutdown` locked down.

---

## 14.12 Monitoring Basics

| Signal | Tooling | Actuator role |
| --- | --- | --- |
| Metrics | Prometheus + Grafana, cloud monitoring | `/actuator/prometheus`, Micrometer |
| Traces | OpenTelemetry, Zipkin, Tempo, Jaeger | Micrometer Tracing / OTel auto-configuration |
| Logs | ELK, Loki, cloud logging | Structured logging, trace IDs in logs |
| Health | Kubernetes probes, uptime checks | `/actuator/health/*` |

### What to watch (RED + USE)

| Category | Metrics |
| --- | --- |
| **Rate** | `http.server.requests` count per second |
| **Errors** | Requests with 5xx status, exception counts |
| **Duration** | p95/p99 latency of `http.server.requests` |
| Saturation | `hikaricp.connections.pending`, `tomcat.threads.busy`, CPU, heap |
| JVM health | GC pause time, heap after GC, thread count |
| Business | Orders placed per minute, payment failures |

```yaml
# Prometheus scrape config (simplified)
scrape_configs:
  - job_name: order-service
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ['order-service:9090']
```

```
# Example PromQL: p95 latency per endpoint
histogram_quantile(0.95, sum by (le, uri) (rate(http_server_requests_seconds_bucket{application="order-service"}[5m])))
```

The observability guide in this series covers dashboards, alerting and distributed tracing in detail.

### Key takeaways

- Actuator + Micrometer feed metrics, traces and health into monitoring systems.
- Watch rate, errors, duration and saturation, plus business metrics.
- Alert on symptoms users feel (latency, errors), not just resource usage.

---

## Part 14 exercises

1. Add Actuator and Prometheus; expose `health`, `info` and `prometheus` on port 9090.
2. Write a `PaymentProviderHealthIndicator` and include it in the readiness group only.
3. Add build and git info and a custom `InfoContributor`.
4. Secure all endpoints except `health` and `info` with a role; verify with curl.
5. Change a logger level at runtime through `/actuator/loggers`.

---

# Part 15: Logging

**Learning objectives:** understand SLF4J and Logback in Spring Boot; use log levels correctly; configure console and file output, custom patterns and structured JSON; log exceptions properly; configure logging per environment.

## 15.1 Introduction to Logging

Logs record what an application does, for debugging, auditing and operations.

```mermaid
flowchart LR
    CODE["Your code<br/>log.info(...)"] --> SLF4J["SLF4J API<br/>(facade)"]
    LIB["Libraries<br/>(Hibernate, Tomcat,<br/>commons-logging, JUL)"] -->|bridges| SLF4J
    SLF4J --> LB["Logback<br/>(implementation, default)"]
    LB --> CON[Console]
    LB --> FILE[Rolling file]
    LB --> JSON["Structured JSON<br/>→ log platform"]
```

Spring Boot defaults: **SLF4J + Logback**, console output, INFO level, a readable pattern, bridges for other logging APIs (JUL, Log4j API, commons-logging via Spring's JCL bridge).

| Good logging | Bad logging |
| --- | --- |
| Describes events with context (IDs, state) | "here", "error!!!" |
| Right level for the audience | Everything at INFO or ERROR |
| Structured and searchable | Free text that can't be queried |
| No secrets or personal data | Passwords, tokens, card numbers in logs |

### Key takeaways

- Spring Boot uses SLF4J as the API and Logback as the default implementation.
- Library logs are bridged into the same pipeline.
- Good logs are contextual, leveled, structured and safe.

---

## 15.2 SLF4J

**Simple Logging Facade for Java** is an API; the implementation (Logback, Log4j2) is chosen at deployment.

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

@Service
public class OrderService {
    private static final Logger log = LoggerFactory.getLogger(OrderService.class);

    public Order place(String customerId, PlaceOrderCommand cmd) {
        log.debug("Placing order for customer={} items={}", customerId, cmd.items().size());   // {} placeholders
        Order order = /* ... */ null;
        log.info("Order placed id={} customer={} total={}", order.getId(), customerId, order.total());
        return order;
    }
}
```

### Placeholders vs concatenation

```java
log.debug("Cart: " + cart);                 // builds the string (and calls toString) even if DEBUG is off
log.debug("Cart: {}", cart);                // formatting happens only if DEBUG is enabled
log.atDebug().setMessage("Cart {}").addArgument(() -> expensiveSummary(cart)).log();   // lazy supplier (SLF4J 2)
```

### Fluent API with key-value pairs (SLF4J 2)

```java
log.atInfo()
   .setMessage("Payment authorized")
   .addKeyValue("orderId", orderId)
   .addKeyValue("amount", amount)
   .log();                                // key-values become fields in structured logs
```

With Lombok, `@Slf4j` generates the `log` field (section 16.4).

### Key takeaways

- Code against SLF4J; the backend is swappable.
- Use `{}` placeholders, not string concatenation.
- SLF4J 2's fluent API adds lazy arguments and key-value pairs.

---

## 15.3 Logback

**Logback** is the default backend in Spring Boot. Its main concepts:

| Concept | Role |
| --- | --- |
| **Logger** | Named (usually by class), hierarchical: `com.shopsphere.order` is a child of `com.shopsphere` |
| **Level** | Threshold per logger, inherited from parents |
| **Appender** | Destination: console, file, rolling file, async, network |
| **Encoder/Layout** | Format: pattern or JSON |
| **Filter** | Accept/deny events |

```mermaid
flowchart TB
    ROOT["root logger: INFO"] --> SHOP["com.shopsphere: DEBUG"]
    SHOP --> ORDER["com.shopsphere.order: inherits DEBUG"]
    ROOT --> HIB["org.hibernate.SQL: WARN"]
    ROOT --> APP1[Console appender]
    ROOT --> APP2[Rolling file appender]
```

To use **Log4j2** instead, exclude `spring-boot-starter-logging` and add `spring-boot-starter-log4j2`.

### Key takeaways

- Logback organizes logging into loggers, levels, appenders and encoders.
- Logger levels are inherited down the package hierarchy.
- Log4j2 can replace Logback via starters.

---

## 15.4 Log Levels

| Level | Use for | Example |
| --- | --- | --- |
| `ERROR` | Failures needing attention; request/operation failed | Payment provider unreachable after retries |
| `WARN` | Unexpected but handled; potential problems | Retry attempt, fallback used, deprecated config |
| `INFO` | Significant business/lifecycle events | Order placed, app started |
| `DEBUG` | Diagnostic detail for developers | Calculated discount, cache miss |
| `TRACE` | Very fine-grained | Each loop iteration, raw payloads |
| `OFF` | Disable logging for a logger | |

A logger set to `INFO` emits INFO, WARN and ERROR; DEBUG and TRACE are discarded.

```yaml
logging:
  level:
    root: INFO
    com.shopsphere: DEBUG
    org.springframework.web: INFO
    org.hibernate.SQL: DEBUG                         # SQL statements
    org.hibernate.orm.jdbc.bind: TRACE               # bound parameter values (dev only!)
```

```bash
java -jar app.jar --debug                 # DEBUG for core loggers (Spring, Hibernate, Tomcat) + conditions report
java -jar app.jar --logging.level.com.shopsphere=TRACE
```

| Mistake | Better |
| --- | --- |
| Logging expected business outcomes as ERROR ("product not found") | INFO/DEBUG or WARN; ERROR means something broke |
| Same error logged at every layer | Log once where handled |
| DEBUG enabled in production permanently | Change at runtime via `/actuator/loggers` when needed |

### Key takeaways

- Choose levels by audience and severity; ERROR is for real failures.
- Configure levels per package with `logging.level.*`.
- Change levels at runtime with Actuator instead of redeploying.

---

## 15.5 Configuring Logging

Spring Boot offers two levels of configuration:

| Approach | When |
| --- | --- |
| `logging.*` properties in `application.yml` | Most needs: levels, file output, patterns, structured logging |
| `logback-spring.xml` | Advanced: custom appenders, async, filters, per-profile appenders |

```xml
<!-- src/main/resources/logback-spring.xml -->
<configuration>
    <include resource="org/springframework/boot/logging/logback/defaults.xml"/>
    <include resource="org/springframework/boot/logging/logback/console-appender.xml"/>

    <springProperty scope="context" name="appName" source="spring.application.name"/>

    <appender name="ASYNC_CONSOLE" class="ch.qos.logback.classic.AsyncAppender">
        <appender-ref ref="CONSOLE"/>
        <queueSize>8192</queueSize>
        <neverBlock>true</neverBlock>            <!-- drop rather than block request threads -->
    </appender>

    <logger name="com.shopsphere" level="DEBUG"/>

    <root level="INFO">
        <appender-ref ref="ASYNC_CONSOLE"/>
    </root>
</configuration>
```

Use **`logback-spring.xml`** (not `logback.xml`): the `-spring` variant is loaded by Spring Boot after the environment is ready, enabling `<springProfile>` and `<springProperty>`.

### Key takeaways

- Properties cover most logging configuration.
- `logback-spring.xml` adds full Logback power with Spring extensions.
- Include Boot's defaults to keep standard patterns and colors.

---

## 15.6 Console and File Logging

```yaml
logging:
  file:
    name: logs/order-service.log          # or logging.file.path=logs (file name spring.log)
  logback:
    rollingpolicy:
      max-file-size: 50MB
      max-history: 14                     # days
      total-size-cap: 2GB
      clean-history-on-start: false
  threshold:
    console: INFO                         # console gets INFO+
    file: DEBUG                           # file gets DEBUG+
```

| Environment | Recommendation |
| --- | --- |
| Local development | Colored console |
| Containers / Kubernetes | **Console only** (stdout), structured JSON; the platform collects logs |
| VMs / bare metal | Rolling files + log shipper (Filebeat, Fluent Bit) |

Writing files inside containers is usually wrong: they're lost on restart and invisible to the log pipeline.

### Key takeaways

- Console logging is the default; `logging.file.name` adds rolling file output.
- Configure rotation size, history and total cap.
- In containers, log to stdout and let the platform collect logs.

---

## 15.7 Custom Log Formats

### Pattern customization

```yaml
logging:
  pattern:
    console: "%d{yyyy-MM-dd HH:mm:ss.SSS} %5p [%X{traceId:-},%X{spanId:-}] [%15.15t] %-40.40logger{39} : %m%n%wEx"
    file: "%d{ISO8601} %5p [%X{traceId:-}] %logger{36} - %m%n"
    dateformat: yyyy-MM-dd'T'HH:mm:ss.SSSXXX
    correlation: "[${spring.application.name:},%X{traceId:-},%X{spanId:-}] "
```

| Pattern token | Output |
| --- | --- |
| `%d{...}` | Timestamp |
| `%p` / `%5p` | Level (padded) |
| `%t` | Thread name |
| `%logger{36}` | Logger name abbreviated to ~36 chars |
| `%m` | Message |
| `%n` | Newline |
| `%X{key}` | MDC value |
| `%wEx` | Exception with Spring Boot's stack trace formatting |

### Structured logging (Boot 3.4+)

```yaml
logging:
  structured:
    format:
      console: ecs               # ecs (Elastic), logstash, gelf (Graylog)
      file: logstash
    ecs:
      service:
        name: order-service
        version: 1.4.0
        environment: prod
```

```json
{"@timestamp":"2026-12-15T10:42:01.123Z","log.level":"INFO","process.thread.name":"tomcat-handler-12","log.logger":"com.shopsphere.order.OrderService","message":"Order placed id=981 customer=c-17 total=54.20","traceId":"4bf92f3577b34da6","spanId":"00f067aa0ba902b7","orderId":"981","service.name":"order-service","ecs.version":"8.11"}
```

### MDC (Mapped Diagnostic Context)

```java
@Component
public class CustomerMdcFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {
        try {
            MDC.put("customerId", Optional.ofNullable(req.getHeader("X-Customer-Id")).orElse("anonymous"));
            chain.doFilter(req, res);
        } finally {
            MDC.clear();                    // threads are reused: always clean up
        }
    }
}
```

With Micrometer Tracing, `traceId` and `spanId` are put into the MDC automatically, correlating logs with traces.

### Key takeaways

- Customize text patterns with `logging.pattern.*`.
- Use structured JSON logging (ECS, Logstash, GELF) in production.
- Add context through MDC; trace IDs are added automatically with tracing.

---

## 15.8 Logging Exceptions

```java
try {
    payments.charge(order);
} catch (PaymentDeclinedException e) {
    log.info("Payment declined for order={} reason={}", order.getId(), e.reason());     // expected outcome: no stack trace
    throw e;
} catch (PaymentProviderException e) {
    log.error("Payment provider failure for order={}", order.getId(), e);              // exception as LAST argument
    throw new PaymentUnavailableException(order.getId(), e);                           // wrap with cause
}
```

| Do | Don't |
| --- | --- |
| Pass the exception as the last argument: `log.error("msg {}", id, e)` | `log.error("Error: " + e.getMessage())` (loses stack trace) |
| Log once, where the exception is handled | Log and rethrow at every layer (duplicate stack traces) |
| Include context (IDs, state) | Log just "Error occurred" |
| Preserve causes when wrapping | `throw new MyException("failed")` without `e` |
| Use ERROR for unexpected failures, lower for expected ones | Stack traces for validation errors |
| Let `@RestControllerAdvice` log unhandled exceptions centrally | `e.printStackTrace()` |

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    @ExceptionHandler(Exception.class)
    ProblemDetail unexpected(Exception e, HttpServletRequest req) {
        log.error("Unhandled exception on {} {}", req.getMethod(), req.getRequestURI(), e);
        return ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR, "Unexpected error");   // no internals to client
    }
}
```

### Key takeaways

- Pass exceptions as the last argument to keep stack traces.
- Log once at the handling point, with context.
- Return generic messages to clients; keep details in logs.

---

## 15.9 Logging Configuration in application.yml

A complete example:

```yaml
spring:
  application:
    name: order-service

logging:
  level:
    root: INFO
    com.shopsphere: INFO
    org.springframework.security: WARN
    org.hibernate.SQL: WARN
  group:                                       # name groups of loggers
    persistence: org.hibernate, org.springframework.jdbc, com.zaxxer.hikari
  pattern:
    correlation: "[%X{traceId:-},%X{spanId:-}] "
  structured:
    format:
      console: ecs
  include-application-name: true
  charset:
    console: UTF-8
```

```bash
# Use a group
java -jar app.jar --logging.level.persistence=DEBUG
```

| Built-in group | Loggers |
| --- | --- |
| `web` | `org.springframework.core.codec`, `org.springframework.http`, `org.springframework.web`, Boot actuate/web loggers |
| `sql` | `org.springframework.jdbc.core`, `org.hibernate.SQL`, `org.jooq.tools.LoggerListener` |

### Key takeaways

- Levels, groups, patterns and structured format can all be set in `application.yml`.
- Logger groups change several related loggers at once.
- Built-in `web` and `sql` groups help debug common areas.

---

## 15.10 Environment-Specific Logging

### With profile-specific properties

```yaml
# application-dev.yml
logging:
  level:
    com.shopsphere: DEBUG
    sql: DEBUG
  structured:
    format:
      console: ""                    # human-readable in dev
---
# application-prod.yml
logging:
  level:
    com.shopsphere: INFO
  structured:
    format:
      console: ecs
```

### With `<springProfile>` in logback-spring.xml

```xml
<configuration>
    <include resource="org/springframework/boot/logging/logback/defaults.xml"/>

    <springProfile name="dev | local">
        <include resource="org/springframework/boot/logging/logback/console-appender.xml"/>
        <root level="INFO"><appender-ref ref="CONSOLE"/></root>
        <logger name="com.shopsphere" level="DEBUG"/>
    </springProfile>

    <springProfile name="prod">
        <include resource="org/springframework/boot/logging/logback/structured-console-appender.xml"/>
        <root level="INFO"><appender-ref ref="CONSOLE"/></root>
    </springProfile>
</configuration>
```

| Environment | Format | Levels | Destination |
| --- | --- | --- | --- |
| dev | Colored text | DEBUG for app, SQL on demand | Console |
| test/CI | Text | WARN + app INFO | Console (captured by CI) |
| prod | JSON (ECS/Logstash) | INFO, WARN for noisy libraries | stdout → log platform |

Also in production: never log secrets, tokens, full card numbers or unnecessary personal data; mask fields; respect retention rules (GDPR).

### Key takeaways

- Use profile files or `<springProfile>` blocks for per-environment logging.
- Human-readable in dev, structured JSON in production.
- Keep sensitive data out of logs in every environment.

---

## Part 15 exercises

1. Replace string concatenation in a service's logs with placeholders and the fluent key-value API.
2. Enable ECS structured logging and add `customerId` via MDC; verify the JSON output.
3. Write `logback-spring.xml` with different appenders for `dev` and `prod`.
4. Find and fix a "log and rethrow" chain that prints the same stack trace three times.

---

# Part 16: DevTools and Productivity

**Learning objectives:** speed up development with DevTools; reduce boilerplate with Lombok and MapStruct; understand Maven fundamentals, `pom.xml`, dependency management, lifecycle and plugins; build and run executable JARs with the Spring Boot Maven Plugin.

## 16.1 Spring Boot DevTools

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-devtools</artifactId>
  <scope>runtime</scope>
  <optional>true</optional>                 <!-- not propagated to other modules -->
</dependency>
```

| Feature | Effect |
| --- | --- |
| Automatic restart | Restarts the app when classpath files change |
| LiveReload | Refreshes the browser when resources change |
| Development property defaults | Disables template caching, enables web debug logging hints, `spring.h2.console.enabled`... |
| Global settings | `~/.config/spring-boot/spring-boot-devtools.properties` |
| Remote support | Restart remote apps (rarely used; never in production) |

DevTools **disables itself** when running from a packaged JAR (`java -jar`) and is excluded from the repackaged JAR by default, so it doesn't reach production.

### Key takeaways

- DevTools adds restarts, LiveReload and dev-friendly defaults.
- Declare it `runtime` + `optional`.
- It's automatically inactive in packaged production JARs.

---

## 16.2 Automatic Restart

DevTools uses **two class loaders**:

```mermaid
flowchart TB
    subgraph base["Base classloader (not reloaded)"]
        LIBS["Third-party JARs<br/>Spring, Hibernate, Tomcat"]
    end
    subgraph restart["Restart classloader (thrown away on change)"]
        APPC["Your classes + resources<br/>target/classes"]
    end
    CHANGE["File change in target/classes"] --> RESTART["Discard restart classloader,<br/>create new one, restart context"]
```

Because libraries stay loaded, restarts take a fraction of a cold start.

| Trigger | IDE |
| --- | --- |
| Classpath changes on rebuild | IntelliJ: Build Project (Ctrl+F9) or enable "Build project automatically" + "Allow auto-make while running" |
| Save | Eclipse/VS Code compile on save |

```yaml
spring:
  devtools:
    restart:
      exclude: static/**,public/**,templates/**      # changes here don't restart (LiveReload instead)
      additional-paths: ../shared-module/target/classes
      poll-interval: 1s
      quiet-period: 400ms
      log-condition-evaluation-delta: true          # show auto-config changes after restart
```

Static resources and templates don't trigger restarts by default; they're reloaded directly.

### Key takeaways

- Restart reloads only your classes via a separate classloader, so it's fast.
- It's triggered by classpath changes after compilation.
- Static resources and templates reload without restart.

---

## 16.3 Live Reload

DevTools includes an embedded **LiveReload** server (port 35729) that tells the browser to refresh when resources change.

| Setup | Detail |
| --- | --- |
| Browser | LiveReload browser extension, or a script in dev templates |
| Enable/disable | `spring.devtools.livereload.enabled` (true by default) |
| Port | `spring.devtools.livereload.port` |
| Best for | Server-rendered pages (Thymeleaf), static files |

For SPA frontends (React, Angular), the frontend dev server's hot module replacement is usually used instead.

### Key takeaways

- LiveReload refreshes the browser after resource changes.
- It needs a browser extension or script.
- SPAs typically rely on their own dev server.

---

## 16.4 Lombok

**Lombok** generates boilerplate at compile time via annotation processing.

```xml
<dependency>
  <groupId>org.projectlombok</groupId>
  <artifactId>lombok</artifactId>
  <optional>true</optional>
</dependency>
<!-- also configure it as an annotationProcessorPath in maven-compiler-plugin (Initializr does this) -->
```

| Annotation | Generates |
| --- | --- |
| `@Getter`, `@Setter` | Accessors |
| `@RequiredArgsConstructor` | Constructor for `final` fields (perfect for constructor injection) |
| `@AllArgsConstructor`, `@NoArgsConstructor` | Constructors |
| `@Builder` | Builder pattern |
| `@Slf4j` | `private static final Logger log` |
| `@ToString`, `@EqualsAndHashCode` | `toString`, `equals`, `hashCode` |
| `@Data` | Getters, setters, toString, equals/hashCode, required-args constructor |
| `@Value` | Immutable class (largely superseded by records) |
| `@With` | Copy-with methods |

```java
@Slf4j
@Service
@RequiredArgsConstructor
public class ShippingService {
    private final CarrierClient carriers;                 // constructor generated
    private final ShippingProperties props;

    public Shipment ship(Order order) {
        log.info("Shipping order {}", order.getId());
        return carriers.book(order, props.defaultCarrier());
    }
}

@Builder
public record ShipmentRequest(String orderId, String carrier, Address to, int parcels) { }   // builder for records

ShipmentRequest req = ShipmentRequest.builder().orderId("981").carrier("DHL").parcels(2).build();
```

| Caution | Why |
| --- | --- |
| Don't use `@Data`/`@EqualsAndHashCode`/`@ToString` on JPA entities | Lazy loading, recursion, mutable hash codes |
| Prefer Java records for DTOs | Built into the language |
| Lombok must match your JDK version | Upgrade Lombok with each JDK |
| `@Value` (Lombok) vs `@Value` (Spring) | Name clash; watch imports |

### Key takeaways

- Lombok removes boilerplate such as constructors, loggers and builders.
- `@RequiredArgsConstructor` + `final` fields is a concise constructor-injection pattern.
- Avoid `@Data` on entities and prefer records for DTOs.

---

## 16.5 MapStruct

**MapStruct** generates type-safe mapping code (entity ↔ DTO) at compile time; no reflection at runtime.

```xml
<dependency>
  <groupId>org.mapstruct</groupId>
  <artifactId>mapstruct</artifactId>
  <version>1.6.3</version>
</dependency>
<!-- maven-compiler-plugin annotationProcessorPaths: mapstruct-processor
     (+ lombok and lombok-mapstruct-binding if you also use Lombok) -->
```

```java
@Mapper(componentModel = MappingConstants.ComponentModel.SPRING,      // generates a Spring bean
        unmappedTargetPolicy = ReportingPolicy.ERROR)                 // compile error for forgotten fields
public interface OrderMapper {

    @Mapping(target = "status", expression = "java(order.getStatus().name())")
    @Mapping(target = "total", expression = "java(order.total())")
    OrderResponse toResponse(Order order);

    OrderResponse.LineResponse toLine(OrderItem item);                // used automatically for the list

    @Mapping(target = "lines", source = "items")
    PlaceOrderCommand toCommand(CreateOrderRequest request);
}

// Generated (simplified) — readable, debuggable plain Java
@Component
public class OrderMapperImpl implements OrderMapper {
    public OrderResponse toResponse(Order order) {
        if (order == null) return null;
        List<OrderResponse.LineResponse> items = order.getItems().stream().map(this::toLine).toList();
        return new OrderResponse(order.getId(), order.getStatus().name(), order.total(), order.getCreatedAt(), items);
    }
    /* ... */
}
```

| | Hand-written | MapStruct | Reflection mappers (ModelMapper) |
| --- | --- | --- | --- |
| Performance | Fast | Fast (plain code) | Slower |
| Type safety | Yes | Yes, compile-time checks | Runtime errors |
| Boilerplate | High | Low | Low |
| Debuggability | High | High (generated source) | Low |

### Key takeaways

- MapStruct generates fast, type-safe mapping code at compile time.
- Use `componentModel = SPRING` to inject mappers.
- `unmappedTargetPolicy = ERROR` catches forgotten fields at build time.

---

## 16.6 Maven Fundamentals

**Maven** is a build tool and dependency manager based on **convention over configuration** and a declarative `pom.xml`.

| Concept | Meaning |
| --- | --- |
| Project coordinates (GAV) | `groupId:artifactId:version`, e.g. `com.shopsphere:order-service:1.4.0` |
| Repository | Local (`~/.m2/repository`), remote (Maven Central, company Nexus/Artifactory) |
| Dependency | Another artifact your project uses |
| Plugin | Code that performs build work (compile, test, package) |
| Lifecycle, phases, goals | Ordered build steps (section 16.9) |
| Standard layout | `src/main/java`, `src/main/resources`, `src/test/java` |
| Wrapper | `mvnw` pins the Maven version for everyone |

```bash
./mvnw clean verify            # compile, test, package, run integration tests
./mvnw spring-boot:run          # run the app
./mvnw dependency:tree          # show dependencies
./mvnw versions:display-dependency-updates
```

Gradle is the main alternative (Kotlin DSL, incremental builds); Spring Boot supports both equally.

### Key takeaways

- Maven builds projects from a declarative POM using standard conventions.
- Artifacts are identified by group, artifact and version.
- Use the Maven wrapper for reproducible builds.

---

## 16.7 pom.xml Structure

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>                                                     <!-- inherit Boot's defaults and versions -->
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>4.2.0</version>
        <relativePath/>
    </parent>

    <groupId>com.shopsphere</groupId>                            <!-- coordinates -->
    <artifactId>order-service</artifactId>
    <version>1.4.0-SNAPSHOT</version>
    <name>order-service</name>

    <properties>
        <java.version>21</java.version>
        <mapstruct.version>1.6.3</mapstruct.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-webmvc</artifactId>   <!-- no version: managed by parent -->
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>org.mapstruct</groupId>
            <artifactId>mapstruct</artifactId>
            <version>${mapstruct.version}</version>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-webmvc-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-testcontainers</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.testcontainers</groupId>
            <artifactId>testcontainers-postgresql</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <configuration>
                    <annotationProcessorPaths>
                        <path><groupId>org.projectlombok</groupId><artifactId>lombok</artifactId></path>
                        <path><groupId>org.mapstruct</groupId><artifactId>mapstruct-processor</artifactId><version>${mapstruct.version}</version></path>
                        <path><groupId>org.projectlombok</groupId><artifactId>lombok-mapstruct-binding</artifactId><version>0.2.0</version></path>
                    </annotationProcessorPaths>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

| Section | Purpose |
| --- | --- |
| `parent` | Inherit dependency versions, plugin configuration, resource filtering |
| Coordinates | Identify the artifact |
| `properties` | Versions and settings (`java.version`) |
| `dependencies` | Libraries with scopes |
| `build/plugins` | Build customization |
| (optional) `dependencyManagement`, `profiles`, `modules`, `repositories` | Advanced setups |

### Key takeaways

- The POM declares coordinates, parent, properties, dependencies and plugins.
- Inheriting `spring-boot-starter-parent` manages versions and plugin defaults.
- Annotation processors (Lombok, MapStruct) are configured in the compiler plugin.

---

## 16.8 Dependency Management

### Scopes

| Scope | Compile | Test | Runtime | Packaged | Example |
| --- | --- | --- | --- | --- | --- |
| `compile` (default) | ✓ | ✓ | ✓ | ✓ | Spring starters |
| `provided` | ✓ | ✓ | ✗ | ✗ | Servlet API for WAR deployment |
| `runtime` | ✗ | ✓ | ✓ | ✓ | JDBC driver, DevTools |
| `test` | ✗ | ✓ | ✗ | ✗ | JUnit, Testcontainers |
| `optional` flag | — | — | — | Not propagated to dependents | Lombok |

### Version management with BOMs

Without the Boot parent (e.g. a company parent POM), import Boot's BOM:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>4.2.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>${spring-cloud.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

### Transitive dependencies and conflicts

```mermaid
flowchart TB
    APP[order-service] --> A["starter-webmvc"]
    APP --> B["some-sdk 2.1"]
    A --> J1["jackson-databind 3.0"]
    B --> J2["jackson-databind 2.17"]
    note["Maven: nearest definition wins,<br/>Boot dependencyManagement pins versions"]
```

```bash
./mvnw dependency:tree -Dverbose -Dincludes=com.fasterxml.jackson.core
```

```xml
<!-- Exclude an unwanted transitive dependency -->
<dependency>
    <groupId>com.example</groupId>
    <artifactId>some-sdk</artifactId>
    <version>2.1.0</version>
    <exclusions>
        <exclusion>
            <groupId>commons-logging</groupId>
            <artifactId>commons-logging</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

```xml
<!-- Override a managed version (e.g. urgent security patch) -->
<properties>
    <tomcat.version>11.0.15</tomcat.version>
</properties>
```

| Practice | Why |
| --- | --- |
| Don't specify versions Boot manages | Avoid incompatible combinations |
| Import BOMs for other ecosystems | Spring Cloud, Testcontainers, AWS SDK |
| Use `dependency:tree` to diagnose conflicts | Find who brings what |
| Scan dependencies for vulnerabilities | OWASP Dependency-Check, Dependabot, Renovate, Snyk |
| Enforce rules | `maven-enforcer-plugin` (dependency convergence, banned deps) |

### Key takeaways

- Scopes control where dependencies are available and packaged.
- BOMs (Boot parent or imported `spring-boot-dependencies`) manage versions.
- Diagnose conflicts with `dependency:tree`; exclude or override deliberately.

---

## 16.9 Maven Build Lifecycle

The **default lifecycle** runs phases in order; invoking a phase runs all earlier ones.

```mermaid
flowchart LR
    V[validate] --> C[compile] --> TC[test-compile] --> T[test] --> P[package] --> IT[integration-test] --> VE[verify] --> I[install] --> D[deploy]
```

| Phase | Does | Plugin goal bound (jar packaging) |
| --- | --- | --- |
| `validate` | Check project is correct | |
| `compile` | Compile main sources | `compiler:compile` |
| `test-compile` | Compile tests | `compiler:testCompile` |
| `test` | Run unit tests (`*Test`) | `surefire:test` |
| `package` | Build the JAR | `jar:jar`, `spring-boot:repackage` |
| `integration-test` | Run integration tests (`*IT`) | `failsafe:integration-test` |
| `verify` | Check results (integration tests, quality gates) | `failsafe:verify` |
| `install` | Copy to local `~/.m2` | `install:install` |
| `deploy` | Upload to a remote repository | `deploy:deploy` |

Other lifecycles: **clean** (`clean`) and **site** (documentation).

```bash
./mvnw clean package -DskipTests          # quick build (skip tests; avoid in CI)
./mvnw clean verify                       # full CI build
./mvnw -pl order-service -am verify       # one module and its dependencies in a multi-module build
./mvnw test -Dtest=OrderServiceTest       # single test class
```

### Key takeaways

- Maven's default lifecycle runs ordered phases from validate to deploy.
- Running a phase runs all phases before it.
- `clean verify` is the typical CI command.

---

## 16.10 Maven Plugins

| Plugin | Purpose |
| --- | --- |
| `maven-compiler-plugin` | Compile Java, configure annotation processors, `-parameters` (Boot parent enables it) |
| `maven-surefire-plugin` | Unit tests |
| `maven-failsafe-plugin` | Integration tests |
| `maven-resources-plugin` | Copy/filter resources |
| `maven-jar-plugin` | Plain JAR |
| `spring-boot-maven-plugin` | Executable JAR, run, build image, build-info, AOT |
| `jacoco-maven-plugin` | Code coverage |
| `maven-enforcer-plugin` | Enforce rules (Java version, dependency convergence) |
| `spotless-maven-plugin` | Code formatting |
| `git-commit-id-maven-plugin` | Git info for Actuator |
| `native-maven-plugin` (GraalVM) | Native images |
| `jib-maven-plugin` | Container images without Docker |

```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.13</version>
    <executions>
        <execution><goals><goal>prepare-agent</goal></goals></execution>
        <execution>
            <id>report</id>
            <phase>verify</phase>
            <goals><goal>report</goal></goals>
        </execution>
    </executions>
</plugin>
```

Goals can be run directly (`./mvnw jacoco:report`) or bound to phases via `<executions>`.

### Key takeaways

- Plugins do all the actual work in a Maven build.
- Bind goals to lifecycle phases with executions.
- Standard set: compiler, surefire, failsafe, Spring Boot, coverage, enforcement.

---

## 16.11 Spring Boot Maven Plugin

| Goal | Purpose |
| --- | --- |
| `spring-boot:run` | Run the app from sources (with DevTools) |
| `spring-boot:repackage` | Turn the JAR into an executable fat JAR (bound to `package` by the parent) |
| `spring-boot:build-image` | Build an OCI image with Cloud Native Buildpacks |
| `spring-boot:build-info` | Generate `build-info.properties` for Actuator |
| `spring-boot:start` / `stop` | Start/stop the app around integration tests |
| `spring-boot:process-aot` | AOT processing (native images, faster startup) |
| `spring-boot:test-run` | Run with test classpath (e.g. Testcontainers dev services) |

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <configuration>
        <excludes>
            <exclude><groupId>org.projectlombok</groupId><artifactId>lombok</artifactId></exclude>
        </excludes>
        <image>
            <name>registry.shopsphere.example/order-service:${project.version}</name>
            <env>
                <BP_JVM_VERSION>21</BP_JVM_VERSION>
            </env>
        </image>
        <jvmArguments>-Xmx512m</jvmArguments>                  <!-- for spring-boot:run -->
    </configuration>
    <executions>
        <execution><goals><goal>build-info</goal></goals></execution>
    </executions>
</plugin>
```

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev -Dspring-boot.run.arguments=--server.port=8085
./mvnw spring-boot:build-image                              # no Dockerfile needed
docker run -p 8080:8080 registry.shopsphere.example/order-service:1.4.0-SNAPSHOT
./mvnw spring-boot:test-run                                  # app + Testcontainers services for local dev
```

### Key takeaways

- The plugin runs, repackages, containerizes and AOT-processes Boot apps.
- `repackage` (bound to `package`) creates the executable JAR.
- `build-image` creates production-ready container images without a Dockerfile.

---

## 16.12 Running and Packaging Spring Boot Applications

| Way to run | Command | Use |
| --- | --- | --- |
| IDE | Run the `main` method | Daily development |
| Maven | `./mvnw spring-boot:run` | Development, with DevTools |
| Executable JAR | `java -jar target/order-service.jar` | Servers, containers |
| Container image | `docker run ...` | Kubernetes, cloud |
| Native image | `./target/order-service` | Fast startup, low memory (serverless, CLI) |
| WAR | Deploy to external Tomcat | Legacy environments |

### Packaging options

```bash
./mvnw clean package                                      # target/order-service-1.4.0.jar
./mvnw -Pnative native:compile                           # GraalVM native executable
./mvnw spring-boot:build-image                            # OCI image via Buildpacks
```

### Dockerfile with layered JAR (alternative to Buildpacks)

```dockerfile
FROM eclipse-temurin:21-jre AS builder
WORKDIR /app
COPY target/order-service.jar app.jar
RUN java -Djarmode=tools -jar app.jar extract --layers --launcher --destination extracted

FROM eclipse-temurin:21-jre
WORKDIR /app
RUN useradd --system app
USER app
COPY --from=builder /app/extracted/dependencies/ ./
COPY --from=builder /app/extracted/spring-boot-loader/ ./
COPY --from=builder /app/extracted/snapshot-dependencies/ ./
COPY --from=builder /app/extracted/application/ ./
ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]
```

Layers order content from least to most frequently changing, so a code change only rebuilds the small application layer. The Docker/Kubernetes guide covers images and deployment in depth.

### JVM options in production

```bash
java -XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError \
     -jar order-service.jar --spring.profiles.active=prod
```

### Key takeaways

- Run from the IDE or Maven in development; JAR, image or native executable in production.
- Layered JARs make container image updates small and fast.
- Set memory as a percentage of the container limit.

---

## 16.13 Executable JAR Files

A Spring Boot executable JAR ("fat JAR") contains your classes, **all dependency JARs nested inside**, and a launcher.

```
order-service-1.4.0.jar
├── META-INF/
│   ├── MANIFEST.MF
│   │     Main-Class: org.springframework.boot.loader.launch.JarLauncher
│   │     Start-Class: com.shopsphere.order.OrderApplication
│   │     Spring-Boot-Classes: BOOT-INF/classes/
│   │     Spring-Boot-Lib: BOOT-INF/lib/
│   └── maven/...
├── BOOT-INF/
│   ├── classes/                       # your compiled code + application.yml
│   │   └── com/shopsphere/order/...
│   ├── lib/                           # dependency JARs (nested, not unpacked)
│   │   ├── spring-webmvc-7.1.0.jar
│   │   ├── tomcat-embed-core-11.0.x.jar
│   │   └── ...
│   ├── classpath.idx                  # classpath order
│   └── layers.idx                     # layer definitions for Docker
└── org/springframework/boot/loader/   # launcher classes
```

```mermaid
sequenceDiagram
    participant JVM
    participant L as JarLauncher (Main-Class)
    participant CL as LaunchedClassLoader
    participant APP as OrderApplication (Start-Class)
    JVM->>L: java -jar app.jar
    L->>CL: create class loader over BOOT-INF/classes + BOOT-INF/lib/*.jar
    L->>APP: invoke main(args) via reflection
    APP->>APP: SpringApplication.run(...)
```

| Fact | Detail |
| --- | --- |
| Nested JARs | Plain Java can't load JARs inside JARs; Boot's loader can |
| Self-contained | One file to copy and run |
| Extract for speed | `java -Djarmode=tools -jar app.jar extract` gives an unpacked layout that starts faster and works with CDS/AOT cache |
| Inspect | `jar tf app.jar`, `java -Djarmode=tools -jar app.jar list-layers` |
| Boot 4.2 | Includes launcher improvements for faster executable JAR startup |

### Faster startup with the extracted layout and AOT cache (Java 25)

```bash
java -Djarmode=tools -jar order-service.jar extract --destination app
java -XX:AOTCacheOutput=app.aot -Dspring.context.exit=onRefresh -jar app/order-service.jar   # training run
java -XX:AOTCache=app.aot -jar app/order-service.jar                                         # faster startups
```

### Key takeaways

- An executable JAR bundles your classes, nested dependency JARs and Boot's launcher.
- `JarLauncher` builds the classpath and calls your `Start-Class`.
- Extracting the JAR and using CDS/AOT caches speeds up startup.

---

## Part 16 exercises

1. Add DevTools, change a controller and measure restart time versus a cold start.
2. Refactor a service to Lombok `@RequiredArgsConstructor` + `@Slf4j`; refactor a mapper to MapStruct with `unmappedTargetPolicy = ERROR`.
3. Run `dependency:tree` and explain where three transitive dependencies come from; exclude one.
4. Build an executable JAR, inspect it with `jar tf`, then build an image with `spring-boot:build-image` and run it.
5. Bind JaCoCo to `verify` and fail the build below 70% line coverage.

---

# Appendix A: Property Cheat Sheet

| Area | Property | Example |
| --- | --- | --- |
| App | `spring.application.name` | `order-service` |
| Profiles | `spring.profiles.active`, `spring.profiles.group.*`, `spring.profiles.default` | `prod` |
| Config import | `spring.config.import` | `optional:configtree:/etc/secrets/` |
| Server | `server.port`, `server.servlet.context-path`, `server.shutdown` | `8080`, `/`, `graceful` |
| TLS | `server.ssl.bundle`, `spring.ssl.bundle.pem.*` | `web-server` |
| HTTP/2 | `server.http2.enabled` | `true` |
| Threads | `spring.threads.virtual.enabled` | `true` |
| Tomcat | `server.tomcat.threads.max`, `server.tomcat.max-connections` | `200`, `8192` |
| Lifecycle | `spring.lifecycle.timeout-per-shutdown-phase` | `30s` |
| Main | `spring.main.lazy-initialization`, `spring.main.web-application-type`, `spring.main.allow-circular-references` | `false`, `servlet`, `false` |
| Auto-config | `spring.autoconfigure.exclude`, `debug` | class names, `true` |
| DataSource | `spring.datasource.url/username/password` | `${DB_URL}` |
| Logging | `logging.level.*`, `logging.structured.format.console`, `logging.file.name` | `ecs` |
| Actuator | `management.endpoints.web.exposure.include`, `management.server.port`, `management.endpoint.health.show-details` | `health,info,prometheus`, `9090`, `when-authorized` |
| DevTools | `spring.devtools.restart.enabled`, `spring.devtools.livereload.enabled` | `true` |

---

# Appendix B: Common Mistakes and Fixes

| Mistake | Symptom | Fix |
| --- | --- | --- |
| Main class not in root package | Beans "not found" | Move it to the root package |
| Field injection everywhere | Hard to test, NPEs | Constructor injection |
| Creating beans with `new` | `@Transactional`/`@Autowired` ignored | Inject beans from the container |
| Self-invocation of `@Transactional`/aspect methods | No transaction | Call through another bean |
| `@Transactional` on private methods | Ignored | Public methods on beans |
| Prototype injected into singleton | Same instance reused | `ObjectProvider` / `@Lookup` |
| Mutable state in singletons | Race conditions | Stateless services or thread-safe state |
| Circular dependencies | Startup failure | Extract service or use events |
| `javax.annotation.PostConstruct` in Boot 4 | Method never called | `jakarta.annotation.PostConstruct` |
| Old starter names (`starter-web`, `starter-aop`) in Boot 4 | Deprecation or missing auto-config | `starter-webmvc`, `starter-aspectj`; add `starter-restclient` |
| Undertow in Boot 4 | Build fails | Tomcat or Jetty |
| Scattered `@Value` | Inconsistent config | `@ConfigurationProperties` records with validation |
| Secrets in `application.yml` | Leaked credentials | Env vars, secret stores, `configtree:` |
| YAML `NO`/`1.10` values | Wrong types | Quote values |
| External deps in liveness probe | Restart storms | Keep liveness minimal; deps in readiness |
| Exposing all Actuator endpoints publicly | Data leak | Minimal exposure, separate port, security |
| String concatenation in logs | Wasted CPU | `{}` placeholders |
| Logging and rethrowing at every layer | Duplicate stack traces | Log once where handled |
| Exposing JPA entities in APIs | Leaks, lazy-loading errors | DTOs + MapStruct |
| `@Data` on JPA entities | Recursion, hash bugs | Explicit methods or no Lombok on entities |
| Global lazy init in production | Late failures, slow first requests | Eager by default; selective `@Lazy` |
| No graceful shutdown coordination with Kubernetes | Dropped requests on deploy | `preStop` + grace period > shutdown timeout |

---

# Appendix C: Learning Path

```mermaid
flowchart LR
    A["Parts 1–5<br/>Spring core: IoC, DI, beans, annotations"] --> B["Parts 6–10<br/>Boot: auto-config, configuration,<br/>profiles, lifecycle"]
    B --> C["Parts 11–12<br/>Servers + layered architecture"]
    C --> D["Parts 13–16<br/>AOP, Actuator, logging, tooling"]
    D --> E["Next guides:<br/>Spring Security, microservices,<br/>messaging, observability, Kubernetes"]
```

**Capstone exercise:** build the ShopSphere `order-service` from scratch:

1. Initializr project (Boot 4.2, Java 21/25) with webmvc, data-jpa, validation, actuator, PostgreSQL, Flyway, DevTools, Lombok, MapStruct, Testcontainers.
2. Package-by-feature structure with controller, service, repository, entity, DTOs and mappers.
3. `@ConfigurationProperties` with validation; `dev`, `test` and `prod` profiles; secrets from env vars.
4. Fake and real payment gateways selected by profile.
5. An `@Audited` aspect and domain events with `@TransactionalEventListener`.
6. Actuator with custom health indicator, info contributor, Prometheus metrics, secured endpoints on port 9090.
7. Structured logging in prod, readable logs in dev, MDC with customer ID.
8. Graceful shutdown, layered JAR, container image via `spring-boot:build-image`.
9. Tests: unit tests, `@WebMvcTest`, `@DataJpaTest`, and a `@SpringBootTest` with Testcontainers.

---

## Sources

- Spring Framework reference documentation: docs.spring.io/spring-framework/reference
- Spring Boot reference documentation: docs.spring.io/spring-boot
- Spring Boot 4.0 Migration Guide and release notes: github.com/spring-projects/spring-boot/wiki
- Spring Boot 4.2 release announcement: spring.io/blog
- Spring Boot CLI documentation: docs.spring.io/spring-boot/cli
- Micrometer documentation: docs.micrometer.io
- SLF4J and Logback manuals: slf4j.org, logback.qos.ch
- Apache Maven documentation: maven.apache.org
- MapStruct reference guide: mapstruct.org; Project Lombok: projectlombok.org

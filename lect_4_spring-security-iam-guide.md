# Spring Security, Authentication and Authorization

### Building an enterprise-grade Identity and Access Management (IAM) service for ShopSphere

> **Who this guide is for:** Java developers who know Spring Boot and want to master application security, from the filter chain to Keycloak-based single sign-on across microservices.
>
> **How to use it:** Read the parts in order the first time. Each section has learning objectives, theory, diagrams, code, common mistakes and key takeaways. Exercises close each part.

---

## What you will build

ShopSphere (the Amazon-style platform used in the earlier guides) gets a complete identity layer:

```mermaid
flowchart TB
    subgraph clients["Clients"]
        SPA[Web SPA]
        MOB[Mobile app]
        ADM[Admin console]
        PART[Partner system<br/>machine-to-machine]
    end
    subgraph idp["Identity"]
        IAM["identity-service<br/>(Spring Security, JWT, MFA,<br/>account management)"]
        KC["Keycloak<br/>(OIDC provider, SSO, social login,<br/>federation, MFA policies)"]
        SOC[Google · GitHub · Facebook · Apple]
    end
    subgraph platform["ShopSphere platform"]
        GW["API Gateway<br/>(JWT validation, token relay)"]
        OS[Order Service]
        PS[Product Service]
        US[User Service]
        PAY[Payment Service]
    end
    SPA & MOB & ADM -->|login| KC
    SPA & MOB -.->|"Track A: first-party login"| IAM
    KC -->|brokered login| SOC
    PART -->|client credentials| KC
    SPA & MOB & ADM & PART -->|Bearer access token| GW
    GW --> OS & PS & US & PAY
    OS -->|"client credentials / token relay"| PAY
```

The guide follows two tracks that teach complementary skills:

| Track | What | Why |
| --- | --- | --- |
| **A: Build it** | A Spring Boot `identity-service` that registers users, hashes passwords, issues and rotates JWTs, enforces RBAC and permissions, and implements MFA | You understand every moving part of authentication |
| **B: Integrate it** | Keycloak as ShopSphere's OAuth 2.0 / OpenID Connect provider, with SSO, social login, federation and MFA policies; services as resource servers | This is what most production systems should run |

Track A's patterns (password storage, account lockout, token revocation, authorization rules, audit logging) remain essential with Track B: the resource servers, account features and authorization logic are yours either way.

---

## Versions used

| Component | Version | Notes |
| --- | --- | --- |
| Java | 21 | Spring Boot 4 requires Java 17 or later |
| Spring Boot | 4.2 | Released November 2026; examples also work on 4.0 and 4.1 |
| Spring Security | 7.2 | Ships with Boot 4.2 |
| Spring Authorization Server | Part of Spring Security 7 | Same version as Spring Security |
| Keycloak | 26.8 | Container image `quay.io/keycloak/keycloak` |
| Spring Cloud Gateway | Release train matching Boot 4.x | See the API gateway guide |
| Testcontainers | Current | Keycloak module: `com.github.dasniko:testcontainers-keycloak` |

### What changed in Spring Security 7 and Spring Boot 4

| Topic | Spring Boot 3 / Spring Security 6 | Spring Boot 4 / Spring Security 7 |
| --- | --- | --- |
| OAuth2 starters | `spring-boot-starter-oauth2-client`, `-oauth2-resource-server`, `-oauth2-authorization-server` | `spring-boot-starter-security-oauth2-client`, `-security-oauth2-resource-server`, `-security-oauth2-authorization-server` (old names deprecated) |
| Authorization Server | Separate project (1.x) | Merged into Spring Security 7, same group and artifact ID |
| Multi-factor authentication | Build it yourself | Built in: `FactorGrantedAuthority`, `@EnableMultiFactorAuthentication` |
| Configuration DSL | Lambda DSL recommended; `and()` deprecated | Lambda DSL only; `and()` removed |
| Request authorization | `authorizeHttpRequests` (`authorizeRequests` deprecated) | `authorizeHttpRequests` only |
| Legacy access API | `AccessDecisionManager`, voters in core | Moved to the separate `spring-security-access` module |
| OAuth2 password grant | Deprecated | Removed from the client |
| Test slices | `org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest` | Moved to technology modules, e.g. `spring-boot-webmvc-test` with a `spring-boot-starter-security-test` companion |

---

## Roadmap

| Part | Topic | Track |
| --- | --- | --- |
| 1 | Spring Security fundamentals | Both |
| 2 | User authentication and account management | A |
| 3 | JWT authentication | A |
| 4 | Role-based and permission-based authorization | Both |
| 5 | OAuth 2.0 and OpenID Connect | B |
| 6 | Keycloak and IAM | B |
| 7 | Social login and third-party authentication | Both |
| 8 | Two-factor and multi-factor authentication | Both |
| 9 | Advanced application security | Both |
| 10 | Authentication in microservices | B |
| 11 | Testing and production security | Both |

---

# Part 1: Spring Security Fundamentals

## 1.1 Introduction to Spring Security Architecture

**Learning objectives**

- Describe what Spring Security does and where it sits in a request.
- Name its core building blocks.
- Know what Spring Boot configures by default.

### What Spring Security is

Spring Security is the standard security framework for Spring applications. It provides:

- **Authentication**: verifying who the caller is (form login, HTTP Basic, JWT bearer tokens, OAuth 2.0 / OIDC login, SAML, X.509, passkeys, one-time tokens).
- **Authorization**: deciding what the caller may do (URL rules, method security, domain object rules).
- **Protection against exploits**: CSRF, session fixation, clickjacking, security headers, HTTP firewall.
- **Integrations**: Spring MVC, WebFlux, Spring Data, WebSocket, Spring Session, OAuth 2.0 client, resource server and authorization server.

### Where it sits

Spring Security plugs into the servlet container as **one filter** (`DelegatingFilterProxy`), which delegates to Spring-managed security filters before any controller code runs:

```mermaid
flowchart LR
    REQ[HTTP request] --> TC[Tomcat]
    TC --> F1[Other servlet filters]
    F1 --> DFP["DelegatingFilterProxy<br/>(springSecurityFilterChain)"]
    DFP --> FCP[FilterChainProxy]
    FCP --> SFC["SecurityFilterChain<br/>(matching this request)"]
    SFC --> DS[DispatcherServlet]
    DS --> CTRL["@RestController"]
```

### Core building blocks

```mermaid
flowchart TB
    subgraph web["Web layer"]
        FCP[FilterChainProxy] --> CHAIN[SecurityFilterChain beans]
        CHAIN --> AF["Authentication filters<br/>(form, basic, bearer, OAuth2)"]
        CHAIN --> AUTHZ[AuthorizationFilter]
        CHAIN --> ETF[ExceptionTranslationFilter]
    end
    subgraph core["Core"]
        AM[AuthenticationManager] --> AP[AuthenticationProvider s]
        AP --> UDS[UserDetailsService]
        AP --> PE[PasswordEncoder]
        SCH["SecurityContextHolder<br/>→ SecurityContext → Authentication"]
        AZM[AuthorizationManager]
    end
    AF --> AM
    AF --> SCH
    AUTHZ --> AZM
    AZM --> SCH
```

| Component | Responsibility |
| --- | --- |
| `SecurityFilterChain` | Ordered list of filters for a set of requests |
| `Authentication` | Who the principal is, their credentials (until erased) and granted authorities |
| `SecurityContextHolder` | Holds the current `SecurityContext` (thread-bound by default) |
| `AuthenticationManager` | Entry point for authenticating a credential |
| `AuthenticationProvider` | Authenticates one type of credential (password, JWT, ...) |
| `UserDetailsService` | Loads a user by username |
| `PasswordEncoder` | Hashes and verifies passwords |
| `AuthorizationManager` | Decides whether access is granted |
| `GrantedAuthority` | A permission or role string such as `ROLE_ADMIN`, `SCOPE_orders.read`, `FACTOR_PASSWORD` |

### Spring Boot defaults

Adding `spring-boot-starter-security` to a web application, with no configuration:

| Default | Effect |
| --- | --- |
| Every endpoint requires authentication | `anyRequest().authenticated()` |
| Form login and HTTP Basic enabled | `/login` page generated |
| One in-memory user `user` | Random password printed in the log at startup |
| CSRF protection on | State-changing requests need a CSRF token |
| Security headers | `X-Content-Type-Options`, `X-Frame-Options: DENY`, cache control, HSTS on HTTPS |
| Session fixation protection | Session ID changed on login |

Defining your own `SecurityFilterChain` bean replaces Boot's default web security configuration (section 1.4).

### Key takeaways

- Spring Security runs as a filter chain in front of the `DispatcherServlet`.
- Authentication fills the `SecurityContext`; authorization reads it.
- Boot secures everything by default; your `SecurityFilterChain` bean takes over.

---

## 1.2 Authentication vs. Authorization

**Learning objectives**

- Distinguish authentication and authorization precisely.
- Map them to HTTP status codes and Spring Security exceptions.

### Definitions

| | Authentication (AuthN) | Authorization (AuthZ) |
| --- | --- | --- |
| Question | **Who are you?** | **What may you do?** |
| Input | Credentials: password, token, certificate, passkey | Identity, authorities, resource, context |
| Output | An `Authentication` with authorities | Grant or deny |
| Failure | `AuthenticationException` → **401 Unauthorized** | `AccessDeniedException` → **403 Forbidden** |
| ShopSphere example | Alice logs in with email, password and TOTP | Alice may view order 42 because she placed it; she may not refund it |

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Spring Security
    participant API as Order API
    C->>S: GET /api/orders/42 (Bearer token)
    S->>S: Authenticate: is the token valid? → Alice, [ROLE_CUSTOMER]
    alt token missing or invalid
        S-->>C: 401 Unauthorized + WWW-Authenticate
    end
    S->>S: Authorize: may Alice read order 42?
    alt not allowed
        S-->>C: 403 Forbidden
    end
    S->>API: invoke controller
    API-->>C: 200 OK
```

HTTP's naming is historical: **401 "Unauthorized" means unauthenticated**; 403 means authenticated but not allowed.

### Identity concepts used throughout

| Term | Meaning |
| --- | --- |
| Principal | The authenticated entity (user, service) |
| Credential | Proof of identity (password, token) |
| Authority | A granted permission string |
| Role | A named group of permissions, by convention prefixed `ROLE_` |
| Scope | An OAuth 2.0 permission granted to a client, mapped to `SCOPE_` authorities |
| Factor | A category of proof: knowledge, possession, inherence (Part 8) |
| Subject (`sub`) | The stable, unique identifier of a principal in tokens |

### Key takeaways

- Authentication establishes identity; authorization decides access.
- 401 means "who are you?", 403 means "you may not".
- Roles, scopes and factors are all expressed as granted authorities in Spring Security.

---

## 1.3 Security Filters and the Spring Security Filter Chain

**Learning objectives**

- Explain `DelegatingFilterProxy`, `FilterChainProxy` and multiple filter chains.
- Know the order and role of the important security filters.
- Debug which filters run for a request.

### The delegation layers

| Layer | Why it exists |
| --- | --- |
| `DelegatingFilterProxy` | A servlet filter registered with the container that looks up a Spring bean lazily; bridges the servlet and Spring lifecycles |
| `FilterChainProxy` | The `springSecurityFilterChain` bean; picks the **first** `SecurityFilterChain` whose matcher matches the request, clears the `SecurityContext` after the request, applies the HTTP firewall |
| `SecurityFilterChain` | A request matcher plus an ordered list of security filters |

### Multiple chains

```mermaid
flowchart LR
    R[Request] --> FCP{FilterChainProxy}
    FCP -->|"/api/**"| C1["Chain 1: stateless API<br/>BearerTokenAuthenticationFilter"]
    FCP -->|"/actuator/**"| C2["Chain 2: actuator<br/>HTTP Basic, ADMIN only"]
    FCP -->|"everything else"| C3["Chain 3: web<br/>OAuth2 login, sessions, CSRF"]
```

Only the first matching chain runs. Order chains with `@Order`, most specific first.

### Important filters, in order

| Filter | Role |
| --- | --- |
| `DisableEncodeUrlFilter` | Prevents session IDs in URLs |
| `SecurityContextHolderFilter` | Loads the `SecurityContext` (from the session, if stateful) |
| `HeaderWriterFilter` | Adds security headers |
| `CorsFilter` | Handles CORS preflight and headers |
| `CsrfFilter` | Validates CSRF tokens on state-changing requests |
| `LogoutFilter` | Handles `/logout` |
| `OAuth2AuthorizationRequestRedirectFilter` | Starts OAuth2 login (redirect to provider) |
| `OAuth2LoginAuthenticationFilter` | Handles the OAuth2 callback |
| `UsernamePasswordAuthenticationFilter` | Form login (`POST /login`) |
| `BearerTokenAuthenticationFilter` | Validates `Authorization: Bearer` tokens |
| `BasicAuthenticationFilter` | HTTP Basic |
| `RequestCacheAwareFilter` | Replays the request saved before login |
| `SecurityContextHolderAwareRequestFilter` | Servlet API integration (`request.isUserInRole`) |
| `AnonymousAuthenticationFilter` | Sets an anonymous `Authentication` if none |
| `SessionManagementFilter` | Session-related checks |
| `ExceptionTranslationFilter` | Converts security exceptions to 401 or 403 responses |
| `AuthorizationFilter` | Applies `authorizeHttpRequests` rules |

```mermaid
sequenceDiagram
    participant R as Request
    participant E as ExceptionTranslationFilter
    participant A as AuthorizationFilter
    participant C as Controller
    R->>E: doFilter
    E->>A: doFilter
    A->>A: AuthorizationManager.check
    alt denied, user anonymous
        A-->>E: AccessDeniedException
        E-->>R: AuthenticationEntryPoint → 401 (or redirect to login)
    else denied, user authenticated
        A-->>E: AccessDeniedException
        E-->>R: AccessDeniedHandler → 403
    else granted
        A->>C: continue
    end
```

### Seeing the chain

```yaml
logging:
  level:
    org.springframework.security: TRACE      # development only: logs every filter decision
```

At startup, Spring Security logs each chain and its filters. `@EnableWebSecurity(debug = true)` prints request details too; never enable either in production, since they log sensitive data.

### Adding your own filter

```java
http.addFilterAfter(new CorrelationIdFilter(), SecurityContextHolderFilter.class);
```

Extend `OncePerRequestFilter` so the filter runs once per request even with forwards. **Do not** annotate a security filter as a `@Component` without care: Boot would also register it in the servlet container, so it runs twice (once outside the security chain). Disable that with a `FilterRegistrationBean` setting `setEnabled(false)`, or create it with `new`.

### Key takeaways

- `DelegatingFilterProxy` → `FilterChainProxy` → first matching `SecurityFilterChain`.
- Filter order matters; `ExceptionTranslationFilter` turns exceptions into 401 or 403.
- Use TRACE logging in development to see exactly which filters ran.

---

## 1.4 SecurityFilterChain Configuration

**Learning objectives**

- Write `SecurityFilterChain` beans with the lambda DSL.
- Configure separate chains for API, actuator and web traffic.

### A first configuration

```java
package com.shopsphere.identity.config;

@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    @Order(1)
    SecurityFilterChain apiChain(HttpSecurity http) throws Exception {
        http
            .securityMatcher("/api/**")
            .authorizeHttpRequests(auth -> auth
                .requestMatchers(HttpMethod.POST, "/api/auth/register", "/api/auth/login",
                                 "/api/auth/refresh", "/api/auth/password/forgot",
                                 "/api/auth/password/reset", "/api/auth/email/verify").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .csrf(csrf -> csrf.disable())                         // stateless, bearer tokens only (section 1.9)
            .oauth2ResourceServer(rs -> rs.jwt(Customizer.withDefaults()))
            .exceptionHandling(ex -> ex
                .authenticationEntryPoint(new ProblemDetailsAuthenticationEntryPoint())
                .accessDeniedHandler(new ProblemDetailsAccessDeniedHandler()));
        return http.build();
    }

    @Bean
    @Order(2)
    SecurityFilterChain actuatorChain(HttpSecurity http) throws Exception {
        http
            .securityMatcher(EndpointRequest.toAnyEndpoint())
            .authorizeHttpRequests(auth -> auth
                .requestMatchers(EndpointRequest.to(HealthEndpoint.class, InfoEndpoint.class)).permitAll()
                .anyRequest().hasRole("OPS"))
            .httpBasic(Customizer.withDefaults());
        return http.build();
    }

    @Bean
    @Order(3)
    SecurityFilterChain defaultChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth.anyRequest().denyAll());   // nothing else is exposed
        return http.build();
    }
}
```

### Rule ordering

`authorizeHttpRequests` evaluates rules **top to bottom; first match wins**. Put specific rules before general ones and finish with `anyRequest()`.

| Matcher | Example |
| --- | --- |
| Path pattern | `requestMatchers("/api/products/**")` |
| Method + path | `requestMatchers(HttpMethod.DELETE, "/api/products/*")` |
| Dispatcher type | `dispatcherTypeMatchers(DispatcherType.ERROR).permitAll()` |
| Custom | `requestMatchers(request -> request.getHeader("X-Internal") != null)` |

| Rule | Meaning |
| --- | --- |
| `permitAll()` | Anyone, including anonymous |
| `authenticated()` | Any authenticated principal |
| `fullyAuthenticated()` | Authenticated, and not via remember-me |
| `hasRole("ADMIN")` | Has authority `ROLE_ADMIN` |
| `hasAuthority("product:write")` | Has exactly that authority |
| `hasAnyRole(...)`, `hasAnyAuthority(...)` | Any of the given |
| `hasAllAuthorities(...)` | All of the given (Spring Security 7) |
| `access(AuthorizationManager)` | Custom logic (section 4.8) |
| `denyAll()` | Nobody |

### Modular customization

Spring Boot 4 lets you adjust parts of the auto-configured security with `Customizer<...>` beans for specific configurers, instead of replacing the whole chain. When you define your own `SecurityFilterChain`, as above, you own its full configuration.

### Common mistakes

| Mistake | Effect |
| --- | --- |
| `anyRequest()` before specific rules | Configuration error at startup |
| Forgetting `securityMatcher` on a non-last chain | It matches everything, so later chains never run |
| `permitAll()` on the error page missing | Errors for anonymous users turn into 401s with confusing bodies |
| Using `web.ignoring()` for endpoints | Skips all security filters, including headers; prefer `permitAll()` |

### Key takeaways

- Each `SecurityFilterChain` bean has a matcher and an ordered filter list; order chains with `@Order`.
- Rules are evaluated top to bottom; end with `anyRequest()`.
- Deny by default for anything not explicitly exposed.

---

## 1.5 AuthenticationManager and AuthenticationProvider

**Learning objectives**

- Trace authentication through `ProviderManager` and providers.
- Write a custom `AuthenticationProvider`.
- Expose an `AuthenticationManager` for a login endpoint.

### How authentication flows

```mermaid
sequenceDiagram
    participant F as Authentication filter / login endpoint
    participant PM as ProviderManager
    participant DAO as DaoAuthenticationProvider
    participant UDS as UserDetailsService
    participant PE as PasswordEncoder
    F->>PM: authenticate(UsernamePasswordAuthenticationToken(unauthenticated))
    PM->>DAO: supports(token type)? yes
    DAO->>UDS: loadUserByUsername("alice@example.com")
    UDS-->>DAO: UserDetails (hash, authorities, flags)
    DAO->>DAO: pre-checks: locked? disabled? expired?
    DAO->>PE: matches(raw, hash)
    PE-->>DAO: true
    DAO->>DAO: post-checks: credentials expired?
    DAO-->>PM: UsernamePasswordAuthenticationToken(authenticated, authorities)
    PM->>PM: erase credentials, publish AuthenticationSuccessEvent
    PM-->>F: Authentication
```

| Type | Role |
| --- | --- |
| `AuthenticationManager` | Interface: `Authentication authenticate(Authentication)` |
| `ProviderManager` | Default implementation; iterates providers, optional parent manager |
| `AuthenticationProvider` | `authenticate(...)` and `supports(Class<?>)` for one credential type |
| `DaoAuthenticationProvider` | Username and password via `UserDetailsService` + `PasswordEncoder` |
| `JwtAuthenticationProvider` | Bearer JWTs (resource server) |
| `OidcAuthorizationCodeAuthenticationProvider` | OIDC login |

A provider returns an authenticated token, throws an `AuthenticationException` to fail, or returns `null` to let the next provider try.

### Exposing the manager for a REST login endpoint

```java
@Bean
AuthenticationManager authenticationManager(UserDetailsService users, PasswordEncoder encoder,
                                            ApplicationEventPublisher events) {
    DaoAuthenticationProvider provider = new DaoAuthenticationProvider(users);
    provider.setPasswordEncoder(encoder);
    ProviderManager manager = new ProviderManager(provider);
    manager.setAuthenticationEventPublisher(new DefaultAuthenticationEventPublisher(events));
    return manager;
}
```

The `AuthenticationEventPublisher` turns successes and failures into application events, which ShopSphere uses for account lockout and login history (sections 2.6 and 2.7).

### A custom provider: API keys for partner systems

```java
public final class ApiKeyAuthenticationToken extends AbstractAuthenticationToken {
    private final String apiKey;
    private final PartnerPrincipal partner;

    public ApiKeyAuthenticationToken(String apiKey) {               // unauthenticated
        super(List.of());
        this.apiKey = apiKey;
        this.partner = null;
    }

    public ApiKeyAuthenticationToken(PartnerPrincipal partner, Collection<? extends GrantedAuthority> authorities) {
        super(authorities);
        this.apiKey = null;
        this.partner = partner;
        setAuthenticated(true);
    }

    @Override public Object getCredentials() { return apiKey; }
    @Override public Object getPrincipal() { return partner; }
}

@Component
public class ApiKeyAuthenticationProvider implements AuthenticationProvider {

    private final PartnerKeyRepository keys;

    public ApiKeyAuthenticationProvider(PartnerKeyRepository keys) { this.keys = keys; }

    @Override
    public Authentication authenticate(Authentication authentication) {
        String presented = (String) authentication.getCredentials();
        String hash = Sha256.hex(presented);                           // keys are stored hashed
        PartnerKey key = keys.findActiveByHash(hash)
                .orElseThrow(() -> new BadCredentialsException("Invalid API key"));
        return new ApiKeyAuthenticationToken(key.partner(),
                key.scopes().stream().map(s -> new SimpleGrantedAuthority("SCOPE_" + s)).toList());
    }

    @Override
    public boolean supports(Class<?> authentication) {
        return ApiKeyAuthenticationToken.class.isAssignableFrom(authentication);
    }
}
```

For machine-to-machine access, OAuth 2.0 client credentials (section 5.7) is usually better than static API keys: tokens expire and clients can be managed centrally.

### Key takeaways

- `ProviderManager` delegates to the first provider that supports the token type.
- `DaoAuthenticationProvider` checks account flags, then the password, then credential expiry.
- Publish authentication events; they drive lockout, auditing and login history.

---

## 1.6 UserDetails and UserDetailsService

**Learning objectives**

- Implement `UserDetailsService` backed by JPA.
- Map account status to `UserDetails` flags.

### The contracts

```java
public interface UserDetailsService {
    UserDetails loadUserByUsername(String username) throws UsernameNotFoundException;
}

public interface UserDetails extends Serializable {
    Collection<? extends GrantedAuthority> getAuthorities();
    String getPassword();
    String getUsername();
    default boolean isAccountNonExpired() { return true; }
    default boolean isAccountNonLocked() { return true; }
    default boolean isCredentialsNonExpired() { return true; }
    default boolean isEnabled() { return true; }
}
```

| Flag | ShopSphere meaning | Exception when false |
| --- | --- | --- |
| `isEnabled` | Email verified and account active | `DisabledException` |
| `isAccountNonLocked` | Not locked by brute-force protection | `LockedException` |
| `isAccountNonExpired` | Not past an account end date (contractors) | `AccountExpiredException` |
| `isCredentialsNonExpired` | Password not past its maximum age (if a policy requires it) | `CredentialsExpiredException` |

### The user model

```java
@Entity
@Table(name = "app_user")
public class AppUser {
    @Id @GeneratedValue(strategy = GenerationType.UUID) private UUID id;
    @Column(nullable = false, unique = true) private String email;      // stored lower-cased
    private String passwordHash;                                        // null for social-only accounts
    @Enumerated(EnumType.STRING) private AccountStatus status;          // PENDING_VERIFICATION, ACTIVE, DEACTIVATED
    private Instant lockedUntil;
    private int failedLoginAttempts;
    private Instant passwordChangedAt;
    private boolean mfaEnabled;
    private int tokenVersion;                                           // bump to invalidate all tokens (section 3.8)
    @ManyToMany(fetch = FetchType.EAGER)
    @JoinTable(name = "user_role", joinColumns = @JoinColumn(name = "user_id"),
               inverseJoinColumns = @JoinColumn(name = "role_id"))
    private Set<Role> roles = new HashSet<>();
    @Version private long version;
    // getters and domain methods
}
```

### Implementation

```java
public record ShopSphereUserDetails(UUID id, String email, String passwordHash, AccountStatus status,
                                    Instant lockedUntil, Collection<? extends GrantedAuthority> authorities)
        implements UserDetails {

    @Override public String getUsername() { return email; }
    @Override public String getPassword() { return passwordHash; }
    @Override public Collection<? extends GrantedAuthority> getAuthorities() { return authorities; }
    @Override public boolean isEnabled() { return status == AccountStatus.ACTIVE; }
    @Override public boolean isAccountNonLocked() { return lockedUntil == null || lockedUntil.isBefore(Instant.now()); }
}

@Service
public class JpaUserDetailsService implements UserDetailsService {

    private final AppUserRepository users;
    private final AuthorityMapper authorities;

    public JpaUserDetailsService(AppUserRepository users, AuthorityMapper authorities) {
        this.users = users;
        this.authorities = authorities;
    }

    @Override
    @Transactional(readOnly = true)
    public UserDetails loadUserByUsername(String email) {
        AppUser u = users.findByEmailIgnoreCase(email.trim())
                .orElseThrow(() -> new UsernameNotFoundException("Bad credentials"));   // generic message
        return new ShopSphereUserDetails(u.getId(), u.getEmail(), u.getPasswordHash(), u.getStatus(),
                u.getLockedUntil(), authorities.toAuthorities(u.getRoles()));            // roles + permissions (Part 4)
    }
}
```

`DaoAuthenticationProvider` hides `UsernameNotFoundException` as `BadCredentialsException` by default (`hideUserNotFoundExceptions`) and runs a dummy password check, so response time does not reveal whether an email exists.

### Key takeaways

- `UserDetailsService` loads users; `UserDetails` carries the hash, authorities and status flags.
- Map account states (unverified, locked, deactivated) to the flags so providers enforce them.
- Never reveal whether a username exists in errors or timing.

---

## 1.7 Password Encoding using BCrypt and Argon2

**Learning objectives**

- Explain why passwords are hashed with slow, salted, adaptive functions.
- Configure BCrypt, Argon2 and the delegating encoder.
- Upgrade hashes transparently.

### Why hashing is special for passwords

| Approach | Problem |
| --- | --- |
| Plain text | Any database leak exposes every password |
| Encryption | Whoever has the key can decrypt all of them |
| Fast hashes (MD5, SHA-256) | GPUs try billions per second; rainbow tables for unsalted hashes |
| **Slow, salted, adaptive hash** (BCrypt, Argon2id, scrypt, PBKDF2) | Each guess is expensive; a unique salt per password defeats precomputation; cost can grow over time |

### Algorithms

| Encoder | Notes | Recommended settings |
| --- | --- | --- |
| `BCryptPasswordEncoder` | Mature, Spring's default; input limited to 72 bytes | Strength 10 to 12 (about 100 ms per hash on target hardware) |
| `Argon2PasswordEncoder` | Memory-hard (resists GPU/ASIC attacks); OWASP's first choice (Argon2id) | `defaultsForSpringSecurity_v5_8()`; requires Bouncy Castle (`bcprov`) on the classpath |
| `SCryptPasswordEncoder` | Memory-hard | `defaultsForSpringSecurity_v5_8()` |
| `Pbkdf2PasswordEncoder` | FIPS-friendly | `defaultsForSpringSecurity_v5_8()` |

Tune the cost so one hash takes roughly 100 to 500 ms on production hardware: slow for attackers, acceptable for a login.

### The delegating encoder

```java
@Bean
PasswordEncoder passwordEncoder() {
    String idForEncode = "argon2";
    Map<String, PasswordEncoder> encoders = Map.of(
            "argon2", Argon2PasswordEncoder.defaultsForSpringSecurity_v5_8(),
            "bcrypt", new BCryptPasswordEncoder(12));
    return new DelegatingPasswordEncoder(idForEncode, encoders);
}
```

Stored values carry their algorithm as a prefix:

```
{argon2}$argon2id$v=19$m=16384,t=2,p=1$Zm9vYmFy...$P8c...
{bcrypt}$2a$12$8Kq3Z9mY...
```

`PasswordEncoderFactories.createDelegatingPasswordEncoder()` gives a ready-made delegating encoder (BCrypt for new hashes, many algorithms for verification).

### Upgrading hashes on login

```java
@Service
public class JpaUserPasswordService implements UserDetailsPasswordService {

    private final AppUserRepository users;

    public JpaUserPasswordService(AppUserRepository users) { this.users = users; }

    @Override
    @Transactional
    public UserDetails updatePassword(UserDetails user, String newEncodedPassword) {
        AppUser u = users.findByEmailIgnoreCase(user.getUsername()).orElseThrow();
        u.setPasswordHash(newEncodedPassword);             // e.g. bcrypt → argon2, or higher cost
        return User.withUserDetails(user).password(newEncodedPassword).build();
    }
}
```

Set it on the provider with `provider.setUserDetailsPasswordService(...)`. After a successful login, `DaoAuthenticationProvider` asks the encoder whether the stored hash needs upgrading (`upgradeEncoding`) and, if so, re-hashes the raw password it has at that moment.

### Common mistakes

- Using `NoOpPasswordEncoder` or a fast hash "temporarily".
- Adding a global "pepper" in code without key management (if used, keep it in a secrets manager and plan rotation).
- Truncation surprises with BCrypt's 72-byte limit for very long passphrases (Argon2 has no such limit).
- Logging request bodies that contain passwords.

### Key takeaways

- Use Argon2id or BCrypt with a cost tuned to about 100 ms or more.
- `DelegatingPasswordEncoder` stores the algorithm with each hash, enabling migrations.
- `UserDetailsPasswordService` upgrades hashes transparently on login.

---

## 1.8 Securing REST APIs and HTTP Methods

**Learning objectives**

- Secure endpoints by path and HTTP method.
- Return consistent JSON errors for security failures.

### ShopSphere's API rules

| Endpoint | Rule |
| --- | --- |
| `GET /api/products/**` | Public |
| `POST/PUT/DELETE /api/products/**` | `product:write` |
| `GET /api/orders/{id}` | Authenticated + ownership or `order:read:any` (Part 4) |
| `POST /api/orders` | `ROLE_CUSTOMER` |
| `POST /api/orders/{id}/refund` | `order:refund` |
| `/api/admin/**` | `ROLE_ADMIN` |
| Everything else under `/api` | Authenticated |

```java
.authorizeHttpRequests(auth -> auth
    .requestMatchers(HttpMethod.GET, "/api/products/**").permitAll()
    .requestMatchers(HttpMethod.POST, "/api/products/**").hasAuthority("product:write")
    .requestMatchers(HttpMethod.PUT, "/api/products/**").hasAuthority("product:write")
    .requestMatchers(HttpMethod.DELETE, "/api/products/**").hasAuthority("product:write")
    .requestMatchers(HttpMethod.POST, "/api/orders").hasRole("CUSTOMER")
    .requestMatchers(HttpMethod.POST, "/api/orders/*/refund").hasAuthority("order:refund")
    .requestMatchers("/api/admin/**").hasRole("ADMIN")
    .anyRequest().authenticated())
```

URL rules give a coarse outer layer; method security (section 4.6) adds rules that need method arguments or return values.

### JSON error responses

Browsers expect redirects to a login page; APIs expect JSON. Implement both handlers with RFC 9457 problem details:

```java
public class ProblemDetailsAuthenticationEntryPoint implements AuthenticationEntryPoint {

    private final JsonMapper mapper = JsonMapper.builder().build();

    @Override
    public void commence(HttpServletRequest request, HttpServletResponse response,
                         AuthenticationException ex) throws IOException {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.UNAUTHORIZED, "Authentication required");
        problem.setType(URI.create("https://shopsphere.example/problems/unauthenticated"));
        problem.setInstance(URI.create(request.getRequestURI()));
        response.setStatus(401);
        response.setHeader(HttpHeaders.WWW_AUTHENTICATE, "Bearer");
        response.setContentType(MediaType.APPLICATION_PROBLEM_JSON_VALUE);
        mapper.writeValue(response.getOutputStream(), problem);
    }
}
```

`ProblemDetailsAccessDeniedHandler` does the same with 403. For bearer token errors, `BearerTokenAuthenticationEntryPoint` adds RFC 6750 details (`error="invalid_token"`) to `WWW-Authenticate`; you can wrap it to also write a body.

### Things to lock down

| Item | Why |
| --- | --- |
| `OPTIONS` requests | Allowed for CORS preflight only, handled by `CorsFilter` |
| `TRACE` | Disabled by Tomcat by default; keep it off |
| Error details | Never return stack traces (`server.error.include-stacktrace=never`, the default) |
| Actuator | Separate chain; expose only `health` and `info` publicly |
| Mass assignment | Bind requests to DTOs, never to entities with `roles` fields |

### Key takeaways

- Combine path and method matchers; deny by default.
- Return problem-details JSON with correct 401/403 and `WWW-Authenticate`.
- Keep URL rules coarse and push data-dependent checks to method security.

---

## 1.9 CORS, CSRF, and Security Headers

**Learning objectives**

- Configure CORS for ShopSphere's web origins.
- Decide when CSRF protection is needed and configure it for SPAs.
- Set security headers including CSP and HSTS.

### CORS

Browsers block cross-origin JavaScript requests unless the server allows them. CORS is a browser **relaxation** of the same-origin policy, not a security feature for your API: non-browser clients ignore it.

```java
@Bean
CorsConfigurationSource corsConfigurationSource(@Value("${shopsphere.cors.allowed-origins}") List<String> origins) {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowedOrigins(origins);                       // e.g. https://shop.example, https://admin.shop.example
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE"));
    config.setAllowedHeaders(List.of("Authorization", "Content-Type", "X-XSRF-TOKEN", "Idempotency-Key"));
    config.setExposedHeaders(List.of("Location"));
    config.setAllowCredentials(true);                        // only if cookies are used
    config.setMaxAge(Duration.ofHours(1));
    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/api/**", config);
    return source;
}
```

```java
http.cors(Customizer.withDefaults());     // uses the CorsConfigurationSource bean
```

Never combine `allowCredentials(true)` with a wildcard origin, and never reflect the request's `Origin` header without checking it against an allowlist.

### CSRF

**Cross-site request forgery**: a malicious site makes the victim's browser send a request to your site, and the browser attaches the victim's cookies automatically.

```mermaid
sequenceDiagram
    participant V as Victim's browser
    participant E as evil.example
    participant S as shop.example (cookie session)
    V->>E: visits page
    E-->>V: hidden form posting to shop.example/api/account/email
    V->>S: POST /api/account/email (session cookie attached automatically)
    S-->>V: email changed to attacker's ← without CSRF protection
```

| Authentication mechanism | CSRF protection needed? |
| --- | --- |
| Session cookie or any cookie-based token | **Yes** |
| `Authorization: Bearer` header set by JavaScript | No: browsers do not add it automatically |
| HTTP Basic in browsers | Yes (browsers cache and resend credentials) |

**For a SPA using cookies** (for example the backend-for-frontend pattern in section 5.11), the double-submit pattern: the server sets a readable `XSRF-TOKEN` cookie; the SPA copies it into an `X-XSRF-TOKEN` header:

```java
http.csrf(csrf -> csrf.spa());   // Spring Security 7 shortcut: cookie repository readable by JS + SPA-friendly handler
```

On older versions, configure `CookieCsrfTokenRepository.withHttpOnlyFalse()` with a `CsrfTokenRequestHandler` that supports both the raw header value and BREACH-protected form values. Use `SameSite=Lax` or `Strict` cookies as an additional layer, not a replacement.

### Security headers

```java
http.headers(headers -> headers
    .contentSecurityPolicy(csp -> csp.policyDirectives(
        "default-src 'self'; script-src 'self'; object-src 'none'; frame-ancestors 'none'; base-uri 'self'"))
    .frameOptions(frame -> frame.deny())
    .httpStrictTransportSecurity(hsts -> hsts.includeSubDomains(true).maxAgeInSeconds(31536000).preload(true))
    .referrerPolicy(ref -> ref.policy(ReferrerPolicyHeaderWriter.ReferrerPolicy.STRICT_ORIGIN_WHEN_CROSS_ORIGIN)));
```

| Header | Protects against |
| --- | --- |
| `Content-Security-Policy` | XSS, data injection, clickjacking (`frame-ancestors`) |
| `Strict-Transport-Security` | Protocol downgrade, cookie theft over HTTP |
| `X-Frame-Options: DENY` | Clickjacking (legacy browsers) |
| `X-Content-Type-Options: nosniff` | MIME sniffing attacks |
| `Referrer-Policy` | Leaking URLs (with tokens) to other sites |
| `Cache-Control: no-store` | Sensitive responses cached on shared machines |

For pure JSON APIs, CSP matters less (no HTML), but `nosniff`, HSTS and no-store still apply. Roll out CSP with `Content-Security-Policy-Report-Only` first.

### Key takeaways

- CORS is a browser permission mechanism; allowlist exact origins.
- CSRF protection is required whenever browsers send credentials automatically (cookies).
- Spring Security sets sensible headers by default; add CSP and tune HSTS.

---

## 1.10 Stateless vs. Stateful Authentication

**Learning objectives**

- Compare server sessions and self-contained tokens.
- Choose per client type, including the backend-for-frontend pattern.

### Two models

```mermaid
flowchart LR
    subgraph stateful["Stateful (session)"]
        B1[Browser] -->|"Cookie: SESSION=abc"| S1[Server]
        S1 <--> STORE[("Session store<br/>Redis / JDBC")]
    end
    subgraph stateless["Stateless (token)"]
        B2[Client] -->|"Authorization: Bearer eyJ..."| S2[Server]
        S2 -->|"verify signature<br/>(cached public key)"| S2
    end
```

| | Stateful sessions | Stateless JWT access tokens |
| --- | --- | --- |
| State on server | Session store | None per request (keys only) |
| Revocation | Delete the session: immediate | Hard: wait for expiry, or keep a deny list |
| Scaling | Shared store (Spring Session + Redis) | Trivial |
| Cross-service use | Poor | Excellent: any service verifies the signature |
| Size per request | Small cookie | Larger header (hundreds of bytes to kilobytes) |
| Browser risks | CSRF (cookies) | XSS can steal tokens stored in JavaScript-accessible storage |
| Best for | Server-rendered web apps, BFFs | APIs, microservices, mobile, machine-to-machine |

### What ShopSphere does

| Client | Model |
| --- | --- |
| Web SPA | **Backend-for-frontend**: the BFF holds tokens server-side in a session; the browser gets an HttpOnly session cookie (sections 3.9 and 5.11) |
| Mobile app | OAuth 2.0 authorization code + PKCE; tokens in the OS keychain/keystore |
| Microservices | Stateless JWT access tokens validated at the gateway and each service |
| Admin console | Same as web, plus MFA and shorter sessions |

The hybrid is common: **short-lived stateless access tokens** (5 to 15 minutes) for APIs, plus **stateful refresh tokens** stored server-side so they can be revoked (Part 3).

### Configuring session behavior

```java
http.sessionManagement(s -> s
    .sessionCreationPolicy(SessionCreationPolicy.STATELESS));   // APIs: never create or use a session

http.sessionManagement(s -> s                                   // web chains
    .sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED)
    .sessionFixation(fix -> fix.changeSessionId())
    .maximumSessions(3).maxSessionsPreventsLogin(false));
```

### Key takeaways

- Sessions are easy to revoke; tokens are easy to scale and share across services.
- Combine short-lived access tokens with revocable refresh tokens.
- For browsers, prefer a BFF with HttpOnly cookies over tokens in JavaScript.

---

## 1.11 Custom Authentication and Authorization Exceptions

**Learning objectives**

- Know Spring Security's exception hierarchy.
- Map failures to safe, consistent responses and audit events.

### Exception hierarchy

```mermaid
flowchart TB
    AE[AuthenticationException → 401]
    AE --> BC[BadCredentialsException]
    AE --> AS[AccountStatusException]
    AS --> DIS[DisabledException]
    AS --> LCK[LockedException]
    AS --> AEX[AccountExpiredException]
    AS --> CEX[CredentialsExpiredException]
    AE --> ICE[InsufficientAuthenticationException]
    AE --> OA[OAuth2AuthenticationException]
    OA --> ITE[InvalidBearerTokenException]
    AE --> CUS["Custom: MfaRequiredException,<br/>EmailNotVerifiedException"]
    ADE[AccessDeniedException → 403]
    ADE --> ADX[AuthorizationDeniedException]
    ADE --> CSRF[CsrfException]
```

### Custom exceptions

```java
public class MfaRequiredException extends AuthenticationException {
    private final String mfaToken;
    public MfaRequiredException(String mfaToken) {
        super("Multi-factor authentication required");
        this.mfaToken = mfaToken;
    }
    public String mfaToken() { return mfaToken; }
}

public class EmailNotVerifiedException extends AccountStatusException {
    public EmailNotVerifiedException(String msg) { super(msg); }
}
```

### Mapping to responses

```java
@RestControllerAdvice
public class AuthExceptionHandler {

    @ExceptionHandler({ BadCredentialsException.class, UsernameNotFoundException.class })
    ProblemDetail badCredentials() {
        return problem(HttpStatus.UNAUTHORIZED, "invalid-credentials", "Email or password is incorrect");
    }

    @ExceptionHandler(LockedException.class)
    ProblemDetail locked() {
        return problem(HttpStatus.UNAUTHORIZED, "account-locked",
                "Too many failed attempts. Try again later or reset your password.");
    }

    @ExceptionHandler(DisabledException.class)
    ProblemDetail disabled() {
        return problem(HttpStatus.UNAUTHORIZED, "account-disabled", "Please verify your email address");
    }

    @ExceptionHandler(MfaRequiredException.class)
    ResponseEntity<ProblemDetail> mfaRequired(MfaRequiredException ex) {
        ProblemDetail p = problem(HttpStatus.UNAUTHORIZED, "mfa-required", "A second factor is required");
        p.setProperty("mfaToken", ex.mfaToken());
        return ResponseEntity.status(401).body(p);
    }

    @ExceptionHandler(AccessDeniedException.class)
    ProblemDetail denied() {
        return problem(HttpStatus.FORBIDDEN, "access-denied", "You do not have permission to perform this action");
    }

    private ProblemDetail problem(HttpStatus status, String type, String detail) {
        ProblemDetail p = ProblemDetail.forStatusAndDetail(status, detail);
        p.setType(URI.create("https://shopsphere.example/problems/" + type));
        return p;
    }
}
```

`@RestControllerAdvice` handles exceptions thrown from **controllers** (such as the login endpoint) and method security. Exceptions raised in **filters** never reach it; those go through the `AuthenticationEntryPoint` and `AccessDeniedHandler` (section 1.8).

### Information disclosure trade-offs

| Case | Recommendation |
| --- | --- |
| Unknown email vs wrong password | Same message and timing |
| Locked account | Telling the user is usually acceptable after a correct password; telling it on any attempt reveals existence. ShopSphere reveals lock status only together with an emailed notice. |
| Unverified email | Reveal after a correct password, and offer to resend the verification email |
| 403 details | Generic message; log the specific reason server-side |

### Key takeaways

- `AuthenticationException` maps to 401, `AccessDeniedException` to 403.
- Controller exceptions go to `@RestControllerAdvice`; filter exceptions go to entry points and denied handlers.
- Keep messages generic where details would reveal account existence.

---

## Part 1 exercises

1. Enable TRACE logging and list the filters that run for `GET /api/products` and `POST /api/orders`.
2. Add a fourth chain for `/internal/**` that only accepts requests with a valid client certificate (X.509).
3. Store one user with `{bcrypt}` and configure Argon2 as the default; log in and verify the hash was upgraded.
4. Write the `ProblemDetailsAccessDeniedHandler` and confirm both handlers return `application/problem+json`.

---

# Part 2: User Authentication and Account Management

This part builds the account features of ShopSphere's `identity-service` (Track A). Part 6 shows how Keycloak provides many of them out of the box.

### Data model

```mermaid
erDiagram
    APP_USER ||--o{ USER_ROLE : has
    ROLE ||--o{ USER_ROLE : grants
    ROLE ||--o{ ROLE_PERMISSION : contains
    PERMISSION ||--o{ ROLE_PERMISSION : in
    APP_USER ||--o{ VERIFICATION_TOKEN : receives
    APP_USER ||--o{ REFRESH_TOKEN : owns
    APP_USER ||--o{ LOGIN_EVENT : produces
    APP_USER ||--o{ LINKED_IDENTITY : links
    APP_USER ||--o| MFA_SECRET : configures
    APP_USER {
        uuid id
        string email
        string password_hash
        string status
        int failed_login_attempts
        timestamp locked_until
        int token_version
    }
    VERIFICATION_TOKEN {
        uuid id
        string purpose
        string token_hash
        timestamp expires_at
        timestamp used_at
    }
    REFRESH_TOKEN {
        uuid id
        uuid family_id
        string token_hash
        timestamp expires_at
        timestamp revoked_at
    }
```

## 2.1 User Registration and Login

**Learning objectives**

- Implement registration with validation and duplicate protection.
- Implement a REST login endpoint that returns tokens.

### Registration flow

```mermaid
sequenceDiagram
    participant C as Client
    participant API as identity-service
    participant DB as Database
    participant MAIL as Notification (async)
    C->>API: POST /api/auth/register {email, password, firstName}
    API->>API: validate input + password policy (section 2.2)
    API->>DB: insert user (PENDING_VERIFICATION) + verification token hash
    API->>MAIL: UserRegistered event → verification email (outbox)
    API-->>C: 202 Accepted "Check your email"
```

### Request DTO and validation

```java
public record RegisterRequest(
        @NotBlank @Email @Size(max = 254) String email,
        @NotBlank @Size(min = 12, max = 128) String password,
        @NotBlank @Size(max = 100) String firstName,
        @Size(max = 100) String lastName,
        boolean marketingOptIn) { }
```

### Service

```java
@Service
public class RegistrationService {

    private final AppUserRepository users;
    private final RoleRepository roles;
    private final PasswordEncoder encoder;
    private final PasswordPolicy policy;
    private final VerificationTokenService tokens;
    private final OutboxWriter outbox;

    // constructor omitted

    @Transactional
    public void register(RegisterRequest req, String correlationId) {
        String email = req.email().trim().toLowerCase(Locale.ROOT);
        policy.validate(req.password(), email, req.firstName());           // throws WeakPasswordException

        if (users.existsByEmailIgnoreCase(email)) {
            // Do not reveal that the account exists: send a "you already have an account" email instead
            outbox.add("shopsphere.user.events", accountAlreadyExistsEvent(email, correlationId));
            return;
        }

        AppUser user = AppUser.pending(email, encoder.encode(req.password()), req.firstName(), req.lastName());
        user.addRole(roles.getByName("CUSTOMER"));
        users.save(user);                                                   // unique index on lower(email)

        String rawToken = tokens.issue(user, TokenPurpose.EMAIL_VERIFICATION, Duration.ofHours(24));
        outbox.add("shopsphere.user.events", userRegisteredEvent(user, rawToken, correlationId));
    }
}
```

Both branches return the same `202` response and take similar time, so the endpoint cannot be used to discover registered emails. A unique index on `lower(email)` guarantees no duplicates even under concurrent requests.

### Login endpoint

```java
@RestController
@RequestMapping("/api/auth")
public class AuthController {

    private final AuthenticationManager authManager;
    private final TokenService tokens;
    private final MfaService mfa;

    // constructor omitted

    @PostMapping("/login")
    public TokenResponse login(@Valid @RequestBody LoginRequest req, HttpServletRequest http) {
        Authentication auth = authManager.authenticate(
                UsernamePasswordAuthenticationToken.unauthenticated(req.email().trim(), req.password()));
        ShopSphereUserDetails user = (ShopSphereUserDetails) auth.getPrincipal();

        if (mfa.isEnabled(user.id())) {
            throw new MfaRequiredException(mfa.issueChallengeToken(user.id(), ClientInfo.from(http)));  // Part 8
        }
        return tokens.issueTokens(user, List.of("pwd"), ClientInfo.from(http));                          // Part 3
    }
}
```

```json
// 200 OK
{
  "access_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6IjIwMjYtMTIi...",
  "token_type": "Bearer",
  "expires_in": 900,
  "refresh_token": "rt_7Qm2...",
  "scope": "openid profile"
}
```

For browser clients, ShopSphere's BFF stores these tokens server-side instead of returning them to JavaScript (section 3.9).

### Key takeaways

- Validate input, enforce the password policy, normalize emails, rely on a unique index.
- Registration responses must not reveal existing accounts.
- Login authenticates through the `AuthenticationManager`, then issues tokens or an MFA challenge.

---

## 2.2 Secure Password Storage and Validation

**Learning objectives**

- Apply modern password policy guidance.
- Check passwords against breach corpora.

### Policy (following NIST SP 800-63B)

| Do | Don't |
| --- | --- |
| Minimum length 12 (8 is the absolute minimum when MFA is required) | Composition rules ("one uppercase, one symbol") |
| Allow at least 64 characters, all Unicode, spaces | Truncate silently |
| Check against breached-password lists | Force periodic rotation without evidence of compromise |
| Block context-specific words (email, name, "shopsphere") | Use password hints or security questions |
| Show a strength meter | Prevent paste (blocks password managers) |

### Breached password check

Spring Security includes `CompromisedPasswordChecker` with a Have I Been Pwned implementation that uses k-anonymity (only the first five characters of the SHA-1 hash leave your server):

```java
@Bean
CompromisedPasswordChecker compromisedPasswordChecker() {
    return new HaveIBeenPwnedRestApiPasswordChecker();
}
```

```java
@Component
public class PasswordPolicy {

    private final CompromisedPasswordChecker breached;
    private final Zxcvbn strength = new Zxcvbn();            // com.nulab-inc:zxcvbn

    public PasswordPolicy(CompromisedPasswordChecker breached) { this.breached = breached; }

    public void validate(String password, String email, String... context) {
        List<String> problems = new ArrayList<>();
        if (password.length() < 12) problems.add("Use at least 12 characters");
        if (password.length() > 128) problems.add("Use at most 128 characters");
        List<String> userInputs = new ArrayList<>(List.of(email, email.split("@")[0], "shopsphere"));
        userInputs.addAll(Arrays.asList(context));
        if (strength.measure(password, userInputs).getScore() < 3) problems.add("Choose a less predictable password");
        if (breached.check(password).isCompromised()) problems.add("This password appeared in a data breach");
        if (!problems.isEmpty()) throw new WeakPasswordException(problems);
    }
}
```

Run the breach check with a timeout and fail open (allow) or closed (reject) by policy if the service is unavailable; ShopSphere fails open and logs it, relying on the other checks.

### Storage checklist

- Hash with Argon2id or BCrypt (section 1.7); never encrypt or log passwords.
- Exclude password fields from logs, traces and error reports (mask `password` keys).
- Compare secrets in constant time (`MessageDigest.isEqual`) when you compare tokens yourself.
- Keep `char[]`/`String` lifetimes short; do not cache raw passwords.

### Key takeaways

- Long passwords and breach checks beat composition rules and forced rotation.
- `CompromisedPasswordChecker` checks Have I Been Pwned with k-anonymity.
- Keep passwords out of logs and traces.

---

## 2.3 Password Reset and Recovery

**Learning objectives**

- Build a secure "forgot password" flow with single-use tokens.
- Avoid account enumeration and token leakage.

### Flow

```mermaid
sequenceDiagram
    participant U as User
    participant API as identity-service
    participant DB as Database
    participant M as Email
    U->>API: POST /api/auth/password/forgot {email}
    API->>DB: if user exists: store SHA-256(token), expires in 30 min
    API->>M: email link https://shop.example/reset?token=RAW
    API-->>U: 202 "If an account exists, we sent an email" (always)
    U->>API: POST /api/auth/password/reset {token, newPassword}
    API->>DB: find by SHA-256(token): unused, unexpired → set password, mark used
    API->>DB: revoke all refresh tokens, bump token_version
    API->>M: "Your password was changed" notification
    API-->>U: 204 No Content
```

### Tokens

```java
@Service
public class VerificationTokenService {

    private static final SecureRandom RANDOM = new SecureRandom();
    private final VerificationTokenRepository tokens;

    public VerificationTokenService(VerificationTokenRepository tokens) { this.tokens = tokens; }

    @Transactional
    public String issue(AppUser user, TokenPurpose purpose, Duration ttl) {
        tokens.invalidateActive(user.getId(), purpose);                  // only one live token per purpose
        byte[] bytes = new byte[32];
        RANDOM.nextBytes(bytes);
        String raw = Base64.getUrlEncoder().withoutPadding().encodeToString(bytes);   // 256 bits
        tokens.save(new VerificationToken(user.getId(), purpose, Sha256.hex(raw), Instant.now().plus(ttl)));
        return raw;                                                       // only ever sent by email
    }

    @Transactional
    public UUID consume(String raw, TokenPurpose purpose) {
        VerificationToken t = tokens.findByHashForUpdate(Sha256.hex(raw), purpose)
                .filter(VerificationToken::isUsable)                      // not used, not expired
                .orElseThrow(() -> new InvalidTokenException("This link is invalid or has expired"));
        t.markUsed();
        return t.getUserId();
    }
}
```

| Rule | Why |
| --- | --- |
| 256-bit random token from `SecureRandom` | Unguessable |
| Store only a hash | A database leak does not expose live tokens |
| Short expiry (15 to 60 minutes) and single use | Limits the window |
| Same response whether the email exists or not | No enumeration |
| Rate-limit per email and per IP | Stops email bombing |
| `Referrer-Policy: no-referrer` on the reset page | Token in URL not leaked to third-party resources |
| Revoke sessions and refresh tokens after reset | Evicts an attacker who had access |
| Notify the user of the change | Detects unauthorized resets |

### Reset

```java
@Transactional
public void resetPassword(String rawToken, String newPassword) {
    UUID userId = tokens.consume(rawToken, TokenPurpose.PASSWORD_RESET);
    AppUser user = users.findById(userId).orElseThrow();
    policy.validate(newPassword, user.getEmail(), user.getFirstName());
    user.changePassword(encoder.encode(newPassword));       // sets passwordChangedAt, clears lockout
    user.incrementTokenVersion();                            // invalidates outstanding access tokens (section 3.8)
    refreshTokens.revokeAllForUser(userId, "password-reset");
    outbox.add("shopsphere.user.events", passwordChangedEvent(user));
}
```

If the user has MFA enabled, the reset must not bypass it: require the second factor before setting the new password, or keep MFA enabled and require it at the next login.

### Key takeaways

- Random 256-bit, hashed, short-lived, single-use tokens.
- Identical responses for known and unknown emails; rate-limit requests.
- After a reset: revoke tokens and sessions, and notify the user.

---

## 2.4 Email Verification

**Learning objectives**

- Verify email ownership before activating accounts.
- Handle resends and email changes.

### Flow

The verification token is issued at registration (section 2.1) and emailed as a link. Verifying consumes it and activates the account:

```java
@PostMapping("/email/verify")
public ResponseEntity<Void> verify(@RequestBody @Valid VerifyEmailRequest req) {
    accounts.verifyEmail(req.token());
    return ResponseEntity.noContent().build();
}

@Transactional
public void verifyEmail(String rawToken) {
    UUID userId = tokens.consume(rawToken, TokenPurpose.EMAIL_VERIFICATION);
    AppUser user = users.findById(userId).orElseThrow();
    user.activate();                                          // PENDING_VERIFICATION → ACTIVE
    outbox.add("shopsphere.user.events", emailVerifiedEvent(user));
}
```

Use a `POST` from the verification page (the link opens a page that posts the token) rather than a `GET` that changes state: email security scanners follow links automatically and would "verify" or consume tokens.

### Resend

```java
@PostMapping("/email/verify/resend")
public ResponseEntity<Void> resend(@RequestBody @Valid ResendRequest req) {
    accounts.resendVerification(req.email());       // silently ignores unknown or already verified emails
    return ResponseEntity.accepted().build();
}
```

Rate-limit resends (for example 3 per hour per email).

### Policy choices

| Option | Trade-off |
| --- | --- |
| Block login until verified (ShopSphere) | Stronger; some sign-up drop-off |
| Allow login, restrict features (no checkout) until verified | Smoother; more states to handle |
| Expire unverified accounts after N days | Frees addresses claimed by typos or squatters |

### Key takeaways

- Activate accounts only after verifying email ownership with a single-use token.
- Use POST to consume tokens; scanners follow GET links.
- Rate-limit resends and decide how unverified accounts behave.

---

## 2.5 Account Activation and Deactivation

**Learning objectives**

- Model account lifecycle states.
- Deactivate accounts safely and handle deletion requests.

### Lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING_VERIFICATION : register
    PENDING_VERIFICATION --> ACTIVE : verify email
    PENDING_VERIFICATION --> [*] : expired (cleanup job)
    ACTIVE --> DEACTIVATED : user closes account / admin suspends
    DEACTIVATED --> ACTIVE : admin or user reactivates (within grace period)
    DEACTIVATED --> DELETED : grace period ends / erasure request
    DELETED --> [*]
```

| State | Can log in | Data |
| --- | --- | --- |
| `PENDING_VERIFICATION` | No | Kept for N days |
| `ACTIVE` | Yes | Normal |
| `DEACTIVATED` (suspended or self-closed) | No (`DisabledException`) | Kept during the grace period |
| `DELETED` | No | Personal data erased or anonymized; orders kept for legal retention with pseudonymous IDs |

### Deactivation

```java
@Transactional
@PreAuthorize("#userId == authentication.principal.id or hasAuthority('user:manage')")
public void deactivate(UUID userId, String reason, Authentication actor) {
    AppUser user = users.findById(userId).orElseThrow();
    user.deactivate(reason);
    user.incrementTokenVersion();                                // existing access tokens stop working
    refreshTokens.revokeAllForUser(userId, "account-deactivated");
    sessions.invalidateAll(userId);
    audit.record(AuditEvent.accountDeactivated(userId, actor, reason));
    outbox.add("shopsphere.user.events", accountDeactivatedEvent(user, reason));   // other services react
}
```

Self-service closure should require recent authentication (re-enter password or MFA, section 8.11). Other services consume `AccountDeactivated` to cancel subscriptions or hide reviews.

### Key takeaways

- Model the lifecycle explicitly and map states to `UserDetails` flags.
- Deactivation must revoke tokens and sessions immediately.
- Publish lifecycle events and handle erasure according to data protection law.

---

## 2.6 Account Lockout After Repeated Failed Login Attempts

**Learning objectives**

- Lock accounts after repeated failures without enabling denial of service.
- Drive lockout from authentication events.

### Strategy

| Approach | Pros | Cons |
| --- | --- | --- |
| Permanent lock after N failures | Simple | Attackers lock out anyone by guessing their email |
| **Temporary lock with growing duration** (ShopSphere) | Slows guessing; self-heals | Still annoying under targeted attack |
| Throttling / CAPTCHA after N failures | No hard lockout | Needs a CAPTCHA provider |
| Per-IP and per-account rate limits | Stops spraying (one password across many accounts) | Shared IPs (offices, mobile carriers) |

ShopSphere: 5 failures → lock 15 minutes; each subsequent lock doubles (max 24 hours); counter resets on success; plus IP rate limiting (section 9.2) and CAPTCHA after 3 failures from one IP.

### Event-driven implementation

```java
@Component
public class LoginAttemptListener {

    private final LoginAttemptService attempts;

    public LoginAttemptListener(LoginAttemptService attempts) { this.attempts = attempts; }

    @EventListener
    public void onFailure(AuthenticationFailureBadCredentialsEvent event) {
        attempts.recordFailure((String) event.getAuthentication().getPrincipal());
    }

    @EventListener
    public void onSuccess(AuthenticationSuccessEvent event) {
        if (event.getAuthentication().getPrincipal() instanceof ShopSphereUserDetails user) {
            attempts.recordSuccess(user.id());
        }
    }
}

@Service
public class LoginAttemptService {

    private static final int MAX_FAILURES = 5;
    private final AppUserRepository users;

    public LoginAttemptService(AppUserRepository users) { this.users = users; }

    @Transactional(propagation = Propagation.REQUIRES_NEW)      // record even though the login transaction failed
    public void recordFailure(String email) {
        users.findByEmailIgnoreCase(email).ifPresent(u -> {
            u.incrementFailedAttempts();
            if (u.getFailedLoginAttempts() % MAX_FAILURES == 0) {
                int lockNumber = u.getFailedLoginAttempts() / MAX_FAILURES;
                Duration lock = Duration.ofMinutes(15).multipliedBy(1L << Math.min(lockNumber - 1, 6));
                Duration capped = lock.compareTo(Duration.ofHours(24)) > 0 ? Duration.ofHours(24) : lock;
                u.lockUntil(Instant.now().plus(capped));
            }
        });
    }

    @Transactional
    public void recordSuccess(UUID userId) {
        users.resetFailedAttempts(userId);
    }
}
```

Because `isAccountNonLocked()` reads `lockedUntil`, the provider rejects locked accounts with `LockedException` **before** checking the password, so attackers learn nothing new while the lock lasts. Notify the user by email when their account locks, with a password reset link.

### Key takeaways

- Use temporary, escalating locks plus IP rate limiting rather than permanent locks.
- Drive counters from Spring Security's authentication events.
- Check lock status before the password, and notify users of lockouts.

---

## 2.7 Login History and Session Management

**Learning objectives**

- Record login events with device and location data.
- Let users see and revoke their sessions and devices.

### Login events

```java
@Entity
@Table(name = "login_event", indexes = @Index(columnList = "user_id, occurred_at"))
public class LoginEvent {
    @Id @GeneratedValue(strategy = GenerationType.UUID) private UUID id;
    private UUID userId;
    private String emailAttempted;
    @Enumerated(EnumType.STRING) private LoginOutcome outcome;    // SUCCESS, BAD_CREDENTIALS, LOCKED, MFA_FAILED
    private String ipAddress;
    private String userAgent;
    private String deviceLabel;           // "Chrome on macOS"
    private String country;               // from GeoIP
    private String authMethods;           // "pwd,otp"
    private Instant occurredAt;
}
```

Record from the same authentication events as lockout. Raise a **new-device alert** (email "New sign-in from Chrome on Windows in Berlin") when the device fingerprint or country is new for that user.

Client IP: behind proxies, configure `server.forward-headers-strategy=native` (or `framework`) and trust only your load balancer, so `X-Forwarded-For` cannot be spoofed by clients.

### Sessions and devices

With JWTs, a **session** is a refresh token family (section 3.8): one per device login.

```java
@GetMapping("/api/account/sessions")
public List<SessionView> mySessions(@AuthenticationPrincipal Jwt jwt) {
    return refreshTokens.activeFamilies(UUID.fromString(jwt.getSubject())).stream()
            .map(f -> new SessionView(f.familyId(), f.deviceLabel(), f.ipAddress(), f.createdAt(),
                    f.lastUsedAt(), f.familyId().toString().equals(jwt.getClaimAsString("sid"))))
            .toList();
}

@DeleteMapping("/api/account/sessions/{familyId}")
public ResponseEntity<Void> revoke(@PathVariable UUID familyId, @AuthenticationPrincipal Jwt jwt) {
    refreshTokens.revokeFamily(UUID.fromString(jwt.getSubject()), familyId, "user-revoked");
    return ResponseEntity.noContent().build();
}
```

The access token carries a `sid` claim with its family ID, so the UI marks the current session, and the deny list (section 3.10) can reject access tokens of revoked sessions immediately if needed.

For **server-side sessions** (web chains), Spring Session with Redis or JDBC stores sessions centrally; `FindByIndexNameSessionRepository` finds a user's sessions by principal name, and concurrent session control limits how many a user may have:

```java
http.sessionManagement(s -> s.maximumSessions(3).sessionRegistry(sessionRegistry()));
```

### Key takeaways

- Record every login attempt with outcome, IP, device and methods; alert on new devices.
- Expose sessions to users and let them revoke any device.
- Use refresh token families as sessions for JWT, Spring Session for server-side sessions.

---

## 2.8 Secure Logout and Token Invalidation

**Learning objectives**

- Implement logout for sessions and for JWTs.
- Understand what "logout" can and cannot do with stateless tokens.

### Session logout

```java
http.logout(logout -> logout
    .logoutUrl("/logout")                                   // POST with CSRF token
    .invalidateHttpSession(true)
    .clearAuthentication(true)
    .deleteCookies("SESSION")
    .addLogoutHandler(new HeaderWriterLogoutHandler(
        new ClearSiteDataHeaderWriter(ClearSiteDataHeaderWriter.Directive.COOKIES,
                                      ClearSiteDataHeaderWriter.Directive.STORAGE)))
    .logoutSuccessHandler(new HttpStatusReturningLogoutSuccessHandler(HttpStatus.NO_CONTENT)));
```

Logout must be a `POST` protected by CSRF; a `GET /logout` lets any site log users out.

### JWT logout

A JWT stays valid until it expires; the server cannot "delete" it from the client. Logout therefore:

```mermaid
flowchart LR
    L[POST /api/auth/logout] --> R1[Revoke the refresh token family]
    L --> R2["Deny-list the access token's jti<br/>until its exp (optional)"]
    L --> R3[Client deletes tokens]
    L --> R4["OIDC: end the IdP session<br/>(RP-initiated logout, section 6.11)"]
```

```java
@PostMapping("/logout")
public ResponseEntity<Void> logout(@AuthenticationPrincipal Jwt jwt) {
    refreshTokens.revokeFamily(UUID.fromString(jwt.getSubject()), UUID.fromString(jwt.getClaimAsString("sid")), "logout");
    denyList.add(jwt.getId(), jwt.getExpiresAt());                   // section 3.10
    return ResponseEntity.noContent().build();
}
```

| Logout scope | Mechanism |
| --- | --- |
| This device | Revoke this refresh token family (+ deny-list current access token) |
| All devices | Revoke all families + bump `tokenVersion` |
| SSO session at Keycloak | RP-initiated logout to the end-session endpoint; back-channel logout to other apps |

With short access token lifetimes (5 to 15 minutes), revoking the refresh token is often enough; add the deny list where immediate cutoff matters (admins, payments).

### Key takeaways

- Session logout: POST with CSRF, invalidate the session, clear cookies.
- JWT logout: revoke refresh tokens; deny-list access tokens when immediate effect is needed.
- With SSO, also end the identity provider session.

---

## 2.9 Change Password and Email Functionality

**Learning objectives**

- Require re-authentication for credential changes.
- Change email addresses safely with verification of the new address.

### Change password

```java
@PostMapping("/api/account/password")
public ResponseEntity<Void> changePassword(@AuthenticationPrincipal Jwt jwt,
                                           @Valid @RequestBody ChangePasswordRequest req) {
    accounts.changePassword(UUID.fromString(jwt.getSubject()), req.currentPassword(), req.newPassword(),
            UUID.fromString(jwt.getClaimAsString("sid")));
    return ResponseEntity.noContent().build();
}

@Transactional
public void changePassword(UUID userId, String current, String next, UUID currentSession) {
    AppUser user = users.findById(userId).orElseThrow();
    if (!encoder.matches(current, user.getPasswordHash())) {
        loginAttempts.recordFailure(user.getEmail());                 // counts toward lockout
        throw new BadCredentialsException("Current password is incorrect");
    }
    if (encoder.matches(next, user.getPasswordHash())) throw new WeakPasswordException(List.of("Choose a new password"));
    policy.validate(next, user.getEmail(), user.getFirstName());
    user.changePassword(encoder.encode(next));
    refreshTokens.revokeAllExcept(userId, currentSession, "password-changed");   // sign out other devices
    outbox.add("shopsphere.user.events", passwordChangedEvent(user));             // notification email
}
```

### Change email

```mermaid
sequenceDiagram
    participant U as User
    participant API as identity-service
    participant NEW as New address
    participant OLD as Old address
    U->>API: POST /api/account/email {newEmail, currentPassword}
    API->>API: re-authenticate, check newEmail not in use
    API->>NEW: verification link (token bound to newEmail)
    API->>OLD: "An email change was requested" + link to cancel
    U->>API: POST /api/account/email/confirm {token}
    API->>API: swap email, revoke other sessions
    API->>OLD: "Your email was changed" + recovery instructions
```

The email changes only after the new address is verified; until then, the old one stays valid. Notifying the old address gives the real owner a chance to react if an attacker initiated the change. Keep the old address as a recovery contact for a period (for example 30 days).

### Key takeaways

- Require the current password (or step-up MFA) to change credentials.
- Sign out other devices after a password change.
- Change email only after verifying the new address, and notify the old one.

---

## Part 2 exercises

1. Write an integration test proving `/register` returns the same status and similar timing for new and existing emails.
2. Add a scheduled job that deletes unverified accounts older than 7 days.
3. Implement the new-device alert by comparing the user agent family and country with the last 20 successful logins.
4. Make password reset require TOTP for users with MFA enabled.

---

# Part 3: JWT Authentication

ShopSphere's `identity-service` issues signed JWT access tokens and opaque refresh tokens. Every other service validates access tokens as an **OAuth 2.0 resource server**, using Spring Security's built-in JWT support, so no service writes token-parsing code by hand.

```mermaid
flowchart LR
    C[Client] -->|"1 login"| IAM[identity-service]
    IAM -->|"2 access JWT (15 min)<br/>+ refresh token (opaque, 14 days)"| C
    C -->|"3 Bearer access JWT"| OS[Order Service]
    OS -->|"4 fetch public keys once<br/>GET /.well-known/jwks.json"| IAM
    OS -->|"5 verify signature + claims locally"| OS
    C -->|"6 refresh before expiry"| IAM
```

## 3.1 Understanding JSON Web Tokens

**Learning objectives**

- Explain what a JWT is and what problem it solves.
- Distinguish JWS, JWE and JWK.
- Know when JWTs are a poor choice.

### What a JWT is

A **JSON Web Token** (RFC 7519) is a compact, URL-safe string carrying **claims** (statements about a subject) that are digitally signed (JWS, RFC 7515) or encrypted (JWE, RFC 7516). Any party holding the verification key can check that the claims were issued by the trusted issuer and have not been modified, **without calling the issuer**.

| Term | Meaning |
| --- | --- |
| JWT | The claims format |
| JWS | Signed JWT: readable by anyone, tamper-evident |
| JWE | Encrypted JWT: confidential |
| JWK / JWKS | JSON representation of keys / a set of keys, published by issuers for verification |
| JWA | Algorithm names (`RS256`, `ES256`, `HS256`, `EdDSA`) |

Most access tokens are **JWS**: signed, not encrypted. **Anyone can read the payload** with a Base64 decoder, so never put secrets or sensitive personal data in it.

### Self-contained vs reference tokens

| | Self-contained (JWT) | Reference (opaque) |
| --- | --- | --- |
| Validation | Local signature check | Call the issuer (introspection) or look up a store |
| Latency | None | Network call per request (cache helps) |
| Revocation | Hard until expiry | Immediate |
| Information leakage | Claims readable | Nothing readable |
| Good for | Access tokens between services | Refresh tokens, high-security APIs |

ShopSphere uses JWTs for short-lived access tokens and opaque tokens for refresh tokens.

### When not to use JWTs

- As **session replacement for a single web app**: a session cookie is simpler and revocable.
- With **long lifetimes**: a stolen token stays valid.
- When claims change often (permissions edited every minute): tokens carry stale data until they expire.

### Key takeaways

- A JWT is a signed (or encrypted) set of claims, verifiable without calling the issuer.
- Signed JWTs are readable by anyone: no secrets inside.
- Use short-lived JWT access tokens with revocable opaque refresh tokens.

---

## 3.2 JWT Structure: Header, Payload, Signature

**Learning objectives**

- Decode a JWT by hand.
- Know the registered claims and signing algorithms.
- Recognize classic JWT attacks.

### Three parts

```
eyJhbGciOiJSUzI1NiIsImtpZCI6IjIwMjYtMTIiLCJ0eXAiOiJKV1QifQ   ← header (Base64URL)
.
eyJpc3MiOiJodHRwczovL2lkLnNob3BzcGhlcmUuZXhhbXBsZSIsInN1YiI6Ij...   ← payload (Base64URL)
.
kM3c8q_1Vw...                                                ← signature over "header.payload"
```

```mermaid
flowchart LR
    H["Header<br/>{alg, kid, typ}"] --> B1[Base64URL]
    P["Payload<br/>{iss, sub, aud, exp, ...}"] --> B2[Base64URL]
    B1 --> SI["signing input =<br/>header + '.' + payload"]
    B2 --> SI
    SI --> SIG["Signature = sign(signing input, private key)"]
    SIG --> B3[Base64URL]
    B1 & B2 & B3 --> JWT["header.payload.signature"]
```

**Header**

```json
{ "alg": "RS256", "kid": "2026-12", "typ": "JWT" }
```

**Payload (ShopSphere access token)**

```json
{
  "iss": "https://id.shopsphere.example",
  "sub": "8f14e45f-ceea-467a-9d4e-1f0c2b3a7d11",
  "aud": ["shopsphere-api"],
  "iat": 1765353600,
  "nbf": 1765353600,
  "exp": 1765354500,
  "jti": "b0a4f1d2-6f0e-4c35-9a50-0c1c8f3c9e77",
  "sid": "3c9d2a7e-55b1-4f2b-8d0e-2a9b6f6d1e04",
  "email": "alice@example.com",
  "email_verified": true,
  "roles": ["CUSTOMER"],
  "scope": "openid profile orders:read orders:write",
  "amr": ["pwd", "otp"],
  "tv": 3
}
```

### Registered claims

| Claim | Meaning | Validated by ShopSphere |
| --- | --- | --- |
| `iss` | Issuer | Must equal the configured issuer |
| `sub` | Subject: stable user ID (not the email, which can change) | Used as principal name |
| `aud` | Intended audience(s) | Must contain `shopsphere-api` |
| `exp` | Expiry (seconds since epoch) | Must be in the future (with small clock skew) |
| `nbf` | Not before | Must be in the past |
| `iat` | Issued at | Informational; used for "issued before password change" checks |
| `jti` | Unique token ID | Used for deny-listing |

Custom claims (`sid`, `roles`, `amr`, `tv`) are covered in section 3.5.

### Signing algorithms

| Algorithm | Type | Use |
| --- | --- | --- |
| `HS256` | HMAC with a shared secret | Only when issuer and verifier are the same service; every verifier could also forge tokens |
| `RS256` | RSA signature (2048+ bit keys) | Widely supported default for issuers with many verifiers |
| `ES256` | ECDSA P-256 | Smaller keys and signatures than RSA |
| `EdDSA` (Ed25519) | Edwards curve | Modern and fast; check library and IdP support |

ShopSphere uses **RS256**: only `identity-service` holds the private key; every service verifies with the public key.

### Classic attacks

| Attack | How | Defense |
| --- | --- | --- |
| `alg: none` | Attacker strips the signature and sets `alg` to `none` | Never accept `none`; Spring's decoders require the configured algorithm |
| Algorithm confusion | Change RS256 to HS256 and sign with the **public** key as HMAC secret | Pin the expected algorithm and key type; don't let the token choose |
| `kid` injection | Malicious `kid` (path traversal, SQL) used to fetch keys | Resolve `kid` only against your JWKS |
| `jku`/`x5u` header abuse | Token points to an attacker's key set | Ignore token-supplied key URLs |
| Missing `aud` check | A token for another service is accepted | Validate audience |
| Long-lived tokens | Stolen token works for days | 5 to 15 minute access tokens |

### Key takeaways

- A JWT is `base64url(header).base64url(payload).base64url(signature)`.
- Validate `iss`, `aud`, `exp`, `nbf` and the algorithm; use `sub` as the identity.
- Use asymmetric signatures (RS256/ES256) when several services verify tokens.

---

## 3.3 Generating and Validating JWTs

**Learning objectives**

- Issue JWTs with Spring Security's `JwtEncoder`.
- Publish a JWKS endpoint and support key rotation.
- Validate tokens with `JwtDecoder` and custom validators.

### Dependencies

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-security-oauth2-resource-server</artifactId>   <!-- Boot 3: spring-boot-starter-oauth2-resource-server -->
</dependency>
```

The resource server starter brings `spring-security-oauth2-jose` (Nimbus JOSE + JWT), which provides both `NimbusJwtEncoder` and `NimbusJwtDecoder`. No third-party JWT library is needed.

### Keys

```java
@ConfigurationProperties("shopsphere.jwt")
public record JwtProperties(String issuer, String audience, Duration accessTokenTtl, Duration refreshTokenTtl,
                            Resource keystore, String keystorePassword, String activeKeyId) { }

@Configuration
@EnableConfigurationProperties(JwtProperties.class)
public class JwtKeyConfig {

    @Bean
    JWKSet jwkSet(JwtProperties props) throws Exception {
        KeyStore ks = KeyStore.getInstance("PKCS12");
        try (InputStream in = props.keystore().getInputStream()) {
            ks.load(in, props.keystorePassword().toCharArray());
        }
        List<JWK> keys = new ArrayList<>();
        for (String alias : Collections.list(ks.aliases())) {                // e.g. "2026-12" (active), "2026-06" (previous)
            RSAKey key = RSAKey.load(ks, alias, props.keystorePassword().toCharArray());
            keys.add(new RSAKey.Builder(key).keyID(alias).keyUse(KeyUse.SIGNATURE)
                    .algorithm(JWSAlgorithm.RS256).build());
        }
        return new JWKSet(keys);
    }

    @Bean
    JwtEncoder jwtEncoder(JWKSet jwkSet, JwtProperties props) {
        JWK active = jwkSet.getKeyByKeyId(props.activeKeyId());
        return new NimbusJwtEncoder(new ImmutableJWKSet<>(new JWKSet(active)));    // sign only with the active key
    }

    @Bean
    JwtDecoder jwtDecoder(JWKSet jwkSet, JwtProperties props, TokenVersionValidator tokenVersion,
                          DenyListValidator denyList) throws JOSEException {
        NimbusJwtDecoder decoder = NimbusJwtDecoder
                .withJwkSource(new ImmutableJWKSet<>(jwkSet.toPublicJWKSet()))     // any published key verifies
                .jwsAlgorithm(SignatureAlgorithm.RS256)
                .build();
        decoder.setJwtValidator(new DelegatingOAuth2TokenValidator<>(
                JwtValidators.createDefaultWithIssuer(props.issuer()),             // exp, nbf (60 s skew), iss
                new JwtClaimValidator<List<String>>(JwtClaimNames.AUD, aud -> aud != null && aud.contains(props.audience())),
                tokenVersion,
                denyList));
        return decoder;
    }
}
```

Keep the keystore in a secrets manager or mounted secret, never in the repository (section 9.7). In larger setups, keys live in a KMS or HSM and signing calls it.

### Publishing the JWKS

```java
@RestController
public class JwksController {

    private final JWKSet publicKeys;

    public JwksController(JWKSet jwkSet) { this.publicKeys = jwkSet.toPublicJWKSet(); }

    @GetMapping(value = "/.well-known/jwks.json", produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<Map<String, Object>> jwks() {
        return ResponseEntity.ok().cacheControl(CacheControl.maxAge(Duration.ofMinutes(10)).cachePublic())
                .body(publicKeys.toJSONObject());
    }
}
```

```json
{ "keys": [
  { "kty": "RSA", "kid": "2026-12", "use": "sig", "alg": "RS256", "n": "0vx7agoebGcQ...", "e": "AQAB" },
  { "kty": "RSA", "kid": "2026-06", "use": "sig", "alg": "RS256", "n": "xjlCRBqkOJF...", "e": "AQAB" }
] }
```

Permit `/.well-known/**` in the security configuration.

### Key rotation

```mermaid
gantt
    title Signing key rotation (every 6 months)
    dateFormat YYYY-MM-DD
    section Key 2026-06
    Signs tokens          :a1, 2026-06-01, 2026-12-01
    Verifies only (grace) :a2, 2026-12-01, 2026-12-08
    section Key 2026-12
    Published, not signing :b0, 2026-11-24, 2026-12-01
    Signs tokens          :b1, 2026-12-01, 2027-06-01
```

1. Add the new key to the JWKS a week before using it, so all verifiers have cached it.
2. Switch `activeKeyId`; new tokens get the new `kid`.
3. Keep the old key published for at least the longest token lifetime, then remove it.

Resource servers using a `jwk-set-uri` refetch the JWKS when they see an unknown `kid`, so rotation needs no redeploys.

### Generating a token

```java
@Service
public class AccessTokenIssuer {

    private final JwtEncoder encoder;
    private final JwtProperties props;
    private final Clock clock;

    // constructor omitted

    public IssuedToken issue(ShopSphereUserDetails user, UUID sessionId, List<String> amr, int tokenVersion) {
        Instant now = clock.instant();
        Instant exp = now.plus(props.accessTokenTtl());
        JwtClaimsSet claims = JwtClaimsSet.builder()
                .issuer(props.issuer())
                .subject(user.id().toString())
                .audience(List.of(props.audience()))
                .issuedAt(now)
                .notBefore(now)
                .expiresAt(exp)
                .id(UUID.randomUUID().toString())
                .claim("sid", sessionId.toString())
                .claim("email", user.email())
                .claim("email_verified", true)
                .claim("roles", user.roleNames())
                .claim("scope", String.join(" ", user.scopes()))
                .claim("amr", amr)
                .claim("tv", tokenVersion)
                .build();
        JwsHeader header = JwsHeader.with(SignatureAlgorithm.RS256).keyId(props.activeKeyId()).type("JWT").build();
        String value = encoder.encode(JwtEncoderParameters.from(header, claims)).getTokenValue();
        return new IssuedToken(value, exp);
    }
}
```

### Validating in other services

Other services never see the keystore; they only need the JWKS URL:

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://id.shopsphere.example     # validates iss; can discover jwks_uri via OIDC metadata
          jwk-set-uri: https://id.shopsphere.example/.well-known/jwks.json
          audiences: shopsphere-api
```

With only `jwk-set-uri`, add the issuer validator yourself; with `issuer-uri`, Boot validates `iss` and discovers keys from `/.well-known/openid-configuration` (Keycloak publishes it; for `identity-service` either publish minimal metadata or set both properties as above).

### Key takeaways

- `NimbusJwtEncoder` signs, `NimbusJwtDecoder` verifies; no extra JWT library needed.
- Publish public keys as a JWKS with `kid`s; rotate keys by publishing ahead and retiring after expiry.
- Validate issuer, audience, expiry and algorithm, plus your own claims through custom validators.

---

## 3.4 Access Tokens and Refresh Tokens

**Learning objectives**

- Explain the two-token model and choose lifetimes.
- Implement the token response and refresh endpoint.

### Two tokens

| | Access token | Refresh token |
| --- | --- | --- |
| Purpose | Call APIs | Get new access tokens |
| Format | JWT | Opaque random string |
| Sent to | Every API | Only `identity-service` (`/api/auth/refresh`) |
| Lifetime | 5 to 15 minutes (ShopSphere: 15) | Days to weeks (ShopSphere: 14 days sliding, 90 days absolute) |
| Stored server-side | No | Yes (hash), with family, device and expiry |
| Revocation | Expiry, deny list | Immediate |

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Order Service
    participant IAM as identity-service
    C->>API: GET /api/orders (access token, 14 min old)
    API-->>C: 200
    C->>API: GET /api/orders (access token, 16 min old)
    API-->>C: 401 invalid_token (expired)
    C->>IAM: POST /api/auth/refresh {refresh_token: RT1}
    IAM->>IAM: RT1 valid → mark used, issue RT2 (rotation)
    IAM-->>C: new access token + RT2
    C->>API: retry with new access token
    API-->>C: 200
```

Clients should refresh **proactively** shortly before `expires_in` elapses, and reactively on a 401 with `error="invalid_token"`, retrying the original request once.

### Refresh endpoint

```java
@PostMapping("/refresh")
public TokenResponse refresh(@Valid @RequestBody RefreshRequest req, HttpServletRequest http) {
    return tokens.refresh(req.refreshToken(), ClientInfo.from(http));     // rotation + reuse detection, section 3.8
}
```

The refresh endpoint is `permitAll()` (the refresh token itself is the credential) and must be rate-limited.

### Choosing lifetimes

| Risk profile | Access token | Refresh token |
| --- | --- | --- |
| Admin console | 5 min | 8 h absolute, no "remember me" |
| Customer web (via BFF) | 15 min | 14 days sliding |
| Mobile app | 15 min | 30 days sliding, 90 days absolute, rotated |
| Service-to-service (client credentials) | 5 to 15 min | None: request a new token |

### Key takeaways

- Short-lived JWT access tokens plus long-lived, server-stored, opaque refresh tokens.
- Refresh tokens go only to the issuer; rotate them on each use.
- Pick lifetimes by risk; admins get the shortest.

---

## 3.5 Custom JWT Claims

**Learning objectives**

- Decide what belongs in a token.
- Map custom claims to Spring Security authorities.

### What to put in tokens

| Include | Avoid |
| --- | --- |
| Stable user ID (`sub`) | Passwords, secrets, payment data |
| Roles or coarse scopes | Fine-grained permission lists that change often or are huge |
| `amr` / `acr` (how the user authenticated) | Personal data not needed by APIs (address, phone) |
| Tenant or organization ID | Data that must be current to the second |
| Session ID (`sid`), token version (`tv`) | Anything that bloats the header beyond ~4 KB |

**Roles in token, permissions resolved in services** is a common balance: roles change rarely; each service maps roles to its own permissions (section 4.3). ShopSphere puts `roles` and `scope` in the token.

### Mapping claims to authorities

```java
@Component
public class ShopSphereJwtAuthenticationConverter implements Converter<Jwt, AbstractAuthenticationToken> {

    private final JwtGrantedAuthoritiesConverter scopes = new JwtGrantedAuthoritiesConverter();   // scope → SCOPE_x
    private final RolePermissionMapper permissions;                                              // ROLE → permissions

    public ShopSphereJwtAuthenticationConverter(RolePermissionMapper permissions) { this.permissions = permissions; }

    @Override
    public AbstractAuthenticationToken convert(Jwt jwt) {
        Set<GrantedAuthority> authorities = new HashSet<>(scopes.convert(jwt));
        List<String> roles = Optional.ofNullable(jwt.getClaimAsStringList("roles")).orElse(List.of());
        roles.forEach(r -> authorities.add(new SimpleGrantedAuthority("ROLE_" + r)));
        authorities.addAll(permissions.permissionsFor(roles));                                   // e.g. "order:read"
        List<String> amr = Optional.ofNullable(jwt.getClaimAsStringList("amr")).orElse(List.of());
        if (amr.contains("otp")) authorities.add(new SimpleGrantedAuthority("AMR_otp"));          // used for step-up rules
        return new JwtAuthenticationToken(jwt, authorities, jwt.getSubject());
    }
}
```

```java
.oauth2ResourceServer(rs -> rs.jwt(jwt -> jwt.jwtAuthenticationConverter(shopSphereJwtAuthenticationConverter)))
```

Inside controllers:

```java
@GetMapping("/api/account/me")
public MeResponse me(@AuthenticationPrincipal Jwt jwt) {
    return new MeResponse(jwt.getSubject(), jwt.getClaimAsString("email"), jwt.getClaimAsStringList("roles"));
}
```

### Key takeaways

- Tokens carry identity, roles, session and authentication context, not secrets or bulky data.
- A `Converter<Jwt, AbstractAuthenticationToken>` maps claims to authorities.
- Resolve fine-grained permissions in services from roles.

---

## 3.6 JWT Authentication Filters

**Learning objectives**

- Understand how `BearerTokenAuthenticationFilter` works.
- See what a hand-written JWT filter does, and why you usually should not write one.

### The built-in filter

```mermaid
sequenceDiagram
    participant R as Request
    participant F as BearerTokenAuthenticationFilter
    participant BR as BearerTokenResolver
    participant P as JwtAuthenticationProvider
    participant D as JwtDecoder
    participant CV as JwtAuthenticationConverter
    R->>F: Authorization: Bearer eyJ...
    F->>BR: resolve token
    F->>P: authenticate(BearerTokenAuthenticationToken)
    P->>D: decode + validate (signature, exp, iss, aud, custom)
    D-->>P: Jwt
    P->>CV: convert(Jwt)
    CV-->>P: JwtAuthenticationToken(authorities)
    P-->>F: authenticated
    F->>F: SecurityContextHolder.setContext(...)
    Note over F: on failure → AuthenticationEntryPoint:<br/>401 WWW-Authenticate: Bearer error="invalid_token"
```

`oauth2ResourceServer(rs -> rs.jwt(...))` wires all of it. Customization points:

| Need | Hook |
| --- | --- |
| Token in a cookie or a custom header | `rs.bearerTokenResolver(...)` (`DefaultBearerTokenResolver` supports header, form and query parameter options) |
| Claim → authority mapping | `jwt.jwtAuthenticationConverter(...)` |
| Extra validation | `decoder.setJwtValidator(...)` |
| Several issuers | `JwtIssuerAuthenticationManagerResolver` |
| Error response | `rs.authenticationEntryPoint(...)` |

### A hand-written filter (for understanding)

Many tutorials write their own filter. This is what it amounts to:

```java
public class HandWrittenJwtFilter extends OncePerRequestFilter {

    private final JwtDecoder decoder;
    private final Converter<Jwt, AbstractAuthenticationToken> converter;

    public HandWrittenJwtFilter(JwtDecoder decoder, Converter<Jwt, AbstractAuthenticationToken> converter) {
        this.decoder = decoder;
        this.converter = converter;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {
        String header = req.getHeader(HttpHeaders.AUTHORIZATION);
        if (header == null || !header.startsWith("Bearer ")) {
            chain.doFilter(req, res);                                 // anonymous; authorization decides later
            return;
        }
        try {
            Jwt jwt = decoder.decode(header.substring(7));
            SecurityContext ctx = SecurityContextHolder.createEmptyContext();
            ctx.setAuthentication(converter.convert(jwt));
            SecurityContextHolder.setContext(ctx);
            chain.doFilter(req, res);
        } catch (JwtException ex) {
            SecurityContextHolder.clearContext();
            res.setHeader(HttpHeaders.WWW_AUTHENTICATE, "Bearer error=\"invalid_token\"");
            res.sendError(HttpServletResponse.SC_UNAUTHORIZED);
        }
    }
}
```

Compared with the built-in filter, hand-written versions commonly forget: the `WWW-Authenticate` format, clearing the context, authentication events, consistent entry points, multiple token locations, issuer resolution, and observability. **Use `oauth2ResourceServer`.** Write a filter only for non-standard credentials (and then prefer a custom `AuthenticationProvider` plus `AuthenticationFilter`, as in section 1.5).

### Key takeaways

- `BearerTokenAuthenticationFilter` resolves, validates and converts bearer tokens.
- Customize via resolver, converter, validators and entry point, not a new filter.
- Hand-written JWT filters re-implement the built-in one with more bugs.

---

## 3.7 Token Expiration and Renewal

**Learning objectives**

- Handle clock skew and expiry on servers and clients.
- Implement sliding and absolute session limits.

### Server side

- `JwtTimestampValidator` allows 60 seconds of clock skew by default; keep servers on NTP and don't widen it much.
- An expired token returns `401` with `WWW-Authenticate: Bearer error="invalid_token", error_description="Jwt expired at ..."`.

### Client renewal

```mermaid
flowchart TD
    REQ[API call] --> CHK{access token expires<br/>in < 60 s?}
    CHK -->|yes| REF[refresh first]
    CHK -->|no| CALL[call API]
    CALL --> R401{401 invalid_token?}
    R401 -->|yes, not retried yet| REF
    R401 -->|no| DONE[done]
    REF --> OK{refresh OK?}
    OK -->|yes| CALL
    OK -->|no| LOGIN[send user to login]
```

Serialize refreshes in the client: if several requests fail at once, only one should call `/refresh`, and the others wait for its result. Otherwise rotation (section 3.8) sees concurrent use of the same refresh token.

### Sliding vs absolute expiry

| Limit | Meaning | ShopSphere |
| --- | --- | --- |
| Sliding (idle) | Refresh token expires if unused for N days; each refresh extends it | 14 days |
| Absolute | Session ends N days after login regardless of activity | 90 days (customers), 8 hours (admins) |

```java
Instant sliding = now.plus(props.refreshTokenTtl());
Instant absolute = current.getFamilyExpiresAt();
RefreshToken next = RefreshToken.rotateFrom(current, sliding.isBefore(absolute) ? sliding : absolute);
```

Every refresh issues a new refresh token whose expiry is the earlier of "now + sliding window" and the family's absolute expiry.

### Key takeaways

- Allow small clock skew; return RFC 6750 errors for expired tokens.
- Clients refresh proactively, retry once on 401, and serialize concurrent refreshes.
- Combine sliding and absolute limits on refresh token families.

---

## 3.8 Refresh Token Rotation and Revocation

**Learning objectives**

- Implement rotation with reuse detection.
- Revoke single sessions or all of a user's tokens.

### Rotation with reuse detection

Each refresh token is **single use**. Using it returns a new one. If an old, already-used token is presented again, someone has a copy: revoke the whole **family** (all tokens descended from that login).

```mermaid
sequenceDiagram
    participant U as Legitimate client
    participant A as Attacker (stole RT1)
    participant IAM as identity-service
    U->>IAM: refresh RT1
    IAM-->>U: AT2 + RT2 (RT1 marked used)
    A->>IAM: refresh RT1 (reuse!)
    IAM->>IAM: RT1 already used → revoke family F
    IAM-->>A: 401 invalid_grant
    U->>IAM: refresh RT2
    IAM-->>U: 401 invalid_grant (family revoked) → user logs in again
```

### Schema

```sql
CREATE TABLE refresh_token (
    id               UUID PRIMARY KEY,
    family_id        UUID        NOT NULL,           -- = session ID ("sid")
    user_id          UUID        NOT NULL,
    token_hash       CHAR(64)    NOT NULL UNIQUE,    -- SHA-256 of the raw token
    issued_at        TIMESTAMPTZ NOT NULL,
    expires_at       TIMESTAMPTZ NOT NULL,
    family_expires_at TIMESTAMPTZ NOT NULL,          -- absolute limit
    used_at          TIMESTAMPTZ,
    revoked_at       TIMESTAMPTZ,
    revoked_reason   VARCHAR(64),
    device_label     VARCHAR(128),
    ip_address       VARCHAR(45)
);
CREATE INDEX refresh_token_family ON refresh_token (family_id);
CREATE INDEX refresh_token_user ON refresh_token (user_id) WHERE revoked_at IS NULL;
```

### Service

```java
@Service
public class TokenService {

    private static final Duration REUSE_GRACE = Duration.ofSeconds(10);   // tolerate a client's network retry
    private final RefreshTokenRepository refreshTokens;
    private final AppUserRepository users;
    private final AccessTokenIssuer accessTokens;
    private final JpaUserDetailsService userDetails;
    private final AuditLog audit;
    private final Clock clock;

    // constructor omitted

    @Transactional
    public TokenResponse issueTokens(ShopSphereUserDetails user, List<String> amr, ClientInfo client) {
        UUID familyId = UUID.randomUUID();
        Instant now = clock.instant();
        String raw = RandomTokens.urlSafe(32);
        refreshTokens.save(RefreshToken.first(familyId, user.id(), Sha256.hex(raw), now,
                now.plus(Duration.ofDays(14)), now.plus(Duration.ofDays(90)), client));
        int tv = users.tokenVersion(user.id());
        IssuedToken access = accessTokens.issue(user, familyId, amr, tv);
        return TokenResponse.of(access, raw);
    }

    @Transactional(noRollbackFor = InvalidGrantException.class)       // keep the family revocation on failure
    public TokenResponse refresh(String rawRefreshToken, ClientInfo client) {
        Instant now = clock.instant();
        RefreshToken current = refreshTokens.findByHashForUpdate(Sha256.hex(rawRefreshToken))
                .orElseThrow(() -> new InvalidGrantException("Unknown refresh token"));

        if (current.isRevoked() || current.isExpired(now)) {
            throw new InvalidGrantException("Refresh token expired or revoked");
        }
        if (current.isUsed()) {
            if (current.getUsedAt().plus(REUSE_GRACE).isAfter(now)) {
                throw new InvalidGrantException("Refresh already in progress");      // benign race; don't revoke
            }
            refreshTokens.revokeFamily(current.getFamilyId(), "reuse-detected");
            audit.record(AuditEvent.refreshTokenReuse(current.getUserId(), current.getFamilyId(), client));
            throw new InvalidGrantException("Refresh token reuse detected");
        }

        AppUser user = users.findById(current.getUserId()).orElseThrow();
        if (!user.canAuthenticate()) {                                    // deactivated or locked since login
            refreshTokens.revokeFamily(current.getFamilyId(), "account-status");
            throw new InvalidGrantException("Account not active");
        }

        current.markUsed(now);
        String raw = RandomTokens.urlSafe(32);
        Instant expiry = earliest(now.plus(Duration.ofDays(14)), current.getFamilyExpiresAt());
        refreshTokens.save(RefreshToken.next(current, Sha256.hex(raw), now, expiry, client));

        ShopSphereUserDetails details = (ShopSphereUserDetails) userDetails.loadUserByUsername(user.getEmail());
        IssuedToken access = accessTokens.issue(details, current.getFamilyId(), current.getAmr(), user.getTokenVersion());
        return TokenResponse.of(access, raw);
    }
}
```

Note that the refresh re-reads roles and status from the database: role changes take effect at the next refresh (within 15 minutes) without any revocation logic.

### Revocation scopes

| Action | Implementation |
| --- | --- |
| Log out one device | `revokeFamily(familyId)` |
| Log out other devices | `revokeAllExcept(userId, currentFamily)` |
| Log out everywhere / password reset / deactivation | `revokeAllForUser(userId)` + increment `token_version` |
| Suspected key compromise | Rotate signing keys, remove the old key from JWKS immediately, revoke all refresh tokens |

### Token version check (immediate invalidation of access tokens)

```java
@Component
public class TokenVersionValidator implements OAuth2TokenValidator<Jwt> {

    private final TokenVersionCache versions;           // userId → current version, cached ~30 s (Caffeine or Redis)

    public TokenVersionValidator(TokenVersionCache versions) { this.versions = versions; }

    @Override
    public OAuth2TokenValidatorResult validate(Jwt jwt) {
        Number tv = jwt.getClaim("tv");
        if (tv == null || tv.intValue() < versions.current(UUID.fromString(jwt.getSubject()))) {
            return OAuth2TokenValidatorResult.failure(new OAuth2Error("invalid_token", "Token has been revoked", null));
        }
        return OAuth2TokenValidatorResult.success();
    }
}
```

This adds a cached lookup per request, trading a little statelessness for "log out everywhere now". ShopSphere uses it in `identity-service` and Payment; other services rely on short expiry. To share the version across services, `identity-service` publishes `TokenVersionChanged` events (see the async messaging guide) that services cache.

### Key takeaways

- Rotate refresh tokens on every use; reuse of a used token revokes the whole family.
- Store only hashes; re-check account status and roles on refresh.
- Use a token version claim for immediate "log out everywhere".

---

## 3.9 Secure Token Storage and Transmission

**Learning objectives**

- Choose where clients store tokens.
- Transmit tokens safely.

### Browser storage options

| Location | XSS can steal it? | CSRF risk? | Verdict |
| --- | --- | --- | --- |
| `localStorage` / `sessionStorage` | **Yes** | No | Avoid for refresh tokens; risky for access tokens |
| JavaScript memory (variable) | Yes, while the page runs | No | Acceptable for short-lived access tokens; lost on reload |
| HttpOnly, Secure, SameSite cookie holding the token | No (not readable) | Yes: needs CSRF protection | Acceptable with CSRF defenses |
| **Backend-for-frontend (BFF)**: tokens stay on the server; browser has only a session cookie | Tokens never reach the browser | Yes: CSRF protection on the BFF | **Recommended** for SPAs |

```mermaid
flowchart LR
    B[Browser SPA] -->|"HttpOnly session cookie<br/>+ X-XSRF-TOKEN"| BFF["BFF (Spring Cloud Gateway<br/>+ OAuth2 client)"]
    BFF -->|"Bearer access token<br/>(token relay)"| API[ShopSphere APIs]
    BFF <-->|"authorization code + PKCE,<br/>refresh"| IDP[Keycloak]
```

Section 5.11 builds this BFF with Spring Cloud Gateway and `TokenRelay`.

### Refresh-token cookie for first-party apps (Track A)

If `identity-service` itself serves the SPA (same site), store the refresh token in a narrowly scoped cookie:

```java
ResponseCookie cookie = ResponseCookie.from("__Host-rt", rawRefreshToken)   // __Host- prefix: Secure, Path=/, no Domain
        .httpOnly(true)
        .secure(true)
        .sameSite("Strict")
        .path("/")
        .maxAge(Duration.ofDays(14))
        .build();
response.addHeader(HttpHeaders.SET_COOKIE, cookie.toString());
```

The access token is kept in memory by the SPA; the refresh endpoint reads the cookie and requires CSRF protection.

### Mobile and native apps

- Use the platform keystore: iOS Keychain, Android Keystore (EncryptedSharedPreferences / DataStore with Tink).
- Use the system browser for login (AppAuth libraries), never embedded web views that can capture passwords.
- Bind refresh tokens to the device where possible (DPoP, section 3.10).

### Transmission

| Rule | Why |
| --- | --- |
| HTTPS everywhere, HSTS | Tokens are bearer credentials: whoever has one can use it |
| Tokens in the `Authorization` header, not URLs | URLs end up in logs, history, `Referer` headers |
| Never log tokens | Mask `Authorization` headers and token fields in access logs and traces |
| `Cache-Control: no-store` on token responses | No caching by proxies or browsers |

### Key takeaways

- Keep tokens out of JavaScript-readable storage; prefer a BFF for SPAs.
- Use HttpOnly, Secure, SameSite cookies with CSRF protection when cookies carry tokens.
- Send tokens only over HTTPS in headers, and never log them.

---

## 3.10 Handling Expired, Invalid, and Compromised Tokens

**Learning objectives**

- Return correct errors for each token failure.
- Implement a deny list.
- Respond to token and key compromise; know sender-constrained tokens.

### Failure responses

| Situation | Response |
| --- | --- |
| No token on a protected endpoint | `401`, `WWW-Authenticate: Bearer` |
| Malformed, bad signature, wrong issuer/audience | `401`, `error="invalid_token"` |
| Expired | `401`, `error="invalid_token"`, description "Jwt expired" |
| Revoked (deny list, token version) | `401`, `error="invalid_token"` |
| Valid token, missing scope | `403`, `error="insufficient_scope"`, `scope="orders:write"` |
| Invalid refresh token | `400`/`401` with `{"error":"invalid_grant"}` (OAuth 2.0 token endpoint convention) |

Log the reason server-side (at debug for expired, at warn for signature failures, which may indicate tampering), but don't return details that help attackers.

### Deny list

```java
@Component
public class DenyListValidator implements OAuth2TokenValidator<Jwt> {

    private final StringRedisTemplate redis;

    public DenyListValidator(StringRedisTemplate redis) { this.redis = redis; }

    public void add(String jti, Instant expiresAt) {
        Duration ttl = Duration.between(Instant.now(), expiresAt);
        if (!ttl.isNegative()) redis.opsForValue().set("deny:" + jti, "1", ttl);   // entry disappears when the token would
    }

    @Override
    public OAuth2TokenValidatorResult validate(Jwt jwt) {
        if (Boolean.TRUE.equals(redis.hasKey("deny:" + jwt.getId()))) {
            return OAuth2TokenValidatorResult.failure(new OAuth2Error("invalid_token", "Token revoked", null));
        }
        return OAuth2TokenValidatorResult.success();
    }
}
```

Entries expire with the token, so the list stays small. The cost is a Redis lookup per request; with 15-minute tokens many systems skip it except for sensitive services.

### Compromise playbook

| Compromise | Response |
| --- | --- |
| One user's tokens stolen | Revoke all refresh tokens, bump token version, force password reset if credentials may be exposed, review login history |
| Refresh token reuse detected | Automatic family revocation (section 3.8); alert the user |
| Signing key leaked | Generate a new key, publish only it, revoke all refresh tokens; every user logs in again |
| Mass suspicion (breach) | All of the above, plus incident response and notification obligations |

### Sender-constrained tokens

Bearer tokens work for whoever holds them. **Sender-constrained** tokens are bound to a key the client must prove it has:

| Mechanism | How |
| --- | --- |
| **DPoP** (RFC 9449) | The client signs a proof JWT per request with its private key; the access token contains the key's thumbprint (`cnf.jkt`). Supported by Keycloak and Spring Security resource servers |
| **mTLS** (RFC 8705) | Tokens bound to the client's TLS certificate |

They make stolen tokens useless without the client's private key; consider them for high-value APIs (payments, admin).

### Key takeaways

- Return RFC 6750 errors: `invalid_token` (401) and `insufficient_scope` (403).
- A Redis deny list keyed by `jti` with TTL = remaining lifetime gives immediate revocation.
- Have a playbook for user, refresh token and signing key compromise; consider DPoP for high-value APIs.

---

## Part 3 exercises

1. Generate two RSA keys in a PKCS12 keystore with `keytool`, publish both, sign with one, then rotate without downtime.
2. Write a test that replays a used refresh token after 30 seconds and asserts the whole family is revoked.
3. Add a `DenyListValidator` only to Payment Service's decoder and measure the latency impact.
4. Decode a token at the command line (`cut -d. -f2 | base64 -d`) and list what an attacker learns from it.

---

# Part 4: Role-Based and Permission-Based Authorization

## 4.1 Role-Based Access Control (RBAC)

**Learning objectives**

- Define RBAC and its benefits and limits.
- Configure roles and role hierarchies in Spring Security.

### The model

RBAC assigns **permissions to roles** and **roles to users**. A user may do what any of their roles allows.

```mermaid
flowchart LR
    U1[Alice] --> R1[CUSTOMER]
    U2[Bob] --> R2[SELLER]
    U3[Carol] --> R3[SUPPORT]
    U4[Dan] --> R4[ADMIN]
    R1 --> P1[order:create]
    R1 --> P2[order:read:own]
    R2 --> P3[product:write:own]
    R3 --> P4[order:read:any]
    R3 --> P5[order:refund]
    R4 --> P6[user:manage]
```

### ShopSphere roles

| Role | Who | Highlights |
| --- | --- | --- |
| `CUSTOMER` | Shoppers | Place orders, read own orders, manage own account |
| `SELLER` | Marketplace sellers | Manage own products and stock |
| `SUPPORT` | Support agents | Read any order, issue refunds up to a limit |
| `ADMIN` | Platform administrators | Manage users, roles, configuration |
| `OPS` | Operations | Actuator and monitoring endpoints |

### Roles in Spring Security

A role is an authority with the `ROLE_` prefix: `hasRole("ADMIN")` checks `ROLE_ADMIN`; `hasAuthority("ROLE_ADMIN")` is equivalent.

### Role hierarchy

```java
@Bean
static RoleHierarchy roleHierarchy() {
    return RoleHierarchyImpl.withDefaultRolePrefix()
            .role("ADMIN").implies("SUPPORT")
            .role("SUPPORT").implies("CUSTOMER")
            .build();
}
```

With this bean, an admin passes `hasRole("SUPPORT")` and `hasRole("CUSTOMER")` checks, both in `authorizeHttpRequests` and method security (declare it `static` so it is available early to method security infrastructure).

### Limits of pure RBAC

| Limitation | Example | Remedy |
| --- | --- | --- |
| Role explosion | `SUPPORT_EU_READONLY`, `SUPPORT_US_REFUND`... | Permissions + attributes (4.11) |
| No data context | "Customers read **their own** orders" | Ownership checks (4.9) |
| Coarse code checks | `hasRole('ADMIN')` scattered in code; changing who may do what needs a deploy | Check permissions, not roles (4.2) |

### Key takeaways

- RBAC: users → roles → permissions; roles are `ROLE_`-prefixed authorities.
- Role hierarchies avoid repeating permissions for senior roles.
- RBAC alone can't express data ownership or context; combine it with permissions and rules.

---

## 4.2 Permission-Based Access Control

**Learning objectives**

- Check permissions instead of roles in code.
- Design permission names.

### Check permissions, assign roles

```java
// Brittle: who may refund is hard-coded
@PreAuthorize("hasAnyRole('SUPPORT', 'ADMIN')")

// Better: code asks for a capability; which roles grant it is data
@PreAuthorize("hasAuthority('order:refund')")
```

Then "let senior sellers refund their own orders" becomes a data change (grant `order:refund` to a role plus an ownership rule), not a code change.

### Naming convention

`<resource>:<action>[:<scope>]`

| Permission | Meaning |
| --- | --- |
| `order:create` | Place orders |
| `order:read:own` | Read own orders |
| `order:read:any` | Read all orders |
| `order:refund` | Refund orders |
| `product:write:own` | Edit own products |
| `product:write:any` | Edit any product |
| `user:read` / `user:manage` | View / manage user accounts |
| `role:manage` | Change role definitions |

OAuth 2.0 scopes (`orders:read`) are related but different: a scope limits what a **client application** may do on the user's behalf; permissions describe what the **user** may do. Effective access needs both (section 5.9).

### Key takeaways

- Code checks permissions; administrators assign roles that bundle permissions.
- Use a consistent `resource:action:scope` naming scheme.
- Scopes restrict clients; permissions restrict users.

---

## 4.3 Users, Roles, and Permissions Relationships

**Learning objectives**

- Model users, roles and permissions in the database.
- Load effective authorities efficiently.

### Schema

```sql
CREATE TABLE role (
    id          UUID PRIMARY KEY,
    name        VARCHAR(64) NOT NULL UNIQUE,         -- CUSTOMER, SELLER, SUPPORT, ADMIN
    description VARCHAR(255),
    system_role BOOLEAN NOT NULL DEFAULT FALSE       -- built-in roles cannot be deleted
);

CREATE TABLE permission (
    id          UUID PRIMARY KEY,
    name        VARCHAR(100) NOT NULL UNIQUE,        -- order:refund
    description VARCHAR(255)
);

CREATE TABLE role_permission (
    role_id       UUID REFERENCES role(id) ON DELETE CASCADE,
    permission_id UUID REFERENCES permission(id) ON DELETE CASCADE,
    PRIMARY KEY (role_id, permission_id)
);

CREATE TABLE user_role (
    user_id    UUID REFERENCES app_user(id) ON DELETE CASCADE,
    role_id    UUID REFERENCES role(id) ON DELETE CASCADE,
    granted_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    granted_by UUID,
    expires_at TIMESTAMPTZ,                          -- temporary elevation
    PRIMARY KEY (user_id, role_id)
);
```

### Effective authorities

```java
@Component
public class AuthorityMapper {

    public Set<GrantedAuthority> toAuthorities(Set<Role> roles) {
        Set<GrantedAuthority> result = new HashSet<>();
        for (Role role : roles) {
            if (role.isExpiredFor(Instant.now())) continue;
            result.add(new SimpleGrantedAuthority("ROLE_" + role.getName()));
            role.getPermissions().forEach(p -> result.add(new SimpleGrantedAuthority(p.getName())));
        }
        return result;
    }
}
```

### Where permissions are resolved

| Option | How | Trade-off |
| --- | --- | --- |
| Permissions in the token | `identity-service` writes `perms` into JWTs | No lookup; tokens grow; changes wait for refresh |
| **Roles in the token, permissions per service** (ShopSphere) | Each service maps roles to its permissions (config or cached table) | Small tokens; services own their permission model |
| Lookup per request | Ask an authorization service | Always current; latency and dependency |

ShopSphere services load a `role → permissions` map from configuration (`shopsphere.authz.roles.SUPPORT=order:read:any,order:refund`) or from `identity-service` at startup with periodic refresh; the `RolePermissionMapper` in section 3.5 uses it.

### Key takeaways

- Users ↔ roles ↔ permissions are many-to-many; record who granted what and when.
- Expand roles to `ROLE_` + permission authorities at authentication time.
- Decide deliberately where permissions are resolved: token, service, or lookup.

---

## 4.4 Custom Roles and Permissions

**Learning objectives**

- Let administrators create roles and assign permissions safely.
- Prevent privilege escalation.

### Admin API

```java
@RestController
@RequestMapping("/api/admin/roles")
@PreAuthorize("hasAuthority('role:manage')")
public class RoleAdminController {

    private final RoleAdminService roles;

    public RoleAdminController(RoleAdminService roles) { this.roles = roles; }

    @PostMapping
    public RoleView create(@Valid @RequestBody CreateRoleRequest req, Authentication actor) {
        return roles.create(req.name(), req.description(), req.permissions(), actor);
    }

    @PutMapping("/{roleId}/permissions")
    public RoleView setPermissions(@PathVariable UUID roleId, @RequestBody Set<String> permissions, Authentication actor) {
        return roles.setPermissions(roleId, permissions, actor);
    }

    @PostMapping("/assignments")
    public void assign(@Valid @RequestBody AssignRoleRequest req, Authentication actor) {
        roles.assign(req.userId(), req.roleId(), req.expiresAt(), actor);
    }
}
```

### Anti-escalation rules

```java
@Transactional
public RoleView setPermissions(UUID roleId, Set<String> requested, Authentication actor) {
    Set<String> actorPerms = actor.getAuthorities().stream().map(GrantedAuthority::getAuthority).collect(toSet());
    Set<String> notHeld = requested.stream().filter(p -> !actorPerms.contains(p)).collect(toSet());
    if (!notHeld.isEmpty()) {
        throw new AccessDeniedException("Cannot grant permissions you do not hold: " + notHeld);
    }
    Role role = roleRepo.findById(roleId).orElseThrow();
    if (role.isSystemRole() && !actorPerms.contains("role:manage:system")) {
        throw new AccessDeniedException("System roles require role:manage:system");
    }
    Set<String> before = role.permissionNames();
    role.setPermissions(permissionRepo.findAllByNameIn(requested));
    audit.record(AuditEvent.rolePermissionsChanged(roleId, before, requested, actor));
    events.publish(new RoleDefinitionChanged(roleId));             // services refresh their role→permission maps
    return RoleView.from(role);
}
```

| Rule | Prevents |
| --- | --- |
| You can grant only permissions you hold | Admins of a sub-area making themselves superusers |
| You cannot change your own roles | Self-elevation |
| System roles need an extra permission | Accidental damage to built-in roles |
| Sensitive grants need approval (four-eyes) | Insider abuse |
| Temporary elevation with `expires_at` | Standing privileges ("just-in-time" access) |
| Every change audited | Unaccountable changes |

### Key takeaways

- Roles and permissions can be managed at runtime through a protected admin API.
- Enforce anti-escalation rules: no granting what you don't hold, no self-assignment.
- Audit every change and propagate role definition changes to services.

---

## 4.5 Endpoint-Level Authorization

**Learning objectives**

- Express endpoint rules with permissions, scopes and custom managers.
- Combine URL rules with method security.

### Rules with permissions and scopes

```java
.authorizeHttpRequests(auth -> auth
    .requestMatchers(HttpMethod.GET, "/api/products/**").permitAll()
    .requestMatchers(HttpMethod.POST, "/api/orders").access(allOf(
            hasAuthority("order:create"), hasAuthority("SCOPE_orders:write")))
    .requestMatchers(HttpMethod.GET, "/api/orders/**").hasAnyAuthority("order:read:own", "order:read:any")
    .requestMatchers("/api/admin/**").access(allOf(hasRole("ADMIN"), hasAuthority("AMR_otp")))
    .anyRequest().authenticated())
```

with static imports from `AuthorityAuthorizationManager.hasAuthority`, `hasRole` and `AuthorizationManagers.allOf`.

### Layering

```mermaid
flowchart TB
    G["Gateway: authenticated? token valid? (coarse)"] --> U["URL rules in each service:<br/>right permission family? right scope?"]
    U --> M["Method security:<br/>this specific order? its owner? amount limit?"]
    M --> D["Data layer: queries filtered by owner / tenant"]
```

URL rules are fast, centralized and visible, but know nothing about which order is requested. Method security handles data-dependent decisions; query filtering prevents leaks in lists.

### Key takeaways

- Combine permission and scope checks in URL rules with `allOf`/`anyOf`.
- Use URL rules as a coarse outer layer and method security for data-dependent checks.
- Filter list queries by owner or tenant as the innermost layer.

---

## 4.6 Method-Level Security

**Learning objectives**

- Enable method security and know how it works.
- Know its proxy-related pitfalls.

### Enabling

```java
@Configuration
@EnableMethodSecurity(securedEnabled = true, jsr250Enabled = true)   // @PreAuthorize/@PostAuthorize on by default
public class MethodSecurityConfig { }
```

### How it works

```mermaid
sequenceDiagram
    participant C as Controller
    participant P as Spring AOP proxy
    participant I as AuthorizationManagerBeforeMethodInterceptor
    participant S as OrderService (target)
    C->>P: getOrder(42)
    P->>I: before invocation
    I->>I: evaluate @PreAuthorize with SecurityContext + arguments
    alt denied
        I-->>C: AuthorizationDeniedException (403)
    else granted
        I->>S: getOrder(42)
        S-->>P: Order
        P->>P: @PostAuthorize: evaluate with returnObject
        P-->>C: Order
    end
```

### Pitfalls

| Pitfall | Effect | Fix |
| --- | --- | --- |
| Calling a secured method from the same class (`this.getOrder()`) | Proxy bypassed: **no check** | Call through another bean, or move checks |
| Annotating `private` methods | Not intercepted | Only public methods on Spring beans |
| Securing only the controller while other entry points (listeners, schedulers) call the service | Unchecked paths | Secure the service layer |
| Methods called from Kafka listeners or `@Async` without a `SecurityContext` | Denied or anonymous | Propagate context deliberately, or authorize differently for system actors |

### Key takeaways

- `@EnableMethodSecurity` adds proxies that check annotations before and after calls.
- Self-invocation and non-public methods are not secured.
- Secure the service layer so every entry point is covered.

---

## 4.7 @PreAuthorize, @PostAuthorize, and @Secured

**Learning objectives**

- Use each annotation correctly, with SpEL expressions.
- Filter collections and mask values.

### The annotations

| Annotation | When | Expressions | Example |
| --- | --- | --- | --- |
| `@PreAuthorize` | Before the call | SpEL with arguments (`#id`) | `@PreAuthorize("hasAuthority('order:refund')")` |
| `@PostAuthorize` | After the call | SpEL with `returnObject` | `@PostAuthorize("returnObject.customerId == authentication.name")` |
| `@PreFilter` | Before; filters a collection argument | `filterObject` | `@PreFilter("filterObject.sellerId == authentication.name")` |
| `@PostFilter` | After; filters a returned collection | `filterObject` | `@PostFilter("filterObject.visibleTo(authentication)")` |
| `@Secured` | Before | Role/authority list only | `@Secured("ROLE_ADMIN")` |
| `@RolesAllowed` (JSR-250) | Before | Roles only | `@RolesAllowed("ADMIN")` |

### Examples in ShopSphere

```java
@Service
public class OrderQueryService {

    @PreAuthorize("hasAuthority('order:read:any') or @orderAuthz.isOwner(#orderId, authentication)")
    public OrderView getOrder(long orderId) { ... }

    @PostAuthorize("hasAuthority('order:read:any') or returnObject.customerId().toString() == authentication.name")
    public OrderView getOrderByNumber(String orderNumber) { ... }

    @PreAuthorize("hasAuthority('order:refund') and #amount <= @refundLimits.limitFor(authentication)")
    public Refund refund(long orderId, BigDecimal amount, String reason) { ... }

    @Secured("ROLE_ADMIN")
    public void purgeTestOrders() { ... }
}
```

`@PostFilter` loads everything, then discards; for large data sets filter in the query instead (section 4.9).

### Custom meta-annotations with templates

```java
@Target({ ElementType.METHOD, ElementType.TYPE })
@Retention(RetentionPolicy.RUNTIME)
@PreAuthorize("hasAuthority('{permission}')")
public @interface RequirePermission {
    String permission();
}

@Bean
static AnnotationTemplateExpressionDefaults templateDefaults() {
    return new AnnotationTemplateExpressionDefaults();
}

// usage
@RequirePermission(permission = "order:refund")
public Refund refund(long orderId, BigDecimal amount, String reason) { ... }
```

### Handling denials gracefully

Spring Security can mask values instead of failing the whole response:

```java
@Component
public class MaskEmailHandler implements MethodAuthorizationDeniedHandler {
    @Override
    public Object handleDeniedInvocation(MethodInvocation invocation, AuthorizationResult result) {
        return "***@***";                                           // returned instead of throwing 403
    }
}

@PreAuthorize("hasAuthority('user:read:pii')")
@HandleAuthorizationDenied(handlerClass = MaskEmailHandler.class)
public String getEmail(UUID userId) { ... }
```

Combined with `@AuthorizeReturnObject` on a method, the returned object is itself proxied, so `@PreAuthorize` annotations on its getters are enforced (and can be masked) field by field.

### Key takeaways

- `@PreAuthorize` and `@PostAuthorize` cover most needs with SpEL over arguments and results.
- `@Secured`/`@RolesAllowed` only check roles; prefer `@PreAuthorize` for flexibility.
- Use meta-annotations for readability and `@HandleAuthorizationDenied` to mask instead of fail.

---

## 4.8 Custom Authorization Rules

**Learning objectives**

- Write reusable authorization beans for SpEL.
- Implement a custom `AuthorizationManager`.

### Authorization beans

```java
@Component("orderAuthz")
public class OrderAuthorization {

    private final OrderOwnershipRepository ownership;

    public OrderAuthorization(OrderOwnershipRepository ownership) { this.ownership = ownership; }

    public boolean isOwner(long orderId, Authentication auth) {
        return ownership.findCustomerId(orderId)
                .map(owner -> owner.toString().equals(auth.getName()))
                .orElse(false);                                        // unknown order: deny (and 404 later)
    }
}
```

Keep beans small, side-effect free and fast (cache lookups if needed). Name them `*Authz` so they're easy to find.

### A custom `AuthorizationManager`

For rules used in `authorizeHttpRequests`, or reused across many methods:

```java
public final class BusinessHoursAuthorizationManager implements AuthorizationManager<RequestAuthorizationContext> {

    private final Clock clock;
    private final ZoneId zone;

    public BusinessHoursAuthorizationManager(Clock clock, ZoneId zone) { this.clock = clock; this.zone = zone; }

    @Override
    public AuthorizationResult authorize(Supplier<? extends Authentication> authentication,
                                         RequestAuthorizationContext context) {
        LocalTime now = LocalTime.now(clock.withZone(zone));
        boolean open = !now.isBefore(LocalTime.of(7, 0)) && now.isBefore(LocalTime.of(20, 0));
        return new AuthorizationDecision(open);
    }
}

// Support refunds only during business hours, for SUPPORT
.requestMatchers(HttpMethod.POST, "/api/orders/*/refund").access(allOf(
        hasAuthority("order:refund"),
        new BusinessHoursAuthorizationManager(clock, ZoneId.of("Europe/Berlin"))))
```

In Spring Security 7, `AuthorizationManager#authorize` returning `AuthorizationResult` is the method to implement (`check` was the earlier name).

### PermissionEvaluator for `hasPermission`

```java
@Component
public class ShopSpherePermissionEvaluator implements PermissionEvaluator {

    private final Map<String, DomainPermissionChecker> checkers;   // "Order" → OrderPermissionChecker

    public ShopSpherePermissionEvaluator(List<DomainPermissionChecker> list) {
        this.checkers = list.stream().collect(toMap(DomainPermissionChecker::type, c -> c));
    }

    @Override
    public boolean hasPermission(Authentication auth, Object target, Object permission) {
        return target != null && checkers.get(target.getClass().getSimpleName()).check(auth, target, (String) permission);
    }

    @Override
    public boolean hasPermission(Authentication auth, Serializable id, String type, Object permission) {
        return checkers.get(type).check(auth, id, (String) permission);
    }
}

// usage
@PreAuthorize("hasPermission(#orderId, 'Order', 'read')")
public OrderView getOrder(long orderId) { ... }
```

Register it with a `MethodSecurityExpressionHandler` bean (`DefaultMethodSecurityExpressionHandler#setPermissionEvaluator`).

### Key takeaways

- Put rule logic in named beans and call them from SpEL.
- Implement `AuthorizationManager` for reusable request or method rules.
- `PermissionEvaluator` offers a uniform `hasPermission(id, type, action)` vocabulary.

---

## 4.9 Ownership-Based Resource Access

**Learning objectives**

- Prevent insecure direct object references (IDOR).
- Enforce ownership in checks and in queries.

### The vulnerability

```http
GET /api/orders/1043     ← Alice's order, Alice's token: fine
GET /api/orders/1044     ← Bob's order, Alice's token: must be denied
```

Broken object-level authorization is the most common API vulnerability (OWASP API Security Top 10, API1). Authentication and role checks do not catch it; only an ownership check does.

### Three enforcement styles

| Style | Example |
| --- | --- |
| Check before loading | `@PreAuthorize("@orderAuthz.isOwner(#id, authentication)")` |
| Check after loading | `@PostAuthorize("returnObject.customerId().toString() == authentication.name")` |
| **Scope the query** | `findByIdAndCustomerId(id, currentUserId)` |

Query scoping is the most robust: there is no way to forget the check after the fact, and lists are naturally filtered.

```java
public interface OrderRepository extends JpaRepository<Order, Long> {

    Optional<Order> findByIdAndCustomerId(long id, UUID customerId);

    Page<Order> findByCustomerId(UUID customerId, Pageable pageable);
}

@Service
public class CustomerOrderService {

    private final OrderRepository orders;

    public CustomerOrderService(OrderRepository orders) { this.orders = orders; }

    public OrderView getMyOrder(long id, Authentication auth) {
        UUID me = UUID.fromString(auth.getName());
        return orders.findByIdAndCustomerId(id, me)
                .map(OrderView::from)
                .orElseThrow(() -> new OrderNotFoundException(id));     // 404, not 403: don't confirm existence
    }
}
```

Returning **404** for others' resources avoids revealing that an ID exists. Using random or non-sequential public IDs (UUIDs, order numbers) adds defense in depth, but **never replaces** the check.

### Sellers and delegated access

| Case | Rule |
| --- | --- |
| Seller edits a product | `product.sellerId == current seller` or `product:write:any` |
| Support reads an order | `order:read:any`, recorded in the audit log with a reason |
| Business accounts | Membership: user belongs to the organization that owns the order |

### Key takeaways

- Every endpoint taking an ID needs an ownership or permission check (IDOR).
- Prefer queries scoped by the current user; return 404 for others' resources.
- Unguessable IDs help but are not authorization.

---

## 4.10 Dynamic Authorization from the Database

**Learning objectives**

- Load endpoint-to-permission rules from the database.
- Cache and refresh them safely.

### When it helps

Sometimes operators must change which permission protects an endpoint without a deploy (for example in a multi-tenant admin product). Store rules as data:

```sql
CREATE TABLE endpoint_rule (
    id           UUID PRIMARY KEY,
    http_method  VARCHAR(10),               -- NULL = any
    path_pattern VARCHAR(255) NOT NULL,     -- /api/reports/**
    permission   VARCHAR(100) NOT NULL,     -- report:read
    priority     INT NOT NULL               -- lower = evaluated first
);
```

### Implementation

```java
@Component
public class DatabaseAuthorizationManager implements AuthorizationManager<RequestAuthorizationContext> {

    private final EndpointRuleCache rules;      // loaded at startup, refreshed on change events and every 5 min

    public DatabaseAuthorizationManager(EndpointRuleCache rules) { this.rules = rules; }

    @Override
    public AuthorizationResult authorize(Supplier<? extends Authentication> authentication,
                                         RequestAuthorizationContext ctx) {
        HttpServletRequest request = ctx.getRequest();
        Optional<String> required = rules.firstMatch(request.getMethod(), request.getRequestURI());
        if (required.isEmpty()) {
            return new AuthorizationDecision(false);                 // no rule: deny by default
        }
        Authentication auth = authentication.get();
        boolean granted = auth != null && auth.isAuthenticated()
                && auth.getAuthorities().stream().anyMatch(a -> a.getAuthority().equals(required.get()));
        return new AuthorizationDecision(granted);
    }
}

@Component
public class EndpointRuleCache {

    private final EndpointRuleRepository repo;
    private final PathPatternParser parser = PathPatternParser.defaultInstance;
    private volatile List<CompiledRule> compiled = List.of();

    public EndpointRuleCache(EndpointRuleRepository repo) { this.repo = repo; reload(); }

    @Scheduled(fixedDelay = 300_000)
    @EventListener(EndpointRulesChanged.class)
    public void reload() {
        compiled = repo.findAllByOrderByPriorityAsc().stream()
                .map(r -> new CompiledRule(r.getHttpMethod(), parser.parse(r.getPathPattern()), r.getPermission()))
                .toList();
    }

    public Optional<String> firstMatch(String method, String path) {
        PathContainer container = PathContainer.parsePath(path);
        return compiled.stream()
                .filter(r -> r.method() == null || r.method().equalsIgnoreCase(method))
                .filter(r -> r.pattern().matches(container))
                .map(CompiledRule::permission)
                .findFirst();
    }
}
```

```java
.authorizeHttpRequests(auth -> auth
    .requestMatchers("/api/auth/**", "/.well-known/**").permitAll()   // static rules for bootstrapping
    .anyRequest().access(databaseAuthorizationManager))
```

### Cautions

- Keep critical rules (authentication endpoints, admin APIs) in code, so a bad database row cannot open them.
- Deny when no rule matches; validate patterns on save.
- Treat rule changes like code changes: audited, reviewed, testable.
- Roles and permissions already come from the database (section 4.3); dynamic **endpoint rules** are an extra step that most applications do not need.

### Key takeaways

- An `AuthorizationManager` can evaluate rules loaded from the database.
- Cache compiled rules, refresh on change events, and deny when nothing matches.
- Keep bootstrap and critical rules in code.

---

## 4.11 Fine-Grained Access Control

**Learning objectives**

- Go beyond roles with attributes, relationships and policies.
- Know the tools: Spring Security ACL, policy engines and Keycloak Authorization Services.

### Models compared

| Model | Decision based on | Example | Tooling |
| --- | --- | --- | --- |
| RBAC | Roles | "Support can refund" | Spring Security authorities |
| Ownership | Resource owner | "Customers read their own orders" | Method security, scoped queries |
| **ABAC** (attribute-based) | Attributes of user, resource, action, environment | "Support in EU can refund EU orders under €500 during business hours" | SpEL beans, OPA, Cedar, Keycloak policies |
| **ReBAC** (relationship-based) | Relationship graph | "Members of the store's team can edit its products" | OpenFGA, SpiceDB (Zanzibar-style) |
| ACL | Per-object permission entries | "This user may read document 17" | Spring Security ACL module |

### ABAC in Spring

```java
@Component("refundAuthz")
public class RefundAuthorization {

    public boolean canRefund(Authentication auth, OrderView order, BigDecimal amount) {
        Jwt jwt = ((JwtAuthenticationToken) auth).getToken();
        String agentRegion = jwt.getClaimAsString("region");
        boolean hasPermission = auth.getAuthorities().stream().anyMatch(a -> a.getAuthority().equals("order:refund"));
        boolean sameRegion = order.region().equals(agentRegion);
        boolean underLimit = amount.compareTo(new BigDecimal("500.00")) <= 0
                || auth.getAuthorities().stream().anyMatch(a -> a.getAuthority().equals("order:refund:unlimited"));
        boolean notOwnOrder = !order.customerId().toString().equals(auth.getName());     // separation of duties
        return hasPermission && sameRegion && underLimit && notOwnOrder;
    }
}

@PreAuthorize("@refundAuthz.canRefund(authentication, @orderQueries.get(#orderId), #amount)")
public Refund refund(long orderId, BigDecimal amount, String reason) { ... }
```

### External policy engines

```mermaid
flowchart LR
    SVC[Order Service<br/>Policy Enforcement Point] -->|"subject, action, resource, context"| PDP["Policy Decision Point<br/>(OPA, Cedar, OpenFGA,<br/>Keycloak Authorization Services)"]
    PDP -->|permit / deny| SVC
    ADMIN[Policy authors] -->|"policies as code"| PDP
```

Centralized policies help when many services share complex rules and auditors need to read them. Costs: latency (mitigate with local sidecars and caching), another critical dependency, and policy-language learning. Keycloak includes Authorization Services (resources, scopes, policies, permissions) and recent versions add an AuthZEN evaluation API; section 6.5 touches on them.

### Choosing

Start with RBAC + permissions + ownership in code. Move specific complex domains to ABAC beans. Adopt a policy engine when rules are shared across many services, change frequently, or must be audited as artifacts.

### Key takeaways

- Fine-grained access combines roles with attributes, ownership and relationships.
- SpEL beans handle ABAC well inside a service.
- Policy engines centralize complex shared rules at the cost of latency and operations.

---

## Part 4 exercises

1. Replace every `hasRole` in Order Service with permission checks, and grant permissions via configuration.
2. Write a test proving a customer gets 404 (not 403 or 200) for another customer's order.
3. Implement `@RequirePermission` with templates and use it on three methods.
4. Add a separation-of-duties rule: support agents cannot refund orders they placed themselves.

---

# Part 5: OAuth 2.0 and OpenID Connect (OIDC)

## 5.1 Introduction to OAuth 2.0

**Learning objectives**

- Explain the problem OAuth 2.0 solves.
- Know the grant types, which are current, and what OAuth 2.1 changes.

### The problem: delegated access

Before OAuth, a third-party app that needed your data asked for your **password**. It got full, permanent access to everything, and you could revoke it only by changing your password.

OAuth 2.0 (RFC 6749) lets a user **grant an application limited access** to their resources, **without sharing their password**. The application receives an **access token** scoped to specific permissions and limited in time.

```mermaid
flowchart LR
    subgraph before["Before OAuth: password anti-pattern"]
        U1[User] -->|gives password| A1[Third-party app]
        A1 -->|logs in as user<br/>full access| S1[Service]
    end
    subgraph after["With OAuth 2.0"]
        U2[User] -->|"approves 'read orders'<br/>at the authorization server"| AS[Authorization server]
        AS -->|access token: orders:read, 15 min| A2[Third-party app]
        A2 -->|token| S2[Service API]
    end
```

### Grant types

| Grant | For | Status |
| --- | --- | --- |
| **Authorization code + PKCE** | Users logging in through web, SPA (via BFF), mobile and desktop apps | Recommended for all user-facing clients |
| **Client credentials** | Machine-to-machine, no user | Recommended |
| **Refresh token** | Getting new access tokens without user interaction | Recommended, with rotation for public clients |
| **Device authorization** (RFC 8628) | TVs, CLIs, devices without browsers | Recommended for those cases |
| Token exchange (RFC 8693) | Service-to-service delegation, impersonation | Advanced (section 10.10) |
| Implicit | Old SPA flow; tokens in URL fragments | **Deprecated**, removed in OAuth 2.1 |
| Resource owner password credentials | App collects the password | **Deprecated**, removed in OAuth 2.1 and from Spring Security 7's client |

### OAuth 2.1

OAuth 2.1 consolidates a decade of best practice: PKCE required for authorization code flows, implicit and password grants removed, exact redirect URI matching, refresh tokens sender-constrained or rotated for public clients, bearer tokens not in query strings. Configure your systems this way today regardless of the draft's status.

### Key takeaways

- OAuth 2.0 delegates limited, time-bound access without sharing passwords.
- Use authorization code + PKCE for users, client credentials for machines.
- Implicit and password grants are obsolete.

---

## 5.2 Authentication vs. Authorization in OAuth 2.0

**Learning objectives**

- Understand why OAuth 2.0 alone is not an authentication protocol.
- Recognize the "OAuth for login" pitfalls.

### OAuth is about authorization

An access token says: "the bearer may access these resources". It does **not** reliably say who the user is, or that they just logged in, or that the token was issued to **your** application.

| Pitfall | What goes wrong |
| --- | --- |
| Using an access token as proof of login | A malicious app obtains a token for its own users from the same provider and replays it to your app's login endpoint ("token substitution"); your app logs the attacker in as that user |
| Calling a provider's profile API to "log in" | Profile APIs differ per provider and give no standard audience, nonce or authentication time |
| Treating `sub` from different providers as one namespace | Collisions across providers |

### OIDC adds authentication

OpenID Connect (section 5.3) adds an **ID token**, a JWT **addressed to your client** (`aud` = your client ID), with a `nonce` you chose, the authentication time, and the methods used. Validating it proves the user authenticated at the provider, for your app, just now.

```mermaid
flowchart LR
    OA["OAuth 2.0<br/>access token: 'may call API'"] --> API[for resource servers]
    OIDC["OpenID Connect<br/>ID token: 'Alice logged in, for client X, at 10:02, with pwd+otp'"] --> APP[for the client application]
```

### Key takeaways

- Access tokens authorize API calls; they are not login proof for clients.
- Use OIDC ID tokens to authenticate users in your app.
- Validate the ID token's audience and nonce; never accept a raw access token as login.

---

## 5.3 Understanding OpenID Connect

**Learning objectives**

- Describe OIDC's additions: ID token, UserInfo, discovery, standard scopes and claims.
- Validate an ID token.

### What OIDC adds

| Feature | Description |
| --- | --- |
| `openid` scope | Turns an OAuth request into an OIDC authentication request |
| **ID token** | JWT about the authentication event, for the client |
| **UserInfo endpoint** | Returns profile claims for an access token |
| **Discovery** | `/.well-known/openid-configuration` lists endpoints, keys, supported features |
| Standard scopes | `profile`, `email`, `address`, `phone`, `offline_access` |
| Standard claims | `name`, `given_name`, `email`, `email_verified`, `locale`, `picture`, ... |
| Session management and logout | RP-initiated logout, front-channel and back-channel logout specifications |

### ID token

```json
{
  "iss": "https://id.shopsphere.example/realms/shopsphere",
  "sub": "f3b2c8e1-6a4d-4e2b-9f71-0c2d4a6b8e90",
  "aud": "shopsphere-web",
  "exp": 1765354200,
  "iat": 1765353900,
  "auth_time": 1765353890,
  "nonce": "n-0S6_WzA2Mj",
  "acr": "1",
  "amr": ["pwd", "otp"],
  "sid": "7b0c...",
  "email": "alice@example.com",
  "email_verified": true,
  "name": "Alice Jones"
}
```

**Validation** (Spring Security's `OidcIdTokenValidator` does this):

1. Signature with the issuer's JWKS.
2. `iss` matches the provider.
3. `aud` contains the client ID (`azp` if multiple audiences).
4. `exp` in the future, `iat` reasonable.
5. `nonce` equals the value sent in the authorization request.

### Discovery

```bash
curl -s https://id.shopsphere.example/realms/shopsphere/.well-known/openid-configuration | jq '{issuer, authorization_endpoint, token_endpoint, userinfo_endpoint, jwks_uri, end_session_endpoint}'
```

Spring Boot needs only `issuer-uri`; it reads everything else from discovery at startup.

### `acr` and `amr`

| Claim | Meaning | Use |
| --- | --- | --- |
| `amr` | Authentication methods used: `pwd`, `otp`, `hwk`, `mfa`... | Know whether MFA was used |
| `acr` | Authentication context class (assurance level), e.g. `"1"` password, `"2"` MFA | Request with `acr_values`; step-up (section 8.11) |

### Key takeaways

- OIDC = OAuth 2.0 + ID token + UserInfo + discovery + standard claims.
- Validate ID token signature, issuer, audience, expiry and nonce.
- `amr`/`acr` tell you how strongly the user authenticated.

---

## 5.4 OAuth 2.0 Roles

**Learning objectives**

- Name the four roles and map them to ShopSphere.
- Distinguish confidential and public clients.

### Roles

| Role | Definition | ShopSphere |
| --- | --- | --- |
| **Resource owner** | Entity that can grant access, usually the end user | A customer |
| **Client** | Application requesting access on the owner's behalf (or its own) | Web BFF, mobile app, partner system |
| **Authorization server** | Authenticates the owner, obtains consent, issues tokens | Keycloak (or Spring Authorization Server) |
| **Resource server** | Hosts protected APIs; accepts and validates access tokens | Order, Product, Payment services; the gateway |

```mermaid
sequenceDiagram
    participant RO as Resource owner (Alice)
    participant C as Client (ShopSphere web BFF)
    participant AS as Authorization server (Keycloak)
    participant RS as Resource server (Order Service)
    C->>RO: needs access
    RO->>AS: authenticates, grants consent
    AS->>C: authorization code → tokens
    C->>RS: request + access token
    RS->>RS: validate token (issuer, audience, scope)
    RS-->>C: protected resource
```

### Client types

| Type | Can keep a secret? | Examples | Authentication to token endpoint |
| --- | --- | --- | --- |
| **Confidential** | Yes (runs on a server) | BFF, backend services | `client_secret_basic`, `private_key_jwt` (stronger), mTLS |
| **Public** | No (code is on the user's device) | Mobile apps, SPAs without BFF, CLIs | None: PKCE protects the code |

### Key takeaways

- Four roles: resource owner, client, authorization server, resource server.
- Confidential clients authenticate with secrets or keys; public clients rely on PKCE.
- In ShopSphere, Keycloak is the authorization server and every service is a resource server.

---

## 5.5 Authorization Code Flow

**Learning objectives**

- Walk through each step of the authorization code flow with real HTTP.
- Explain `state`, redirect URI validation and the back-channel code exchange.

### The flow

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant C as Client (BFF)
    participant AS as Authorization server
    B->>C: GET /orders (not logged in)
    C-->>B: 302 to AS /authorize?response_type=code&client_id&redirect_uri&scope&state&nonce
    B->>AS: GET /authorize ...
    AS->>B: login page (+ MFA, consent)
    B->>AS: credentials
    AS-->>B: 302 to redirect_uri?code=SplxlOBe&state=xyz
    B->>C: GET /login/oauth2/code/keycloak?code&state
    C->>C: verify state matches the one stored in the session
    C->>AS: POST /token (back channel) code + redirect_uri + client authentication
    AS-->>C: access_token, refresh_token, id_token
    C->>C: validate ID token, create session
    C-->>B: 302 to /orders (session cookie)
```

### Authorization request

```http
GET /realms/shopsphere/protocol/openid-connect/auth?
    response_type=code
    &client_id=shopsphere-web
    &redirect_uri=https%3A%2F%2Fshop.example%2Flogin%2Foauth2%2Fcode%2Fkeycloak
    &scope=openid%20profile%20email%20orders%3Aread
    &state=af0ifjsldkj
    &nonce=n-0S6_WzA2Mj
    &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
    &code_challenge_method=S256 HTTP/1.1
Host: id.shopsphere.example
```

### Token request (back channel)

```http
POST /realms/shopsphere/protocol/openid-connect/token HTTP/1.1
Host: id.shopsphere.example
Authorization: Basic c2hvcHNwaGVyZS13ZWI6c2VjcmV0
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=SplxlOBeZQQYbYS6WxSbIA
&redirect_uri=https%3A%2F%2Fshop.example%2Flogin%2Foauth2%2Fcode%2Fkeycloak
&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIs...",
  "expires_in": 300,
  "refresh_token": "eyJhbGciOiJIUzUxMiIs...",
  "refresh_expires_in": 1800,
  "token_type": "Bearer",
  "id_token": "eyJhbGciOiJSUzI1NiIs...",
  "scope": "openid profile email orders:read"
}
```

### Security parameters

| Parameter | Prevents |
| --- | --- |
| `state` (random, bound to the session) | CSRF on the callback: an attacker logging you into their account |
| `nonce` | ID token replay |
| PKCE `code_verifier` | Authorization code interception and injection |
| Exact `redirect_uri` matching | Codes sent to attacker-controlled URLs |
| Short-lived, single-use codes | Code reuse |
| Back-channel token request | Tokens never pass through the browser |

Spring Security's OAuth2 client handles every parameter above automatically.

### Key takeaways

- The browser carries only the short-lived code; tokens come over the back channel.
- `state`, `nonce`, PKCE and exact redirect URIs each block a specific attack.
- Spring Security implements the whole flow with `oauth2Login()` or `oauth2Client()`.

---

## 5.6 Authorization Code Flow with PKCE

**Learning objectives**

- Explain how PKCE works and why it is required for every client.
- Generate a verifier and challenge.

### How PKCE works

**Proof Key for Code Exchange** (RFC 7636): the client creates a random secret per login and proves it owns it when redeeming the code.

```mermaid
sequenceDiagram
    participant C as Client
    participant AS as Authorization server
    C->>C: code_verifier = random 43-128 chars
    C->>C: code_challenge = BASE64URL(SHA256(code_verifier))
    C->>AS: /authorize ... code_challenge, code_challenge_method=S256
    AS->>AS: store challenge with the code
    AS-->>C: code (via redirect)
    C->>AS: /token code + code_verifier
    AS->>AS: SHA256(verifier) == stored challenge?
    AS-->>C: tokens (only if it matches)
```

An attacker who intercepts the code (a malicious app registered for the same custom URI scheme on mobile, a leaked log line) cannot redeem it without the verifier, which never left the client.

### Generating PKCE values

```java
public record Pkce(String verifier, String challenge) {

    private static final SecureRandom RANDOM = new SecureRandom();

    public static Pkce generate() throws NoSuchAlgorithmException {
        byte[] bytes = new byte[32];
        RANDOM.nextBytes(bytes);
        String verifier = Base64.getUrlEncoder().withoutPadding().encodeToString(bytes);
        byte[] digest = MessageDigest.getInstance("SHA-256").digest(verifier.getBytes(StandardCharsets.US_ASCII));
        String challenge = Base64.getUrlEncoder().withoutPadding().encodeToString(digest);
        return new Pkce(verifier, challenge);
    }
}
```

You rarely need this yourself: Spring Security's client adds PKCE automatically for public clients (no client secret) and can add it for confidential clients:

```java
@Bean
SecurityFilterChain web(HttpSecurity http, ClientRegistrationRepository registrations) throws Exception {
    DefaultOAuth2AuthorizationRequestResolver resolver =
            new DefaultOAuth2AuthorizationRequestResolver(registrations, "/oauth2/authorization");
    resolver.setAuthorizationRequestCustomizer(OAuth2AuthorizationRequestCustomizers.withPkce());
    http.oauth2Login(login -> login.authorizationEndpoint(ep -> ep.authorizationRequestResolver(resolver)));
    return http.build();
}
```

Newer Spring Security versions enable PKCE by default for confidential clients as well; configuring it explicitly is harmless. On the Keycloak side, require it per client (section 6.6).

### Key takeaways

- PKCE binds the authorization code to a per-login secret held by the client.
- Use `S256`, never `plain`.
- Require PKCE for all clients, confidential ones included.

---

## 5.7 Client Credentials Flow

**Learning objectives**

- Use client credentials for machine-to-machine calls.
- Configure Spring Security to obtain and cache these tokens.

### The flow

No user is involved: the client authenticates as itself and receives a token for its own permissions.

```mermaid
sequenceDiagram
    participant OS as Order Service (client)
    participant AS as Keycloak
    participant PS as Payment Service (resource server)
    OS->>AS: POST /token grant_type=client_credentials (client_id + secret / private_key_jwt)
    AS-->>OS: access_token (sub = service account, scope = payments:charge), 5 min
    OS->>PS: POST /api/payments (Bearer)
    PS->>PS: validate token, require SCOPE_payments:charge
    PS-->>OS: 201
    Note over OS: reuse the cached token until shortly before expiry
```

```bash
curl -s -X POST https://id.shopsphere.example/realms/shopsphere/protocol/openid-connect/token \
  -u order-service:${ORDER_SERVICE_SECRET} \
  -d grant_type=client_credentials \
  -d scope=payments:charge | jq .
```

### Spring configuration

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          payment-client:
            provider: keycloak
            client-id: order-service
            client-secret: ${ORDER_SERVICE_SECRET}
            authorization-grant-type: client_credentials
            scope: payments:charge
        provider:
          keycloak:
            issuer-uri: https://id.shopsphere.example/realms/shopsphere
```

```java
@Configuration
public class PaymentClientConfig {

    @Bean
    OAuth2AuthorizedClientManager authorizedClientManager(ClientRegistrationRepository registrations,
                                                          OAuth2AuthorizedClientService clients) {
        var manager = new AuthorizedClientServiceOAuth2AuthorizedClientManager(registrations, clients);   // works outside HTTP requests
        manager.setAuthorizedClientProvider(OAuth2AuthorizedClientProviderBuilder.builder().clientCredentials().build());
        return manager;
    }

    @Bean
    RestClient paymentRestClient(RestClient.Builder builder, OAuth2AuthorizedClientManager manager) {
        OAuth2ClientHttpRequestInterceptor interceptor = new OAuth2ClientHttpRequestInterceptor(manager);
        interceptor.setClientRegistrationIdResolver(request -> "payment-client");   // always this registration
        return builder.baseUrl("http://payment-service").requestInterceptor(interceptor).build();
    }
}
```

The interceptor obtains a token on first use, caches it, and fetches a new one when it is about to expire. Section 10.7 covers service-to-service design in depth.

### Key takeaways

- Client credentials authenticate a service as itself; there is no user and no refresh token.
- Use `AuthorizedClientServiceOAuth2AuthorizedClientManager` for background and service code.
- `OAuth2ClientHttpRequestInterceptor` adds and renews tokens for `RestClient` calls.

---

## 5.8 Refresh Token Flow

**Learning objectives**

- Use refresh tokens with an authorization server.
- Understand rotation, offline tokens and Spring's automatic refresh.

### Request

```http
POST /realms/shopsphere/protocol/openid-connect/token
Content-Type: application/x-www-form-urlencoded
Authorization: Basic <client credentials>   ← confidential clients only

grant_type=refresh_token&refresh_token=eyJhbGciOiJIUzUxMiIs...&scope=openid
```

The response contains a new access token and, when rotation is enabled, a new refresh token; the old one becomes invalid.

### Policies

| Policy | Purpose |
| --- | --- |
| Rotation + reuse detection | Detect stolen refresh tokens (same idea as section 3.8) |
| Bound to the client | A refresh token works only for the client it was issued to |
| Idle and maximum lifetimes | Tie refresh tokens to the SSO session (Keycloak: SSO Session Idle / Max) |
| `offline_access` scope | Long-lived "offline" tokens that survive the SSO session (for apps that sync in the background); use sparingly |
| Revocation endpoint (RFC 7009) | Clients revoke tokens on logout |

### Spring does it for you

For `oauth2Login` and `oauth2Client`, the `OAuth2AuthorizedClientManager` refreshes access tokens automatically when they are expired (with a default one-minute clock skew) if a refresh token exists, as long as the refresh provider is enabled (it is in Boot's default manager). In the BFF (section 5.11), `TokenRelay` triggers it on every proxied request.

### Key takeaways

- The refresh grant exchanges a refresh token for new tokens without user interaction.
- Rotate refresh tokens and bind them to the client and session.
- Spring's authorized client manager refreshes tokens transparently.

---

## 5.9 ID Tokens, Access Tokens, and Scopes

**Learning objectives**

- Know which token goes where.
- Understand how scopes and user permissions combine.

### Which token for what

| | ID token | Access token | Refresh token |
| --- | --- | --- | --- |
| Defined by | OIDC | OAuth 2.0 | OAuth 2.0 |
| Audience | The client | Resource servers (APIs) | The authorization server |
| Format | Always JWT | JWT or opaque | Usually opaque |
| Used for | Establishing the user's session in the client | Calling APIs | Getting new tokens |
| Send to APIs? | **Never** | Yes | **Never** |

```mermaid
flowchart LR
    AS[Keycloak] -->|ID token| CLIENT[Web BFF: who logged in]
    AS -->|access token| CLIENT
    CLIENT -->|access token only| API[Order Service]
    AS -->|refresh token| CLIENT
    CLIENT -->|refresh token only| AS
```

### Scopes vs user permissions

The effective right to perform an action is the **intersection** of what the client was granted and what the user may do:

| Client scope | User permission | Result |
| --- | --- | --- |
| `orders:write` | `order:refund` (support agent) | Partner app with only `orders:read` **cannot** refund, even for a support agent |
| `orders:read` | `order:read:own` | Read own orders only |

```java
@PreAuthorize("hasAuthority('SCOPE_orders:write') and hasAuthority('order:refund')")
public Refund refund(long orderId, BigDecimal amount, String reason) { ... }
```

### Key takeaways

- ID tokens are for clients, access tokens for APIs, refresh tokens for the authorization server.
- Never send ID tokens to APIs as access tokens.
- Authorize API calls on scopes **and** user permissions.

---

## 5.10 OAuth 2.0 Scopes and Consent

**Learning objectives**

- Design a scope vocabulary.
- Configure consent for first-party and third-party clients.

### Designing scopes

| Guideline | Example |
| --- | --- |
| Scopes describe API capabilities, not roles | `orders:read`, `orders:write`, `payments:charge` |
| Coarse enough to understand on a consent screen | "Read your order history" |
| Separate read and write | `catalog:read`, `catalog:write` |
| Avoid one scope that does everything | No `shopsphere:all` for third parties |
| Map scopes to `SCOPE_` authorities in resource servers | Spring does this by default from the `scope`/`scp` claim |

### Consent

```mermaid
flowchart TD
    REQ[Authorization request with scopes] --> FP{First-party client?}
    FP -->|"yes (ShopSphere web, mobile)"| SKIP[No consent screen]
    FP -->|"no (partner app)"| CONSENT["Consent screen:<br/>'PartnerAnalytics wants to read your orders'"]
    CONSENT -->|approve| STORE[Store grant, skip next time]
    CONSENT -->|deny| ERR[access_denied to client]
```

| Practice | Why |
| --- | --- |
| Skip consent for first-party clients | Users already trust the brand's own apps |
| Require consent for third-party clients | Users decide what partners may access |
| Incremental consent: request scopes when needed | Higher approval rates; least privilege |
| Let users review and revoke grants | Keycloak's account console lists applications and their grants |

In Keycloak, consent is a per-client setting ("Consent required"), and each client scope has a consent text.

### Key takeaways

- Scopes name API capabilities and appear on consent screens.
- First-party clients skip consent; third-party clients require it.
- Request scopes incrementally and let users revoke grants.

---

## 5.11 Spring Security OAuth2 Client

**Learning objectives**

- Configure client registrations and providers.
- Use authorized clients to call APIs.
- Build the backend-for-frontend (BFF) pattern.

### Dependency and registration

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-security-oauth2-client</artifactId>   <!-- Boot 3: spring-boot-starter-oauth2-client -->
</dependency>
```

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          keycloak:
            client-id: shopsphere-web
            client-secret: ${SHOPSPHERE_WEB_SECRET}
            authorization-grant-type: authorization_code
            redirect-uri: "{baseUrl}/login/oauth2/code/{registrationId}"
            scope: openid, profile, email, orders:read, orders:write
        provider:
          keycloak:
            issuer-uri: https://id.shopsphere.example/realms/shopsphere
            user-name-attribute: preferred_username
```

### Core types

| Type | Role |
| --- | --- |
| `ClientRegistration` / `ClientRegistrationRepository` | Client settings per provider |
| `OAuth2AuthorizedClient` | Tokens obtained for a user (or service) and a registration |
| `OAuth2AuthorizedClientRepository` / `Service` | Where authorized clients are stored (session, memory, JDBC) |
| `OAuth2AuthorizedClientManager` | Obtains, refreshes and stores tokens |
| `OAuth2ClientHttpRequestInterceptor` | Adds tokens to `RestClient` requests |

### Calling an API as the logged-in user

```java
@Bean
RestClient ordersClient(RestClient.Builder builder, OAuth2AuthorizedClientManager manager) {
    return builder.baseUrl("https://api.shopsphere.example")
            .requestInterceptor(new OAuth2ClientHttpRequestInterceptor(manager))
            .build();
}

// in a controller, during a request from a logged-in user
List<OrderView> orders = ordersClient.get().uri("/api/orders")
        .attributes(RequestAttributeClientRegistrationIdResolver.clientRegistrationId("keycloak"))
        .retrieve()
        .body(new ParameterizedTypeReference<>() { });
```

### The BFF pattern

```mermaid
sequenceDiagram
    participant SPA as Browser SPA
    participant BFF as BFF (Gateway + oauth2Login)
    participant KC as Keycloak
    participant API as ShopSphere APIs
    SPA->>BFF: GET /api/orders (no session)
    BFF-->>SPA: 401 (SPA then navigates to /oauth2/authorization/keycloak)
    SPA->>BFF: top-level navigation to login
    BFF->>KC: authorization code + PKCE
    KC-->>BFF: tokens (kept in server-side session)
    BFF-->>SPA: HttpOnly SESSION cookie + XSRF-TOKEN cookie
    SPA->>BFF: GET /api/orders (cookie + X-XSRF-TOKEN)
    BFF->>API: GET /api/orders (Bearer access token via TokenRelay)
    API-->>BFF: 200
    BFF-->>SPA: 200
```

```yaml
# BFF on Spring Cloud Gateway (reactive)
spring:
  cloud:
    gateway:
      server:
        webflux:
          default-filters:
            - TokenRelay=
            - SaveSession
          routes:
            - id: orders
              uri: lb://order-service
              predicates: [ Path=/api/orders/** ]
```

```java
@Bean
SecurityWebFilterChain bff(ServerHttpSecurity http) {
    return http
        .authorizeExchange(ex -> ex
            .pathMatchers("/", "/assets/**", "/login/**", "/oauth2/**").permitAll()
            .anyExchange().authenticated())
        .oauth2Login(Customizer.withDefaults())
        .oauth2Client(Customizer.withDefaults())
        .csrf(csrf -> csrf.csrfTokenRepository(CookieServerCsrfTokenRepository.withHttpOnlyFalse()))
        .exceptionHandling(ex -> ex.authenticationEntryPoint(new HttpStatusServerEntryPoint(HttpStatus.UNAUTHORIZED)))
        .logout(logout -> logout.logoutSuccessHandler(oidcLogoutSuccessHandler()))
        .build();
}
```

Store sessions in Redis with Spring Session so the BFF scales horizontally. The API gateway guide covers gateway setup in depth.

### Key takeaways

- Registrations and providers come from `spring.security.oauth2.client.*`; `issuer-uri` drives discovery.
- `OAuth2AuthorizedClientManager` + `OAuth2ClientHttpRequestInterceptor` call APIs with fresh tokens.
- The BFF keeps tokens server-side and gives browsers only HttpOnly cookies.

---

## 5.12 Spring Security OAuth2 Resource Server

**Learning objectives**

- Configure JWT and opaque token validation.
- Support multiple issuers.

### JWT resource server

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://id.shopsphere.example/realms/shopsphere
          audiences: shopsphere-api
```

```java
@Bean
SecurityFilterChain api(HttpSecurity http, Converter<Jwt, AbstractAuthenticationToken> converter) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers(HttpMethod.GET, "/api/products/**").permitAll()
            .anyRequest().authenticated())
        .oauth2ResourceServer(rs -> rs.jwt(jwt -> jwt.jwtAuthenticationConverter(converter)))
        .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .csrf(AbstractHttpConfigurer::disable);
    return http.build();
}
```

At startup, `issuer-uri` triggers discovery (the authorization server must be reachable; for faster, decoupled startup, also set `jwk-set-uri`, and Boot validates the issuer lazily).

### Opaque tokens (introspection)

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        opaquetoken:
          introspection-uri: https://id.shopsphere.example/realms/shopsphere/protocol/openid-connect/token/introspect
          client-id: order-service
          client-secret: ${ORDER_SERVICE_SECRET}
```

```java
.oauth2ResourceServer(rs -> rs.opaqueToken(Customizer.withDefaults()))
```

Each request calls the introspection endpoint (cache results briefly). Use it when tokens must be revocable instantly or must not be readable by clients.

### Multiple issuers

```java
JwtIssuerAuthenticationManagerResolver resolver = JwtIssuerAuthenticationManagerResolver
        .fromTrustedIssuers("https://id.shopsphere.example/realms/shopsphere",
                            "https://id.shopsphere.example/realms/partners");
http.oauth2ResourceServer(rs -> rs.authenticationManagerResolver(resolver));
```

Useful for multi-tenant systems or migrations between identity providers. Always use an explicit allowlist of issuers.

### Key takeaways

- `issuer-uri` + `audiences` gives a complete JWT resource server.
- Opaque tokens trade a network call for instant revocation and privacy.
- `JwtIssuerAuthenticationManagerResolver` supports multiple trusted issuers.

---

## 5.13 OAuth2 Login Integration

**Learning objectives**

- Add "log in with ..." to a Spring web application.
- Customize user loading, authorities and logout.

### Minimal login

```java
@Bean
SecurityFilterChain web(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/", "/public/**").permitAll()
            .anyRequest().authenticated())
        .oauth2Login(Customizer.withDefaults())
        .logout(logout -> logout.logoutSuccessHandler(oidcLogoutSuccessHandler));
    return http.build();
}
```

With one registration, unauthenticated users are redirected straight to the provider; with several, Spring generates a chooser page at `/login`.

### Customizing the user

```java
@Component
public class ShopSphereOidcUserService extends OidcUserService {

    private final UserProvisioningService provisioning;

    public ShopSphereOidcUserService(UserProvisioningService provisioning) { this.provisioning = provisioning; }

    @Override
    public OidcUser loadUser(OidcUserRequest request) {
        OidcUser oidcUser = super.loadUser(request);                       // validates ID token, calls UserInfo
        LocalUser local = provisioning.findOrCreate(request.getClientRegistration().getRegistrationId(), oidcUser);
        Set<GrantedAuthority> authorities = new HashSet<>(oidcUser.getAuthorities());
        local.roles().forEach(r -> authorities.add(new SimpleGrantedAuthority("ROLE_" + r)));
        return new DefaultOidcUser(authorities, oidcUser.getIdToken(), oidcUser.getUserInfo(), "sub");
    }
}
```

```java
.oauth2Login(login -> login
    .userInfoEndpoint(ui -> ui.oidcUserService(shopSphereOidcUserService))
    .successHandler(loginSuccessHandler)                                   // audit, redirect
    .failureHandler(loginFailureHandler))
```

Use `OAuth2UserService` (not OIDC) for plain OAuth 2.0 providers such as GitHub (section 7.3).

### Logout

```java
@Bean
OidcClientInitiatedLogoutSuccessHandler oidcLogoutSuccessHandler(ClientRegistrationRepository registrations) {
    OidcClientInitiatedLogoutSuccessHandler handler = new OidcClientInitiatedLogoutSuccessHandler(registrations);
    handler.setPostLogoutRedirectUri("{baseUrl}/");
    return handler;
}
```

This ends the local session and redirects to the provider's `end_session_endpoint` with the ID token hint, ending the SSO session too.

### Key takeaways

- `oauth2Login()` implements the full authorization code flow for web apps.
- Custom `OidcUserService` links provider identities to local accounts and roles.
- Use OIDC client-initiated logout to end the provider session.

---

## 5.14 Securing APIs with OAuth2 JWT Tokens

**Learning objectives**

- Combine scope, role and ownership checks on JWT-protected APIs.
- Know when to run your own authorization server with Spring.

### A complete resource server rule set

```java
@Bean
SecurityFilterChain api(HttpSecurity http, KeycloakJwtAuthenticationConverter converter) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers(HttpMethod.GET, "/api/products/**").permitAll()
            .requestMatchers(HttpMethod.GET, "/api/orders/**").hasAuthority("SCOPE_orders:read")
            .requestMatchers(HttpMethod.POST, "/api/orders/**").hasAuthority("SCOPE_orders:write")
            .requestMatchers("/api/admin/**").hasRole("ADMIN")
            .anyRequest().authenticated())
        .oauth2ResourceServer(rs -> rs
            .jwt(jwt -> jwt.jwtAuthenticationConverter(converter))
            .authenticationEntryPoint(new BearerTokenAuthenticationEntryPoint())
            .accessDeniedHandler(new BearerTokenAccessDeniedHandler()))       // 403 insufficient_scope
        .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .csrf(AbstractHttpConfigurer::disable);
    return http.build();
}
```

```java
@GetMapping("/api/orders/{id}")
@PreAuthorize("hasAuthority('order:read:any') or @orderAuthz.isOwner(#id, authentication)")
public OrderView get(@PathVariable long id) { return orders.get(id); }
```

Three layers: scope (what the client may do), role/permission (what the user may do), ownership (which data).

### Running your own authorization server

Spring Authorization Server is part of Spring Security 7. It suits teams that need a highly customized authorization server embedded in their own codebase:

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-security-oauth2-authorization-server</artifactId>
</dependency>
```

```yaml
spring:
  security:
    oauth2:
      authorizationserver:
        issuer: https://auth.shopsphere.example
        client:
          partner-analytics:
            registration:
              client-id: partner-analytics
              client-secret: "{bcrypt}$2a$12$..."
              client-authentication-methods: client_secret_basic
              authorization-grant-types: client_credentials
              scopes: orders:read
```

| Choose | When |
| --- | --- |
| **Keycloak** (ShopSphere) | You want a complete IAM product: admin console, SSO, social login, federation, MFA, account console |
| Spring Authorization Server | You need full control in code, a narrow feature set, or a custom token format and flows |
| Managed IdP (Auth0, Okta, Entra ID, Cognito) | You don't want to operate identity infrastructure |

### Key takeaways

- Protect APIs with scope rules, permission rules and ownership checks together.
- Use Spring's bearer token entry point and denied handler for standard error responses.
- Keycloak gives a full IAM product; Spring Authorization Server gives an embeddable, code-first one.

---

## Part 5 exercises

1. Perform the authorization code + PKCE flow by hand with `curl` and a browser against Keycloak (Part 6), generating the verifier yourself.
2. Decode an ID token and an access token from the same login and list the differences in `aud`, claims and lifetime.
3. Configure a `RestClient` that calls Payment Service with client credentials, and verify it reuses the cached token.
4. Build the BFF and confirm with browser developer tools that no token is visible to JavaScript.

---

# Part 6: Keycloak and Identity and Access Management (IAM)

## 6.1 Introduction to Keycloak

**Learning objectives**

- Describe what Keycloak provides and when to use it.
- Compare it with alternatives.

### What Keycloak is

Keycloak is an open-source identity and access management server, a CNCF project originally created by Red Hat (who sell a supported build). It implements **OpenID Connect, OAuth 2.0 and SAML 2.0** and provides, out of the box:

| Capability | Examples |
| --- | --- |
| Single sign-on and logout | One login across ShopSphere web, admin and seller portals |
| User management | Registration, email verification, password policies, account console |
| Strong authentication | OTP, passkeys/WebAuthn, conditional and step-up flows, brute-force detection |
| Identity brokering | Google, GitHub, Facebook, Apple, enterprise OIDC/SAML IdPs |
| User federation | LDAP and Active Directory, custom user storage |
| Authorization | Roles, groups, client scopes, fine-grained authorization services |
| Administration | Admin console, admin REST API, CLI, events, organizations |
| Extensibility | Service provider interfaces (SPIs): authenticators, mappers, themes, event listeners |

Keycloak runs on Quarkus, stores data in a relational database (PostgreSQL in ShopSphere) and caches sessions with an embedded Infinispan cluster. It releases feature versions several times a year; 26.8 is current at the time of writing.

### When to use it

| Keycloak fits | Consider alternatives |
| --- | --- |
| You want to self-host identity (data residency, cost at scale, no vendor lock-in) | You prefer not to operate a security-critical service: use a managed IdP |
| Several applications need SSO | One small app with simple login: Spring Security alone |
| You need brokering, federation, MFA policies | You need deep custom protocol behavior in code: Spring Authorization Server |

### Key takeaways

- Keycloak is a full, standards-based IAM server: SSO, MFA, brokering, federation, admin tools.
- Applications integrate through standard OIDC/OAuth 2.0, not Keycloak-specific libraries.
- Self-hosting gives control at the cost of operating a critical service.

---

## 6.2 Keycloak Architecture and Components

**Learning objectives**

- Name Keycloak's concepts and how they relate.
- Understand its runtime architecture.

### Concepts

```mermaid
flowchart TB
    subgraph kc["Keycloak server"]
        MASTER["master realm<br/>(administrators only)"]
        subgraph realm["shopsphere realm"]
            USERS[Users]
            GROUPS[Groups]
            RROLES[Realm roles]
            CLIENTS[Clients]
            CROLES[Client roles]
            SCOPES[Client scopes + mappers]
            FLOWS[Authentication flows]
            IDP[Identity providers]
            FED[User federation]
            SESS[Sessions]
        end
    end
    USERS --> GROUPS
    GROUPS --> RROLES
    USERS --> RROLES
    CLIENTS --> CROLES
    CLIENTS --> SCOPES
    IDP --> USERS
    FED --> USERS
```

| Concept | Meaning |
| --- | --- |
| **Realm** | An isolated tenant: its own users, clients, roles, keys, settings. `master` is for Keycloak administration only |
| **Client** | An application or service that uses Keycloak (OIDC or SAML) |
| **User** | An account in the realm |
| **Group** | A set of users sharing roles and attributes; can be nested |
| **Realm role** | A role valid across the realm |
| **Client role** | A role defined by and for one client |
| **Composite role** | A role that includes other roles |
| **Client scope** | Reusable set of protocol mappers and role scope mappings, attached to clients as default or optional scopes |
| **Protocol mapper** | Adds claims to tokens (user attributes, roles, audience, hard-coded values) |
| **Authentication flow** | Configurable sequence of authenticators (password, OTP, conditions) |
| **Required action** | Something a user must do at next login (verify email, configure OTP, update password) |
| **Identity provider** | External IdP for brokered login |
| **User federation provider** | External user store (LDAP/AD) |

### Runtime

```mermaid
flowchart LR
    LB[Load balancer / reverse proxy<br/>TLS termination] --> K1[Keycloak node 1]
    LB --> K2[Keycloak node 2]
    K1 <-->|"Infinispan / JGroups<br/>(sessions, caches)"| K2
    K1 --> DB[(PostgreSQL)]
    K2 --> DB
    K1 -.->|management port 9000<br/>health, metrics| MON[Monitoring]
```

Since Keycloak 26, user sessions are persisted to the database by default, so restarts no longer log everyone out. Clustered nodes discover each other through the database (JDBC-ping) by default.

### Endpoints of the shopsphere realm

| Endpoint | Path under `/realms/shopsphere` |
| --- | --- |
| Discovery | `/.well-known/openid-configuration` |
| Authorization | `/protocol/openid-connect/auth` |
| Token | `/protocol/openid-connect/token` |
| UserInfo | `/protocol/openid-connect/userinfo` |
| JWKS | `/protocol/openid-connect/certs` |
| Logout (end session) | `/protocol/openid-connect/logout` |
| Introspection | `/protocol/openid-connect/token/introspect` |
| Account console | `/account` |

### Key takeaways

- Realms isolate tenants; clients, users, groups, roles, scopes and flows live in a realm.
- Mappers and client scopes shape token contents.
- Keycloak runs as a stateless-ish cluster backed by a database and Infinispan caches.

---

## 6.3 Installing and Running Keycloak using Docker

**Learning objectives**

- Run Keycloak in development mode.
- Run a production-like setup with PostgreSQL behind a proxy.
- Import a realm at startup.

### Development mode

```bash
docker run --name keycloak -p 8080:8080 \
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin \
  -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin \
  quay.io/keycloak/keycloak:26.8 start-dev
```

Open `http://localhost:8080`, log in to the admin console with `admin`/`admin`. `start-dev` uses an embedded H2 database, HTTP, and relaxed hostname checks: **for development only**. (Keycloak versions before 26 used `KEYCLOAK_ADMIN` / `KEYCLOAK_ADMIN_PASSWORD`.)

### Development with realm import

```yaml
# compose.yaml (excerpt)
services:
  keycloak:
    image: quay.io/keycloak/keycloak:26.8
    command: ["start-dev", "--import-realm"]
    environment:
      KC_BOOTSTRAP_ADMIN_USERNAME: admin
      KC_BOOTSTRAP_ADMIN_PASSWORD: admin
      KC_HEALTH_ENABLED: "true"
      KC_HOSTNAME: http://localhost:8080          # issuer seen by browsers AND by services (section 6.9)
    ports:
      - "8080:8080"
      - "9000:9000"                              # management: /health, /metrics
    volumes:
      - ./keycloak/realms:/opt/keycloak/data/import:ro    # shopsphere-realm.json
```

`--import-realm` imports JSON files from `/opt/keycloak/data/import` when the realm does not exist yet. Export a configured realm with `kc.sh export --realm shopsphere --dir /tmp/export` (with the server stopped or in a separate container sharing the database).

### Production-like setup

```yaml
services:
  postgres:
    image: postgres:17
    environment:
      POSTGRES_DB: keycloak
      POSTGRES_USER: keycloak
      POSTGRES_PASSWORD: ${KC_DB_PASSWORD}
    volumes: [ "kc-db:/var/lib/postgresql/data" ]

  keycloak:
    image: quay.io/keycloak/keycloak:26.8
    command: ["start"]
    environment:
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://postgres:5432/keycloak
      KC_DB_USERNAME: keycloak
      KC_DB_PASSWORD: ${KC_DB_PASSWORD}
      KC_HOSTNAME: https://id.shopsphere.example
      KC_HTTP_ENABLED: "true"                    # TLS terminated at the reverse proxy
      KC_PROXY_HEADERS: xforwarded               # trust X-Forwarded-* from the proxy only
      KC_HEALTH_ENABLED: "true"
      KC_METRICS_ENABLED: "true"
      KC_BOOTSTRAP_ADMIN_USERNAME: ${KC_ADMIN_USER}      # first start only; create real admins, then remove
      KC_BOOTSTRAP_ADMIN_PASSWORD: ${KC_ADMIN_PASSWORD}
    depends_on: [ postgres ]

volumes:
  kc-db:
```

For faster startup, build an optimized image (`kc.sh build` with build-time options, then `start --optimized`). In Kubernetes, use the Keycloak Operator.

### Production checklist

| Item | Setting |
| --- | --- |
| TLS | HTTPS end to end or at a trusted proxy with `KC_PROXY_HEADERS` |
| Hostname | `KC_HOSTNAME` fixed; never derive the issuer from request headers |
| Admin console exposure | Restrict `/admin` to internal networks (separate admin hostname, `KC_HOSTNAME_ADMIN`) |
| Database | Managed PostgreSQL with backups |
| High availability | 2+ nodes; sessions persisted; multi-zone with the Operator |
| Bootstrap admin | Temporary; create named admin accounts with MFA |
| Upgrades | Follow the release cadence; read migration notes; zero-downtime patch updates in recent versions |

### Key takeaways

- `start-dev` for laptops; `start` with PostgreSQL, fixed hostname and proxy settings for real deployments.
- Import realms from JSON for repeatable environments.
- Lock down the admin console and remove the bootstrap admin.

---

## 6.4 Realms, Clients, Users, and Groups

**Learning objectives**

- Create ShopSphere's realm, clients, users and groups.
- Choose client settings for each application type.

### ShopSphere realm design

| Client ID | Type | Flows | Used by |
| --- | --- | --- | --- |
| `shopsphere-web` | Confidential | Standard flow (code) + PKCE | Web BFF |
| `shopsphere-admin` | Confidential | Standard flow + PKCE, MFA required | Admin console BFF |
| `shopsphere-mobile` | Public | Standard flow + PKCE, custom URI scheme redirect | iOS/Android apps |
| `shopsphere-api` | (No flows) | None: represents the API audience and holds API client roles | Resource servers |
| `order-service` | Confidential | Service accounts (client credentials) only | Order → Payment calls |
| `partner-analytics` | Confidential | Client credentials, consent N/A | Partner integration |

### Groups

| Group | Roles |
| --- | --- |
| `/customers` | `CUSTOMER` (default for new users) |
| `/sellers` | `SELLER` |
| `/staff/support` | `SUPPORT` |
| `/staff/admins` | `ADMIN` |

Assign roles to **groups**, and users to groups; avoid assigning roles to individual users.

### Realm export excerpt

```json
{
  "realm": "shopsphere",
  "enabled": true,
  "registrationAllowed": true,
  "verifyEmail": true,
  "loginWithEmailAllowed": true,
  "duplicateEmailsAllowed": false,
  "bruteForceProtected": true,
  "passwordPolicy": "length(12) and notUsername and notEmail and passwordHistory(5)",
  "accessTokenLifespan": 300,
  "ssoSessionIdleTimeout": 1800,
  "ssoSessionMaxLifespan": 36000,
  "revokeRefreshToken": true,
  "refreshTokenMaxReuse": 0,
  "roles": {
    "realm": [
      { "name": "CUSTOMER" }, { "name": "SELLER" }, { "name": "SUPPORT" }, { "name": "ADMIN" }
    ]
  },
  "groups": [
    { "name": "customers", "realmRoles": ["CUSTOMER"] },
    { "name": "sellers", "realmRoles": ["SELLER"] },
    { "name": "staff", "subGroups": [
        { "name": "support", "realmRoles": ["SUPPORT"] },
        { "name": "admins", "realmRoles": ["ADMIN"] } ] }
  ],
  "defaultGroups": ["/customers"],
  "clients": [
    {
      "clientId": "shopsphere-web",
      "protocol": "openid-connect",
      "publicClient": false,
      "secret": "${SHOPSPHERE_WEB_SECRET}",
      "standardFlowEnabled": true,
      "directAccessGrantsEnabled": false,
      "implicitFlowEnabled": false,
      "serviceAccountsEnabled": false,
      "redirectUris": ["https://shop.example/login/oauth2/code/keycloak"],
      "webOrigins": ["https://shop.example"],
      "attributes": {
        "pkce.code.challenge.method": "S256",
        "post.logout.redirect.uris": "https://shop.example/"
      },
      "defaultClientScopes": ["openid", "profile", "email", "roles", "shopsphere-api-audience"],
      "optionalClientScopes": ["orders:read", "orders:write", "offline_access"]
    },
    {
      "clientId": "shopsphere-mobile",
      "publicClient": true,
      "standardFlowEnabled": true,
      "directAccessGrantsEnabled": false,
      "redirectUris": ["com.shopsphere.app:/oauth2redirect"],
      "attributes": { "pkce.code.challenge.method": "S256" }
    },
    {
      "clientId": "order-service",
      "publicClient": false,
      "secret": "${ORDER_SERVICE_SECRET}",
      "standardFlowEnabled": false,
      "directAccessGrantsEnabled": false,
      "serviceAccountsEnabled": true
    }
  ]
}
```

Keycloak's realm import supports placeholders such as `${SHOPSPHERE_WEB_SECRET}` resolved from environment variables, so secrets don't live in the JSON file.

### Command line (`kcadm.sh`)

```bash
KC=/opt/keycloak/bin/kcadm.sh
$KC config credentials --server http://localhost:8080 --realm master --user admin --password admin
$KC create realms -s realm=shopsphere -s enabled=true
$KC create groups -r shopsphere -s name=customers
$KC create users -r shopsphere -s username=alice@example.com -s email=alice@example.com -s enabled=true -s emailVerified=true
$KC set-password -r shopsphere --username alice@example.com --new-password 'Correct-Horse-Battery-9'
```

### Key takeaways

- One realm for ShopSphere; one client per application, with flows matching its type.
- Disable direct access grants (password grant) and implicit flow on every client.
- Assign roles to groups and keep realm configuration as versioned JSON.

---

## 6.5 Roles and Permissions in Keycloak

**Learning objectives**

- Choose between realm roles, client roles, composites and groups.
- Know when to use Keycloak Authorization Services.

### Realm roles vs client roles

| | Realm roles | Client roles |
| --- | --- | --- |
| Scope | Whole realm | One client (application or API) |
| Token claim | `realm_access.roles` | `resource_access.<client-id>.roles` |
| Use | Business roles across applications: `CUSTOMER`, `SUPPORT` | Application-specific permissions: `shopsphere-api` → `order:refund`, `product:write` |

A clean pattern for ShopSphere:

```mermaid
flowchart LR
    SUP["Realm role SUPPORT<br/>(composite)"] --> P1["client role shopsphere-api:<br/>order:read:any"]
    SUP --> P2["client role shopsphere-api:<br/>order:refund"]
    ADM["Realm role ADMIN<br/>(composite)"] --> SUP
    ADM --> P3["client role shopsphere-api:<br/>user:manage"]
    G["Group /staff/support"] --> SUP
```

Business roles are realm roles; permissions are client roles of `shopsphere-api`; composites link them; groups assign business roles. Tokens then carry both, and services check permissions.

### Default roles

Every realm has a `default-roles-<realm>` composite assigned to all new users. Keep it minimal (ShopSphere uses the `/customers` default group instead).

### Keycloak Authorization Services

For fine-grained, centrally managed policies, Keycloak can act as a policy decision point: you define **resources** (e.g. `/api/orders/*`), **scopes** (`read`, `refund`), **policies** (role, group, user, time, JavaScript, aggregated) and **permissions** linking them. Applications ask Keycloak for decisions or for an RPT (requesting party token) carrying granted permissions. Recent versions also expose an AuthZEN evaluation API.

It is powerful but adds coupling and latency; ShopSphere uses roles and client-role permissions from tokens and keeps data-dependent rules (ownership, limits) in services (Part 4).

### Key takeaways

- Realm roles for business roles, client roles for API permissions, composites to connect them.
- Assign roles through groups.
- Authorization Services centralize fine-grained policies; adopt them deliberately.

---

## 6.6 Configuring OAuth 2.0 and OpenID Connect

**Learning objectives**

- Configure secure client settings, token lifetimes, rotation and audiences.
- Shape tokens with client scopes and mappers.

### Secure client settings

| Setting | Value | Why |
| --- | --- | --- |
| Client authentication | On for server-side clients; off for mobile | Confidential vs public |
| Standard flow | On for user-facing clients | Authorization code |
| Direct access grants | **Off** | Password grant is obsolete |
| Implicit flow | **Off** | Obsolete |
| PKCE method | `S256` (Advanced → Proof Key for Code Exchange) | Required by OAuth 2.1 practice |
| Valid redirect URIs | Exact URLs, no wildcards in production | Prevents code theft via open redirects |
| Web origins | Exact origins (or `+` = all redirect URI origins) | CORS for token/userinfo endpoints |
| Client authenticator | `client-jwt` (signed JWT) or client secret | `private_key_jwt` avoids shared secrets |
| Front-channel/back-channel logout URL | Set for each web client | SSO logout (section 6.11) |

### Token and session lifetimes (Realm settings → Sessions / Tokens)

| Setting | ShopSphere | Effect |
| --- | --- | --- |
| Access Token Lifespan | 5 min | Short-lived access tokens |
| SSO Session Idle | 30 min | Logged out after inactivity |
| SSO Session Max | 10 h | Absolute limit |
| Client session idle/max (admin client) | 15 min / 8 h | Stricter per client |
| Revoke Refresh Token | On, max reuse 0 | Rotation with reuse detection |
| Offline Session Idle | 30 days | Only for clients allowed `offline_access` |

### Audience

By default, Keycloak access tokens may not contain your API as audience. Add an **audience mapper**:

1. Client scopes → Create `shopsphere-api-audience`.
2. Mappers → By configuration → **Audience** → Included Client Audience: `shopsphere-api`, add to access token.
3. Add the scope as a default scope of each client that calls the APIs.

Tokens then carry `"aud": ["shopsphere-api", ...]`, and resource servers validate it (`spring.security.oauth2.resourceserver.jwt.audiences`).

### Custom scopes and claims

| Need | Mapper |
| --- | --- |
| API scopes such as `orders:read` | Create client scopes with those names (type optional); clients request them |
| Flat `roles` claim | **User Realm Role** mapper, claim name `roles`, multivalued, in access token |
| Tenant or region | **User Attribute** mapper from attribute `region` to claim `region` |
| Remove unnecessary claims | Don't add `profile`/`email` scopes to service clients; enable "lightweight access token" where supported |

### Key takeaways

- Disable obsolete flows, require PKCE and exact redirect URIs.
- Set short access tokens and enable refresh token rotation.
- Add an audience mapper so APIs can validate `aud`; use mappers for custom claims.

---

## 6.7 Connecting Spring Boot Applications with Keycloak

**Learning objectives**

- Connect a resource server and an OAuth2 login client to Keycloak.
- Avoid the deprecated Keycloak adapters.

### Use standard Spring Security, not adapters

Keycloak's old Spring Boot and Spring Security adapters are deprecated and no longer maintained. Spring Security's standard OAuth2 client and resource server support works with Keycloak like any OIDC provider.

### Resource server (Order Service)

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: ${KEYCLOAK_ISSUER:http://localhost:8080/realms/shopsphere}
          audiences: shopsphere-api
```

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class OrderSecurityConfig {

    @Bean
    SecurityFilterChain api(HttpSecurity http, KeycloakJwtAuthenticationConverter converter) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers(EndpointRequest.to("health")).permitAll()
                .requestMatchers(HttpMethod.GET, "/api/orders/**").hasAuthority("SCOPE_orders:read")
                .requestMatchers(HttpMethod.POST, "/api/orders/**").hasAuthority("SCOPE_orders:write")
                .anyRequest().authenticated())
            .oauth2ResourceServer(rs -> rs.jwt(jwt -> jwt.jwtAuthenticationConverter(converter)))
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .csrf(AbstractHttpConfigurer::disable);
        return http.build();
    }
}
```

### Login client (web BFF)

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          keycloak:
            client-id: shopsphere-web
            client-secret: ${SHOPSPHERE_WEB_SECRET}
            scope: openid, profile, email, orders:read, orders:write
        provider:
          keycloak:
            issuer-uri: ${KEYCLOAK_ISSUER:http://localhost:8080/realms/shopsphere}
            user-name-attribute: preferred_username
```

With `issuer-uri`, Spring discovers all endpoints. For a Keycloak registration ID, the redirect URI defaults to `{baseUrl}/login/oauth2/code/keycloak`, which must be listed in the client's valid redirect URIs.

### Key takeaways

- Integrate with standard Spring Security OAuth2 client and resource server support.
- Resource servers need only the issuer URI, audience and a role converter.
- Redirect URIs in Keycloak must match Spring's callback paths exactly.

---

## 6.8 Keycloak as an External Identity Provider

**Learning objectives**

- Understand the responsibilities that move to Keycloak.
- Decide what stays in your application.

### Division of responsibilities

```mermaid
flowchart LR
    subgraph kcside["Keycloak"]
        A[Login UI, registration]
        B[Password storage and policies]
        C[MFA, passkeys, brute-force protection]
        D[Social login, federation]
        E[SSO sessions, logout]
        F[Token issuance and signing keys]
    end
    subgraph app["ShopSphere services"]
        G[Token validation]
        H[Business authorization: ownership, limits]
        I[Application profile data: addresses, preferences]
        J[Audit of business actions]
    end
    kcside -->|tokens| app
```

| Concern | Owner with Keycloak |
| --- | --- |
| Credentials, MFA secrets | Keycloak only; apps never see passwords |
| User identity (`sub`) | Keycloak; apps store it as the foreign key for local data |
| Business profile | User Service (linked by `sub`) |
| Roles | Keycloak (groups, roles) |
| Ownership and data rules | Services |

### Syncing local data

User Service needs to know about new users (for profiles, marketing preferences). Options:

| Option | How |
| --- | --- |
| Just-in-time provisioning | Create the local profile on first authenticated request with an unknown `sub` |
| Event listener SPI | A Keycloak extension publishes `REGISTER`, `UPDATE_EMAIL`, `DELETE_ACCOUNT` events to Kafka |
| Admin events polling | Read Keycloak admin events via REST periodically |

ShopSphere uses just-in-time provisioning plus a small event listener extension for deletions (so GDPR erasure reaches every service).

### Key takeaways

- Keycloak owns credentials, MFA, sessions and tokens; applications own business authorization and data.
- Link local data by the token's `sub`, never by email.
- Provision users just in time and propagate lifecycle events.

---

## 6.9 JWT Validation using Keycloak

**Learning objectives**

- Validate Keycloak tokens correctly, including issuer and audience.
- Fix the classic issuer mismatch in Docker setups.

### What gets validated

| Check | Configured by |
| --- | --- |
| Signature (RS256 by default) via `/protocol/openid-connect/certs` | Discovered from `issuer-uri` |
| `iss` = `https://id.shopsphere.example/realms/shopsphere` | `issuer-uri` |
| `exp`, `nbf` | Default validators |
| `aud` contains `shopsphere-api` | `audiences` property (requires the audience mapper) |
| `azp` (authorized party), optional | Custom validator if only certain clients may call |
| Token type is an access token (`typ: "Bearer"` claim) | Optional custom validator; prevents ID tokens being sent to APIs |

```java
@Bean
JwtDecoder jwtDecoder(OAuth2ResourceServerProperties props) {
    String issuer = props.getJwt().getIssuerUri();
    NimbusJwtDecoder decoder = JwtDecoders.fromIssuerLocation(issuer);
    decoder.setJwtValidator(new DelegatingOAuth2TokenValidator<>(
            JwtValidators.createDefaultWithIssuer(issuer),
            new JwtClaimValidator<List<String>>("aud", aud -> aud != null && aud.contains("shopsphere-api")),
            new JwtClaimValidator<String>("typ", "Bearer"::equals)));       // Keycloak marks access tokens with typ=Bearer
    return decoder;
}
```

Define the decoder yourself only for extra validators; otherwise the properties suffice.

### The issuer mismatch problem

```mermaid
flowchart LR
    B[Browser] -->|"logs in via http://localhost:8080"| KC[Keycloak container]
    KC -->|"token iss = http://localhost:8080/realms/shopsphere"| B
    B -->|token| OS[order-service container]
    OS -->|"issuer-uri = http://keycloak:8080/realms/shopsphere"| X["iss mismatch → 401"]
```

The `iss` claim reflects the hostname Keycloak considers its own. Fixes:

| Fix | How |
| --- | --- |
| **Fixed hostname** (recommended) | `KC_HOSTNAME=http://localhost:8080` (dev) or `https://id.shopsphere.example` (prod); services use the same URL, resolvable from inside containers (e.g. `extra_hosts` or a shared DNS name) |
| Separate backchannel URL | Configure Keycloak's backchannel hostname for server-to-server calls while keeping the issuer fixed |
| Split validation | Set `jwk-set-uri` to the internal URL and validate the issuer against the public URL with a custom validator |

### Key takeaways

- Validate signature, issuer, expiry and audience; optionally `typ` and `azp`.
- Keycloak's issuer depends on its configured hostname; keep it fixed and identical for browsers and services.
- Add an audience mapper and check `aud` in every service.

---

## 6.10 Role and Permission Mapping

**Learning objectives**

- Convert Keycloak's role claims into Spring Security authorities.
- Simplify claims with protocol mappers.

### Keycloak's default claim layout

```json
{
  "realm_access": { "roles": ["SUPPORT", "default-roles-shopsphere", "offline_access"] },
  "resource_access": {
    "shopsphere-api": { "roles": ["order:read:any", "order:refund"] },
    "account": { "roles": ["manage-account", "view-profile"] }
  },
  "scope": "openid profile email orders:read"
}
```

Spring's default converter reads only `scope`. A converter for roles:

```java
@Component
public class KeycloakJwtAuthenticationConverter implements Converter<Jwt, AbstractAuthenticationToken> {

    private static final String API_CLIENT = "shopsphere-api";
    private final JwtGrantedAuthoritiesConverter scopes = new JwtGrantedAuthoritiesConverter();

    @Override
    public AbstractAuthenticationToken convert(Jwt jwt) {
        Set<GrantedAuthority> authorities = new HashSet<>(scopes.convert(jwt));     // SCOPE_orders:read

        Map<String, Object> realmAccess = jwt.getClaimAsMap("realm_access");
        if (realmAccess != null && realmAccess.get("roles") instanceof Collection<?> roles) {
            roles.forEach(r -> authorities.add(new SimpleGrantedAuthority("ROLE_" + r)));          // ROLE_SUPPORT
        }

        Map<String, Object> resourceAccess = jwt.getClaimAsMap("resource_access");
        if (resourceAccess != null && resourceAccess.get(API_CLIENT) instanceof Map<?, ?> api
                && api.get("roles") instanceof Collection<?> perms) {
            perms.forEach(p -> authorities.add(new SimpleGrantedAuthority(p.toString())));         // order:refund
        }

        return new JwtAuthenticationToken(jwt, authorities, jwt.getSubject());   // principal name = sub (stable)
    }
}
```

Put it in a shared `shopsphere-security` library so every service maps roles identically.

### Simpler: flatten with mappers

Add mappers to the `roles` client scope (or a custom scope):

| Mapper | Configuration | Result |
| --- | --- | --- |
| User Realm Role | Token claim name `roles`, multivalued, access token | `"roles": ["SUPPORT"]` |
| User Client Role | Client `shopsphere-api`, claim name `permissions` | `"permissions": ["order:refund"]` |

Then the built-in converter handles part of it:

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          authorities-claim-name: permissions      # flat claim → authorities
          authority-prefix: ""                      # no SCOPE_ prefix
```

That replaces scope mapping, so most teams keep a small custom converter that maps `scope`, `roles` and `permissions` together.

### Authorities for OAuth2 login (web clients)

For `oauth2Login`, roles live in the access token, not necessarily in the ID token or UserInfo. Either add the roles mapper to the ID token too, or map authorities from the access token in a custom `OidcUserService` (section 5.13).

### Key takeaways

- Keycloak nests roles under `realm_access` and `resource_access`; Spring reads only `scope` by default.
- A shared converter maps scopes, realm roles and API client roles into authorities.
- Protocol mappers can flatten claims and simplify conversion.

---

## 6.11 Single Sign-On (SSO)

**Learning objectives**

- Explain how SSO works across ShopSphere's applications.
- Implement SSO logout with RP-initiated and back-channel logout.

### How SSO works

```mermaid
sequenceDiagram
    participant B as Browser
    participant SHOP as shop.example (BFF)
    participant SELL as sellers.shop.example (BFF)
    participant KC as Keycloak
    B->>SHOP: visit
    SHOP-->>B: redirect to Keycloak
    B->>KC: login (password + OTP)
    KC-->>B: set KEYCLOAK_SESSION cookie (on id.shopsphere.example) + code
    B->>SHOP: code → logged in
    B->>SELL: visit
    SELL-->>B: redirect to Keycloak
    B->>KC: has session cookie → no login form
    KC-->>B: code immediately
    B->>SELL: logged in (no password typed)
```

The SSO session lives at Keycloak (cookie on Keycloak's domain). Each application keeps its own local session. Keycloak can require re-authentication for specific clients (`prompt=login`, `max_age`, or step-up with `acr_values`).

### Logout across applications

| Mechanism | How | Reliability |
| --- | --- | --- |
| **RP-initiated logout** | App redirects the browser to Keycloak's end-session endpoint with `id_token_hint` and `post_logout_redirect_uri` | Ends the Keycloak session |
| **Back-channel logout** | Keycloak calls each application's logout endpoint server-to-server with a signed logout token | Reliable; works without the browser |
| Front-channel logout | Keycloak renders iframes calling each app's logout URL | Broken by third-party cookie blocking; avoid |

### Back-channel logout in Spring Security

```java
http
    .oauth2Login(Customizer.withDefaults())
    .oidcLogout(logout -> logout.backChannel(Customizer.withDefaults()))     // endpoint /logout/connect/back-channel/{registrationId}
    .logout(logout -> logout.logoutSuccessHandler(oidcLogoutSuccessHandler));
```

In Keycloak, set the client's **Backchannel logout URL** to `https://shop.example/logout/connect/back-channel/keycloak` and enable "Backchannel logout session required". When the user logs out anywhere, Keycloak notifies every application, and Spring invalidates the matching local sessions (sessions must be findable across instances, so use Spring Session with Redis in clustered BFFs).

### Key takeaways

- The SSO session lives at Keycloak; apps keep local sessions and get codes silently.
- RP-initiated logout ends the Keycloak session; back-channel logout ends the apps' sessions.
- Avoid front-channel logout; use Spring Security's `oidcLogout` back-channel support.

---

## 6.12 Centralized Authentication Across Multiple Microservices

**Learning objectives**

- Design authentication for all ShopSphere services around Keycloak.
- Standardize security configuration across services.

### Architecture

```mermaid
flowchart TB
    U[Users] --> WEB[Web BFF] & MOB[Mobile app]
    WEB & MOB -->|"OIDC login"| KC[Keycloak]
    WEB & MOB -->|access token| GW[API Gateway<br/>validates JWT, rate limits]
    GW --> OS[Order] & PS[Product] & US[User] & PAY[Payment]
    OS -->|"client credentials or token relay"| PAY
    OS & PS & US & PAY -.->|"JWKS (cached)"| KC
```

| Layer | Responsibility |
| --- | --- |
| Keycloak | Authenticates users and services; issues tokens |
| BFF / mobile | Obtains tokens; never forwards ID tokens to APIs |
| Gateway | Rejects invalid tokens early; routing; rate limiting (Part 10) |
| Services | Validate tokens again (zero trust); enforce permissions and ownership |

### A shared security starter

ShopSphere packages common security configuration as an internal Spring Boot starter:

```
shopsphere-security-starter/
├── KeycloakJwtAuthenticationConverter.java
├── ShopSphereResourceServerAutoConfiguration.java   # default SecurityFilterChain if the service defines none
├── ProblemDetailsAuthenticationEntryPoint.java
├── ProblemDetailsAccessDeniedHandler.java
├── AudienceValidator.java
└── META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

```java
@AutoConfiguration
@ConditionalOnWebApplication(type = ConditionalOnWebApplication.Type.SERVLET)
@EnableMethodSecurity
public class ShopSphereResourceServerAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    KeycloakJwtAuthenticationConverter keycloakJwtAuthenticationConverter() {
        return new KeycloakJwtAuthenticationConverter();
    }

    @Bean
    @ConditionalOnMissingBean(SecurityFilterChain.class)
    SecurityFilterChain shopSphereDefaultApiChain(HttpSecurity http, KeycloakJwtAuthenticationConverter converter)
            throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers(EndpointRequest.to("health", "info")).permitAll()
                .anyRequest().authenticated())
            .oauth2ResourceServer(rs -> rs.jwt(jwt -> jwt.jwtAuthenticationConverter(converter)))
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .csrf(AbstractHttpConfigurer::disable)
            .exceptionHandling(ex -> ex
                .authenticationEntryPoint(new ProblemDetailsAuthenticationEntryPoint())
                .accessDeniedHandler(new ProblemDetailsAccessDeniedHandler()));
        return http.build();
    }
}
```

Services add the starter and two properties (issuer, audience), then write only their own authorization rules.

### Key takeaways

- Keycloak authenticates; the gateway filters; every service validates and authorizes.
- A shared starter keeps converters, error handling and defaults consistent.
- Services own their authorization rules on top of the shared base.

---

## 6.13 User Federation and Identity Brokering

**Learning objectives**

- Connect Keycloak to LDAP/Active Directory.
- Broker logins to external identity providers and manage first-login behavior.

### Federation vs brokering

| | User federation | Identity brokering |
| --- | --- | --- |
| What | Keycloak reads users from an external **user store** | Keycloak delegates **login** to an external **identity provider** |
| Protocol | LDAP, Kerberos, custom User Storage SPI | OIDC, SAML, social providers |
| Who checks the password | Keycloak against LDAP (bind) | The external IdP |
| ShopSphere use | Staff accounts in the corporate Active Directory | Customers via Google/GitHub/Apple; B2B buyers via their company's Entra ID |

```mermaid
flowchart LR
    subgraph kc["Keycloak shopsphere realm"]
        FED[LDAP federation]
        BRK[Identity providers]
        LOCAL[Local users]
    end
    AD[(Corporate Active Directory)] <--> FED
    GOOGLE[Google] --> BRK
    ENTRA["Partner company Entra ID (SAML/OIDC)"] --> BRK
    APPS[ShopSphere apps] -->|OIDC| kc
```

### LDAP federation settings (key ones)

| Setting | Example |
| --- | --- |
| Connection URL | `ldaps://ad.corp.example:636` |
| Bind DN / credential | Service account with read access |
| Users DN | `OU=Staff,DC=corp,DC=example` |
| Edit mode | `READ_ONLY` (AD stays the source of truth) |
| Sync | Periodic full/changed-users sync, or on demand |
| Mappers | `mail` → email; AD group → Keycloak group (`/staff/support`) |

### Brokering and first broker login

When a user logs in through an external IdP for the first time, Keycloak runs the **first broker login flow**:

| Situation | Default behavior |
| --- | --- |
| No local account with that email | Create a local user linked to the IdP identity (optionally review profile) |
| Local account with the same email exists | Ask the user to confirm linking, then authenticate to the existing account (password or email verification) before linking |

Never link accounts automatically just because emails match, unless you fully trust the provider's email verification; that is a known account takeover vector. Section 7.10 discusses linking in detail.

Mappers on each identity provider import attributes or assign groups (for example, everyone from the partner's Entra ID joins `/b2b/acme-buyers`). "Hide on login page" plus `kc_idp_hint` lets an app send B2B users directly to their company's IdP.

### Key takeaways

- Federation reads users from LDAP/AD; brokering delegates login to external IdPs.
- Keep AD as the source of truth with read-only federation and group mappers.
- Configure the first broker login flow to link existing accounts only after the user proves ownership.

---

## 6.14 Keycloak Administration and User Management

**Learning objectives**

- Manage users through the admin console, REST API and Java admin client.
- Secure administrative access and audit it.

### Admin REST API from Spring (User Service)

User Service needs to create users for support-assisted signup and to disable accounts. Give it a service account with only the needed `realm-management` client roles (`manage-users`, `view-users`):

```xml
<dependency>
  <groupId>org.keycloak</groupId>
  <artifactId>keycloak-admin-client</artifactId>
  <version>${keycloak-client.version}</version>    <!-- client libraries are versioned independently of the server -->
</dependency>
```

```java
@Configuration
public class KeycloakAdminConfig {

    @Bean
    Keycloak keycloakAdmin(@Value("${keycloak.server-url}") String serverUrl,
                           @Value("${keycloak.admin.client-id}") String clientId,
                           @Value("${keycloak.admin.client-secret}") String secret) {
        return KeycloakBuilder.builder()
                .serverUrl(serverUrl)
                .realm("shopsphere")
                .grantType(OAuth2Constants.CLIENT_CREDENTIALS)
                .clientId(clientId)
                .clientSecret(secret)
                .build();
    }
}

@Service
public class KeycloakUserAdmin {

    private final RealmResource realm;

    public KeycloakUserAdmin(Keycloak keycloak) { this.realm = keycloak.realm("shopsphere"); }

    public String createCustomer(String email, String firstName, String lastName) {
        UserRepresentation user = new UserRepresentation();
        user.setUsername(email);
        user.setEmail(email);
        user.setFirstName(firstName);
        user.setLastName(lastName);
        user.setEnabled(true);
        user.setRequiredActions(List.of("VERIFY_EMAIL", "UPDATE_PASSWORD"));
        user.setGroups(List.of("/customers"));
        try (Response response = realm.users().create(user)) {
            if (response.getStatus() != 201) throw new IllegalStateException("Create failed: " + response.getStatus());
            String id = CreatedResponseUtil.getCreatedId(response);
            realm.users().get(id).executeActionsEmail(List.of("VERIFY_EMAIL", "UPDATE_PASSWORD"));   // user sets own password
            return id;
        }
    }

    public void disable(String userId) {
        UserResource u = realm.users().get(userId);
        UserRepresentation rep = u.toRepresentation();
        rep.setEnabled(false);
        u.update(rep);
        u.logout();                                                   // end all sessions
    }
}
```

### Operational features

| Feature | Use |
| --- | --- |
| **Events** (Realm settings → Events) | Login events (LOGIN, LOGIN_ERROR, CODE_TO_TOKEN...) and admin events; ship to your SIEM via an event listener |
| Brute force detection | Realm-level lockout (section 9.2) |
| Sessions tab | View and revoke user sessions |
| Impersonation | Support staff act as a user (restrict tightly; audited) |
| Organizations | Model B2B customers with members and their own IdPs |
| Workflows (recent versions) | Automate lifecycle tasks such as disabling inactive users |
| Fine-grained admin permissions | Delegate administration (e.g. support may manage customers but not staff) |

### Securing administration

- Administer the `shopsphere` realm with accounts in that realm holding `realm-management` roles, or with `master` realm admins, all with MFA.
- Expose the admin console only internally.
- Give automation the narrowest roles; rotate service account secrets.
- Enable admin events with representation for auditing.

### Key takeaways

- Use the admin client with a least-privilege service account for automation.
- Let users set their own passwords via required actions and action emails.
- Turn on login and admin events and restrict administrative access.

---

## 6.15 Customizing Login Pages and Authentication Flows

**Learning objectives**

- Brand Keycloak's login pages with themes.
- Customize authentication flows and required actions.

### Themes

| Theme type | Customizes |
| --- | --- |
| `login` | Login, registration, OTP, reset password pages |
| `account` | Account console |
| `email` | Email templates |
| `admin` | Admin console (rarely changed) |

A minimal login theme extending the default:

```
themes/
└── shopsphere/
    └── login/
        ├── theme.properties
        ├── messages/messages_en.properties
        └── resources/
            ├── css/shopsphere.css
            └── img/logo.svg
```

```properties
# theme.properties
parent=keycloak.v2
import=common/keycloak
styles=css/shopsphere.css
```

```properties
# messages_en.properties
loginTitle=Sign in to ShopSphere
doLogIn=Sign in
```

Mount the folder at `/opt/keycloak/themes/shopsphere`, then select **shopsphere** as the login theme in Realm settings → Themes. For deeper changes, override FreeMarker templates (`login.ftl`) or use **Keycloakify** to build themes with React. Disable theme caching in development (`--spi-theme--cache-themes=false`, or the dev mode defaults).

### Authentication flows

Flows are trees of executions (authenticators) with requirements (required, alternative, conditional, disabled). Customize by **duplicating** a built-in flow and binding the copy:

```mermaid
flowchart TB
    BF["ShopSphere browser flow"] --> CK[Cookie: ALTERNATIVE]
    BF --> IDP[Identity Provider Redirector: ALTERNATIVE]
    BF --> FORMS["Forms subflow: ALTERNATIVE"]
    FORMS --> UP[Username Password Form: REQUIRED]
    FORMS --> COND["Conditional OTP subflow: CONDITIONAL"]
    COND --> C1["Condition - User Role: SUPPORT or ADMIN"]
    COND --> OTP[OTP Form: REQUIRED]
```

| Customization | How |
| --- | --- |
| MFA only for staff | Conditional subflow with "Condition - user role" |
| MFA for everyone | Add OTP Form or WebAuthn as REQUIRED, and the "Configure OTP" required action as default |
| Passkeys first | Passkeys/WebAuthn passwordless authenticator as an alternative |
| Terms of service | "Terms and Conditions" required action |
| Custom check (e.g. block disposable emails at registration) | Custom Authenticator or Form Action via SPI (Java JAR in `/opt/keycloak/providers`) |

### Required actions

| Action | When |
| --- | --- |
| Verify Email | After registration or email change |
| Update Password | Admin-created accounts, forced resets |
| Configure OTP / WebAuthn Register | Enrolling MFA |
| Update Profile | Missing required attributes |
| Terms and Conditions | New or changed terms |

### Key takeaways

- Brand login, account and email pages with themes extending `keycloak.v2`.
- Customize flows by duplicating built-ins; use conditions for role-based MFA.
- Required actions enforce verification, enrollment and terms at next login.

---

## 6.16 Keycloak Service Accounts and Client Credentials

**Learning objectives**

- Configure service accounts for machine-to-machine access.
- Grant service accounts least-privilege roles.

### Setup

1. Create client `order-service`: client authentication **on**, standard flow **off**, **Service accounts roles on**.
2. Under **Service account roles**, assign `shopsphere-api` client role `payments:charge` (or add a client scope `payments:charge`).
3. Copy the credential (or configure signed JWT authentication with a key pair).

Each such client gets a hidden user `service-account-order-service`, which is the token's subject.

### Token

```bash
curl -s -X POST http://localhost:8080/realms/shopsphere/protocol/openid-connect/token \
  -d grant_type=client_credentials -d client_id=order-service -d client_secret=$SECRET | jq -r .access_token \
  | cut -d. -f2 | base64 -d 2>/dev/null | jq '{sub, azp, aud, scope, resource_access}'
```

```json
{
  "sub": "5d3c...",
  "azp": "order-service",
  "aud": ["shopsphere-api"],
  "scope": "payments:charge",
  "resource_access": { "shopsphere-api": { "roles": ["payments:charge"] } }
}
```

### Using it from Spring

The client configuration from section 5.7 applies unchanged with `issuer-uri` pointing at the Keycloak realm. Payment Service authorizes the caller:

```java
@PostMapping("/api/payments")
@PreAuthorize("hasAuthority('payments:charge') and authentication.token.claims['azp'] == 'order-service'")
public PaymentView charge(@Valid @RequestBody ChargeRequest req) { ... }
```

### Practices

| Practice | Why |
| --- | --- |
| One client per calling service | Clear audit trail and revocation |
| Signed JWT client authentication (`private_key_jwt`) | No shared secret in configuration |
| Narrow roles/scopes | Least privilege |
| Short token lifetime (5 min) | Limits misuse |
| Rotate credentials | Regular hygiene; automate with the admin API |

### Key takeaways

- Enable service accounts on a confidential client; tokens identify the service (`azp`, `sub`).
- Grant only the roles each service needs.
- Prefer signed JWT client authentication over shared secrets.

---

## Part 6 exercises

1. Start Keycloak with the realm import and log in to the account console as a test user.
2. Add the audience mapper and confirm with a decoded token that Order Service now accepts it.
3. Create a duplicated browser flow requiring OTP only for the `SUPPORT` role and test with two users.
4. Write a Testcontainers test (Part 11) that obtains a client credentials token and calls Payment Service.

---

# Part 7: Social Login and Third-Party Authentication

## 7.1 Understanding Social Authentication

**Learning objectives**

- Weigh the benefits and risks of social login.
- Compare provider capabilities.
- Choose between direct integration and brokering through Keycloak.

### Benefits and risks

| Benefits | Risks and costs |
| --- | --- |
| Faster sign-up, fewer abandoned registrations | Dependency on provider availability and policy changes |
| No password for you to store for those users | Account takeover if account linking is careless |
| Provider-grade security (MFA, anomaly detection) | Users lose access if they lose the social account |
| Verified email (for some providers) | Privacy concerns; data minimization rules per provider |

### Providers

| Provider | Protocol | Stable user ID | Email | Notes |
| --- | --- | --- | --- | --- |
| Google | OIDC | `sub` | `email` + `email_verified` | Easiest; Spring has built-in defaults |
| Apple | OIDC | `sub` (per developer team) | May be a private relay address; name only on first login | Client secret is a signed JWT; required by App Store rules if you offer other social logins on iOS |
| GitHub | OAuth 2.0 (no OIDC for user login) | Numeric `id` | Often private: fetch `/user/emails` | Good for developer-facing products |
| Facebook | OAuth 2.0 (Graph API) | `id` (app-scoped) | Optional; user may decline | Requires app review for some permissions and a data deletion callback |

### Two architectures

```mermaid
flowchart LR
    subgraph direct["Direct (Track A)"]
        APP1[identity-service<br/>Spring oauth2Login] --> G1[Google]
        APP1 --> GH1[GitHub]
        APP1 --> FB1[Facebook]
        APP1 --> AP1[Apple]
    end
    subgraph brokered["Brokered (Track B, recommended)"]
        APP2[ShopSphere apps] -->|OIDC only| KC[Keycloak]
        KC --> G2[Google]
        KC --> GH2[GitHub]
        KC --> FB2[Facebook]
        KC --> AP2[Apple]
    end
```

| | Direct | Brokered via Keycloak |
| --- | --- | --- |
| App code per provider | Yes (profile mapping, quirks) | No: apps see uniform Keycloak tokens |
| Account linking | You implement it | First broker login flow |
| Consistent tokens, MFA, roles | You build it | Built in |
| Adding a provider | Code change and deploy | Admin configuration |

Keycloak has built-in identity providers for Google, GitHub and Facebook; Apple is available through community extensions or careful generic OIDC configuration. The sections below show direct integration with Spring Security (to learn the mechanics), noting the Keycloak equivalent.

### Key takeaways

- Social login speeds sign-up but makes account linking security-critical.
- Google and Apple are OIDC; GitHub and Facebook are plain OAuth 2.0 with profile APIs.
- Brokering through Keycloak gives apps one uniform protocol and token format.

---

## 7.2 Google Login Integration

**Learning objectives**

- Register a Google OAuth client and configure Spring Security.
- Use Google-specific options safely.

### Registration (Google Cloud console)

1. Create a project; configure the **OAuth consent screen** (app name, support email, scopes `openid`, `email`, `profile`).
2. Create **OAuth client ID** → Web application.
3. Authorized redirect URI: `https://id.shopsphere.example/login/oauth2/code/google` (and `http://localhost:8081/login/oauth2/code/google` for development).

### Spring configuration

Google is one of Spring Security's `CommonOAuth2Provider`s, so only the credentials are needed:

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: ${GOOGLE_CLIENT_ID}
            client-secret: ${GOOGLE_CLIENT_SECRET}
            scope: openid, email, profile
```

### Google specifics

| Topic | Guidance |
| --- | --- |
| Identity | Use `sub`, never the email, as the provider user ID |
| Email trust | Use `email` only if `email_verified` is true |
| Workspace-only login | Add the `hd` parameter (hosted domain) to the authorization request **and** verify the `hd` claim in the ID token; the parameter alone is only a UI hint |
| Account chooser | `prompt=select_account` |
| Refresh tokens | Only with `access_type=offline`; you rarely need Google API access for login |

```java
// Restrict staff login to the corporate Google Workspace domain
resolver.setAuthorizationRequestCustomizer(c -> c.additionalParameters(p -> p.put("hd", "shopsphere.example")));

// and verify in the user service
if (!"shopsphere.example".equals(oidcUser.getClaimAsString("hd"))) {
    throw new OAuth2AuthenticationException(new OAuth2Error("invalid_domain"));
}
```

Keycloak equivalent: Identity providers → Google, with client ID/secret and optional hosted domain.

### Key takeaways

- Google needs only client ID and secret in Spring thanks to built-in provider defaults.
- Trust `email` only when `email_verified` is true; key accounts on `sub`.
- Enforce Workspace domains by checking the `hd` claim, not just the parameter.

---

## 7.3 GitHub Login Integration

**Learning objectives**

- Configure GitHub login and handle its lack of OIDC.
- Retrieve verified emails.

### Registration

GitHub → Settings → Developer settings → **OAuth Apps** → New: callback URL `https://id.shopsphere.example/login/oauth2/code/github`. (GitHub Apps can also be used; OAuth Apps are simpler for login.)

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          github:
            client-id: ${GITHUB_CLIENT_ID}
            client-secret: ${GITHUB_CLIENT_SECRET}
            scope: read:user, user:email
```

### No OIDC, no guaranteed email

GitHub returns a profile from `https://api.github.com/user`; `email` is null if the user keeps it private. Fetch verified emails explicitly:

```java
@Component
public class GitHubOAuth2UserService extends DefaultOAuth2UserService {

    private final RestClient github = RestClient.create("https://api.github.com");

    @Override
    public OAuth2User loadUser(OAuth2UserRequest request) {
        OAuth2User user = super.loadUser(request);
        if (!"github".equals(request.getClientRegistration().getRegistrationId())) return user;

        List<GitHubEmail> emails = github.get().uri("/user/emails")
                .header(HttpHeaders.AUTHORIZATION, "Bearer " + request.getAccessToken().getTokenValue())
                .header(HttpHeaders.ACCEPT, "application/vnd.github+json")
                .retrieve()
                .body(new ParameterizedTypeReference<>() { });

        Optional<GitHubEmail> primary = emails.stream().filter(e -> e.primary() && e.verified()).findFirst();
        Map<String, Object> attrs = new HashMap<>(user.getAttributes());
        primary.ifPresent(e -> { attrs.put("email", e.email()); attrs.put("email_verified", true); });
        return new DefaultOAuth2User(user.getAuthorities(), attrs, "id");
    }

    record GitHubEmail(String email, boolean primary, boolean verified, String visibility) { }
}
```

| Topic | Guidance |
| --- | --- |
| Provider user ID | Numeric `id` (stable); `login` can change |
| Email | Only primary **verified** emails from `/user/emails` |
| Scopes | `read:user user:email`; never request repo scopes for login |

### Key takeaways

- GitHub is plain OAuth 2.0: profile via the API, numeric `id` as identifier.
- Request `user:email` and use only verified primary emails.
- Use a custom `OAuth2UserService` to enrich GitHub profiles.

---

## 7.4 Facebook Login Integration

**Learning objectives**

- Configure Facebook login and handle optional email.
- Meet Facebook platform requirements.

### Registration

Meta for Developers → create an app → add **Facebook Login** → valid OAuth redirect URI `https://id.shopsphere.example/login/oauth2/code/facebook`. Provide privacy policy and data deletion URLs; switch the app to live mode.

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          facebook:
            client-id: ${FACEBOOK_APP_ID}
            client-secret: ${FACEBOOK_APP_SECRET}
            scope: email, public_profile
```

`CommonOAuth2Provider.FACEBOOK` provides endpoints and a user info URI requesting `id,name,email`. Override `user-info-uri` under `provider.facebook` to pin a Graph API version or request more fields.

### Facebook specifics

| Topic | Guidance |
| --- | --- |
| User ID | App-scoped `id`; different apps see different IDs for the same person |
| Email | May be missing (declined permission or phone-only accounts); ask the user for an email and verify it |
| Data deletion | Facebook requires a data deletion callback or instructions URL; delete or anonymize data when called |
| Permissions beyond basic | Require app review |

### Key takeaways

- Facebook login is OAuth 2.0 with Graph API profile data.
- Be prepared for missing email: collect and verify one yourself.
- Implement the required data deletion callback.

---

## 7.5 Apple Sign-In Overview

**Learning objectives**

- Understand Apple's distinctive requirements.
- Configure Spring Security for Sign in with Apple.

### Apple's differences

| Topic | Apple behavior |
| --- | --- |
| Client ID | A **Services ID** (web) or the bundle ID (native) |
| Client secret | Not a static string: an **ES256-signed JWT** you generate with a private key from the Apple developer account; valid for at most 6 months |
| Name and email | Sent **only on the first authorization**, as a `user` form parameter, not in the ID token for later logins; save it immediately |
| `response_mode` | `form_post` is required when requesting `name` or `email` scopes, so the callback receives a POST |
| Private relay email | Users can hide their address (`...@privaterelay.appleid.com`); you must register your sending domains with Apple to email them |
| Requirement | App Store guidelines require offering Sign in with Apple (or an equivalent privacy-focused option) in iOS apps that offer other third-party logins |

### Client secret generation

```java
@Component
public class AppleClientSecretGenerator {

    private final ECPrivateKey key;            // from the .p8 file, kept in a secrets manager
    private final String teamId;
    private final String keyId;
    private final String servicesId;

    // constructor loading properties omitted

    public String generate() throws JOSEException {
        Instant now = Instant.now();
        JWTClaimsSet claims = new JWTClaimsSet.Builder()
                .issuer(teamId)
                .issueTime(Date.from(now))
                .expirationTime(Date.from(now.plus(Duration.ofDays(150))))     // < 6 months
                .audience("https://appleid.apple.com")
                .subject(servicesId)
                .build();
        SignedJWT jwt = new SignedJWT(new JWSHeader.Builder(JWSAlgorithm.ES256).keyID(keyId).build(), claims);
        jwt.sign(new ECDSASigner(key));
        return jwt.serialize();
    }
}
```

### Spring configuration

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          apple:
            client-id: com.shopsphere.web          # Services ID
            client-secret: ${APPLE_CLIENT_SECRET}   # generated JWT, refreshed by a scheduled job before expiry
            client-authentication-method: client_secret_post
            authorization-grant-type: authorization_code
            redirect-uri: "{baseUrl}/login/oauth2/code/apple"
            scope: openid, name, email
        provider:
          apple:
            issuer-uri: https://appleid.apple.com
```

Add `response_mode=form_post` with an authorization request customizer, and capture the first-time `user` parameter (JSON with `name`) in a filter or success handler before it is lost. A dynamic `ClientRegistrationRepository` that regenerates the secret avoids restarts when it rotates.

Because of these quirks, brokering Apple through Keycloak (or another IdP) keeps the complexity in one place.

### Key takeaways

- Apple's client secret is a short-lived ES256 JWT you must generate and rotate.
- Name and email arrive only on first authorization via a form post: store them then.
- Support private relay emails and consider brokering Apple centrally.

---

## 7.6 OAuth2 Client Registration and Configuration

**Learning objectives**

- Understand registrations vs providers in Spring Boot properties.
- Configure a provider Spring does not know.

### Structure

```yaml
spring:
  security:
    oauth2:
      client:
        registration:                    # one per "login with X" button / API client
          <registration-id>:
            provider: <provider-id>      # defaults to the registration ID
            client-id: ...
            client-secret: ...
            client-authentication-method: client_secret_basic | client_secret_post | private_key_jwt | none
            authorization-grant-type: authorization_code | client_credentials | ...
            redirect-uri: "{baseUrl}/login/oauth2/code/{registrationId}"
            scope: ...
            client-name: "Display name"
        provider:                        # endpoints of an authorization server
          <provider-id>:
            issuer-uri: ...              # OIDC discovery, or the explicit endpoints below
            authorization-uri: ...
            token-uri: ...
            user-info-uri: ...
            jwk-set-uri: ...
            user-name-attribute: ...
```

`google`, `github`, `facebook` and `okta` registrations pick up built-in provider defaults (`CommonOAuth2Provider`).

### A provider without discovery

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          legacy-partner:
            client-id: ${PARTNER_CLIENT_ID}
            client-secret: ${PARTNER_CLIENT_SECRET}
            authorization-grant-type: authorization_code
            redirect-uri: "{baseUrl}/login/oauth2/code/legacy-partner"
            scope: profile
        provider:
          legacy-partner:
            authorization-uri: https://partner.example/oauth/authorize
            token-uri: https://partner.example/oauth/token
            user-info-uri: https://partner.example/api/me
            user-name-attribute: user_id
```

### Programmatic registrations

For registrations loaded from a database (multi-tenant B2B SSO), implement `ClientRegistrationRepository`:

```java
@Bean
ClientRegistrationRepository clientRegistrations(TenantIdpRepository tenants) {
    return registrationId -> tenants.findByRegistrationId(registrationId)
            .map(t -> ClientRegistrations.fromIssuerLocation(t.issuer())     // cache these: discovery is a network call
                    .registrationId(registrationId)
                    .clientId(t.clientId())
                    .clientSecret(t.clientSecret())
                    .scope("openid", "profile", "email")
                    .build())
            .orElse(null);
}
```

Keep client secrets in environment variables or a secrets manager, never in committed YAML.

### Key takeaways

- Registrations describe your client at a provider; providers describe endpoints.
- Use `issuer-uri` when the provider supports discovery; otherwise list endpoints.
- Implement `ClientRegistrationRepository` for dynamic, per-tenant registrations.

---

## 7.7 Social Login using Spring Security

**Learning objectives**

- Combine several social providers with a custom login page.
- Integrate social login with ShopSphere's token issuance (Track A).

### Security configuration

```java
@Bean
@Order(0)
SecurityFilterChain socialLoginChain(HttpSecurity http, SocialUserService socialUsers,
                                     SocialLoginSuccessHandler success) throws Exception {
    http
        .securityMatcher("/login/**", "/oauth2/**", "/auth/social/**")
        .authorizeHttpRequests(auth -> auth.anyRequest().permitAll())
        .oauth2Login(login -> login
            .loginPage("/auth/social/login")                        // custom page with provider buttons
            .userInfoEndpoint(ui -> ui
                .oidcUserService(socialUsers.oidc())                // Google, Apple
                .userService(socialUsers.oauth2()))                 // GitHub, Facebook
            .successHandler(success)
            .failureHandler((req, res, ex) -> res.sendRedirect("/auth/social/login?error")))
        .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED));   // session holds state during the flow
    return http.build();
}
```

```html
<!-- custom login page: links start the flow -->
<a href="/oauth2/authorization/google">Continue with Google</a>
<a href="/oauth2/authorization/apple">Continue with Apple</a>
<a href="/oauth2/authorization/github">Continue with GitHub</a>
<a href="/oauth2/authorization/facebook">Continue with Facebook</a>
```

The OAuth2 login flow needs a short-lived session (to keep `state`, nonce and PKCE verifier between the redirect and the callback), even in otherwise stateless services. Alternatively, store authorization requests in a signed cookie with a custom `AuthorizationRequestRepository`.

### Key takeaways

- `oauth2Login` handles all providers; a custom page lists `/oauth2/authorization/{id}` links.
- Configure both `oidcUserService` and `userService` for OIDC and plain OAuth providers.
- The login flow needs temporary state storage, even for stateless APIs.

---

## 7.8 Handling OAuth2 Callbacks

**Learning objectives**

- Understand what happens at the callback endpoint.
- Hand off to a SPA without leaking tokens.

### Callback processing

```mermaid
sequenceDiagram
    participant P as Provider
    participant B as Browser
    participant F as OAuth2LoginAuthenticationFilter
    participant S as Success handler
    P-->>B: 302 /login/oauth2/code/google?code=...&state=...
    B->>F: GET callback
    F->>F: load saved authorization request, compare state
    F->>P: exchange code (+ PKCE verifier)
    F->>F: validate ID token (OIDC) / load user info
    F->>F: OidcUserService / OAuth2UserService → link or create local account
    F->>S: onAuthenticationSuccess
    S->>S: issue ShopSphere tokens (Track A) via one-time handoff code
    S-->>B: 302 https://shop.example/auth/callback?handoff=X1y2
```

### Error cases

| Error | Cause | Handling |
| --- | --- | --- |
| `access_denied` | User cancelled at the provider | Return to login with a friendly message |
| `authorization_request_not_found` | Session lost (cookie blocked, different domain, expired) | Restart login; check cookie `SameSite` and domain |
| `invalid_state_parameter` | CSRF attempt or stale tab | Restart login |
| `invalid_id_token` | Clock skew, wrong client ID, nonce mismatch | Log and alert; restart |
| Provider down | Timeouts | Show alternatives (email login) |

### Handing tokens to a SPA safely

**Never** put tokens in the redirect URL (`?access_token=...`): URLs leak through history, logs and `Referer`. Options:

```java
@Component
public class SocialLoginSuccessHandler implements AuthenticationSuccessHandler {

    private final HandoffCodeService handoff;      // stores {userId, amr} under a random code for 60 s, single use

    public SocialLoginSuccessHandler(HandoffCodeService handoff) { this.handoff = handoff; }

    @Override
    public void onAuthenticationSuccess(HttpServletRequest req, HttpServletResponse res, Authentication auth)
            throws IOException {
        SocialPrincipal principal = (SocialPrincipal) auth.getPrincipal();
        String code = handoff.create(principal.localUserId(), List.of("fed"));
        req.getSession().invalidate();                                       // flow state no longer needed
        res.sendRedirect("https://shop.example/auth/callback?handoff=" + code);
    }
}

// SPA (or its BFF) then calls:
@PostMapping("/api/auth/social/exchange")
public TokenResponse exchange(@RequestBody HandoffRequest req, HttpServletRequest http) {
    HandoffCodeService.Handoff h = handoff.consume(req.code());             // single use, 60 s
    return tokens.issueTokens(userDetails.byId(h.userId()), h.amr(), ClientInfo.from(http));
}
```

With the BFF pattern (section 5.11) this step disappears: the BFF is the OAuth client and keeps tokens server-side.

### Key takeaways

- The callback filter validates state, exchanges the code and loads the user.
- Handle `access_denied` and lost-session errors gracefully.
- Never pass tokens in URLs; use a single-use handoff code or a BFF.

---

## 7.9 Retrieving User Profiles from Providers

**Learning objectives**

- Normalize differing provider profiles into one model.

### Differences

| Field | Google (OIDC) | Apple (OIDC) | GitHub | Facebook |
| --- | --- | --- | --- | --- |
| ID | `sub` | `sub` | `id` | `id` |
| Email | `email` | `email` (maybe relay) | `/user/emails` | `email` (optional) |
| Email verified | `email_verified` | `email_verified` | `verified` per email | Not provided |
| Name | `name`, `given_name`, `family_name` | First-time `user` form param | `name` (may be null), `login` | `name` |
| Picture | `picture` | None | `avatar_url` | Graph `picture` field |

### Normalization

```java
public record SocialProfile(String provider, String providerUserId, String email, boolean emailVerified,
                            String displayName, String pictureUrl) { }

public interface SocialProfileExtractor {
    String provider();
    SocialProfile extract(OAuth2User user);
}

@Component
class GoogleProfileExtractor implements SocialProfileExtractor {
    public String provider() { return "google"; }
    public SocialProfile extract(OAuth2User u) {
        OidcUser o = (OidcUser) u;
        return new SocialProfile("google", o.getSubject(), o.getEmail(), Boolean.TRUE.equals(o.getEmailVerified()),
                o.getFullName(), o.getPicture());
    }
}

@Component
class GitHubProfileExtractor implements SocialProfileExtractor {
    public String provider() { return "github"; }
    public SocialProfile extract(OAuth2User u) {
        Map<String, Object> a = u.getAttributes();
        String name = Optional.ofNullable((String) a.get("name")).orElse((String) a.get("login"));
        return new SocialProfile("github", String.valueOf(a.get("id")), (String) a.get("email"),
                Boolean.TRUE.equals(a.get("email_verified")), name, (String) a.get("avatar_url"));
    }
}
```

A `Map<String, SocialProfileExtractor>` keyed by registration ID selects the extractor; adding a provider means adding one class.

### Key takeaways

- Providers differ in IDs, email availability, verification and names.
- Normalize into one `SocialProfile` with per-provider extractors.
- Carry `emailVerified` explicitly; downstream logic depends on it.

---

## 7.10 Linking Multiple Social Accounts to One User

**Learning objectives**

- Model linked identities.
- Link and unlink accounts without enabling takeover.

### Model

```sql
CREATE TABLE linked_identity (
    id                UUID PRIMARY KEY,
    user_id           UUID NOT NULL REFERENCES app_user(id) ON DELETE CASCADE,
    provider          VARCHAR(32)  NOT NULL,          -- google, github, apple, facebook
    provider_user_id  VARCHAR(255) NOT NULL,
    email_at_link     VARCHAR(254),
    linked_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_login_at     TIMESTAMPTZ,
    UNIQUE (provider, provider_user_id)              -- one provider identity → one ShopSphere user
);
```

### The takeover risk

```mermaid
sequenceDiagram
    participant A as Attacker
    participant P as Weak provider (unverified emails)
    participant S as ShopSphere
    A->>P: creates account with victim@example.com (not verified)
    A->>S: "Log in with WeakProvider"
    S->>S: email matches existing account → auto-link ✗
    S-->>A: logged in as the victim
```

### Safe linking rules

| Scenario | Rule |
| --- | --- |
| Logged-in user clicks "Connect GitHub" | Link after the OAuth flow completes (the user proved control of both) |
| Social login with an email matching an existing account | **Do not auto-link.** Ask the user to log in with their existing method first (password or emailed link), then link |
| Provider with verified emails you trust (Google with `email_verified`) | Auto-linking is defensible but still risky (lost domains, email reuse); ShopSphere still asks for confirmation via an emailed link |
| Unlinking | Allowed only if another login method remains (password or another linked identity); require recent authentication |
| Every link/unlink | Audit and notify by email |

```java
@Transactional
public void linkToCurrentUser(UUID currentUserId, SocialProfile profile) {
    linkedIdentities.findByProviderAndProviderUserId(profile.provider(), profile.providerUserId())
            .ifPresent(existing -> {
                if (!existing.getUserId().equals(currentUserId)) {
                    throw new IdentityAlreadyLinkedException(profile.provider());   // belongs to someone else
                }
            });
    linkedIdentities.save(LinkedIdentity.of(currentUserId, profile));
    audit.record(AuditEvent.identityLinked(currentUserId, profile.provider()));
    notifications.identityLinked(currentUserId, profile.provider());
}
```

Keycloak equivalent: the first broker login flow's "Confirm link existing account" and "Verify existing account by re-authentication/email" steps, and linked accounts in the account console.

### Key takeaways

- Store linked identities with a unique (provider, provider user ID).
- Never link accounts solely because emails match.
- Unlink only when another login method remains; audit and notify both actions.

---

## 7.11 Creating Application Accounts from Social Profiles

**Learning objectives**

- Provision local accounts from social profiles.

### Provisioning

```java
@Service
public class SocialProvisioningService {

    private final LinkedIdentityRepository identities;
    private final AppUserRepository users;
    private final RoleRepository roles;
    private final OutboxWriter outbox;

    // constructor omitted

    @Transactional
    public ProvisioningResult findOrCreate(SocialProfile profile) {
        Optional<LinkedIdentity> linked = identities.findByProviderAndProviderUserId(
                profile.provider(), profile.providerUserId());
        if (linked.isPresent()) {
            linked.get().touch();
            return ProvisioningResult.returning(linked.get().getUserId());
        }

        if (profile.email() != null && users.existsByEmailIgnoreCase(profile.email())) {
            return ProvisioningResult.requiresLinkConfirmation(profile);          // section 7.10
        }

        AppUser user = AppUser.fromSocial(profile.email(), profile.displayName(),
                profile.emailVerified() ? AccountStatus.ACTIVE : AccountStatus.PENDING_VERIFICATION);
        user.addRole(roles.getByName("CUSTOMER"));
        users.save(user);                                                         // password_hash stays null
        identities.save(LinkedIdentity.of(user.getId(), profile));
        outbox.add("shopsphere.user.events", userRegisteredEvent(user, "social:" + profile.provider()));
        return ProvisioningResult.created(user.getId());
    }
}
```

| Detail | Choice |
| --- | --- |
| Password | None; users can add one later ("set password" sends a verification link) |
| Unverified or missing email | Account pending until the user provides and verifies an email |
| Roles | Default `CUSTOMER`; never derive privileges from provider data |
| Profile picture | Download and re-host or proxy; don't hotlink tracking URLs |

### Key takeaways

- Look up by linked identity first, then decide between create and link confirmation.
- Social accounts have no password; email must still be verified before activation.
- Grant default roles only; never trust provider data for privileges.

---

## 7.12 Handling First-Time and Returning Users

**Learning objectives**

- Route first-time and returning users through the right experience.

### Decision flow

```mermaid
flowchart TD
    CB[Social login callback] --> L{Linked identity exists?}
    L -->|yes| RET[Returning user]
    RET --> ST{Account active?}
    ST -->|yes| MFA{MFA enabled?}
    MFA -->|yes| CH[Second factor challenge]
    MFA -->|no| OK[Sign in]
    CH --> OK
    ST -->|no| BLK[Explain: deactivated / verify email]
    L -->|no| EM{Email matches existing account?}
    EM -->|yes| LINK[Prove ownership of existing account → link]
    EM -->|no| NEW[First-time user]
    NEW --> ONB["Onboarding: accept terms,<br/>complete missing fields, verify email if needed"]
    ONB --> OK
```

| User | Experience |
| --- | --- |
| First time | Short onboarding: terms, missing email, marketing preferences; welcome email |
| Returning | Straight in; update display name or picture if changed at the provider (optional) |
| Returning with MFA enabled in ShopSphere | Social login counts as one factor; ShopSphere still asks for its second factor for sensitive roles |

Social login does not replace your own security policy: staff accounts, for example, may be required to use corporate SSO with MFA, not consumer social providers.

### Key takeaways

- Branch on linked identity, account status and MFA.
- First-time users get onboarding; returning users get a fast path.
- Apply your own MFA and role policies on top of social login.

---

## 7.13 Managing Provider Tokens Securely

**Learning objectives**

- Decide whether to keep provider tokens at all.
- Store and revoke them safely when needed.

### Do you need them?

For **login**, no: after the callback, you need only the profile. Discard provider access tokens (Spring keeps them in the `OAuth2AuthorizedClient` for the session by default).

You need them only for ongoing API access (for example, importing a seller's catalog from their GitHub repository or Google Drive).

### When you keep them

| Practice | How |
| --- | --- |
| Minimal scopes, requested incrementally | Separate "connect Google Drive" registration with the Drive scope, only when the feature is used |
| Encrypt at rest | `JdbcOAuth2AuthorizedClientService` stores tokens in a table; wrap it to encrypt token values with a key from a KMS |
| Never send to browsers | Server-side use only |
| Refresh and handle revocation | Expect `invalid_grant`; ask the user to reconnect |
| Revoke on unlink or account deletion | Call the provider's revocation endpoint and delete stored tokens |

```java
@Bean
OAuth2AuthorizedClientService authorizedClientService(JdbcOperations jdbc, ClientRegistrationRepository regs,
                                                      TextEncryptor encryptor) {
    JdbcOAuth2AuthorizedClientService service = new JdbcOAuth2AuthorizedClientService(jdbc, regs);
    return new EncryptingAuthorizedClientService(service, encryptor);    // decorator encrypting token values
}

@Bean
TextEncryptor tokenEncryptor(@Value("${shopsphere.crypto.token-key}") String password,
                             @Value("${shopsphere.crypto.token-salt}") String hexSalt) {
    return Encryptors.delux(password, hexSalt);            // AES-256-GCM with hex output; keys from a secrets manager
}
```

### Key takeaways

- Login needs only the profile; drop provider tokens afterwards.
- Request API scopes separately and only when needed.
- Encrypt stored provider tokens, keep them server-side, revoke them on unlink.

---

## Part 7 exercises

1. Add Google and GitHub login to `identity-service` and normalize both into `SocialProfile`.
2. Reproduce the email auto-link takeover in a test, then fix it with the confirmation flow.
3. Configure the same providers as identity providers in Keycloak and compare the effort.
4. Implement the handoff-code exchange and confirm tokens never appear in URLs (check browser history and access logs).

---

# Part 8: Two-Factor Authentication (2FA) and Multi-Factor Authentication (MFA)

## 8.1 Introduction to 2FA and MFA

**Learning objectives**

- Explain why passwords alone fail and how MFA helps.
- Rank MFA methods by strength.

### Why MFA

Passwords are phished, reused across sites and leaked in breaches. **Multi-factor authentication** requires proof from two or more independent categories, so a stolen password alone is not enough. **2FA** is MFA with exactly two factors.

### Methods by strength

| Method | Phishing resistant | Notes |
| --- | --- | --- |
| **Passkeys / FIDO2 security keys** (WebAuthn) | **Yes** | Bound to the website's origin; best option |
| TOTP authenticator app | No (codes can be relayed by real-time phishing) | Good, widely supported, offline |
| Push approval (with number matching) | Partially | Needs your own app; beware "MFA fatigue" |
| Email OTP | No | Only as strong as the email account |
| SMS OTP | No | SIM swap and SS7 interception; NIST classifies it as restricted |
| Security questions | No | Not a factor; don't use |

ShopSphere: passkeys or TOTP for staff (required), optional TOTP/passkeys for customers, email OTP as a fallback and for step-up when nothing else is enrolled, SMS only where regulation or audience demands it.

### Key takeaways

- MFA combines factors so that one compromised credential isn't enough.
- Passkeys are phishing resistant; TOTP is a strong baseline; SMS is the weakest.
- Require MFA for privileged users; offer it to everyone.

---

## 8.2 Authentication Factors: Knowledge, Possession, and Inherence

**Learning objectives**

- Classify factors correctly.
- Understand assurance levels.

### Factors

| Factor | "Something you..." | Examples |
| --- | --- | --- |
| Knowledge | know | Password, PIN |
| Possession | have | Phone with authenticator app, security key, SIM (SMS), email inbox (weak) |
| Inherence | are | Fingerprint, face (usually unlocks a possession factor locally) |

Two methods from the **same** category (password + security question) are not MFA. A passkey on a phone unlocked with a fingerprint combines possession and inherence in one step.

### Assurance levels

| Level (NIST AAL) | Requirement | ShopSphere mapping |
| --- | --- | --- |
| AAL1 | Single factor | Browsing, orders for customers without MFA |
| AAL2 | Two factors, approved methods (TOTP, passkeys) | Staff, changing security settings, high-value actions |
| AAL3 | Hardware-bound, phishing-resistant authenticator | Administrators of payment systems |

In tokens, this appears as `acr` (requested/achieved level) and `amr` (methods used).

### Key takeaways

- Factors are knowledge, possession and inherence; MFA needs different categories.
- Assurance levels guide which actions require which strength.
- Express achieved strength in tokens via `acr` and `amr`.

---

## 8.3 Time-Based One-Time Passwords (TOTP)

**Learning objectives**

- Understand the TOTP algorithm (RFC 6238).
- Implement generation and verification with replay protection.

### Algorithm

```mermaid
flowchart LR
    S["Shared secret K<br/>(160-bit, Base32 in the QR code)"] --> H
    T["T = floor(unix time / 30)"] --> H["HMAC-SHA1(K, T as 8-byte big-endian)"]
    H --> DT["Dynamic truncation:<br/>offset = last nibble,<br/>31-bit integer at offset"]
    DT --> MOD["code = integer mod 10^6"]
    MOD --> C["6-digit code, e.g. 492039"]
```

Server and app share K once (enrollment) and both compute the code from the current time. TOTP is HOTP (RFC 4226) with a time-based counter.

### Implementation

```java
public final class Totp {

    private static final int DIGITS = 6;
    private static final int PERIOD_SECONDS = 30;

    private Totp() { }

    public static String code(byte[] secret, long timeStep) {
        try {
            Mac mac = Mac.getInstance("HmacSHA1");
            mac.init(new SecretKeySpec(secret, "HmacSHA1"));
            byte[] hash = mac.doFinal(ByteBuffer.allocate(8).putLong(timeStep).array());
            int offset = hash[hash.length - 1] & 0x0f;
            int binary = ((hash[offset] & 0x7f) << 24)
                    | ((hash[offset + 1] & 0xff) << 16)
                    | ((hash[offset + 2] & 0xff) << 8)
                    | (hash[offset + 3] & 0xff);
            return String.format("%0" + DIGITS + "d", binary % (int) Math.pow(10, DIGITS));
        } catch (GeneralSecurityException e) {
            throw new IllegalStateException(e);
        }
    }

    public static long timeStep(Instant now) {
        return now.getEpochSecond() / PERIOD_SECONDS;
    }
}
```

### Verification with drift window and replay protection

```java
@Service
public class TotpVerifier {

    private static final int WINDOW = 1;                       // accept previous, current, next step (±30 s)
    private final MfaSecretRepository secrets;
    private final Clock clock;

    public TotpVerifier(MfaSecretRepository secrets, Clock clock) { this.secrets = secrets; this.clock = clock; }

    @Transactional
    public boolean verify(UUID userId, String submitted) {
        if (submitted == null || !submitted.matches("\\d{6}")) return false;
        MfaSecret s = secrets.findByUserIdForUpdate(userId).orElseThrow();
        long now = Totp.timeStep(clock.instant());
        for (long step = now - WINDOW; step <= now + WINDOW; step++) {
            String expected = Totp.code(s.decryptedSecret(), step);
            if (MessageDigest.isEqual(expected.getBytes(StandardCharsets.US_ASCII),
                                      submitted.getBytes(StandardCharsets.US_ASCII))) {
                if (step <= s.getLastUsedStep()) return false;        // replay: this or a later code was already used
                s.setLastUsedStep(step);
                return true;
            }
        }
        return false;
    }
}
```

| Detail | Why |
| --- | --- |
| Constant-time comparison | Avoids timing side channels |
| Window ±1 step | Tolerates clock drift; larger windows weaken security |
| Remember last used step | A code cannot be used twice (replay) |
| Limit attempts (e.g. 5, then lock MFA for 15 min) | 6 digits = 1,000,000 combinations; brute force is feasible without limits |
| Secret encrypted at rest | A database leak must not reveal TOTP secrets |

Libraries such as `dev.samstevens.totp` or `com.warrenstrange:googleauth` implement this too; the code above shows exactly what they do.

### Key takeaways

- TOTP = HMAC-SHA1 over a 30-second counter, truncated to 6 digits.
- Verify with a small window, constant-time comparison and replay protection.
- Rate-limit attempts and encrypt secrets at rest.

---

## 8.4 Authenticator Apps

**Learning objectives**

- Generate secrets and provisioning URIs compatible with common authenticator apps.

### Compatibility

Google Authenticator, Microsoft Authenticator, Authy, 1Password, Bitwarden and others all support the same `otpauth://` format. For maximum compatibility use **SHA1, 6 digits, 30 seconds**, the defaults every app supports.

### Secret and URI

```java
@Service
public class TotpEnrollmentService {

    private static final SecureRandom RANDOM = new SecureRandom();
    private final Base32 base32 = new Base32();                   // org.apache.commons.codec.binary.Base32

    public TotpSetup newSetup(String accountEmail) {
        byte[] secret = new byte[20];                             // 160 bits, as recommended by RFC 4226
        RANDOM.nextBytes(secret);
        String encoded = base32.encodeToString(secret).replace("=", "");
        String issuer = "ShopSphere";
        String label = URLEncoder.encode(issuer + ":" + accountEmail, StandardCharsets.UTF_8).replace("+", "%20");
        String uri = "otpauth://totp/" + label
                + "?secret=" + encoded
                + "&issuer=" + URLEncoder.encode(issuer, StandardCharsets.UTF_8)
                + "&algorithm=SHA1&digits=6&period=30";
        return new TotpSetup(secret, encoded, uri);
    }
}
```

```
otpauth://totp/ShopSphere%3Aalice%40example.com?secret=JBSWY3DPEHPK3PXPJBSWY3DPEHPK3PXP&issuer=ShopSphere&algorithm=SHA1&digits=6&period=30
```

The QR code (section 8.9) encodes this URI. Show the Base32 secret as text too, for users who can't scan.

### Key takeaways

- Use the `otpauth://totp/` URI with SHA1, 6 digits, 30 seconds for compatibility.
- Generate 160-bit secrets with `SecureRandom`, Base32-encoded.
- Include issuer and account label so users can tell entries apart.

---

## 8.5 Email OTP Verification

**Learning objectives**

- Implement email OTP as a fallback or step-up factor.

### When to use

| Good for | Not good for |
| --- | --- |
| Fallback when the user has no authenticator yet | Primary MFA for admins |
| Step-up for customers without MFA enrolled | Accounts whose email is the main recovery channel (both factors collapse into one) |
| Confirming new devices | |

### Flow

```mermaid
sequenceDiagram
    participant U as User
    participant API as identity-service
    participant M as Email
    U->>API: login (password OK)
    API->>API: create 6-digit OTP, store hash, 10 min, 5 attempts
    API->>M: "Your ShopSphere code is 481 220"
    API-->>U: 401 mfa-required {method: email, mfaToken}
    U->>API: POST /api/auth/mfa/verify {mfaToken, code}
    API-->>U: tokens (amr: pwd, otp-email)
```

The implementation uses the generic OTP service in section 8.7. Keep emails minimal ("Your code is ...; it expires in 10 minutes; if this wasn't you, change your password") and don't include links that could be phished as "click to approve".

### Key takeaways

- Email OTP is a convenient fallback and step-up method, not strong MFA.
- Store hashed codes with short expiry and attempt limits.
- Keep messages simple and free of approval links.

---

## 8.6 SMS OTP Authentication

**Learning objectives**

- Implement SMS OTP with awareness of its weaknesses.

### Weaknesses

| Threat | Description |
| --- | --- |
| SIM swap | Attacker convinces the carrier to move the number to their SIM |
| SS7 / interception | Telecom network weaknesses allow message interception |
| Malware on phone | Reads incoming SMS |
| SMS pumping fraud | Bots trigger thousands of SMS to premium numbers at your cost |

### Implementation sketch

```java
public interface SmsSender {
    void send(String e164PhoneNumber, String text);
}

@Service
public class SmsOtpService {

    private final OtpService otp;               // section 8.7
    private final SmsSender sms;
    private final RateLimiter perUserLimiter;   // e.g. 3 SMS per 15 minutes per user, plus per-country caps

    // constructor omitted

    public void sendLoginCode(UUID userId, String verifiedPhone) {
        if (!perUserLimiter.tryAcquire(userId)) throw new TooManyRequestsException();
        String code = otp.issue(userId, OtpPurpose.LOGIN_SMS, Duration.ofMinutes(5));
        sms.send(verifiedPhone, "ShopSphere code: " + code + ". Never share it. Valid 5 minutes.");
    }
}
```

| Practice | Why |
| --- | --- |
| Verify the phone number at enrollment (send a code) | Ensure possession |
| Rate-limit per user, IP, and destination country; CAPTCHA before sending | Prevent SMS pumping |
| Offer TOTP or passkeys as better options | Reduce reliance on SMS |
| Notify by email when the phone number changes | Detect SIM swap-related takeovers |
| Use a provider's verification API (Twilio Verify, AWS SNS, Vonage) | Delivery, fraud controls |

### Key takeaways

- SMS OTP is the weakest common MFA; offer stronger options.
- Rate-limit aggressively to prevent fraud and cost abuse.
- Verify numbers at enrollment and alert on changes.

---

## 8.7 OTP Generation, Validation, and Expiration

**Learning objectives**

- Build a reusable OTP service for email and SMS codes.

### Service

```java
@Entity
@Table(name = "one_time_code")
public class OneTimeCode {
    @Id @GeneratedValue(strategy = GenerationType.UUID) private UUID id;
    private UUID userId;
    @Enumerated(EnumType.STRING) private OtpPurpose purpose;   // LOGIN_EMAIL, LOGIN_SMS, STEP_UP, PHONE_VERIFY
    private String codeHash;
    private Instant expiresAt;
    private int attempts;
    private Instant consumedAt;
    // getters, domain methods
}

@Service
public class OtpService {

    private static final SecureRandom RANDOM = new SecureRandom();
    private static final int MAX_ATTEMPTS = 5;
    private final OneTimeCodeRepository codes;
    private final Clock clock;

    public OtpService(OneTimeCodeRepository codes, Clock clock) { this.codes = codes; this.clock = clock; }

    @Transactional
    public String issue(UUID userId, OtpPurpose purpose, Duration ttl) {
        codes.invalidateActive(userId, purpose);                                  // one active code per purpose
        String code = String.format("%06d", RANDOM.nextInt(1_000_000));
        codes.save(new OneTimeCode(userId, purpose, hmac(userId, purpose, code), clock.instant().plus(ttl)));
        return code;
    }

    @Transactional(noRollbackFor = InvalidOtpException.class)                     // keep the attempt count
    public void verify(UUID userId, OtpPurpose purpose, String submitted) {
        OneTimeCode c = codes.findActiveForUpdate(userId, purpose)
                .orElseThrow(() -> new InvalidOtpException("Code expired. Request a new one."));
        if (c.getExpiresAt().isBefore(clock.instant())) throw new InvalidOtpException("Code expired");
        if (c.getAttempts() >= MAX_ATTEMPTS) throw new InvalidOtpException("Too many attempts. Request a new code.");
        c.incrementAttempts();
        if (!MessageDigest.isEqual(c.getCodeHash().getBytes(), hmac(userId, purpose, submitted).getBytes())) {
            throw new InvalidOtpException("Incorrect code");
        }
        c.consume(clock.instant());
    }

    /** Boolean variant for callers that handle failure themselves (e.g. the MFA endpoint, section 8.13). */
    public boolean tryVerify(UUID userId, OtpPurpose purpose, String submitted) {
        try {
            verify(userId, purpose, submitted);
            return true;
        } catch (InvalidOtpException e) {
            return false;
        }
    }

    private String hmac(UUID userId, OtpPurpose purpose, String code) {
        // HMAC with a server-side key: a 6-digit code's plain SHA-256 is trivially brute-forced if the table leaks
        return OtpHmac.compute(userId + ":" + purpose + ":" + code);
    }
}
```

| Parameter | Recommendation |
| --- | --- |
| Length | 6 digits (8 for higher assurance) |
| Expiry | 5 to 10 minutes |
| Attempts | 3 to 5 per code |
| Issuance rate | e.g. 5 codes per hour per user |
| Storage | Keyed HMAC, not the plain code; plain hashes of 6-digit codes are reversible by brute force |
| Binding | Code bound to user and purpose (a login code can't confirm a phone change) |

### Key takeaways

- One active code per user and purpose; short expiry; limited attempts.
- Store keyed HMACs, compare in constant time.
- Bind codes to their purpose and rate-limit issuance.

---

## 8.8 Backup and Recovery Codes

**Learning objectives**

- Provide account recovery when the second factor is lost.

### Backup codes

```java
@Service
public class RecoveryCodeService {

    private static final SecureRandom RANDOM = new SecureRandom();
    private static final char[] ALPHABET = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789".toCharArray();   // no 0/O, 1/I
    private final RecoveryCodeRepository repo;
    private final PasswordEncoder encoder;            // slow hash: codes are long-lived

    // constructor omitted

    @Transactional
    public List<String> regenerate(UUID userId) {
        repo.deleteAllByUserId(userId);
        List<String> codes = new ArrayList<>();
        for (int i = 0; i < 10; i++) {
            String code = randomGroup(5) + "-" + randomGroup(5);          // e.g. K7QXM-3PZR9
            repo.save(new RecoveryCode(userId, encoder.encode(code)));
            codes.add(code);
        }
        return codes;                                                     // shown once; user stores them safely
    }

    @Transactional
    public boolean consume(UUID userId, String submitted) {
        String normalized = submitted.trim().toUpperCase(Locale.ROOT);
        for (RecoveryCode c : repo.findUnusedByUserId(userId)) {
            if (encoder.matches(normalized, c.getHash())) {
                c.markUsed();
                return true;
            }
        }
        return false;
    }

    private String randomGroup(int len) {
        StringBuilder sb = new StringBuilder(len);
        for (int i = 0; i < len; i++) sb.append(ALPHABET[RANDOM.nextInt(ALPHABET.length)]);
        return sb.toString();
    }
}
```

| Rule | Why |
| --- | --- |
| 10 single-use codes, about 50 bits each | Enough for occasional recovery; infeasible to guess |
| Hashed with a slow hash | They are long-lived credentials |
| Shown once, downloadable/printable | User keeps them offline |
| Using one notifies the user and prompts re-enrollment | Detects misuse; restores proper MFA |
| Regenerating invalidates the old set | Lost printouts become useless |

### When codes are lost too

Account recovery is the weakest point of MFA. ShopSphere's process: identity verification by support with evidence (order history, payment method details), a waiting period (e.g. 72 hours with notifications to all contacts), then MFA reset. Never let support bypass MFA on a phone call alone.

### Key takeaways

- Issue 10 single-use, high-entropy recovery codes, hashed and shown once.
- Notify on use and prompt re-enrollment.
- Make manual recovery slow, verified and noisy, because attackers target it.

---

## 8.9 QR Code Generation for Authenticator Setup

**Learning objectives**

- Generate a QR code for the `otpauth://` URI.

### With ZXing

```xml
<dependency>
  <groupId>com.google.zxing</groupId>
  <artifactId>javase</artifactId>
  <version>${zxing.version}</version>
</dependency>
```

```java
@Component
public class QrCodeGenerator {

    public String pngDataUri(String content, int size) {
        try {
            BitMatrix matrix = new QRCodeWriter().encode(content, BarcodeFormat.QR_CODE, size, size,
                    Map.of(EncodeHintType.MARGIN, 1, EncodeHintType.ERROR_CORRECTION, ErrorCorrectionLevel.M));
            ByteArrayOutputStream out = new ByteArrayOutputStream();
            MatrixToImageWriter.writeToStream(matrix, "PNG", out);
            return "data:image/png;base64," + Base64.getEncoder().encodeToString(out.toByteArray());
        } catch (WriterException | IOException e) {
            throw new IllegalStateException("QR generation failed", e);
        }
    }
}
```

### Rules

| Rule | Why |
| --- | --- |
| Generate the QR code server-side, return it once in the enrollment response | No third-party QR services (they would see the secret) |
| `Cache-Control: no-store` on the response | Not cached by browsers or proxies |
| Never log the URI or secret | It **is** the second factor |
| Pending secret until confirmed | Activate only after the user proves the app works (section 8.10) |

### Key takeaways

- Encode the `otpauth://` URI as a QR code with ZXing, server-side.
- Never send the secret to third-party services or logs.
- Return it once with no-store caching.

---

## 8.10 Enabling and Disabling 2FA

**Learning objectives**

- Implement a safe enrollment and removal lifecycle.

### Enrollment

```mermaid
sequenceDiagram
    participant U as User (logged in)
    participant API as identity-service
    U->>API: POST /api/account/mfa/totp/setup (recent auth required)
    API->>API: create PENDING secret (encrypted)
    API-->>U: {qrCode, secret} (no-store)
    U->>U: scans with authenticator app
    U->>API: POST /api/account/mfa/totp/confirm {code}
    API->>API: verify code against pending secret → ACTIVE, mfaEnabled = true
    API-->>U: {recoveryCodes: [...]} (shown once)
    API->>API: revoke other sessions, notify by email
```

```java
@PostMapping("/api/account/mfa/totp/confirm")
public RecoveryCodesResponse confirm(@AuthenticationPrincipal Jwt jwt, @RequestBody @Valid CodeRequest req) {
    UUID userId = UUID.fromString(jwt.getSubject());
    if (!totpEnrollment.confirm(userId, req.code())) {
        throw new InvalidOtpException("Code doesn't match. Check your device's time and try again.");
    }
    List<String> codes = recoveryCodes.regenerate(userId);
    refreshTokens.revokeAllExcept(userId, UUID.fromString(jwt.getClaimAsString("sid")), "mfa-enabled");
    notifications.mfaEnabled(userId);
    return new RecoveryCodesResponse(codes);
}
```

### Disabling

| Requirement | Why |
| --- | --- |
| Recent authentication with password **and** a current TOTP or recovery code | Someone with a stolen session must not remove MFA |
| Not allowed for roles where MFA is mandatory | Policy enforcement |
| Email notification to the account owner | Detection |
| Delete the secret and recovery codes | No dormant secrets |
| Audit event | Accountability |

### Enforcement by role

```java
// at login: staff without MFA must enroll before getting full tokens
if (user.requiresMfa() && !mfa.isEnabled(user.id())) {
    return tokens.issueRestricted(user, Set.of("mfa:enroll"));   // token usable only for enrollment endpoints
}
```

### Key takeaways

- Activate MFA only after confirming a code from the new authenticator.
- Issue recovery codes at activation; notify and revoke other sessions.
- Removing MFA needs password plus second factor, and is blocked for roles that require MFA.

---

## 8.11 Step-Up Authentication for Sensitive Operations

**Learning objectives**

- Require stronger or more recent authentication for specific actions.
- Implement step-up with JWT claims, Spring Security 7 factors and Keycloak.

### The idea

Not every action needs the same assurance. Browsing needs a session; changing the payout bank account needs MFA **within the last few minutes**.

| Operation | Requirement |
| --- | --- |
| View orders | Authenticated |
| Change email or password, disable MFA | Authenticated within 10 minutes |
| Change payout bank account (sellers), refunds above €500 (support) | MFA within 5 minutes |
| Admin user management | MFA (AAL2+) in the current session |

### Step-up with JWT claims (resource servers)

The token carries `amr` and `auth_time` (Keycloak includes `auth_time` and `acr`; `identity-service` adds them too). A reusable authorization manager:

```java
public final class RecentMfaAuthorizationManager<T> implements AuthorizationManager<T> {

    private final Duration maxAge;
    private final Clock clock;

    public RecentMfaAuthorizationManager(Duration maxAge, Clock clock) { this.maxAge = maxAge; this.clock = clock; }

    @Override
    public AuthorizationResult authorize(Supplier<? extends Authentication> authentication, T object) {
        if (!(authentication.get() instanceof JwtAuthenticationToken jwtAuth)) return new AuthorizationDecision(false);
        Jwt jwt = jwtAuth.getToken();
        List<String> amr = Optional.ofNullable(jwt.getClaimAsStringList("amr")).orElse(List.of());
        Instant authTime = Optional.ofNullable(jwt.getClaimAsInstant("auth_time")).orElse(Instant.EPOCH);
        boolean mfa = amr.contains("otp") || amr.contains("hwk") || amr.contains("mfa");
        boolean recent = authTime.isAfter(clock.instant().minus(maxAge));
        if (mfa && recent) return new AuthorizationDecision(true);
        throw new InsufficientUserAuthenticationException("mfa", maxAge);     // mapped to a step-up challenge below
    }
}
```

`InsufficientUserAuthenticationException` is a custom subclass of `AuthenticationException`, so `ExceptionTranslationFilter` routes it to the authentication entry point. A small custom entry point writes the challenge below when it sees this exception type, and delegates to `BearerTokenAuthenticationEntryPoint` otherwise.

```java
.requestMatchers(HttpMethod.PUT, "/api/sellers/*/payout-account")
    .access(new RecentMfaAuthorizationManager<>(Duration.ofMinutes(5), clock))
```

The API responds with the standard **step-up challenge** (RFC 9470, OAuth 2.0 Step Up Authentication Challenge):

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="insufficient_user_authentication",
  error_description="A recent multi-factor authentication is required",
  acr_values="mfa", max_age=300
```

The client then re-authenticates at the authorization server with `acr_values=mfa&max_age=300` (or `prompt=login`) and retries with the new token.

### Step-up in Spring Security 7 (session-based apps)

Spring Security 7 records each factor as a `FactorGrantedAuthority` (`FACTOR_PASSWORD`, `FACTOR_OTT`, `FACTOR_WEBAUTHN`, ...) with the time it was granted. Authorization rules can require specific factors, and recent versions can require that a factor was obtained within a time window; when a factor is missing, Spring Security redirects to the page that obtains it:

```java
@Bean
SecurityFilterChain web(HttpSecurity http) throws Exception {
    var mfa = AuthorizationManagerFactories.multiFactor()
            .requireFactors(FactorGrantedAuthority.PASSWORD_AUTHORITY, FactorGrantedAuthority.OTT_AUTHORITY)
            .build();
    http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/account/security/**").access(mfa.authenticated())   // both factors for this area
            .anyRequest().authenticated())
        .formLogin(Customizer.withDefaults())
        .oneTimeTokenLogin(Customizer.withDefaults());
    return http.build();
}
```

The exact builder methods for time-bounded factors evolve between 7.x releases; check the "Multi-Factor Authentication" chapter of the reference for your version.

### Step-up with Keycloak

Configure **Levels of Authentication** (section 8.12): the client requests `acr_values=gold` (MFA) or `claims` with `acr` essential; Keycloak runs only the missing steps if the session already has level 1, and issues a token with `acr: "gold"`. In Spring, add the parameters when starting a new authorization:

```java
resolver.setAuthorizationRequestCustomizer(c -> {
    if (stepUpRequested()) c.additionalParameters(p -> { p.put("acr_values", "gold"); p.put("max_age", "300"); });
});
```

### Key takeaways

- Step-up raises assurance only where needed, based on `amr`, `acr` and `auth_time`.
- Resource servers signal with RFC 9470 `insufficient_user_authentication` challenges.
- Spring Security 7 factor authorities and Keycloak levels of authentication implement step-up natively.

---

## 8.12 MFA Integration with Keycloak

**Learning objectives**

- Configure OTP, passkeys, conditional MFA and levels of authentication in Keycloak.

### OTP policy (Authentication → Policies → OTP Policy)

| Setting | Value |
| --- | --- |
| Type | Time-based |
| Algorithm | SHA1 (maximum compatibility) |
| Digits | 6 |
| Period | 30 s |
| Look-around window | 1 |
| Supported applications | Google Authenticator, Microsoft Authenticator, FreeOTP |

### Requiring MFA

| Who | How |
| --- | --- |
| Everyone | Required action **Configure OTP** as default action, and OTP Form required in the browser flow |
| Only staff | Conditional subflow: "Condition - User Role" (SUPPORT, ADMIN) → OTP Form (section 6.15) |
| Only users who enrolled | Built-in "Browser - Conditional OTP" subflow (condition: user configured) |
| Per client | Bind a stricter flow to `shopsphere-admin` via the client's Authentication flow overrides |

### Passkeys

Recent Keycloak versions integrate passkeys into the default login forms: enable passkeys in the realm, configure the WebAuthn passwordless policy (relying party ID `shopsphere.example`, user verification required), and add the **WebAuthn Register Passwordless** required action so users can enroll.

### Levels of authentication (step-up)

```mermaid
flowchart TB
    F["Browser flow (step-up)"] --> C1["Conditional subflow 1<br/>Condition - Level of Authentication = 1"]
    C1 --> PW[Username Password Form]
    F --> C2["Conditional subflow 2<br/>Condition - Level of Authentication = 2"]
    C2 --> OTP[OTP Form or WebAuthn]
```

1. Realm settings → **ACR to LoA mapping**: `silver` → 1, `gold` → 2.
2. Build the flow above (duplicate the browser flow, add conditions with "Max age" for re-authentication).
3. Clients request `acr_values=gold` for sensitive operations; tokens carry `acr: "gold"`.
4. Resource servers check `acr` (and `auth_time`) as in section 8.11.

### Brute force and OTP

Keycloak's brute force detection covers OTP failures too. Combine with the OTP look-around window of 1 to keep guessing infeasible.

### Key takeaways

- Configure the OTP policy, then require OTP for everyone, roles, or clients via flows.
- Enable passkeys for phishing-resistant MFA and passwordless login.
- Use ACR-to-LoA mappings and conditional flows for step-up.

---

## 8.13 Custom MFA Implementation using Spring Security

**Learning objectives**

- Implement MFA for a REST API with a challenge token.
- Use Spring Security 7's built-in MFA for session-based apps.

### Option A: REST API with a challenge token (identity-service)

```mermaid
sequenceDiagram
    participant C as Client
    participant API as identity-service
    C->>API: POST /api/auth/login {email, password}
    API->>API: password OK, MFA enabled
    API-->>C: 401 {type: mfa-required, mfaToken (JWT, aud=mfa, 5 min), methods: [totp, recovery, email]}
    C->>API: POST /api/auth/mfa/verify {mfaToken, method: totp, code}
    API->>API: validate mfaToken (signature, aud=mfa, exp, unused jti)
    API->>API: verify TOTP (window, replay, attempt limit)
    API-->>C: 200 access + refresh tokens (amr: [pwd, otp])
```

```java
@Service
public class MfaChallengeService {

    private final JwtEncoder encoder;
    private final JwtDecoder mfaDecoder;          // separate decoder requiring aud = "mfa"
    private final UsedJtiStore usedJtis;          // Redis, TTL = token lifetime
    private final Clock clock;

    // constructor omitted

    public String issueChallengeToken(UUID userId, ClientInfo client) {
        Instant now = clock.instant();
        JwtClaimsSet claims = JwtClaimsSet.builder()
                .issuer("https://id.shopsphere.example")
                .subject(userId.toString())
                .audience(List.of("mfa"))                             // cannot be used as an API access token
                .issuedAt(now)
                .expiresAt(now.plus(Duration.ofMinutes(5)))
                .id(UUID.randomUUID().toString())
                .claim("amr", List.of("pwd"))
                .claim("cfp", client.fingerprint())                   // bind to the client that logged in
                .build();
        return encoder.encode(JwtEncoderParameters.from(JwsHeader.with(SignatureAlgorithm.RS256).build(), claims))
                .getTokenValue();
    }

    public UUID validateChallenge(String token, ClientInfo client) {
        Jwt jwt = mfaDecoder.decode(token);
        if (!client.fingerprint().equals(jwt.getClaimAsString("cfp"))) throw new BadCredentialsException("Invalid MFA session");
        if (!usedJtis.markUsedIfNew(jwt.getId(), jwt.getExpiresAt())) throw new BadCredentialsException("MFA session already used");
        return UUID.fromString(jwt.getSubject());
    }
}

@PostMapping("/api/auth/mfa/verify")
public TokenResponse verify(@Valid @RequestBody MfaVerifyRequest req, HttpServletRequest http) {
    ClientInfo client = ClientInfo.from(http);
    UUID userId = mfaChallenges.validateChallenge(req.mfaToken(), client);
    mfaAttempts.checkNotLocked(userId);
    boolean ok = switch (req.method()) {
        case TOTP -> totp.verify(userId, req.code());
        case RECOVERY -> recoveryCodes.consume(userId, req.code());
        case EMAIL -> otpService.tryVerify(userId, OtpPurpose.LOGIN_EMAIL, req.code());
    };
    if (!ok) {
        mfaAttempts.recordFailure(userId);           // lock MFA after 5 failures; notify user
        throw new BadCredentialsException("Invalid code");
    }
    mfaAttempts.reset(userId);
    String amr2 = req.method() == MfaMethod.TOTP ? "otp" : req.method() == MfaMethod.EMAIL ? "otp-email" : "rc";
    return tokens.issueTokens(userDetails.byId(userId), List.of("pwd", amr2), client);
}
```

Design points: the challenge token's distinct audience prevents it from working on APIs; single use and short expiry stop replay; the client fingerprint binding prevents handing the challenge to another device; MFA failures have their own lockout.

Because `validateChallenge` marks the token used before the code is checked, a mistyped code forces a fresh login. To allow retries, mark the challenge as used only on success and count failed attempts per `jti` instead.

### Option B: Spring Security 7 built-in MFA (session-based web apps)

```java
@Configuration
@EnableWebSecurity
@EnableMultiFactorAuthentication(authorities = {
        FactorGrantedAuthority.PASSWORD_AUTHORITY,
        FactorGrantedAuthority.OTT_AUTHORITY })
public class AdminConsoleSecurityConfig {

    @Bean
    SecurityFilterChain web(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/login/**", "/ott/**").permitAll()
                .anyRequest().authenticated())                       // now implicitly requires both factors
            .formLogin(Customizer.withDefaults())                    // grants FACTOR_PASSWORD
            .oneTimeTokenLogin(Customizer.withDefaults());           // grants FACTOR_OTT (code or link sent by email)
        return http.build();
    }

    @Bean
    OneTimeTokenGenerationSuccessHandler ottSuccessHandler(EmailSender email) {
        return new EmailOneTimeTokenHandler(email);   // sends the token, redirects to the "check your email" page
    }
}
```

After the password step, the user has `FACTOR_PASSWORD` only; any protected page requires both, so Spring Security redirects to the one-time token page automatically. The same model supports `FACTOR_WEBAUTHN` (passkeys) and `FACTOR_X509`, and you can require MFA selectively per path with `AuthorizationManagerFactories.multiFactor()` (section 8.11), or conditionally (for example only for users who registered a passkey) in recent versions.

### Which to choose

| Situation | Approach |
| --- | --- |
| Keycloak is the IdP | Configure MFA in Keycloak; apps check `amr`/`acr` |
| Server-rendered or BFF app with its own login | Spring Security 7 built-in MFA |
| Stateless REST login in a custom identity service | Challenge-token flow (Option A) |

### Key takeaways

- For REST, issue a short-lived, single-use, audience-restricted challenge token after the password.
- Spring Security 7 models MFA as factor authorities and redirects to missing factors automatically.
- With Keycloak, configure MFA there and only check token claims in applications.

---

## Part 8 exercises

1. Implement `Totp.code` and verify it against RFC 6238 test vectors (Appendix B of the RFC).
2. Build the enrollment flow with QR code and recovery codes; test with a real authenticator app.
3. Add `RecentMfaAuthorizationManager` to the payout endpoint and return an RFC 9470 challenge.
4. Configure Keycloak levels of authentication and make the admin BFF request `acr_values=gold`.

---

# Part 9: Advanced Application Security

## 9.1 Password Policies and Password Strength Validation

**Learning objectives**

- Express a password policy consistently across Spring and Keycloak.
- Give users useful feedback.

Section 2.2 covered the reasoning (length over complexity, breach checks, no forced rotation). This section makes the policy operational.

### One policy, two enforcement points

| Rule | `identity-service` | Keycloak password policy |
| --- | --- | --- |
| Minimum length 12 | `PasswordPolicy` | `length(12)` |
| Maximum length 128 | `PasswordPolicy` | `maxLength(128)` |
| Not username/email | zxcvbn user inputs | `notUsername and notEmail` |
| Not recently used | `password_history` table (hashes of last 5) | `passwordHistory(5)` |
| Not breached | `CompromisedPasswordChecker` | Custom policy SPI or a password blacklist file (`passwordBlacklist(...)`) |
| Strength estimate | zxcvbn score ≥ 3 | Theme-side meter (zxcvbn in the login page JavaScript) |

### Feedback

```json
// 400 Bad Request
{
  "type": "https://shopsphere.example/problems/weak-password",
  "title": "Password does not meet the policy",
  "status": 400,
  "violations": [
    "Use at least 12 characters",
    "This password appeared in a data breach"
  ]
}
```

Client-side meters improve UX, but the server is the only enforcement point. Show requirements before the user types, not only after failure.

### Key takeaways

- Encode the same policy in your service and in Keycloak.
- Breach checks and history checks matter more than character classes.
- Validate on the server; use client-side meters for guidance.

---

## 9.2 Brute-Force Protection and Rate Limiting

**Learning objectives**

- Layer rate limiting at the gateway, the service and the identity provider.
- Defend against credential stuffing and password spraying.

### Attack types

| Attack | Pattern | Defense |
| --- | --- | --- |
| Brute force | Many passwords against one account | Account lockout/throttling (section 2.6) |
| Password spraying | One common password against many accounts | Per-IP limits, breached-password policy, anomaly detection |
| Credential stuffing | Leaked email/password pairs from other sites | Breach checks, MFA, bot detection, per-IP and per-ASN limits |
| OTP guessing | Many codes for one MFA challenge | Attempt limits per challenge and per user |
| Enumeration | Probing which emails exist | Uniform responses (sections 2.1, 2.3) |

### Layered limits

```mermaid
flowchart LR
    C[Client] --> WAF["CDN / WAF<br/>bot detection, IP reputation"]
    WAF --> GW["Gateway<br/>RequestRateLimiter (Redis):<br/>/api/auth/** 10 req/min per IP"]
    GW --> IAM["identity-service<br/>Bucket4j: 5 logins/min per email<br/>+ lockout"]
    IAM --> KC["Keycloak brute force detection<br/>(when Keycloak handles login)"]
```

### Gateway limit

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: auth
              uri: lb://identity-service
              predicates: [ Path=/api/auth/** ]
              filters:
                - name: RequestRateLimiter
                  args:
                    redis-rate-limiter.replenishRate: 5
                    redis-rate-limiter.burstCapacity: 10
                    key-resolver: "#{@clientIpKeyResolver}"
```

### Service-level limit with Bucket4j

```java
@Component
public class LoginRateLimiter {

    private final ProxyManager<String> buckets;          // Bucket4j backed by Redis (shared across instances)
    private final BucketConfiguration perEmail = BucketConfiguration.builder()
            .addLimit(limit -> limit.capacity(5).refillGreedy(5, Duration.ofMinutes(1)))
            .build();

    public LoginRateLimiter(ProxyManager<String> buckets) { this.buckets = buckets; }

    public void check(String email) {
        String key = "login:" + Sha256.hex(email.toLowerCase(Locale.ROOT));
        if (!buckets.builder().build(key, () -> perEmail).tryConsume(1)) {
            throw new TooManyRequestsException(Duration.ofMinutes(1));   // 429 + Retry-After
        }
    }
}
```

### Keycloak brute force detection (Realm settings → Security defenses)

| Setting | ShopSphere |
| --- | --- |
| Mode | Lockout temporarily |
| Max login failures | 5 |
| Wait increment | 1 minute, growing |
| Max wait | 15 minutes |
| Failure reset time | 12 hours |
| Quick login check | 1 second (blocks rapid-fire attempts) |
| Permanent lockout | Off (avoids attacker-induced denial of service) |

### Key takeaways

- Different attacks need different limits: per account, per IP, per challenge.
- Layer WAF, gateway, service and IdP protections.
- Return 429 with `Retry-After`; avoid permanent lockouts.

---

## 9.3 Login Attempt Monitoring

**Learning objectives**

- Turn authentication events into metrics and alerts.
- Detect attack patterns.

### Metrics

```java
@Component
public class AuthenticationMetrics {

    private final MeterRegistry registry;

    public AuthenticationMetrics(MeterRegistry registry) { this.registry = registry; }

    @EventListener
    public void success(AuthenticationSuccessEvent e) {
        registry.counter("shopsphere.auth.attempts", "outcome", "success",
                "method", e.getAuthentication().getClass().getSimpleName()).increment();
    }

    @EventListener
    public void failure(AbstractAuthenticationFailureEvent e) {
        registry.counter("shopsphere.auth.attempts", "outcome", "failure",
                "reason", e.getException().getClass().getSimpleName()).increment();
    }
}
```

Avoid high-cardinality tags (emails, IPs) on metrics; put those in logs and audit events.

### Detection rules

| Signal | Possible attack | Alert |
| --- | --- | --- |
| Failure rate > 5× baseline | Credential stuffing | Page security on-call |
| One IP, failures across > 20 accounts in 10 min | Password spraying | Block IP at WAF, alert |
| One account, failures from > 10 IPs | Distributed brute force | Lock + notify user |
| Successful login from a new country right after failures | Account takeover | Step-up MFA, notify user |
| Refresh token reuse detected | Token theft | Alert, revoke family (automatic) |
| Burst of MFA failures | OTP guessing or MFA fatigue | Lock MFA, notify |

```yaml
- alert: AuthFailureSpike
  expr: sum(rate(shopsphere_auth_attempts_total{outcome="failure"}[5m]))
        > 5 * sum(rate(shopsphere_auth_attempts_total{outcome="failure"}[1d] offset 1d))
  for: 10m
  labels: { severity: critical }
  annotations:
    summary: "Authentication failures at 5x normal: possible credential stuffing"
```

Keycloak publishes login events (`LOGIN_ERROR`, `CODE_TO_TOKEN_ERROR`...) that you ship to the same SIEM via an event listener; recent versions also expose metrics for these events.

### Key takeaways

- Count authentication outcomes as metrics; keep identities in logs, not metric tags.
- Alert on rate anomalies and cross-account patterns.
- Correlate with Keycloak events in a SIEM.

---

## 9.4 Session Fixation Protection

**Learning objectives**

- Explain session fixation.
- Ensure custom login endpoints keep Spring's protection.

### The attack

```mermaid
sequenceDiagram
    participant A as Attacker
    participant V as Victim
    participant S as Server
    A->>S: GET / → session ID = ABC
    A->>V: link with session ABC fixed (e.g. via a subdomain cookie)
    V->>S: logs in using session ABC
    S-->>V: logged in (session ABC is now authenticated) ✗
    A->>S: request with session ABC → acts as the victim
```

### Spring's protection

`sessionFixation().changeSessionId()` is the default: on authentication, the servlet session ID changes (the old one becomes useless) while attributes are kept.

| Option | Behavior |
| --- | --- |
| `changeSessionId()` (default) | New ID, same session |
| `newSession()` | New session, attributes not copied (except Spring Security's) |
| `migrateSession()` | New session, attributes copied |
| `none()` | No protection; don't use |

### Custom login endpoints

Built-in mechanisms (form login, OAuth2 login) apply the strategy automatically. A custom session-based REST login must do it explicitly, and in Spring Security 6+ it must also **save** the security context itself:

```java
@PostMapping("/web/login")
public ResponseEntity<Void> login(@RequestBody LoginRequest req, HttpServletRequest request, HttpServletResponse response) {
    Authentication auth = authManager.authenticate(
            UsernamePasswordAuthenticationToken.unauthenticated(req.email(), req.password()));
    sessionAuthenticationStrategy.onAuthentication(auth, request, response);   // changes the session ID
    SecurityContext context = SecurityContextHolder.createEmptyContext();
    context.setAuthentication(auth);
    SecurityContextHolder.setContext(context);
    securityContextRepository.saveContext(context, request, response);         // HttpSessionSecurityContextRepository
    return ResponseEntity.noContent().build();
}
```

Also set session cookies to `HttpOnly`, `Secure`, `SameSite=Lax` and use the `__Host-` prefix where possible:

```yaml
server:
  servlet:
    session:
      cookie:
        name: __Host-SESSION
        http-only: true
        secure: true
        same-site: lax
      timeout: 30m
```

### Key takeaways

- Session fixation reuses a session ID set before login; changing the ID on login defeats it.
- Spring does this by default for built-in login mechanisms.
- Custom login endpoints must apply the session strategy and save the context explicitly.

---

## 9.5 Protection Against CSRF, XSS, and Clickjacking

**Learning objectives**

- Apply layered defenses for the three classic browser attacks.

### CSRF (recap)

Covered in section 1.9: required for cookie-based authentication; use Spring's CSRF support (`csrf.spa()` for SPAs) plus `SameSite` cookies.

### XSS

Cross-site scripting injects script into pages viewed by other users (product reviews, seller descriptions, support chat).

| Defense | Implementation |
| --- | --- |
| Context-aware output encoding | Thymeleaf `th:text` (escapes); React/Angular escape by default; never `innerHTML`/`dangerouslySetInnerHTML` with user input |
| Sanitize rich text | OWASP Java HTML Sanitizer with an allowlist policy |
| Content-Security-Policy | No inline scripts, `script-src 'self'` with nonces if needed |
| HttpOnly cookies | Scripts can't read session cookies |
| Correct `Content-Type` + `nosniff` | JSON never rendered as HTML |
| Validate input | Reject unexpected formats early (not a substitute for encoding) |

```java
public final class ReviewSanitizer {

    private static final PolicyFactory POLICY = Sanitizers.FORMATTING.and(Sanitizers.LINKS).and(Sanitizers.BLOCKS);

    public static String sanitize(String untrustedHtml) {
        return POLICY.sanitize(untrustedHtml);          // strips scripts, event handlers, javascript: URLs
    }
}
```

### Clickjacking

An attacker frames your page invisibly and tricks users into clicking (for example "confirm payment").

```java
http.headers(h -> h
    .frameOptions(f -> f.deny())
    .contentSecurityPolicy(csp -> csp.policyDirectives("frame-ancestors 'none'")));
```

Use `frame-ancestors 'self'` or specific origins only if you embed your own pages.

### Key takeaways

- CSRF: tokens for cookie-authenticated requests plus SameSite cookies.
- XSS: encode output, sanitize rich text, enforce CSP, keep cookies HttpOnly.
- Clickjacking: `frame-ancestors 'none'` and `X-Frame-Options: DENY`.

---

## 9.6 SQL Injection Prevention

**Learning objectives**

- Write injection-safe data access with JPA and JDBC.
- Handle dynamic queries and sorting safely.

### Safe and unsafe

```java
// ✗ Vulnerable: string concatenation
String jpql = "SELECT o FROM Order o WHERE o.status = '" + status + "'";
em.createQuery(jpql).getResultList();

// ✓ Parameter binding (JPA)
em.createQuery("SELECT o FROM Order o WHERE o.status = :status", Order.class)
  .setParameter("status", status).getResultList();

// ✓ Spring Data derived queries and @Query with parameters
@Query("SELECT o FROM Order o WHERE o.customerId = :customerId AND o.status = :status")
List<Order> find(@Param("customerId") UUID customerId, @Param("status") OrderStatus status);

// ✓ JdbcClient
jdbc.sql("SELECT * FROM orders WHERE customer_id = :c").param("c", customerId).query(Order.class).list();
```

### Dynamic sorting and filtering

Identifiers (column names, sort directions) cannot be bound as parameters. Use allowlists:

```java
private static final Map<String, String> SORTABLE = Map.of(
        "date", "createdAt", "total", "total", "status", "status");

public Page<OrderView> search(OrderSearch q, String sortKey, Sort.Direction dir, int page, int size) {
    String property = Optional.ofNullable(SORTABLE.get(sortKey))
            .orElseThrow(() -> new BadRequestException("Unsupported sort: " + sortKey));
    Pageable pageable = PageRequest.of(page, Math.min(size, 100), Sort.by(dir, property));
    return orders.findAll(OrderSpecifications.matching(q), pageable).map(OrderView::from);   // Criteria API: parameterized
}
```

Spring Data validates `Sort` properties against the entity model for derived and Criteria queries, but **not** for native queries; never pass raw user input into native `ORDER BY`.

### Defense in depth

| Layer | Measure |
| --- | --- |
| Database account | Least privilege: no DDL, no access to other schemas |
| Separate accounts | Read-only account for reporting |
| Errors | No SQL errors in API responses |
| Testing | SAST rules and ZAP active scans (section 11.10) |

The same rules apply to other injection types: LDAP filters, OS commands, SpEL expressions built from user input (never evaluate user-supplied SpEL), and log injection (strip newlines).

### Key takeaways

- Always bind parameters; never concatenate input into queries.
- Use allowlists for dynamic identifiers such as sort columns.
- Least-privilege database accounts limit the damage of any injection.

---

## 9.7 Secure Secrets and Credential Management

**Learning objectives**

- Keep secrets out of code and images.
- Use a secrets manager and rotate credentials.

### Secrets in ShopSphere

| Secret | Holder |
| --- | --- |
| JWT signing keys | `identity-service` (keystore from KMS/secret store) |
| OAuth client secrets | BFFs, services using client credentials |
| Database passwords | Every service |
| Keycloak admin credentials | Operators |
| Social provider secrets, Apple private key | `identity-service` or Keycloak |
| SMTP/SMS provider API keys | Notification Service |
| TOTP secret encryption key | `identity-service` |

### Options

| Option | Notes |
| --- | --- |
| Environment variables | Simple; visible to anyone who can inspect the process or container; acceptable baseline |
| Kubernetes Secrets mounted as files | Use with encryption at rest and RBAC; Spring reads them via `configtree` |
| **Secrets manager** (HashiCorp Vault, AWS Secrets Manager, Azure Key Vault, GCP Secret Manager) | Central, audited, rotatable, dynamic secrets |
| External Secrets Operator | Syncs cloud secrets into Kubernetes Secrets |
| KMS / HSM | Keys never leave the hardware; sign or decrypt via API |

```yaml
# Kubernetes secrets mounted at /run/secrets/<name>
spring:
  config:
    import: "optional:configtree:/run/secrets/"
# file /run/secrets/spring.datasource.password → property spring.datasource.password
```

```yaml
# Spring Cloud Vault
spring:
  config:
    import: vault://
  cloud:
    vault:
      uri: https://vault.internal:8200
      authentication: KUBERNETES
      kubernetes:
        role: order-service
      kv:
        backend: secret
        default-context: order-service
```

With Vault's database secrets engine, services get **dynamic, short-lived database credentials** that are revoked automatically.

### Practices

- Never commit secrets; scan repositories in CI with gitleaks or GitHub secret scanning.
- Separate secrets per environment and per service.
- Rotate regularly and after any staff departure or suspected leak; design for rotation (two valid secrets during transition).
- Never log configuration values; Spring Boot's actuator `/env` and `/configprops` sanitize known keys, but keep them unexposed anyway.

### Key takeaways

- Secrets come from the environment, mounted files or a secrets manager, never from code.
- Prefer a secrets manager with auditing, rotation and dynamic credentials.
- Scan for leaked secrets and design every secret for rotation.

---

## 9.8 API Security Best Practices

**Learning objectives**

- Apply the OWASP API Security Top 10 to ShopSphere's APIs.

### OWASP API Security Top 10 (2023) applied

| Risk | ShopSphere control |
| --- | --- |
| API1 Broken object level authorization | Ownership checks and scoped queries (4.9) |
| API2 Broken authentication | Keycloak/OIDC, short tokens, MFA, rate-limited auth endpoints |
| API3 Broken object property level authorization | Response DTOs per role; request DTOs without privileged fields (no mass assignment) |
| API4 Unrestricted resource consumption | Rate limits, pagination caps (`size ≤ 100`), request size limits, timeouts |
| API5 Broken function level authorization | URL rules + method security on admin functions; deny by default |
| API6 Unrestricted access to sensitive business flows | Bot protection on checkout and coupon redemption; per-user limits |
| API7 Server-side request forgery | Allowlist outbound URLs (product image import), block internal IP ranges |
| API8 Security misconfiguration | Hardened defaults, no stack traces, CORS allowlists, headers |
| API9 Improper inventory management | OpenAPI specs for every version; retire old versions; no forgotten endpoints |
| API10 Unsafe consumption of APIs | Validate data from partners and providers like user input; timeouts and TLS |

### Practical checklist

| Area | Rule |
| --- | --- |
| Transport | TLS 1.2+ only, HSTS |
| Authentication | Bearer tokens in headers; validate `iss`, `aud`, `exp` |
| Input | Bean Validation on every DTO; reject unknown fields for sensitive endpoints (`FAIL_ON_UNKNOWN_PROPERTIES` per mapper) |
| Output | Return only needed fields; no internal IDs or debug data |
| Errors | Problem details; generic messages; correlation ID for support |
| Limits | Max body size (`spring.servlet.multipart.max-file-size`, server limits), pagination caps |
| Idempotency | `Idempotency-Key` on payment and order creation |
| Versioning | Explicit versions; deprecation headers; remove old versions |
| Documentation | OpenAPI with security schemes; don't expose internal endpoints in public docs |

### Key takeaways

- The OWASP API Top 10 maps directly to controls in earlier parts.
- Object-level authorization and resource limits are the most frequently missed.
- Treat third-party API data as untrusted input.

---

## 9.9 Security Audit Logs

**Learning objectives**

- Decide what to audit and how to store it.
- Capture authentication and authorization events from Spring Security.

### What to audit

| Category | Events |
| --- | --- |
| Authentication | Login success/failure, MFA success/failure, logout, lockout, token refresh reuse |
| Account | Registration, email/password change, MFA enabled/disabled, recovery code used, account deactivation |
| Authorization | Access denied on sensitive endpoints, privilege changes (roles, permissions) |
| Administrative | Impersonation, user edits by support, configuration changes |
| Sensitive data access | Support viewing customer PII, data exports |

### Audit event structure

```json
{
  "timestamp": "2026-12-10T09:14:22.481Z",
  "eventType": "ROLE_ASSIGNED",
  "outcome": "SUCCESS",
  "actor": { "type": "USER", "id": "a1f0...", "ip": "203.0.113.24", "userAgent": "Mozilla/5.0 ..." },
  "target": { "type": "USER", "id": "8f14..." },
  "details": { "role": "SUPPORT", "expiresAt": "2026-12-17T00:00:00Z", "reason": "Holiday cover" },
  "correlationId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "service": "identity-service"
}
```

### Capturing Spring Security events

```java
@Bean
AuthorizationEventPublisher authorizationEventPublisher(ApplicationEventPublisher publisher) {
    return new SpringAuthorizationEventPublisher(publisher);     // publishes AuthorizationDeniedEvent
}

@Component
public class SecurityAuditListener {

    private final AuditLog audit;

    public SecurityAuditListener(AuditLog audit) { this.audit = audit; }

    @EventListener
    public void onDenied(AuthorizationDeniedEvent<?> event) {
        audit.record(AuditEvent.accessDenied(event.getAuthentication().get(), describe(event.getObject())));
    }

    @EventListener
    public void onLoginFailure(AbstractAuthenticationFailureEvent event) {
        audit.record(AuditEvent.loginFailed(String.valueOf(event.getAuthentication().getPrincipal()),
                event.getException().getClass().getSimpleName()));
    }
}
```

### Storage requirements

| Requirement | How |
| --- | --- |
| Separate from application logs | Dedicated table/topic, shipped to a SIEM |
| Append-only, tamper-evident | Write-once storage, hash chaining, restricted delete permissions |
| Retention | Per regulation (often 1 to 7 years) |
| No secrets | Never log passwords, tokens, OTPs, full card numbers |
| Time-synchronized | NTP on all hosts; UTC timestamps |
| Correlated | Trace/correlation IDs link audit events to requests |

Publishing audit events through the outbox to Kafka (see the async messaging guide) decouples writing from storage.

### Key takeaways

- Audit authentication, account, privilege, admin and sensitive data events.
- Use a consistent structure with actor, target, outcome and correlation ID.
- Store audit logs separately, append-only, without secrets.

---

## 9.10 OWASP Top 10

**Learning objectives**

- Know the OWASP Top 10:2025 categories.
- Map each to ShopSphere's controls.

The OWASP Top 10 is an awareness document listing the most critical web application security risk categories. The 2025 edition (released November 2025, the first update since 2021) adds two new categories: software supply chain failures and mishandling of exceptional conditions.

| # | Category (2025) | What it covers | ShopSphere controls | Guide sections |
| --- | --- | --- | --- | --- |
| A01 | Broken Access Control | IDOR, missing function-level checks, privilege escalation, CORS misconfig; now includes SSRF | Deny by default, ownership checks, method security, anti-escalation, outbound URL allowlists | 4.5 to 4.11, 9.8 |
| A02 | Security Misconfiguration | Default credentials, verbose errors, open actuator, missing headers | Hardened profiles, separate actuator chain, headers, production checklist | 1.4, 1.9, 11.12 |
| A03 | Software Supply Chain Failures | Vulnerable or malicious dependencies, compromised build pipelines | Dependency scanning, SBOMs, pinned versions, signed artifacts | 9.12 |
| A04 | Cryptographic Failures | Weak hashing, plaintext secrets, missing TLS | Argon2/BCrypt, TLS + HSTS, KMS-managed keys, encrypted columns | 1.7, 9.7, 9.11 |
| A05 | Injection | SQL, NoSQL, command, LDAP, XSS (in this category since 2021) | Parameter binding, output encoding, sanitization, CSP | 9.5, 9.6 |
| A06 | Insecure Design | Missing threat modeling, flawed flows | Threat modeling of auth flows, rate limits on business flows, secure defaults | 2.x, 9.8 |
| A07 | Authentication Failures | Credential stuffing, weak passwords, session issues | MFA, breach checks, lockout, rotation, secure sessions | Parts 2, 3, 8, 9.2 |
| A08 | Software or Data Integrity Failures | Unsigned updates, insecure deserialization, untrusted CI/CD | Signed tokens, no Java native deserialization of untrusted data, protected pipelines | 3.2, 9.12 |
| A09 | Security Logging and Alerting Failures | Missing audit logs, no alerting | Audit logs, auth metrics and alerts, SIEM | 9.3, 9.9 |
| A10 | Mishandling of Exceptional Conditions | Failing open, leaking details in errors, inconsistent error handling | Fail closed (deny on errors), uniform problem details, tested error paths | 1.11, 4.10 |

"Fail closed" deserves emphasis for security code: if the deny list, the policy engine or the role cache errors, deny access (or fall back to a safe default) rather than allowing it.

### Key takeaways

- OWASP Top 10:2025 keeps broken access control at the top and adds supply chain and exceptional-condition risks.
- Each category maps to concrete controls in this guide.
- Security code should fail closed.

---

## 9.11 Secure Handling of Sensitive User Data

**Learning objectives**

- Classify data and apply protection per class.
- Encrypt sensitive columns and mask data in logs.

### Classification

| Class | Examples | Protection |
| --- | --- | --- |
| Restricted | Passwords, TOTP secrets, tokens, card data | Hash or encrypt; never logged; minimal access |
| Confidential PII | Email, phone, address, date of birth | Encrypt at rest (disk + selected columns), mask in logs, access audited |
| Internal | Order totals, product views | Standard access control |
| Public | Product catalog | None beyond integrity |

Card numbers should never touch ShopSphere servers at all: use the payment provider's hosted fields or tokens to stay out of PCI DSS scope as far as possible.

### Column encryption with a JPA converter

```java
@Converter
public class EncryptedStringConverter implements AttributeConverter<String, String> {

    private static TextEncryptor encryptor;             // AES-GCM, key from a secrets manager, set at startup

    public static void init(TextEncryptor e) { encryptor = e; }

    @Override public String convertToDatabaseColumn(String plain) { return plain == null ? null : encryptor.encrypt(plain); }
    @Override public String convertToEntityAttribute(String cipher) { return cipher == null ? null : encryptor.decrypt(cipher); }
}

@Entity
public class CustomerProfile {
    @Id private UUID userId;
    @Convert(converter = EncryptedStringConverter.class) private String phoneNumber;
    @Convert(converter = EncryptedStringConverter.class) private String dateOfBirth;
    private String emailHash;                           // HMAC for lookups without decrypting
}
```

Encrypted columns cannot be searched directly; store a keyed hash (HMAC) next to them for equality lookups. Plan key rotation (key ID prefix in the ciphertext, re-encryption jobs).

### Masking in logs

```xml
<!-- logback-spring.xml: mask emails and bearer tokens in log messages -->
<conversionRule conversionWord="maskedMsg" converterClass="com.shopsphere.logging.MaskingMessageConverter"/>
<pattern>%d %-5level [%X{traceId}] %logger{36} - %maskedMsg%n</pattern>
```

```java
public class MaskingMessageConverter extends MessageConverter {
    private static final Pattern EMAIL = Pattern.compile("([A-Za-z0-9._%+-])[A-Za-z0-9._%+-]*@");
    private static final Pattern BEARER = Pattern.compile("(?i)bearer\\s+[A-Za-z0-9._~+/=-]+");

    @Override
    public String convert(ILoggingEvent event) {
        String msg = super.convert(event);
        msg = EMAIL.matcher(msg).replaceAll("$1***@");
        return BEARER.matcher(msg).replaceAll("Bearer [REDACTED]");
    }
}
```

### Privacy obligations

| Obligation (GDPR-style) | Implementation |
| --- | --- |
| Data minimization | Collect only what features need |
| Right of access | Export endpoint compiling data from all services |
| Right to erasure | Deletion events consumed by every service; anonymize retained records |
| Retention limits | Scheduled purges (login events after 1 year, unverified accounts after 7 days) |
| Breach notification | Incident process with timelines |

### Key takeaways

- Classify data; protection follows the class.
- Encrypt sensitive columns with managed keys; use keyed hashes for lookups.
- Mask PII and tokens in logs, and implement access, erasure and retention.

---

## 9.12 Dependency Vulnerability Scanning

**Learning objectives**

- Scan dependencies and images continuously.
- Generate SBOMs and manage patching.

### Tooling

| Tool | Scans | Where |
| --- | --- | --- |
| OWASP Dependency-Check | Maven/Gradle dependencies against NVD | CI build |
| GitHub Dependabot / Renovate | Dependency updates and advisories | Repository |
| Trivy / Grype | Container images, filesystems, SBOMs | CI and registry |
| Snyk, Mend, Sonatype | Commercial SCA with reachability analysis | CI and IDE |
| CycloneDX Maven plugin | Generates an SBOM | Build |
| CodeQL, Semgrep, SpotBugs + FindSecBugs | Your own code (SAST) | CI |

```xml
<plugin>
  <groupId>org.owasp</groupId>
  <artifactId>dependency-check-maven</artifactId>
  <version>${dependency-check.version}</version>
  <configuration>
    <failBuildOnCVSS>7</failBuildOnCVSS>
    <nvdApiKey>${env.NVD_API_KEY}</nvdApiKey>
    <suppressionFiles><suppressionFile>dependency-check-suppressions.xml</suppressionFile></suppressionFiles>
  </configuration>
  <executions><execution><goals><goal>check</goal></goals></execution></executions>
</plugin>

<plugin>
  <groupId>org.cyclonedx</groupId>
  <artifactId>cyclonedx-maven-plugin</artifactId>
  <version>${cyclonedx.version}</version>
  <executions><execution><phase>package</phase><goals><goal>makeAggregateBom</goal></goals></execution></executions>
</plugin>
```

Spring Boot can expose the generated SBOM through the actuator `sbom` endpoint (keep it internal).

```bash
trivy image --severity HIGH,CRITICAL --exit-code 1 registry.shopsphere.example/identity-service:1.42.0
```

### Patch policy

| Severity | Fix within |
| --- | --- |
| Critical, exploited in the wild | 24 to 72 hours |
| High | 7 days |
| Medium | 30 days |
| Low | Next regular update |

Stay on supported Spring Boot and Keycloak lines, follow the Spring Security advisories page and Keycloak security announcements, and document suppressions with a reason and an expiry date.

### Key takeaways

- Scan dependencies, images and your own code in CI; fail builds on high severity.
- Generate SBOMs so you can answer "are we affected?" quickly.
- Patch on a defined schedule and stay on supported versions.

---

## Part 9 exercises

1. Add Bucket4j limits to `/api/auth/login` and verify a 429 with `Retry-After`.
2. Write the `AuthFailureSpike` alert and simulate a credential-stuffing run against a test environment.
3. Find and fix a sort-parameter injection in a native query.
4. Run Dependency-Check and Trivy on `identity-service`; triage every finding.

---

# Part 10: Authentication in Microservices

## 10.1 Centralized Authentication Architecture

**Learning objectives**

- Design authentication for a microservices platform.
- Define trust boundaries and apply zero-trust principles.

### Architecture

```mermaid
flowchart TB
    subgraph edge["Edge (untrusted → trusted boundary)"]
        CDN[CDN / WAF]
        BFF[Web BFF<br/>OAuth2 client]
        GW[API Gateway<br/>resource server]
    end
    subgraph identity["Identity"]
        KC[Keycloak]
    end
    subgraph services["Service mesh / internal network"]
        OS[Order]
        PS[Product]
        US[User]
        PAY[Payment]
        NS[Notification]
    end
    CDN --> BFF & GW
    BFF -->|token relay| GW
    GW -->|"user access token"| OS & PS & US
    OS -->|"client credentials token<br/>(or exchanged token)"| PAY
    OS -.->|"events with user ID<br/>(no tokens)"| NS
    BFF & GW & OS & PS & US & PAY -.->|"discovery + JWKS"| KC
```

### Principles

| Principle | Meaning in ShopSphere |
| --- | --- |
| One identity provider | Keycloak issues every token; no service has its own user database for authentication |
| Validate everywhere | Gateway **and** each service validate tokens (zero trust); the internal network is not a trust signal |
| Least privilege tokens | Audience and scopes limit where tokens work |
| Short-lived credentials | 5-minute access tokens; client credentials tokens cached briefly |
| Identity travels with requests | User token relayed or exchanged; services know who the end user is |
| Service identity is explicit | Each service has its own client and credentials |

### Key takeaways

- Centralize authentication in one IdP; distribute validation to every service.
- Don't trust the network; validate tokens at the gateway and in services.
- Keep tokens short-lived and narrowly scoped.

---

## 10.2 Keycloak Integration with Spring Cloud Gateway

**Learning objectives**

- Configure the gateway as a resource server, an OAuth2 client (BFF), or both.

### Two roles

| Role | Clients | Gateway config |
| --- | --- | --- |
| **Resource server** (API gateway) | Mobile apps, partners, BFF: send bearer tokens | `oauth2ResourceServer().jwt()` |
| **OAuth2 client** (BFF) | Browsers with cookies | `oauth2Login()` + `TokenRelay` |

ShopSphere runs **two gateway deployments**: `web-bff` (OAuth2 client) and `api-gateway` (resource server). Combining both in one gateway is possible with separate security chains per path, but separate deployments keep each simpler.

### api-gateway dependencies and configuration

```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-gateway-server-webflux</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-security-oauth2-resource-server</artifactId>
</dependency>
```

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://id.shopsphere.example/realms/shopsphere
          audiences: shopsphere-api
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: products
              uri: lb://product-service
              predicates: [ Path=/api/products/** ]
            - id: orders
              uri: lb://order-service
              predicates: [ Path=/api/orders/** ]
            - id: internal-block
              uri: no://op
              predicates: [ Path=/internal/** ]
              filters: [ SetStatus=404 ]          # internal APIs are never routed from outside
```

The API gateway guide covers routing, rate limiting and resilience; this part focuses on security.

### Key takeaways

- The gateway can be a resource server (API gateway), an OAuth2 client (BFF), or both.
- ShopSphere separates the BFF from the API gateway.
- Block internal paths at the gateway explicitly.

---

## 10.3 JWT Validation at API Gateway

**Learning objectives**

- Configure reactive JWT validation and coarse authorization at the gateway.

### Reactive security configuration

```java
@Configuration
@EnableWebFluxSecurity
public class GatewaySecurityConfig {

    @Bean
    SecurityWebFilterChain gatewayChain(ServerHttpSecurity http) {
        return http
            .authorizeExchange(ex -> ex
                .pathMatchers("/actuator/health/**").permitAll()
                .pathMatchers(HttpMethod.GET, "/api/products/**").permitAll()
                .pathMatchers("/api/admin/**").hasRole("ADMIN")
                .pathMatchers("/api/**").authenticated()
                .anyExchange().denyAll())
            .oauth2ResourceServer(rs -> rs.jwt(jwt -> jwt.jwtAuthenticationConverter(
                    new ReactiveJwtAuthenticationConverterAdapter(new KeycloakJwtAuthenticationConverter()))))
            .csrf(ServerHttpSecurity.CsrfSpec::disable)
            .build();
    }
}
```

### What belongs at the gateway

| At the gateway | In services |
| --- | --- |
| Reject missing, invalid, expired tokens | Validate tokens again |
| Coarse rules: admin paths need `ADMIN` | Permissions, scopes per operation |
| Rate limiting per user/client (key from `sub`/`azp`) | Ownership and business rules |
| Strip spoofable headers (`X-User-Id` from clients) | Data filtering |

The gateway forwards the original `Authorization` header unchanged; services validate the same token. Don't replace it with unsigned identity headers (section 10.4).

### Key takeaways

- The reactive resource server validates JWTs with the same converter as services.
- Do coarse checks and rate limiting at the gateway; keep fine-grained rules in services.
- Forward the original bearer token; strip client-supplied identity headers.

---

## 10.4 Securing Individual Microservices

**Learning objectives**

- Secure each service independently of the gateway.
- Avoid trusting unauthenticated identity headers.

### Why services must validate

```mermaid
flowchart LR
    A[Attacker inside network<br/>or via SSRF] -->|"X-User-Id: admin"| OS[Order Service]
    OS -->|"trusts header → full access ✗"| DB[(Orders)]
```

If services trust headers added by the gateway, anything that reaches a service directly (a compromised pod, an SSRF bug, a misrouted path) can impersonate anyone.

### Per-service security

| Control | Implementation |
| --- | --- |
| Validate JWT | Resource server with issuer and audience (shared starter, section 6.12) |
| Authorize | URL rules + method security + ownership |
| Service-specific audience | Optional: `aud: payment-service` required by Payment Service only |
| Network policies | Kubernetes NetworkPolicy: Payment accepts traffic only from Order and the gateway |
| mTLS | Service mesh (Istio, Linkerd) encrypts and authenticates service-to-service traffic |
| Actuator | Separate port/chain; not routed externally |

When signed identity headers are justified (for example a mesh that issues signed JWTs per hop), they must be cryptographically verifiable, not plain headers.

### Key takeaways

- Every service validates tokens and authorizes requests itself.
- Never trust unauthenticated identity headers.
- Add network policies and mTLS as additional layers, not replacements.

---

## 10.5 Propagating User Identity Between Services

**Learning objectives**

- Choose how user identity travels on synchronous and asynchronous paths.
- Relay tokens from Spring services.

### Options

| Option | How | Pros | Cons |
| --- | --- | --- | --- |
| **Token relay** | Forward the caller's access token | Simple; downstream sees the real user and scopes | Token audience must include downstream; broad tokens travel far |
| **Token exchange** (RFC 8693) | Exchange the incoming token for one scoped to the next service | Least privilege per hop; audit chain (`act` claim) | Extra call to Keycloak (cacheable) |
| Service token + user ID parameter | Call with own client credentials token and pass `userId` | Decoupled | Downstream must trust the caller to assert the user; needs strong caller authorization |
| Events (async) | Put user ID and correlation ID in event headers | Tokens don't expire in queues | Consumers authorize based on the event's origin, not a user token |

### Relaying the current token with RestClient

```java
public class BearerTokenRelayInterceptor implements ClientHttpRequestInterceptor {

    @Override
    public ClientHttpResponse intercept(HttpRequest request, byte[] body, ClientHttpRequestExecution execution)
            throws IOException {
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        if (auth instanceof JwtAuthenticationToken jwt) {
            request.getHeaders().setBearerAuth(jwt.getToken().getTokenValue());
        }
        return execution.execute(request, body);
    }
}

@Bean
RestClient inventoryClient(RestClient.Builder builder) {
    return builder.baseUrl("http://inventory-service")
            .requestInterceptor(new BearerTokenRelayInterceptor())
            .build();
}
```

The `SecurityContext` is thread-bound; with `@Async` or virtual-thread executors, wrap tasks with `DelegatingSecurityContextExecutor` (or Spring's context propagation) so the token is available.

### Asynchronous paths

Tokens must not be placed in Kafka or RabbitMQ messages: they expire before consumers run, and they leak to every consumer. Instead:

```java
record.headers()
      .add("userId", userId.getBytes(UTF_8))                 // who initiated
      .add("correlationId", correlationId.getBytes(UTF_8));
```

Consumers act as **themselves** (service identity) and apply rules appropriate to the event (an `OrderCreated` from Order Service is trusted because only Order Service may publish to that topic, enforced by broker ACLs).

### Key takeaways

- Relay tokens for simple cases; exchange them for least privilege per hop.
- Propagate the `SecurityContext` across threads deliberately.
- Never put tokens in messages; carry user and correlation IDs instead.

---

## 10.6 Role and Permission Enforcement Across Services

**Learning objectives**

- Keep authorization consistent across services while letting each own its rules.

### Shared vs owned

| Shared (platform) | Owned (each service) |
| --- | --- |
| Token validation, claim mapping (shared starter) | Which permissions each operation needs |
| Role names and meaning (`SUPPORT`) | Mapping roles → service permissions |
| Error format | Ownership and business rules |
| Test utilities (`jwt()` helpers with ShopSphere claims) | Authorization tests for its endpoints |

### Consistency checks

- A **permission catalog** (one YAML per service, aggregated in CI) lists each service's permissions and which roles grant them; reviewers see the effect of role changes across the platform.
- **Contract tests** assert that every endpoint has an explicit rule (no endpoint falls through to `authenticated()` by accident):

```java
@Test
void everyEndpointHasExplicitAuthorization(@Autowired RequestMappingHandlerMapping mapping) {
    Set<String> explicitlyPublic = Set.of("GET /api/products", "GET /api/products/{id}");
    mapping.getHandlerMethods().forEach((info, method) -> {
        boolean annotated = method.hasMethodAnnotation(PreAuthorize.class)
                || method.getBeanType().isAnnotationPresent(PreAuthorize.class);
        String key = info.getMethodsCondition().getMethods() + " " + info.getPathPatternsCondition().getPatternValues();
        assertThat(annotated || explicitlyPublic.stream().anyMatch(key::contains))
                .as("Endpoint without explicit authorization: " + key).isTrue();
    });
}
```

### Key takeaways

- Share validation, mapping and error handling; let services own permission rules.
- Maintain a permission catalog to review role changes platform-wide.
- Test that every endpoint has an explicit authorization rule.

---

## 10.7 Service-to-Service Authentication

**Learning objectives**

- Compare service authentication mechanisms.
- Decide between user tokens and service tokens per call.

### Mechanisms

| Mechanism | Identity proven | Notes |
| --- | --- | --- |
| **OAuth2 client credentials** | The calling service (client ID) | Application-level, works across networks and clouds |
| **mTLS / service mesh (SPIFFE IDs)** | The workload | Transparent to code; great for transport security and coarse policy |
| Token exchange | Calling service acting for a user | Combines both identities (`sub` = user, `act` = service) |
| Shared API keys | Whoever has the key | Avoid for internal traffic |

Many platforms combine mTLS (every connection authenticated and encrypted) with OAuth2 tokens (application-level authorization).

### User token or service token?

| Situation | Use |
| --- | --- |
| Downstream decision depends on the user (Order → Inventory "reserve for this user's cart") | User token (relay or exchange) |
| Background job or system action (nightly settlement, saga step) | Service token (client credentials) |
| Highly sensitive downstream (Payment) | Service token with narrow scope, plus user ID as data, and Payment checks the caller (`azp`) |

### Key takeaways

- Client credentials authenticate services at the application level; mTLS at the transport level.
- Use user tokens when the user matters downstream, service tokens for system actions.
- Sensitive services authorize the calling service explicitly.

---

## 10.8 OAuth2 Client Credentials Flow for Machine-to-Machine Communication

**Learning objectives**

- Implement Order → Payment calls with client credentials end to end.

### Order Service (caller)

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          payment:
            provider: keycloak
            client-id: order-service
            client-secret: ${ORDER_SERVICE_SECRET}
            authorization-grant-type: client_credentials
            scope: payments:charge
        provider:
          keycloak:
            issuer-uri: https://id.shopsphere.example/realms/shopsphere
```

```java
public interface PaymentApi {
    @PostExchange("/api/payments")
    PaymentResult charge(@RequestBody ChargeRequest request);
}

@Configuration
public class PaymentApiConfig {

    @Bean
    PaymentApi paymentApi(RestClient.Builder builder, OAuth2AuthorizedClientManager manager) {
        OAuth2ClientHttpRequestInterceptor oauth = new OAuth2ClientHttpRequestInterceptor(manager);
        oauth.setClientRegistrationIdResolver(request -> "payment");
        RestClient client = builder.baseUrl("http://payment-service").requestInterceptor(oauth).build();
        return HttpServiceProxyFactory.builderFor(RestClientAdapter.create(client)).build().createClient(PaymentApi.class);
    }

    @Bean
    OAuth2AuthorizedClientManager authorizedClientManager(ClientRegistrationRepository regs,
                                                          OAuth2AuthorizedClientService clients) {
        var manager = new AuthorizedClientServiceOAuth2AuthorizedClientManager(regs, clients);
        manager.setAuthorizedClientProvider(OAuth2AuthorizedClientProviderBuilder.builder().clientCredentials().build());
        return manager;
    }
}
```

Spring Security 7 can also bind registrations to HTTP interface clients declaratively (`@ClientRegistrationId` on the interface or method); the explicit interceptor above works on every version.

### Payment Service (callee)

```java
.authorizeHttpRequests(auth -> auth
    .requestMatchers(HttpMethod.POST, "/api/payments").access(allOf(
            hasAuthority("SCOPE_payments:charge"),
            (authentication, ctx) -> new AuthorizationDecision(
                    authentication.get() instanceof JwtAuthenticationToken t
                            && Set.of("order-service").contains(t.getToken().getClaimAsString("azp")))))
    .anyRequest().authenticated())
```

### Token caching and failure

```mermaid
sequenceDiagram
    participant OS as Order Service
    participant M as AuthorizedClientManager
    participant KC as Keycloak
    participant PS as Payment
    OS->>M: authorize("payment")
    alt cached token valid (> 60 s left)
        M-->>OS: cached token
    else
        M->>KC: client_credentials
        KC-->>M: token (5 min)
        M-->>OS: new token
    end
    OS->>PS: POST /api/payments (Bearer)
```

If Keycloak is unavailable, cached tokens keep working until they expire. Wrap calls in the resilience patterns from the fault tolerance guide; a token fetch failure should surface as a dependency failure, not a 500 with a stack trace.

### Key takeaways

- Configure a client credentials registration and an interceptor on the HTTP client.
- The callee checks scope and the calling client (`azp`).
- Tokens are cached and renewed automatically; plan for IdP outages.

---

## 10.9 Securing Internal APIs

**Learning objectives**

- Protect endpoints meant only for other services.

### Layers

| Layer | Control |
| --- | --- |
| Routing | Gateway never routes `/internal/**` (section 10.2) |
| Network | NetworkPolicy allows only specific callers; internal-only Kubernetes Service |
| Transport | mTLS via mesh |
| Application | Separate security chain requiring service scopes and allowed `azp` |
| Observability | Audit internal calls with caller identity |

```java
@Bean
@Order(1)
SecurityFilterChain internalApi(HttpSecurity http, KeycloakJwtAuthenticationConverter converter) throws Exception {
    http
        .securityMatcher("/internal/**")
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/internal/inventory/reservations/**").hasAuthority("SCOPE_inventory:reserve")
            .anyRequest().denyAll())
        .oauth2ResourceServer(rs -> rs.jwt(jwt -> jwt.jwtAuthenticationConverter(converter)))
        .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .csrf(AbstractHttpConfigurer::disable);
    return http.build();
}
```

"Internal" never means "unauthenticated". SSRF vulnerabilities and compromised workloads make the network boundary porous.

### Key takeaways

- Internal APIs need authentication and authorization like public ones.
- Block them at the gateway, restrict them by network policy, and require service scopes.
- Audit internal calls.

---

## 10.10 Token Relay and Token Propagation

**Learning objectives**

- Use the gateway `TokenRelay` filter.
- Downscope tokens with token exchange.

### TokenRelay at the BFF

The BFF holds the user's tokens in its session. The `TokenRelay` filter adds the current access token as `Authorization: Bearer` to proxied requests and refreshes it when expired (section 5.11).

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: api
              uri: http://api-gateway
              predicates: [ Path=/api/** ]
              filters:
                - TokenRelay=
```

### Token exchange for least privilege

```mermaid
sequenceDiagram
    participant C as Client
    participant OS as Order Service
    participant KC as Keycloak
    participant INV as Inventory Service
    C->>OS: token T1 (aud: shopsphere-api, scopes: orders:*)
    OS->>KC: token exchange: subject_token=T1, audience=inventory-service
    KC-->>OS: T2 (sub: Alice, aud: inventory-service, narrower scopes)
    OS->>INV: Bearer T2
    INV->>INV: requires aud = inventory-service
```

```http
POST /realms/shopsphere/protocol/openid-connect/token
Authorization: Basic b3JkZXItc2VydmljZTpzZWNyZXQ=
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=eyJhbGciOiJSUzI1NiIs...
&subject_token_type=urn:ietf:params:oauth:token-type:access_token
&requested_token_type=urn:ietf:params:oauth:token-type:access_token
&audience=inventory-service
```

Keycloak supports standard token exchange (RFC 8693) for internal tokens in recent versions; enable it per client and restrict which clients may exchange for which audiences. Spring Security provides a token exchange grant for its OAuth2 client (`TokenExchangeOAuth2AuthorizedClientProvider`), so the exchange can be wired into the same `OAuth2AuthorizedClientManager`.

| | Relay | Exchange |
| --- | --- | --- |
| Effort | None | Keycloak configuration + client setup |
| Token reach | Same broad token everywhere | Narrow token per downstream service |
| Blast radius if a service leaks tokens | Large | Small |

### Key takeaways

- `TokenRelay` forwards and refreshes the user's token from the BFF.
- Token exchange creates narrower tokens per hop for least privilege.
- Start with relay; adopt exchange for sensitive downstream services.

---

## 10.11 Centralized Identity Management Across Multiple Services

**Learning objectives**

- Define the boundary between Keycloak and the User Service.
- Keep identity data consistent across services.

### Who owns what

| Data | Owner | Others get it via |
| --- | --- | --- |
| Credentials, MFA, sessions | Keycloak | Never shared |
| Identity attributes (email, name, verified flags) | Keycloak | Tokens; Keycloak events |
| Roles and groups | Keycloak | Tokens |
| Customer profile (addresses, preferences) | User Service | User Service API; `UserProfileUpdated` events |
| Seller onboarding data | Seller Service | Its API and events |

All services reference users by Keycloak's `sub`.

### Keeping data consistent

```mermaid
flowchart LR
    KC[Keycloak] -->|"event listener SPI:<br/>REGISTER, UPDATE_EMAIL, DELETE"| K[(Kafka: shopsphere.identity.events)]
    K --> US[User Service]
    K --> NS[Notification Service]
    K --> OS[Order Service]
    ADMIN[Admin console] -->|admin REST API| KC
    HR[HR / corporate directory] -->|"LDAP federation or SCIM"| KC
```

| Mechanism | Use |
| --- | --- |
| Keycloak event listener → Kafka | Propagate registrations, email changes, deletions |
| SCIM | Provision users from corporate systems; recent Keycloak versions include a supported SCIM API |
| Admin REST API | Programmatic management from User Service or tooling |
| Just-in-time provisioning | Services create local records on first sight of a `sub` |

### Key takeaways

- Keycloak owns identity and credentials; services own domain profiles keyed by `sub`.
- Propagate identity lifecycle events to all services.
- Use federation or SCIM for workforce identities.

---

## 10.12 SSO Across Multiple Applications

**Learning objectives**

- Provide SSO across ShopSphere's customer, seller and admin applications and internal tools.

### Applications

| Application | Client | Session policy |
| --- | --- | --- |
| shop.example (customers) | `shopsphere-web` | 30 min idle, 10 h max; MFA optional |
| sellers.shop.example | `shopsphere-sellers` | 30 min idle; MFA required for payout changes (step-up) |
| admin.shop.example | `shopsphere-admin` | 15 min idle, 8 h max; MFA required (separate flow) |
| Grafana, Kibana, internal tools | Their own OIDC clients | Staff only; group-based access |

### Behavior

```mermaid
flowchart TD
    LOGIN["Alice logs in at shop.example<br/>(password)"] --> SSO[Keycloak SSO session]
    SSO -->|"visit sellers portal"| SELL[Signed in silently]
    SSO -->|"visit admin console"| ADM{"Admin flow requires OTP<br/>and role ADMIN"}
    ADM -->|has role, enters OTP| ADMOK[Signed in, acr=gold]
    ADM -->|no role| DENY[Access denied page]
    LOGOUT["Logout anywhere"] -->|"back-channel logout"| ALL[All app sessions ended]
```

| Design point | Detail |
| --- | --- |
| Per-client flows | Admin client binds a browser flow that always requires OTP, even inside an existing SSO session |
| Per-client session limits | Shorter client session idle/max for admin |
| Role checks per app | Keycloak client policies or app-level checks; having an SSO session is not authorization |
| Logout | RP-initiated logout + back-channel logout to every app (section 6.11) |
| Internal tools | Grafana and similar support generic OIDC; map Keycloak groups to tool roles |

### Key takeaways

- One Keycloak session provides SSO; each app keeps its own session and policies.
- Stricter apps enforce MFA and shorter lifetimes through client-specific flows and settings.
- Back-channel logout ends every app session together.

---

## Part 10 exercises

1. Run the API gateway as a resource server and verify an invalid token is rejected before reaching any service.
2. Call Order Service directly with a forged `X-User-Id` header and prove it is ignored.
3. Implement Order → Payment with client credentials and a callee check on `azp`.
4. Configure token exchange for Inventory Service and require `aud=inventory-service` there.

---

# Part 11: Testing and Production Security

### Test dependencies

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-security-test</artifactId>     <!-- Boot 4; Boot 3: spring-security-test -->
  <scope>test</scope>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-webmvc-test</artifactId>
  <scope>test</scope>
</dependency>
<dependency>
  <groupId>com.github.dasniko</groupId>
  <artifactId>testcontainers-keycloak</artifactId>
  <version>${testcontainers-keycloak.version}</version>
  <scope>test</scope>
</dependency>
```

## 11.1 Unit Testing Security Configurations

**Learning objectives**

- Test a `SecurityFilterChain` with a web slice.
- Keep security tests fast and focused.

### Web slice with your security configuration

```java
@WebMvcTest(OrderController.class)                     // Boot 4: org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest
@Import({ OrderSecurityConfig.class, KeycloakJwtAuthenticationConverter.class })
class OrderSecurityConfigTest {

    @Autowired MockMvc mvc;
    @MockitoBean OrderQueryService orders;
    @MockitoBean JwtDecoder jwtDecoder;                // not used with jwt() post-processor, but satisfies the config

    @Test
    void ordersRequireAuthentication() throws Exception {
        mvc.perform(get("/api/orders/42"))
           .andExpect(status().isUnauthorized())
           .andExpect(header().string(HttpHeaders.WWW_AUTHENTICATE, containsString("Bearer")));
    }

    @Test
    void unknownPathsReturn404ForAuthenticatedUsers() throws Exception {
        mvc.perform(get("/api/unknown").with(jwt())).andExpect(status().isNotFound());   // authenticated, unmapped
    }
}
```

`@WebMvcTest` loads controllers, filters and `SecurityFilterChain` beans you import, but not services or repositories. Import exactly the security configuration under test.

### Testing the converter in isolation

```java
class KeycloakJwtAuthenticationConverterTest {

    private final KeycloakJwtAuthenticationConverter converter = new KeycloakJwtAuthenticationConverter();

    @Test
    void mapsScopesRealmRolesAndApiClientRoles() {
        Jwt jwt = Jwt.withTokenValue("t").header("alg", "RS256").subject("user-1")
                .claim("scope", "orders:read")
                .claim("realm_access", Map.of("roles", List.of("SUPPORT")))
                .claim("resource_access", Map.of("shopsphere-api", Map.of("roles", List.of("order:refund"))))
                .build();

        Set<String> authorities = converter.convert(jwt).getAuthorities().stream()
                .map(GrantedAuthority::getAuthority).collect(Collectors.toSet());

        assertThat(authorities).containsExactlyInAnyOrder("SCOPE_orders:read", "ROLE_SUPPORT", "order:refund");
    }
}
```

### Key takeaways

- `@WebMvcTest` + `@Import(SecurityConfig)` tests URL rules quickly.
- Unit-test converters, validators and authorization beans without Spring.
- Assert status codes and `WWW-Authenticate` headers, not just "not 200".

---

## 11.2 Testing Authenticated and Unauthenticated Endpoints

**Learning objectives**

- Use Spring Security's test support to simulate users.

### Tools

| Tool | Use |
| --- | --- |
| `@WithMockUser(username, roles, authorities)` | Method or class annotation: a simple authenticated user |
| `@WithAnonymousUser` | Explicitly anonymous |
| `@WithUserDetails("alice@example.com")` | Loads a real user via your `UserDetailsService` |
| `@WithSecurityContext` | Custom annotation building any `Authentication` |
| `.with(user("alice").roles("CUSTOMER"))` | MockMvc request post-processor |
| `.with(jwt())` | JWT bearer authentication (section 11.4) |
| `.with(csrf())` | Valid CSRF token for session-based endpoints |

```java
@Test
void anonymousCanBrowseProducts() throws Exception {
    mvc.perform(get("/api/products")).andExpect(status().isOk());
}

@Test
void anonymousCannotPlaceOrders() throws Exception {
    mvc.perform(post("/api/orders").contentType(APPLICATION_JSON).content("{}"))
       .andExpect(status().isUnauthorized());
}

@Test
@WithMockUser(roles = "CUSTOMER")
void sessionEndpointRejectsMissingCsrf() throws Exception {
    mvc.perform(post("/web/account/email").param("email", "x@example.com"))
       .andExpect(status().isForbidden());
    mvc.perform(post("/web/account/email").param("email", "x@example.com").with(csrf()))
       .andExpect(status().is2xxSuccessful());
}
```

### Key takeaways

- Test both sides: anonymous gets 401, authenticated gets the resource.
- Choose the simplest simulation tool that represents production authentication.
- Include CSRF positive and negative tests for cookie-authenticated endpoints.

---

## 11.3 Testing Role-Based and Permission-Based Access

**Learning objectives**

- Build an authorization test matrix.
- Test method security and ownership rules.

### Matrix test

```java
@ParameterizedTest(name = "{0} {1} as {2} → {3}")
@CsvSource({
    "GET,    /api/orders/42,          order:read:any,    200",
    "GET,    /api/orders/42,          order:read:own,    404",   // not owner (service returns 404)
    "POST,   /api/orders/42/refund,   order:refund,      200",
    "POST,   /api/orders/42/refund,   order:read:any,    403",
    "DELETE, /api/admin/users/7,      ROLE_ADMIN,        204",
    "DELETE, /api/admin/users/7,      ROLE_SUPPORT,      403"
})
void authorizationMatrix(String method, String path, String authority, int expected) throws Exception {
    mvc.perform(request(HttpMethod.valueOf(method), path)
                    .with(jwt().jwt(j -> j.subject("support-1").claim("scope", "orders:read orders:write"))
                               .authorities(new SimpleGrantedAuthority(authority),
                                            new SimpleGrantedAuthority("SCOPE_orders:read"),
                                            new SimpleGrantedAuthority("SCOPE_orders:write")))
                    .contentType(APPLICATION_JSON).content("{\"amount\": 10.00, \"reason\": \"damaged\"}"))
       .andExpect(status().is(expected));
}
```

### Method security without HTTP

```java
@SpringBootTest(classes = { OrderQueryService.class, MethodSecurityConfig.class, OrderAuthorization.class })
class OrderQueryServiceSecurityTest {

    @Autowired OrderQueryService service;
    @MockitoBean OrderOwnershipRepository ownership;
    @MockitoBean OrderRepository orders;

    @Test
    @WithMockUser(username = "alice", authorities = "order:read:own")
    void ownerCanRead() {
        given(ownership.findCustomerId(42L)).willReturn(Optional.of("alice"));   // simplified: username as owner
        given(orders.findById(42L)).willReturn(Optional.of(sampleOrder()));
        assertThatNoException().isThrownBy(() -> service.getOrder(42L));
    }

    @Test
    @WithMockUser(username = "mallory", authorities = "order:read:own")
    void nonOwnerIsDenied() {
        given(ownership.findCustomerId(42L)).willReturn(Optional.of("alice"));
        assertThatExceptionOfType(AccessDeniedException.class).isThrownBy(() -> service.getOrder(42L));
    }
}
```

### Key takeaways

- A parameterized matrix of (endpoint, authority, expected status) documents and protects authorization.
- Test method security directly on services with `@WithMockUser`.
- Always include "other user's resource" cases.

---

## 11.4 Testing JWT Authentication

**Learning objectives**

- Simulate JWTs in MockMvc.
- Test real token validation end to end.

### `jwt()` post-processor

```java
mvc.perform(get("/api/orders").with(jwt()
        .jwt(j -> j.subject("8f14e45f").claim("scope", "orders:read")
                   .claim("realm_access", Map.of("roles", List.of("CUSTOMER")))))
    )
   .andExpect(status().isOk());
```

By default `jwt()` maps authorities using the application's `JwtAuthenticationConverter` bean **only if** you don't pass `.authorities(...)`; passing authorities overrides conversion. Test the converter path at least once without explicit authorities.

### Real tokens with a test key

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Import(TestJwtConfig.class)
class JwtValidationIT {

    @Autowired TestTokens tokens;            // signs with a test RSA key whose public key the app's JwtDecoder trusts
    @Autowired RestTestClient client;        // or TestRestTemplate / WebTestClient

    @Test
    void validTokenAccepted() {
        client.get().uri("/api/account/me").headers(h -> h.setBearerAuth(tokens.valid("alice")))
              .exchange().expectStatus().isOk();
    }

    @Test
    void expiredTokenRejected() {
        client.get().uri("/api/account/me").headers(h -> h.setBearerAuth(tokens.expired("alice")))
              .exchange().expectStatus().isUnauthorized()
              .expectHeader().value(HttpHeaders.WWW_AUTHENTICATE, v -> assertThat(v).contains("invalid_token"));
    }

    @Test
    void wrongAudienceRejected() {
        client.get().uri("/api/account/me").headers(h -> h.setBearerAuth(tokens.withAudience("other-api")))
              .exchange().expectStatus().isUnauthorized();
    }

    @Test
    void tamperedTokenRejected() {
        String t = tokens.valid("alice");
        String tampered = t.substring(0, t.lastIndexOf('.') - 4) + "AAAA" + t.substring(t.lastIndexOf('.'));
        client.get().uri("/api/account/me").headers(h -> h.setBearerAuth(tampered))
              .exchange().expectStatus().isUnauthorized();
    }
}
```

Also test `alg: none` and HS256-signed tokens: both must be rejected.

### Key takeaways

- `jwt()` simulates authenticated JWTs quickly in MockMvc.
- Integration tests with real signed tokens cover expiry, audience, tampering and algorithm attacks.
- Exercise the real converter at least once.

---

## 11.5 Testing OAuth2 Login

**Learning objectives**

- Test pages that require OAuth2/OIDC login.

```java
@Test
void unauthenticatedUserIsRedirectedToKeycloak() throws Exception {
    mvc.perform(get("/account"))
       .andExpect(status().is3xxRedirection())
       .andExpect(redirectedUrlPattern("**/oauth2/authorization/keycloak"));
}

@Test
void oidcUserSeesAccountPage() throws Exception {
    mvc.perform(get("/account").with(oidcLogin()
            .idToken(t -> t.subject("8f14e45f").claim("email", "alice@example.com"))
            .authorities(new SimpleGrantedAuthority("ROLE_CUSTOMER"))))
       .andExpect(status().isOk())
       .andExpect(content().string(containsString("alice@example.com")));
}

@Test
void controllerCanUseAuthorizedClient() throws Exception {
    mvc.perform(get("/orders").with(oauth2Login()).with(oauth2Client("keycloak")))   // supplies an OAuth2AuthorizedClient
       .andExpect(status().isOk());
}
```

| Post-processor | Simulates |
| --- | --- |
| `oauth2Login()` | `OAuth2AuthenticationToken` with an `OAuth2User` |
| `oidcLogin()` | Same with `OidcUser` and an ID token |
| `oauth2Client("id")` | An `OAuth2AuthorizedClient` for `@RegisteredOAuth2AuthorizedClient` parameters |

### Key takeaways

- Assert unauthenticated redirects to `/oauth2/authorization/{id}`.
- `oidcLogin()` and `oauth2Login()` simulate logged-in users without a provider.
- `oauth2Client()` supplies authorized clients for code that calls APIs.

---

## 11.6 Testing Social Login Flows

**Learning objectives**

- Test provider-specific logic and the full flow without real providers.

### Unit tests

- Profile extractors (section 7.9): feed recorded attribute maps from each provider.
- Provisioning (section 7.11): new user, returning user, email collision requiring confirmation.
- Linking rules (section 7.10): reject identity linked to another user; refuse unlinking the last login method.

```java
@Test
void emailCollisionRequiresConfirmationInsteadOfAutoLink() {
    given(identities.findByProviderAndProviderUserId("github", "583231")).willReturn(Optional.empty());
    given(users.existsByEmailIgnoreCase("victim@example.com")).willReturn(true);

    ProvisioningResult result = provisioning.findOrCreate(
            new SocialProfile("github", "583231", "victim@example.com", true, "Octo", null));

    assertThat(result.type()).isEqualTo(ProvisioningResult.Type.REQUIRES_LINK_CONFIRMATION);
    verify(identities, never()).save(any());
}
```

### Full flow with a mock OAuth2 server

`mock-oauth2-server` (`no.nav.security:mock-oauth2-server`) runs a real OIDC provider in tests, issuing tokens with claims you choose:

```java
@SpringBootTest(webEnvironment = RANDOM_PORT)
class SocialLoginFlowIT {

    static MockOAuth2Server provider = new MockOAuth2Server();

    @BeforeAll static void start() { provider.start(); }
    @AfterAll static void stop() { provider.shutdown(); }

    @DynamicPropertySource
    static void props(DynamicPropertyRegistry r) {
        r.add("spring.security.oauth2.client.provider.google.issuer-uri", () -> provider.issuerUrl("google").toString());
        r.add("spring.security.oauth2.client.registration.google.client-id", () -> "test-client");
        r.add("spring.security.oauth2.client.registration.google.client-secret", () -> "secret");
    }

    @Test
    void firstLoginCreatesAccount() {
        provider.enqueueCallback(new DefaultOAuth2TokenCallback("google", "google-sub-123", JOSEObjectType.JWT.getType(),
                List.of("test-client"), Map.of("email", "new@example.com", "email_verified", true), 3600));
        // drive the browser flow with an HTTP client that follows redirects and keeps cookies (or HtmlUnit),
        // then assert a local user linked to google/google-sub-123 exists
    }
}
```

For GitHub (plain OAuth 2.0), stub `api.github.com/user` and `/user/emails` with WireMock.

### Key takeaways

- Unit-test extractors, provisioning and linking rules, including takeover scenarios.
- Use a mock OIDC server for full-flow tests and WireMock for plain OAuth APIs.
- Never call real providers from automated tests.

---

## 11.7 Testing 2FA and OTP Verification

**Learning objectives**

- Test TOTP against standard vectors and with a controlled clock.
- Test the MFA login flow, limits and replay protection.

### RFC test vectors

RFC 6238 Appendix B provides vectors for SHA1 with the ASCII secret `12345678901234567890` (8-digit codes):

```java
@ParameterizedTest
@CsvSource({ "59, 94287082", "1111111109, 07081804", "1234567890, 89005924", "2000000000, 69279037" })
void matchesRfc6238Vectors(long unixTime, String expected8Digits) {
    byte[] secret = "12345678901234567890".getBytes(StandardCharsets.US_ASCII);
    String code8 = Totp8.code(secret, unixTime / 30);      // same algorithm with DIGITS = 8 for the vectors
    assertThat(code8).isEqualTo(expected8Digits);
}
```

### Clock-controlled verifier tests

```java
class TotpVerifierTest {

    private final MutableClock clock = MutableClock.at(Instant.parse("2026-12-10T10:00:00Z"));
    private final InMemoryMfaSecrets secrets = new InMemoryMfaSecrets();
    private final TotpVerifier verifier = new TotpVerifier(secrets, clock);
    private final UUID user = UUID.randomUUID();

    @Test
    void acceptsCurrentAndAdjacentSteps_rejectsReplay_andOldCodes() {
        byte[] key = secrets.enroll(user);
        long step = Totp.timeStep(clock.instant());

        assertThat(verifier.verify(user, Totp.code(key, step - 1))).isTrue();     // previous step within window
        assertThat(verifier.verify(user, Totp.code(key, step - 1))).isFalse();    // replay
        assertThat(verifier.verify(user, Totp.code(key, step))).isTrue();
        assertThat(verifier.verify(user, Totp.code(key, step - 3))).isFalse();    // too old
        assertThat(verifier.verify(user, "12345")).isFalse();                     // malformed
    }
}
```

### Flow tests

| Test | Expectation |
| --- | --- |
| Login with MFA enabled | 401 `mfa-required` with `mfaToken`, no access token |
| Verify with correct code | Tokens with `amr: ["pwd","otp"]` |
| Reuse `mfaToken` | Rejected |
| Use `mfaToken` as API bearer token | 401 (wrong audience) |
| 6 wrong codes | MFA locked; notification sent |
| Recovery code | Works once; second use fails |
| Disable MFA without code | Rejected |

### Key takeaways

- Validate the TOTP implementation against RFC 6238 vectors.
- Inject a `Clock` to test windows, replay and expiry deterministically.
- Test the MFA flow's negative paths: reuse, wrong audience, lockout.

---

## 11.8 Integration Testing with Keycloak

**Learning objectives**

- Run Keycloak in tests with Testcontainers and a realm import.
- Obtain real tokens and test services against them.

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
class OrderServiceKeycloakIT {

    @Container
    static KeycloakContainer keycloak = new KeycloakContainer("quay.io/keycloak/keycloak:26.8")
            .withRealmImportFile("/keycloak/shopsphere-test-realm.json");

    @DynamicPropertySource
    static void props(DynamicPropertyRegistry r) {
        r.add("spring.security.oauth2.resourceserver.jwt.issuer-uri",
              () -> keycloak.getAuthServerUrl() + "/realms/shopsphere");
    }

    @Autowired RestTestClient client;

    @Test
    void serviceAccountCanCallInternalReservationApi() {
        String token = clientCredentialsToken("order-service", "test-secret");
        client.post().uri("/internal/inventory/reservations").headers(h -> h.setBearerAuth(token))
              .contentType(MediaType.APPLICATION_JSON).body(Map.of("orderId", 42, "items", List.of()))
              .exchange().expectStatus().is2xxSuccessful();
    }

    @Test
    void customerTokenWithoutScopeIsForbidden() {
        String token = passwordToken("test-cli", "alice@example.com", "alice-password");   // test realm only
        client.post().uri("/internal/inventory/reservations").headers(h -> h.setBearerAuth(token))
              .exchange().expectStatus().isForbidden();
    }

    private static String clientCredentialsToken(String clientId, String secret) {
        return RestClient.create().post()
                .uri(keycloak.getAuthServerUrl() + "/realms/shopsphere/protocol/openid-connect/token")
                .contentType(MediaType.APPLICATION_FORM_URLENCODED)
                .body("grant_type=client_credentials&client_id=" + clientId + "&client_secret=" + secret)
                .retrieve().body(TokenResponse.class).accessToken();
    }
}
```

The test realm contains a `test-cli` client with **direct access grants enabled** solely to obtain user tokens in tests without a browser. Never enable it in real realms. Alternatively, drive the real authorization code flow with an HTTP client or Playwright for end-to-end tests.

| Practice | Why |
| --- | --- |
| Separate test realm JSON | Deterministic users, clients, secrets |
| Reuse one container per test suite | Keycloak startup takes seconds |
| Same Keycloak version as production | Catch behavior changes on upgrade |
| Tests for each role and scope combination your service relies on | Detect realm configuration drift |

### Key takeaways

- Testcontainers runs a real Keycloak with an imported test realm.
- Obtain tokens via client credentials (or a test-only direct grant client).
- Pin the production Keycloak version in tests.

---

## 11.9 Security Testing using Postman

**Learning objectives**

- Build a Postman collection for authentication and authorization testing.
- Automate it in CI with Newman.

### Collection structure

```
ShopSphere Security
├── 00 Auth
│   ├── Client credentials token (pre-request script stores {{serviceToken}})
│   └── User token (OAuth 2.0 helper: authorization code + PKCE)
├── 10 Authentication
│   ├── No token → 401
│   ├── Expired token → 401 invalid_token
│   ├── Tampered token → 401
│   └── ID token sent as access token → 401
├── 20 Authorization
│   ├── Customer reads own order → 200
│   ├── Customer reads other's order → 404
│   ├── Customer calls admin API → 403
│   └── Missing scope → 403 insufficient_scope
└── 30 Abuse
    ├── 20 rapid logins → 429
    └── Oversized page size → capped or 400
```

### Token via OAuth 2.0 helper

In the collection's **Authorization** tab choose OAuth 2.0 → Grant type "Authorization Code (With PKCE)", Auth URL and Token URL from Keycloak discovery, client `postman-dev` (a dev-realm client with redirect `https://oauth.pstmn.io/v1/callback`). Postman opens the browser login and stores the token.

### Pre-request script for service tokens

```javascript
const tokenUrl = pm.environment.get("keycloakUrl") + "/realms/shopsphere/protocol/openid-connect/token";
const exp = pm.environment.get("serviceTokenExp");
if (!exp || Date.now() > Number(exp) - 30000) {
  pm.sendRequest({
    url: tokenUrl, method: "POST",
    header: { "Content-Type": "application/x-www-form-urlencoded" },
    body: { mode: "urlencoded", urlencoded: [
      { key: "grant_type", value: "client_credentials" },
      { key: "client_id", value: pm.environment.get("clientId") },
      { key: "client_secret", value: pm.environment.get("clientSecret") } ] }
  }, (err, res) => {
    const body = res.json();
    pm.environment.set("serviceToken", body.access_token);
    pm.environment.set("serviceTokenExp", Date.now() + body.expires_in * 1000);
  });
}
```

### Tests

```javascript
pm.test("returns 403 insufficient_scope", () => {
  pm.response.to.have.status(403);
  pm.expect(pm.response.headers.get("WWW-Authenticate")).to.include("insufficient_scope");
});
```

```bash
newman run shopsphere-security.postman_collection.json -e staging.postman_environment.json --reporters cli,junit
```

Keep secrets in Postman vault or CI secrets, never in exported environment files committed to Git.

### Key takeaways

- Organize collections by authentication, authorization and abuse cases.
- Use the OAuth 2.0 helper for user tokens and scripts for service tokens.
- Run collections in CI with Newman; keep secrets out of exports.

---

## 11.10 OWASP Security Testing Basics

**Learning objectives**

- Combine automated scanning with manual testing guided by OWASP resources.

### Testing layers

| Technique | Tools | When |
| --- | --- | --- |
| SAST (static analysis) | CodeQL, Semgrep, SpotBugs + FindSecBugs | Every pull request |
| SCA (dependencies) | Dependency-Check, Dependabot, Trivy | Every build, daily |
| DAST (dynamic scanning) | OWASP ZAP baseline/API scan | Nightly against staging |
| Manual testing | OWASP Web Security Testing Guide (WSTG), ASVS as checklist | Before major releases, after auth changes |
| Penetration test | External testers | Annually and for major changes |

### ZAP API scan in CI

```bash
docker run --rm -v "$(pwd)":/zap/wrk:rw ghcr.io/zaproxy/zaproxy:stable zap-api-scan.py \
  -t https://staging.shopsphere.example/v3/api-docs -f openapi \
  -z "-config replacer.full_list(0).description=auth \
      -config replacer.full_list(0).enabled=true \
      -config replacer.full_list(0).matchtype=REQ_HEADER \
      -config replacer.full_list(0).matchstr=Authorization \
      -config replacer.full_list(0).replacement=Bearer\ ${STAGING_TOKEN}" \
  -r zap-report.html
```

### Manual checks specific to authentication

| Check | How |
| --- | --- |
| IDOR | Replay requests with another user's IDs and token |
| JWT attacks | `alg:none`, HS256 with public key, modified claims, expired tokens |
| Redirect URI manipulation | Try altered `redirect_uri` values at Keycloak |
| CSRF | Cross-origin form posts against cookie-authenticated endpoints |
| Enumeration | Compare responses/timing for existing vs unknown emails |
| Rate limits | Burst logins, OTP attempts, password reset emails |
| Session handling | Session ID changes on login; logout invalidates; cookies flagged |

The OWASP Application Security Verification Standard (ASVS) chapters on authentication, session management and access control make a good release checklist for an IAM service.

### Key takeaways

- Combine SAST, SCA and DAST in CI with periodic manual and external testing.
- ZAP's API scan uses your OpenAPI spec and an authorization header.
- Manually test JWT, OAuth redirect, IDOR, CSRF and enumeration cases.

---

## 11.11 Token Expiration and Revocation Testing

**Learning objectives**

- Test expiry, refresh rotation, reuse detection and revocation deterministically.

### Controlling time in token validation

```java
@TestConfiguration
class FixedClockJwtConfig {

    @Bean
    MutableClock clock() { return MutableClock.at(Instant.parse("2026-12-10T10:00:00Z")); }

    @Bean
    JwtDecoder jwtDecoder(JWKSet keys, MutableClock clock) throws JOSEException {
        NimbusJwtDecoder decoder = NimbusJwtDecoder.withJwkSource(new ImmutableJWKSet<>(keys.toPublicJWKSet())).build();
        JwtTimestampValidator timestamps = new JwtTimestampValidator(Duration.ofSeconds(60));
        timestamps.setClock(clock);
        decoder.setJwtValidator(new DelegatingOAuth2TokenValidator<>(timestamps, new JwtIssuerValidator(ISSUER)));
        return decoder;
    }
}

@Test
void accessTokenExpiresAfterFifteenMinutesPlusSkew() {
    String token = issueAccessToken("alice");                 // issued at 10:00 with the same clock
    callMe(token).expectStatus().isOk();
    clock.advance(Duration.ofMinutes(15).plusSeconds(61));
    callMe(token).expectStatus().isUnauthorized();
}
```

### Refresh and revocation scenarios

| Scenario | Assertion |
| --- | --- |
| Refresh rotates | New refresh token differs; old one marked used |
| Reuse after grace period | 401 `invalid_grant`; whole family revoked; audit event written |
| Reuse within grace period | Rejected without revoking the family |
| Absolute expiry | Refresh fails after 90 days even with continuous use |
| Logout | Refresh fails; access token rejected if deny list enabled |
| Password reset | All families revoked; old access tokens fail token version check |
| Deactivation | Refresh fails; `tv` check rejects current access tokens |
| Role removed | Next refreshed access token lacks the role |

```java
@Test
void reusingRotatedRefreshTokenRevokesFamily() {
    TokenResponse first = login("alice@example.com", "Correct-Horse-Battery-9");
    TokenResponse second = refresh(first.refreshToken());
    clock.advance(Duration.ofSeconds(30));                                  // beyond reuse grace

    assertThatThrownBy(() -> refresh(first.refreshToken())).isInstanceOf(InvalidGrantException.class);
    assertThatThrownBy(() -> refresh(second.refreshToken())).isInstanceOf(InvalidGrantException.class);
    assertThat(audit.events()).anyMatch(e -> e.type().equals("REFRESH_TOKEN_REUSE"));
}
```

### Key takeaways

- Inject a clock into token validators and services to test expiry precisely.
- Cover rotation, reuse detection, absolute limits and every revocation trigger.
- Assert audit events for security-relevant outcomes.

---

## 11.12 Production Security Configuration

**Learning objectives**

- Apply a production hardening checklist for Spring services and Keycloak.

### Spring Boot production profile

```yaml
# application-prod.yaml
server:
  forward-headers-strategy: native              # behind a trusted load balancer only
  error:
    include-stacktrace: never
    include-message: never
    include-binding-errors: never
  servlet:
    session:
      cookie: { name: __Host-SESSION, http-only: true, secure: true, same-site: lax }
  ssl:
    enabled: false                              # TLS terminated at the ingress; enable for end-to-end TLS

management:
  server:
    port: 8081                                  # separate port, not exposed through ingress
  endpoints:
    web:
      exposure:
        include: health, info, prometheus
  endpoint:
    health:
      show-details: when-authorized
      probes: { enabled: true }

spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://id.shopsphere.example/realms/shopsphere
          audiences: shopsphere-api
  jackson:
    deserialization:
      fail-on-unknown-properties: false         # tolerant for normal DTOs; strict per-endpoint where needed

logging:
  level:
    org.springframework.security: INFO          # never DEBUG/TRACE in production
```

### Checklist

| Area | Item | Done when |
| --- | --- | --- |
| Transport | TLS everywhere, HSTS with preload | SSL Labs grade A; no HTTP endpoints |
| Headers | CSP, frame-ancestors, nosniff, referrer policy | Verified with a header scanner |
| Authentication | Keycloak with MFA for staff, passkeys offered, brute-force protection | Policies configured and tested |
| Tokens | 5 to 15 min access tokens, rotation, audience checks | Tests in 11.4 and 11.11 pass |
| Authorization | Deny by default; ownership checks; endpoint coverage test | Matrix and coverage tests pass |
| Secrets | From secrets manager; rotated; none in Git | gitleaks clean; rotation runbook exists |
| Keys | Signing key rotation scheduled | Rotation tested in staging |
| Actuator | Separate port, minimal exposure | `/actuator/env` unreachable externally |
| Errors | No stack traces or internal messages | DAST finds no info leaks |
| Logging | No tokens/passwords/PII in logs; audit logs shipped | Masking tests pass |
| Monitoring | Auth failure, lockout, reuse and DLQ alerts | Alerts fire in drills |
| Dependencies | SCA in CI, patch SLAs, supported versions | No open criticals |
| Keycloak | Admin console internal, bootstrap admin removed, events on, backups, HA | Reviewed against Keycloak's server guides |
| Incident response | Runbooks for token theft, key compromise, account takeover | Tabletop exercise done |

### Key takeaways

- Production profiles hide errors, isolate actuator, harden cookies and keep security logging at INFO.
- A checklist with "done when" criteria turns hardening into verifiable work.
- Rehearse incident response for identity incidents.

---

## Part 11 exercises

1. Write the authorization matrix test for every Order Service endpoint.
2. Add the endpoint coverage test from section 10.6 to each service.
3. Run Order Service against Testcontainers Keycloak and test client credentials and missing scopes.
4. Add a nightly ZAP API scan and triage its first report.

---

# Appendix A: Property Cheat Sheet

### Spring Security OAuth2 (Spring Boot)

| Property | Purpose |
| --- | --- |
| `spring.security.oauth2.resourceserver.jwt.issuer-uri` | Issuer; enables discovery and issuer validation |
| `spring.security.oauth2.resourceserver.jwt.jwk-set-uri` | JWKS location (skips discovery) |
| `spring.security.oauth2.resourceserver.jwt.audiences` | Required audiences |
| `spring.security.oauth2.resourceserver.jwt.authorities-claim-name` | Claim mapped to authorities |
| `spring.security.oauth2.resourceserver.jwt.authority-prefix` | Prefix for mapped authorities |
| `spring.security.oauth2.resourceserver.jwt.principal-claim-name` | Claim used as principal name |
| `spring.security.oauth2.resourceserver.opaquetoken.introspection-uri` | Introspection for opaque tokens |
| `spring.security.oauth2.client.registration.<id>.*` | Client ID, secret, grant type, scopes, redirect URI |
| `spring.security.oauth2.client.provider.<id>.issuer-uri` | Provider discovery |
| `spring.security.oauth2.authorizationserver.*` | Spring Authorization Server settings |

### Keycloak container environment

| Variable | Purpose |
| --- | --- |
| `KC_BOOTSTRAP_ADMIN_USERNAME` / `_PASSWORD` | Temporary initial admin (Keycloak 26+) |
| `KC_DB`, `KC_DB_URL`, `KC_DB_USERNAME`, `KC_DB_PASSWORD` | Database |
| `KC_HOSTNAME` | Public URL; fixes the token issuer |
| `KC_HOSTNAME_ADMIN` | Separate admin console URL |
| `KC_PROXY_HEADERS` | `xforwarded` or `forwarded` behind a trusted proxy |
| `KC_HTTP_ENABLED` | Allow HTTP when TLS terminates at the proxy |
| `KC_HEALTH_ENABLED`, `KC_METRICS_ENABLED` | Management endpoints on port 9000 |

---

# Appendix B: Threat-to-Control Matrix

| Threat | Primary controls | Sections |
| --- | --- | --- |
| Credential stuffing | Breach checks, MFA, rate limiting, monitoring | 2.2, 8, 9.2, 9.3 |
| Phishing | Passkeys, step-up, new-device alerts | 8.1, 8.11, 2.7 |
| Token theft | Short lifetimes, BFF, rotation with reuse detection, DPoP | 3.4, 3.8, 3.9, 3.10 |
| IDOR | Ownership checks, scoped queries, 404 responses | 4.9 |
| Privilege escalation | Anti-escalation rules, audit, four-eyes approval | 4.4, 9.9 |
| Account takeover via social login | No email-based auto-linking, re-authentication to link | 7.10 |
| CSRF | CSRF tokens for cookie auth, SameSite | 1.9, 9.5 |
| XSS | Encoding, sanitization, CSP, HttpOnly cookies | 9.5 |
| Session fixation | Session ID change on login | 9.4 |
| SQL injection | Parameter binding, allowlists, least privilege | 9.6 |
| Secret leakage | Secrets manager, scanning, rotation | 9.7 |
| Vulnerable dependencies | SCA, SBOM, patch SLAs | 9.12 |
| Header spoofing between services | Validate tokens in every service | 10.4 |
| Signing key compromise | KMS, rotation, compromise playbook | 3.3, 3.10 |

---

# Appendix C: Common Mistakes

| Mistake | Consequence | Section |
| --- | --- | --- |
| Hand-written JWT filters | Missing checks, inconsistent errors | 3.6 |
| HS256 with a secret shared by many services | Any service can forge tokens | 3.2 |
| Not validating `aud` | Tokens for other APIs accepted | 3.3, 6.9 |
| Long-lived access tokens | Stolen tokens usable for days | 3.4 |
| Tokens in `localStorage` | Stolen by any XSS | 3.9 |
| Tokens in URLs | Leaked via logs, history, Referer | 3.9, 7.8 |
| Checking roles instead of permissions in code | Policy changes need deploys | 4.2 |
| Missing ownership checks | IDOR | 4.9 |
| Self-invocation of secured methods | Checks silently skipped | 4.6 |
| Disabling CSRF for cookie-based apps | Cross-site request forgery | 1.9 |
| Revealing whether emails exist | Account enumeration | 2.1, 2.3 |
| Auto-linking social accounts by email | Account takeover | 7.10 |
| SMS as the only MFA option | SIM swap takeovers | 8.6 |
| Trusting `X-User-Id` headers | Impersonation from inside the network | 10.4 |
| Password grant / direct access grants enabled | Apps handle passwords; no MFA | 5.1, 6.4 |
| Issuer mismatch between Docker and browser URLs | Every token rejected | 6.9 |
| TRACE security logging in production | Sensitive data in logs | 1.3 |

---

# Sources and Further Reading

- Spring Security reference documentation: https://docs.spring.io/spring-security/reference/
- What's new in Spring Security 7.0: https://docs.spring.io/spring-security/reference/7.0/whats-new.html
- Spring Security multi-factor authentication: https://docs.spring.io/spring-security/reference/servlet/authentication/mfa.html
- Spring Authorization Server moving to Spring Security 7.0: https://spring.io/blog/category/engineering
- Spring Boot 4 starter renames (OpenRewrite recipe): https://docs.openrewrite.org/recipes/java/spring/boot4/renamedeprecatedstartersmanagedversions
- Keycloak documentation and server guides: https://www.keycloak.org/documentation
- Keycloak release notes (26.x): https://www.keycloak.org/docs/26.8.2/release_notes/
- OWASP Top 10:2025: https://owasp.org/Top10/2025/
- OWASP API Security Top 10 (2023): https://owasp.org/API-Security/
- OWASP ASVS and Web Security Testing Guide: https://owasp.org/www-project-application-security-verification-standard/
- RFC 6749 (OAuth 2.0), RFC 7636 (PKCE), RFC 6750 (Bearer tokens), RFC 7519 (JWT), RFC 8693 (Token exchange), RFC 9449 (DPoP), RFC 9470 (Step-up challenge), RFC 6238 (TOTP): https://www.rfc-editor.org/
- OpenID Connect Core 1.0: https://openid.net/specs/openid-connect-core-1_0.html
- NIST SP 800-63B, Digital Identity Guidelines (authentication): https://pages.nist.gov/800-63-4/

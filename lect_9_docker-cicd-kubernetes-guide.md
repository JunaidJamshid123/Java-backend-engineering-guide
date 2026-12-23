# Docker, CI/CD and Kubernetes for Spring Boot Microservices

### Containerize, automate and deploy the ShopSphere platform

> **Who this guide is for:** Spring Boot developers who want to package services as containers, build automated pipelines, and run microservices on Kubernetes in production.
>
> **How to use it:** Work through the parts in order. Each section has learning objectives, theory, diagrams, working examples, common mistakes and key takeaways. Exercises close each part.

---

## What you will build

ShopSphere (the Amazon-style platform used in the earlier guides) goes from source code on a laptop to a production Kubernetes cluster:

```mermaid
flowchart LR
    DEV[Developer] -->|git push| GH[GitHub repository]
    GH -->|triggers| GHA["GitHub Actions<br/>build · test · scan"]
    GHA -->|docker push| REG[(Docker Hub / GHCR)]
    GHA -->|helm upgrade| K8S
    subgraph K8S["Kubernetes cluster"]
        GW[Gateway API<br/>HTTPS] --> APIGW[api-gateway]
        APIGW --> PS[product-service]
        APIGW --> OS[order-service]
        APIGW --> US[user-service]
        OS --> PG[(PostgreSQL)]
        PS --> PG
        OS --> RD[(Redis)]
    end
    REG -->|image pull| K8S
    K8S -->|logs, metrics| OBS[Prometheus · Grafana · Loki]
```

| Stage | Tooling in this guide |
| --- | --- |
| Package | Dockerfile (multi-stage, layered), Cloud Native Buildpacks |
| Run locally | Docker Compose with PostgreSQL, MySQL, Redis |
| Automate | GitHub Actions: Maven build, tests, quality gates, scans, image build and push |
| Orchestrate | Kubernetes: Deployments, Services, Gateway API, probes, HPA, StatefulSets, Helm |
| Operate | Blue-green and canary releases, TLS with cert-manager, centralized logs, monitoring, backups, rollback |

---

## Versions used

| Component | Version | Notes |
| --- | --- | --- |
| Java | 21 (LTS) | Java 25 LTS works the same way |
| Spring Boot | 4.x | Examples also work on 3.3+ unless noted |
| Docker Engine / BuildKit | Current | BuildKit is the default builder |
| Docker Compose | v2 (`docker compose`) | The old `docker-compose` v1 binary is retired |
| Kubernetes | 1.35 to 1.37 | 1.37 released August 2026 |
| Helm | 4.x | Released November 2025; Helm 3 charts still work |
| Ingress | Gateway API (recommended), or a maintained Ingress controller | The community ingress-nginx controller was retired in March 2026 |
| GitHub Actions | `actions/checkout@v6`, `actions/setup-java@v5`, `docker/*` actions | Keep action versions current with Dependabot |

### Recent ecosystem changes that affect older tutorials

| Change | What to do |
| --- | --- |
| **ingress-nginx retired** (no releases or security fixes after March 2026) | Use Gateway API with a maintained implementation (Envoy Gateway, Cilium, Istio, kgateway, NGINX Gateway Fabric), or another maintained Ingress controller |
| **Bitnami free images and charts discontinued** (2025) | Don't build on `bitnami/*` images or charts; use official images, operators (CloudNativePG), or managed services |
| **Docker Hub pull limits** | Authenticate pulls in CI and clusters; use a pull-through cache or mirror |
| **Helm 4** | Server-side apply by default for new releases, OCI registries first-class; check plugin compatibility |
| **Compose file `version:` key** | Obsolete; omit it |

---

## Roadmap

| Part | Topic |
| --- | --- |
| 1 | Docker and containerization (14 sections) |
| 2 | CI/CD and build automation (14 sections) |
| 3 | Kubernetes and container orchestration (18 sections) |
| 4 | Production deployment and DevOps integration (12 sections) |

---

# Part 1: Docker and Containerization

## 1.1 Introduction to Docker and Containerization

**Learning objectives**

- Explain what a container is and the problem it solves.
- Compare containers with virtual machines.
- Know the standards (OCI) behind Docker.

### The problem

"It works on my machine" comes from differences between environments: JDK versions, OS libraries, environment variables, file paths, timezone data. A **container** packages an application **with everything it needs to run** (runtime, libraries, configuration defaults) into an **image**, which runs the same way on a laptop, a CI runner and a production cluster.

### Containers vs virtual machines

```mermaid
flowchart TB
    subgraph vm["Virtual machines"]
        HW1[Hardware] --> HV[Hypervisor]
        HV --> G1["Guest OS<br/>+ JDK + order-service"]
        HV --> G2["Guest OS<br/>+ JDK + product-service"]
    end
    subgraph ct["Containers"]
        HW2[Hardware] --> OS[Host OS kernel]
        OS --> RT[Container runtime]
        RT --> C1["order-service<br/>+ JRE + libs"]
        RT --> C2["product-service<br/>+ JRE + libs"]
    end
```

| | Virtual machine | Container |
| --- | --- | --- |
| Isolation | Full OS per VM (hypervisor) | Process isolation on a shared kernel (namespaces, cgroups) |
| Size | Gigabytes | Tens to hundreds of megabytes |
| Startup | Minutes | Milliseconds (plus your app's startup) |
| Density | Few per host | Many per host |
| Security boundary | Strong | Weaker; harden with non-root users, seccomp, read-only filesystems |

### How isolation works (Linux)

| Kernel feature | Isolates |
| --- | --- |
| Namespaces (pid, net, mnt, uts, ipc, user) | What the process can see: its own process tree, network stack, filesystem view, hostname |
| cgroups | What the process can use: CPU, memory, I/O limits |
| Union filesystems (overlayfs) | Layered, copy-on-write image filesystems |

On macOS and Windows, Docker Desktop runs a small Linux VM to provide the kernel.

### Standards

The **Open Container Initiative (OCI)** standardizes image format, runtime and distribution. Images built by Docker run on containerd, CRI-O, Podman and Kubernetes; registries such as Docker Hub, GHCR and ECR all speak the OCI distribution protocol.

### Why containers for Spring Boot microservices

| Benefit | ShopSphere example |
| --- | --- |
| Identical artifact everywhere | The image tested in CI is the exact image deployed to production |
| Fast, isolated local environments | `docker compose up` starts PostgreSQL, Redis and five services |
| Independent deployment | Order Service upgrades its JRE without touching Product Service |
| Orchestration-ready | Kubernetes schedules, heals and scales containers |

### Key takeaways

- A container is an isolated process running from an image that bundles the app and its dependencies.
- Containers share the host kernel: lighter and faster than VMs, with a weaker isolation boundary.
- OCI standards make images portable across runtimes and registries.

---

## 1.2 Docker Architecture: Images, Containers, Docker Engine

**Learning objectives**

- Name Docker's components and their responsibilities.
- Understand image layers and the container lifecycle.

### Components

```mermaid
flowchart LR
    CLI["docker CLI"] -->|REST API| D["dockerd<br/>(Docker Engine)"]
    D --> BK["BuildKit<br/>(builds images)"]
    D --> CD[containerd]
    CD --> SHIM[containerd-shim]
    SHIM --> RUNC["runc<br/>(creates the container process)"]
    D <-->|push / pull| REG[(Registry<br/>Docker Hub, GHCR, ECR)]
```

| Component | Role |
| --- | --- |
| Docker CLI | Sends commands to the daemon |
| `dockerd` | Manages images, containers, networks, volumes |
| BuildKit | Builds images: parallel stages, caching, cache mounts, secrets |
| containerd | Container lifecycle runtime (also used directly by Kubernetes) |
| runc | Low-level OCI runtime that creates namespaces and cgroups |
| Registry | Stores and distributes images |

### Images and layers

An **image** is a read-only stack of **layers** plus metadata (entrypoint, environment, exposed ports). Each Dockerfile instruction that changes the filesystem creates a layer.

```mermaid
flowchart BT
    L1["Layer 1: Ubuntu base"] --> L2["Layer 2: JRE 21"]
    L2 --> L3["Layer 3: dependencies (BOOT-INF/lib)"]
    L3 --> L4["Layer 4: Spring Boot loader"]
    L4 --> L5["Layer 5: application classes"]
    L5 --> RW["Container: thin writable layer"]
```

- Layers are content-addressed (SHA-256) and **shared** between images: ten services on the same JRE base store it once.
- When an image is rebuilt, unchanged layers are reused from cache; only changed layers are pushed and pulled.
- A **container** adds a thin writable layer on top. Deleting the container deletes that layer, which is why data must live in volumes (section 1.9).

### Container lifecycle

```mermaid
stateDiagram-v2
    [*] --> Created : docker create
    Created --> Running : docker start
    Running --> Paused : docker pause
    Paused --> Running : docker unpause
    Running --> Exited : process ends / docker stop
    Exited --> Running : docker start
    Exited --> [*] : docker rm
```

`docker stop` sends `SIGTERM`, waits (10 s by default), then `SIGKILL`. Spring Boot handles `SIGTERM` with graceful shutdown when the JVM is PID 1 or receives signals properly (section 1.3).

### Key takeaways

- The CLI talks to `dockerd`, which delegates building to BuildKit and running to containerd and runc.
- Images are stacks of cached, shareable layers; containers add a writable layer.
- Containers are disposable: persistent data belongs in volumes.

---

## 1.3 Writing Dockerfiles for Spring Boot Applications

**Learning objectives**

- Write a correct, secure Dockerfile for a Spring Boot fat jar.
- Use Spring Boot's layered jar extraction.
- Know the Buildpacks alternative.

### A first Dockerfile

```dockerfile
# order-service/Dockerfile (simple version)
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY target/order-service-*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

```bash
./mvnw -q package -DskipTests
docker build -t shopsphere/order-service:dev .
```

This works, but every code change rebuilds and re-pushes one 80 MB layer containing all dependencies.

### Dockerfile instructions

| Instruction | Purpose |
| --- | --- |
| `FROM` | Base image (pin a version: `eclipse-temurin:21-jre`, ideally by digest in production) |
| `WORKDIR` | Working directory, created if missing |
| `COPY` / `ADD` | Copy files into the image (prefer `COPY`; `ADD` also extracts archives and fetches URLs) |
| `RUN` | Run a command at build time, creating a layer |
| `ENV` | Environment variable at build and run time |
| `ARG` | Build-time variable |
| `EXPOSE` | Documents the listening port (doesn't publish it) |
| `USER` | User for subsequent instructions and the container process |
| `ENTRYPOINT` / `CMD` | Process to run / default arguments |
| `HEALTHCHECK` | Command Docker runs to check health |
| `LABEL` | Metadata (OCI labels: source, version, revision) |

### Layered jars

Spring Boot jars can be **extracted into layers** ordered by how often they change:

| Layer | Content | Changes |
| --- | --- | --- |
| `dependencies` | Release third-party jars | Rarely |
| `spring-boot-loader` | Launcher classes | Rarely |
| `snapshot-dependencies` | SNAPSHOT jars | Sometimes |
| `application` | Your classes and resources | Every commit |

```dockerfile
# order-service/Dockerfile (layered)
FROM eclipse-temurin:21-jre AS builder
WORKDIR /builder
COPY target/order-service-*.jar application.jar
RUN java -Djarmode=tools -jar application.jar extract --layers --destination extracted

FROM eclipse-temurin:21-jre
WORKDIR /application
RUN groupadd --system spring && useradd --system --gid spring spring
COPY --from=builder /builder/extracted/dependencies/ ./
COPY --from=builder /builder/extracted/spring-boot-loader/ ./
COPY --from=builder /builder/extracted/snapshot-dependencies/ ./
COPY --from=builder /builder/extracted/application/ ./
USER spring:spring
EXPOSE 8080
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-jar", "application.jar"]
```

Now a code change rebuilds and pushes only the small `application` layer (often under 1 MB). The `jarmode=tools` extraction is available since Spring Boot 3.3; older versions used `-Djarmode=layertools -jar app.jar extract`.

### Essentials for every Spring Boot image

| Practice | Why |
| --- | --- |
| **Exec form** `ENTRYPOINT ["java", ...]` | Java is PID 1 and receives `SIGTERM` for graceful shutdown; shell form (`ENTRYPOINT java -jar ...`) wraps it in `/bin/sh`, which doesn't forward signals |
| **Non-root user** | A compromised app doesn't get root inside the container |
| **JRE, not JDK** | Smaller, fewer tools for attackers |
| **Container-aware memory** (`-XX:MaxRAMPercentage=75`) | Heap sized from the container limit, leaving room for metaspace, threads, buffers |
| Graceful shutdown | `server.shutdown=graceful` (default in recent Boot) and `spring.lifecycle.timeout-per-shutdown-phase=20s` |
| Pinned base image | Reproducible builds |

### Faster startup with CDS (optional)

Class Data Sharing archives speed up JVM startup. Spring Boot supports a training run that exits after the context refreshes:

```dockerfile
# after copying the layers, as the spring user
RUN java -XX:ArchiveClassesAtExit=application.jsa -Dspring.context.exit=onRefresh -jar application.jar
ENTRYPOINT ["java", "-XX:SharedArchiveFile=application.jsa", "-XX:MaxRAMPercentage=75", "-jar", "application.jar"]
```

Newer JDKs (24+) add an AOT cache that goes further; check the Spring Boot "Efficient deployments" documentation for your JDK version. Training runs must not need external services (set properties so the context starts without connecting, or use the `onRefresh` exit point as above).

### Alternative: Cloud Native Buildpacks

```bash
./mvnw spring-boot:build-image -Dspring-boot.build-image.imageName=shopsphere/order-service:dev
```

| | Dockerfile | Buildpacks (`build-image`) |
| --- | --- | --- |
| Control | Full | Opinionated defaults |
| Layering, non-root, memory calculator | You write them | Built in |
| Base image patching | Rebuild | `pack rebase` swaps the OS layer without rebuilding |
| Docker daemon needed | Yes (or BuildKit) | Yes |
| Good for | Custom needs, learning | Standardized platform builds |

ShopSphere uses Dockerfiles in this guide so every step is visible.

### Key takeaways

- Use exec-form entrypoints, non-root users, JRE base images and container-aware memory settings.
- Extract Spring Boot layers so code changes rebuild only a tiny layer.
- Buildpacks produce well-structured images without a Dockerfile.

---

## 1.4 Building and Running Docker Images

**Learning objectives**

- Build, run, inspect and clean up images and containers.

### Build

```bash
docker build -t shopsphere/order-service:1.4.0 -t shopsphere/order-service:latest .
docker build --build-arg JAR_FILE=target/order-service-1.4.0.jar -t shopsphere/order-service:1.4.0 .
docker build --platform linux/amd64,linux/arm64 -t shopsphere/order-service:1.4.0 --push .   # multi-arch (buildx)
docker images shopsphere/order-service
docker history shopsphere/order-service:1.4.0          # layers and their sizes
```

### Run

```bash
docker run -d --name order-service \
  -p 8081:8080 \
  -e SPRING_PROFILES_ACTIVE=docker \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://host.docker.internal:5432/orders \
  --memory 768m --cpus 1.0 \
  shopsphere/order-service:1.4.0
```

| Flag | Meaning |
| --- | --- |
| `-d` | Detached (background) |
| `--name` | Container name |
| `-p host:container` | Publish a port |
| `-e`, `--env-file` | Environment variables |
| `-v` | Volume or bind mount |
| `--network` | Attach to a network |
| `--memory`, `--cpus` | Resource limits (the JVM reads them) |
| `--rm` | Remove the container when it exits |
| `-it` | Interactive terminal |

### Inspect and debug

```bash
docker ps                                   # running containers
docker logs -f order-service                # follow logs
docker exec -it order-service sh            # shell inside (if the image has one)
docker inspect order-service | jq '.[0].State'
docker stats                                # live CPU and memory
docker cp order-service:/application/logs ./logs
```

### Clean up

```bash
docker stop order-service && docker rm order-service
docker image prune             # dangling images
docker system prune -a --volumes   # everything unused: careful, removes volumes
docker system df               # disk usage
```

### Key takeaways

- `docker build -t` creates tagged images; `docker run` starts containers with ports, env and limits.
- `logs`, `exec`, `inspect` and `stats` are the core debugging tools.
- Prune regularly, but understand what `--volumes` deletes.

---

## 1.5 Multi-Stage Docker Builds

**Learning objectives**

- Build the jar inside Docker with a multi-stage build.
- Cache Maven dependencies across builds.

### Why multi-stage

A build needs the JDK, Maven and the source code; the runtime needs only a JRE and the extracted jar. Multi-stage builds run both in one Dockerfile and copy only the results into the final image.

```mermaid
flowchart LR
    subgraph s1["Stage 1: build (JDK + Maven)"]
        SRC[pom.xml + src] --> MVN[mvn package]
        MVN --> JAR[app.jar]
    end
    subgraph s2["Stage 2: extract"]
        JAR --> EXT[extract layers]
    end
    subgraph s3["Stage 3: runtime (JRE only)"]
        EXT --> IMG["final image<br/>~200 MB"]
    end
```

### ShopSphere's production Dockerfile

```dockerfile
# syntax=docker/dockerfile:1
# order-service/Dockerfile

########## Stage 1: build ##########
FROM eclipse-temurin:21-jdk AS build
WORKDIR /workspace
# 1. Copy only build descriptors first: this layer stays cached until the POM changes
COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
RUN --mount=type=cache,target=/root/.m2 ./mvnw -B -q dependency:go-offline
# 2. Copy sources and build
COPY src/ src/
RUN --mount=type=cache,target=/root/.m2 ./mvnw -B -q package -DskipTests \
 && cp target/*.jar application.jar

########## Stage 2: extract layers ##########
FROM eclipse-temurin:21-jre AS extract
WORKDIR /extract
COPY --from=build /workspace/application.jar .
RUN java -Djarmode=tools -jar application.jar extract --layers --destination extracted

########## Stage 3: runtime ##########
FROM eclipse-temurin:21-jre
ARG VERSION=dev
ARG REVISION=unknown
LABEL org.opencontainers.image.title="order-service" \
      org.opencontainers.image.source="https://github.com/shopsphere/shopsphere" \
      org.opencontainers.image.version="${VERSION}" \
      org.opencontainers.image.revision="${REVISION}"
WORKDIR /application
RUN groupadd --system spring && useradd --system --gid spring --no-create-home spring
COPY --from=extract /extract/extracted/dependencies/ ./
COPY --from=extract /extract/extracted/spring-boot-loader/ ./
COPY --from=extract /extract/extracted/snapshot-dependencies/ ./
COPY --from=extract /extract/extracted/application/ ./
USER spring:spring
EXPOSE 8080
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError"
ENTRYPOINT ["java", "-jar", "application.jar"]
```

| Technique | Effect |
| --- | --- |
| Copy `pom.xml` before `src` | Dependency download is cached until the POM changes |
| `--mount=type=cache,target=/root/.m2` | BuildKit keeps the Maven repository between builds, even when the layer is invalidated |
| `-DskipTests` in the image build | Tests run in CI before the image build (Part 2), not twice |
| Separate extract stage | The final image contains no JDK, Maven or source |
| `JAVA_TOOL_OPTIONS` | JVM options without changing the entrypoint; overridable at runtime |
| `-XX:+ExitOnOutOfMemoryError` | The container exits and gets restarted instead of limping on |

### Building a single stage

```bash
docker build --target build -t order-service:build-stage .     # debug the build stage
```

### Build in CI or in Docker?

| | Build jar in CI, then `COPY` it | Build jar in Docker (multi-stage above) |
| --- | --- | --- |
| Test results and caching | Native to CI (setup-java cache) | Docker layer/cache mounts |
| Reproducibility | Depends on CI runner | Fully defined in the Dockerfile |
| Speed | Usually faster in CI with cache | Fast with BuildKit cache export |

ShopSphere's pipeline (Part 2) runs `mvn verify` in CI, then builds the image with a Dockerfile that copies the tested jar, so the shipped bytes are the tested bytes. The multi-stage Dockerfile above is what developers use locally without a JDK installed.

### Key takeaways

- Multi-stage builds separate build tools from the runtime image.
- Order instructions from least to most frequently changing, and use BuildKit cache mounts.
- Ship the same jar that passed the tests.

---

## 1.6 Optimizing Image Size and Build Performance

**Learning objectives**

- Reduce image size and attack surface.
- Speed up builds with caching and context control.

### `.dockerignore`

```gitignore
# .dockerignore
.git
.github
.idea
*.iml
target/
!target/*.jar
**/node_modules
*.md
docker-compose*.yml
.env
```

The build context is sent to BuildKit on every build. Excluding `.git` and build output keeps builds fast and prevents secrets (`.env`) from ending up in images.

### Base image choices

| Base | Approx. compressed size | Shell / package manager | Notes |
| --- | --- | --- | --- |
| `eclipse-temurin:21-jdk` | ~200 MB | Yes | Build stages only |
| `eclipse-temurin:21-jre` (Ubuntu) | ~90 MB | Yes | Good default runtime |
| `eclipse-temurin:21-jre-alpine` | ~70 MB | Yes (apk) | musl libc; test carefully |
| Distroless Java (`gcr.io/distroless/java21-debian12`) | ~80 MB | **No** | Minimal attack surface; debugging harder |
| Custom `jlink` runtime | ~50 to 70 MB | Optional | Only the JDK modules you need |

Sizes vary by release; measure with `docker images` and inspect layers with `dive`.

### Custom runtime with jlink

```dockerfile
FROM eclipse-temurin:21-jdk AS jre-build
RUN jlink --add-modules java.base,java.logging,java.naming,java.sql,java.management,java.instrument,java.security.jgss,jdk.unsupported,java.net.http,jdk.crypto.ec \
          --strip-debug --no-man-pages --no-header-files --compress=zip-6 \
          --output /javaruntime

FROM debian:bookworm-slim
ENV JAVA_HOME=/opt/java/openjdk PATH="/opt/java/openjdk/bin:${PATH}"
COPY --from=jre-build /javaruntime $JAVA_HOME
# ... copy layers and set USER/ENTRYPOINT as before
```

Use `jdeps --print-module-deps` on your jar to find required modules; missing modules show up as `ClassNotFoundException` at runtime, so test thoroughly.

### Build performance

| Technique | Benefit |
| --- | --- |
| Instruction order (stable first) | Maximum layer cache hits |
| BuildKit cache mounts | Persistent Maven/npm caches |
| Remote cache (`--cache-to type=gha` / `type=registry`) | CI builds reuse earlier layers (section 2.9) |
| Small context (`.dockerignore`) | Less data sent per build |
| Parallel independent stages | BuildKit runs them concurrently |
| Combine related `RUN` commands and clean caches in the same layer | Fewer, smaller layers |

```dockerfile
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl \
 && rm -rf /var/lib/apt/lists/*            # same layer, so the cache files never persist
```

### Security-oriented size reduction

Fewer packages mean fewer CVEs. Scan images (section 2.8) and compare: switching from a JDK base to a JRE or distroless base often removes most findings.

### Key takeaways

- A `.dockerignore` keeps the context small and secrets out.
- Choose the smallest base that meets your needs: JRE, distroless or jlink runtimes.
- Order instructions for caching and use cache mounts and remote caches.

---

## 1.7 Containerizing PostgreSQL, MySQL, and Redis

**Learning objectives**

- Run official database and cache images with persistence and initialization.
- Connect Spring Boot services to them.

### PostgreSQL

```bash
docker volume create pgdata
docker run -d --name postgres \
  -e POSTGRES_USER=shopsphere \
  -e POSTGRES_PASSWORD=change-me \
  -e POSTGRES_DB=orders \
  -v pgdata:/var/lib/postgresql/data \
  -v ./db/init:/docker-entrypoint-initdb.d:ro \
  -p 5432:5432 \
  postgres:17
```

```sql
-- db/init/01-databases.sql: runs only on first start (empty data directory)
CREATE DATABASE products;
CREATE DATABASE users;
CREATE USER order_app WITH PASSWORD 'order-pass';
GRANT ALL PRIVILEGES ON DATABASE orders TO order_app;
```

Init scripts run **only when the data directory is empty**; schema evolution belongs in Flyway or Liquibase migrations inside each service.

### MySQL

```bash
docker run -d --name mysql \
  -e MYSQL_ROOT_PASSWORD=root-change-me \
  -e MYSQL_DATABASE=catalog \
  -e MYSQL_USER=catalog_app \
  -e MYSQL_PASSWORD=catalog-pass \
  -v mysqldata:/var/lib/mysql \
  -p 3306:3306 \
  mysql:8.4
```

### Redis

```bash
docker run -d --name redis \
  -v redisdata:/data \
  -p 6379:6379 \
  redis:7.4 redis-server --appendonly yes --requirepass change-me
```

`--appendonly yes` persists writes to disk (AOF); without it, Redis keeps data only in memory plus periodic snapshots.

### Spring Boot connection

```yaml
# application-docker.yaml
spring:
  datasource:
    url: jdbc:postgresql://postgres:5432/orders
    username: ${DB_USER:order_app}
    password: ${DB_PASSWORD}
  data:
    redis:
      host: redis
      port: 6379
      password: ${REDIS_PASSWORD}
```

`postgres` and `redis` are container names resolvable on a shared user-defined network (section 1.8).

### Images to use

| Need | Image | Notes |
| --- | --- | --- |
| PostgreSQL | `postgres:17` (Docker Official Image) | Use the major version you run in production |
| MySQL | `mysql:8.4` (LTS) | |
| Redis | `redis:7.4` or the version you run; or Valkey (`valkey/valkey`) | Check licensing for your use |

Avoid relying on `bitnami/*` images for new work: the free Bitnami catalog was discontinued in 2025.

### Key takeaways

- Official images are configured through environment variables and init scripts.
- Persist data with named volumes; init scripts run only once.
- Match database versions between local containers and production.

---

## 1.8 Docker Networking and Inter-Container Communication

**Learning objectives**

- Understand Docker network drivers.
- Connect containers by name with user-defined networks.

### Network drivers

| Driver | Behavior | Use |
| --- | --- | --- |
| `bridge` (default network) | Private network on the host; no automatic DNS between containers | Legacy default; avoid for multi-container apps |
| **User-defined bridge** | Private network **with DNS by container name** | Local multi-container apps |
| `host` | Container shares the host's network stack | Rare; performance or special cases (Linux only) |
| `none` | No networking | Isolated batch jobs |
| `overlay` | Spans multiple hosts (Swarm) | Multi-host without Kubernetes |

### User-defined network

```bash
docker network create shopsphere
docker run -d --name postgres --network shopsphere -e POSTGRES_PASSWORD=pw postgres:17
docker run -d --name order-service --network shopsphere -p 8081:8080 \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://postgres:5432/postgres shopsphere/order-service:1.4.0
```

```mermaid
flowchart LR
    BROWSER[Browser / Postman] -->|"localhost:8081"| PUB["Published port<br/>8081 → 8080"]
    subgraph host["Docker host"]
        PUB --> OS[order-service:8080]
        subgraph net["network: shopsphere (embedded DNS)"]
            OS -->|"postgres:5432"| PG[postgres]
            OS -->|"redis:6379"| RD[redis]
        end
    end
```

| Concept | Detail |
| --- | --- |
| Container-to-container | Use the **container port** and **name** (`postgres:5432`), never `localhost` |
| Host-to-container | Use the **published** port (`localhost:8081`) |
| Container-to-host | `host.docker.internal` (Docker Desktop; on Linux add `--add-host=host.docker.internal:host-gateway`) |
| `localhost` inside a container | The container itself |
| Publishing to localhost only | `-p 127.0.0.1:5432:5432` keeps databases off the LAN |

### Inspecting

```bash
docker network ls
docker network inspect shopsphere | jq '.[0].Containers'
docker exec order-service getent hosts postgres     # DNS check (if the image has getent)
```

### Key takeaways

- Put related containers on a user-defined network and address them by name.
- Inside a container, `localhost` is the container itself.
- Publish only the ports that must be reachable from outside, preferably bound to 127.0.0.1 for databases.

---

## 1.9 Docker Volumes and Persistent Storage

**Learning objectives**

- Choose between volumes, bind mounts and tmpfs.
- Back up and restore volume data.

### Storage options

```mermaid
flowchart LR
    subgraph container["Container"]
        A["/var/lib/postgresql/data"]
        B["/config"]
        C["/tmp"]
    end
    A -->|named volume| V[("Docker-managed storage<br/>/var/lib/docker/volumes/pgdata")]
    B -->|bind mount| H["Host directory<br/>./config"]
    C -->|tmpfs| M[Memory only]
```

| Type | Managed by | Use |
| --- | --- | --- |
| **Named volume** | Docker | Database data, anything that must persist; portable, best performance on Docker Desktop |
| **Bind mount** | You (host path) | Source code or config during development |
| **tmpfs** | Memory | Sensitive temporary data, scratch space |

```bash
docker run -v pgdata:/var/lib/postgresql/data postgres:17                 # named volume
docker run -v "$(pwd)/config:/config:ro" shopsphere/order-service:1.4.0  # bind mount, read-only
docker run --tmpfs /tmp:size=64m shopsphere/order-service:1.4.0           # tmpfs
```

### Backup and restore a volume

```bash
# Back up: archive the volume through a temporary container
docker run --rm -v pgdata:/data:ro -v "$(pwd)":/backup busybox \
  tar czf /backup/pgdata-$(date +%F).tgz -C /data .

# Restore into a new volume
docker volume create pgdata-restored
docker run --rm -v pgdata-restored:/data -v "$(pwd)":/backup busybox \
  tar xzf /backup/pgdata-2026-12-10.tgz -C /data
```

For databases, prefer **logical backups** (`pg_dump`) taken while running; copying files of a running database risks inconsistency (section 4.11).

### Read-only containers

```bash
docker run --read-only --tmpfs /tmp shopsphere/order-service:1.4.0
```

A read-only root filesystem prevents attackers from modifying binaries; Spring Boot needs only a writable `/tmp` (embedded Tomcat work directory).

### Key takeaways

- Named volumes for persistent data; bind mounts for development; tmpfs for scratch.
- Back up databases with their own tools; volume archives suit stopped or simple data.
- Run application containers with a read-only root filesystem where possible.

---

## 1.10 Environment Variables and Configuration Management

**Learning objectives**

- Configure Spring Boot containers through environment variables, files and secrets.
- Keep secrets out of images.

### Spring Boot relaxed binding

Environment variables map to properties: uppercase, dots and dashes become underscores.

| Property | Environment variable |
| --- | --- |
| `spring.datasource.url` | `SPRING_DATASOURCE_URL` |
| `spring.profiles.active` | `SPRING_PROFILES_ACTIVE` |
| `shopsphere.payments.timeout-ms` | `SHOPSPHERE_PAYMENTS_TIMEOUTMS` |
| `spring.data.redis.host` | `SPRING_DATA_REDIS_HOST` |

### Configuration layers

```mermaid
flowchart TB
    A["application.yaml in the jar<br/>(safe defaults)"] --> B["application-docker.yaml / -prod.yaml<br/>(profile-specific)"]
    B --> C["Environment variables<br/>(per environment)"]
    C --> D["Mounted secret files<br/>(configtree)"]
    D --> E["Effective configuration<br/>(later sources override earlier)"]
```

### Env files

```bash
# order-service.env (not committed)
SPRING_PROFILES_ACTIVE=docker
DB_USER=order_app
SHOPSPHERE_PAYMENTS_TIMEOUTMS=3000
```

```bash
docker run --env-file order-service.env shopsphere/order-service:1.4.0
```

### Secrets as files

Environment variables are visible via `docker inspect` and to any process in the container. Mounting secrets as files is safer, and Spring Boot reads directories of files with `configtree`:

```yaml
spring:
  config:
    import: "optional:configtree:/run/secrets/"
```

```bash
# file /run/secrets/spring.datasource.password contains the password
docker run -v "$(pwd)/secrets:/run/secrets:ro" shopsphere/order-service:1.4.0
```

Compose secrets (section 1.11) and Kubernetes Secrets (section 3.5) mount files the same way.

### Rules

| Rule | Why |
| --- | --- |
| Never `ENV` or `ARG` secrets in Dockerfiles | They are stored in image metadata and history |
| Use BuildKit secrets for build-time credentials | `RUN --mount=type=secret,id=maven_settings ...` doesn't persist them |
| One image for all environments | Configuration, not rebuilds, differ between dev, staging, prod |
| Safe defaults in `application.yaml` | Containers start sensibly without dozens of variables |

```dockerfile
# Private Maven repository credentials at build time, never stored in a layer
RUN --mount=type=secret,id=maven_settings,target=/root/.m2/settings.xml \
    --mount=type=cache,target=/root/.m2/repository \
    ./mvnw -B package -DskipTests
```

```bash
docker build --secret id=maven_settings,src=$HOME/.m2/settings.xml -t shopsphere/order-service:1.4.0 .
```

### Key takeaways

- Spring Boot maps `SPRING_DATASOURCE_URL`-style variables to properties automatically.
- Build one image and configure it per environment.
- Provide secrets as mounted files (`configtree`) or BuildKit secrets, never in image layers.

---

## 1.11 Docker Compose for Multi-Container Applications

**Learning objectives**

- Describe ShopSphere's local environment in a Compose file.
- Use profiles, overrides, secrets and Spring Boot's Compose support.

### ShopSphere `compose.yaml`

```yaml
# compose.yaml (repository root)
name: shopsphere

services:
  postgres:
    image: postgres:17
    environment:
      POSTGRES_USER: shopsphere
      POSTGRES_PASSWORD_FILE: /run/secrets/postgres_password
      POSTGRES_DB: orders
    secrets: [ postgres_password ]
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./infra/postgres/init:/docker-entrypoint-initdb.d:ro
    ports: [ "127.0.0.1:5432:5432" ]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U shopsphere -d orders"]
      interval: 5s
      timeout: 3s
      retries: 20

  redis:
    image: redis:7.4
    command: ["redis-server", "--appendonly", "yes"]
    volumes: [ "redisdata:/data" ]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      retries: 20

  product-service:
    build: ./product-service
    image: shopsphere/product-service:dev
    environment:
      SPRING_PROFILES_ACTIVE: docker
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/products
      SPRING_DATASOURCE_USERNAME: shopsphere
    secrets:
      - source: postgres_password
        target: spring.datasource.password          # configtree file name = property name
    depends_on:
      postgres: { condition: service_healthy }
    healthcheck:
      test: ["CMD-SHELL", "curl -fs http://localhost:8080/actuator/health/readiness || exit 1"]
      interval: 10s
      start_period: 60s
      retries: 5

  order-service:
    build: ./order-service
    image: shopsphere/order-service:dev
    environment:
      SPRING_PROFILES_ACTIVE: docker
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/orders
      SPRING_DATASOURCE_USERNAME: shopsphere
      SPRING_DATA_REDIS_HOST: redis
      SHOPSPHERE_CLIENTS_PRODUCT_BASEURL: http://product-service:8080
    secrets:
      - source: postgres_password
        target: spring.datasource.password
    depends_on:
      postgres: { condition: service_healthy }
      redis: { condition: service_healthy }
      product-service: { condition: service_healthy }
    deploy:
      resources:
        limits: { cpus: "1.0", memory: 768M }

  api-gateway:
    build: ./api-gateway
    image: shopsphere/api-gateway:dev
    ports: [ "8080:8080" ]
    environment:
      SPRING_PROFILES_ACTIVE: docker
    depends_on:
      order-service: { condition: service_healthy }
      product-service: { condition: service_healthy }

  adminer:
    image: adminer
    profiles: [ "tools" ]                    # only with: docker compose --profile tools up
    ports: [ "127.0.0.1:8090:8080" ]

volumes:
  pgdata:
  redisdata:

secrets:
  postgres_password:
    file: ./infra/secrets/postgres_password.txt     # git-ignored
```

Each service's `application-docker.yaml` contains `spring.config.import: optional:configtree:/run/secrets/` so the secret file becomes `spring.datasource.password`. The healthcheck uses `curl`, so the service images install it (section 1.6), or use a different check (section 1.12).

### Everyday commands

```bash
docker compose up -d --build             # build and start everything
docker compose ps                        # status and health
docker compose logs -f order-service
docker compose up -d --no-deps --build order-service    # rebuild one service
docker compose exec postgres psql -U shopsphere orders
docker compose --profile tools up -d     # include optional services
docker compose down                      # stop and remove containers (volumes kept)
docker compose down -v                   # also remove volumes: deletes data
```

### Overrides per environment

```yaml
# compose.override.yaml (applied automatically in development)
services:
  order-service:
    environment:
      LOGGING_LEVEL_COM_SHOPSPHERE: DEBUG
      JAVA_TOOL_OPTIONS: "-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005"
    ports: [ "5005:5005" ]                 # attach the IDE debugger
```

```bash
docker compose -f compose.yaml -f compose.prod.yaml up -d     # explicit files, no override (section 4.2)
```

### Spring Boot's Docker Compose support (development)

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-docker-compose</artifactId>
  <optional>true</optional>
</dependency>
```

When a service runs from the IDE, Spring Boot finds `compose.yaml`, starts the containers it needs, and creates connection details for recognized images (PostgreSQL, MySQL, Redis, and more) without any `spring.datasource.*` settings. It's a development convenience; it's not used in production.

### Key takeaways

- One Compose file describes databases, caches and services with networks, volumes, secrets and health-based startup order.
- Profiles add optional tools; override files adjust per environment.
- Spring Boot's Compose support wires local containers automatically during development.

---

## 1.12 Health Checks and Container Dependencies

**Learning objectives**

- Add health checks that reflect application readiness.
- Order container startup and make services resilient to dependencies starting late.

### Spring Boot health endpoints

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true             # /actuator/health/liveness and /readiness (automatic on Kubernetes)
  endpoints:
    web:
      exposure:
        include: health, info, prometheus
```

| Endpoint | Meaning |
| --- | --- |
| `/actuator/health/liveness` | The app is running and not broken (internal state) |
| `/actuator/health/readiness` | The app can accept traffic (startup finished, critical dependencies OK) |
| `/actuator/health` | Aggregate, including database, Redis, disk |

### Docker health checks

```dockerfile
# Option 1: install curl (adds a few MB)
RUN apt-get update && apt-get install -y --no-install-recommends curl && rm -rf /var/lib/apt/lists/*
HEALTHCHECK --interval=10s --timeout=3s --start-period=60s --retries=5 \
  CMD curl -fs http://localhost:8080/actuator/health/readiness || exit 1
```

```yaml
# Option 2: no extra tools, using bash's /dev/tcp (only checks the port is open)
healthcheck:
  test: ["CMD-SHELL", "bash -c '</dev/tcp/localhost/8080' || exit 1"]
```

Distroless images have no shell; rely on orchestrator probes (Kubernetes uses HTTP probes from the kubelet, section 3.8) or ship a tiny static health-check binary.

### Startup order

```mermaid
sequenceDiagram
    participant C as docker compose up
    participant PG as postgres
    participant PS as product-service
    participant OS as order-service
    C->>PG: start
    loop every 5 s
        C->>PG: pg_isready
    end
    PG-->>C: healthy
    C->>PS: start
    loop every 10 s after start_period
        C->>PS: GET /actuator/health/readiness
    end
    PS-->>C: healthy
    C->>OS: start (postgres, redis, product-service healthy)
```

| `depends_on` condition | Waits for |
| --- | --- |
| `service_started` (default) | Container started (not ready) |
| `service_healthy` | Health check passing |
| `service_completed_successfully` | One-off job finished (e.g. migrations, topic creation) |

### Don't rely on startup order alone

Dependencies can restart at any time. Services must tolerate them being unavailable:

- Connection pools retry (HikariCP keeps trying to obtain connections; set `initialization-fail-timeout` appropriately).
- HTTP clients use timeouts, retries and circuit breakers (see the fault tolerance guide).
- Readiness reflects dependency health so traffic stops while a critical dependency is down.

### Key takeaways

- Expose liveness and readiness through Actuator and use them in health checks.
- `depends_on: condition: service_healthy` orders startup; it doesn't replace resilience.
- Distroless images need orchestrator-level probes.

---

## 1.13 Docker Image Tagging, Versioning, and Registries

**Learning objectives**

- Design an image tagging scheme.
- Understand tags vs digests and immutability.

### Image references

```
docker.io/shopsphere/order-service:1.4.0@sha256:9f3c...e21
└─registry─┘└─namespace─┘└──repo──┘ └tag─┘ └────digest────┘
```

| Part | Meaning |
| --- | --- |
| Registry | `docker.io` (default), `ghcr.io`, `123456789.dkr.ecr.eu-central-1.amazonaws.com` |
| Repository | `shopsphere/order-service` |
| Tag | Human-friendly, **mutable** pointer |
| Digest | Content hash, **immutable** |

### ShopSphere tagging scheme

| Tag | Example | Created by | Mutable? |
| --- | --- | --- | --- |
| Git SHA | `sha-3f9c2ab` | Every main-branch build | No (never re-pushed) |
| Semantic version | `1.4.0`, `1.4`, `1` | Release tag `v1.4.0` | `1.4.0` no; `1.4` and `1` move to the latest patch/minor |
| Branch / PR | `pr-218` | Pull request builds (optional, to a dev registry) | Yes |
| `latest` | `latest` | Main branch | Yes; **never deploy it** |

```bash
docker tag shopsphere/order-service:sha-3f9c2ab shopsphere/order-service:1.4.0
docker push shopsphere/order-service:1.4.0
docker buildx imagetools inspect shopsphere/order-service:1.4.0     # shows the digest and platforms
```

### Why not `latest`

| Problem | Effect |
| --- | --- |
| Unknown content | You can't tell which code runs |
| Non-reproducible rollbacks | "Previous latest" no longer exists |
| Caching | Nodes may run different "latest" images |
| Kubernetes `imagePullPolicy` | `latest` defaults to `Always`; specific tags default to `IfNotPresent` |

Production deployments reference an **immutable tag or digest**; GitOps setups often pin digests.

### Immutability and retention

- Enable **tag immutability** where the registry supports it (ECR, Harbor, GHCR via policies) for version and SHA tags.
- Set retention policies (keep the last N SHA tags, all release tags).
- Sign images (cosign) and attach SBOMs and provenance attestations (BuildKit can generate them) to prove what was built and from where.

### Key takeaways

- Tags are mutable pointers; digests are immutable content addresses.
- Tag images with the Git SHA and semantic versions; never deploy `latest`.
- Enforce immutability, retention and signing in the registry.

---

## 1.14 Docker Hub and Private Container Registries

**Learning objectives**

- Push to Docker Hub with access tokens.
- Choose and use private registries.
- Handle pull rate limits.

### Docker Hub

```bash
# Create a Personal Access Token (or Organization Access Token) in Docker Hub settings; never use your password in CI
echo "$DOCKERHUB_TOKEN" | docker login -u shopsphere --password-stdin
docker push shopsphere/order-service:1.4.0
```

| Docker Hub feature | Note |
| --- | --- |
| Public and private repositories | Free accounts have limited private repositories |
| Access tokens with scopes | Read-only tokens for clusters, read-write for CI |
| Docker Official Images, Verified Publishers | Trusted base images (`postgres`, `redis`, `eclipse-temurin`) |
| Pull rate limits | Unauthenticated and free accounts are limited per 6-hour window; paid plans are unlimited with fair use |

Rate limits hit CI and Kubernetes nodes that pull anonymously from shared IP addresses. Authenticate all pulls, and consider a pull-through cache.

### Private registries

| Registry | Highlights |
| --- | --- |
| **GitHub Container Registry (GHCR)** | Tied to GitHub repos and permissions; `GITHUB_TOKEN` can push from Actions |
| AWS ECR, Google Artifact Registry, Azure ACR | Native IAM integration, scanning, regional replication |
| Harbor | Self-hosted, CNCF graduated: replication, scanning, signing, proxy cache |
| JFrog Artifactory, Sonatype Nexus | Universal artifact repositories (Maven + Docker) with proxying |

```bash
echo "$GHCR_TOKEN" | docker login ghcr.io -u shopsphere-bot --password-stdin
docker tag shopsphere/order-service:1.4.0 ghcr.io/shopsphere/order-service:1.4.0
docker push ghcr.io/shopsphere/order-service:1.4.0
```

### Pulling from private registries

| Consumer | How it authenticates |
| --- | --- |
| Developer laptop | `docker login` |
| GitHub Actions | `docker/login-action` with secrets or `GITHUB_TOKEN` (section 2.10) |
| Kubernetes | `imagePullSecrets` or node/workload identity for cloud registries (section 3.5) |
| Docker Compose on a server | `docker login` on that host |

### Pull-through cache

```mermaid
flowchart LR
    N1[CI runners] --> CACHE["Registry mirror / proxy cache<br/>(Harbor, Artifactory, ECR pull-through)"]
    N2[Kubernetes nodes] --> CACHE
    CACHE -->|"authenticated, once per image"| HUB[(Docker Hub)]
```

A proxy cache avoids rate limits, speeds up pulls and keeps working if Docker Hub is briefly unavailable.

### Key takeaways

- Use access tokens, not passwords, and give clusters read-only credentials.
- GHCR integrates tightly with GitHub Actions; cloud registries with cloud IAM.
- Authenticate pulls and use a proxy cache to avoid Docker Hub rate limits.

---

## Part 1 exercises

1. Containerize `order-service` with the multi-stage Dockerfile; compare image size and rebuild time with the simple version after a one-line code change.
2. Run `dive` on the image and identify the largest layers.
3. Start the full ShopSphere Compose stack; stop PostgreSQL and observe how readiness and health checks react.
4. Push a SHA-tagged image to GHCR and pull it by digest.

---

# Part 2: CI/CD and Build Automation

## 2.1 Introduction to CI/CD Concepts

**Learning objectives**

- Define continuous integration, delivery and deployment.
- Describe the stages of a pipeline and its quality gates.

### The pipeline

```mermaid
flowchart LR
    C[Commit / PR] --> B[Build]
    B --> UT[Unit tests]
    UT --> IT[Integration tests]
    IT --> Q["Quality gates<br/>static analysis, coverage"]
    Q --> S["Security scans<br/>dependencies, code, image"]
    S --> P["Package<br/>Docker image"]
    P --> R[(Registry)]
    R --> DEV[Deploy dev]
    DEV --> STG["Deploy staging<br/>+ smoke/e2e tests"]
    STG --> APPROVE{Approval?}
    APPROVE --> PROD[Deploy production]
    PROD --> MON[Monitor + rollback if needed]
```

| Term | Meaning |
| --- | --- |
| **Continuous Integration (CI)** | Every change is merged frequently and verified automatically (build + tests) |
| **Continuous Delivery** | Every verified change produces a deployable artifact; production release is a button press |
| **Continuous Deployment** | Every verified change goes to production automatically |
| Pipeline | The automated sequence of stages |
| Quality gate | A stage that blocks the pipeline when criteria aren't met |
| Artifact | The versioned output (jar, image) promoted between environments |

### Principles

| Principle | Practice in ShopSphere |
| --- | --- |
| Build once, deploy many | One image per commit, promoted dev → staging → prod by digest |
| Fast feedback | PR checks under 10 minutes; slow suites run in parallel |
| Everything as code | Workflows, Dockerfiles, Helm charts and infrastructure in Git |
| Fail fast | Cheap checks (compile, unit tests) before expensive ones |
| Reproducible | Pinned tool and action versions; Maven wrapper |
| Secure supply chain | Scans, SBOMs, signed images, least-privilege tokens |

### Key takeaways

- CI verifies every change; continuous delivery makes every change releasable; continuous deployment releases it.
- Pipelines are ordered quality gates that promote one immutable artifact.
- Keep pipelines fast, reproducible and defined as code.

---

## 2.2 Git and GitHub Repository Management

**Learning objectives**

- Choose a repository layout and branching model for microservices.
- Protect the main branch with rules and reviews.

### Monorepo or polyrepo

| | Monorepo (ShopSphere) | Polyrepo (repo per service) |
| --- | --- | --- |
| Cross-service changes | One PR | Coordinated PRs |
| Shared libraries and tooling | Easy | Published artifacts, version management |
| CI | Path filters needed so only changed services build | Simple per repo |
| Ownership | CODEOWNERS per directory | Repo permissions |
| Scale limits | Large repos need tooling | Many repos to maintain |

```
shopsphere/
├── .github/
│   ├── workflows/            # CI/CD
│   ├── CODEOWNERS
│   └── dependabot.yml
├── api-gateway/
├── order-service/
├── product-service/
├── user-service/
├── libs/shopsphere-security-starter/
├── deploy/
│   ├── charts/shopsphere-service/       # shared Helm chart
│   └── environments/{dev,staging,prod}/ # values per environment
├── compose.yaml
└── pom.xml                   # parent POM (modules)
```

### Branching: trunk-based development

```mermaid
gitGraph
    commit id: "main"
    branch feature/order-cancel
    checkout feature/order-cancel
    commit id: "add endpoint"
    commit id: "tests"
    checkout main
    merge feature/order-cancel id: "PR #218 squash"
    commit id: "fix"
    commit id: "v1.4.0" tag: "v1.4.0"
```

- Short-lived feature branches (hours to a few days), merged via pull requests.
- `main` is always releasable; releases are Git tags (`v1.4.0`).
- Incomplete features hide behind feature flags rather than long-lived branches.

### Protecting `main` (rulesets / branch protection)

| Rule | Setting |
| --- | --- |
| Require pull requests | At least 1 approval; 2 for `deploy/` and `.github/` |
| Require status checks | `build-test`, `codeql`, `dependency-review` must pass |
| Require up-to-date branches or a merge queue | Prevents merging untested combinations |
| Require CODEOWNERS review | Owners approve changes in their directories |
| Block force pushes and deletions | History integrity |
| Require signed commits (optional) | Commit authenticity |
| Restrict who can push tags `v*` | Only release managers or the release workflow |

```
# .github/CODEOWNERS
/order-service/        @shopsphere/orders-team
/product-service/      @shopsphere/catalog-team
/deploy/               @shopsphere/platform-team
/.github/              @shopsphere/platform-team
```

### Commit conventions

Conventional Commits (`feat(order): allow cancellation`, `fix(product): ...`) enable automatic changelogs and semantic version bumps with tools such as release-please.

### Key takeaways

- A monorepo with path-filtered CI suits a small set of closely related services.
- Trunk-based development with short-lived branches and protected `main` keeps it releasable.
- Rulesets, required checks and CODEOWNERS enforce quality and ownership.

---

## 2.3 GitHub Actions Fundamentals

**Learning objectives**

- Name the building blocks of GitHub Actions.
- Understand runners, contexts and permissions.

### Building blocks

```mermaid
flowchart TB
    EV["Event<br/>push, pull_request, tag, schedule, workflow_dispatch"] --> WF["Workflow<br/>.github/workflows/ci.yml"]
    WF --> J1["Job: build-test<br/>runs-on: ubuntu-latest"]
    WF --> J2["Job: docker<br/>needs: build-test"]
    J1 --> S1["Step: uses actions/checkout"]
    J1 --> S2["Step: uses actions/setup-java"]
    J1 --> S3["Step: run ./mvnw verify"]
    J2 --> S4["Step: uses docker/build-push-action"]
```

| Concept | Meaning |
| --- | --- |
| Workflow | YAML file in `.github/workflows/` |
| Event | What triggers it |
| Job | Set of steps on one runner; jobs run in parallel unless linked with `needs` |
| Step | A shell command (`run`) or an action (`uses`) |
| Action | Reusable unit from the Marketplace or your repo |
| Runner | Machine executing a job: GitHub-hosted (`ubuntu-latest`) or self-hosted |
| Context | Data available in expressions: `github`, `env`, `secrets`, `vars`, `matrix`, `needs`, `steps` |
| Artifact | Files passed between jobs or kept after a run |
| Environment | Named deployment target with protection rules and its own secrets |

### Permissions of `GITHUB_TOKEN`

Each run gets an automatic token. Restrict it to what the workflow needs:

```yaml
permissions:
  contents: read          # default for everything else: none
  packages: write         # only in jobs that push to GHCR
  id-token: write         # only in jobs that use OIDC to cloud providers
```

### Supply-chain hygiene for actions

Third-party actions run with access to your secrets. Prefer official and verified actions, **pin third-party actions to a full commit SHA** (tags can be moved, as compromised actions have shown), and let Dependabot update them.

```yaml
- uses: actions/checkout@v6                               # first-party, major tag acceptable
- uses: some-org/some-action@8f4b7f84864484a7bf31766abe9204da3cbe65b3   # third-party pinned (v2.3.1)
```

### Key takeaways

- Events trigger workflows; workflows contain jobs; jobs contain steps that run commands or actions.
- Set minimal `permissions` for `GITHUB_TOKEN`.
- Pin third-party actions to commit SHAs and keep them updated.

---

## 2.4 Creating Workflows using YAML

**Learning objectives**

- Write workflows with triggers, matrices, conditions, concurrency and reusable workflows.
- Build only the services that changed in a monorepo.

### Anatomy

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [ main ]
  push:
    branches: [ main ]
    tags: [ "v*" ]
  workflow_dispatch:                       # manual "Run workflow" button

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}   # stop outdated PR runs

permissions:
  contents: read

env:
  JAVA_VERSION: "21"

jobs:
  changes:
    runs-on: ubuntu-latest
    outputs:
      services: ${{ steps.filter.outputs.changes }}
    steps:
      - uses: actions/checkout@v6
      - id: filter
        uses: dorny/paths-filter@v3          # pin to a SHA in real use
        with:
          filters: |
            order-service: [ 'order-service/**', 'libs/**', 'pom.xml' ]
            product-service: [ 'product-service/**', 'libs/**', 'pom.xml' ]
            user-service: [ 'user-service/**', 'libs/**', 'pom.xml' ]
            api-gateway: [ 'api-gateway/**', 'libs/**', 'pom.xml' ]

  service:
    needs: changes
    if: needs.changes.outputs.services != '[]'
    strategy:
      fail-fast: false
      matrix:
        service: ${{ fromJSON(needs.changes.outputs.services) }}
    uses: ./.github/workflows/service-pipeline.yml       # reusable workflow
    with:
      service: ${{ matrix.service }}
      push-image: ${{ github.event_name != 'pull_request' }}
    secrets: inherit
    permissions:
      contents: read
      packages: write
      security-events: write
```

### Key YAML features

| Feature | Example |
| --- | --- |
| Triggers with filters | `on.push.paths`, `branches`, `tags` |
| Job dependencies | `needs: [build-test]` |
| Conditions | `if: github.ref == 'refs/heads/main'` |
| Matrix | `strategy.matrix.service: [...]` |
| Outputs between jobs | `outputs:` + `needs.<job>.outputs.<name>` |
| Concurrency | Cancel superseded runs; serialize deployments |
| Reusable workflows | `on: workflow_call` with `inputs` and `secrets` |
| Composite actions | Bundle repeated steps in `.github/actions/<name>/action.yml` |
| Timeouts | `timeout-minutes: 20` per job |

### Reusable workflow skeleton

```yaml
# .github/workflows/service-pipeline.yml
name: Service pipeline
on:
  workflow_call:
    inputs:
      service: { required: true, type: string }
      push-image: { required: false, type: boolean, default: false }

jobs:
  build-test:
    runs-on: ubuntu-latest
    timeout-minutes: 25
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: "21"
          cache: maven
      - run: ./mvnw -B -ntp -pl ${{ inputs.service }} -am verify
  # quality, scan and docker jobs follow in sections 2.7 to 2.10
```

### Key takeaways

- Triggers, jobs, `needs`, conditions and matrices express the pipeline.
- Concurrency groups cancel stale PR runs and serialize deployments.
- Reusable workflows and path filters keep a monorepo's CI DRY and fast.

---

## 2.5 Automating Maven Builds

**Learning objectives**

- Build Maven projects reproducibly and quickly in Actions.
- Publish build artifacts and reports.

### Build job

```yaml
  build-test:
    runs-on: ubuntu-latest
    timeout-minutes: 25
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0                        # full history for versioning and Sonar blame

      - uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: "21"
          cache: maven                          # caches ~/.m2/repository keyed by pom.xml hashes

      - name: Build and test
        run: ./mvnw -B -ntp -pl ${{ inputs.service }} -am verify -Drevision=${{ github.sha }}

      - name: Upload jar
        uses: actions/upload-artifact@v4
        with:
          name: ${{ inputs.service }}-jar
          path: ${{ inputs.service }}/target/*.jar
          retention-days: 7
```

| Flag | Meaning |
| --- | --- |
| `-B` | Batch mode: no interactive prompts, cleaner logs |
| `-ntp` | No transfer progress output |
| `-pl <module> -am` | Build this module and the modules it depends on |
| `verify` | Compile, unit tests (Surefire), package, integration tests (Failsafe), checks |
| `-Drevision=...` | CI-friendly versions with `${revision}` in the POM |

### Maven wrapper and enforcer

Commit the Maven wrapper (`mvnw`, `.mvn/wrapper/`) so every build uses the same Maven version, and pin the Java version with the enforcer plugin:

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-enforcer-plugin</artifactId>
  <executions>
    <execution>
      <id>enforce</id>
      <goals><goal>enforce</goal></goals>
      <configuration>
        <rules>
          <requireJavaVersion><version>[21,)</version></requireJavaVersion>
          <requireMavenVersion><version>[3.9,)</version></requireMavenVersion>
          <dependencyConvergence/>
        </rules>
      </configuration>
    </execution>
  </executions>
</plugin>
```

### Key takeaways

- `setup-java` with `cache: maven` plus `./mvnw -B -ntp verify` is the core build.
- Build only changed modules with `-pl ... -am` in a monorepo.
- Pin Maven and Java versions with the wrapper and enforcer.

---

## 2.6 Running Unit and Integration Tests

**Learning objectives**

- Separate unit and integration tests in Maven.
- Run Testcontainers-based integration tests in GitHub Actions and report results.

### Surefire and Failsafe

| | Surefire | Failsafe |
| --- | --- | --- |
| Phase | `test` | `integration-test` + `verify` |
| Naming | `*Test.java` | `*IT.java` |
| Speed | Seconds, no external dependencies | Slower: Spring context, Testcontainers |

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-failsafe-plugin</artifactId>
  <executions>
    <execution>
      <goals><goal>integration-test</goal><goal>verify</goal></goals>
    </execution>
  </executions>
</plugin>
```

### Testcontainers on GitHub-hosted runners

Ubuntu runners include Docker, so Testcontainers works without extra setup:

```java
@SpringBootTest
@Testcontainers
class OrderRepositoryIT {

    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17");

    @Autowired OrderRepository orders;

    @Test
    void savesAndLoadsOrder() {
        Order saved = orders.save(Order.pending(42L));
        assertThat(orders.findById(saved.getId())).isPresent();
    }
}
```

Authenticate Docker Hub pulls in CI (`docker/login-action` before tests) to avoid anonymous rate limits when many jobs pull images.

### Reporting and coverage

```yaml
      - name: Login to Docker Hub (authenticated pulls for Testcontainers)
        uses: docker/login-action@v3
        with:
          username: ${{ vars.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and test
        run: ./mvnw -B -ntp -pl ${{ inputs.service }} -am verify

      - name: Publish test reports
        if: always()                              # also on failure
        uses: actions/upload-artifact@v4
        with:
          name: ${{ inputs.service }}-test-reports
          path: |
            ${{ inputs.service }}/target/surefire-reports/
            ${{ inputs.service }}/target/failsafe-reports/
            ${{ inputs.service }}/target/site/jacoco/
```

Add JaCoCo for coverage (`prepare-agent`, `report`, and a `check` goal with a minimum ratio) and publish a test summary to the job page with a test-report action if you want results inline on PRs.

### Key takeaways

- Unit tests run in Surefire, integration tests (`*IT`) in Failsafe during `verify`.
- Testcontainers works on GitHub-hosted runners; authenticate pulls.
- Always upload test reports, even when tests fail.

---

## 2.7 Code Quality and Static Analysis

**Learning objectives**

- Enforce formatting, static analysis and coverage thresholds in the build.
- Add SonarQube quality gates.

### Tools

| Tool | Checks | Runs in |
| --- | --- | --- |
| Spotless (google-java-format or Palantir) | Formatting | `mvn spotless:check` |
| Checkstyle | Style and conventions | Maven plugin |
| SpotBugs + FindSecBugs | Bug patterns, security bugs | Maven plugin |
| PMD | Code smells, complexity | Maven plugin |
| JaCoCo | Coverage thresholds | Maven plugin |
| SonarQube Server / SonarQube Cloud | All of the above, trends, quality gates on PRs | Scanner in CI |
| Error Prone | Compile-time bug detection | Compiler plugin |

### Failing the build on findings

```xml
<plugin>
  <groupId>com.github.spotbugs</groupId>
  <artifactId>spotbugs-maven-plugin</artifactId>
  <configuration>
    <effort>Max</effort>
    <threshold>Medium</threshold>
    <failOnError>true</failOnError>
    <plugins>
      <plugin>
        <groupId>com.h3xstream.findsecbugs</groupId>
        <artifactId>findsecbugs-plugin</artifactId>
        <version>${findsecbugs.version}</version>
      </plugin>
    </plugins>
  </configuration>
  <executions><execution><goals><goal>check</goal></goals></execution></executions>
</plugin>

<plugin>
  <groupId>org.jacoco</groupId>
  <artifactId>jacoco-maven-plugin</artifactId>
  <executions>
    <execution><id>prepare</id><goals><goal>prepare-agent</goal></goals></execution>
    <execution><id>report</id><phase>verify</phase><goals><goal>report</goal></goals></execution>
    <execution>
      <id>check</id><phase>verify</phase><goals><goal>check</goal></goals>
      <configuration>
        <rules>
          <rule>
            <element>BUNDLE</element>
            <limits><limit><counter>LINE</counter><value>COVEREDRATIO</value><minimum>0.70</minimum></limit></limits>
          </rule>
        </rules>
      </configuration>
    </execution>
  </executions>
</plugin>
```

### SonarQube in Actions

```yaml
  quality:
    needs: build-test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with: { fetch-depth: 0 }
      - uses: actions/setup-java@v5
        with: { distribution: temurin, java-version: "21", cache: maven }
      - name: Sonar analysis
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        run: >
          ./mvnw -B -ntp -pl ${{ inputs.service }} -am verify
          org.sonarsource.scanner.maven:sonar-maven-plugin:sonar
          -Dsonar.projectKey=shopsphere_${{ inputs.service }}
          -Dsonar.qualitygate.wait=true
```

`sonar.qualitygate.wait=true` makes the step fail if the quality gate (for example "no new bugs, ≥ 80% coverage on new code") fails. Focusing gates on **new code** avoids blocking teams on legacy debt.

### Key takeaways

- Run formatters, static analysis and coverage checks as build failures, not reports nobody reads.
- SonarQube gates PRs on new-code quality.
- Start strict on new code; reduce legacy debt incrementally.

---

## 2.8 Dependency and Security Vulnerability Scanning

**Learning objectives**

- Automate dependency updates and vulnerability scanning for code, dependencies and images.

### Layers of scanning

| What | Tool | When |
| --- | --- | --- |
| Outdated dependencies and actions | Dependabot version updates | Weekly PRs |
| Vulnerable dependencies | Dependabot security alerts, OWASP Dependency-Check, Snyk | Continuously and on PRs |
| New vulnerable dependencies in a PR | `actions/dependency-review-action` | Every PR |
| Your code | CodeQL (GitHub code scanning), SpotBugs/FindSecBugs | Every PR |
| Container images | Trivy, Grype, Docker Scout | After image build |
| Secrets in code | GitHub secret scanning + push protection, gitleaks | Every push |

### Dependabot

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: maven
    directory: "/"
    schedule: { interval: weekly }
    groups:
      spring:
        patterns: [ "org.springframework*" ]
  - package-ecosystem: github-actions
    directory: "/"
    schedule: { interval: weekly }
  - package-ecosystem: docker
    directories: [ "/order-service", "/product-service", "/user-service", "/api-gateway" ]
    schedule: { interval: weekly }
```

### CodeQL and dependency review

```yaml
# .github/workflows/security.yml
name: Security
on:
  pull_request:
  push: { branches: [ main ] }
  schedule: [ { cron: "23 3 * * 1" } ]      # weekly full scan

permissions:
  contents: read
  security-events: write

jobs:
  codeql:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-java@v5
        with: { distribution: temurin, java-version: "21", cache: maven }
      - uses: github/codeql-action/init@v4
        with: { languages: java-kotlin, build-mode: manual }
      - run: ./mvnw -B -ntp -DskipTests package
      - uses: github/codeql-action/analyze@v4

  dependency-review:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/dependency-review-action@v4
        with:
          fail-on-severity: high
```

### Image scanning with Trivy

```yaml
      - name: Scan image
        uses: aquasecurity/trivy-action@<pinned-sha>     # pin to a verified commit SHA
        with:
          image-ref: ${{ env.IMAGE }}:sha-${{ github.sha }}
          severity: CRITICAL,HIGH
          ignore-unfixed: true
          exit-code: "1"
          format: sarif
          output: trivy.sarif
      - uses: github/codeql-action/upload-sarif@v4
        if: always()
        with: { sarif_file: trivy.sarif }
```

Uploading SARIF puts findings in the repository's Security tab. `ignore-unfixed` avoids blocking on vulnerabilities with no available fix (track them separately).

### Key takeaways

- Combine automated updates, PR dependency review, code scanning, image scanning and secret scanning.
- Fail builds on high/critical findings with fixes available.
- Feed results into GitHub's Security tab via SARIF.

---

## 2.9 Building Docker Images Automatically

**Learning objectives**

- Build images in Actions with Buildx, metadata-driven tags and layer caching.

### Docker job

```yaml
  docker:
    needs: [ build-test ]
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    env:
      IMAGE: docker.io/shopsphere/${{ inputs.service }}
    steps:
      - uses: actions/checkout@v6

      - uses: actions/download-artifact@v4          # the tested jar from build-test
        with:
          name: ${{ inputs.service }}-jar
          path: ${{ inputs.service }}/target

      - uses: docker/setup-buildx-action@v3

      - id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.IMAGE }}
          tags: |
            type=sha,prefix=sha-,format=short
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=ref,event=pr
            type=raw,value=latest,enable={{is_default_branch}}

      - uses: docker/build-push-action@v6
        with:
          context: ${{ inputs.service }}
          file: ${{ inputs.service }}/Dockerfile.ci            # copies target/*.jar (no Maven stage)
          platforms: linux/amd64,linux/arm64
          push: false
          load: false
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha,scope=${{ inputs.service }}
          cache-to: type=gha,mode=max,scope=${{ inputs.service }}
          provenance: mode=max
          sbom: true
```

| Piece | Purpose |
| --- | --- |
| `setup-buildx-action` | BuildKit builder with multi-platform and cache export support |
| `metadata-action` | Computes tags and OCI labels from Git refs (SHA, semver tags, PR numbers) |
| `cache-from/to: type=gha` | Reuses layers across workflow runs via the Actions cache |
| `platforms` | Multi-architecture images (Intel and ARM nodes) |
| `provenance`, `sbom` | Supply-chain attestations attached to the image |

`Dockerfile.ci` is the runtime part of the multi-stage Dockerfile (extract + runtime stages) starting from the downloaded jar, so CI ships the exact tested artifact.

### Key takeaways

- Buildx + metadata-action + build-push-action is the standard image pipeline.
- Use the GHA cache backend to keep image builds fast.
- Build from the tested jar and attach SBOM and provenance attestations.

---

## 2.10 Pushing Images to Docker Hub

**Learning objectives**

- Authenticate to Docker Hub (and GHCR) from Actions and push only from trusted events.

### Push step

```yaml
      - name: Login to Docker Hub
        if: inputs.push-image
        uses: docker/login-action@v3
        with:
          username: ${{ vars.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}         # Docker Hub access token with read/write scope

      - name: Build and push
        id: build
        uses: docker/build-push-action@v6
        with:
          context: ${{ inputs.service }}
          file: ${{ inputs.service }}/Dockerfile.ci
          platforms: linux/amd64,linux/arm64
          push: ${{ inputs.push-image }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha,scope=${{ inputs.service }}
          cache-to: type=gha,mode=max,scope=${{ inputs.service }}

      - name: Record digest
        run: echo "digest=${{ steps.build.outputs.digest }}" >> "$GITHUB_OUTPUT"
```

The `build` step's `digest` output lets later jobs deploy by digest.

### GHCR alternative

```yaml
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}         # needs permissions: packages: write
```

### Push policy

| Event | Push? |
| --- | --- |
| Pull request from a fork | **Never**: forks don't get secrets, and untrusted code must not publish images |
| Pull request from the same repo | Optional, to a development repository |
| Push to `main` | Yes: `sha-*` (and `latest`) |
| Tag `v*` | Yes: semver tags |

Sign pushed images with cosign keyless signing (OIDC identity of the workflow) so clusters can verify that images came from your pipeline.

### Key takeaways

- Log in with access tokens stored as secrets; use `GITHUB_TOKEN` for GHCR.
- Push only from trusted events (main, release tags), never from fork PRs.
- Capture the pushed digest for deployment.

---

## 2.11 Managing Secrets and Environment Variables

**Learning objectives**

- Use secrets, variables and environments correctly.
- Replace long-lived cloud credentials with OIDC.

### Where values live

| Kind | Scope | Example |
| --- | --- | --- |
| Repository secret | All workflows in the repo | `DOCKERHUB_TOKEN`, `SONAR_TOKEN` |
| Environment secret | Jobs targeting that environment | `KUBECONFIG` for `production` |
| Organization secret | Selected repositories | Shared registry credentials |
| Variables (`vars`) | Non-secret configuration | `DOCKERHUB_USERNAME`, `CLUSTER_NAME` |
| `env:` in workflow | Job or step | `JAVA_VERSION: "21"` |

```yaml
jobs:
  deploy-prod:
    environment:
      name: production
      url: https://shop.example
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying to ${{ vars.CLUSTER_NAME }}"     # environment variable
        env:
          KUBE_TOKEN: ${{ secrets.KUBE_TOKEN }}               # environment secret
```

### Environments with protection rules

| Rule | Use |
| --- | --- |
| Required reviewers | Production deployments need approval |
| Wait timer | Delay before deploying (e.g. 10 min after staging) |
| Deployment branches/tags | Only `main` or `v*` tags may deploy to production |
| Environment secrets | Production credentials available only to approved production jobs |

### OIDC: no stored cloud keys

```mermaid
sequenceDiagram
    participant WF as Workflow job
    participant GH as GitHub OIDC provider
    participant AWS as AWS STS
    participant EKS as EKS cluster
    WF->>GH: request ID token (aud: sts.amazonaws.com)
    GH-->>WF: JWT (repo, ref, environment claims)
    WF->>AWS: AssumeRoleWithWebIdentity(JWT)
    AWS->>AWS: trust policy: repo = shopsphere/shopsphere, environment = production
    AWS-->>WF: temporary credentials (1 h)
    WF->>EKS: kubectl/helm with short-lived credentials
```

```yaml
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/shopsphere-deploy-prod
          aws-region: eu-central-1
      - run: aws eks update-kubeconfig --name shopsphere-prod
```

Azure and Google Cloud support the same federation. Nothing long-lived is stored in GitHub.

### Rules

- Secrets are masked in logs, but don't `echo` them or write them to files that get uploaded.
- Fork PRs receive no secrets; never use `pull_request_target` to run untrusted PR code with secrets.
- Rotate stored tokens regularly; prefer OIDC where available.

### Key takeaways

- Secrets for credentials, variables for configuration, environments for per-target secrets and approvals.
- OIDC federation replaces long-lived cloud credentials.
- Protect production with required reviewers and branch restrictions.

---

## 2.12 Automating Deployment Pipelines

**Learning objectives**

- Chain build, publish and deploy across environments.
- Compare push-based deployment with GitOps.

### Pipeline across environments

```mermaid
flowchart LR
    MAIN[push to main] --> CI[build · test · scan · push sha-abc]
    CI --> DEV[deploy dev<br/>automatic]
    DEV --> SMOKE1[smoke tests]
    SMOKE1 --> STG[deploy staging<br/>automatic]
    STG --> E2E[e2e + performance tests]
    TAG[tag v1.4.0] --> PROD_GATE{"production environment<br/>approval"}
    E2E --> PROD_GATE
    PROD_GATE --> PROD[deploy production<br/>same digest]
    PROD --> VERIFY[post-deploy checks]
```

### Deploy job (push-based with Helm)

```yaml
  deploy-dev:
    needs: docker
    if: github.ref == 'refs/heads/main'
    environment: dev
    runs-on: ubuntu-latest
    concurrency: deploy-dev                    # one deployment at a time per environment
    steps:
      - uses: actions/checkout@v6
      - uses: azure/setup-helm@v4
      - name: Configure kubeconfig
        run: |
          mkdir -p ~/.kube
          echo "${{ secrets.KUBECONFIG_DEV }}" > ~/.kube/config
          chmod 600 ~/.kube/config
      - name: Deploy
        run: |
          helm upgrade --install order-service deploy/charts/shopsphere-service \
            --namespace shopsphere-dev \
            -f deploy/environments/dev/order-service.yaml \
            --set image.tag=sha-${GITHUB_SHA::7} \
            --wait --timeout 10m
      - name: Smoke test
        run: curl -fsS https://dev.shop.example/api/products?size=1 > /dev/null
```

### Push-based vs GitOps

| | Push-based (CI runs helm/kubectl) | GitOps (Argo CD / Flux pull from Git) |
| --- | --- | --- |
| Cluster credentials | In CI (or via OIDC) | Stay inside the cluster |
| Source of truth | Pipeline runs | Git repository of desired state |
| Drift correction | None | Automatic reconciliation |
| Rollback | Re-run or `helm rollback` | `git revert` |
| Audit | CI logs | Git history |
| Complexity | Lower | Extra controller to run |

With GitOps, the CI pipeline's "deploy" step becomes a commit that updates the image tag in the environment's values file; Argo CD applies it.

```yaml
      - name: Bump image tag in GitOps repo
        run: |
          yq -i '.image.tag = "sha-'"${GITHUB_SHA::7}"'"' deploy/environments/staging/order-service.yaml
          git commit -am "deploy(order-service): staging sha-${GITHUB_SHA::7}" && git push
```

### Key takeaways

- Deploy automatically to lower environments; gate production with approvals.
- Serialize deployments per environment with concurrency groups.
- GitOps keeps cluster credentials out of CI and corrects drift automatically.

---

## 2.13 Continuous Integration vs. Continuous Deployment

**Learning objectives**

- Distinguish CI, continuous delivery and continuous deployment, and the prerequisites for each.

### Comparison

| | Continuous Integration | Continuous Delivery | Continuous Deployment |
| --- | --- | --- | --- |
| Goal | Detect integration problems early | Always have a releasable build | Release every good change automatically |
| Automation ends at | Verified build | Deployable artifact + automated deploys to pre-prod | Production |
| Production release | Manual process | One click / approval | Automatic |
| Requires | Automated build and tests, frequent merges | + reliable pipeline, environment parity, automated deployment | + comprehensive tests, monitoring, automated rollback, feature flags |
| ShopSphere today | Yes | Yes (approval gate for prod) | For low-risk services (product catalog) |

```mermaid
flowchart LR
    subgraph ci["Continuous Integration"]
        A[commit] --> B[build + test]
    end
    subgraph cdel["Continuous Delivery"]
        B --> C[artifact] --> D[staging]
        D --> E{manual approval}
    end
    subgraph cdep["Continuous Deployment"]
        D --> F[production automatically]
    end
    E --> G[production]
```

### Prerequisites for continuous deployment

| Prerequisite | Why |
| --- | --- |
| High-confidence automated tests | No human checks before production |
| Progressive delivery (canary) with automatic analysis | Limits blast radius |
| Fast, automatic rollback | Recovery in minutes |
| Feature flags | Decouple deploy from release |
| Backward-compatible database migrations | Old and new versions run side by side |
| Strong observability | Detect regressions quickly |

### Key takeaways

- CI verifies; continuous delivery keeps every build releasable; continuous deployment releases automatically.
- Continuous deployment needs mature testing, canaries, rollback and observability.
- Choose per service by risk.

---

## 2.14 Rollback Strategies and Deployment Notifications

**Learning objectives**

- Plan rollbacks for application and database changes.
- Notify teams about deployments and failures.

### Rollback options

| Strategy | How | Speed |
| --- | --- | --- |
| Redeploy previous image | `helm upgrade --set image.tag=<previous>` | Minutes |
| Helm rollback | `helm rollback order-service 41` | Minutes |
| Kubernetes rollout undo | `kubectl rollout undo deployment/order-service` | Seconds to minutes |
| GitOps revert | `git revert <deploy commit>`; Argo CD syncs | Minutes |
| Blue-green switch back | Point traffic to the old color | Seconds (section 4.7) |
| Feature flag off | Disable the new feature without deploying | Seconds |
| Roll forward | Fix and deploy quickly | Depends |

### Automatic rollback in the pipeline

```yaml
      - name: Deploy
        id: deploy
        run: |
          helm upgrade --install order-service deploy/charts/shopsphere-service \
            -n shopsphere-prod -f deploy/environments/prod/order-service.yaml \
            --set image.tag=${{ needs.docker.outputs.tag }} \
            --wait --timeout 10m --rollback-on-failure     # Helm 4 (Helm 3: --atomic)
      - name: Post-deploy verification
        run: ./scripts/smoke-test.sh https://shop.example
      - name: Roll back on failed verification
        if: failure() && steps.deploy.outcome == 'success'
        run: helm rollback order-service -n shopsphere-prod --wait
```

Helm 4 renamed some flags (for example `--atomic` behavior is now expressed as rollback-on-failure); check `helm upgrade --help` for your version.

### Database changes and rollback

Application rollbacks are easy; schema rollbacks are not. Use **expand/contract** migrations so the previous version keeps working:

| Release | Migration |
| --- | --- |
| N | Add new column (nullable), write both old and new |
| N+1 | Backfill; read new column |
| N+2 | Stop writing old column |
| N+3 | Drop old column |

At every step the previous application version is compatible with the schema, so rolling back the app never requires rolling back the database.

### Notifications

```yaml
      - name: Notify Slack
        if: always()
        uses: slackapi/slack-github-action@v2            # pin to a SHA in real use
        with:
          webhook: ${{ secrets.SLACK_DEPLOY_WEBHOOK }}
          webhook-type: incoming-webhook
          payload: |
            text: "${{ job.status == 'success' && '✅' || '❌' }} order-service ${{ needs.docker.outputs.tag }} → production (${{ job.status }}) by ${{ github.actor }} · <${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}|run>"
```

| Channel | Content |
| --- | --- |
| Chat (Slack/Teams) | Start, success, failure, rollback of production deploys |
| GitHub Deployments | Environment page shows what's deployed where |
| Observability annotations | Grafana deployment markers to correlate with metrics |
| Incident tooling | Failed production deploys page the on-call |

### Key takeaways

- Keep several rollback paths ready; practise them.
- Expand/contract migrations make application rollbacks safe.
- Notify on deploy outcomes and annotate dashboards with deployments.

---

## Part 2 exercises

1. Create the monorepo CI with path filters so changing `product-service` builds only that service.
2. Add JaCoCo with a 70% gate and watch a PR fail when coverage drops.
3. Push images to Docker Hub only on `main` and tags; verify fork PRs can't push.
4. Add a production environment with a required reviewer and an automatic rollback on failed smoke tests.

---

# Part 3: Kubernetes and Container Orchestration

## 3.1 Introduction to Kubernetes and Container Orchestration

**Learning objectives**

- Explain what an orchestrator does.
- Understand Kubernetes' declarative model.
- Set up a local cluster.

### What orchestration solves

Running one container is easy. Running 40 containers of 8 services across 6 machines, with restarts, scaling, rolling upgrades, service discovery, configuration and storage, is not.

| Need | Kubernetes feature |
| --- | --- |
| Run N copies, replace failed ones | Deployments, ReplicaSets, self-healing |
| Place containers on machines with capacity | Scheduler, resource requests |
| Find services | Services + cluster DNS |
| Route external traffic | Gateway API / Ingress |
| Configuration and secrets | ConfigMaps, Secrets |
| Upgrade without downtime | Rolling updates, probes |
| Scale with load | Horizontal Pod Autoscaler |
| Persistent data | PersistentVolumes, StatefulSets |

### Declarative model

You declare **desired state** in YAML; controllers continuously compare it with **actual state** and act to converge.

```mermaid
flowchart LR
    YAML["Desired state<br/>replicas: 3, image: order-service:1.4.0"] -->|kubectl apply / Helm / Argo CD| API[API server]
    API --> STORE[(etcd)]
    CTRL[Controllers] -->|watch| API
    CTRL -->|"observe actual: 2 pods running"| DIFF{diff}
    DIFF -->|"create 1 pod"| API
```

This **reconciliation loop** is why a killed pod comes back and why deployments roll out gradually.

### Local clusters

| Tool | Notes |
| --- | --- |
| kind (Kubernetes in Docker) | Fast, multi-node, great for CI |
| minikube | Add-ons (ingress, metrics-server), several drivers |
| k3d / k3s | Lightweight distribution |
| Docker Desktop / Rancher Desktop | Built-in single-node cluster |

```bash
kind create cluster --name shopsphere
kubectl cluster-info
kubectl get nodes
```

Managed production options: Amazon EKS, Google GKE, Azure AKS, and others. Kubernetes releases about three minor versions per year, and each is supported for roughly 14 months, so plan regular upgrades.

### Key takeaways

- Kubernetes automates placement, healing, scaling, networking, configuration and rollout of containers.
- You declare desired state; controllers reconcile actual state continuously.
- Use kind or minikube locally; managed services in production.

---

## 3.2 Kubernetes Architecture: Control Plane and Worker Nodes

**Learning objectives**

- Name the control plane and node components and their roles.
- Follow what happens when you create a Deployment.

### Components

```mermaid
flowchart TB
    subgraph cp["Control plane"]
        API[kube-apiserver]
        ETCD[(etcd)]
        SCH[kube-scheduler]
        CM[kube-controller-manager]
        CCM[cloud-controller-manager]
        API <--> ETCD
        SCH --> API
        CM --> API
        CCM --> API
    end
    subgraph n1["Worker node 1"]
        KL1[kubelet] --> CR1["container runtime<br/>(containerd)"]
        KP1[kube-proxy]
        P1[Pods]
    end
    subgraph n2["Worker node 2"]
        KL2[kubelet] --> CR2[containerd]
        KP2[kube-proxy]
        P2[Pods]
    end
    KL1 --> API
    KL2 --> API
    USER[kubectl / CI] --> API
```

| Component | Role |
| --- | --- |
| **kube-apiserver** | The front door: validates, authenticates, authorizes and stores every object |
| **etcd** | Consistent key-value store holding all cluster state |
| **kube-scheduler** | Assigns pending pods to nodes based on resources, affinity, taints |
| **kube-controller-manager** | Runs controllers (Deployment, ReplicaSet, Node, Job, EndpointSlice...) |
| cloud-controller-manager | Integrates with cloud APIs (load balancers, node lifecycle, routes) |
| **kubelet** | Agent on each node; starts pods via the runtime, reports status, runs probes |
| **Container runtime** | containerd or CRI-O; pulls images and runs containers |
| kube-proxy | Implements Service virtual IPs (iptables/IPVS/nftables); some CNIs replace it |
| CNI plugin | Pod networking (Calico, Cilium, cloud CNIs) |
| CoreDNS | Cluster DNS for service discovery |

### What happens on `kubectl apply -f deployment.yaml`

```mermaid
sequenceDiagram
    participant U as kubectl
    participant A as API server
    participant E as etcd
    participant DC as Deployment controller
    participant RC as ReplicaSet controller
    participant S as Scheduler
    participant K as kubelet (node 2)
    U->>A: create Deployment
    A->>E: store
    DC->>A: watch → create ReplicaSet
    RC->>A: watch → create 3 Pods (unscheduled)
    S->>A: watch → bind Pods to nodes
    K->>A: watch → Pod assigned to me
    K->>K: pull image, start containers, run probes
    K->>A: Pod status Running/Ready
```

Every component talks only to the API server; there are no direct component-to-component calls.

### Key takeaways

- The control plane (API server, etcd, scheduler, controllers) decides; nodes (kubelet, runtime, proxy) execute.
- All coordination flows through the API server's watch mechanism.
- Managed Kubernetes runs the control plane for you; you manage workloads and nodes.

---

## 3.3 Pods and ReplicaSets

**Learning objectives**

- Define pods, multi-container patterns and ReplicaSets.
- Understand why you rarely create either directly.

### Pods

A **pod** is the smallest deployable unit: one or more containers sharing a network namespace (same IP, `localhost`) and volumes, scheduled together on one node.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: order-service-debug
  labels: { app: order-service }
spec:
  containers:
    - name: app
      image: shopsphere/order-service:1.4.0
      ports: [ { containerPort: 8080 } ]
```

| Pattern | Example |
| --- | --- |
| Single container (most common) | `order-service` |
| Sidecar | Log shipper or proxy next to the app (native sidecars: init containers with `restartPolicy: Always`) |
| Init container | Wait for a dependency or run a setup step before the app starts |

Pods are **ephemeral**: if a node dies, its pods are gone. Something must recreate them.

### ReplicaSets

A ReplicaSet keeps N pods matching a label selector running.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: order-service
spec:
  replicas: 3
  selector:
    matchLabels: { app: order-service }
  template:
    metadata:
      labels: { app: order-service }
    spec:
      containers:
        - name: app
          image: shopsphere/order-service:1.4.0
```

```mermaid
flowchart TB
    RS["ReplicaSet order-service<br/>replicas: 3, selector app=order-service"] --> P1[Pod 1]
    RS --> P2[Pod 2]
    RS --> P3[Pod 3]
    P2 -.->|node fails| X[gone]
    RS -->|reconcile| P4[Pod 4 on another node]
```

You almost never create ReplicaSets directly: **Deployments** manage them and add rolling updates (section 3.4).

### Key takeaways

- Pods group tightly coupled containers sharing network and storage; they're ephemeral.
- ReplicaSets keep a number of identical pods running.
- Use Deployments, which manage ReplicaSets for you.

---

## 3.4 Deployments and Services

**Learning objectives**

- Deploy a Spring Boot service with a Deployment.
- Expose it with the right Service type.

### Deployment

```yaml
# k8s/order-service/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
  namespace: shopsphere
  labels: { app.kubernetes.io/name: order-service, app.kubernetes.io/part-of: shopsphere }
spec:
  replicas: 3
  revisionHistoryLimit: 5
  selector:
    matchLabels: { app.kubernetes.io/name: order-service }
  template:
    metadata:
      labels: { app.kubernetes.io/name: order-service, app.kubernetes.io/part-of: shopsphere }
    spec:
      securityContext:
        runAsNonRoot: true
        seccompProfile: { type: RuntimeDefault }
      containers:
        - name: app
          image: docker.io/shopsphere/order-service:1.4.0
          ports:
            - { name: http, containerPort: 8080 }
          env:
            - { name: SPRING_PROFILES_ACTIVE, value: kubernetes }
          resources:
            requests: { cpu: 250m, memory: 512Mi }
            limits: { memory: 768Mi }
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: [ "ALL" ] }
          volumeMounts:
            - { name: tmp, mountPath: /tmp }
          # probes: section 3.8
      volumes:
        - name: tmp
          emptyDir: {}
```

### Services

Pods come and go with changing IPs. A **Service** gives a stable virtual IP and DNS name that load-balances across pods matching a selector.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: order-service
  namespace: shopsphere
spec:
  type: ClusterIP
  selector: { app.kubernetes.io/name: order-service }
  ports:
    - { name: http, port: 80, targetPort: http }
```

```mermaid
flowchart LR
    C[api-gateway pod] -->|"http://order-service"| SVC["Service order-service<br/>ClusterIP 10.96.14.7:80"]
    SVC --> P1["Pod 10.244.1.12:8080"]
    SVC --> P2["Pod 10.244.2.31:8080"]
    SVC --> P3["Pod 10.244.3.8:8080"]
```

| Type | Reachable from | Use |
| --- | --- | --- |
| `ClusterIP` (default) | Inside the cluster | Service-to-service traffic |
| `NodePort` | Every node's IP on a port (30000-32767) | Development, special cases |
| `LoadBalancer` | Cloud load balancer with external IP | Exposing a gateway (Gateway API implementations create these) |
| `ExternalName` | DNS CNAME to an external host | Referencing external databases by an in-cluster name |
| Headless (`clusterIP: None`) | DNS returns pod IPs directly | StatefulSets, client-side load balancing |

```bash
kubectl apply -f k8s/order-service/
kubectl get deploy,rs,pods,svc -n shopsphere -l app.kubernetes.io/name=order-service
kubectl port-forward -n shopsphere svc/order-service 8081:80     # local access for testing
```

### Key takeaways

- Deployments declare pod templates, replica counts and update strategy.
- Services give pods a stable name and load balancing; ClusterIP for internal traffic.
- Harden pods with non-root, read-only filesystems and dropped capabilities.

---

## 3.5 ConfigMaps and Secrets

**Learning objectives**

- Provide configuration and secrets to Spring Boot pods.
- Understand the security limits of Secrets.

### ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: order-service-env               # simple key/values → environment variables
  namespace: shopsphere
data:
  SPRING_PROFILES_ACTIVE: kubernetes
  SHOPSPHERE_CLIENTS_PRODUCT_BASEURL: http://product-service
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: order-service-config            # a whole configuration file → mounted volume
  namespace: shopsphere
data:
  application-kubernetes.yaml: |
    spring:
      datasource:
        url: jdbc:postgresql://postgres:5432/orders
      data:
        redis:
          host: redis
    management:
      endpoint:
        health:
          probes:
            enabled: true
```

### Secret

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: order-service-db
  namespace: shopsphere
type: Opaque
stringData:                         # plain text in the manifest; stored base64-encoded
  spring.datasource.username: order_app
  spring.datasource.password: change-me
```

```bash
# better: create from the command line or a secrets manager, never commit real values
kubectl create secret generic order-service-db -n shopsphere \
  --from-literal=spring.datasource.username=order_app \
  --from-literal=spring.datasource.password="$(pass shopsphere/prod/order-db)"
```

### Consuming them

```yaml
    spec:
      containers:
        - name: app
          envFrom:
            - configMapRef: { name: order-service-env }           # keys → env vars
          volumeMounts:
            - name: config
              mountPath: /config                                    # added as a config location below
            - name: db-secret
              mountPath: /run/secrets/db
              readOnly: true
          env:
            - name: SPRING_CONFIG_ADDITIONAL_LOCATION
              value: "optional:file:/config/"
            - name: SPRING_CONFIG_IMPORT
              value: "optional:configtree:/run/secrets/db/"
      volumes:
        - name: config
          configMap:
            name: order-service-config
            items: [ { key: application-kubernetes.yaml, path: application-kubernetes.yaml } ]
        - name: db-secret
          secret:
            secretName: order-service-db
```

| Method | Pros | Cons |
| --- | --- | --- |
| Env vars (`envFrom`, `valueFrom`) | Simple | Fixed at start; visible in process environment |
| Mounted files (+ `configtree` for secrets) | Not in env; files update when the object changes | Needs Spring config import |

### Security of Secrets

| Fact | Consequence |
| --- | --- |
| Base64 is encoding, not encryption | Anyone who can read the Secret object can read the value |
| Stored in etcd | Enable **encryption at rest** for Secrets (managed clusters often do) |
| RBAC | Restrict `get`/`list` on Secrets to the workloads and people who need them |
| Git | Never commit plain Secrets; use External Secrets Operator, Sealed Secrets or SOPS (section 3.16) |

### Image pull secrets

```bash
kubectl create secret docker-registry dockerhub -n shopsphere \
  --docker-server=https://index.docker.io/v1/ --docker-username=shopsphere --docker-password="$DOCKERHUB_READ_TOKEN"
```

```yaml
    spec:
      imagePullSecrets: [ { name: dockerhub } ]
```

Attach it to the namespace's ServiceAccount to avoid repeating it in every pod spec.

### Key takeaways

- ConfigMaps hold non-secret configuration; Secrets hold credentials (encoded, not encrypted).
- Mount secrets as files and read them with Spring's `configtree`.
- Encrypt etcd, restrict RBAC, and keep real secret values out of Git.

---

## 3.6 Service Discovery and Internal Networking

**Learning objectives**

- Use Kubernetes DNS for service discovery.
- Decide what to do with Eureka and client-side discovery.
- Restrict traffic with NetworkPolicies.

### DNS names

| Name | Resolves to |
| --- | --- |
| `order-service` | Service in the same namespace |
| `order-service.shopsphere` | Service in namespace `shopsphere` |
| `order-service.shopsphere.svc.cluster.local` | Fully qualified |
| `postgres-0.postgres.shopsphere.svc.cluster.local` | One StatefulSet pod via a headless Service |

### Eureka on Kubernetes?

| Option | Notes |
| --- | --- |
| **Kubernetes Services + DNS** (ShopSphere) | No discovery server; `http://product-service` just works; load balancing by kube-proxy/CNI |
| Spring Cloud Kubernetes discovery | Spring `DiscoveryClient` backed by the Kubernetes API (if code relies on `DiscoveryClient` or `lb://` URIs) |
| Keep Eureka | Possible but duplicates what the platform provides |

When moving ShopSphere to Kubernetes, remove the Eureka server and replace `lb://order-service` gateway URIs with `http://order-service` (or use Spring Cloud Kubernetes to keep `lb://`).

### Pod networking model

- Every pod gets its own IP; all pods can reach each other by default (flat network).
- Services provide stable virtual IPs; EndpointSlices track ready pod IPs.
- Only **ready** pods (readiness probe passing) receive Service traffic.

### NetworkPolicies

Default-allow is convenient and dangerous. ShopSphere denies by default per namespace and allows specific flows (requires a CNI that enforces policies, such as Calico or Cilium):

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: default-deny-ingress, namespace: shopsphere }
spec:
  podSelector: {}
  policyTypes: [ Ingress ]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: postgres-from-services, namespace: shopsphere }
spec:
  podSelector: { matchLabels: { app.kubernetes.io/name: postgres } }
  ingress:
    - from:
        - podSelector: { matchExpressions: [ { key: app.kubernetes.io/name, operator: In, values: [ order-service, product-service, user-service ] } ] }
      ports: [ { port: 5432 } ]
```

```mermaid
flowchart LR
    GW[api-gateway] -->|allowed| OS[order-service]
    OS -->|allowed :5432| PG[(postgres)]
    X[any other pod] -.->|denied| PG
```

### Key takeaways

- Kubernetes DNS replaces discovery servers: call `http://<service>` within a namespace.
- Only ready pods receive Service traffic.
- Default-deny NetworkPolicies plus explicit allows limit lateral movement.

---

## 3.7 Ingress and External Traffic Routing

**Learning objectives**

- Route external HTTP traffic with Gateway API (and understand Ingress).
- Know the impact of the ingress-nginx retirement.

### Options

```mermaid
flowchart LR
    U[Internet] --> LB[Cloud load balancer]
    LB --> GWI["Gateway implementation<br/>(Envoy Gateway, Cilium, Istio, NGINX Gateway Fabric...)"]
    GWI -->|"HTTPRoute /api/*"| APIGW[api-gateway Service]
    GWI -->|"HTTPRoute shop.example/"| WEB[web-bff Service]
```

| API | Status | Notes |
| --- | --- | --- |
| **Gateway API** (`Gateway`, `HTTPRoute`, ...) | Actively developed, GA core | Role-oriented (platform owns Gateways, teams own Routes), portable features (weights, headers, redirects) without annotations |
| Ingress | Stable but feature-frozen | Simple host/path routing; advanced behavior via controller-specific annotations |
| ingress-nginx controller | **Retired (March 2026)** | No more fixes; migrate to Gateway API or a maintained controller (the `ingress2gateway` tool converts manifests) |

### Gateway API: platform-owned Gateway

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: public
  namespace: gateway-system
spec:
  gatewayClassName: envoy-gateway             # provided by the installed implementation
  listeners:
    - name: https
      protocol: HTTPS
      port: 443
      hostname: "*.shop.example"
      tls:
        mode: Terminate
        certificateRefs: [ { name: shop-example-tls } ]    # cert-manager creates it (section 4.8)
      allowedRoutes:
        namespaces: { from: Selector, selector: { matchLabels: { shopsphere.io/public: "true" } } }
    - name: http
      protocol: HTTP
      port: 80
```

### Team-owned HTTPRoute

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: shopsphere-api
  namespace: shopsphere
spec:
  parentRefs: [ { name: public, namespace: gateway-system, sectionName: https } ]
  hostnames: [ "api.shop.example" ]
  rules:
    - matches: [ { path: { type: PathPrefix, value: /api } } ]
      backendRefs: [ { name: api-gateway, port: 80 } ]
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata: { name: http-to-https, namespace: gateway-system }
spec:
  parentRefs: [ { name: public, sectionName: http } ]
  rules:
    - filters: [ { type: RequestRedirect, requestRedirect: { scheme: https, statusCode: 301 } } ]
```

### The Ingress equivalent (for reference)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shopsphere-api
  namespace: shopsphere
spec:
  ingressClassName: <your-maintained-controller>
  tls: [ { hosts: [ api.shop.example ], secretName: shop-example-tls } ]
  rules:
    - host: api.shop.example
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend: { service: { name: api-gateway, port: { number: 80 } } }
```

### Spring Boot behind a proxy

```yaml
server:
  forward-headers-strategy: framework     # honor X-Forwarded-* / Forwarded from the gateway (trusted proxies only)
```

Without it, redirects and generated URLs use `http://` and internal hostnames.

### Key takeaways

- Gateway API is the recommended way to route external traffic; Ingress still works but is frozen.
- The community ingress-nginx controller is retired: migrate to a maintained implementation.
- Configure Spring Boot to honor forwarded headers from the gateway.

---

## 3.8 Readiness, Liveness, and Startup Probes

**Learning objectives**

- Configure probes correctly for Spring Boot.
- Avoid probes that cause restart storms.

### Three probes

| Probe | Question | On failure |
| --- | --- | --- |
| **Startup** | Has the app finished starting? | Keep waiting (until `failureThreshold × periodSeconds`), then restart |
| **Readiness** | Can it receive traffic now? | Removed from Service endpoints (no restart) |
| **Liveness** | Is it broken beyond recovery? | Container restarted |

```mermaid
sequenceDiagram
    participant K as kubelet
    participant A as order-service
    Note over A: JVM starting (40 s)
    loop every 5 s, up to 30 attempts
        K->>A: startup probe /actuator/health/liveness
    end
    A-->>K: UP
    Note over K: startup done → liveness and readiness begin
    loop every 10 s
        K->>A: readiness /actuator/health/readiness
        K->>A: liveness /actuator/health/liveness
    end
    Note over A: database down
    A-->>K: readiness DOWN (traffic stops), liveness UP (no restart)
```

### Spring Boot configuration

Spring Boot enables the `liveness` and `readiness` health groups automatically on Kubernetes. Include critical dependencies in readiness only:

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true
      group:
        readiness:
          include: readinessState, db, redis      # stop traffic when the database is unreachable
        liveness:
          include: livenessState                   # never external dependencies
  server:
    port: 8081                                     # management port, not exposed via the gateway
```

### Probe spec

```yaml
          startupProbe:
            httpGet: { path: /actuator/health/liveness, port: 8081 }
            periodSeconds: 5
            failureThreshold: 30            # up to 150 s to start
          readinessProbe:
            httpGet: { path: /actuator/health/readiness, port: 8081 }
            periodSeconds: 10
            failureThreshold: 3
          livenessProbe:
            httpGet: { path: /actuator/health/liveness, port: 8081 }
            periodSeconds: 10
            failureThreshold: 3
```

### Mistakes that cause outages

| Mistake | Effect |
| --- | --- |
| Database check in **liveness** | Database blip → every pod restarts → thundering herd on recovery |
| No startup probe, short liveness delay | Slow JVM startup gets killed repeatedly (CrashLoopBackOff) |
| Same endpoint for everything | Can't distinguish "busy" from "broken" |
| Probes through the public port behind auth | 401 → failing probes |

### Graceful shutdown

```yaml
          lifecycle:
            preStop:
              exec: { command: [ "sh", "-c", "sleep 10" ] }   # let endpoints update before shutdown starts
      terminationGracePeriodSeconds: 45
```

```yaml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 25s
```

On termination, Kubernetes removes the pod from endpoints and sends `SIGTERM` concurrently; the short `preStop` sleep avoids sending new requests to a pod that is already shutting down. (Distroless images have no `sh`; recent Kubernetes versions support a native `sleep` action in `preStop`.)

### Key takeaways

- Startup protects slow starts; readiness controls traffic; liveness restarts broken pods.
- Never check external dependencies in liveness.
- Combine graceful shutdown with a preStop delay for zero-downtime rollouts.

---

## 3.9 Resource Requests and Limits

**Learning objectives**

- Set CPU and memory requests and limits for JVM workloads.
- Understand QoS classes, throttling and OOM kills.

### Requests vs limits

| | Request | Limit |
| --- | --- | --- |
| Meaning | Guaranteed amount; used for scheduling | Maximum allowed |
| CPU over limit | — | **Throttled** (slower, not killed) |
| Memory over limit | — | **OOMKilled** (container restarted) |

```yaml
          resources:
            requests: { cpu: 500m, memory: 768Mi }
            limits: { memory: 768Mi }        # memory limit = request; no CPU limit (see below)
```

### JVM sizing inside containers

```mermaid
flowchart LR
    LIMIT["Container memory limit 768 Mi"] --> HEAP["Heap ≈ 75% = 576 Mi<br/>(-XX:MaxRAMPercentage=75)"]
    LIMIT --> NONHEAP["Non-heap ≈ 192 Mi<br/>metaspace, thread stacks,<br/>code cache, direct buffers, GC"]
```

| Setting | Recommendation |
| --- | --- |
| `-XX:MaxRAMPercentage` | 60 to 75; leave room for non-heap memory |
| Memory limit | Equal to the request: predictable, avoids eviction surprises |
| CPU request | Measured steady-state usage plus headroom |
| CPU limit | Often omitted for latency-sensitive JVM services: limits cause throttling, especially during startup and GC; if your policy requires limits, set them generously |
| Startup CPU | JVMs need extra CPU to start; without a CPU limit they can burst |

The JVM reads cgroup limits to size the heap and the number of GC and JIT threads (`Runtime.availableProcessors()` reflects CPU limits).

### QoS classes

| Class | Condition | Eviction priority |
| --- | --- | --- |
| Guaranteed | Requests = limits for CPU and memory in all containers | Last |
| Burstable | Some requests set | Middle |
| BestEffort | Nothing set | First |

### Namespace guardrails

```yaml
apiVersion: v1
kind: LimitRange
metadata: { name: defaults, namespace: shopsphere }
spec:
  limits:
    - type: Container
      defaultRequest: { cpu: 100m, memory: 256Mi }
      default: { memory: 512Mi }
---
apiVersion: v1
kind: ResourceQuota
metadata: { name: shopsphere-quota, namespace: shopsphere }
spec:
  hard:
    requests.cpu: "16"
    requests.memory: 32Gi
    limits.memory: 40Gi
    pods: "100"
```

### Key takeaways

- Requests drive scheduling; limits cap usage (CPU throttles, memory kills).
- Size the heap as a percentage of the container limit and keep memory request = limit.
- Use LimitRanges and ResourceQuotas to enforce sane defaults per namespace.

---

## 3.10 Horizontal Pod Autoscaling (HPA)

**Learning objectives**

- Scale deployments automatically on CPU, memory or custom metrics.
- Tune scaling behavior for JVM services.

### How HPA works

```mermaid
flowchart LR
    MS["metrics-server<br/>(or Prometheus adapter)"] -->|"current CPU 85% of request"| HPA[HPA controller]
    HPA -->|"desired = ceil(3 × 85/60) = 5"| DEP[Deployment replicas: 5]
```

`desiredReplicas = ceil(currentReplicas × currentMetric / targetMetric)`, evaluated about every 15 seconds. CPU utilization is relative to the **request**, so requests must be set.

### HPA for order-service

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: order-service, namespace: shopsphere }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: order-service }
  minReplicas: 3
  maxReplicas: 15
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 60 } }
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
      policies: [ { type: Percent, value: 100, periodSeconds: 60 } ]      # at most double per minute
    scaleDown:
      stabilizationWindowSeconds: 300                                      # wait 5 min before shrinking
      policies: [ { type: Pods, value: 1, periodSeconds: 60 } ]
```

```bash
kubectl get hpa -n shopsphere -w
kubectl top pods -n shopsphere           # requires metrics-server
```

### Choosing metrics

| Metric | Good for | Caveat |
| --- | --- | --- |
| CPU | CPU-bound request handling | JVM startup and GC spikes |
| Memory | Rarely: JVM heap doesn't shrink after load | Usually leads to never scaling down |
| Requests per second / latency (custom metrics via Prometheus Adapter) | HTTP services | Needs metrics pipeline |
| Queue lag (KEDA) | Kafka/RabbitMQ consumers | Scale on consumer lag, including to zero |

When a Deployment is managed by an HPA, remove `replicas` from the manifest (or Helm values) so deployments don't fight the autoscaler.

### Key takeaways

- HPA adjusts replicas from metrics relative to requests.
- Scale up fast, down slowly; JVMs need warm-up.
- Use custom or event-driven metrics (KEDA) when CPU doesn't reflect load.

---

## 3.11 Persistent Volumes (PV) and Persistent Volume Claims (PVC)

**Learning objectives**

- Provide persistent storage to pods with PVCs and StorageClasses.
- Use StatefulSets for stateful workloads.

### Storage objects

```mermaid
flowchart LR
    POD[Pod] -->|mounts| PVC["PersistentVolumeClaim<br/>10Gi, ReadWriteOnce"]
    PVC -->|bound to| PV[PersistentVolume]
    SC["StorageClass<br/>(e.g. gp3, premium-ssd)"] -->|dynamically provisions| PV
    PV --> DISK[(Cloud disk / NFS / local SSD)]
```

| Object | Owner | Meaning |
| --- | --- | --- |
| StorageClass | Platform | How to provision volumes (type, replication, reclaim policy, expansion) |
| PersistentVolumeClaim | Application | "I need 10Gi of ReadWriteOnce storage" |
| PersistentVolume | Provisioned automatically | The actual volume |

### Access modes

| Mode | Meaning | Typical backend |
| --- | --- | --- |
| `ReadWriteOnce` (RWO) | One node read-write | Block storage (EBS, Persistent Disk) |
| `ReadWriteOncePod` | One pod read-write | Strict single-writer databases |
| `ReadOnlyMany` (ROX) | Many nodes read-only | Shared static content |
| `ReadWriteMany` (RWX) | Many nodes read-write | File storage (EFS, Filestore, NFS) |

### PVC

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: product-images, namespace: shopsphere }
spec:
  accessModes: [ ReadWriteOnce ]
  storageClassName: standard
  resources: { requests: { storage: 20Gi } }
```

### StatefulSets

Databases need stable identities and one volume per replica. StatefulSets provide ordered, stable pod names (`postgres-0`) and `volumeClaimTemplates` that create a PVC per pod, kept even if the pod is rescheduled. Section 3.15 deploys PostgreSQL this way.

### Reclaim policy

| Policy | When the PVC is deleted |
| --- | --- |
| `Delete` (default for dynamic) | The volume and data are deleted |
| `Retain` | The volume remains for manual recovery |

Use `Retain` (or snapshots/backups) for data you can't lose.

### Key takeaways

- Apps request storage with PVCs; StorageClasses provision PersistentVolumes dynamically.
- Block storage is usually ReadWriteOnce; shared writes need file storage.
- StatefulSets give each replica a stable name and its own volume.

---

## 3.12 Namespaces and Resource Isolation

**Learning objectives**

- Organize workloads with namespaces.
- Combine namespaces with RBAC, quotas and policies.

### ShopSphere namespace layout

| Namespace | Contents |
| --- | --- |
| `shopsphere-dev`, `shopsphere-staging` | Non-production environments (in a shared cluster) |
| `shopsphere` (prod cluster) | Production services |
| `shopsphere-data` | PostgreSQL, Redis (if in-cluster) |
| `gateway-system` | Gateway API implementation and shared Gateways |
| `cert-manager` | Certificate automation |
| `monitoring` | Prometheus, Grafana, Loki |

Production usually runs in a **separate cluster** from development and staging; namespaces are not a strong security boundary on their own.

### What namespaces scope

| Scoped by namespace | Cluster-wide |
| --- | --- |
| Pods, Deployments, Services, ConfigMaps, Secrets, PVCs, Roles, NetworkPolicies, ResourceQuotas | Nodes, PersistentVolumes, StorageClasses, ClusterRoles, CRDs, GatewayClasses |

### RBAC per namespace

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: { name: deployer, namespace: shopsphere-staging }
rules:
  - apiGroups: [ "apps" ]
    resources: [ "deployments", "replicasets" ]
    verbs: [ "get", "list", "watch", "create", "update", "patch" ]
  - apiGroups: [ "" ]
    resources: [ "services", "configmaps", "pods", "pods/log" ]
    verbs: [ "get", "list", "watch", "create", "update", "patch" ]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: { name: ci-deployer, namespace: shopsphere-staging }
subjects: [ { kind: ServiceAccount, name: github-deployer, namespace: shopsphere-staging } ]
roleRef: { kind: Role, name: deployer, apiGroup: rbac.authorization.k8s.io }
```

### Pod Security Admission

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shopsphere
  labels:
    pod-security.kubernetes.io/enforce: restricted      # rejects root, privileged, hostPath pods...
    pod-security.kubernetes.io/warn: restricted
```

### Key takeaways

- Namespaces group resources and scope RBAC, quotas and network policies.
- Separate production into its own cluster; use namespaces within it.
- Enforce the `restricted` Pod Security Standard on application namespaces.

---

## 3.13 Rolling Updates and Rollbacks

**Learning objectives**

- Configure rolling update parameters for zero downtime.
- Monitor, pause and undo rollouts.

### How a rolling update works

```mermaid
sequenceDiagram
    participant D as Deployment controller
    participant RSold as ReplicaSet v1 (3 pods)
    participant RSnew as ReplicaSet v2
    D->>RSnew: scale to 1 (maxSurge 1)
    Note over RSnew: new pod passes readiness
    D->>RSold: scale to 2 (maxUnavailable 0)
    D->>RSnew: scale to 2
    D->>RSold: scale to 1
    D->>RSnew: scale to 3
    D->>RSold: scale to 0 (kept for rollback)
```

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%          # extra pods allowed during the update
      maxUnavailable: 0      # never drop below desired ready pods
  minReadySeconds: 10        # a pod must stay ready 10 s to count
  progressDeadlineSeconds: 600
```

Readiness probes make rolling updates safe: old pods are removed only when new pods are ready. With `maxUnavailable: 0`, capacity never drops.

### Commands

```bash
kubectl set image deployment/order-service app=shopsphere/order-service:1.5.0 -n shopsphere
kubectl rollout status deployment/order-service -n shopsphere --timeout=10m
kubectl rollout history deployment/order-service -n shopsphere
kubectl rollout pause deployment/order-service -n shopsphere      # stop midway to inspect
kubectl rollout resume deployment/order-service -n shopsphere
kubectl rollout undo deployment/order-service -n shopsphere                  # previous revision
kubectl rollout undo deployment/order-service -n shopsphere --to-revision=7
kubectl annotate deployment/order-service -n shopsphere kubernetes.io/change-cause="1.5.0: order cancellation"
```

`revisionHistoryLimit` controls how many old ReplicaSets are kept for rollback. With Helm, prefer `helm rollback`, which also restores ConfigMaps and other release resources (section 3.18).

### Recreate strategy

`type: Recreate` stops all old pods before starting new ones: downtime, but needed when two versions can't run simultaneously (rare; usually a migration design problem).

### Key takeaways

- Rolling updates replace pods gradually, gated by readiness.
- `maxUnavailable: 0` with a modest `maxSurge` gives zero-downtime updates.
- `kubectl rollout status/undo` (or `helm rollback`) monitor and revert.

---

## 3.14 Scaling Applications and Managing Replicas

**Learning objectives**

- Scale manually and keep replicas spread and available during disruptions.

### Manual scaling

```bash
kubectl scale deployment/order-service --replicas=6 -n shopsphere
```

If an HPA manages the Deployment, change `minReplicas`/`maxReplicas` instead.

### Spreading replicas

```yaml
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone          # spread across availability zones
          whenUnsatisfiable: ScheduleAnyway
          labelSelector: { matchLabels: { app.kubernetes.io/name: order-service } }
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname               # and across nodes
          whenUnsatisfiable: ScheduleAnyway
          labelSelector: { matchLabels: { app.kubernetes.io/name: order-service } }
```

### Surviving voluntary disruptions

Node drains (upgrades, autoscaler scale-down) evict pods. A **PodDisruptionBudget** limits how many can be down at once:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: order-service, namespace: shopsphere }
spec:
  minAvailable: 2
  selector: { matchLabels: { app.kubernetes.io/name: order-service } }
```

```mermaid
flowchart LR
    DRAIN[kubectl drain node-2] --> CHECK{"evicting this pod leaves<br/>≥ 2 available?"}
    CHECK -->|yes| EVICT[evict, reschedule elsewhere]
    CHECK -->|no| WAIT[wait and retry]
```

### Cluster capacity

| Layer | Scales |
| --- | --- |
| HPA | Pods per Deployment |
| Cluster Autoscaler / Karpenter | Nodes, when pods are pending for lack of capacity |
| VPA (Vertical Pod Autoscaler) | Recommends or sets requests; don't combine with HPA on the same metric |

### Key takeaways

- Scale with `kubectl scale` or HPA bounds; spread replicas across zones and nodes.
- PodDisruptionBudgets keep enough replicas during drains and upgrades.
- Node autoscaling complements pod autoscaling.

---

## 3.15 Deploying PostgreSQL and Redis

**Learning objectives**

- Run PostgreSQL and Redis on Kubernetes with StatefulSets.
- Decide between in-cluster databases, operators and managed services.

### Choose the approach first

| Approach | Good for | Notes |
| --- | --- | --- |
| **Managed service** (RDS, Cloud SQL, Azure Database; ElastiCache, Memorystore) | Production | Backups, HA, patching handled; ShopSphere production uses this |
| **Operator** (CloudNativePG for PostgreSQL; Redis/Valkey operators) | Production in-cluster | HA, failover, backups, upgrades automated |
| Plain StatefulSet (below) | Dev, test, learning | You own everything: HA, backups, upgrades |

The once-popular Bitnami charts and images are no longer freely maintained, so new setups should use official images, operators or managed services.

### PostgreSQL StatefulSet (development)

```yaml
apiVersion: v1
kind: Service
metadata: { name: postgres, namespace: shopsphere-data }
spec:
  clusterIP: None                       # headless: stable DNS per pod
  selector: { app.kubernetes.io/name: postgres }
  ports: [ { port: 5432, name: postgres } ]
---
apiVersion: apps/v1
kind: StatefulSet
metadata: { name: postgres, namespace: shopsphere-data }
spec:
  serviceName: postgres
  replicas: 1
  selector: { matchLabels: { app.kubernetes.io/name: postgres } }
  template:
    metadata: { labels: { app.kubernetes.io/name: postgres } }
    spec:
      securityContext: { fsGroup: 999 }
      containers:
        - name: postgres
          image: postgres:17
          env:
            - { name: POSTGRES_USER, value: shopsphere }
            - name: POSTGRES_PASSWORD
              valueFrom: { secretKeyRef: { name: postgres-auth, key: password } }
            - { name: PGDATA, value: /var/lib/postgresql/data/pgdata }
          ports: [ { containerPort: 5432, name: postgres } ]
          readinessProbe:
            exec: { command: [ "pg_isready", "-U", "shopsphere" ] }
            periodSeconds: 5
          resources:
            requests: { cpu: 250m, memory: 512Mi }
            limits: { memory: 1Gi }
          volumeMounts: [ { name: data, mountPath: /var/lib/postgresql/data } ]
  volumeClaimTemplates:
    - metadata: { name: data }
      spec:
        accessModes: [ ReadWriteOnce ]
        resources: { requests: { storage: 20Gi } }
```

Services connect to `postgres-0.postgres.shopsphere-data.svc.cluster.local:5432` (or create a regular ClusterIP Service `postgres-rw` pointing at it).

### PostgreSQL with CloudNativePG (production in-cluster)

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata: { name: shopsphere-pg, namespace: shopsphere-data }
spec:
  instances: 3                          # 1 primary + 2 replicas, automatic failover
  storage: { size: 50Gi }
  bootstrap:
    initdb: { database: orders, owner: order_app }
  backup:
    barmanObjectStore:
      destinationPath: s3://shopsphere-pg-backups/
      s3Credentials:
        accessKeyId: { name: pg-backup-s3, key: ACCESS_KEY_ID }
        secretAccessKey: { name: pg-backup-s3, key: SECRET_ACCESS_KEY }
    retentionPolicy: "30d"
```

The operator creates services `shopsphere-pg-rw` (primary) and `shopsphere-pg-ro` (replicas) and a Secret with credentials.

### Redis

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata: { name: redis, namespace: shopsphere-data }
spec:
  serviceName: redis
  replicas: 1
  selector: { matchLabels: { app.kubernetes.io/name: redis } }
  template:
    metadata: { labels: { app.kubernetes.io/name: redis } }
    spec:
      containers:
        - name: redis
          image: redis:7.4
          args: [ "--appendonly", "yes", "--requirepass", "$(REDIS_PASSWORD)" ]
          env:
            - name: REDIS_PASSWORD
              valueFrom: { secretKeyRef: { name: redis-auth, key: password } }
          ports: [ { containerPort: 6379 } ]
          readinessProbe:
            exec: { command: [ "sh", "-c", "redis-cli -a \"$REDIS_PASSWORD\" ping | grep PONG" ] }
          volumeMounts: [ { name: data, mountPath: /data } ]
  volumeClaimTemplates:
    - metadata: { name: data }
      spec: { accessModes: [ ReadWriteOnce ], resources: { requests: { storage: 5Gi } } }
```

Pair it with a ClusterIP Service named `redis`. If Redis is only a cache, persistence may be unnecessary; if it holds sessions or rate-limit state, use persistence and replication (or a managed service).

### Key takeaways

- Prefer managed databases in production; use operators for in-cluster production databases.
- StatefulSets with headless Services and volume claim templates run simple databases.
- Avoid the discontinued Bitnami images and charts for new setups.

---

## 3.16 Managing Application Configuration and Secrets

**Learning objectives**

- Keep secrets in a secrets manager and sync them into Kubernetes.
- Roll pods automatically when configuration changes.

### Options for secrets in GitOps-friendly setups

| Tool | How | Secret material lives in |
| --- | --- | --- |
| **External Secrets Operator** (ShopSphere) | `ExternalSecret` resources reference entries in AWS Secrets Manager, Vault, Azure Key Vault, GCP Secret Manager; the operator creates Kubernetes Secrets | External secrets manager |
| Sealed Secrets | Encrypt with the cluster's public key; commit `SealedSecret`; controller decrypts in-cluster | Git (encrypted) |
| SOPS (with age/KMS) | Encrypt values in YAML files; decrypt at deploy time (Flux, Argo CD plugins, helm-secrets) | Git (encrypted) |
| Secrets Store CSI driver | Mounts secrets directly from the external manager as files | External secrets manager |

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata: { name: order-service-db, namespace: shopsphere }
spec:
  refreshInterval: 1h
  secretStoreRef: { name: aws-secrets-manager, kind: ClusterSecretStore }
  target: { name: order-service-db }                         # Kubernetes Secret to create
  data:
    - secretKey: spring.datasource.username
      remoteRef: { key: shopsphere/prod/order-service/db, property: username }
    - secretKey: spring.datasource.password
      remoteRef: { key: shopsphere/prod/order-service/db, property: password }
```

### Reloading on change

Environment variables never change in a running pod; mounted files do (with a delay), but Spring Boot reads most properties only at startup. Simplest reliable approach: **restart pods when configuration changes** by putting a checksum in the pod template (Helm):

```yaml
  template:
    metadata:
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
```

A changed ConfigMap changes the annotation, which triggers a rolling update. For secrets synced by operators, tools such as Reloader watch Secrets and restart the Deployments that use them.

Spring Cloud Kubernetes can reload configuration from ConfigMaps at runtime (`@RefreshScope` beans), at the cost of RBAC to read ConfigMaps and more moving parts.

### Configuration layout

| Layer | Where |
| --- | --- |
| Defaults | `application.yaml` in the image |
| Kubernetes profile | `application-kubernetes.yaml` in the image or ConfigMap |
| Environment differences | Helm values per environment → ConfigMap |
| Secrets | Secrets manager → External Secrets → mounted files (`configtree`) |

### Key takeaways

- Keep secret values in a secrets manager; sync with External Secrets (or encrypt in Git with Sealed Secrets/SOPS).
- Roll pods on configuration changes with checksum annotations or a reloader.
- Layer configuration: image defaults, environment values, secrets.

---

## 3.17 Monitoring and Troubleshooting Kubernetes Workloads

**Learning objectives**

- Diagnose common pod failures with kubectl.
- Know the monitoring stack for workloads.

### Troubleshooting flow

```mermaid
flowchart TD
    START[Service not working] --> P{kubectl get pods}
    P -->|Pending| PEND["describe pod → Events:<br/>insufficient CPU/memory, PVC unbound, taints"]
    P -->|ImagePullBackOff| IMG["wrong image/tag, missing pull secret,<br/>rate limit, registry auth"]
    P -->|CrashLoopBackOff| CRASH["logs --previous:<br/>config error, missing secret, OOM, failed migration"]
    P -->|Running, not Ready| RDY["readiness failing:<br/>dependency down, wrong probe path/port"]
    P -->|Running, Ready| SVC{"Service endpoints?<br/>kubectl get endpointslices"}
    SVC -->|empty| SEL[selector/labels mismatch]
    SVC -->|present| ROUTE["HTTPRoute / Gateway status,<br/>NetworkPolicy, app errors in logs"]
```

### Essential commands

```bash
kubectl get pods -n shopsphere -o wide                          # status, restarts, node, IP
kubectl describe pod order-service-7c9f8-x2k4p -n shopsphere     # events at the bottom
kubectl logs deploy/order-service -n shopsphere --tail=200 -f
kubectl logs order-service-7c9f8-x2k4p -n shopsphere --previous  # logs of the crashed container
kubectl get events -n shopsphere --sort-by=.lastTimestamp
kubectl exec -it deploy/order-service -n shopsphere -- sh         # if the image has a shell
kubectl debug -it order-service-7c9f8-x2k4p -n shopsphere --image=busybox --target=app   # ephemeral debug container
kubectl port-forward svc/order-service 8081:80 -n shopsphere
kubectl top pods -n shopsphere --containers
kubectl get endpointslices -n shopsphere -l kubernetes.io/service-name=order-service
kubectl get httproute shopsphere-api -n shopsphere -o yaml | yq '.status'
```

### Common failures

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `OOMKilled` (last state) | Heap + non-heap > memory limit | Lower `MaxRAMPercentage` or raise the limit; check for leaks |
| `CrashLoopBackOff` right after start | Missing env/secret, bad config, DB unreachable on startup | Read `--previous` logs |
| Killed during startup | Liveness without startup probe | Add a startup probe |
| `ImagePullBackOff` | Tag doesn't exist, private registry without pull secret, rate limit | Check `describe` events |
| `Pending` | Not enough resources, unbound PVC, node selectors | Events; cluster autoscaler |
| Works via port-forward, not via route | Route/Gateway misconfiguration, NetworkPolicy | Route status conditions |
| Slow responses, high CPU | CPU throttling from limits | Check `container_cpu_cfs_throttled_periods_total` |

### Monitoring stack

| Need | Tool |
| --- | --- |
| Resource usage (`kubectl top`, HPA) | metrics-server |
| Metrics and alerts | Prometheus (kube-prometheus-stack: Prometheus Operator, kube-state-metrics, node-exporter, Grafana) |
| Application metrics | Spring Boot Actuator `/actuator/prometheus` scraped via ServiceMonitor (section 4.10) |
| Logs | Fluent Bit or Grafana Alloy → Loki / Elasticsearch (section 4.9) |
| Traces | OpenTelemetry → Tempo / Jaeger (see the observability guide) |

### Key takeaways

- Start with `get pods`, then `describe` (events) and `logs --previous`.
- Know the signatures of OOMKilled, CrashLoopBackOff, ImagePullBackOff and Pending.
- Run metrics-server, Prometheus and a log pipeline from day one.

---

## 3.18 Helm Charts and Package Management

**Learning objectives**

- Package ShopSphere services as a reusable Helm chart.
- Install, upgrade, roll back and publish charts.

### Why Helm

Raw YAML for eight services × three environments means hundreds of near-duplicate files. **Helm** templates manifests, parameterizes them with values, and tracks releases (install, upgrade, rollback).

```mermaid
flowchart LR
    CHART["Chart<br/>templates/ + values.yaml"] --> RENDER[helm template / render]
    VALUES["values-prod.yaml<br/>--set image.tag=1.4.0"] --> RENDER
    RENDER --> MANIFESTS[Kubernetes manifests]
    MANIFESTS -->|apply| CLUSTER[(Cluster)]
    CLUSTER --> REL["Release order-service<br/>revisions 1, 2, 3..."]
```

### One chart for all Spring Boot services

```
deploy/charts/shopsphere-service/
├── Chart.yaml
├── values.yaml
├── values.schema.json          # validates values
└── templates/
    ├── _helpers.tpl
    ├── deployment.yaml
    ├── service.yaml
    ├── configmap.yaml
    ├── hpa.yaml
    ├── pdb.yaml
    ├── httproute.yaml
    ├── servicemonitor.yaml
    └── NOTES.txt
```

```yaml
# Chart.yaml
apiVersion: v2
name: shopsphere-service
description: Generic chart for ShopSphere Spring Boot services
type: application
version: 0.7.0            # chart version
appVersion: "1.4.0"       # default application version
```

```yaml
# values.yaml (defaults)
image:
  repository: docker.io/shopsphere/order-service
  tag: ""                  # defaults to appVersion
  pullPolicy: IfNotPresent
replicaCount: 2
service: { port: 80, targetPort: 8080 }
managementPort: 8081
env: {}
config: {}                 # rendered into application-kubernetes.yaml
secretName: ""             # mounted via configtree
resources:
  requests: { cpu: 250m, memory: 512Mi }
  limits: { memory: 768Mi }
autoscaling: { enabled: false, minReplicas: 2, maxReplicas: 10, targetCPU: 60 }
pdb: { enabled: true, minAvailable: 1 }
route: { enabled: false, hostname: "", pathPrefix: "", gateway: public, gatewayNamespace: gateway-system }
```

```yaml
# templates/deployment.yaml (excerpt)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "svc.fullname" . }}
  labels: {{- include "svc.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  selector:
    matchLabels: {{- include "svc.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels: {{- include "svc.selectorLabels" . | nindent 8 }}
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
    spec:
      containers:
        - name: app
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - { name: http, containerPort: {{ .Values.service.targetPort }} }
            - { name: management, containerPort: {{ .Values.managementPort }} }
          env:
            - { name: SPRING_PROFILES_ACTIVE, value: kubernetes }
            {{- range $k, $v := .Values.env }}
            - { name: {{ $k }}, value: {{ $v | quote }} }
            {{- end }}
          startupProbe:
            httpGet: { path: /actuator/health/liveness, port: management }
            periodSeconds: 5
            failureThreshold: 30
          readinessProbe:
            httpGet: { path: /actuator/health/readiness, port: management }
          livenessProbe:
            httpGet: { path: /actuator/health/liveness, port: management }
          resources: {{- toYaml .Values.resources | nindent 12 }}
```

### Per-environment values

```yaml
# deploy/environments/prod/order-service.yaml
image:
  repository: docker.io/shopsphere/order-service
autoscaling: { enabled: true, minReplicas: 3, maxReplicas: 15, targetCPU: 60 }
resources:
  requests: { cpu: 500m, memory: 768Mi }
  limits: { memory: 768Mi }
env:
  SHOPSPHERE_CLIENTS_PRODUCT_BASEURL: http://product-service
secretName: order-service-db
config:
  spring:
    datasource:
      url: jdbc:postgresql://shopsphere-pg-rw.shopsphere-data:5432/orders
```

### Commands

```bash
helm lint deploy/charts/shopsphere-service
helm template order-service deploy/charts/shopsphere-service -f deploy/environments/prod/order-service.yaml | less
helm upgrade --install order-service deploy/charts/shopsphere-service \
  -n shopsphere -f deploy/environments/prod/order-service.yaml --set image.tag=1.4.0 --wait
helm history order-service -n shopsphere
helm rollback order-service 12 -n shopsphere --wait
helm uninstall order-service -n shopsphere
```

### Publishing charts (OCI)

```bash
helm package deploy/charts/shopsphere-service                 # shopsphere-service-0.7.0.tgz
helm push shopsphere-service-0.7.0.tgz oci://ghcr.io/shopsphere/charts
helm upgrade --install order-service oci://ghcr.io/shopsphere/charts/shopsphere-service --version 0.7.0 ...
```

### Helm 4 notes

| Change | Impact |
| --- | --- |
| Server-side apply by default for new releases | Better field ownership with other controllers; existing releases keep their previous apply method |
| OCI registries are the primary distribution model | `helm push`/`pull` to registries without experimental flags |
| Some CLI flags renamed, plugin system updated | Review CI scripts and plugins (e.g. helm-diff) before upgrading |
| Charts with `apiVersion: v2` keep working | Helm 3 charts install with Helm 4 |

### Third-party charts

For infrastructure (cert-manager, Envoy Gateway, kube-prometheus-stack, External Secrets, CloudNativePG), install vendor charts with pinned versions and values files committed to Git.

### Key takeaways

- One parameterized chart can deploy every Spring Boot service; values files differ per environment.
- Helm tracks releases for upgrade, history and rollback.
- Publish charts to OCI registries; review Helm 4 changes in pipelines.

---

## Part 3 exercises

1. Create a kind cluster and deploy `product-service`, `order-service` and PostgreSQL with raw manifests.
2. Break the readiness probe path and observe endpoints and rollout behavior.
3. Add an HPA and generate load with `hey` or k6; watch replicas change.
4. Convert the manifests into the `shopsphere-service` Helm chart and deploy all services with per-service values files.

---

# Part 4: Production Deployment and DevOps Integration

## 4.1 End-to-End Deployment of Spring Boot Microservices

**Learning objectives**

- See the complete path from commit to production for ShopSphere.
- Understand the target production architecture.

### The full picture

```mermaid
flowchart TB
    subgraph dev["Development"]
        CODE[Code + tests] --> PR[Pull request]
    end
    subgraph ci["GitHub Actions"]
        PR --> CHECKS["build · unit/IT tests · Sonar · CodeQL · dependency review"]
        CHECKS -->|merge to main| BUILD["build jar → image → Trivy → push sha-abc1234"]
        BUILD --> DEPDEV[deploy dev]
        DEPDEV --> DEPSTG["deploy staging + e2e"]
        TAG[tag v1.4.0] --> DEPPROD["deploy prod (approval, canary)"]
    end
    subgraph reg["Registry"]
        IMG[(shopsphere/*:sha-abc1234, 1.4.0)]
    end
    subgraph prod["Production cluster"]
        GW["Gateway (HTTPS, cert-manager)"] --> API[api-gateway]
        API --> OS[order-service] & PS[product-service] & US[user-service]
        OS & PS & US --> PG[("PostgreSQL<br/>managed or CloudNativePG")]
        OS --> RD[(Redis)]
        MON["Prometheus · Grafana · Loki · Alertmanager"]
    end
    BUILD --> IMG
    IMG --> prod
    DEPPROD --> prod
    prod --> MON
```

### Deployment order and dependencies

| Order | Component | Why |
| --- | --- | --- |
| 1 | Cluster add-ons: Gateway API implementation, cert-manager, External Secrets, metrics-server, monitoring | Platform capabilities everything else uses |
| 2 | Data: PostgreSQL, Redis (or managed endpoints + Secrets) | Services need them at startup |
| 3 | Identity (Keycloak), configuration | Security and config dependencies |
| 4 | Backend services | Order, Product, User, Payment, Notification |
| 5 | Gateways and routes | Expose traffic last, when backends are ready |

Each service is independently deployable afterwards; only the first installation follows this order.

### Production readiness checklist per service

| Area | Requirement |
| --- | --- |
| Image | Multi-stage, non-root, scanned, versioned by SHA/semver |
| Config | Externalized; secrets from a secrets manager |
| Health | Startup, readiness, liveness probes; graceful shutdown |
| Resources | Requests/limits measured; HPA; PDB |
| Observability | Structured logs, Prometheus metrics, traces |
| Data | Migrations with Flyway (backward compatible), backups |
| Security | NetworkPolicy, Pod Security `restricted`, TLS at the edge |
| Release | Automated pipeline, rollback tested |

### Key takeaways

- One pipeline takes every change from PR to production through gated stages.
- Install platform add-ons and data stores before services; expose routes last.
- Hold every service to the same production readiness checklist.

---

## 4.2 Deploying Applications using Docker Compose

**Learning objectives**

- Run ShopSphere on a single server with Compose for small deployments.
- Know Compose's limits in production.

### When Compose is enough

| Fits | Doesn't fit |
| --- | --- |
| Small internal tools, demos, single-server products | High availability across machines |
| Staging for small teams | Autoscaling |
| Edge or on-premises single hosts | Many services and teams |

### Production Compose file

```yaml
# compose.prod.yaml (used without the development override)
name: shopsphere

services:
  caddy:
    image: caddy:2
    ports: [ "80:80", "443:443" ]
    volumes:
      - ./infra/caddy/Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data                     # automatic Let's Encrypt certificates
    restart: unless-stopped

  api-gateway:
    image: docker.io/shopsphere/api-gateway:${GATEWAY_TAG}
    env_file: [ ./env/api-gateway.env ]
    restart: unless-stopped
    deploy:
      resources: { limits: { cpus: "1.0", memory: 768M } }
    logging:
      driver: json-file
      options: { max-size: "20m", max-file: "5" }

  order-service:
    image: docker.io/shopsphere/order-service:${ORDER_TAG}
    env_file: [ ./env/order-service.env ]
    secrets:
      - source: order_db_password
        target: spring.datasource.password
    restart: unless-stopped
    deploy:
      replicas: 2
      resources: { limits: { cpus: "1.0", memory: 768M } }
    healthcheck:
      test: ["CMD-SHELL", "curl -fs http://localhost:8081/actuator/health/readiness || exit 1"]
      interval: 15s
      start_period: 90s
    logging:
      driver: json-file
      options: { max-size: "20m", max-file: "5" }

  # product-service, user-service: same pattern
  # PostgreSQL: preferably a managed database; otherwise the postgres service with volumes and backups (4.11)

volumes:
  caddy_data:

secrets:
  order_db_password:
    file: /opt/shopsphere/secrets/order_db_password
```

```
# infra/caddy/Caddyfile
api.shop.example {
    reverse_proxy api-gateway:8080
}
```

### Deploying updates

```bash
# on the server (or via SSH from GitHub Actions)
export ORDER_TAG=1.4.0 GATEWAY_TAG=1.4.0
docker compose -f compose.prod.yaml pull
docker compose -f compose.prod.yaml up -d --remove-orphans
docker compose -f compose.prod.yaml ps
docker image prune -f
```

Compose replaces containers one service at a time, but within a service there is a short interruption unless you run multiple replicas behind the proxy. Rollback: set the previous tag and run `up -d` again.

### Key takeaways

- Compose can run small production systems on one host with restart policies, limits, log rotation and a TLS proxy.
- Deploy by pulling pinned tags and running `up -d`; roll back by changing tags.
- Move to Kubernetes when you need HA, autoscaling or many services.

---

## 4.3 Deploying Applications to Kubernetes

**Learning objectives**

- Lay out environments, charts and releases for ShopSphere on Kubernetes.

### Repository layout for deployment

```
deploy/
├── charts/
│   └── shopsphere-service/              # generic chart (section 3.18)
├── platform/                            # pinned third-party charts and values
│   ├── envoy-gateway/values.yaml
│   ├── cert-manager/values.yaml
│   ├── external-secrets/values.yaml
│   └── kube-prometheus-stack/values.yaml
└── environments/
    ├── dev/
    │   ├── namespace.yaml
    │   ├── order-service.yaml
    │   └── product-service.yaml
    ├── staging/...
    └── prod/
        ├── namespace.yaml               # Pod Security labels, quotas
        ├── gateway.yaml                 # Gateway + HTTPRoutes
        ├── external-secrets.yaml
        ├── order-service.yaml
        └── product-service.yaml
```

### First-time installation

```bash
# platform
helm upgrade --install cert-manager oci://quay.io/jetstack/charts/cert-manager -n cert-manager --create-namespace \
  --version <pinned> --set crds.enabled=true
helm upgrade --install eg oci://docker.io/envoyproxy/gateway-helm -n envoy-gateway-system --create-namespace --version <pinned>

# environment
kubectl apply -f deploy/environments/prod/namespace.yaml
kubectl apply -f deploy/environments/prod/external-secrets.yaml
kubectl apply -f deploy/environments/prod/gateway.yaml

# services
for svc in product-service user-service order-service api-gateway; do
  helm upgrade --install "$svc" deploy/charts/shopsphere-service -n shopsphere \
    -f "deploy/environments/prod/$svc.yaml" --set image.tag=1.4.0 --wait --timeout 10m
done
```

Chart sources and versions above are placeholders; take exact repository URLs and versions from each project's installation docs.

### Database migrations

| Option | How | Trade-off |
| --- | --- | --- |
| Flyway on application startup (ShopSphere) | Spring Boot runs migrations before the app is ready | Simple; first pod migrates, others wait on the Flyway lock |
| Kubernetes Job / Helm pre-upgrade hook | Migration runs before the new Deployment rolls out | Explicit step; failed migrations block the release |
| Init container | Each pod tries to migrate | Duplicated attempts; rarely better |

Whichever you choose, migrations must be backward compatible with the running version (expand/contract, section 2.14).

### GitOps option

With Argo CD, each environment directory becomes an `Application` (or an `ApplicationSet` generating one per service); CI only updates image tags in Git, and Argo CD syncs, shows drift and supports one-click rollback to a previous Git revision.

### Key takeaways

- Separate the generic chart, platform add-ons and per-environment values.
- Install platform, then namespaces, secrets and gateways, then services.
- Run backward-compatible migrations via Flyway at startup or a pre-upgrade Job.

---

## 4.4 Integrating GitHub Actions with Docker Hub and Kubernetes

**Learning objectives**

- Give GitHub Actions secure, least-privilege access to Docker Hub and clusters.

### Credentials map

```mermaid
flowchart LR
    GHA[GitHub Actions] -->|"DOCKERHUB_TOKEN (read/write)"| HUB[(Docker Hub)]
    GHA -->|"OIDC → cloud role → kubeconfig<br/>or KUBECONFIG secret (scoped ServiceAccount)"| K8S[Kubernetes API]
    K8S -->|"imagePullSecret (read-only token)"| HUB
```

| Access | Mechanism | Scope |
| --- | --- | --- |
| CI → Docker Hub | Access token in `DOCKERHUB_TOKEN` | Read/write to ShopSphere repositories only |
| Cluster → Docker Hub | Read-only token in an `imagePullSecret` | Pull only |
| CI → managed cluster | OIDC to cloud IAM role, then `aws eks update-kubeconfig` / `az aks get-credentials` / `gcloud container clusters get-credentials` | Mapped to a Kubernetes RBAC group |
| CI → any cluster | Kubeconfig for a dedicated ServiceAccount with a namespaced Role (section 3.12), stored as an environment secret | One namespace |

### ServiceAccount token for CI (non-cloud clusters)

```yaml
apiVersion: v1
kind: ServiceAccount
metadata: { name: github-deployer, namespace: shopsphere-staging }
---
apiVersion: v1
kind: Secret
metadata:
  name: github-deployer-token
  namespace: shopsphere-staging
  annotations: { kubernetes.io/service-account.name: github-deployer }
type: kubernetes.io/service-account-token
```

Build a kubeconfig from the cluster CA, API server URL and this token; store it as the `KUBECONFIG` secret of the `staging` environment. Rotate it periodically. Prefer OIDC-based cloud authentication when available: nothing long-lived to rotate.

### Deploy job skeleton

```yaml
  deploy:
    needs: docker
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    concurrency: deploy-${{ inputs.environment }}-${{ inputs.service }}
    permissions: { contents: read, id-token: write }
    steps:
      - uses: actions/checkout@v6
      - uses: azure/setup-helm@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.DEPLOY_ROLE_ARN }}
          aws-region: ${{ vars.AWS_REGION }}
      - run: aws eks update-kubeconfig --name ${{ vars.CLUSTER_NAME }}
      - run: |
          helm upgrade --install ${{ inputs.service }} deploy/charts/shopsphere-service \
            -n ${{ vars.NAMESPACE }} -f deploy/environments/${{ inputs.environment }}/${{ inputs.service }}.yaml \
            --set image.tag=${{ needs.docker.outputs.tag }} --wait --timeout 10m
```

### Key takeaways

- Separate read/write (CI) and read-only (cluster) registry credentials.
- Prefer OIDC to cloud IAM for cluster access; otherwise a namespaced ServiceAccount kubeconfig per environment.
- Serialize deployments per environment and service.

---

## 4.5 Automated Build, Test, Image Publishing, and Deployment

**Learning objectives**

- Assemble the complete pipeline for a ShopSphere service.

### Complete workflow

```yaml
# .github/workflows/order-service.yml
name: order-service

on:
  push:
    branches: [ main ]
    tags: [ "order-service/v*" ]
    paths: [ "order-service/**", "libs/**", "pom.xml", "deploy/charts/**", ".github/workflows/order-service.yml" ]
  pull_request:
    paths: [ "order-service/**", "libs/**", "pom.xml" ]

permissions: { contents: read }

env:
  SERVICE: order-service
  IMAGE: docker.io/shopsphere/order-service

jobs:
  build-test:
    runs-on: ubuntu-latest
    timeout-minutes: 25
    steps:
      - uses: actions/checkout@v6
        with: { fetch-depth: 0 }
      - uses: actions/setup-java@v5
        with: { distribution: temurin, java-version: "21", cache: maven }
      - uses: docker/login-action@v3                         # authenticated pulls for Testcontainers
        with: { username: "${{ vars.DOCKERHUB_USERNAME }}", password: "${{ secrets.DOCKERHUB_TOKEN }}" }
      - run: ./mvnw -B -ntp -pl $SERVICE -am verify
      - uses: actions/upload-artifact@v4
        if: always()
        with: { name: reports, path: "${{ env.SERVICE }}/target/*-reports/" }
      - uses: actions/upload-artifact@v4
        with: { name: jar, path: "${{ env.SERVICE }}/target/*.jar" }

  docker:
    needs: build-test
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    permissions: { contents: read, security-events: write }
    outputs:
      tag: ${{ steps.vars.outputs.tag }}
      digest: ${{ steps.build.outputs.digest }}
    steps:
      - uses: actions/checkout@v6
      - uses: actions/download-artifact@v4
        with: { name: jar, path: "${{ env.SERVICE }}/target" }
      - id: vars
        run: echo "tag=sha-${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with: { username: "${{ vars.DOCKERHUB_USERNAME }}", password: "${{ secrets.DOCKERHUB_TOKEN }}" }
      - id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.IMAGE }}
          tags: |
            type=sha,prefix=sha-,format=short
            type=match,pattern=order-service/v(.*),group=1
      - name: Build (load for scanning)
        uses: docker/build-push-action@v6
        with:
          context: ${{ env.SERVICE }}
          file: ${{ env.SERVICE }}/Dockerfile.ci
          load: true
          tags: ${{ env.IMAGE }}:scan
          cache-from: type=gha,scope=${{ env.SERVICE }}
          cache-to: type=gha,mode=max,scope=${{ env.SERVICE }}
      - name: Scan
        uses: aquasecurity/trivy-action@<pinned-sha>
        with: { image-ref: "${{ env.IMAGE }}:scan", severity: "CRITICAL,HIGH", ignore-unfixed: true, exit-code: "1" }
      - name: Push
        id: build
        uses: docker/build-push-action@v6
        with:
          context: ${{ env.SERVICE }}
          file: ${{ env.SERVICE }}/Dockerfile.ci
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha,scope=${{ env.SERVICE }}
          provenance: mode=max
          sbom: true

  deploy-dev:
    needs: docker
    if: github.ref == 'refs/heads/main'
    uses: ./.github/workflows/deploy.yml
    with: { service: order-service, environment: dev, tag: "${{ needs.docker.outputs.tag }}" }
    secrets: inherit

  deploy-staging:
    needs: [ docker, deploy-dev ]
    uses: ./.github/workflows/deploy.yml
    with: { service: order-service, environment: staging, tag: "${{ needs.docker.outputs.tag }}", run-e2e: true }
    secrets: inherit

  deploy-prod:
    needs: docker
    if: startsWith(github.ref, 'refs/tags/order-service/v')
    uses: ./.github/workflows/deploy.yml                    # environment "production" requires approval
    with: { service: order-service, environment: production, tag: "${{ needs.docker.outputs.tag }}", strategy: canary }
    secrets: inherit
```

The second build step reuses the cached layers from the first, so pushing costs almost nothing extra. A production release builds no new image: the tag triggers deployment of the image already built from that commit (the same `sha-*` tag), keeping "build once, deploy many".

### Key takeaways

- One workflow per service: test → build → scan → push → deploy dev → staging → production.
- Scan before pushing; push with SBOM and provenance.
- Production deploys the already-tested image after approval.

---

## 4.6 Environment-Specific Deployments (Development, Staging, Production)

**Learning objectives**

- Define how environments differ and how artifacts are promoted.

### Environment matrix

| Aspect | Development | Staging | Production |
| --- | --- | --- | --- |
| Purpose | Integrate latest main | Production rehearsal, e2e tests | Customers |
| Deploy trigger | Every main build | After dev succeeds | Release tag + approval |
| Cluster | Shared non-prod | Shared non-prod (separate namespace) | Dedicated |
| Replicas / HPA | 1 / off | 2 / on | 3+ / on |
| Data | Disposable, seeded | Anonymized production-like | Real |
| Database | In-cluster StatefulSet | Operator or small managed instance | Managed, HA, backups |
| Logging level | DEBUG for own packages | INFO | INFO |
| Secrets | Dev secrets manager path | Staging path | Production path; restricted access |
| Domain | `dev.shop.example` | `staging.shop.example` | `shop.example` |

### Promotion of one artifact

```mermaid
flowchart LR
    IMG["order-service@sha256:9f3c… (sha-abc1234)"] --> D[dev]
    IMG --> S[staging]
    IMG --> P[production]
    VD[values-dev] --> D
    VS[values-staging] --> S
    VP[values-prod] --> P
```

The **image is identical**; only Helm values and secrets differ. Never rebuild for production.

### Spring profiles vs environment values

Use one Spring profile for the platform (`kubernetes`) and inject environment differences through configuration (Helm values → ConfigMaps/env). Avoid `application-prod.yaml` files packed with URLs and credentials inside the image: they couple the image to environments.

### Environment parity

| Keep identical | May differ |
| --- | --- |
| Image, chart version, Kubernetes version, PostgreSQL major version | Scale, data volume, external integrations (sandboxes), domains |

### Key takeaways

- Each environment has a clear purpose, trigger and data policy.
- Promote the same image digest; vary only values and secrets.
- Keep versions of platform components identical across environments.

---

## 4.7 Blue-Green and Canary Deployment Strategies

**Learning objectives**

- Implement blue-green and canary releases on Kubernetes.
- Know when progressive delivery tools help.

### Comparison

| Strategy | How | Rollback | Cost | Risk exposure |
| --- | --- | --- | --- | --- |
| Rolling update | Replace pods gradually | Roll back (minutes) | None extra | All users progressively |
| **Blue-green** | Run the new version fully alongside the old; switch traffic at once | Switch back (seconds) | 2× capacity during release | All users at switch time |
| **Canary** | Send a small percentage of traffic to the new version, then increase | Set weight to 0 | Small extra | Small percentage first |

### Blue-green with Service selectors

```mermaid
flowchart LR
    SVC["Service order-service<br/>selector: version=blue"] --> BLUE["Deployment order-service-blue<br/>1.4.0 (live)"]
    GREEN["Deployment order-service-green<br/>1.5.0 (idle, tested)"]
    SVC -.->|"patch selector version=green"| GREEN
```

```bash
# 1. Deploy green alongside blue
helm upgrade --install order-service-green deploy/charts/shopsphere-service -n shopsphere \
  -f deploy/environments/prod/order-service.yaml --set image.tag=1.5.0 --set version=green --set service.enabled=false
# 2. Test green through a separate internal Service or header route
# 3. Switch
kubectl patch service order-service -n shopsphere -p '{"spec":{"selector":{"app.kubernetes.io/name":"order-service","version":"green"}}}'
# 4. Roll back instantly if needed: patch the selector back to blue
# 5. After confidence, remove blue
```

Database changes must be compatible with both versions, since both run against the same database.

### Canary with Gateway API weights

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata: { name: orders, namespace: shopsphere }
spec:
  parentRefs: [ { name: public, namespace: gateway-system } ]
  hostnames: [ "api.shop.example" ]
  rules:
    - matches: [ { headers: [ { name: x-canary, value: "true" } ] } ]     # testers opt in
      backendRefs: [ { name: order-service-canary, port: 80 } ]
    - matches: [ { path: { type: PathPrefix, value: /api/orders } } ]
      backendRefs:
        - { name: order-service-stable, port: 80, weight: 95 }
        - { name: order-service-canary, port: 80, weight: 5 }
```

```mermaid
flowchart LR
    T[Traffic] --> R{HTTPRoute}
    R -->|95%| ST["stable 1.4.0"]
    R -->|5%| CA["canary 1.5.0"]
    CA --> M{"error rate and p99<br/>within SLO for 15 min?"}
    M -->|yes| UP["weights 75/25 → 50/50 → 0/100"]
    M -->|no| DOWN[weight 0 → roll back]
```

### Automating progressive delivery

Argo Rollouts and Flagger automate canary steps: they shift weights (via Gateway API, service meshes or ingress controllers), query Prometheus for success metrics, and promote or abort automatically.

```yaml
# Argo Rollouts excerpt
strategy:
  canary:
    steps:
      - setWeight: 5
      - pause: { duration: 10m }
      - analysis: { templates: [ { templateName: success-rate } ] }
      - setWeight: 25
      - pause: { duration: 10m }
      - setWeight: 50
      - pause: { duration: 10m }
```

### Key takeaways

- Blue-green switches all traffic at once with instant rollback; canary exposes a small share first.
- Gateway API weights implement canaries without vendor annotations.
- Automate analysis and promotion with Argo Rollouts or Flagger; keep schemas compatible with both versions.

---

## 4.8 SSL/TLS and HTTPS Configuration

**Learning objectives**

- Automate certificates with cert-manager and Let's Encrypt.
- Decide where TLS terminates and configure Spring Boot accordingly.

### TLS termination options

```mermaid
flowchart LR
    U[Client] -->|HTTPS| GW[Gateway: TLS termination]
    GW -->|HTTP inside cluster| S1[Service]
    GW -.->|"HTTPS / mTLS (re-encrypt or mesh)"| S2[Service]
```

| Option | Pros | Cons |
| --- | --- | --- |
| Terminate at the Gateway (ShopSphere default) | Central certificates, simple services | Plain HTTP inside the cluster |
| Re-encrypt to services | Encryption everywhere | Certificates per service |
| Service mesh mTLS (Istio, Linkerd) | Automatic mutual TLS and identity | Mesh complexity |

### cert-manager with Let's Encrypt

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata: { name: letsencrypt-prod }
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: platform@shop.example
    privateKeySecretRef: { name: letsencrypt-prod-account }
    solvers:
      - http01:
          gatewayHTTPRoute:
            parentRefs: [ { name: public, namespace: gateway-system, kind: Gateway } ]
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata: { name: shop-example, namespace: gateway-system }
spec:
  secretName: shop-example-tls                     # referenced by the Gateway listener (section 3.7)
  issuerRef: { name: letsencrypt-prod, kind: ClusterIssuer }
  dnsNames: [ "shop.example", "api.shop.example" ]
```

cert-manager obtains and renews certificates automatically (well before expiry). Use the Let's Encrypt staging server while testing to avoid rate limits; DNS-01 challenges are needed for wildcard certificates.

### Hardening

| Setting | Recommendation |
| --- | --- |
| Protocols | TLS 1.2 and 1.3 only |
| HSTS | `Strict-Transport-Security` (Spring Security adds it on HTTPS; or at the gateway) |
| HTTP | Redirect to HTTPS (section 3.7) |
| Certificates | Automated renewal and expiry alerts |

### Spring Boot settings

```yaml
server:
  forward-headers-strategy: framework     # trust X-Forwarded-Proto from the gateway → correct https:// URLs
```

For end-to-end TLS, Spring Boot's SSL bundles configure server certificates from PEM files (mounted Secrets created by cert-manager):

```yaml
server:
  ssl:
    bundle: server
spring:
  ssl:
    bundle:
      pem:
        server:
          keystore:
            certificate: file:/etc/tls/tls.crt
            private-key: file:/etc/tls/tls.key
          reload-on-update: true            # picks up renewed certificates without restart
```

### Key takeaways

- Terminate TLS at the Gateway with certificates from cert-manager and Let's Encrypt.
- Redirect HTTP to HTTPS, enable HSTS, and alert on certificate expiry.
- Configure forwarded headers; use SSL bundles when services need their own TLS.

---

## 4.9 Centralized Application Logs

**Learning objectives**

- Produce structured logs from Spring Boot.
- Collect and query logs from all pods centrally.

### Structured logs from Spring Boot

Spring Boot (3.4+) writes JSON logs natively:

```yaml
logging:
  structured:
    format:
      console: ecs          # Elastic Common Schema; also: logstash, gelf
```

```json
{"@timestamp":"2026-12-10T09:14:22.481Z","log.level":"INFO","message":"Order 42 created","service.name":"order-service","process.thread.name":"http-nio-8080-exec-3","log.logger":"com.shopsphere.order.OrderService","trace.id":"4bf92f3577b34da6a3ce929d0e0e4736","span.id":"00f067aa0ba902b7"}
```

With Micrometer Tracing, trace and span IDs appear in every line, linking logs to traces.

### Pipeline

```mermaid
flowchart LR
    P1[order-service pods<br/>stdout JSON] --> NODE["/var/log/containers/*.log<br/>on each node"]
    P2[product-service pods] --> NODE
    NODE --> AGENT["DaemonSet agent<br/>Fluent Bit / Grafana Alloy / OTel Collector"]
    AGENT -->|"add pod, namespace, labels"| STORE[("Loki or Elasticsearch/OpenSearch")]
    STORE --> UI["Grafana / Kibana"]
```

| Rule | Why |
| --- | --- |
| Log to stdout only | Kubernetes captures it; no files inside containers |
| JSON, one event per line | Reliable parsing, multi-line stack traces stay together |
| Agent enriches with Kubernetes metadata | Filter by namespace, pod, app label |
| Retention per environment | Cost control (e.g. 7 days dev, 30 days prod) |
| Never log secrets or personal data | Logs are widely accessible |

### Querying (Loki / LogQL)

```
{namespace="shopsphere", app="order-service"} | json | log_level="ERROR"
{namespace="shopsphere"} | json | trace_id="4bf92f3577b34da6a3ce929d0e0e4736"
sum by (app) (count_over_time({namespace="shopsphere"} | json | log_level="ERROR" [5m]))
```

See the observability guide for log, metric and trace correlation in depth.

### Key takeaways

- Emit JSON logs to stdout with Spring Boot's structured logging, including trace IDs.
- A node-level agent ships logs with Kubernetes metadata to Loki or Elasticsearch.
- Set retention and keep sensitive data out of logs.

---

## 4.10 Monitoring Application Health and Resource Usage

**Learning objectives**

- Scrape Spring Boot and Kubernetes metrics with Prometheus.
- Build dashboards and alerts for workloads.

### Stack

```mermaid
flowchart LR
    APP["Spring Boot<br/>/actuator/prometheus"] --> PROM[Prometheus]
    KSM["kube-state-metrics<br/>(desired vs actual state)"] --> PROM
    NE["node-exporter<br/>(node CPU, memory, disk)"] --> PROM
    CAD["kubelet / cAdvisor<br/>(container usage)"] --> PROM
    PROM --> GRAF[Grafana dashboards]
    PROM --> AM[Alertmanager] --> NOTIFY[Slack / PagerDuty]
```

`kube-prometheus-stack` (Helm) installs Prometheus Operator, Prometheus, Alertmanager, Grafana, kube-state-metrics and node-exporter.

### Scraping Spring Boot

```xml
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

```yaml
# chart template servicemonitor.yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: {{ include "svc.fullname" . }}
  labels: { release: kube-prometheus-stack }
spec:
  selector:
    matchLabels: {{- include "svc.selectorLabels" . | nindent 6 }}
  endpoints:
    - port: management
      path: /actuator/prometheus
      interval: 30s
```

(The Service must expose the `management` port for this to work.)

### What to watch

| Signal | Metric (PromQL sketch) |
| --- | --- |
| Request rate, errors, latency | `http_server_requests_seconds_count`, `..._bucket` by `uri`, `status` |
| JVM heap and GC | `jvm_memory_used_bytes{area="heap"}`, `jvm_gc_pause_seconds` |
| Container memory vs limit | `container_memory_working_set_bytes / on(pod) kube_pod_container_resource_limits{resource="memory"}` |
| CPU throttling | `rate(container_cpu_cfs_throttled_periods_total[5m]) / rate(container_cpu_cfs_periods_total[5m])` |
| Restarts | `increase(kube_pod_container_status_restarts_total[15m])` |
| Deployment health | `kube_deployment_status_replicas_available < kube_deployment_spec_replicas` |
| HPA at max | `kube_horizontalpodautoscaler_status_current_replicas == kube_horizontalpodautoscaler_spec_max_replicas` |

### Alerts

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata: { name: shopsphere-workloads, namespace: monitoring, labels: { release: kube-prometheus-stack } }
spec:
  groups:
    - name: shopsphere
      rules:
        - alert: PodCrashLooping
          expr: increase(kube_pod_container_status_restarts_total{namespace="shopsphere"}[15m]) > 3
          for: 5m
          labels: { severity: warning }
          annotations: { summary: "{{ $labels.pod }} restarted more than 3 times in 15 minutes" }
        - alert: HighErrorRate
          expr: |
            sum by (service) (rate(http_server_requests_seconds_count{namespace="shopsphere",status=~"5.."}[5m]))
              / sum by (service) (rate(http_server_requests_seconds_count{namespace="shopsphere"}[5m])) > 0.02
          for: 10m
          labels: { severity: critical }
          annotations: { summary: "{{ $labels.service }} 5xx rate above 2%" }
        - alert: ContainerNearMemoryLimit
          expr: |
            max by (pod) (container_memory_working_set_bytes{namespace="shopsphere",container="app"})
              / max by (pod) (kube_pod_container_resource_limits{namespace="shopsphere",container="app",resource="memory"}) > 0.9
          for: 15m
          labels: { severity: warning }
```

Label names (`service`, `container="app"`) depend on your scrape and relabel configuration; adjust before relying on them.

### Key takeaways

- kube-prometheus-stack covers cluster and container metrics; ServiceMonitors add Spring Boot metrics.
- Watch golden signals, JVM memory, container limits, throttling, restarts and availability.
- Alert on symptoms users feel (errors, latency) and on precursors (memory near limit, crash loops).

---

## 4.11 Backup and Recovery Strategies

**Learning objectives**

- Define RPO/RTO and back up databases, volumes and cluster state.
- Practise restores.

### Objectives

| Term | Meaning | ShopSphere target (orders DB) |
| --- | --- | --- |
| RPO (recovery point objective) | Maximum acceptable data loss | 5 minutes |
| RTO (recovery time objective) | Maximum acceptable downtime | 1 hour |

### What to back up

| Asset | Method |
| --- | --- |
| PostgreSQL (managed) | Automated snapshots + point-in-time recovery (PITR), cross-region copies |
| PostgreSQL (CloudNativePG) | Continuous WAL archiving + base backups to object storage (PITR) |
| PostgreSQL (simple setups) | Scheduled `pg_dump` CronJob to object storage |
| Redis | Usually a cache: no backup; if it holds state, RDB/AOF snapshots |
| Persistent volumes | CSI volume snapshots, Velero |
| Cluster resources | Git (GitOps/Helm values) is the primary source; Velero for objects not in Git |
| Secrets | Secrets manager with its own backup/replication |
| Container images | Registry replication; images are rebuildable from Git |

### `pg_dump` CronJob

```yaml
apiVersion: batch/v1
kind: CronJob
metadata: { name: orders-db-backup, namespace: shopsphere-data }
spec:
  schedule: "17 */6 * * *"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 2
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: backup
              image: postgres:17                    # same major version as the server
              envFrom: [ { secretRef: { name: orders-db-backup-env } } ]   # PGHOST, PGUSER, PGPASSWORD, S3 settings
              command: [ "/bin/sh", "-c" ]
              args:
                - |
                  set -euo pipefail
                  FILE=/tmp/orders-$(date +%Y%m%dT%H%M).dump
                  pg_dump -Fc -d orders -f "$FILE"
                  # upload with your object storage CLI (image must include it), then verify size > 0
                  echo "backup written: $FILE"
              volumeMounts: [ { name: tmp, mountPath: /tmp } ]
          volumes: [ { name: tmp, emptyDir: {} } ]
```

### Velero for cluster state and volumes

```bash
velero backup create shopsphere-daily --include-namespaces shopsphere,shopsphere-data --snapshot-volumes
velero schedule create shopsphere-daily --schedule="0 2 * * *" --include-namespaces shopsphere,shopsphere-data --ttl 720h
velero restore create --from-backup shopsphere-daily-20261209020000
```

### Restore drills

```mermaid
flowchart LR
    SCHED[Quarterly drill] --> NEWNS[Restore into a scratch namespace / instance]
    NEWNS --> VERIFY["Verify: row counts, latest order timestamp,<br/>app starts against restored DB"]
    VERIFY --> MEASURE[Measure actual RPO/RTO]
    MEASURE --> FIX[Fix gaps in runbooks]
```

A backup you have never restored is a hope, not a backup. Alert on backup job failures and on missing recent backups.

### Key takeaways

- Define RPO/RTO per data store and choose methods that meet them (PITR for critical databases).
- Git rebuilds cluster configuration; Velero and snapshots cover the rest.
- Test restores regularly and monitor backup freshness.

---

## 4.12 Production Troubleshooting and Rollback

**Learning objectives**

- Follow a structured incident process for deployment-related failures.
- Choose the fastest safe rollback path.

### Incident flow

```mermaid
flowchart TD
    ALERT["Alert: HighErrorRate order-service"] --> ACK[Acknowledge, open incident channel]
    ACK --> RECENT{Recent deploy or config change?}
    RECENT -->|yes| RB["Roll back first<br/>(helm rollback / canary weight 0 / blue-green switch)"]
    RECENT -->|no| DIAG[Diagnose]
    RB --> CHECK{Recovered?}
    CHECK -->|yes| POST[Stabilize, then investigate root cause]
    CHECK -->|no| DIAG
    DIAG --> DEP{"Dependency issue?<br/>DB, Redis, downstream, network"}
    DEP --> MIT["Mitigate: scale, failover, circuit breakers,<br/>feature flags, rate limits"]
    MIT --> POST
    POST --> PM[Blameless postmortem + action items]
```

**Mitigate first, investigate second.** If a deploy happened in the last hour, rolling back is usually the fastest fix.

### Investigation toolkit

| Question | Command / place |
| --- | --- |
| What changed? | `helm history order-service -n shopsphere`, GitHub deployments, Argo CD history |
| Are pods healthy? | `kubectl get pods -n shopsphere -l app.kubernetes.io/name=order-service` |
| Why are they failing? | `kubectl describe pod`, `kubectl logs --previous`, events |
| What do users see? | Grafana: error rate, latency by endpoint |
| Which requests fail? | Logs filtered by `trace_id`, traces in Tempo/Jaeger |
| Resource pressure? | `kubectl top`, memory vs limit, CPU throttling panels |
| Dependencies? | Database connections (`hikaricp_connections_pending`), Redis latency, downstream circuit breaker states |

### Rollback paths

| Situation | Fastest rollback |
| --- | --- |
| Canary in progress | Set canary weight to 0 (or abort the Rollout) |
| Blue-green | Switch the Service selector back |
| Rolling update via Helm | `helm rollback order-service <rev> -n shopsphere --wait` |
| Plain Deployment | `kubectl rollout undo deployment/order-service -n shopsphere` |
| GitOps | `git revert` the deploy commit (or roll back in Argo CD, then revert in Git) |
| Bad configuration | Revert values/ConfigMap; checksum annotation rolls pods |
| Bad feature | Turn off the feature flag |
| Destructive migration | Restore from backup/PITR (slow): prevented by expand/contract migrations |

### Common production failures after a deploy

| Symptom | Cause | Fix |
| --- | --- | --- |
| New pods never become ready; rollout stuck | Missing config/secret, failing migration, wrong probe port | Rollback; fix values |
| OOMKilled after upgrade | New dependency or caching increased memory | Rollback or raise limits; profile |
| 5xx only from new pods | Code bug, incompatible API with downstream | Canary abort / rollback |
| Latency spike everywhere | Connection pool exhaustion, DB lock from migration | Rollback; kill blocking queries |
| ImagePullBackOff | Tag not pushed, registry auth, rate limit | Verify pipeline output; pull secret |

### After the incident

- Postmortem within a few days: timeline, impact, root cause, contributing factors, action items with owners.
- Turn findings into guardrails: tests, alerts, pipeline checks, runbook updates.

### Key takeaways

- Mitigate first: roll back recent changes before deep investigation.
- Know every rollback path and which is fastest for each release strategy.
- Use structured investigation and blameless postmortems to prevent recurrence.

---

## Part 4 exercises

1. Deploy ShopSphere to a single VM with `compose.prod.yaml` and Caddy-managed HTTPS.
2. Build the complete `order-service` workflow with dev → staging → production (approval) deployment.
3. Run a canary with Gateway API weights 95/5, then roll back by setting the canary weight to 0.
4. Install cert-manager with the Let's Encrypt staging issuer and verify certificate renewal.
5. Restore the orders database from a backup into a scratch namespace and measure RTO.

---

# Appendix A: Command Cheat Sheet

### Docker

| Task | Command |
| --- | --- |
| Build | `docker build -t repo/app:tag .` |
| Multi-arch build and push | `docker buildx build --platform linux/amd64,linux/arm64 -t repo/app:tag --push .` |
| Run | `docker run -d -p 8080:8080 --name app repo/app:tag` |
| Logs | `docker logs -f app` |
| Shell | `docker exec -it app sh` |
| Compose up/down | `docker compose up -d --build` / `docker compose down` |
| Disk usage / cleanup | `docker system df` / `docker system prune` |

### Kubernetes

| Task | Command |
| --- | --- |
| Apply manifests | `kubectl apply -f dir/` |
| Status | `kubectl get pods,svc,deploy -n ns` |
| Details and events | `kubectl describe pod <pod> -n ns` |
| Logs (previous crash) | `kubectl logs <pod> -n ns --previous` |
| Port forward | `kubectl port-forward svc/app 8080:80 -n ns` |
| Rollout | `kubectl rollout status/history/undo deployment/app -n ns` |
| Scale | `kubectl scale deployment/app --replicas=5 -n ns` |
| Resource usage | `kubectl top pods -n ns` |
| Debug container | `kubectl debug -it <pod> --image=busybox --target=app` |

### Helm

| Task | Command |
| --- | --- |
| Render | `helm template rel chart -f values.yaml` |
| Install/upgrade | `helm upgrade --install rel chart -n ns -f values.yaml --wait` |
| History / rollback | `helm history rel -n ns` / `helm rollback rel <rev> -n ns` |
| Package / push | `helm package chart` / `helm push chart.tgz oci://registry/charts` |

---

# Appendix B: Common Mistakes

| Mistake | Consequence | Section |
| --- | --- | --- |
| Shell-form `ENTRYPOINT` | No graceful shutdown (SIGTERM not delivered) | 1.3 |
| Running as root | Larger blast radius when compromised | 1.3 |
| Secrets in `ENV`/`ARG` | Leaked through image history | 1.10 |
| Deploying `latest` | Unknown versions, impossible rollbacks | 1.13 |
| Anonymous Docker Hub pulls in CI/clusters | Rate-limit failures | 1.14 |
| Rebuilding images per environment | Untested bytes in production | 2.1, 4.6 |
| Unpinned third-party actions | Supply-chain compromise | 2.3 |
| Pushing images from fork PRs | Untrusted code published | 2.10 |
| Database check in liveness probe | Restart storms during DB blips | 3.8 |
| No startup probe for slow JVMs | CrashLoopBackOff | 3.8 |
| Heap = container limit | OOMKilled | 3.9 |
| Tight CPU limits on JVMs | Throttling, slow startup and latency | 3.9 |
| `replicas` set while HPA is active | Deploys fight the autoscaler | 3.10 |
| Plain Secrets committed to Git | Credential leaks | 3.5, 3.16 |
| Staying on retired ingress-nginx | Unpatched vulnerabilities | 3.7 |
| Relying on discontinued Bitnami images | Broken or unpatched deployments | 1.7, 3.15 |
| Non-backward-compatible migrations | Rollback impossible | 2.14 |
| Untested backups | Failed recovery when needed | 4.11 |

---

# Sources and Further Reading

- Docker documentation (Dockerfile reference, BuildKit, Compose): https://docs.docker.com/
- Docker Hub usage and pull limits: https://docs.docker.com/docker-hub/usage/
- Spring Boot reference: container images, efficient deployments, Kubernetes probes, structured logging: https://docs.spring.io/spring-boot/reference/
- GitHub Actions documentation: https://docs.github.com/actions
- Docker GitHub Actions (build-push, metadata, login): https://docs.docker.com/build/ci/github-actions/
- Kubernetes documentation: https://kubernetes.io/docs/
- Kubernetes v1.37 release announcement: https://kubernetes.io/blog/2026/08/26/kubernetes-v1-37-release/
- Ingress NGINX retirement: https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/
- Ingress2Gateway 1.0: https://kubernetes.io/blog/2026/03/20/ingress2gateway-1-0-release
- Gateway API: https://gateway-api.sigs.k8s.io/
- Helm 4 release: https://helm.sh/blog/helm-4-released
- Bitnami catalog changes (Docker blog): https://www.docker.com/blog/broadcoms-new-bitnami-restrictions-migrate-easily-with-docker/
- cert-manager: https://cert-manager.io/docs/
- CloudNativePG: https://cloudnative-pg.io/documentation/
- External Secrets Operator: https://external-secrets.io/
- kube-prometheus-stack: https://github.com/prometheus-community/helm-charts
- Velero: https://velero.io/docs/
- Argo CD and Argo Rollouts: https://argo-cd.readthedocs.io/ and https://argoproj.github.io/rollouts/

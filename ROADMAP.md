# .NET Backend Roadmap — A to Z

The full topic list I am working through, in order. Every topic has its own folder under `modules/` with code, tests (where it makes sense) and a short write-up in my own words.

**Target:** .NET 10 (LTS) · **Goal:** job-ready .NET backend developer
**Legend:** `[ ]` not started · `[~]` in progress · `[x]` done

---

## 00 · Tooling & Platform
- [ ] 00.01 The .NET ecosystem: .NET vs .NET Framework, LTS vs STS, SDK vs runtime
- [ ] 00.02 How code runs: C# → IL → JIT / AOT, CLR, CTS, BCL, assemblies
- [ ] 00.03 `dotnet` CLI, templates, `.csproj` and MSBuild basics, solutions (`.slnx`)
- [ ] 00.04 NuGet: packages, versioning, central package management
- [ ] 00.05 Git & GitHub workflow: branches, pull requests, Conventional Commits
- [ ] 00.06 Repo setup: `global.json`, `Directory.Build.props`, `.editorconfig`, analyzers
- [ ] 00.07 CI with GitHub Actions
- [ ] 00.08 Debugging in VS Code: breakpoints, watch, call stack, conditional breakpoints

## 01 · C# Fundamentals (fast review)
- [ ] 01.01 Types and variables, type conversion and casting, `var`
- [ ] 01.02 Value types vs reference types
- [ ] 01.03 Strings: immutability, interpolation, `StringBuilder`, comparison and culture
- [ ] 01.04 Control flow, `switch` expressions
- [ ] 01.05 Methods: `ref` / `out` / `in`, `params`, optional and named arguments, local functions
- [ ] 01.06 Collections: `List`, `Dictionary`, `HashSet`, `Queue`, `Stack` and their costs
- [ ] 01.07 Nullable value types and nullable reference types, null operators
- [ ] 01.08 Numbers and time: `decimal` vs `double`, `DateTime` vs `DateTimeOffset`, `DateOnly`, `TimeProvider`
- [ ] 01.09 File and console I/O basics

## 02 · OOP & the Type System
- [ ] 02.01 Classes, constructors, properties, `init`, `required`
- [ ] 02.02 Encapsulation and access modifiers
- [ ] 02.03 Inheritance: `virtual` / `override` / `new`, `abstract`, `sealed`
- [ ] 02.04 Interfaces, default interface members, explicit implementation
- [ ] 02.05 Polymorphism
- [ ] 02.06 Composition over inheritance
- [ ] 02.07 `struct` vs `class`, `record` and `record struct`
- [ ] 02.08 Equality: `Equals`, `GetHashCode`, `==`, `IEquatable<T>`
- [ ] 02.09 `static`, `partial`, enums and flags
- [ ] 02.10 Generics: constraints, covariance and contravariance
- [ ] 02.11 Immutability

## 03 · Advanced C#
- [ ] 03.01 Delegates, `Func` / `Action`, lambdas, closures and capture pitfalls
- [ ] 03.02 Events
- [ ] 03.03 Extension methods and extension members
- [ ] 03.04 Exceptions: hierarchy, `throw` vs `throw ex`, filters, custom exceptions, best practices
- [ ] 03.05 `IEnumerable` / `IEnumerator`, iterators and `yield`
- [ ] 03.06 LINQ: operators, `GroupBy`, `Join`, query vs method syntax
- [ ] 03.07 LINQ: deferred vs immediate execution, multiple enumeration
- [ ] 03.08 `IEnumerable` vs `IQueryable`, expression trees
- [ ] 03.09 Pattern matching, tuples, deconstruction
- [ ] 03.10 Reflection and attributes
- [ ] 03.11 Serialization with `System.Text.Json`
- [ ] 03.12 Source generators (intro)

## 04 · Runtime & Memory
- [ ] 04.01 Stack vs heap, where values actually live
- [ ] 04.02 Garbage collector: generations, LOH, workstation vs server GC
- [ ] 04.03 `IDisposable`, `using`, the dispose pattern, finalizers, `IAsyncDisposable`
- [ ] 04.04 Boxing and unboxing
- [ ] 04.05 `Span<T>`, `Memory<T>`, `stackalloc`, `ArrayPool<T>`
- [ ] 04.06 Measuring performance with BenchmarkDotNet
- [ ] 04.07 Diagnostics: memory leaks, `dotnet-counters`, `dotnet-trace`, `dotnet-dump`

## 05 · Concurrency & Async
- [ ] 05.01 Threads and the ThreadPool
- [ ] 05.02 `Task`, `Task<T>`, the TPL
- [ ] 05.03 async/await internals: state machine, `SynchronizationContext`, `ConfigureAwait`
- [ ] 05.04 `ValueTask`
- [ ] 05.05 Cancellation with `CancellationToken`
- [ ] 05.06 Async pitfalls: `async void`, `.Result` / `.Wait()`, sync-over-async, deadlocks
- [ ] 05.07 Race conditions and synchronization: `lock` / `Lock`, `SemaphoreSlim`, `Interlocked`
- [ ] 05.08 Concurrent collections
- [ ] 05.09 Parallelism: `Parallel.ForEachAsync`, PLINQ
- [ ] 05.10 Channels and producer/consumer
- [ ] 05.11 `IAsyncEnumerable<T>`

> **Mini project 1:** a concurrent console tool (e.g. file processor or downloader) using modules 01–05.

## 06 · Testing
- [ ] 06.01 The test pyramid: unit, integration, end-to-end
- [ ] 06.02 xUnit: `Fact`, `Theory`, fixtures, AAA
- [ ] 06.03 Assertions and readable tests
- [ ] 06.04 Test doubles: stubs, mocks, fakes (NSubstitute)
- [ ] 06.05 Designing for testability, TDD basics
- [ ] 06.06 Code coverage and what it does not tell you
- [ ] 06.07 Architecture tests

## 07 · Design & Principles
- [ ] 07.01 SOLID, one principle at a time
- [ ] 07.02 Coupling and cohesion, DRY / KISS / YAGNI
- [ ] 07.03 Creational patterns: Factory, Builder, Singleton
- [ ] 07.04 Structural patterns: Adapter, Decorator, Facade
- [ ] 07.05 Behavioral patterns: Strategy, Observer, Mediator, Chain of Responsibility
- [ ] 07.06 Dependency Injection: concept, manual DI, `Microsoft.Extensions.DependencyInjection`
- [ ] 07.07 DI lifetimes: transient, scoped, singleton, captive dependencies, keyed services
- [ ] 07.08 Configuration: `appsettings`, environment variables, user secrets, Options pattern and validation
- [ ] 07.09 Logging: `ILogger`, structured logging, log levels, Serilog
- [ ] 07.10 Generic Host, `IHostedService`, `BackgroundService`
- [ ] 07.11 Result pattern vs exceptions for control flow

## 08 · Databases & SQL
- [ ] 08.01 Relational modeling: keys, relationships, normalization
- [ ] 08.02 SQL: `SELECT`, `JOIN`s, `GROUP BY`, subqueries
- [ ] 08.03 Advanced SQL: CTEs, window functions
- [ ] 08.04 Indexes and execution plans
- [ ] 08.05 Transactions, ACID, isolation levels, locking and deadlocks
- [ ] 08.06 ADO.NET basics and SQL injection
- [ ] 08.07 Dapper
- [ ] 08.08 NoSQL overview: document, key-value, when to choose what

## 09 · Entity Framework Core
- [ ] 09.01 `DbContext`, `DbSet`, Fluent API configuration
- [ ] 09.02 Migrations
- [ ] 09.03 Relationships: one-to-one, one-to-many, many-to-many
- [ ] 09.04 Loading related data: eager, explicit, lazy, the N+1 problem
- [ ] 09.05 Change tracking, `AsNoTracking`
- [ ] 09.06 Query translation, projections, split queries, raw SQL
- [ ] 09.07 Transactions and optimistic concurrency
- [ ] 09.08 Performance: `ExecuteUpdate` / `ExecuteDelete`, compiled queries, DbContext pooling
- [ ] 09.09 Global query filters, soft delete, interceptors
- [ ] 09.10 Integration testing with Testcontainers

> **Mini project 2:** a data layer for a real domain, with migrations and integration tests.

## 10 · Web Fundamentals
- [ ] 10.01 HTTP: methods, status codes, headers, safe and idempotent methods
- [ ] 10.02 REST: resource design, URIs, versioning strategies
- [ ] 10.03 HTTPS / TLS, HTTP/1.1 vs HTTP/2 vs HTTP/3
- [ ] 10.04 Cookies, sessions, CORS
- [ ] 10.05 DNS, TCP, reverse proxies, load balancers
- [ ] 10.06 Real-time options: polling, WebSockets, Server-Sent Events

## 11 · ASP.NET Core
- [ ] 11.01 Hosting model, Kestrel, `WebApplication`, `Program.cs`
- [ ] 11.02 Middleware pipeline, ordering, custom middleware
- [ ] 11.03 Routing
- [ ] 11.04 Minimal APIs vs controllers
- [ ] 11.05 Model binding and validation
- [ ] 11.06 Filters and endpoint filters
- [ ] 11.07 Error handling: `IExceptionHandler`, ProblemDetails
- [ ] 11.08 OpenAPI documentation
- [ ] 11.09 API versioning
- [ ] 11.10 Pagination, filtering, sorting
- [ ] 11.11 File upload, download, streaming
- [ ] 11.12 `HttpClient`, `IHttpClientFactory`, typed clients
- [ ] 11.13 Output caching, response compression
- [ ] 11.14 Rate limiting
- [ ] 11.15 Health checks
- [ ] 11.16 Integration testing with `WebApplicationFactory`
- [ ] 11.17 SignalR
- [ ] 11.18 gRPC

> **Mini project 3:** a production-style Web API on top of mini project 2.

## 12 · Security
- [ ] 12.01 Authentication vs authorization
- [ ] 12.02 Password hashing, ASP.NET Core Identity
- [ ] 12.03 Cookie auth vs JWT, access and refresh tokens
- [ ] 12.04 OAuth 2.0 and OpenID Connect
- [ ] 12.05 Role-, claim-, policy- and resource-based authorization
- [ ] 12.06 OWASP Top 10: injection, XSS, CSRF and the rest
- [ ] 12.07 HTTPS, HSTS, security headers
- [ ] 12.08 Secrets management, Data Protection API

## 13 · Caching, Messaging & Distributed Systems
- [ ] 13.01 Caching: in-memory, distributed (Redis), `HybridCache`, cache-aside, invalidation
- [ ] 13.02 Resilience: retries, timeouts, circuit breakers (`Microsoft.Extensions.Resilience` / Polly)
- [ ] 13.03 Message brokers: queues vs pub/sub, RabbitMQ, overview of Kafka and Azure Service Bus
- [ ] 13.04 Idempotent consumers, outbox and inbox patterns
- [ ] 13.05 Eventual consistency, sagas
- [ ] 13.06 Background jobs and scheduling
- [ ] 13.07 CAP theorem and consistency models
- [ ] 13.08 Monolith, modular monolith, microservices; API gateways (YARP)

## 14 · Architecture
- [ ] 14.01 Layered (N-tier) architecture
- [ ] 14.02 Clean / Onion / Hexagonal architecture
- [ ] 14.03 Vertical slice architecture
- [ ] 14.04 CQRS
- [ ] 14.05 DDD building blocks: entities, value objects, aggregates, domain events
- [ ] 14.06 Strategic DDD: bounded contexts
- [ ] 14.07 Architecture Decision Records

## 15 · DevOps, Cloud & Observability
- [ ] 15.01 Linux and shell basics
- [ ] 15.02 Docker: images, multi-stage Dockerfiles, volumes, networking
- [ ] 15.03 Docker Compose
- [ ] 15.04 CI/CD pipelines and environments
- [ ] 15.05 Observability: logs, metrics, traces with OpenTelemetry
- [ ] 15.06 .NET Aspire
- [ ] 15.07 Deploying to the cloud (Azure)
- [ ] 15.08 Kubernetes concepts
- [ ] 15.09 Twelve-factor apps

## 16 · CS Fundamentals & Interview Prep
- [ ] 16.01 Big-O, core data structures
- [ ] 16.02 Core algorithms: sorting, searching, BFS / DFS, two pointers, hashing
- [ ] 16.03 System design basics: scaling, replication, sharding, caching, queues
- [ ] 16.04 Mock interviews: technical and behavioral

> Algorithm practice runs alongside the whole roadmap: a few problems every week.

## 17 · Capstone Project
- [ ] 17.01 Problem definition and ADRs
- [ ] 17.02 Build: tested, containerized, observable, secure
- [ ] 17.03 CI/CD and deployment
- [ ] 17.04 README with architecture diagram, decisions and demo

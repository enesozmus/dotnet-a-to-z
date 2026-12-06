# .NET A'dan Z'ye — Yol Haritası

Backend odaklı .NET öğrenme yolculuğumun ders listesi. Her ders, `modules/` altında kendi klasöründe mini blog tadında bir ders notuyla (`README.md`) yer alır; uygulama derslerinde notun yanında örnek kod ve alıştırmalar da bulunur.

**Hedef sürüm:** .NET 10 (LTS) · **Hedef:** .NET backend developer
**İşaretler:** `[ ]` başlanmadı · `[~]` devam ediyor · `[x]` tamamlandı · *kavram* yalnızca not · *uygulama* not + kod

Bölüm 00 alt başlıklarıyla birlikte ayrıntılı; diğer bölümlerin alt başlıkları, o bölüme gelindiğinde eklenecek.

---

## Bölüm 00 · .NET Platformu ve Araçlar

- [ ] **00.01 Bir program nasıl çalışır?** · *kavram*
  - Kaynak kod, makine kodu ve işlemci
  - Derleyici ve yorumlayıcı
  - Derleme zamanı (compile time) ve çalışma zamanı (runtime)
  - İşletim sisteminin rolü
- [ ] **00.02 Platform kavramı** · *kavram*
  - Platform nedir? Katmanlar ve soyutlama
  - Dil, platform, runtime, kütüphane ve framework arasındaki farklar
  - Taşınabilirlik (cross-platform) ne demek?
- [ ] **00.03 .NET nedir?** · *kavram*
  - Tanım
  - Bileşenler: runtime (CLR), kütüphaneler (BCL), SDK, diller (C#, F#, Visual Basic)
  - Açık kaynak .NET: GitHub depoları ve .NET Foundation
  - .NET ile neler geliştirilir? Uygulama modelleri: web ve API, konsol, masaüstü, mobil, oyun, bulut
- [ ] **00.04 Kodun işlemciye yolculuğu: üç model** · *kavram*
  - Doğrudan makine koduna derleme (C, C++, Go, Rust)
  - Ara dile derleme ve runtime (.NET, Java)
  - Çalışma anında işleme (Python, Node.js)
  - Modellerin artıları ve eksileri
- [ ] **00.05 .NET ve diğer platformlar** · *kavram*
  - Java (JVM), Node.js, Python ve Go ile karşılaştırma
  - Backend dünyasında .NET'in yeri
- [ ] **00.06 .NET'in tarihi** · *kavram*
  - .NET Framework (2002) ve Windows'a bağlılık
  - Mono ve Xamarin
  - .NET Core (2016): neden sıfırdan yazıldı?
  - .NET Standard: platformlar arası köprü
  - .NET 5 ve tek .NET'e birleşme
- [ ] **00.07 .NET Framework ve modern .NET** · *kavram*
  - Temel farklar
  - ASP.NET ve ASP.NET Core, Entity Framework 6 ve EF Core
  - Eski projelerle karşılaşmak ve taşıma (migration) neden zor?
- [ ] **00.08 Sürümler ve destek politikası** · *kavram*
  - Yıllık Kasım döngüsü: preview, RC ve GA
  - LTS ve STS
  - Yamalar ve destek sonu (end of support) ne anlama gelir?
  - Runtime ve SDK sürüm numaralarını okumak, feature band
  - C# dil sürümleri ile .NET sürümleri arasındaki ilişki
- [ ] **00.09 SDK ve runtime** · *uygulama*
  - İkisi de neler içerir, neden ayrı dağıtılır?
  - Geliştirme makinesi ve sunucu: hangisine ne kurulur?
  - Shared framework'ler: `NETCore.App`, `AspNetCore.App`, `WindowsDesktop.App`
  - Yan yana kurulum, host (`dotnet`) ve SDK seçimi, `global.json`
  - Hedef framework (TFM), runtime seçimi ve roll forward
  - Deney: `dotnet --info`, `runtimeconfig.json`, `net8.0` ve `net10.0`
- [ ] **00.10 C# kodundan çalışan programa: derleme** · *uygulama*
  - Roslyn derleyicisi
  - IL (Intermediate Language) ve metadata
  - Assembly kavramı: `.dll` ve `.exe`
  - Deney: derlenmiş bir programın IL'ine bakmak
- [ ] **00.11 Çalışma anında CLR** · *kavram*
  - JIT derleme ve tiered compilation
  - Garbage collection'a giriş
  - Tip güvenliği ve exception yönetimi
  - CTS ve CLS: diller arası uyum
  - ReadyToRun ve Native AOT'ye giriş
- [ ] **00.12 Base Class Library'yi tanımak** · *uygulama*
  - Namespace kavramı ve temel namespace'ler
  - API dokümantasyonunu okumak (learn.microsoft.com)
  - .NET'in kaynak koduna bakmak (source.dot.net)
- [ ] **00.13 `dotnet` CLI** · *uygulama*
  - Komutların yapısı: `new`, `build`, `run`, `test`, `publish`, `add package`
  - Şablonlar (templates)
- [ ] **00.14 Proje dosyası ve MSBuild** · *uygulama*
  - SDK-style `.csproj` dosyasının anatomisi: property ve item'lar
  - `Directory.Build.props`
  - Solution dosyaları: `.sln` ve `.slnx`
- [ ] **00.15 NuGet ve paket yönetimi** · *uygulama*
  - Paket nedir? nuget.org
  - Semantik sürümleme (SemVer) ve bağımlılıklar
  - Restore, central package management, güvenlik denetimi
- [ ] **00.16 Geliştirme ortamı: VS Code ve C# Dev Kit** · *uygulama*
  - Eklentiler, IntelliSense ve kod düzenleme
  - Debugging: breakpoint, watch, call stack, koşullu breakpoint
- [ ] **00.17 Git ve GitHub** · *uygulama*
  - Commit, staging area, branch ve remote
  - `.gitignore` ve `.gitattributes`
  - Conventional Commits ve pull request akışı
  - Geçmişi yeniden yazmak: `--amend` ve `--force-with-lease`
- [ ] **00.18 Repo kurulumu ve ortak ayarlar** · *uygulama*
  - `global.json`, `Directory.Build.props`, `.editorconfig`
  - Nullable, uyarıları hata saymak ve kod analizörleri
- [ ] **00.19 GitHub Actions ile CI** · *uygulama*
  - Sürekli entegrasyon (CI) nedir?
  - Workflow dosyasının anatomisi
  - Her push'ta build ve test

## Bölüm 01 · C# Temelleri
- [ ] 01.01 Tipler ve değişkenler, tip dönüşümleri ve `var`
- [ ] 01.02 Değer tipleri ve referans tipleri
- [ ] 01.03 String'ler: değişmezlik, interpolation, `StringBuilder`, karşılaştırma ve kültür
- [ ] 01.04 Kontrol akışı ve `switch` ifadeleri
- [ ] 01.05 Metotlar: `ref` / `out` / `in`, `params`, isteğe bağlı ve isimli argümanlar, yerel fonksiyonlar
- [ ] 01.06 Koleksiyonlar: `List`, `Dictionary`, `HashSet`, `Queue`, `Stack` ve maliyetleri
- [ ] 01.07 Nullable değer tipleri, nullable referans tipleri ve null operatörleri
- [ ] 01.08 Sayılar ve zaman: `decimal` ve `double`, `DateTime` ve `DateTimeOffset`, `DateOnly`, `TimeProvider`
- [ ] 01.09 Dosya ve konsol giriş/çıkışı

## Bölüm 02 · Nesne Yönelimli Programlama ve Tip Sistemi
- [ ] 02.01 Sınıflar, constructor'lar, property'ler, `init` ve `required`
- [ ] 02.02 Kapsülleme ve erişim belirleyiciler
- [ ] 02.03 Kalıtım: `virtual` / `override` / `new`, `abstract`, `sealed`
- [ ] 02.04 Interface'ler, varsayılan interface üyeleri, açık (explicit) implementasyon
- [ ] 02.05 Çok biçimlilik (polymorphism)
- [ ] 02.06 Kalıtım yerine kompozisyon
- [ ] 02.07 `struct` ve `class`, `record` ve `record struct`
- [ ] 02.08 Eşitlik: `Equals`, `GetHashCode`, `==`, `IEquatable<T>`
- [ ] 02.09 `static`, `partial`, enum'lar ve flag'ler
- [ ] 02.10 Generic'ler: kısıtlar, covariance ve contravariance
- [ ] 02.11 Değişmezlik (immutability)

## Bölüm 03 · İleri C#
- [ ] 03.01 Delegate'ler, `Func` / `Action`, lambda'lar, closure'lar ve yakalama tuzakları
- [ ] 03.02 Event'ler
- [ ] 03.03 Extension metotlar ve extension üyeler
- [ ] 03.04 Exception'lar: hiyerarşi, `throw` ve `throw ex`, filtreler, özel exception'lar, iyi pratikler
- [ ] 03.05 `IEnumerable` / `IEnumerator`, iterator'lar ve `yield`
- [ ] 03.06 LINQ: operatörler, `GroupBy`, `Join`, sorgu ve metot sözdizimi
- [ ] 03.07 LINQ: ertelenmiş ve anında çalıştırma, çoklu numaralandırma
- [ ] 03.08 `IEnumerable` ve `IQueryable`, expression tree'ler
- [ ] 03.09 Pattern matching, tuple'lar ve deconstruction
- [ ] 03.10 Reflection ve attribute'lar
- [ ] 03.11 `System.Text.Json` ile serileştirme
- [ ] 03.12 Source generator'lara giriş

## Bölüm 04 · Runtime ve Bellek
- [ ] 04.01 Stack ve heap: değerler gerçekte nerede durur?
- [ ] 04.02 Garbage collector: nesiller, LOH, workstation ve server GC
- [ ] 04.03 `IDisposable`, `using`, dispose deseni, finalizer'lar, `IAsyncDisposable`
- [ ] 04.04 Boxing ve unboxing
- [ ] 04.05 `Span<T>`, `Memory<T>`, `stackalloc`, `ArrayPool<T>`
- [ ] 04.06 BenchmarkDotNet ile performans ölçümü
- [ ] 04.07 Teşhis araçları: bellek sızıntıları, `dotnet-counters`, `dotnet-trace`, `dotnet-dump`

## Bölüm 05 · Eşzamanlılık ve Asenkron Programlama
- [ ] 05.01 Thread'ler ve ThreadPool
- [ ] 05.02 `Task`, `Task<T>` ve TPL
- [ ] 05.03 async/await'in iç yapısı: state machine, `SynchronizationContext`, `ConfigureAwait`
- [ ] 05.04 `ValueTask`
- [ ] 05.05 `CancellationToken` ile iptal
- [ ] 05.06 Asenkron tuzaklar: `async void`, `.Result` / `.Wait()`, sync-over-async, deadlock
- [ ] 05.07 Yarış durumları ve senkronizasyon: `lock` / `Lock`, `SemaphoreSlim`, `Interlocked`
- [ ] 05.08 Eşzamanlı koleksiyonlar
- [ ] 05.09 Paralellik: `Parallel.ForEachAsync`, PLINQ
- [ ] 05.10 Channel'lar ve producer/consumer
- [ ] 05.11 `IAsyncEnumerable<T>`

> **Mini proje 1:** Bölüm 01–05'i birleştiren eşzamanlı bir konsol aracı.

## Bölüm 06 · Test
- [ ] 06.01 Test piramidi: birim, entegrasyon, uçtan uca
- [ ] 06.02 xUnit: `Fact`, `Theory`, fixture'lar, AAA
- [ ] 06.03 Assertion'lar ve okunabilir testler
- [ ] 06.04 Test double'lar: stub, mock, fake (NSubstitute)
- [ ] 06.05 Test edilebilir tasarım ve TDD'ye giriş
- [ ] 06.06 Kod kapsamı (coverage) ve söylemedikleri
- [ ] 06.07 Mimari testleri

## Bölüm 07 · Tasarım ve Prensipler
- [ ] 07.01 SOLID, prensip prensip
- [ ] 07.02 Bağımlılık (coupling) ve uyum (cohesion), DRY / KISS / YAGNI
- [ ] 07.03 Yaratımsal desenler: Factory, Builder, Singleton
- [ ] 07.04 Yapısal desenler: Adapter, Decorator, Facade
- [ ] 07.05 Davranışsal desenler: Strategy, Observer, Mediator, Chain of Responsibility
- [ ] 07.06 Dependency Injection: kavram, elle DI, `Microsoft.Extensions.DependencyInjection`
- [ ] 07.07 DI yaşam süreleri: transient, scoped, singleton, captive dependency, keyed services
- [ ] 07.08 Yapılandırma: `appsettings`, ortam değişkenleri, user secrets, Options deseni ve doğrulama
- [ ] 07.09 Loglama: `ILogger`, yapılandırılmış loglama, log seviyeleri, Serilog
- [ ] 07.10 Generic Host, `IHostedService`, `BackgroundService`
- [ ] 07.11 Akış kontrolünde Result deseni ve exception'lar

## Bölüm 08 · Veritabanları ve SQL
- [ ] 08.01 İlişkisel modelleme: anahtarlar, ilişkiler, normalizasyon
- [ ] 08.02 SQL: `SELECT`, `JOIN`'ler, `GROUP BY`, alt sorgular
- [ ] 08.03 İleri SQL: CTE'ler ve window fonksiyonları
- [ ] 08.04 Index'ler ve execution plan'lar
- [ ] 08.05 Transaction'lar, ACID, isolation seviyeleri, kilitlenme ve deadlock
- [ ] 08.06 ADO.NET temelleri ve SQL injection
- [ ] 08.07 Dapper
- [ ] 08.08 NoSQL'e genel bakış: doküman, anahtar-değer; hangisi ne zaman?

## Bölüm 09 · Entity Framework Core
- [ ] 09.01 `DbContext`, `DbSet`, Fluent API ile yapılandırma
- [ ] 09.02 Migration'lar
- [ ] 09.03 İlişkiler: bire bir, bire çok, çoka çok
- [ ] 09.04 İlişkili verinin yüklenmesi: eager, explicit, lazy ve N+1 problemi
- [ ] 09.05 Change tracking ve `AsNoTracking`
- [ ] 09.06 Sorgu çevirisi, projection'lar, split query'ler, ham SQL
- [ ] 09.07 Transaction'lar ve iyimser eşzamanlılık (optimistic concurrency)
- [ ] 09.08 Performans: `ExecuteUpdate` / `ExecuteDelete`, compiled query'ler, DbContext pooling
- [ ] 09.09 Global query filter'lar, soft delete, interceptor'lar
- [ ] 09.10 Testcontainers ile entegrasyon testleri

> **Mini proje 2:** Gerçek bir alan için migration'lı ve entegrasyon testli bir veri katmanı.

## Bölüm 10 · Web'in Temelleri
- [ ] 10.01 HTTP: metotlar, durum kodları, header'lar, güvenli ve idempotent metotlar
- [ ] 10.02 REST: kaynak tasarımı, URI'ler, sürümleme stratejileri
- [ ] 10.03 HTTPS / TLS; HTTP/1.1, HTTP/2 ve HTTP/3
- [ ] 10.04 Cookie'ler, oturumlar ve CORS
- [ ] 10.05 DNS, TCP, reverse proxy ve load balancer
- [ ] 10.06 Gerçek zamanlı iletişim: polling, WebSocket, Server-Sent Events

## Bölüm 11 · ASP.NET Core
- [ ] 11.01 Barındırma modeli, Kestrel, `WebApplication`, `Program.cs`
- [ ] 11.02 Middleware pipeline'ı, sıralama, özel middleware
- [ ] 11.03 Routing
- [ ] 11.04 Minimal API'ler ve controller'lar
- [ ] 11.05 Model binding ve doğrulama
- [ ] 11.06 Filter'lar ve endpoint filter'ları
- [ ] 11.07 Hata yönetimi: `IExceptionHandler`, ProblemDetails
- [ ] 11.08 OpenAPI dokümantasyonu
- [ ] 11.09 API sürümleme
- [ ] 11.10 Sayfalama, filtreleme, sıralama
- [ ] 11.11 Dosya yükleme, indirme ve streaming
- [ ] 11.12 `HttpClient`, `IHttpClientFactory`, typed client'lar
- [ ] 11.13 Output caching ve response compression
- [ ] 11.14 Rate limiting
- [ ] 11.15 Health check'ler
- [ ] 11.16 `WebApplicationFactory` ile entegrasyon testleri
- [ ] 11.17 SignalR
- [ ] 11.18 gRPC

> **Mini proje 3:** Mini proje 2'nin üzerine üretim kalitesinde bir Web API.

## Bölüm 12 · Güvenlik
- [ ] 12.01 Kimlik doğrulama (authentication) ve yetkilendirme (authorization)
- [ ] 12.02 Parola hash'leme ve ASP.NET Core Identity
- [ ] 12.03 Cookie tabanlı kimlik doğrulama ve JWT; access ve refresh token'lar
- [ ] 12.04 OAuth 2.0 ve OpenID Connect
- [ ] 12.05 Rol, claim, policy ve kaynak tabanlı yetkilendirme
- [ ] 12.06 OWASP Top 10: injection, XSS, CSRF ve diğerleri
- [ ] 12.07 HTTPS, HSTS ve güvenlik header'ları
- [ ] 12.08 Secret yönetimi ve Data Protection API

## Bölüm 13 · Önbellek, Mesajlaşma ve Dağıtık Sistemler
- [ ] 13.01 Önbellek: bellek içi, dağıtık (Redis), `HybridCache`, cache-aside, geçersiz kılma
- [ ] 13.02 Dayanıklılık: yeniden deneme, zaman aşımı, circuit breaker (`Microsoft.Extensions.Resilience` / Polly)
- [ ] 13.03 Mesaj aracıları: kuyruk ve pub/sub, RabbitMQ; Kafka ve Azure Service Bus'a genel bakış
- [ ] 13.04 Idempotent tüketiciler, outbox ve inbox desenleri
- [ ] 13.05 Nihai tutarlılık (eventual consistency) ve saga'lar
- [ ] 13.06 Arka plan işleri ve zamanlama
- [ ] 13.07 CAP teoremi ve tutarlılık modelleri
- [ ] 13.08 Monolit, modüler monolit, mikroservisler; API gateway (YARP)

## Bölüm 14 · Mimari
- [ ] 14.01 Katmanlı (N-tier) mimari
- [ ] 14.02 Clean / Onion / Hexagonal mimari
- [ ] 14.03 Vertical slice mimarisi
- [ ] 14.04 CQRS
- [ ] 14.05 DDD yapı taşları: entity, value object, aggregate, domain event
- [ ] 14.06 Stratejik DDD: bounded context
- [ ] 14.07 Mimari karar kayıtları (ADR)

## Bölüm 15 · DevOps, Bulut ve Gözlemlenebilirlik
- [ ] 15.01 Linux ve kabuk temelleri
- [ ] 15.02 Docker: image'lar, çok aşamalı Dockerfile, volume'lar, ağ
- [ ] 15.03 Docker Compose
- [ ] 15.04 CI/CD pipeline'ları ve ortamlar
- [ ] 15.05 Gözlemlenebilirlik: OpenTelemetry ile log, metrik ve trace
- [ ] 15.06 .NET Aspire
- [ ] 15.07 Buluta dağıtım (Azure)
- [ ] 15.08 Kubernetes kavramları
- [ ] 15.09 Twelve-factor uygulamalar

## Bölüm 16 · Bilgisayar Bilimi Temelleri ve Mülakat Hazırlığı
- [ ] 16.01 Big-O ve temel veri yapıları
- [ ] 16.02 Temel algoritmalar: sıralama, arama, BFS / DFS, iki işaretçi, hashing
- [ ] 16.03 Sistem tasarımına giriş: ölçekleme, replikasyon, sharding, önbellek, kuyruklar
- [ ] 16.04 Deneme mülakatları: teknik ve davranışsal

> Algoritma pratiği tüm yol haritası boyunca devam eder: her hafta birkaç problem.

## Bölüm 17 · Bitirme Projesi
- [ ] 17.01 Problem tanımı ve ADR'ler
- [ ] 17.02 Geliştirme: testli, konteynerli, gözlemlenebilir ve güvenli
- [ ] 17.03 CI/CD ve dağıtım
- [ ] 17.04 Mimari diyagramı, kararlar ve demo içeren README

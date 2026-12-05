# Devir Notu

> Yeni bir AI oturumunun kaldığımız yerden devam etmesi için tek kaynak.
> Her oturumun sonunda **tamamen** yeniden yazılır ve bir sayfayı geçmez.
> Repoda yeri: `docs/ai/DEVIR_NOTU.md`

**Son güncelleme:** 2026-12-05 · **Oturum:** #1
**Mevcut konu:** 00.01 — The .NET ecosystem (devam ediyor)
**İlerleme:** 0 / 158 konu · Son commit: `docs(ai): update handoff note after repo setup` (bu dosya)

---

## 1. Profil ve ortam
- Temel düzeyde C# biliyorum. Haftada 21 saat. Hedef: .NET backend developer olarak işe girmek.
- Windows 10 22H2 (`10.0.19045`), VS Code, PowerShell. Repo: `C:\dev\dotnet-a-to-z` → github.com/enesozmus/dotnet-a-to-z
- **SDK'lar:** `10.0.404` (repo `global.json` ile buna sabit) ve `8.0.416`.
- **Runtime'lar:** `10.0.15` ve `8.0.22` (NETCore.App, AspNetCore.App, WindowsDesktop.App).
- **.NET 8 kaldırılmayacak:** Güncellenmeyecek bir `net8.0` projem var, 8 runtime'ı onun için kalmalı.

## 2. Son oturumda ne oldu

**.NET 10 kurulumu ve `dotnet --info`**
- .NET 10 SDK'yı `winget` ile kurdum. SDK'lar yan yana durur, 8 ile çakışmaz; yeni SDK eski hedefleri derler ama uygulama hedeflediği runtime'da çalışır.
- `dotnet --info` çıktısını okudum: SDK sürüm numarası (`10.0.404` = .NET 10, feature band 4, yama 04), üç shared framework (NETCore, AspNetCore, WindowsDesktop), host, RID ve workload kavramları.

**Repo kurulumu (her adımın sonunda commit)**
1. `3edd99f` `chore(00): add gitignore and gitattributes` — `.gitignore` derleme çıktılarını Git'in dışında tutar; `.gitattributes` Windows ve Linux satır sonlarını normalize eder.
2. Dal adı `master` geldiği için `git branch -m master main` ile düzelttim ve `init.defaultBranch main` ayarladım; yeni depolar artık `main` ile başlar.
3. GitHub'da boş repo açıp `git remote add origin` + `git push -u origin main` ile bağladım. `-u` yerel dalı uzaktakine bağlar; sonrasında yalnızca `git push` yeter.
4. `8c5a426` `chore(00): pin .NET SDK and add solution` — `global.json` repoda hep .NET 10 SDK'sının kullanılmasını sağlar (`latestFeature`: daha yeni 10.0 yamaları kabul, 11'e geçiş yok). `.slnx` .NET 10'un yeni XML solution biçimi.
5. `7b5e39f` `chore(00): add shared build settings and editorconfig` — `Directory.Build.props` tüm projelere Nullable, ImplicitUsings, TreatWarningsAsErrors ve AnalysisLevel=latest uygular; `.editorconfig` kod stilini tanımlar.
6. Commit'e Türkçe açıklama bloğu `</Project>`'ten sonra girmişti. Kısa İngilizce yorumlarla düzeltip `git commit --amend --no-edit` ve `git push --force-with-lease` ile son commit'i yeniden yazdım. `--force-with-lease` yalnızca uzakta başkasının değişikliği yoksa ezer; paylaşılan dallarda geçmiş yeniden yazılmaz.
7. `72f5324` `docs: add roadmap, mentor prompt and handoff note` — yol haritası köke, AI dokümanları `docs/ai/` altına. `README.md`'yi bu commit'e katmadım: commit'e yalnızca `git add` ile seçilen dosyalar girer (staging area).
8. `1e72b42` `docs: add project readme` — reponun vitrini: amaç, ilerleme tablosu, çalışma yöntemi, AI kullanımı hakkında şeffaflık notu.

**Dersler**
- `code dosya` komutu kaydetmeyi beklemez; commit'ten önce `git diff` ile değişikliği kontrol et.
- `LF will be replaced by CRLF` uyarısı hata değil: `.gitattributes` sayesinde depo LF saklar, Windows'taki çalışma kopyası CRLF kullanır.
- `git log` çıktısındaki `(HEAD -> main, origin/main)`: yerel ve GitHub'daki dal aynı commit'te, gönderilmemiş iş yok.
- Kod ve yapılandırma dosyalarında yorumlar İngilizce ve ilgili satırın üstünde; uzun Türkçe açıklamalar konu README'lerine.
- İlk `dotnet` komutu ASP.NET Core HTTPS geliştirme sertifikasını oluşturdu; `dotnet dev-certs https --trust` Modül 11'e kaldı.

## 3. Yarım kalan iş
- GitHub'da repo **About** bölümüne açıklama ve konu etiketleri ekle: `dotnet`, `csharp`, `aspnetcore`, `backend`, `learning-journey`.
- VS Code'da **Insert Final Newline** ayarını aç. `Directory.Build.props` sonunda satır sonu yok; bir sonraki değişiklikte düzelecek.
- PowerShell'i bundan sonra yönetici olmadan aç. "detected dubious ownership" hatası çıkarsa sebebi klasörün yönetici olarak oluşturulması.
- 00.01 için konu README'si ve pekiştirme soruları henüz yapılmadı.

## 4. Zayıf noktalar / sonra dönülecekler
- (henüz yok)

## 5. Tekrar kuyruğu
_Oturum başında 3 soru sorulur. Aralık: sonraki oturum → 1 hafta → 1 ay → çıkar. Yanlış cevap başa döner._

| Konu | Soru | Aralık | Sıradaki |
|------|------|--------|----------|
| 00.01 | `global.json` olmayan bir klasörde `net8.0` projesini derleyip çalıştırırsam hangi SDK derler, uygulama hangi runtime'da çalışır? | sonraki oturum | oturum #2 |
| 00.01 | 8 SDK'sı `net10.0` hedefleyen projeyi neden derleyemez? Hangi hatayı verir? | sonraki oturum | oturum #2 |
| 00.01 | .NET 8'i kaldırırsam `net8.0` uygulamam ne olur? İki çözümü nedir? | sonraki oturum | oturum #2 |
| 00.06 | `global.json`'daki `rollForward: latestFeature` ne yapar? | sonraki oturum | oturum #2 |
| 00.05 | `--force` ile `--force-with-lease` farkı nedir? Geçmişi yeniden yazmak ne zaman kabul edilmez? | sonraki oturum | oturum #2 |
| 00.05 | `.gitattributes`'taki `* text=auto` ne yapar? `LF will be replaced by CRLF` uyarısı neden çıkar? | sonraki oturum | oturum #2 |

## 6. Kararlar
| Tarih | Karar | Neden |
|-------|-------|-------|
| 2026-12-05 | Hedef sürüm .NET 10 (LTS); `global.json`: `10.0.404`, `latestFeature` | Herkes aynı ana SDK ile derler; yamalar otomatik kullanılır |
| 2026-12-05 | .NET 8 makinede kalır | Eski bir proje `net8.0` ile çalışmaya devam etmeli |
| 2026-12-05 | Anlatım ve konu README'leri Türkçe; kod, yapılandırma, commit'ler ve ana README İngilizce | Ana dilde derin öğrenme; repo dışarıdan da okunabilir |
| 2026-12-05 | Konu akışı: anlatım → alıştırma → inceleme → pekiştirme → konu README'si → commit | Her konu hem pekişir hem repoda özenli bir iz bırakır |
| 2026-12-05 | Pekiştirme: oturum başı tekrar, modül sonu mülakat, mini projeler, deneme mülakatları; kapı yok | Kalıcı öğrenme, ilerlemeyi yavaşlatmadan |
| 2026-12-05 | Commit biçimi: Conventional Commits, kapsam = modül no | Okunabilir ve tutarlı geçmiş |
| 2026-12-05 | Commit, her mantıksal adım bittiği anda atılır; toplu commit yok | Geçmiş işin gerçek sırasını yansıtmalı. İlk deneme bu yüzden silinip baştan kuruldu |
| 2026-12-05 | CI iş akışı 00.07'de, ilk proje eklendikten sonra | Boş solution'da CI anlamsız |

## 7. Sonraki oturum — ilk adımlar
1. Tekrar kuyruğundan 3 soru.
2. 00.01'i bitir: konu README'si (`modules/00-tooling/01-dotnet-ecosystem/README.md`), pekiştirme, commit.
3. 00.02: C# → IL → JIT; ilk konsol uygulamasını oluşturup IL'ini inceleme.

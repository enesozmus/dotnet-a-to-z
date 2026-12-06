# Devir Notu

> Yeni bir AI oturumunun kaldığımız yerden devam etmesi için tek kaynak.
> Her oturumun sonunda **tamamen** yeniden yazılır.
> Repoda yeri: `docs/ai/DEVIR_NOTU.md`

**Son güncelleme:** 2026-12-05 · **Oturum:** #1
**Mevcut ders:** 00.01 — Bir program nasıl çalışır? (başlanmadı)
**İlerleme:** 0 / 169 ders · Son commit: `docs(ai): make lesson notes the core of the learning flow` (bu dosya)

---

## 1. Profil ve ortam
- Temel düzeyde C# biliyorum. Haftada 21 saat. Hedef: .NET backend developer olarak işe girmek.
- Windows 10 22H2 (`10.0.19045`), VS Code, PowerShell. Repo: `C:\dev\dotnet-a-to-z` → github.com/enesozmus/dotnet-a-to-z
- SDK'lar: `10.0.404` (repo `global.json` ile buna sabit) ve `8.0.416`. Runtime'lar: `10.0.15` ve `8.0.22`.
- **.NET 8 kaldırılmayacak:** Güncellenmeyecek bir `net8.0` projem var.

## 2. Çalışma sistemi (özet)
- Asıl ürün: her ders için mini blog tadında, Türkçe bir ders notu.
- Ders adım adım işlenir (her mesajda tek adım, edilgen dil, adım sonunda tek soru) → uygulama derslerinde kod ve alıştırma → 3 pekiştirme sorusu → **AI not taslağını yazar, ben düzenlerim** → tek commit.
- Bölüm 00 alt başlıklarıyla ayrıntılı; diğer bölümlerin alt başlıkları sırası gelince eklenecek.

## 3. Son oturumda ne oldu
- .NET 10 SDK kuruldu, `dotnet --info` okundu.
- Repo sıfırdan, her adımın sonunda commit atılarak kuruldu: gitignore/gitattributes → SDK sabitleme ve solution → ortak derleme ayarları → roadmap ve AI dokümanları → README.
- 00.01'e başlandı ama ilerledikçe sistemin beklentimi karşılamadığı görüldü: konular yüzeysel ve madde madde işleniyordu, notlar ikinci plandaydı. Sistem yeniden kuruldu: ders notları merkeze alındı, Bölüm 00 19 derse ve ayrıntılı alt başlıklara bölündü, anlatımda edilgen dil kuralı getirildi.

## 4. Derslerde kullanılacak malzeme
_Oturumlarda yaşanan, ilgili dersin notunda örnek olarak kullanılacak gerçek deneyimler._
- **00.09 SDK ve runtime:** `dotnet --info` çıktım (iki SDK, iki runtime, üç shared framework); 8 SDK'sının `net10.0` derleyememesi (`NETSDK1045`); .NET 8'i neden kaldırmadığım; `global.json` ve `rollForward: latestFeature`; `Hello.runtimeconfig.json` deneyi (henüz yapılmadı).
- **00.02 / 00.04 / 00.05:** Sohbette Android–iOS benzetmesi, katman şeması ve üç çalıştırma modeli tablosu kullanıldı. Cevaplanmamış soru: "Windows için derlenmiş bir Go programı Linux'ta çalışmazken `Hello.dll` neden `dotnet Hello.dll` ile çalışır?"
- **00.17 Git:** `master` → `main` düzeltmesi ve `init.defaultBranch`; `code` komutunun kaydetmeyi beklememesi ve `git diff` ile kontrol; `--amend` + `--force-with-lease`; LF/CRLF uyarısı ve `.gitattributes`; staging area ile seçici commit; toplu commit hatası yüzünden reponun baştan kurulması.
- **00.18 Repo kurulumu:** `Directory.Build.props`'a Türkçe açıklamanın `</Project>`'ten sonra eklenmesi ve İngilizce satır içi yorumlarla düzeltilmesi.

## 5. Yarım kalan iş
- GitHub'da repo **About** bölümüne açıklama ve etiketler: `dotnet`, `csharp`, `aspnetcore`, `backend`, `learning-journey`.
- VS Code'da **Insert Final Newline** ayarını aç (`Directory.Build.props` sonunda satır sonu yok).
- PowerShell'i yönetici olmadan aç; "detected dubious ownership" çıkarsa sebebi klasörün yönetici olarak oluşturulması.

## 6. Tekrar kuyruğu
_Oturum başında 3 soru sorulur. Aralık: sonraki oturum → 1 hafta → 1 ay → çıkar. Yanlış cevap başa döner. Yalnızca işlenmiş konulardan soru eklenir._

| Ders | Soru | Aralık | Sıradaki |
|------|------|--------|----------|
| 00.17 | `--force` ile `--force-with-lease` farkı nedir? Geçmişi yeniden yazmak ne zaman kabul edilmez? | sonraki oturum | oturum #2 |
| 00.17 | `.gitattributes`'taki `* text=auto` ne yapar? `LF will be replaced by CRLF` uyarısı neden çıkar? | sonraki oturum | oturum #2 |
| 00.17 | `git add` ile staging area'ya eklenmeyen bir dosya commit'e girer mi? | sonraki oturum | oturum #2 |

## 7. Kararlar
| Tarih | Karar | Neden |
|-------|-------|-------|
| 2026-12-05 | Hedef sürüm .NET 10 (LTS); `global.json`: `10.0.404`, `latestFeature` | Herkes aynı ana SDK ile derler |
| 2026-12-05 | .NET 8 makinede kalır | Eski bir `net8.0` projesi çalışmaya devam etmeli |
| 2026-12-05 | Ders notları asıl ürün; AI taslak yazar, ben düzenlerim | Çalışmanın en önemli tarafı notlar |
| 2026-12-05 | Her mesajda tek adım, adım sonunda tek soru; anlatım ve notlarda edilgen dil | Konular yüzeysel ve madde madde geçince öğrenilmiş hissedilmedi |
| 2026-12-05 | Bölüm 00 şimdi ayrıntılı (19 ders); diğer bölümlerin alt başlıkları sırası gelince | Acele yok, temel sağlam atılmalı |
| 2026-12-05 | Kod derse göre: kavram derslerinde yalnızca not, uygulama derslerinde not + kod + alıştırma | Her derse yapay alıştırma eklenmesin |
| 2026-12-05 | Ders notları ve `ROADMAP.md` Türkçe; kod, klasör adları, commit'ler ve ana README İngilizce | Ana dilde derin öğrenme; repo dışarıdan da okunabilir |
| 2026-12-05 | Commit: Conventional Commits, kapsam = ders no; iş bittiği anda commit, toplu commit yok | Geçmiş işin gerçek sırasını yansıtmalı |
| 2026-12-05 | CI 00.19'da, ilk proje eklendikten sonra | Boş solution'da CI anlamsız |

## 8. Sonraki adımlar
1. Tekrar kuyruğundan 3 soru.
2. **00.01 — Bir program nasıl çalışır?** dersine baştan, adım adım başla: kaynak kod, makine kodu ve işlemci → derleyici ve yorumlayıcı → derleme zamanı ve çalışma zamanı → işletim sisteminin rolü.

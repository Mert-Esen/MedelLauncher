# MedelLauncher

Minecraft: Java Edition için Windows launcher'ı. Şu an **açık beta**.

- Cam görünümlü, hareketli arayüz
- 1.7.10 ve sonrası tüm sürümler; Vanilla, Fabric ve Quilt profilleri
- Modrinth'ten mod, mod paketi, kaynak paketi, veri paketi ve shader arama ve kurma
- Onar, tüm modları kapat, son çalışan düzene dön
- Microsoft hesabıyla güvenli giriş; oyunu satın almış bir hesap gerekir

## İndir
Son sürüm: [Releases](../../releases) sayfasından `MedelLauncher-Beta-...-setup.exe` dosyasını indir.

Kurulum dosyası henüz dijital imzalı değil. Çalıştırmadan önce aşağıdaki tarama sonucunu inceleyin ve dosyanın SHA-256 değerini doğrulayın.

## v0.3.1 güvenlik taraması ve testler

**20 Aralık 2026 · [VirusTotal raporu](https://www.virustotal.com/gui/file/7c8f52a41b43523a4cead51e159bfef795507fa51063753cff9823afb33744e1) · 1/64**

Trapmine, `MedelLauncher-Beta-0.3.1-setup.exe` dosyasını `Suspicious.low.ml.score` olarak işaretledi. Diğer 63 motor tespit bildirmedi. Uyarının nedeni henüz doğrulanmadı. Tarama sonuçları zamanla değişebilir.

[SHA-256 dosyasını indir](https://github.com/Mert-Esen/MedelLauncher/releases/download/v0.3.1/SHA256SUMS.txt) · [Sürüm notları](https://github.com/Mert-Esen/MedelLauncher/releases/tag/v0.3.1)

| Sürüm kontrolleri | Kayıtlı sonuç |
| --- | --- |
| Microsoft Defender | Tehdit tespit edilmedi |
| Rust | 663 başarılı, 0 başarısız, 3 atlandı |
| Arayüz (Vitest) | 467/467 başarılı |
| Yayın denetimi | 22/22 test başarılı |
| Minecraft 1.21.4 | Vanilla, Fabric ve NeoForge üzerinde MC Hub açık ve kapalı olarak 6/6 senaryo başarılı |

Oyun testleri ikinci bir bilgisayarda elle yapıldı ve geliştiricinin beyanıyla kaydedildi. Bu testler işlevselliği ölçer, dosyanın güvenli olduğunu garanti etmez.

Bu depo yalnızca kurulum dosyalarını yayınlar; kaynak kod burada değildir.

---

Resmî bir Minecraft ürünü değildir; Mojang veya Microsoft tarafından onaylanmamıştır ve onlarla bağlantılı değildir.
Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.

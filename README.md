<p align="center">
  <img src="media/banner.png" alt="Displit — Yalnızca Discord için izole yerel bağlantı aracı" width="100%" />
</p>

<br />

<p align="center">
  <a href="https://github.com/YunusBerkUysal/Displit/releases/latest/download/Displit-Windows-Setup.exe">
    <img src="https://img.shields.io/badge/Windows%2010%20%2F%2011%20%C4%B0ndir-2.2%20MB%20Setup-F05A28?style=for-the-badge&logo=windows11&logoColor=F3F2EE" alt="Windows için Displit İndir" height="44" />
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/YunusBerkUysal/Displit/releases/latest/download/Displit-macOS-Universal.dmg">
    <img src="https://img.shields.io/badge/macOS%20%C4%B0ndir-Apple%20Silicon%20%26%20Intel-242429?style=for-the-badge&logo=apple&logoColor=F3F2EE" alt="macOS için Displit İndir" height="44" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/YunusBerkUysal/Displit/releases/latest">Tüm Sürümler & Değişiklik Notları</a>
  &nbsp;·&nbsp;
  <sub>Ücretsiz · Reklamsız · Kayıt Gerektirmez · <b>yuVem</b></sub>
</p>

---

## Neden Displit?

Çoğu kişi Discord'a girebilmek için VPN açıyor; sonuç: oyunlarda yükselen ping, bankaların/e-Devlet'in hata vermesi ve arka planda çalışan ağır programlar. **Displit bunu kökünden çözer.**

| | |
| :--- | :--- |
| **🎯 Yalnızca Discord'a Dokunur**<br>İnternet trafiğinizin geri kalanı olduğu gibi kalır. Bankacılık, e-Devlet, YouTube, Steam ve oyunlarınız sıfır etkilenme ile çalışır. | **⚡ VPN Değil, Ping Artışı Yok**<br>Verinizi uzak sunuculara taşımaz; doğrudan kendi bilgisayarınızda anlık yerel bağlantı kurar. Sesli sohbet ve oyun pinginiz değişmez. |
| **🧹 Sıfır İz Bırakır**<br>Sistem DNS ayarlarınıza ve `hosts` dosyanıza dokunmaz. Discord'u veya Displit'i kapattığınızda geçici yönlendirme otomatik olarak kalkar. | **🪶 Tüy Gibi Hafif & Kendini Günceller**<br>Sadece ~2 MB kurulum boyutu, sistem tepsisinden tek tıkla başlat/durdur penceresi ve uygulama içinden tek tıkla güncelleme. |

---

## 3 Adımda Başlayın

### 🪟 Windows 10 / 11
1. Yukarıdaki **Windows İndir** butonuna basıp **`Displit-Windows-Setup.exe`** dosyasını indirin ve kurun.
2. **Displit**'i açın — bilgisayarınızdaki Discord kurulumunu (hangi diskte olursa olsun) otomatik olarak bulur.
3. Ortadaki **Başlat** düğmesine basın, tek seferlik Windows iznini onaylayın. Discord otomatik açılır.

> 💡 **İpucu:** Sağ alttaki sistem tepsisinde Displit simgesine **tek tıklayarak** hızlı Başlat/Durdur penceresini, **çift tıklayarak** tam ekranı açabilirsiniz.

### 🍎 macOS (Apple Silicon M1–M4 & Intel)
1. Yukarıdaki **macOS İndir** butonuna basıp **`Displit-macOS-Universal.dmg`** dosyasını indirin.
2. Açılan pencerede **Displit** simgesini **Uygulamalar (Applications)** klasörüne sürükleyin.
3. İlk açılışta macOS güvenlik uyarısı çıkarsa uygulamaya **Sağ Tık → Aç** (veya *Sistem Ayarları → Gizlilik ve Güvenlik → Yine de Aç*) diyerek başlatın.

---

## Sıkça Sorulan Sorular

<details>
<summary><b>Oyunlarım, bankacılık uygulamalarım veya e-Devlet etkilenir mi?</b></summary>
<br />
Hayır. Displit yalnızca Discord alan adlarını işler. Bunun dışındaki tüm web siteleri ve oyunlar normal internet bağlantınız üzerinden doğrudan çalışmaya devam eder.
</details>

<details>
<summary><b>Başlatırken neden yönetici izni istiyor?</b></summary>
<br />
İşletim sistemine <i>"yalnızca Discord adreslerini Displit üzerinden geçir"</i> kuralını geçici olarak tanımlayabilmek için gerekir. Displit'in kendisi ve Discord normal kullanıcı yetkisinde çalışır; bağlantıyı durdurduğunuzda veya uygulama kapandığında kural anında otomatik olarak silinir.
</details>

<details>
<summary><b>İnternet sağlayıcıma göre ayar yapmam gerekiyor mu?</b></summary>
<br />
Hayır. Displit bağlantıyı ilk çalıştırmada internet sağlayıcınıza göre arka planda otomatik olarak optimize eder; sizin teknik bir ayar yapmanıza gerek yoktur.
</details>

<details>
<summary><b>Yeni sürüm çıktığında nasıl güncellerim?</b></summary>
<br />
Yeni sürüm yayınlandığında Displit'in sağ üst köşesinde belirgin bir güncelleme bildirimi çıkar. Tek tıkla uygulama içinden indirip kurabilirsiniz; kurulum bitince otomatik yeniden başlar.
</details>

---

<details>
<summary><sub>Gelişmiş: Bütünlük Doğrulaması (SHA-256) ve Teknik Notlar</sub></summary>

<br />

- Displit tamamen native **Rust + Tauri v2** mimarisiyle geliştirilmiştir; dış çalışma zamanı (Node.js vb.) barındırmaz.
- Windows'ta sistem genel DNS ayarları yerine yalnızca Discord alan adları için geçici **NRPT** kuralı, macOS'ta yerleşik **`/etc/resolver/`** mekanizması kullanılır.
- Uygulama içi güncellemeler **Ed25519** dijital imzası doğrulanmadan kurulmaz.
- İndirdiğiniz dosyanın özetini sürüm sayfasındaki `SHA256SUMS.txt` dosyasıyla karşılaştırabilirsiniz:

```powershell
# Windows (PowerShell)
Get-FileHash .\Displit-Windows-Setup.exe -Algorithm SHA256
```

```bash
# macOS (Terminal)
shasum -a 256 Displit-macOS-Universal.dmg
```

</details>

<br />

<p align="center">
  <sub>© 2026 <b>yuVem</b> · Displit</sub>
</p>
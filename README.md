# Displit

**Yalnızca Discord için izole yerel bağlantı aracı** — *by yuVem*

Bu depo, Displit'in resmi ve kriptografik olarak imzalanmış (Ed25519) masaüstü sürümlerini dağıtmak ve uygulama içi otomatik güncellemeleri sağlamak için kullanılır.

## İndirme

En güncel sürümü [**Releases**](https://github.com/YunusBerkUysal/displit-releases/releases/latest) sayfasından indirebilirsiniz.

- **Windows 10/11 (x64):** `Displit_x.y.z_x64-setup.exe`
- **macOS 11+ (Apple Silicon + Intel Universal):** `Displit_x.y.z_universal.dmg`

## Güvenlik ve İzolasyon İlkeleri

- **VPN kullanmaz:** Sistem genelindeki internet trafiğine dokunmaz.
- **Sistem DNS / `hosts` değiştirmez:** Yalnızca Discord alan adları için geçici ve izole bir kural oluşturur (Windows: native NRPT, macOS: `/etc/resolver/`); kapandığında kuralı otomatik olarak kaldırır.
- **Diğer sitelere dokunmaz:** Bankacılık, e-Devlet ve diğer tüm uygulamalar normal internet bağlantınızdan çalışmaya devam eder.
- **İmzalı Güncelleme:** Uygulama içi güncellemeler Ed25519 dijital imzasıyla doğrulanır.

## Bütünlük Doğrulaması (SHA-256)

İndirdiğiniz dosyanın özetini sürüm sayfasındaki `SHA256SUMS.txt` ile karşılaştırabilirsiniz:

```powershell
# Windows (PowerShell)
Get-FileHash .\Displit_2.0.1_x64-setup.exe -Algorithm SHA256
```

```bash
# macOS (Terminal)
shasum -a 256 Displit_2.0.1_universal.dmg
```
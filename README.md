# Displit

**Yalnızca Discord için izole yerel bağlantı aracı.**

Bu depo, Displit'in resmi ve kriptografik olarak imzalanmış (Ed25519) masaüstü sürümlerini dağıtmak ve uygulama içi otomatik güncellemeleri sağlamak için kullanılır.

## İndirme

En güncel sürümü [**Releases**](https://github.com/YunusBerkUysal/displit-releases/releases/latest) sayfasından indirebilirsiniz.

- **Windows 10/11 (x64):** Displit_x.y.z_x64-setup.exe
- **macOS (Apple Silicon + Intel):** Yakında (Faz 5)

## Güvenlik ve İzolasyon İlkeleri

- **VPN kullanmaz:** Sistem genelindeki internet trafiğine dokunmaz.
- **Sistem DNS / hosts değiştirmez:** Yalnızca Discord alan adları için geçici ve izole bir kural oluşturur; kapandığında kuralı otomatik olarak kaldırır.
- **Diğer sitelere dokunmaz:** Bankacılık, e-Devlet ve diğer tüm uygulamalar normal internet bağlantınızdan çalışmaya devam eder.
- **İmzalı Güncelleme:** Tüm uygulama içi güncellemeler Ed25519 dijital imzasıyla doğrulanır.

## Bütünlük Doğrulaması (SHA-256)

Windows PowerShell üzerinden indirdiğiniz dosyanın özetini doğrulayabilirsiniz:

```powershell
Get-FileHash .\Displit_2.0.0_x64-setup.exe -Algorithm SHA256
```

Çıktıyı sürüm sayfasındaki SHA256SUMS.txt dosyasıyla karşılaştırın.
**Teslim tarihi:** 
**Teslim şekli:** Proje klasörü (`bin` ve `obj` silinmiş, `kutuphane.db` dahil, .zip) + her adımın ekran görüntüsü (PDF)

> [!info] Adım adım
> Bu ödev 6.10, 6.11 ve 6.12'de öğrendiklerinizi tek bir projede birleştirir. Adımları sırayla yapın; her adımın sonunda projenin çalıştığını kontrol edip ekran görüntüsü alın.

## Görev
EF Core ve SQLite kullanan bir **kütüphane** MVC uygulaması geliştirin: kitapları listeleyin, detayını gösterin, yeni kitap ekleyin, düzenleyin ve silin.

## İstenenler
**Adım 1 – Kurulum** ([[6.10 EF Core Kurulumu Model ve Migration|6.10 EF Core Kurulumu Model ve Migration]])
1. Yeni bir kütüphane MVC projesi oluşturun: `dotnet new mvc -f net8.0 -o KutuphaneWeb`.
2. EF Core SQLite ve Design paketlerini **8.0.0** sürümüyle kurun.
3. `Models/KutuphaneDbContext.cs` dosyasını oluşturun (veritabanı: `kutuphane.db`).
4. `Program.cs` dosyasına `using` ve servis kaydını ekleyin. Projenin hatasız çalıştığını `dotnet run` ile doğrulayın.

**Adım 2 – Model ve migration**
5. `Models/Kitap.cs` dosyasını oluşturun: `Id`, `Baslik`, `YazarAdi`, `OlusturulmaTarihi` (DateTime).
6. `KutuphaneDbContext`'e `DbSet<Kitap> Kitaplar` ekleyin.
7. `dotnet ef migrations add IlkMigration` ve `dotnet ef database update` komutlarını çalıştırın.
8. DB Browser for SQLite ile `Kitaplar` tablosunun oluştuğunu doğrulayın.

**Adım 3 – Listeleme ve detay** ([[6.11 Listeleme ve Detay|6.11 Listeleme ve Detay]])
9. `KitapController` oluşturun ve `KutuphaneDbContext`'i yapıcı ile alın.
10. `Index` action'ı ve View'ı: tüm kitapları tabloda listeleyin.
11. `Detay` action'ı ve View'ı: tek kitabı gösterin; kitap yoksa `NotFound()`.
12. DB Browser ile elle 3 kitap ekleyin. `/Kitap` adresinde listenin, detay bağlantısına tıklanınca detay sayfasının açıldığını doğrulayın.

**Adım 4 – Ekleme** ([[6.12 Ekleme Güncelleme ve Silme|6.12 Ekleme Güncelleme ve Silme]])
13. `Kitap` modeline `[Required]` kurallarını (Başlık ve Yazar Adı) ve Türkçe `Display` adlarını ekleyin.
14. GET ve POST `Ekle` action'larını ve `Ekle` View'ını oluşturun. `OlusturulmaTarihi` formda olmasın; POST action'ında `DateTime.Now` ile verilsin.
15. Formu doldurup kaydedin, listenin güncellendiğini doğrulayın. Formu boş gönderin, hata mesajlarının göründüğünü doğrulayın.

**Adım 5 – Güncelleme**
16. GET ve POST `Duzenle` action'larını oluşturun; olmayan kitapta `NotFound()`.
17. `Duzenle` View'ını oluşturun, `Id` alanını gizli (hidden) olarak ekleyin.
18. `Index` View'ına her kitap için "Düzenle" bağlantısı ekleyin. Bir kitabı düzenleyip kaydedin, değişikliğin listeye yansıdığını doğrulayın.

**Adım 6 – Silme**
19. `KitapController` içine `[HttpPost]` `Sil` action'ını ekleyin.
20. `Index` listesine her kitap için kırmızı **Sil** düğmesini **form + POST** ve `confirm` onayıyla ekleyin.
21. Bir kitabı silerek veritabanından ve listeden gittiğini doğrulayın.

## Değerlendirme
| Kriter | Puan |
|---|---|
| Adım 1: Paketler (doğru sürüm), DbContext, Program.cs | 15 |
| Adım 2: Kitap modeli, migration, tablo | 15 |
| Adım 3: Listeleme ve detay (NotFound dahil) | 15 |
| Adım 4: Doğrulamalı ekleme | 20 |
| Adım 5: Güncelleme (gizli Id, NotFound) | 15 |
| Adım 6: Form + POST ile onaylı silme | 10 |
| Ekran görüntüleri ve düzen | 10 |
| **Toplam** | **100** |

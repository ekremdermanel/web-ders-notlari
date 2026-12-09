**Teslim tarihi:** 
**Teslim şekli:** Bölüm A cevapları (PDF) + Bölüm B ve C için proje klasörü (`bin` ve `obj` silinmiş, .zip)

> [!info] Üç bölüm
> Bölüm A Layout ve statik dosya bilgisini, Bölüm B sınıf ve nesne kullanımını, Bölüm C ise model ile Controller'dan View'a veri göndermeyi ölçer. B ve C aynı projede yapılabilir.

## Görev
Layout ve statik dosyalarla ilgili soruları cevaplayın; ardından ASP.NET Core MVC ile ürünleri ve bir kitabevindeki kitapları listeleyen, her kitabın detayını gösteren bir uygulama hazırlayın.

## İstenenler
**Bölüm A – Layout ve statik dosya yönetimi analiz soruları**
1. ASP.NET Core MVC mimarisinde **Layout (şablon)** dosyası tam olarak ne işe yarar? Projenin hangi klasöründe bulunmalıdır?
2. Layout dosyası içerisinde kullanılan **`@RenderBody()`** komutunun teknik görevi nedir?
3. **`_ViewStart.cshtml`** dosyası projenin hangi klasöründe bulunur ve görevi nedir? Belirli bir sayfa için (örneğin bir kampanya sayfası) nasıl devre dışı bırakılır?
4. Bir web projesinde tek bir Layout dosyası yerine **farklı Layout dosyalarının** (ör. `_AdminLayout`, `_UserLayout`) kullanılmasını gerektiren senaryolar nelerdir? Bir View sayfasının hangi Layout'u kullanacağını elle nasıl belirleriz?
5. MVC projelerinde **wwwroot** klasörünün özel görevi nedir? Bu klasördeki CSS, resim ve JavaScript gibi statik dosyaların tarayıcıda görüntülenebilmesi için **Program.cs** dosyasında hangi ayarın yapılması gerekir?
6. Statik dosya yolları tanımlanırken kullanılan **"/"** sembolü neyi temsil eder?

**Bölüm B – Ürün yönetimi (basit sınıf yapısı)**
Senaryo: Bir teknoloji mağazası için ürünleri listelemeniz gerekiyor.
7. **Model:** `Models` klasörüne `Urun.cs` adında bir sınıf ekleyin. İçinde şu özellikler olsun: `UrunAdi` (string), `Fiyat` (double), `StokAdedi` (int).
8. **Nesne ve liste:** `Index.cshtml` içerisinde 3 farklı ürün nesnesi oluşturun (ör. Telefon, Bilgisayar, Kulaklık) ve bunları bir `List<Urun>` içine ekleyin.
9. **Görünüm:** `foreach` döngüsü ile ürünleri ekrana yazdırın. Ürünün stok adedi 0 ise yanına kırmızı bir yazıyla **"Stokta Yok"** yazdırın. Ürünün fiyatı 200 TL veya üstü ise **"Ücretsiz Kargo"** simgesi gösterin.

**Bölüm C – Kitabevi**
10. **Model:** `Kitap` adında bir sınıf oluşturun. İçinde `Id`, `Ad`, `Yazar` ve `Fiyat` özelliklerini (property) tanımlayın.
11. **Controller:** `KitapController` adında bir controller oluşturun.
    - Sınıf içerisinde **static** bir kitap listesi oluşturup içine örnek veriler (en az 4 kitap) ekleyin.
    - `Index` action'ı ile tüm listeyi sayfaya gönderin.
    - `Detay` action'ı ile dışarıdan bir `id` parametresi alarak listeden o id'ye ait kitabı bulun ve sayfaya gönderin. Kitap bulunamazsa `NotFound()` döndürün.
12. **View:**
    - `Index.cshtml`: Gelen listeyi `@foreach` ile ekrana basın. Her kitabın yanına `/Kitap/Detay/ID` biçiminde bir bağlantı ekleyin.
    - `Detay.cshtml`: Yalnızca o kitaba ait bilgileri gösterin; "Listeye dön" bağlantısı olsun.
13. Kitaplar sayfasının bağlantısını Layout menüsüne ekleyin.

## Değerlendirme
| Kriter | Puan |
|---|---|
| Bölüm A: altı sorunun doğru ve açık cevabı | 24 |
| Bölüm B: Urun sınıfı (property'lerle) | 6 |
| Bölüm B: Liste ve foreach ile gösterim | 8 |
| Bölüm B: Stokta Yok / Ücretsiz Kargo koşulları | 7 |
| Bölüm C: Kitap modeli | 8 |
| Bölüm C: Static liste ve Index action'ı | 12 |
| Bölüm C: Detay(id) + FirstOrDefault + NotFound | 15 |
| Bölüm C: Index ve Detay View'ları, bağlantılar | 15 |
| Menü bağlantısı ve projenin hatasız çalışması | 5 |
| **Toplam** | **100** |

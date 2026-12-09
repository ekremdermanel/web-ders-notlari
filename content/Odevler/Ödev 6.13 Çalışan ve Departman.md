**Teslim tarihi:** 
**Teslim şekli:** Proje klasörü (`bin` ve `obj` silinmiş, veritabanı dosyası dahil, .zip) + ekran görüntüleri (PDF)

> [!info] Uydurma veri
> Çalışan adları ve maaşlar için uydurma bilgiler kullanın; tanıdığınız kişilerin gerçek bilgilerini yazmayın.

## Görev
Bir şirketin çalışanlarını departmanlarıyla birlikte tutan, çalışan ekleyip düzenleyen ve çalışanları ada ve departmana göre arayıp filtreleyen bir MVC uygulaması geliştirin.

## İstenenler
**Bölüm A – İlişkili tablolar**
1. Yeni bir MVC projesinde `Calisan` modeli oluşturun (`Id`, `AdSoyad`, `Maas`).
2. `Departman` modeli oluşturun (`Id`, `Ad`).
3. `Calisan` modeline `DepartmanId` ve `Departman` ekleyin. (Gezinme özelliğinin soru işaretiyle yazılması gerektiğini unutmayın: [[6.13 Arama Filtreleme ve İlişkili Tablolar|6.13 Arama Filtreleme ve İlişkili Tablolar]].) `Departman` modeline çalışan listesini ekleyin.
4. `DbContext`'e her iki `DbSet`'i ekleyin (`Models/` klasöründe).
5. Migration oluşturun ve veritabanına uygulayın.
6. DB Browser ile 3 departman ekleyin. (İsteyen `HasData` ile ekleyebilir.)
7. `Ekle` ve `Duzenle` formlarına departman açılır listesi (dropdown) ekleyin.
8. `Index` View'ında her çalışanın yanında departman adını gösterin.

**Bölüm B – Arama ve filtreleme**
9. `Index` action'ına `arama` parametresi ekleyin.
10. `.Where(x => x.AdSoyad.Contains(arama))` ile ad soyada göre filtreleme yapın.
11. `Index` View'ına arama formu (GET) ekleyin.
12. Aranan kelime form gönderildikten sonra kutuda kalsın.
13. "Temizle" bağlantısı ekleyin; tüm çalışanları tekrar göstersin.
14. `departmanId` parametresi ekleyerek departmana göre filtreleme yapın; seçilen departman açılır listede seçili kalsın.

## Değerlendirme
| Kriter | Puan |
|---|---|
| Calisan ve Departman modelleri, ilişki (nullable doğru) | 15 |
| DbContext, migration ve 3 departman | 10 |
| Ekle formu + departman listesi (doğrulama dahil) | 15 |
| Duzenle formu + departman listesi (NotFound dahil) | 15 |
| Index'te departman adı (`Include`) | 10 |
| Ada göre arama, kutuda kalan kelime, Temizle | 20 |
| Departmana göre filtreleme, seçili kalma | 10 |
| Ekran görüntüleri | 5 |
| **Toplam** | **100** |

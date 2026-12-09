**Teslim tarihi:** 
**Teslim şekli:** Yayındaki sitenin adresi + GitHub deposunun adresi

> [!info] Kişisel site: JavaScript'e ilk adım
> Sitenize ilk kez **davranış** ekliyorsunuz. Bu ödevdeki JavaScript dosyası, sonraki iki ödevde ([[Ödev 5.6 Kişisel Site Tema ve Form Kontrolü|Ödev 5.6 Kişisel Site Tema ve Form Kontrolü]], [[Ödev 5.9 Kişisel Site Mini Uygulama|Ödev 5.9 Kişisel Site Mini Uygulama]]) büyümeye devam edecek.

## Görev
[[Ödev 4.4 Kişisel Site Projelerim Sayfası|Ödev 4.4 Kişisel Site Projelerim Sayfası]]'nda Bootstrap ile geliştirdiğiniz kişisel sitenize, ilgi alanlarınızla ilgili küçük bir **hesaplayıcı** sayfası ekleyin. Hesaplamaları fonksiyonlara bölün, kullanıcı girişini kontrol edin ve sonucu sayfada gösterin.

Hesaplayıcı konusunu kendiniz seçin. Örnekler:
- **Okuma süresi:** sayfa sayısı ve günlük okunan sayfa → kitap kaç günde biter?
- **Oyun/ekran süresi:** günlük süre → haftalık, aylık, yıllık toplam saat
- **Antrenman:** koşulan mesafe ve süre → ortalama hız (km/sa) ve 1 km'deki süre
- **Kulüp etkinliği bütçesi:** kişi sayısı, kişi başı ikram, salon ücreti → toplam ve kişi başı maliyet
- **Proje saat planı:** projenin tahmini saati ve haftalık ayrılan saat → kaç haftada biter?

## İstenenler
1. **Sayfa:** Sitenize `hesaplayici.html` sayfası ekleyin. Sitenin diğer sayfalarıyla aynı menü, altbilgi ve tasarımı kullansın; tüm sayfaların menüsüne bağlantısını ekleyin.
2. **Dosya düzeni:** JavaScript kodu `js/hesaplayici.js` dosyasında olsun ve `<head>` içinde `defer` ile bağlansın ([[5.1 JavaScript'e Giriş|5.1 JavaScript'e Giriş]]). Sayfanın içine `<script>...</script>` ya da `onclick` yazmayın.
3. **Form:** En az **iki sayı alanı** (`<label>`'lı, `type="number"`), bir "Hesapla" düğmesi ve sonucun yazılacağı bir alan. Bootstrap form sınıflarını kullanabilirsiniz ([[4.3 Menü Çubuğu ve Formlar|4.3 Menü Çubuğu ve Formlar]]).
4. **Fonksiyonlar** ([[5.4 Fonksiyonlar|5.4 Fonksiyonlar]]): En az **üç** fonksiyon olsun ve şunların hepsini içersin:
   - değer **döndüren** (`return`) en az bir hesap fonksiyonu,
   - **varsayılan parametreli** en az bir fonksiyon,
   - en az bir **ok fonksiyonu**,
   - düğmeye bağlanan bir `hesapla()` fonksiyonu (alanları okur, diğer fonksiyonları çağırır, sonucu yazar).
5. **Giriş kontrolü** ([[5.3 Karar Yapıları|5.3 Karar Yapıları]]): Boş, sıfır ya da eksi değerlerde hesap yapılmasın; sayfada anlaşılır bir uyarı gösterilsin (`alert` kullanmayın).
6. **Sonuca göre mesaj:** `if / else if` ya da `switch` ile sonuca göre değişen en az üç farklı mesaj (ör. okuma süresi: "Bir haftada bitirirsin" / "Bir ayda bitirirsin" / "Biraz uzun sürecek").
7. **Biçim** ([[5.2 Değişkenler Veri Tipleri ve Operatörler|5.2 Değişkenler Veri Tipleri ve Operatörler]]): Alanlar `Number()` ile sayıya çevrilsin; sonuç şablon dizgisiyle ve gerekiyorsa `toFixed` ile gösterilsin. Değişkenler `let`/`const`, karşılaştırmalar `===` olsun.
8. **Kod düzeni:** Anlamlı, camelCase değişken ve fonksiyon adları; her fonksiyonun üstünde ne yaptığını anlatan bir yorum satırı.
9. **Yayın:** Değişiklikleri GitHub'a gönderin; yayındaki sayfada hesaplayıcı çalışsın ve Console'da **hata olmasın**.
10. Hesaplayıcıya kişisel bilgi (doğum tarihi, adres, telefon) girdirmeyin ve bu bilgileri örnek değer olarak bırakmayın.

## Değerlendirme
| Kriter | Puan |
|---|---|
| Sayfa site tasarımına uygun, menüden ulaşılıyor | 10 |
| Harici JS dosyası, `defer`, satır içi kod yok | 10 |
| Fonksiyonlar: `return`, varsayılan parametre, ok fonksiyonu, `hesapla()` | 25 |
| Giriş kontrolü ve sayfada uyarı | 15 |
| Sonuca göre değişen mesajlar | 10 |
| Doğru hesap, sayıya çevirme, şablon dizgisi ve biçim | 15 |
| Kod düzeni: adlandırma, yorumlar, `let`/`const`, `===` | 5 |
| Yayında çalışıyor, Console'da hata yok | 10 |
| **Toplam** | **100** |

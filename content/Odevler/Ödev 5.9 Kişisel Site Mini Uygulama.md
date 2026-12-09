**Teslim tarihi:** 
**Teslim şekli:** Yayındaki sitenin adresi + GitHub deposunun adresi + kısa açıklama (3–5 cümle: uygulama ne yapar, nasıl kullanılır)

> [!info] Kişisel site: JavaScript bölümünün son adımı
> [[Ödev 5.6 Kişisel Site Tema ve Form Kontrolü|Ödev 5.6 Kişisel Site Tema ve Form Kontrolü]]'nün devamıdır. Bu ödevle siteniz HTML, CSS, Bootstrap ve JavaScript'in tamamını kullanan, yayında çalışan bir **dönem projesine** dönüşür. 6. bölümün ödevleri ayrıdır (ASP.NET Core MVC bilgisayarda çalışır, GitHub Pages'te çalışmaz).

## Görev
Sitenize, 5. bölümde öğrendiklerinizin hepsini kullanan küçük bir **etkileşimli uygulama** ekleyin ve onu [[Ödev 4.4 Kişisel Site Projelerim Sayfası|Ödev 4.4 Kişisel Site Projelerim Sayfası]]'nda bir proje olarak tanıtın.

Uygulamayı aşağıdakilerden seçin ya da kendi fikrinizi önce öğretmeninize onaylatın:

| Seçenek | Kısaca |
|---|---|
| **Süreli bilgi yarışması** | İlgi alanınızla ilgili en az 5 soru; her soruya 15 saniye; sonunda puan |
| **Tepki süresi testi** | Rastgele 2–5 saniye sonra kutu renk değiştirir; kullanıcı ne kadar hızlı tıkladı? En iyi 5 süre listelenir |
| **Kelime yazma yarışı** | Rastgele gelen kelimeyi 30 saniyede olabildiğince çok kez doğru yazma |
| **Hafıza dizisi** | Sırayla yanan kutuları kullanıcı aynı sırayla tıklar; her turda dizi bir uzar |
| **Proje galerisi slaytı** | Projelerinizin görselleri otomatik geçişli slaytta; küçük resimlerle seçim, kategori filtresi |

## İstenenler
1. **Sayfa:** Uygulama `mini.html` sayfasında olsun; site menüsünden ulaşılabilsin, sitenin tasarımı ve tema düğmesi bu sayfada da çalışsın. Kod `js/mini.js` dosyasında olsun.
2. **Dizi** ([[5.7 Diziler|5.7 Diziler]]): Uygulamanın verisi (sorular, kelimeler, resimler, süreler...) en az **5 elemanlı** bir dizide tutulsun. `push`, `includes`, `filter` ya da `map`'ten en az ikisi kullanılsın.
3. **Döngü ve DOM** ([[5.8 Döngüler|5.8 Döngüler]]): Dizideki veriler bir döngüyle (`for`, `for...of` ya da `forEach`) ve `createElement` ile sayfaya basılsın (ör. sonuç listesi, küçük resimler, cevap şıkları).
4. **Zamanlayıcı** ([[5.9 Zamanlayıcılar|5.9 Zamanlayıcılar]]): En az bir `setInterval` ya da `setTimeout` kullanılsın ve gerektiğinde `clearInterval`/`clearTimeout` ile durdurulsun. Başlat düğmesine art arda basmak zamanlayıcıyı **çoğaltmasın**.
5. **Olaylar** ([[5.6 Olaylar|5.6 Olaylar]]): En az **üç farklı** olay türü kullanılsın (ör. `click`, `keydown`, `input`).
6. **Fonksiyonlar ve kararlar:** Kod, her biri tek bir iş yapan fonksiyonlara bölünsün (ör. `soruyuGoster()`, `cevabiKontrolEt()`, `sonucuYaz()`); oyunun durumuna göre `if / else` ile karar verilsin.
7. **Projelerim kartı:** [[Ödev 4.4 Kişisel Site Projelerim Sayfası|Ödev 4.4 Kişisel Site Projelerim Sayfası]]'na bu uygulama için bir Bootstrap kartı ekleyin: başlık, kısa açıklama, ekran görüntüsü ve `mini.html`'e bağlantı.
8. **Altbilgi yılı:** Tüm sayfaların altbilgisindeki telif yılı `new Date().getFullYear()` ile `site.js` tarafından yazılsın.
9. **Yayın:** Site GitHub Pages'te güncel olsun; `mini.html` telefonda da kullanılabilir olsun ([[3.9 Duyarlı Tasarım ve Medya Sorguları|3.9 Duyarlı Tasarım ve Medya Sorguları]]), Console'da hata olmasın.
10. Uygulamada kişisel bilgi istemeyin ve göstermeyin; kullanıcı adı istenecekse takma ad olsun.

## Değerlendirme
| Kriter | Puan |
|---|---|
| Uygulama amaca uygun ve baştan sona çalışıyor | 20 |
| Dizi kullanımı (en az 5 eleman, iki dizi metodu) | 10 |
| Döngü + `createElement` ile sayfaya basma | 15 |
| Zamanlayıcı: doğru başlatma/durdurma, çoğalmıyor | 15 |
| En az üç olay türü | 10 |
| Fonksiyonlara bölünmüş, okunur kod | 10 |
| Projelerim kartı ve altbilgi yılı | 10 |
| Site tasarımıyla uyum, telefonda kullanılabilir, tema çalışıyor | 5 |
| Yayında çalışıyor, Console'da hata yok, açıklama eklenmiş | 5 |
| **Toplam** | **100** |

**Teslim tarihi:** 
**Teslim şekli:** Yayındaki sitenin adresi + GitHub deposunun adresi

> [!info] Kişisel site: etkileşim
> [[Ödev 5.4 Kişisel Site Hesaplayıcı|Ödev 5.4 Kişisel Site Hesaplayıcı]]'nın devamıdır. Bu ödevde sitenin **tüm sayfalarında** çalışan bir tema düğmesi ekleyecek ve [[Ödev 2.9 Kişisel Site HTML Sürümü|Ödev 2.9 Kişisel Site HTML Sürümü]]'nde hazırladığınız iletişim formunu JavaScript ile kontrol edeceksiniz.

## Görev
Sitenize açık/karanlık tema düğmesi ekleyin ve iletişim formunu, HTML doğrulamasına ek olarak JavaScript ile kontrol edip hataları sayfada gösterin.

## İstenenler
1. **Ortak dosya:** Tüm sayfalarda çalışacak kodu `js/site.js` dosyasına yazın ve her sayfanın `<head>`'ine `defer` ile ekleyin. Yalnızca bir sayfaya özel kodlar kendi dosyasında kalsın (ör. `js/hesaplayici.js`, `js/iletisim.js`).
2. **Tema düğmesi** ([[5.6 Olaylar|5.6 Olaylar]]):
   - Her sayfanın menü çubuğunda (`<header>`/`navbar`) aynı yerde bir tema düğmesi olsun.
   - Tıklanınca `document.body.classList.toggle('karanlik')` ile tema değişsin.
   - Düğmenin yazısı temaya göre değişsin ("Karanlık tema" / "Açık tema").
3. **Karanlık tema CSS'i:** `style.css`'e `body.karanlik` kuralları yazın: arka plan, yazı rengi, bağlantı renkleri, kartlar ve form alanları. Karanlık temada tüm yazılar **okunaklı** olsun (açık zemin üzerinde açık yazı kalmasın).
4. **İletişim formu kontrolü** (`iletisim.html` + `js/iletisim.js`):
   - Formun `submit` olayını dinleyin ve `event.preventDefault()` ile sayfanın yenilenmesini durdurun.
   - En az şu **üç kuralı** JavaScript ile kontrol edin:
     - Ad: boşluklar silindikten sonra (`trim()`) en az 3 karakter
     - E-posta: `@` **ve** `.` içermeli (`includes`)
     - Mesaj: en az 20 karakter
   - Hatalı her alanın **altında** kendi hata mesajı görünsün (`<small class="hata">`); `alert` kullanmayın. Alan düzeltilip yeniden gönderildiğinde mesaj silinsin.
   - Tüm kurallar geçerse formu gizleyin ve yerine `Teşekkürler Ada, mesajın alındı.` gibi bir mesaj gösterin. Adı `textContent` ile yazın, `innerHTML` ile **değil** ([[5.5 DOM Elemanları Seçme ve Değiştirme|5.5 DOM Elemanları Seçme ve Değiştirme]]).
   - [[Ödev 2.9 Kişisel Site HTML Sürümü|Ödev 2.9 Kişisel Site HTML Sürümü]]'ndeki HTML doğrulama özellikleri (`required`, `type="email"`...) **kalsın**.
5. **Canlı karakter sayacı:** Mesaj alanının altında yazdıkça güncellenen bir sayaç olsun (`input` olayı), ör. `57 / 500`.
6. **Bir olay daha:** Aşağıdakilerden **en az birini** ekleyin:
   - `keydown`: Escape tuşuyla açık bir menüyü ya da duyuru kutusunu kapatma
   - `mouseover`/`mouseout`: proje kartının üstüne gelince kartta ek bilgi gösterme
   - `change`: bir `<select>` ya da onay kutusuyla sayfadaki bir şeyi değiştirme
7. **Yayın:** Siteyi GitHub Pages'te güncelleyin; tüm sayfalarda Console'da hata olmasın.
8. Formu kendi gerçek bilgilerinizle denemeyin ve ekran görüntüsü alıyorsanız uydurma bilgiler kullanın. Form gerçekte bir yere gönderilmez.

> [!tip] Bootstrap sayfalarında tema
> Bootstrap 5.3 kendi karanlık temasını `<html data-bs-theme="dark">` ile açar. İsterseniz düğmede `document.documentElement.setAttribute('data-bs-theme', karanlikMi ? 'dark' : 'light')` satırını da çalıştırarak Bootstrap bileşenlerinin de koyulaşmasını sağlayabilirsiniz.

## Değerlendirme
| Kriter | Puan |
|---|---|
| Ortak `site.js`, tüm sayfalarda `defer` ile bağlı | 10 |
| Tema düğmesi tüm sayfalarda çalışıyor, yazısı değişiyor | 15 |
| Karanlık tema CSS'i eksiksiz ve okunaklı | 10 |
| `submit` + `preventDefault` | 10 |
| Üç kontrol kuralı doğru çalışıyor | 20 |
| Hata mesajları alanın altında, düzeltilince siliniyor; başarı mesajı `textContent` ile | 15 |
| Canlı karakter sayacı | 10 |
| Ek olay | 5 |
| Yayında çalışıyor, Console'da hata yok | 5 |
| **Toplam** | **100** |

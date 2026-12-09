**Teslim tarihi:** 
**Teslim şekli:** Yayındaki sitenin adresi + üç ekran görüntüsü (375px, 768px, 1200px genişlikte ana sayfa)

> [!info] Kişisel site 6. adım
> [[Ödev 3.7 Kişisel Site Flexbox Menü ve Kartlar|Ödev 3.7 Kişisel Site Flexbox Menü ve Kartlar]]'da düzenini kurduğunuz siteyi **telefonda da düzgün** görünür hâle getiriyorsunuz. Bu ödevle CSS bölümü tamamlanıyor; 4. bölümde siteye Bootstrap ile yeni bir sayfa ekleyeceğiz.

## Görev
Sitenizin CSS'ini mobil öncelikli olarak düzenleyin: telefonda tek sütun ve okunaklı, tablet ve bilgisayarda geniş düzen. Hiçbir sayfada, hiçbir genişlikte yatay kaydırma çıkmasın.

## İstenenler
1. **Viewport:** Tüm sayfalarda viewport `<meta>` etiketi olsun.
2. **Mobil öncelikli:** Temel CSS telefon görünümünü kursun; geniş ekran kuralları `min-width` medya sorgularıyla eklensin. En az **iki** kırılma noktası kullanın (ör. 768px ve 992px). Medya sorguları dosyanın sonunda, küçükten büyüğe sıralı olsun.
3. **Menü:** Telefonda menü sığmıyorsa alt satıra geçsin ya da alt alta dizilsin; bağlantılar parmakla rahat dokunulacak büyüklükte olsun (en az 44px yükseklik önerilir).
4. **Kartlar:** Hobi kartları telefonda tek sütun, geniş ekranda yan yana olsun (Flexbox `flex-wrap` ya da Grid `auto-fit` ile).
5. **Hakkımda:** Resim ve yazı telefonda alt alta, geniş ekranda yan yana olsun.
6. **Esnek medya:** Tüm resimler ve gömülü video (`<iframe>`) ekrana sığsın (`max-width: 100%`).
7. **Tablo:** Tabloyu `overflow-x: auto` olan bir kutuya alın; telefonda yalnızca tablo kaydırılabilsin.
8. **Yazı boyutları:** Başlıklar telefonda daha küçük, geniş ekranda daha büyük olsun (medya sorgusuyla).
9. **Sabit genişlik yok:** `width: 900px` gibi sabit piksel genişlikler yerine `max-width`, `%`, `fr` kullanın.
10. **Test:** DevTools cihaz modunda 375px, 768px ve 1200px'te tüm sayfaları kontrol edin ve ana sayfanın ekran görüntülerini teslim edin. Siteyi gerçek bir telefonda da açın.

## Değerlendirme
| Kriter | Puan |
|---|---|
| Viewport ve mobil öncelikli yapı (`min-width`, en az iki kırılma noktası) | 20 |
| Menü telefonda düzgün ve dokunulabilir | 15 |
| Kartlar ve Hakkımda bölümü genişliğe göre düzen değiştiriyor | 20 |
| Esnek resim ve video | 10 |
| Tablo kaydırma kutusu | 10 |
| Hiçbir genişlikte yatay kaydırma yok; sabit genişlik yok | 15 |
| Üç ekran görüntüsü; CSS doğrulayıcıdan hatasız | 10 |
| **Toplam** | **100** |

**Teslim tarihi:** 
**Teslim şekli:** Yayındaki sitenin adresi (`kullaniciadi.github.io`)

> [!info] Kişisel site 4. adım
> [[Ödev 2.9 Kişisel Site HTML Sürümü|Ödev 2.9 Kişisel Site HTML Sürümü]]'nde HTML yapısı tamamlanan sitenize ilk kez **görünüm** veriyorsunuz. Bu ödevde düzen (yan yana kutular) yok; renk, yazı ve boşluk var.

## Görev
Sitenizin tüm sayfalarını tek bir `style.css` dosyasıyla biçimlendirin: bir renk paleti, okunaklı bir tipografi ve rahat boşluklar.

## İstenenler
1. **Tek stil dosyası:** `style.css` oluşturun ve **tüm sayfalara** (`index`, `hakkimda`, `hobiler`, `iletisim`) `<link>` ile bağlayın. HTML'de satır içi `style="..."` ve `<style>` bloğu **kalmasın** (2.6'da kopyaladığınız tablo kuralı dahil; onu `style.css`'e taşıyın).
2. **Dosya düzeni:** `style.css`'i yorumlarla bölümlere ayırın: `/* Değişkenler */`, `/* Genel */`, `/* Başlık ve menü */`, `/* İçerik */`, `/* Tablo */`, `/* Form */`, `/* Alt bilgi */`.
3. **Renk paleti:** `:root`'ta en az **dört** renk değişkeni tanımlayın (ana, vurgu, zemin, yazı) ve renkleri `var()` ile kullanın. Yazı ile zemin arasında yeterli kontrast olsun.
4. **Tipografi:**
   - Google Fonts'tan en az bir yazı tipi (en fazla iki), yanında genel aile
   - Yazı boyutları `rem` ile; `body` için `line-height` 1.5–1.8 arası
   - Başlıklar (`h1`–`h3`) metinden ayırt edilir boyut ve kalınlıkta
5. **Bağlantılar:** Menü bağlantıları alt çizgisiz; içerikteki bağlantıların `:hover` durumu farklı renkte.
6. **Kutu modeli:**
   - `box-sizing: border-box` başlangıç kuralı ve `body { margin: 0; }`
   - İçerik `max-width` ile sınırlı ve `margin: 0 auto` ile ortalı; dar ekranda kenarlara yapışmasın (`padding`)
   - Header ve footer'a iç boşluk, zemin rengi
   - En az bir yerde `border-radius` ve `box-shadow` (ör. hobiler sayfasındaki `<figure>`'ler kart gibi)
7. **Tablo:** Kenarlıklar (`border-collapse`), hücre iç boşluğu, başlık satırı için zemin rengi ve `:nth-child` ile zebra deseni.
8. **Form:** Alanlara iç boşluk ve yuvarlatılmış kenar; `:focus` için görünür bir çerçeve; `:user-invalid` (ya da `:invalid`) için kırmızı kenarlık; Gönder düğmesine renk ve `:hover`.
9. **Doğrulama:** `style.css`'i **W3C CSS Doğrulayıcı**'dan (jigsaw.w3.org/css-validator) geçirin; HTML sayfaları da hâlâ hatasız olsun.
10. Siteye yeni kişisel bilgi eklemeyin; resimlerde kendi fotoğrafınızı kullanmak zorunda değilsiniz.

## Değerlendirme
| Kriter | Puan |
|---|---|
| Tek `style.css`, tüm sayfalara bağlı; satır içi stil / `<style>` yok | 15 |
| CSS değişkenleri ile renk paleti, yeterli kontrast | 15 |
| Tipografi: Google Fonts, rem, satır aralığı, başlık hiyerarşisi | 15 |
| Kutu modeli: border-box, ortalanmış içerik, boşluklar | 20 |
| Tablo biçimi (kenarlık, başlık, zebra) | 10 |
| Form biçimi ve durumları (focus, invalid, hover) | 15 |
| Düzenli, yorumlarla bölümlenmiş dosya; CSS doğrulayıcıdan hatasız | 10 |
| **Toplam** | **100** |

**Teslim tarihi:** 
**Teslim şekli:** Yayındaki sitenin adresi

> [!info] Kişisel site 3. adım
> HTML bölümünün sonunda sitenizin **tüm HTML yapısı** hazır olacak. 3. bölümde bu yapıya CSS ile görünüm vereceğiz.

## Görev
[[Ödev 2.5 Kişisel Site Hakkımda Sayfası|Ödev 2.5 Kişisel Site Hakkımda Sayfası]]'nda hazırladığınız siteyi anlamsal etiketlerle yeniden düzenleyin; siteye bir **tablo** ve doğrulamalı bir **iletişim formu** ekleyin.

## İstenenler
1. **Anlamsal iskelet:** Tüm sayfalarda `<header>` (site adı + `<nav>` menü), `<main>` ve `<footer>` olsun. Uygun yerlerde `<section>` ve `<article>` kullanın. Yalnızca biçim için gruplama gerekirse `<div>`.
2. **Tablo:** Siteye bir tablo ekleyin (ör. haftalık çalışma planınız, okuduğunuz kitaplar, sevdiğiniz oyunlar). `<caption>`, `<thead>`, `<tbody>` olsun; en az bir `colspan` ya da `rowspan` kullanın.
3. **iletisim.html** sayfası ve menüye bağlantısı. İçinde bir form:
   - Ad (`required`, `minlength`)
   - E-posta (`type="email"`, `required`)
   - Konu (`<select>` ile en az 3 seçenek)
   - Mesaj (`<textarea>`, `required`, `maxlength="500"`)
   - Nasıl ulaştınız? (radio ya da checkbox)
   - Gönder ve Temizle düğmeleri
   - Her alanın `for` ile bağlı bir `<label>`'ı olsun; `action` yazmayın (form aynı sayfaya gönderilir)
4. Formda en az **iki farklı HTML5 input türü** daha kullanın (ör. `date`, `range`, `number`, `url`) ve en az bir `pattern` + `title`.
5. Tüm sayfalar W3C doğrulayıcıdan **hatasız** geçsin.
6. Kişisel bilgi yazmayın; formda varsayılan değer olarak gerçek bilgi bırakmayın.

## Değerlendirme
| Kriter | Puan |
|---|---|
| Anlamsal iskelet (header, nav, main, footer) tüm sayfalarda | 20 |
| section / article'ın yerinde kullanımı | 10 |
| Tablo: caption, thead, tbody, birleştirme | 15 |
| Form alanları ve label'lar | 20 |
| HTML5 input türleri ve doğrulama (required, pattern...) | 15 |
| Menü ve bağlantılar (yeni sayfa dahil) çalışıyor | 10 |
| Doğrulayıcıdan hatasız geçme | 10 |
| **Toplam** | **100** |

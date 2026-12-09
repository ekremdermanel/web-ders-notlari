**Teslim tarihi:** 
**Teslim şekli:** Yayındaki sitenin adresi (`kullaniciadi.github.io`)

> [!info] Kişisel site 5. adım
> [[Ödev 3.5 Kişisel Site Renk ve Yazı Düzeni|Ödev 3.5 Kişisel Site Renk ve Yazı Düzeni]]'nde renk ve yazıları verilen sitenize artık **yerleşim** veriyorsunuz. Aynı `style.css` üzerinde çalışmaya devam edin.

## Görev
Sitenin başlığını ve menüsünü Flexbox ile tek satırda düzenleyin, hobilerinizi kartlar hâlinde yan yana dizin ve footer'ı her sayfada ekranın altına sabitleyin.

## İstenenler
1. **Başlık:** Tüm sayfalarda site adı solda, menü sağda olsun (`justify-content: space-between`, `align-items: center`).
2. **Menü:** Menü maddeleri madde işaretsiz ve yan yana (`display: flex`, `gap`). Bağlantılar düğme gibi görünsün (`padding`, `border-radius`) ve `:hover`'da değişsin.
3. **Aktif sayfa:** Her sayfada menüde o sayfanın bağlantısına `class="aktif"` verin; farklı renkte görünsün.
4. **Hobi kartları:** `hobiler.html`'deki her hobi bir kart olsun (`<article>` ya da `<figure>`). Kartlar bir kapsayıcı içinde `display: flex`, `flex-wrap: wrap`, `gap` ile yan yana dizilsin; her kartın başlangıç genişliği `flex: 1 1 ...` ile verilsin. Kartlardaki resimler kart genişliğini aşmasın.
5. **Hakkımda bölümü:** `hakkimda.html`'de bir resim (ya da simge/avatar) ile tanıtım yazısını Flexbox ile **yan yana** yerleştirin; dikeyde ortalı olsun.
6. **Footer:** İçeriği kısa olan sayfalarda bile footer ekranın altında dursun (`body` flex sütun + `min-height: 100vh` + `main { flex: 1; }`).
7. **İletişim formu:** Form alanlarını Flexbox (`flex-direction: column`, `gap`) ile alt alta düzgün hizalayın; Gönder ve Temizle düğmeleri yan yana olsun.
8. **Position:** Başlığı `position: sticky` ile yapışkan yapın **ya da** bir karta `position: absolute` ile köşe rozeti ekleyin (birini seçin).
9. Sayfa düzeni için `float`, tablo ya da her kutuyu `position: absolute` ile yerleştirme **kullanmayın**.
10. CSS doğrulayıcıdan hatasız geçsin.

## Değerlendirme
| Kriter | Puan |
|---|---|
| Başlık: site adı solda, menü sağda, dikeyde ortalı | 15 |
| Flexbox menü, düğme görünümü, hover | 15 |
| Aktif sayfa vurgusu (tüm sayfalarda doğru) | 10 |
| Hobi kartları: flex-wrap, gap, eşit dağılım, taşmayan resimler | 20 |
| Hakkımda: resim ve yazı yan yana | 10 |
| Footer'ın altta durması | 10 |
| Form düzeni (alanlar ve düğmeler) | 10 |
| Sticky başlık ya da absolute rozet; doğrulayıcıdan hatasız | 10 |
| **Toplam** | **100** |

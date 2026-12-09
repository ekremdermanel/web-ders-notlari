**Teslim tarihi:** 
**Teslim şekli:** Yayındaki sitenin adresi (`kullaniciadi.github.io/projeler.html`)

> [!info] Kişisel site 7. adım
> [[Ödev 3.9 Kişisel Site Duyarlı Tasarım|Ödev 3.9 Kişisel Site Duyarlı Tasarım]]'da sitenizi kendi CSS'inizle telefona uyumlu hâle getirdiniz. Şimdi siteye **Bootstrap ile** yeni bir sayfa ekliyorsunuz. Diğer sayfalarınız kendi CSS'iyle kalabilir.

## Görev
Kişisel sitenize, yaptığınız çalışmaları (bu dersteki uygulamalar, okul projeleri, çizimler, fotoğraflar, hobi işleri...) sergileyen bir **Projelerim / Galeri** sayfası (`projeler.html`) ekleyin. Sayfa Bootstrap 5.3 ve Bootstrap Icons ile hazırlanacak.

## İstenenler
1. **Kurulum:** `projeler.html`'e Bootstrap CSS, Bootstrap Icons ve `bootstrap.bundle.min.js` satırlarını CDN ile ekleyin ([[4.1 Bootstrap'e Giriş ve Grid Sistemi|4.1 Bootstrap'e Giriş ve Grid Sistemi]]). Kendi `style.css`'inizi bu sayfada kullanacaksanız Bootstrap'ten **sonra** ekleyin.
2. **Navbar:** Sitenizin tüm sayfalarına giden bağlantılar, `navbar-brand`'de adınız/takma adınız ve bir ikon; telefonda ☰ düğmesiyle açılıp kapansın. "Projelerim" bağlantısı `active` olsun. Diğer sayfalarınızın menüsüne de "Projelerim" bağlantısını ekleyin.
3. **Başlık alanı:** Sayfanın üstünde yardımcı sınıflarla (`p-5`, `bg-body-tertiary`, `rounded-3` vb.) bir hero alanı: başlık ve bir cümlelik açıklama.
4. **Proje kartları:** En az **6 kart**, ızgarada telefonda 1, tablette 2, dizüstünde 3 sütun (`row g-4`, `col-12 col-md-6 col-lg-4`). Her kartta:
   - `card-img-top` resim (`alt` metniyle)
   - Proje adı ve 1–2 cümlelik açıklama
   - Kullanılan araç/teknolojiler için **rozetler** (ör. HTML, CSS, Bootstrap, Çizim)
   - Bir düğme ya da bağlantı (projenin adresi, ayrıntı penceresi vb.)
   - Kartlar aynı boyda olsun (`h-100`).
5. **Etkileşimli bileşen:** Aşağıdakilerden **en az biri** ([[4.4 Etkileşimli Bileşenler|4.4 Etkileşimli Bileşenler]]):
   - Kartlardaki "Ayrıntı" düğmesiyle açılan **modal** (büyük resim + açıklama)
   - Sayfanın üstünde en az 3 slaytlık **carousel** (öne çıkan projeler)
6. **Ek bileşenler:** Aşağıdakilerden **en az ikisi**: accordion ("Bu sayfayı nasıl yaptım?" ya da "Sık sorulanlar"), dropdown (projeleri türe göre ayıran sayfa içi bağlantılar), `table table-striped` ile proje zaman çizelgesi, `list-group`, `alert`, collapse.
7. **İkonlar:** En az **4 farklı** Bootstrap ikonu (navbar, düğmeler, alt bilgi...).
8. **Alt bilgi:** İkonlu bağlantılar (ör. GitHub profili `bi-github`) ve telif satırı.
9. **Kurallar:**
   - Yalnızca Bootstrap 5 sınıfları; Bootstrap 3/4 sınıfı (`ml-`, `float-left`, `jumbotron`, `card-deck`) ve jQuery yok.
   - Tüm resimler `img-fluid` ya da kart resmi olarak taşmadan görünsün; kendi çektiğiniz/çizdiğiniz ya da kullanım izni olan görseller olsun.
   - Sayfa W3C doğrulayıcıdan hatasız geçsin; telefon görünümünde yana kayma olmasın.

> [!warning] Kişisel bilgi
> Ev adresi, telefon numarası, okul numarası, yüzünüzün net göründüğü fotoğraflar ve başkalarının fotoğraflarını **koymayın**. Ekran görüntülerinde kişisel bilgi görünmediğinden emin olun.

## Değerlendirme
| Kriter | Puan |
|---|---|
| Bootstrap ve Bootstrap Icons doğru eklenmiş, JS satırı yerinde | 5 |
| Navbar: tüm sayfalara bağlantı, telefonda ☰ çalışıyor, active sayfa | 15 |
| Hero alanı ve yardımcı sınıfların yerinde kullanımı | 10 |
| Duyarlı ızgara: 1 / 2 / 3 sütun, gutter | 15 |
| Proje kartları: resim, başlık, açıklama, rozet, düğme, eşit boy | 20 |
| Modal ya da carousel çalışıyor | 15 |
| En az iki ek bileşen | 10 |
| İkonlar ve alt bilgi | 5 |
| Güncel sınıflar, doğrulayıcıdan hatasız geçme, yayında çalışma | 5 |
| **Toplam** | **100** |

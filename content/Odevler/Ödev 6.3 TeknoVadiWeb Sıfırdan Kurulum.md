**Teslim tarihi:** 
**Teslim şekli:** Proje klasörü (`bin` ve `obj` klasörleri silinmiş, .zip) + açıklamaların yazılı olduğu belge (PDF)

> [!info] MVC ödevleri
> Bu bölümün ödevleri bilgisayarınızda `dotnet run` ile çalışır; GitHub Pages'te yayınlanamaz. Bu yüzden proje klasörünü teslim ediyorsunuz.

## Görev
**TeknoVadiWeb** adında **boş** bir web projesini MVC projesine dönüştürün, sayfalar ekleyin ve her adımı nasıl yaptığınızı yazılı olarak açıklayın.

## İstenenler
**Bölüm A – Kurulum ve sayfalar** (aşağıdaki listenin sırasıyla nasıl yapılacağını açıklayın)
1. **Başlangıç:** `TeknoVadiWeb` adında **boş** bir web projesi başlatın (`dotnet new web -f net8.0`).
2. **Yapılandırma analizi:** Projeye MVC desteği kazandırmak için `Program.cs` dosyasına eklediğiniz servisleri ve yönlendirme (routing) ayarlarını adım adım yazılı olarak açıklayın. Oluşturulması gereken klasörleri yazın.
3. **İletişim sayfası:** Bir `HomeController` oluşturun. İçerisine `Iletisim` adında bir sayfa (action) ekleyin ve bu sayfanın tasarımını (View) mağaza bilgilerinizle doldurun (uydurma adres ve e-posta kullanın).
4. **Ürünler bölümü:** Yeni bir `UrunController` oluşturun. Mağaza için **Liste** ve **Detay** sayfalarını (action ve View) hazırlayarak sayfalar arası geçişin nasıl sağlandığını açıklayın.
5. Ürünler sayfasından detay sayfalarına, ana sayfadan tüm sayfalara bağlantı verin. Tüm sayfalardan ana sayfaya dönüş bağlantısı verin.

**Bölüm B – Routing**
6. Projeye `PageController` adında yeni bir controller ekleyin.
7. Bu controller'a şu action'ları ekleyin; her biri kendi View'ında ilgili yazıyı göstersin:
   - `Index` → "Anasayfa"
   - `About` → "Hakkında"
   - `Contact` → "İletişim"
8. Ana sayfadaki menüye bu üç sayfaya giden bağlantıları ekleyin. (Bağlantıları Tag Helper ile yazmayı [[6.7 Tag Helper'lar|6.7 Tag Helper'lar]]'da öğreneceğiz; bu ödevde `href` yeterli, Tag Helper ile yazan ek puan almaz ama kabul edilir.)
9. `/Page/About` ve `/Page/Contact` adreslerinin doğru çalıştığını tarayıcıda test edin; ekran görüntülerini belgeye ekleyin.
10. Belgede şu soruyu cevaplayın: `/Page` adresine gidildiğinde hangi action çalışır, neden?

## Değerlendirme
| Kriter | Puan |
|---|---|
| Boş projenin oluşturulması ve çalışması | 10 |
| Program.cs ayarlarının doğru yapılıp açıklanması | 20 |
| Klasör yapısı (Controllers, Views/...) | 10 |
| HomeController ve İletişim sayfası | 10 |
| UrunController: Liste ve Detay sayfaları, geçişin açıklanması | 20 |
| Sayfalar arası bağlantılar (ana sayfaya dönüş dahil) | 10 |
| PageController ve üç sayfa | 10 |
| Routing testi ve `/Page` sorusunun cevabı | 10 |
| **Toplam** | **100** |

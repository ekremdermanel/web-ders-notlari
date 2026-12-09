**Teslim tarihi:** 
**Teslim şekli:** Proje klasörü (`bin` ve `obj` silinmiş, .zip) + hatalı ve doğru gönderimlerin ekran görüntüleri (PDF)

> [!warning] Kişisel bilgi girmeyin
> TC Kimlik No alanına **kendi ya da başkasının gerçek numarasını yazmayın**. Denemelerde uydurma 11 haneli bir sayı (ör. `12345678901`) kullanın. E-posta ve doğum tarihi için de uydurma değerler girin.

## Görev
**Bölüm A:** Model ile veri alma ve aynı sayfaya post tekniğiyle dikdörtgenin alanını ve çevresini hesaplayan bir sayfa yapın.
**Bölüm B:** Bir bankanın kredi başvuru formunu tasarladığınızı düşünün. Bu formda yalnızca metinsel değil, mantıksal ve matematiksel kısıtlamalar içeren bir model oluşturun.

## İstenenler
**Bölüm A – Dikdörtgen alan ve çevre hesaplama**
1. **Model:** `Models` klasöründe `Dikdortgen.cs` sınıfı oluşturun. İçinde `KisaKenar` (int) ve `UzunKenar` (int) özellikleri olsun.
2. **Controller:** `MatematikController.cs` oluşturun.
   - `[HttpGet]` action'ında boş formu döndürün.
   - `[HttpPost]` action'ında formu karşılayın, alan ve çevre hesaplamalarını yapın.
   - Sonuçları `ViewBag.Alan` ve `ViewBag.Cevre` olarak gönderin.
3. **View:** Tag Helper (`asp-for`) ile bir form tasarlayın. Form gönderildiğinde sonuçlar formun altında bir Bootstrap **card** ya da **alert** kutusunda görünsün.
   - Alan = KisaKenar × UzunKenar
   - Çevre = 2 × (KisaKenar + UzunKenar)

**Bölüm B – Kredi başvurusu**
`KrediBasvuru` adında bir model oluşturun ve aşağıdaki kuralları **Data Annotations** ile uygulayın:

4. **TC Kimlik No:** Zorunlu olmalı, tam olarak **11 haneli** olmalı ve yalnızca **rakamlardan** oluşmalı (`RegularExpression` kullanmayı deneyin).
5. **Aylık Gelir:** En az **28.075,50 TL** (2026 net asgari ücret), en çok **1.000.000 TL** olmalı. İpucu: `[Range(28075.50, 1000000)]`
6. **Kredi Miktarı:** En az **10.000 TL** olmalı.
7. **Vade Sayısı:** Sayısal bir alan olmalı ve yalnızca **3, 6, 12, 24** değerlerinden biri seçilebilmeli. (İpucu: `Range` burada tam çözüm olmayabilir; şimdilik `Range(3, 24)` kullanabilirsiniz.)
8. **E-posta onay:** Kullanıcı e-postasını iki kez girmeli ve bu iki alan birbiriyle eşleşmeli.
9. **Doğum Tarihi:** Formda takvim olarak görünmeli.
10. `KrediController.cs` içinde `BasvuruYap` (GET ve POST) action'larını yazın. Model geçerli değilse kullanıcıyı hatalarla birlikte forma geri gönderin; geçerliyse "Başvurunuz alındı" mesajı gösterin.
11. View'da en üstte kırmızı bir **Validation Summary** kutusu olsun; her alanın altında kendi hata mesajı görünsün.
12. İstemci tarafı doğrulamayı açın (`_ValidationScriptsPartial`).
13. Belgeye en az 4 farklı hatalı gönderimin (eksik haneli TC, düşük gelir, farklı e-postalar, boş form) ve bir başarılı gönderimin ekran görüntüsünü ekleyin.

## Değerlendirme
| Kriter | Puan |
|---|---|
| Bölüm A: Dikdortgen modeli ve MatematikController (GET/POST) | 10 |
| Bölüm A: asp-for formu ve sonuç kutusu | 10 |
| TC Kimlik No kuralı (Required + RegularExpression) | 10 |
| Aylık gelir ve kredi miktarı aralıkları | 15 |
| Vade kuralı | 5 |
| E-posta eşleşmesi (Compare) | 10 |
| Doğum tarihi takvim olarak (DataType.Date) | 5 |
| BasvuruYap: ModelState.IsValid ile hatalı formu geri gönderme | 15 |
| Validation Summary ve alan mesajları, istemci tarafı doğrulama | 10 |
| Ekran görüntüleri | 10 |
| **Toplam** | **100** |

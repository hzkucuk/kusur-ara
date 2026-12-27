# Dersler (bütün projeler; en çok 60 satır)
Biçim: ders · dayanak (tarih, sonuç). Proje adı ve kod yazılmaz.

## İşe yarayan arama yolları
- Hata yakalayan boş `catch` / `?? []` / `return null` yerlerini bul, sonra o sonucu KULLANAN kararı izle. · 2026-12, iki turda en çok kusur bu yoldan
- "Son düzeltmelerin kendisi" ayrı alan olsun: düzeltme öteki yolları unutur (tekli yol düzelir, toplu yol kalır). · 2026-12
- Bir dış programa verilen komut satırını (geçici klasörde, sahte veriyle) gerçekten çalıştır; metin testi yanlış biçimi de doğru sanır. · 2026-12, aylarca hiç çalışmamış bir özellik böyle bulundu
- Yazılan zaman alanlarının bütün okuyucularını listele: ekran doğru, rapor ve dışa aktarma yanlış olabilir. · 2026-12
- Ajanın "bakmadığım yerler" listesini ikinci tura ver; yeni bulguların bir kısmı oradan çıktı. · 2026-12
- Düzenleme gidiş dönüşünü izle: kaydı aç, tek alan değiştir, kaydet, bütün alanları karşılaştır. Formda görünmeyen alan ya kaybolur ya eski sahibinden taşınır. · 2026-12, iki kusur, ikisi de ölçüldü
- Tek tek doğru iki güvenlik kuralını birlikte dene (sürüm eşitliği + kilitliyken güncelleme yok): birleşince çıkmaz oluşabilir. · 2026-12, turun en ağır bulgusu
- Bir işlevin ikinci dönüş değerini `_` ile atan çağrıları ara; öbür çağıran o sayıyı kullanıcıya söylüyordur. · 2026-12
- Günlük ve ipucu cümlelerini koda karşı oku: "yeniden denenir" yazan yerde hak çoktan tükenmiş olabilir. · 2026-12, başka projede en ağır bulgu

- Deneme verisi gerçeğinden kısaysa (kimlik, yol, ad) sınır kusuru görünmez: gerçek uzunlukta uydurma veriyle dene. · 2026-12, kullanıcıda ilk denemede patladı, denemede hiç görünmemişti
- "Uygulama tam burada kapansa ne kalır?" sorusunu her uzun işin her adımı arasına koy. · 2026-12, turun en ağır iki bulgusu
- Yutulan açılış hatası (`.ok()`, boş yakalama) dış aygıtta aranır: aygıt yok, meşgul, sonradan çekildi. · 2026-12
- Ekran kusuru için arka ucu sahte işlevlerle değiştirip başsız tarayıcıda eski ve yeni kodu yan yana koş: dört kusur bir dakikada görüldü. · 2026-12
- Çok dosyalı, tek ad alanlı arayüzde yeni eklenen adı bütün dosyalarda ara: aynı ad ikinci dosyanın tamamını sessizce yüklenmez kılar; yayın betiği denetlesin. · 2026-12, düzeltmenin kendisi böyle bir kusur doğurdu
- Yeni komut/uç eklendiğinde kayıt listelerinin hepsini (yetki, izin, imza) tarayan testi koş; "her yere ekledim" notuna güvenme. · 2026-12, iki liste eksik çıktı

## Yanlış alarmlar ve abartılar
- Vazgeçme sınırı, sessiz tekrar gibi davranışlar çoğu zaman bilinçlidir; kusur olan genellikle haber verilmemesidir. · 2026-12
- "Sessiz" iddiasını yazmadan önce posta, geçmiş ve olay yollarının üçünü de oku; çoğu iddianın önemi burada düştü. · 2026-12
- Boş liste güvenli yerde de kullanılır; silme kararına ulaşmıyorsa önem düşüktür. · 2026-12

- Paket uyarısı var diye ürünü açık sayma: uyarılan işleve ulaşılıyor mu, küçük betikle dene. · 2026-12, bir uyarı böyle çürütüldü

## Süreç
- Çürütücü ikinci turda 24 bulgunun hiçbirini düşürmedi, yalnız önemlerini indirdi: çürütme görevine "gerçekleşmez" ve "önemsiz" seçeneklerini açıkça yaz, yükseklerin en az ikisini ölç. · 2026-12
- Çürütücü, sahte ev klasörü ve gerçek dış programla on denemeyi çalıştırınca hiçbir bulgu düşmedi ama 19'unun 11'inde önem indi. · 2026-12
- Çürütücünün deneme kodunu atma; düzeltmenin sınamasına çevir. · 2026-12, zaman kazandırdı
- Dış süreç açan sınama düşerse süreç yetim kalıp komutu bekletir: süre sınırı koy, denetimi süreci kapattıktan sonra yap. · 2026-12, on dakika kayıp
- Sınama yardımcısı eksik dosya görünce sessizce geçiyorsa ayrı çalışma kopyasında o sınamalar hiç koşmaz; eksiği bağla ya da asıl ağaçta da koş. Dış hizmet isteyen test (sunucu, veritabanı) hizmet yokken boş geçer: raporda "denenmedi" yaz. · 2026-12
- Sınamaya gerçek kimliğe benzeyen değer yazma, uydurma olduğu belli olsun. · 2026-12, gönderme bu yüzden durdu
- Hız ölçümünü derleme sürerken yapma; sayılar iki katına kadar oynar. · 2026-12

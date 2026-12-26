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

## Yanlış alarmlar ve abartılar
- Vazgeçme sınırı, sessiz tekrar gibi davranışlar çoğu zaman bilinçlidir; kusur olan genellikle haber verilmemesidir. · 2026-12
- "Sessiz" iddiasını yazmadan önce posta, geçmiş ve olay yollarının üçünü de oku; çoğu iddianın önemi burada düştü. · 2026-12
- Boş liste güvenli yerde de kullanılır; silme kararına ulaşmıyorsa önem düşüktür. · 2026-12

- Paket uyarısı var diye ürünü açık sayma: uyarılan işleve ulaşılıyor mu, küçük betikle dene. · 2026-12, bir uyarı böyle çürütüldü

## Süreç
- Çürütücü bir turda 24 bulgunun hiçbirini düşürmedi, yalnız önemlerini indirdi: çürütme görevine "gerçekleşmez" ve "önemsiz" seçeneklerini açıkça yaz, yükseklerin en az ikisini ölç. · 2026-12

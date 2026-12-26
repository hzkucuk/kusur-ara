# Dal: veri, yedek, senkron, ERP
Silme kararı
- Kaynağa ulaşılamadı / liste yarım / yetki eksik iken "hepsi silinmiş" sonucu çıkabiliyor mu?
- "En yeni sağlam kopya" seçerken yarım, bozuk ya da ileri tarihli dosya sağlam sayılıyor mu? Son 1 kopya saklanıyorken dene.
- Yazım sürerken başka bir süreç (temizlik, nöbetçi) eskisini siliyor mu?
- Kaynak disk bağlı değilken klasör BOŞ görünüyor mu? Boş kaynakla "başarılı" koşu eskileri sildirir.
Ad ve anahtar
- Aynı adlı iki kaynak/dosya birbirini eziyor mu? Hazırlık klasöründe yalnız dosya adı mı kullanılıyor?
- Kimlik değişince (hedef, hesap, makine adı) eski kayıtlar geçerli sayılıyor mu?
Bütünlük
- Şifreli/sıkıştırılmış çıktı üretilemeyince ham veri gönderiliyor mu, ya da hiçbir şey gitmeden "başarılı" mı?
- Çok hedefte biri düşünce sonuç ne? Yarım yükleme son adıyla kalıyor mu?
Geri yükleme
- Seçilen an gerçekten geri dönülebilir bir an mı? Geri yükleme en son ne zaman denendi?
SQL / ERP
- Yetkisiz hesap boş sonuç alıp "kayıt yok" mu sanıyor? Sıralama/karşılaştırma dili (I/ı), NULL, tarih biçimi.
- Hareket ile başlık tek işlemde mi yazılıyor? Tekrar çalıştırınca mükerrer kayıt?
- Uzun süren işlem zaman aşımına uğrayınca yarım mı kalıyor?

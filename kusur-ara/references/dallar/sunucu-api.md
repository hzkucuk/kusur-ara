# Dal: sunucu, API, ödeme
Para
- Düğmede yazan tutar, belge, kayıt ve tahsil edilen tutar aynı kaynaktan mı? Fiyat/kur sayfa açıkken değişirse?
- Yuvarlama iki yerde mi? KDV, indirim sırası aynı mı? Fiyat istemciden mi geliyor?
Tek seferlik işlem
- Aynı istek iki kez ya da aynı anda gelirse (ödeme, lisans, iade, onay)? Atomik mi, benzersiz kısıt var mı?
- İptal/iade/bekleyen durumların ekrandan yolu var mı; yanlış durumda yanlış posta gidiyor mu?
Yetki
- Kayıt kimliği istekten geliyorsa sahibi denetleniyor mu? Rol her uçta mı? Arama tam eşleşme mi?
Haber
- Posta gitmese de "gönderildi" yazılıyor mu? Başarısız gönderimi kim görüyor, yeniden gönderme var mı?
- Geçerli alıcı yokken sayaç artıyor mu?
Dayanıklılık
- İstek işleyicide yakalanmayan hata bütün süreci düşürüyor mu? Bozuk gövde, bozuk adres, yarıda kesilen gövdeyle dene.
İki adımlı sorgu
- Birinci istek kesin "iptal/yok" der, ikinci istek düşerse kalıcı karar veriliyor mu? Ulaşılamadı ≠ yok.
Uzun bekleme
- Dış onay (OAuth) beklenirken okunan eski kayıt sonra olduğu gibi yazılıyor mu? Aradaki değişiklikler kaybolur.
Zamanlanmış iş
- Yarıda kesilen toplu güncelleme veriyi eksik bırakıyor mu? Birden çok kopya aynı işi yapıyor mu?

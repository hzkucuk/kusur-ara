# Dal: Android / iOS (yerel, Flutter, React Native, Capacitor/Tauri)
(Henüz gerçek bir taramayla sınanmadı; ilk mobil turdan sonra düzelt.)
Kurulu ise: mağaza kuralları → app-store-compliance.
Yaşam döngüsü
- Uygulama arka planda öldürülürse yarım iş, form ve oturum geri geliyor mu? Ekran dönünce ya da öne gelince istek iki kez gidiyor mu?
- Öne gelince veri tazeleniyor mu; gece yarısını geçen ekran dünü mü gösteriyor?
Arka plan işi
- Doze, pil tasarrufu, üretici kısıtı, iOS arka plan süresi: iş hiç koşmadığında kullanıcı görüyor mu? "Son eşitleme" zamanı yazıyor mu?
- Android'de ön plan servis türü ve bildirimi, iOS'ta arka plan kipi gerçekten tanımlı mı?
Bildirim ve alarm
- Saat dilimi/saat değişince, telefon yeniden başlayınca, uygulama güncellenince kurulu alarmlar yenileniyor mu?
- Kesin alarm ya da bildirim izni reddedilince ne oluyor? iOS'ta bekleyen 64 bildirim sınırı aşılıyor mu?
- Anlık bildirim belirteci yenilenince sunucuya gidiyor mu; çıkış yapan kullanıcıya bildirim gitmeye devam ediyor mu? Bildirime dokununca doğru ekran açılıyor mu (uygulama kapalıyken de)?
İzin
- İzin reddedilince, "bir daha sorma" denince ya da ayardan kapatılınca ekran sebebi ve çareyi yazıyor mu? Yaklaşık konum, sınırlı fotoğraf erişimi?
Çevrimdışı ve ağ
- Gönderilemeyen değişiklik kuyrukta mı, kayıp mı; yeniden gönderince mükerrer mi? Eski önbellek güncelmiş gibi mi görünüyor?
- Wi-Fi/mobil geçişi, giriş sayfası isteyen ağ, zaman aşımı: sonsuz dönen gösterge kalıyor mu?
Veri ve sürüm
- Yerel veritabanı eski sürümden yükseltilince açılıyor mu; şema göçü sınanmış mı, düşünce veriyi siliyor mu?
- Sunucu, mağazada kalan eski sürümleri hâlâ destekliyor mu; zorunlu güncelleme yolu var mı?
Satın alma
- Yarıda kesilen, beklemede kalan, iade edilen ya da süresi dolan satın alma doğru işleniyor mu? Geri yükleme düğmesi var mı? Doğrulama yalnız cihazda mı?
Güvenlik
- Belirteç Keychain/Keystore'da mı, düz tercih dosyasında mı? Pakette gömülü gizli anahtar, günlükte kişisel veri var mı?
- Dışa açık bileşen, derin bağlantı ve WebView köprüsü girdiyi doğruluyor mu? Şifresiz trafik ya da kapatılmış sertifika denetimi?
Hız ve ekran
- Ana iş parçacığında ağ/disk, büyük resmi küçültmeden yükleme, uzun listede bütün satırları çizme, bırakılmayan dinleyici (konum, sensör).
- Klavye alanı örtüyor mu; büyük yazı, küçük ekran, çentik, koyu tema, yatay kullanım, sağdan sola dil? Ekran okuyucu etiketi, geri hareketi, dokunma alanı?
Mağaza
- Hesap silme, gizlilik beyanı ile gerçek veri toplama, izin gerekçesi, hedef SDK sürümü. Güncel kural mağazanın kendi sayfasından bakılır, ezberden yazılmaz.
Deneme
- Benzetici varsa ucuz üç deneme: süreç öldürüp geri açma, uçak kipinde kaydetme, saat dilimini değiştirme. Yoksa "cihazda denenmedi" yaz.

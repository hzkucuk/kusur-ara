# Dal: kurulum, güncelleme, yayın, betikler
Betik
- Çıkış kodu okunmadan "tamam" yazılıyor mu? Boru hattı (`| tail`) hatayı yutuyor mu? Hatayı görmezden gelen adım var mı?
- Yarıda kesilince ikinci kez çalıştırmak güvenli mi? Geri dönüşü pahalı adımlar kontrollerden ÖNCE mi?
- Yol boşluğu, Türkçe karakter, satır sonu (`.cmd` CRLF, `.sh` LF), makinenin dili.
Kurulum
- Servis, dosya kilidi, çocuk süreç açıkken güncelleme geri mi alınıyor? Kurulamazsa kullanıcı öğreniyor mu, uygulama geri açılıyor mu?
- Paketin içinde eksik dosya olsa derleme yine başarılı mı?
Sürüm
- Kurulan, gösterilen ve sunucuda duran sürüm aynı kaynaktan mı? Eski sürüme dönülünce ayarlar okunuyor mu?
- Üretilen dosya gerçekten o kaynaktan mı derlendi?
Yedek/imza
- İmza, sağlama ve sertifika süresi denetleniyor mu; denetlenemeyince "geçti" mi sayılıyor?

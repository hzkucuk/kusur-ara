# Dal: web arayüzü
Veri tazeliği
- Yoklama tek atışlık mı? Sekmeye geri dönünce tazeleniyor mu? Sessiz tazeleme "son güncelleme" ve eski hatayı da güncelliyor mu?
- Geç gelen eski yanıt yeni seçimin üstüne yazıyor mu (istek sayacı var mı)?
Form
- Okuma düşünce boş form + açık "Kaydet" çiziliyor mu? Basılırsa kayıtlı ayarı siler.
- Sekme ya da pencere değişince yazılanlar kayboluyor mu? Birden çok Kaydet varsa hangisi neyi yazıyor?
- İstemcinin gönderdiği alan = sunucunun okuyup kaydettiği alan mı? Boş sayı, null, eksik alan.
Mesaj
- Hata mesajı yazıldıktan hemen sonra çağrılan yenileme onu siliyor mu? Başka olay (odak, tazeleme) uyarıyı silip götürüyor mu?
- Metin şablonunda düşmüş değişken var mı (` dk önce` gibi başı boş metin)? Regex ile ara.
Liste
- Satır anahtarı gerçekten benzersiz mi? İki kaynaktan aynı ad gelince ekran düşer. Seçim anahtarı satır anahtarıyla aynı mı?
- İlk N kayıtla kesilen listede eski kayıtlara işlem yolu var mı, kesildiği yazıyor mu?
İlerleme
- "Bitti" olayı hangi işin? Atlanan ikinci iş, koşanı bitmiş gösteriyor mu?
Dil
- Sabit yazılmış metin, sunucudan gelen yanlış dil, ham iç ad.

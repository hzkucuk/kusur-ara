# Dal: masaüstü uygulaması + servis (Windows servisi, systemd, cron)
Kimlik ve süreç
- İş hangi kullanıcıyla koşuyor? Servis (SYSTEM) ile masaüstü kullanıcısının gördüğü sürücü, yetki, ayar farklı.
- Durum iki süreçte ayrı mı tutuluyor? Diskteki "çalışıyor" bayrağı, süreç ölünce yalan söyler; kilit dosyası söylemez.
- Yönetici isteyen işlem öteki kanallardan (pipe, yerel API) yetkisiz yapılabiliyor mu?
Yarım kalma
- Elektrik kesilse, servis güncellense, bilgisayar kapansa: yarım dosya SON adıyla mı duruyor, sonraki karar onu sağlam sayar mı?
- Sıradaki işlerin kaydı sıra gelince mi yazılıyor, baştan mı? Baştan değilse kapanışta kaybolur.
- Geçici klasörler yalnız `finally` ile mi siliniyor? Sert ölümde kim temizler?
- İptal, bitmiş işin çıktısını da siliyor mu?
Dış program
- Çıkış kodu 0 ama eksik iş; hata akışı okunuyor mu? Sondaki ters bölü tırnağı kapatmayı bozar (`"C:\"`).
- Çocuk süreç, ana süreç ölünce kalıyor mu?
Zaman
- UTC/yerel karışması: kayıt, rapor, dışa aktarma, dönem sınırları ayrı ayrı. Gece yarısı ve saat geri alma.
- Atlanan ya da düşen koşu "son çalışma" zamanını yeniliyor mu? Yeniliyorsa o günün hakkı tükenir ve "N gündür başarı yok" uyarısı hiç çıkmaz.
- Açılıştaki tek deneme (ağ hazır değil) düşünce ne zaman tekrar deneniyor?
İzleme
- Denetleyici, denetleyemediğini "temiz" mi gösteriyor? Bir türün kaydı başka türün kaçırıldığını gizliyor mu?
- Vazgeçilen iş kullanıcıya haber veriyor mu?
- Güncelleme ve çıkış, süren uzun işi (kayıt, taşıma, dış aygıt) bekliyor mu; "Durdur" düğmesi gerçekten durduruyor mu?
- Dış aygıt (kamera, disk, yazıcı): yokken, meşgulken, izin geri alınınca, iş sırasında çekilince ne söyleniyor, geri gelince kendiliğinden sürüyor mu?

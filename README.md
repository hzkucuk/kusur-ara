# kusur-ara

Bir uygulamada derlemenin ve testlerin görmediği **sessiz kusurları** arayan skill: hata vermeden yanlış davranan, bayat bilgi gösteren, yarıda kalan, bir daha denenmeyen işler.

Akış: **tanı → dallan → tara → çürüt → listele → öğren**

- **Projeyi tanır.** İlk çalışmada projenin profilini çıkarır, sonraki taramalarda yalnız değişen yerlere bakar.
- **Dallara ayrılır.** Masaüstü/servis, web arayüzü, sunucu/API, veri, mobil, kurulum/betik. Projeye uyan dalı açar, uyan yoksa yenisini yazar.
- **Kurulu skill'lerden yararlanır.** Güvenlik, hız, erişilebilirlik gibi alanlarda onların kontrol maddelerini kullanır.
- **Her bulguyu çürütmeye çalışır.** Bulan ajan doğrulayamaz; başka bir ajan kodu baştan okur.
- **Öğrenir.** Her turun dersini kendi dosyalarına yazar, bir sonraki projede kullanır.

Tarama kodu değiştirmez. Çıktı, önem sırasına konmuş bir listedir; neyin düzeltileceğini siz seçersiniz.

## Kurulum

```bash
git clone https://github.com/hzkucuk/kusur-ara.git
cp -R kusur-ara/kusur-ara ~/.claude/skills/
```

Windows (PowerShell):

```powershell
git clone https://github.com/hzkucuk/kusur-ara.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse kusur-ara\kusur-ara "$HOME\.claude\skills\"
```

Skill dosyaları talimattır ve sizin yetkinizle çalışır; kurmadan önce okumanızı öneririz.

## Kullanım

Proje klasöründe `/kusur-ara` yazın ya da "kusur ara" deyin. Kapsamı daraltabilirsiniz: "ödeme ekranında kusur ara".

Bulgular projede `.claude/kusur/` altında tutulur ve depoya eklenmez.

## Bilinen sınırlar

- Skill Türkçedir.
- Mobil dalı henüz gerçek bir taramayla sınanmadı.
- Büyük projede birden çok alt ajan açar; kullanım kotası harcar.
- Skill öğrendikçe kurulu kopyanız değişir. Güncellerken üzerine kopyalamak kendi derslerinizi siler; önce `references` klasörünü yedekleyin.

## Lisans

MIT

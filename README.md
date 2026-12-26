# kusur-ara

Bir uygulamayı baştan aşağı denetleyip **tek, öncelikli kusur listesi** çıkaran skill.

Neye bakar:
- **Sessiz kusurlar:** hata vermeden yanlış davranan, bayat bilgi gösteren, yarıda kalan, bir daha denenmeyen işler
- Son değişikliğin kod incelemesi
- Güvenlik ve paketlerdeki bilinen açıklar
- Kod kalitesi ve testler
- Hız ve bellek
- Ekran ve erişilebilirlik
- Yayın, yedek ve işletme düzeni

Raporun sonunda neye bakıldığını ve neye bakılamadığını gösteren bir tablo bulunur.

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

Proje klasöründe `/kusur-ara` yazın ya da "kusur ara" deyin. Kapsamı daraltabilirsiniz: "ödeme ekranında kusur ara". Yalnız sessiz kusurlara bakan kısa tarama: `/kusur-ara hızlı`.

Bulgular projede `.claude/kusur/` altında tutulur ve depoya eklenmez.

## Bilinen sınırlar

- Bütün kusurları bulduğunu garanti etmez; temiz çıkan rapor kusursuzluk kanıtı değildir.
- Skill Türkçedir.
- Mobil dalı (Android, iOS, Flutter, React Native) henüz gerçek bir uygulamada sınanmadı.
- Büyük projede birden çok alt ajan açar; kullanım kotası harcar.
- Skill her taramadan sonra öğrendiklerini kurulu klasöründeki `references` dosyalarına yazar. Yeni sürümü üzerine kopyalarsanız o notlar yeni sürümün dosyalarıyla değişir. Güncellemeden önce `~/.claude/skills/kusur-ara/references` klasörünün bir kopyasını alın, sonra kendi eklediğiniz satırları geri taşıyın.

## Lisans

MIT

# Denetim alanları
Varsayılan tarama bu alanların hepsine bakar; bulgular tek listede birleşir. Tarama salt okunurdur (düzeltme sonra, SKILL.md bölüm 8) ve her şeyi bulduğu iddia edilmez.

## Başlamadan
Kullanıcıya tek cümleyle söyle: hangi alanlar taranacak, kaç alt ajan açılacak. Ayrıca onay bekleme.
Projede karşılığı olmayan alanı atla (arayüz yoksa ekran alanı yok) ve kapsam tablosuna "yok" yaz.

## Alanlar
Buradaki maddeler her zaman geçerlidir. Büyük projede kurulu skill'in **kontrol maddeleri** bunlara eklenir. Skill'in düzeltme, commit, PR, yayın adımları uygulanmaz.

| Alan | Kurulu ise | En az bakılacaklar |
|---|---|---|
| Sessiz kusur | — | SKILL.md bölüm 2–3 (dallar + kalıplar); bu alan atlanmaz |
| Son değişiklik | code-review | son sürümden/taramadan beri fark: yarım kalan değişiklik, güncellenmemiş çağıran, unutulan öteki yol. Fark yoksa (ilk sürüm) "yok" |
| Güvenlik | security-review, security-and-hardening | aşağıdaki güvenlik listesi |
| Paket açıkları | — | aşağıdaki paket listesi |
| Kod kalitesi ve test | code-review-and-quality, tech-debt | aynı kuralın kopyaları, ölü kod, çok büyük işlev, hatayı yutan blok; en pahalı kusurun yolunda test var mı, test gerçekten davranışı mı ölçüyor |
| Hız ve bellek | performance-optimization | döngü içinde sorgu/dosya/ağ çağrısı, sınırsız büyüyen liste, tüm dosyayı belleğe alma, arayüzü kilitleyen iş, gereksiz yoklama |
| Ekran | accessibility-engineering, ux-copy | klavyeyle kullanım, etiket, kontrast, boş/yükleniyor/hata hâlleri, anlaşılmaz mesaj, küçük ekran |
| Yayın ve işletme | shipping-and-launch, observability | yedek ve geri dönüş yolu, günlükte sır, sürüm tutarlılığı, hata olunca kimin haberi oluyor |

### Güvenlik
- Giriş noktalarını listele (uç, form, dosya, kanal, komut satırı); her birinde: kim çağırabilir, sahiplik ve rol denetleniyor mu, girdi doğrulanıyor mu?
- Dış değer SQL'e, kabuğa, dosya yoluna ya da HTML'e yapıştırılıyor mu?
- Yetkili süreç, yetkisiz kullanıcının yazabildiği yerden okuyup güveniyor mu?
- Tek seferlik işlem aynı anda iki istekle iki kez yapılabiliyor mu?
- Sır kodda, günlükte ya da git geçmişinde mi? Yalnız dosya yolunu, satırını ve türünü yaz; **değeri hiçbir yere yazma**. Git geçmişini değer basmayan aramayla tara (`git log --name-only -G <kalıp>`).
- Sertifika/imza denetimi kapatılmış mı, zayıf özet ya da rastgelelik kullanılmış mı?
- Saldırı denemesi yalnız yerelde, geçici kopyada; canlı sisteme asla.

### Paket açıkları
- Projenin kendi aracı: `npm audit --json`, `dotnet list package --vulnerable --include-transitive`, `cargo audit`, `pip-audit`, `composer audit`, `govulncheck`. Araç yoksa kurma; "bakılamadı" yaz.
- Araç paket adlarını kayıt sunucusuna sorar, kaynak kod göndermez. Proje kuralı ağa çıkmayı yasaklıyorsa çalıştırma.
- Çalışma ağacını değiştiren komut (`install`, `restore`, `audit fix`) çalıştırılmaz; gerekiyorsa geçici kopyada (kilit dosyası yoksa: `npm install --package-lock-only --ignore-scripts`). Önerilen düzeltme sürüm DÜŞÜRÜYOR olabilir, belirt.
- Açık olan kod bu üründe gerçekten kullanılıyor mu? Önem ona göre. "Taranamadı" ≠ "temiz".

## Yürütme
- Alanları en çok 6 ajana dağıt, aynı anda en çok 3: (1–2) sessiz kusur, (3) güvenlik + paket, (4) son değişiklik + kod kalitesi/test, (5) hız, (6) ekran + yayın. Küçük projede birleştir.
- Aynı satırı iki alan bulduysa tek bulgu yap, en ağır önemi al.
- Çürütme (SKILL.md bölüm 5) bütün alanlara uygulanır. Araç çıktısı da bulgu adayıdır, kesin sonuç değildir.
- En pahalı inceleme düzeyleri (max, ultra) kendiliğinden seçilmez; kullanıcı isterse.

## Önem
Yüksek: veri/para kaybı, yetkisiz erişim, sızmış sır, yetkisiz birinin ürünü durdurabilmesi, ürünün ulaşılabilir yolundaki ciddi paket açığı. Orta: yanlış bilgi, takılan iş, hissedilen yavaşlık, bir işi klavyeyle yapılamaz kılan engel. Düşük: görünüm, okunurluk.
**İyileştirme:** kullanıcının başına bir şey getirmeyen kod kalitesi önerisi. Kusur sayılmaz, ayrı bölümde en çok 5 madde, yayını durdurmaz.

## Rapor
1. Tek numaralı kusur listesi (SKILL.md bölüm 6'nın dili), her maddede alanı; ardından belirsizler ve çürütülenlerin sayısı.
2. İyileştirmeler.
3. **Kapsam tablosu:** alan · bakıldı / kısmen / bakılamadı / yok · neyle bakıldı · neye bakılmadı. Bakılmamış alan "temiz" diye yazılmaz.
4. "Bu denetim kusur kalmadığını kanıtlamaz" cümlesi ve en çok merak edilen bir sonraki adım.

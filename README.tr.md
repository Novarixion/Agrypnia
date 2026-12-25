<p align="center">
  <a href="https://novarixion.itch.io/agrypnia"><img src="images/banner.jpg" alt="AGRYPNIA: I Didn't See"></a>
</p>

<p align="center">
  <b>Unity ile tek kişi tarafından yapılan, birinci şahıs psikolojik labirent oyunu.</b><br>
  <a href="https://novarixion.itch.io/agrypnia"><b>Ücretsiz demoyu itch.io'da oyna</b></a> · <a href="https://www.youtube.com/watch?v=-SgOh4TBcys">Fragmanı izle</a> · <a href="README.md">English</a>
</p>

> Polise yüzünü görmediğini söyledin.
> Ama gördün.

Artık uyuyamıyorsun. Her gece üç kapılı, harap bir avluda uyanıyorsun ve her kapının ardında seni bekleyen bir ses var.

- **PEITHO** tatlıdır. Unutmanı ister.
- **HARMONIA** sakindir. Gerçeklere bakmanı ister.
- **OIZYS** acımasızdır. Her şeyi hatırlamanı ister.

Demo ilk altı geceyi kapsar ve yedinci geceden bir sahneyle biter. Windows, Türkçe ve İngilizce.

## Fragman

[![Fragmanı izle](images/trailer.jpg)](https://www.youtube.com/watch?v=-SgOh4TBcys)

## Ekran görüntüleri

| | |
|---|---|
| ![Avlu](images/courtyard.jpg) | ![Lav kuşakları](images/lava.jpg) |
| ![Sallanan baltalar](images/axes.jpg) | ![Renk salonu](images/colour-hall.jpg) |
| ![Sorgu](images/interrogation.jpg) | ![Diken dansı](images/spike-dance.jpg) |

## Labirent oyuncuya nasıl uyuyor

Haritalar herkes için aynı değil. Aşağıdakilerin hepsi oyuncunun kendi bilgisayarında çalışır, çevrimiçi bir model kullanılmaz.

| Bölüm | Ne yapar | Yöntem |
|---|---|---|
| Harita üretimi | Labirenti, anahtarları, kapıları ve tuzakları kurar | Genetik algoritma + yol oyma |
| Adalet denetimi | Her harita oyuncuya gelmeden önce çözülebilir olmalı | Zamanı hesaba katan A* (konum, anahtar, tuzak zamanı, zehir, kayma) |
| Tuzak yerleşimi | Süs gibi duran değil, işe yarayan yerleri öğrenir | Sanal oyuncularla eğitilen model |
| Beceri takibi | Her tuzak türü için ayrı tahmin ve belirsizliği | Beta-Binom, Thompson örneklemesi |
| Oyuncu yeteneği | Yetenek ile harita zorluğunu aynı ölçekte tutar | Çevrimiçi lojistik (Rasch) model |
| Dijital ikiz | Aday haritaları oyuncudan önce deneyen sanal kopya | Parçacık filtresi |
| Yol tercihi | Oyuncunun kavşakta nereye döneceğini tahmin eder | Koşullu logit |
| Avcı | Yolunu tahmin edip önünü kesmeye çalışan ikiz | Yukarıdaki yol modeli + yol bulma |

Yol bulma ve öğrenme kodu bu oyun için yazıldı: NavMesh ya da hazır bir makine öğrenmesi kütüphanesi yok.

Dürüst bir sayı: haritayı yalnız ikizle seçince tahmin, gerçek ölüm sayısından bölüm başına ortalama 1,72 sapıyordu. Oyuncunun kayıtlı kararlarından kurulan ikinci bir modelle ("hayalet") karıştırıp çevrimiçi düzeltince bu yaklaşık 1,06'ya indi. Ölçüm benim kendi kayıtlı 83 bölümümle yapıldı, başka oyuncular için henüz pek bir şey söylemez.

## Teknik

- Unity 6 (URP), C#, IL2CPP
- Kurallar, çözücü, üreticiler ve oyuncu modelleri Unity'den bağımsız bir çekirdekte, 792 otomatik testle
- Oyun içi testler gerçek oyun sahnesini çalıştırır
- Gökyüzü, deniz, alev, su ve taş için özel shader'lar
- Modeller Blender ile yapıldı

## Bu depo hakkında

Burası bir tanıtım sayfası. Oyunun kaynak kodu gizli, oynanabilir sürüm [itch.io](https://novarixion.itch.io/agrypnia) sayfasında. Takılırsan ya da hata bulursan oraya yorum yaz veya burada issue aç.

## Emeği geçenler ve yapay zekâ beyanı

AGRYPNIA benim kendi projem: hikâyesi, oyun tasarımı ve yönetimi bana ait. Geliştirirken yapay zekâ araçlarından yardım aldım. Müzikler: Suno. Bazı heykeller: Tripo AI.

© 2026 Novarixion. Tüm hakları saklıdır.

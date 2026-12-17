# 🌙 Ay Bahçesi

![Ay ışığında laleler, süsenler ve zambakların arasında çiçek sulayan altın bir peri](assets/ay-bahcesi-kapak.webp)

**Elini kaldır, bir çiçek dik. Sulamayı periye bırak.**

Ay Bahçesi, tarayıcıda kendi suluboya bahçeni büyütebildiğin küçük bir deney. Kamera elini takip ediyor. İki parmağını birleştirdiğinde ekranda bir çiçek büyüyor, altın bir peri gelip onu suluyor.

[**Ay Bahçesi’ni tarayıcıda aç**](https://samasarvii.github.io/ay-bahcesi/)

## Nasıl oynanır?

| Ne yapmak istiyorsun? | Nasıl? |
| --- | --- |
| Bahçeye hemen çiçek dik | Ekrana tıkla ya da dokun. |
| Elinle çiçek dik | **Kamerayı aç** düğmesine bas, izin ver ve iki parmağını birleştir. |
| Rüzgâr çıkar | Elini yana savur ya da **Rüzgâr** düğmesine bas. |
| Baştan başla | **Temizle** düğmesine bas. |

Kamera isteğe bağlı. El takibi tarayıcında çalışır ve uygulama mikrofon izni istemez.

## Bilgisayarında çalıştır

Python 3 varsa bu klasörde aşağıdaki komutu çalıştır ve [localhost:8000](http://localhost:8000) adresini aç.

```sh
python -m http.server 8000
```

Windows'ta `python` komutu bulunmazsa `py -m http.server 8000` kullanabilirsin. El takibi için tarayıcının kamera iznine ihtiyacı var. GitHub Pages üzerinden yayınladığında siteyi HTTPS adresinden aç.

## Nasıl yapıldı?

Çiçekler, peri ve rüzgâr animasyonları HTML Canvas ve JavaScript ile çiziliyor. Parmak hareketlerini MediaPipe Hand Landmarker algılıyor. Görseller ve model dosyaları `index.html` içinde, bu yüzden uygulamayı çalıştırmak için paket kurman gerekmiyor. Gömülü MediaPipe lisans bildirimi de aynı dosyada.

Projeyi Instagram'da [@tech.ai.stuff](https://www.instagram.com/tech.ai.stuff/) hesabında paylaşıyorum.

# Fiş Görüntüleri için Ön İşleme Hattı

Dijital Görüntü Çözümleme dersi (Mehmet Akif Ersoy Üniversitesi, 2026-2027 Güz) dönem projesi.

Telefonla çekilmiş market fişlerini, OCR'a (optik karakter tanıma) hazır, temiz ikili görüntülere dönüştüren bir ön işleme hattı. Proje, farklı eşikleme yöntemlerini düzgün olmayan ışık, gölge, buruşukluk ve karışık arka plan gibi zor koşullarda karşılaştırır.

## Amaç

- Gri tonlamalı fiş görüntüsünde metni arka plandan ayırmak
- Global (Binary, Otsu, Triangle) ve adaptif (Mean, Gaussian) eşiklemeyi aynı veri üzerinde karşılaştırmak
- Morfolojik işlemlerle (açma, kapama) gürültüyü temizlemek ve kırık karakterleri birleştirmek
- Hangi koşulda hangi yöntemin daha iyi sonuç verdiğini tablolaştırmak

## Yöntem

1. **Okuma ve hazırlık:** `cv2.imread`, BGR'den gri tonlamaya dönüşüm, yeniden boyutlandırma
2. **Eşikleme:** `cv2.threshold` (BINARY, OTSU, TRIANGLE), `cv2.adaptiveThreshold` (MEAN_C, GAUSSIAN_C)
3. **Morfoloji:** `cv2.morphologyEx` (MORPH_OPEN, MORPH_CLOSE)
4. **Değerlendirme:** Yan yana görsel karşılaştırma ve koşullara göre sonuç tablosu

## Veri seti

Telefon kamerasıyla çekilmiş 15-20 market fişi. Planlanan koşullar:

- Düzgün ışık, düz zemin
- Gölgeli / tek taraftan ışık alan
- Buruşuk, katlanmış veya soluk mürekkepli
- Karışık arka plan

Fiş fotoğrafları kişisel bilgi içerebileceği için repoya yüklenmez, yerelde `data/` klasöründe tutulur.

## Klasör yapısı

```
data/        Fiş fotoğrafları (repoda yok)
notebooks/   Jupyter notebook'ları
outputs/     Üretilen çıktı görüntüleri
```

## Kurulum

```
conda create -n fis python=3.11
conda activate fis
pip install -r requirements.txt
jupyter notebook
```

## Durum

- [x] Proje konusu ve yöntem planı
- [x] Eşikleme ve morfoloji fonksiyonlarının ilk sürümü (sentetik gölgeli fiş ile test)
- [ ] Veri setinin toplanması
- [ ] Gerçek fişlerde eşikleme karşılaştırması
- [ ] Parametre ayarı (blok boyutu, C, kernel boyutu)
- [ ] Değerlendirme ve rapor

## Geliştirici

Ahmet Özcan, Bilişim Sistemleri ve Teknolojileri

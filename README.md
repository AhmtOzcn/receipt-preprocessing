# Fiş Görüntüleri için Ön İşleme Hattı

Dijital Görüntü Çözümleme dersi (Mehmet Akif Ersoy Üniversitesi, 2026-2027 Güz) dönem projesi.

## Konu

Telefonla çekilmiş market fişlerini OCR'a (optik karakter tanıma) hazır, temiz siyah-beyaz görüntülere dönüştüren bir ön işleme hattı. Proje, derste işlenen eşikleme ve morfolojik işlemleri gerçek fiş fotoğrafları üzerinde karşılaştırır: buruşuk kağıt, kırışık gölgeleri ve dokulu arka plan gibi zor koşullarda hangi yöntemin neden başarılı ya da başarısız olduğunu inceler.

## Yöntem

Tüm adımlar `notebooks/fis_on_isleme.ipynb` içinde, sırayla 14 kod hücresi olarak yer alır.

1. **Okuma ve hazırlık:** Görüntü gri tonlamaya çevrilir, en uzun kenar 1600 piksele indirilir.
2. **Global eşikleme:** Binary (127), Otsu ve Triangle karşılaştırılır.
3. **Adaptif eşikleme:** Mean ve Gaussian (blok boyutu 31, C = 20) karşılaştırılır.
4. **Morfolojik temizlik:**
   - Kağıt maskesi: Triangle + 25x25 kapama/açma + en büyük bölge + erozyon ile fiş arka plandan ayrılır.
   - Yazı temizliği: 2x2 kernel ile açma, kapama ve genişletme karşılaştırılır.

**Son hat:** Adaptif Gaussian → kağıt maskesi ile çarpma → 2x2 kapama

## Veri

Telefonla çekilmiş 4 market fişi (2 A101, 2 BİM), `data/` klasöründe (`fis1.jpg`-`fis4.jpg`). Fişler kahverengi kumaş üzerinde, bir kısmı buruşuk ve katlanmış.
Kart numarası, provizyon, onay ve referans numarası gibi kişisel bilgi içeren satırlar, fotoğraflar repoya yüklenmeden önce bulanıklaştırılmıştır.

## Sonuçlar

**Global eşiklemede bulunan eşik değerleri:**

| Fiş | Otsu | Triangle |
|---|---|---|
| fis1 | 155 | 176 |
| fis2 | 164 | 198 |
| fis3 | 157 | 185 |
| fis4 | 164 | 196 |

**Morfolojik işlemlerden sonra küçük parça sayısı** (5 pikselden küçük beyaz parçalar; gürültü ya da kopmuş harf parçası, az olan daha iyi):

| Fiş | Maske sonrası | Açma | Kapama | Genişletme |
|---|---|---|---|---|
| fis1 | 98 | 159 | 77 | 16 |
| fis2 | 24 | 43 | 16 | 5 |
| fis3 | 156 | 156 | 140 | 39 |
| fis4 | 36 | 45 | 27 | 8 |

## Bulgular

1. **Otsu yazıyı değil kağıdı buluyor.** Histogramda iki tepe var: arka plan (~100) ve kağıt (~220). Yazı pikselleri kendi tepesini oluşturamayacak kadar az olduğu için global yöntemler fişi arka plandan ayırıyor.
2. **Triangle kırışıkları yazı sanıyor.** Eşiği yüksek seçtiği için (176-198) buruşuk fişlerde kırışık gölgeleri beyaz leke olarak kalıyor.
3. **Adaptif eşikleme kağıt üzerinde en temiz sonucu veriyor** ama dokulu arka planı yoğun gürültüye dönüştürüyor.
4. **Global eşiklemenin "hatası" bir araca dönüştü.** Kağıdı bulma özelliği, büyük kernelli morfolojik işlemlerle birlikte kağıt maskesi olarak kullanıldı ve arka plan gürültüsü tamamen silindi.
5. **Açma, ince fiş yazısında beklenenin tersine çalışıyor.** Harfleri parçaladığı için küçük parça sayısını 4 fişin 3'ünde artırıyor, birinde değiştirmiyor. Kapama ise kopuk harfleri birleştirip yazıyı kalınlaştırmadan düzeltiyor. Genişletme parça sayısını en çok azaltıyor ama harfleri birbirine yapıştırma riski taşıyor.

## Sınırlamalar

- Veri seti 4 fişten oluşuyor; gölgeli ya da çok farklı arka planlı fişler denenmedi.
- Başarı, OCR ile okunan karakter sayısı yerine küçük parça sayısı ve görsel karşılaştırma ile değerlendirildi.
- Bulanıklaştırılan satırlardaki yazı işlenemediği için o bölgeler sonuçlara katkı vermiyor.

## Kurulum ve çalıştırma

```
pip install -r requirements.txt
jupyter notebook
```

Fotoğraflar `data/` klasöründe hazır; `notebooks/fis_on_isleme.ipynb` dosyasını açıp baştan sona çalıştırmanız yeterli. Kendi fişlerinizi denemek için `data/` klasörüne `.jpg` ya da `.png` olarak ekleyebilirsiniz.

## Geliştirici

Ahmet Özcan, Bilişim Sistemleri ve Teknolojileri

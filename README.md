# Fiş Görüntüleri için Ön İşleme Hattı

Dijital Görüntü Çözümleme dersi (Mehmet Akif Ersoy Üniversitesi, 2026-2027 Güz) dönem projesi.

## Konu

Telefonla çekilmiş market fişlerini OCR'a (optik karakter tanıma) hazır, temiz siyah-beyaz görüntülere dönüştüren bir ön işleme hattı. Proje, derste işlenen eşikleme ve morfolojik işlemleri gerçek fiş fotoğrafları üzerinde karşılaştırır: buruşuk kağıt, kırışık gölgeleri ve dokulu arka plan gibi zor koşullarda hangi yöntemin neden başarılı ya da başarısız olduğunu inceler.

## Yöntem

Tüm adımlar `notebooks/fis_on_isleme.ipynb` içinde, açıklamaları ve gözlemleriyle birlikte yer alır.

1. **Okuma ve hazırlık:** Görüntü gri tonlamaya çevrilir, en uzun kenar 1600 piksele indirilir.
2. **Global eşikleme:** Binary (127), Otsu ve Triangle karşılaştırılır.
3. **Adaptif eşikleme:** Mean ve Gaussian (blok boyutu 31, C = 20) karşılaştırılır.
4. **Morfolojik temizlik:**
   - Kağıt maskesi: Triangle + 25x25 kapama/açma + en büyük bölge + erozyon ile fiş arka plandan ayrılır.
   - Yazı temizliği: 2x2 kernel ile açma, kapama ve genişletme karşılaştırılır.

**Son hat:** Adaptif Gaussian → kağıt maskesi ile çarpma → 2x2 kapama

## Veri

Telefonla çekilmiş 4 market fişi (2 A101, 2 BİM). Fişler kahverengi kumaş üzerinde, bir kısmı buruşuk ve katlanmış.
Fotoğraflar kişisel bilgi içerebileceği için repoya yüklenmemiştir; notebook'u çalıştırmak için `data/` klasörüne konmaları gerekir.

## Sonuçlar

**Global eşiklemede bulunan eşik değerleri:**

| Fiş | Otsu | Triangle |
|---|---|---|
| fis1 | 156 | 177 |
| fis2 | 164 | 202 |
| fis3 | 158 | 187 |
| fis4 | 165 | 196 |

**Morfolojik işlemlerden sonra küçük parça sayısı** (5 pikselden küçük beyaz parçalar; gürültü ya da kopmuş harf parçası, az olan daha iyi):

| Fiş | Maske sonrası | Açma | Kapama | Genişletme |
|---|---|---|---|---|
| fis1 | 97 | 165 | 73 | 17 |
| fis2 | 20 | 48 | 12 | 3 |
| fis3 | 149 | 169 | 132 | 44 |
| fis4 | 36 | 46 | 27 | 9 |

## Bulgular

1. **Otsu yazıyı değil kağıdı buluyor.** Histogramda iki tepe var: arka plan (~100) ve kağıt (~220). Yazı pikselleri kendi tepesini oluşturamayacak kadar az olduğu için global yöntemler fişi arka plandan ayırıyor.
2. **Triangle kırışıkları yazı sanıyor.** Eşiği yüksek seçtiği için (177-202) buruşuk fişlerde kırışık gölgeleri beyaz leke olarak kalıyor.
3. **Adaptif eşikleme kağıt üzerinde en temiz sonucu veriyor** ama dokulu arka planı yoğun gürültüye dönüştürüyor.
4. **Global eşiklemenin "hatası" bir araca dönüştü.** Kağıdı bulma özelliği, büyük kernelli morfolojik işlemlerle birlikte kağıt maskesi olarak kullanıldı ve arka plan gürültüsü tamamen silindi.
5. **Açma, ince fiş yazısında beklenenin tersine çalışıyor.** Harfleri parçaladığı için küçük parça sayısını artırıyor. Kapama ise kopuk harfleri birleştirip yazıyı kalınlaştırmadan düzeltiyor. Genişletme parça sayısını en çok azaltıyor ama harfleri birbirine yapıştırma riski taşıyor.

## Sınırlamalar

- Veri seti 4 fişten oluşuyor; gölgeli ya da çok farklı arka planlı fişler denenmedi.
- Başarı, OCR ile okunan karakter sayısı yerine küçük parça sayısı ve görsel karşılaştırma ile değerlendirildi.

## Kurulum ve çalıştırma

```
pip install -r requirements.txt
jupyter notebook
```

Fiş fotoğraflarını `data/` klasörüne koyup `notebooks/fis_on_isleme.ipynb` dosyasını baştan sona çalıştırın.

## Geliştirici

Ahmet Özcan, Bilişim Sistemleri ve Teknolojileri

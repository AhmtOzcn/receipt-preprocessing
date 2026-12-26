# Fiş Görüntüleri için Ön İşleme Hattı

Dijital Görüntü Çözümleme dersi (Mehmet Akif Ersoy Üniversitesi, 2026-2027 Güz) dönem projesi.

## Konu

Telefonla çekilmiş market fişlerini OCR'a (optik karakter tanıma) hazır, temiz siyah-beyaz görüntülere dönüştüren bir ön işleme hattı. Proje, derste işlenen eşikleme ve morfolojik işlemleri gerçek fiş fotoğrafları üzerinde karşılaştırır: buruşuk kağıt, kırışık gölgeleri ve dokulu arka plan gibi zor koşullarda hangi yöntemin neden başarılı ya da başarısız olduğunu inceler. Yöntemlerin başarısı ayrıca doğru cevabı bilinen sentetik fişlerle sayısal olarak ölçülür. Açık renkli zemin ve ters çekilmiş fiş gibi zor durumlar da ele alınır.

## Yöntem

Tüm adımlar `notebooks/fis_on_isleme.ipynb` içinde, sırayla 19 kod hücresi olarak yer alır.

1. **Okuma ve hazırlık:** Görüntü gri tonlamaya çevrilir, en uzun kenar 1600 piksele indirilir.
2. **Global eşikleme:** Binary (127), Otsu ve Triangle karşılaştırılır.
3. **Adaptif eşikleme:** Mean ve Gaussian (blok boyutu 31, C = 20) karşılaştırılır.
4. **Morfolojik temizlik:**
   - Kağıt maskesi: Triangle + 25x25 kapama/açma + en büyük bölge + erozyon ile fiş arka plandan ayrılır.
   - Yazı temizliği: 2x2 kernel ile açma, kapama ve genişletme karşılaştırılır.
   - Fark görüntüsü: Açmanın sildiği pikseller kırmızıya, kapamanın eklediği pikseller yeşile boyanır.
5. **Açık zemin için gradyan maskesi:** Triangle maskesi görüntünün %90'ından fazlasını kaplıyorsa zemin açık renklidir ve maske çökmüştür. Bu durumda `MORPH_GRADIENT` ile kenarlar bulunur, 25x25 kapama ve en büyük bölge seçilir, her satırda en soldaki ve en sağdaki kenar arası boyanarak kağıt maskesi oluşturulur.
6. **Yön kontrolü:** Temizlenmiş görüntüye 5x5 aşındırma uygulanır. İnce yazı silinir, QR kod ve barkod gibi kalın bölgeler kalır. Kalın bölgeler fişin üst yarısındaysa fiş ters çekilmiştir ve `cv2.flip(..., -1)` ile 180 derece çevrilir.
7. **Kaydetme:** Temizlenmiş fişler `plt.imsave` ile `outputs/` klasörüne yazılır.
8. **Sentetik test:** `np.zeros` ve dilimleme ile doğru cevabı bilinen sahte bir fiş çizilir. Temiz, gölgeli, tuz-biber gürültülü ve açık zeminli olmak üzere 4 senaryo oluşturulur. Telefon kamerasının bulanıklığını taklit etmek için görüntü küçültülüp tekrar büyütülür. Ölçüt: doğruluk = (bulunan ve gerçek yazı piksellerinin kesişimi) / (birleşimi).

**Son hat:** Adaptif Gaussian → kağıt maskesi (gerekirse gradyan maskesi) → 2x2 kapama ve 1 piksel kayma düzeltmesi → yön kontrolü → kaydetme

### Ders konularıyla bağlantı

| Ders konusu | Projede kullanıldığı yer |
|---|---|
| Okuma, renk dönüşümü, boyutlandırma | Fişlerin hazırlanması, sentetik fişin bulanıklaştırılması |
| `cv2.flip`, `plt.imsave` | Ters fişin çevrilmesi, çıktıların kaydedilmesi |
| Eşikleme (global ve adaptif) | Yazının ve kağıdın bulunması |
| Erozyon, genişletme, açma, kapama | Kağıt maskesi, yazı temizliği, yön kontrolü |
| `MORPH_GRADIENT` | Açık zeminde kağıt kenarlarının bulunması |
| `np.zeros` ve dilimleme ile görüntü oluşturma | Sentetik fiş |
| Koordinat bulup renk değiştirme | Fark görüntüsü |
| `np.random.randint` ile gürültü ekleme | Sentetik fişin gürültülü senaryosu |

## Veri

Telefonla çekilmiş 4 market fişi (2 A101, 2 BİM), `data/` klasöründe (`fis1.jpg`-`fis4.jpg`). Fişler kahverengi kumaş üzerinde, bir kısmı buruşuk ve katlanmış.
Kart numarası, provizyon, onay ve referans numarası gibi kişisel bilgi içeren satırlar, fotoğraflar repoya yüklenmeden önce bulanıklaştırılmıştır.

Temizlenmiş çıktılar `outputs/` klasöründedir. Sentetik fişler notebook içinde her çalıştırmada aynı şekilde üretilir.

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

**Fark görüntüsü (fis1):** Kayma düzeltildikten sonra açma 4043 yazı pikselini siliyor, kapama 815 piksel ekliyor.

**Açık zemin testi:** fis2'nin arka planı açık griye çevrildi. Triangle maskesi görüntünün %100'ünü kapladı (çöktü), gradyan maskesi %33'ünü kapladı (kağıdın kendisi). Kağıt dışında yazı sanılan piksel sayısı 1080'den 0'a indi.

**Yön testi:** 4 fişin düz ve 180 derece çevrilmiş halleri denendi, 8 durumun 8'inde de doğru karar verildi.

**Sentetik test, doğruluk (%):**

| Senaryo | Binary | Otsu | Triangle | Adaptif Mean | Adaptif Gaussian | Bizim yöntem |
|---|---|---|---|---|---|---|
| Temiz | 5.7 | 7.3 | 6.8 | 34.8 | 53.0 | **75.9** |
| Gölgeli | 6.0 | 4.9 | 6.1 | 36.2 | 55.4 | **72.8** |
| Gürültülü | 5.7 | 7.3 | 6.7 | 32.7 | **46.9** | 46.4 |
| Açık zemin | 70.7 | **75.8** | 7.1 | 58.3 | 73.4 | 75.7 |

Sentetik fiş bulanıklaştırıldığı için hiçbir yöntem %100'e ulaşamıyor: bulanık harfler, doğru cevaptaki 2 piksellik çizgilerden daha kalın çıkıyor.

## Bulgular

1. **Otsu yazıyı değil kağıdı buluyor.** Histogramda iki tepe var: arka plan (~100) ve kağıt (~220). Yazı pikselleri kendi tepesini oluşturamayacak kadar az olduğu için global yöntemler fişi arka plandan ayırıyor.
2. **Triangle kırışıkları yazı sanıyor.** Eşiği yüksek seçtiği için (176-198) buruşuk fişlerde kırışık gölgeleri beyaz leke olarak kalıyor.
3. **Adaptif eşikleme kağıt üzerinde en temiz sonucu veriyor** ama dokulu arka planı yoğun gürültüye dönüştürüyor.
4. **Global eşiklemenin "hatası" bir araca dönüştü.** Kağıdı bulma özelliği, büyük kernelli morfolojik işlemlerle birlikte kağıt maskesi olarak kullanıldı ve arka plan gürültüsü tamamen silindi.
5. **Açma, ince fiş yazısında beklenenin tersine çalışıyor.** Harfleri parçaladığı için küçük parça sayısını 4 fişin 3'ünde artırıyor, birinde değiştirmiyor. Kapama ise kopuk harfleri birleştirip yazıyı kalınlaştırmadan düzeltiyor. Genişletme parça sayısını en çok azaltıyor ama harfleri birbirine yapıştırma riski taşıyor.
6. **2x2 çekirdek görüntüyü 1 piksel kaydırıyor.** Fark görüntüsünde kapamanın binlerce pikseli "sildiği" görüldü, oysa kapama hiçbir pikseli silmez. Sebep: 2x2 çekirdeğin tam bir merkezi yok ve OpenCV'de açma ile kapamanın sonucu 1 piksel sağ-alta kayıyor. Kayma dilimleme ile geri alındı (`ikili[:-1, :-1] = ikili[1:, 1:]`). Parça sayıları kaymadan etkilenmediği için 5. bulgudaki tablo geçerli.
7. **Sentetik test kağıt maskesinin neden gerekli olduğunu sayıyla gösteriyor.** Koyu zeminde global yöntemler zemini de yazı sanıyor (%5-7). Adaptif yöntemler zemin dokusunu gürültüye çeviriyor (%33-55). Temiz ve gölgeli senaryoda kağıt maskeli yöntemimiz açık ara en iyisi (%73-76). Açık zeminde ise Otsu ile neredeyse aynı (%75.8 ve %75.7).
8. **Gölge yöntemimizi az etkiliyor** (%75.9'dan %72.8'e). Kaybın görünen sebebi, gölge sınırında oluşan dikey çizgi.
9. **Tuz-biber gürültüsü en büyük zayıflığımız** (%46.4, adaptif Gaussian'ın biraz gerisinde). Zemindeki beyaz noktalar kağıt maskesindeki 25x25 kapama ile birleşip zemini de kağıt gibi gösteriyor, kağıttaki siyah noktalar da yazı sanılıyor. Telefonla çekilen fotoğraflarda bu tür gürültü pek görülmüyor.
10. **Gradyan maskesi, Triangle'ın açık zeminde çöktüğü durumu kurtarıyor.** Kağıt açık zeminden çok az parlak olsa bile kenarlarında parlaklık değişimi oluyor ve `MORPH_GRADIENT` bu değişimi yakalıyor.
11. **Yön kontrolü barkod ya da QR kod olan fişlerde çalışıyor.** fis1 ve fis3'te QR kod yok ama alttaki barkod yeterli oldu.

## Sınırlamalar

- Veri seti 4 gerçek fişten oluşuyor. Açık zemin ve ters çekim gerçek fotoğrafla değil, mevcut fotoğraflar değiştirilerek test edildi.
- Sentetik fişteki harfler düz çizgilerden oluşuyor, gerçek yazıdan daha basit.
- Yön kontrolü barkodu ya da QR kodu olmayan fişte yanılabilir ve sadece 180 derece ters çekimi düzeltir (90 derece dönük fişler düzeltilmez).
- Tuz-biber gürültüsünde kağıt maskesi bozuluyor (Bulgu 9).
- Başarı, OCR ile okunan karakter sayısıyla ölçülmedi.
- Bulanıklaştırılan satırlardaki yazı işlenemediği için o bölgeler sonuçlara katkı vermiyor.

## Kurulum ve çalıştırma

```
pip install -r requirements.txt
jupyter notebook
```

Fotoğraflar `data/` klasöründe hazır; `notebooks/fis_on_isleme.ipynb` dosyasını açıp baştan sona çalıştırmanız yeterli. Temizlenmiş fişler `outputs/` klasörüne kaydedilir. Kendi fişlerinizi denemek için `data/` klasörüne `.jpg` ya da `.png` olarak ekleyebilirsiniz.

## Geliştirici

Ahmet Özcan, Bilişim Sistemleri ve Teknolojileri

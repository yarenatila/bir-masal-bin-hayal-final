# Bir Masal, Bin Hayal
[🌐 Web Sitesini Ziyaret Et](https://yarenatila.github.io/bir-masal-bin-hayal-final/)

Medipol Üniversitesi · Görsel İletişim Tasarımı · Programlamaya Giriş final projesi

Sekiz masalı bir araya getiren bu sitede okuyucu haritadan bir masal seçebilir, metindeki işaretli sözcüklerin anlamını öğrenebilir ve benzer kelimeler kullanan başka bir masala geçebilir.

## Siteyi açma

[index.html](index.html), [style.css](style.css) ve [script.js](script.js) aynı klasörde bulunur. Tarayıcıda index.html dosyasını açın. Kurulum gerekmez. Sözlükten canlı veri almak için internet bağlantısı gerekir.

- Masal Haritası ve Masal Sandığı üzerinden masalları keşfedin. Başlığa göre arama yapabilir ve temalara göre filtreleyebilirsiniz.
- Haftanın Yıldızı ve rastgele seçim düğmesi farklı bir başlangıç önerir. Favoriler kullanılan tarayıcıda saklanır.
- Okuma sayfasında yazı boyutunu ayarlayabilir, masaldaki bir kararı değerlendirebilir ve masalın ana düşüncesini okuyabilirsiniz.
- Okuma Pusulası'nda benzerlik haritası ile kelime ağı arasında geçiş yapabilirsiniz. Her grafiğin altında verilerin metin sürümü de bulunur.

## Masalın içinde sözlük

[TDK Güncel Türkçe Sözlük](https://sozluk.gov.tr/) okuyucunun hikâyeden ayrılmadan bir sözcüğün bağlama uygun anlamını öğrenebilmesi için seçildi.

Gökten Düşen Üç Elma masalında **filiz** veya **hazineleri**, Kırmızı Uçurtma Masalı’nda **Çıtaların** sözcüğüne tıklayın. Kod, işaretli biçimi sözlük maddesine dönüştürür. Örneğin “hazineleri” için “hazine” sorgulanır.

[script.js](script.js) içindeki `masalKelimesiniGetir` fonksiyonu `fetch` ile [örnek filiz sorgusuna](https://sozluk.gov.tr/gts?ara=filiz) benzer bir GET isteği gönderir. JSON yanıtındaki madde adı ve `anlamlarListe` alanı kontrol edilir. “Filiz” için tohum, tomurcuk veya sürgünle ilgili anlam seçilir. Başarılı sonuç aynı sayfa oturumunda tekrar kullanılır.

**Canlı veriyi kontrol etmek için** sayfayı yenileyin, tarayıcının geliştirici araçlarında Ağ / Network panelini açın ve “filiz”e tıklayın. `gts?ara=filiz` isteğinin yanıtını ekrandaki tanımla karşılaştırın. Başarılı yanıtta “Kaynak: TDK Güncel Türkçe Sözlük” bağlantısı görünür. “Masaldaki anlamı” ve “Tekrar dene” görünüyorsa yerel ipucu gösteriliyordur. Bu durumda canlı veri alınmış veya uygun anlam seçilmiş sayılmaz.

## Metin analizi

[Python defteri](Masal-Analizi-Kontrollu.ipynb) sekiz masalın tam metnini içerir. Başlıklar ve özetler analize katılmaz. Analiz için Google Colab’da defteri açıp tüm hücreleri sırayla çalıştırın. Site dosyalarını da güncellemek için çalıştırmadan önce üç web dosyasını Colab’ın Dosyalar paneline yükleyin. İndirilen Masal-Analizi.zip içindeki site klasörü güncellenmiş kopyaları içerir.

1. Türkçe büyük ve küçük harfleri düzenledikten sonra bu masallar için hazırlanmış sözlükle çekimli biçimler birleştirilir. “Delikanlı” 10 kez, “delikanlının” 5 kez geçer. Birleştirilmiş sıklık 15’tir.
2. Sık kullanılan işlev sözcükleri elenir. Python Counter ve pandas ile kullanım sayıları hesaplanır. 2.326 kullanımdan 1.704’ü analizde kalır.
3. NumPy ile TF-IDF ağırlıkları ve 28 farklı masal çifti için kosinüs benzerliği hesaplanır. Puan, kosinüs benzerliğinin 100 katıdır.
4. Matplotlib ve Pillow ile grafikler ve kelime bulutları üretilir. Harita ve ağ Okuma Pusulası’nda, uçurtma biçimindeki bulut ilgili masalın altında görünür.

### Hangi masallar ortak sözcükler kullanıyor?

| Masallar | Puan / 100 | En çok katkı yapan sözcükler |
| --- | ---: | --- |
| Ayşecik ile Yasemin Sultan ve Kıymetli Tuz | 22,67 | kız, saray, baba |
| Dipsiz Kuyu ve Sihirli Nar | 20,64 | kardeş, yolculuk, bulmak |
| Dipsiz Kuyu ve Vadideki Nine | 20,57 | delikanlı, nine, göstermek |

İlk çiftte kız, baba ve saray iki farklı aile hikâyesini birbirine bağlıyor. Ayşecik’in babası saraya süt götürürken Kıymetli Tuz’daki baba padişahtır. Sözcüklerin ortak olması karakterlerin aynı rolü oynadığı anlamına gelmez. Sonuçlar bu sekiz anlatıma ve kullanılan sözlüğe özgüdür.

![Sekiz masalın sözcük benzerliği](03-benzerlik.png)

Depo ana dizininde beş görsel, yedi CSV tablosu ve bağımsız [Okuma Pusulası](https://yarenatila.github.io/bir-masal-bin-hayal-final/Okuma-Pusulasi.html) sayfası bulunur.

[Sözlük](06-sozluk.csv) temel biçimleri, [kullanım tablosu](07-kullanimlar.csv) her kullanımın bağlamını ve hesaba katılıp katılmadığını gösterir.

## Kaynaklar ve katkılar

Masallar [Masal Oku](https://www.masaloku.net/) sitesindeki hikâyelerden hareketle yeniden anlatıldı. Her masalın kaynak bağlantısı sitedeki Kaynakça bölümünde ve okuma sayfasında yer alır. Sözlük kaynağı TDK Güncel Türkçe Sözlük’tür. İki masalın illüstrasyonlarında, kod ve analiz düzenlemelerinde ve proje belgelerinin hazırlanmasında yapay zekâ desteği kullanıldı.

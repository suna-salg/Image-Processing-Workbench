# Image Processing Workbench

## İçerik stratejisi

Bu case study’nin ana anlatı merkezi, farklı görüntü işleme algoritmalarını tek bir tarayıcı tabanlı çalışma akışında birleştiren küçük fakat bütünlüklü sistemdir. Anlatı; istemci ile sunucu arasındaki Base64 görüntü sözleşmesi, doğrulama ve PNG kodlamasını ortaklaştıran işleme hattı, tarayıcı belleğinde yönetilen geri alma/ileri alma geçmişi ve normal filtrelerden ayrılan sürekli kamera akışı eksenlerinde ilerler. Repository kişisel motivasyon, geliştiricinin en çok zorlandığı bölüm, kişisel öğrenimler veya kararların öznel gerekçeleri hakkında bilgi vermediği için bu başlıklar kullanılmaz. Bunun yerine kararların kodda görülebilen etkileri ve sınırları nesnel biçimde değerlendirilir. İçerik; işverenler ve teknik değerlendiriciler için ortak sözleşme kurma, tekrar eden sunucu davranışını merkezileştirme, durum geçişlerini yönetme, kaynak yaşam döngüsünü ele alma ve mevcut uygulamadaki teknik borcu somutlaştırma sinyallerini öne çıkarır. Doğrulanmamış performans, kullanım ve etki iddialarına yer verilmez.

---

## Tek cümlelik proje tanımı

Tarayıcıdan yüklenen görüntülere ortak bir Flask işleme hattı üzerinden OpenCV filtreleri uygulayan, geçmiş yönetimi ve kamera akışı sunan deneysel çalışma alanı.

---

## Ana sayfa proje özeti

Image Processing Workbench, görüntü işleme tekniklerini yerelde öğrenmek, denemek ve sonuçları görsel olarak karşılaştırmak için geliştirilmiş Flask tabanlı bir web uygulamasıdır. Kullanıcı bir görüntüyü seçerek veya sürükleyip bırakarak yükler; arayüz güncel görüntüyü Base64 içeren bir JSON isteğiyle ilgili API uç noktasına gönderir. Sunucu girdiyi doğrular, OpenCV dönüşümünü uygular ve sonucu PNG olarak döndürür. Doğrulama, dönüşüm ve hata yanıtlarını ortaklaştıran `process_image` hattı, operasyonlar arasındaki tekrarı sınırlar. İşlenmiş durumların istemci tarafında saklanması geri alma, ileri alma, sıfırlama ve orijinal–işlenmiş karşılaştırmasını mümkün kılar; ortaya indirilebilir bir PNG ve ayrıca Haar cascade işaretlemeli kamera akışı çıkar.

---

## Case study

### Projenin amacı

Image Processing Workbench, yaygın bilgisayarlı görü yöntemlerini ayrı betikler yerine tek bir tarayıcı arayüzünde denemeyi amaçlayan bir öğrenme ve hızlı görsel test uygulamasıdır. Kapsam; bulanıklaştırma, keskinleştirme, gamma düzeltme, eşikleme, kenar ve köşe tespiti işlemlerinin yanı sıra web kamerasından yüz tespitini içerir. Proje bir görüntü düzenleyicinin kalıcı belge modelini veya üretim ölçeğindeki medya altyapısını kurmaya çalışmaz; yerelde çalıştırılabilen, işlemlerin sonuçlarını art arda görmeyi sağlayan bir çalışma alanı sunar.

### Ortaya çıkan çalışma alanı

Akış dosya seçimi ya da sürükle-bırak ile başlar. Tarayıcı, dosya türünü ve boyutunu kontrol ettikten sonra görüntüyü veri URL’si olarak belleğe alır. Kullanıcı bir işlem seçtiğinde güncel işlenmiş görüntü JSON gövdesinde Flask uç noktasına gider; böylece her yeni filtre bir önceki sonucun üzerine uygulanabilir. Dönen PNG hem önizlemeyi hem de düzenleme geçmişini günceller. Kullanıcı orijinal ve işlenmiş görünüm arasında geçiş yapabilir, geçmişte geri veya ileri ilerleyebilir, başlangıç görüntüsüne dönebilir ve son durumu indirebilir.

Kamera modu bu istek–yanıt akışından ayrılır. `/video-feed`, sunucunun eriştiği kameradan kareleri okur, Haar cascade ile bulunan yüzleri dikdörtgenle işaretler ve JPEG karelerini çok parçalı HTTP yanıtı olarak tarayıcıya aktarır. Mod kapatıldığında arayüz akış kaynağını kaldırıp dosya önizlemesine döner.

### Teknik yapı

Uygulama üç belirgin sorumluluk alanına ayrılır. Flask katmanı statik dosyaları sunar, görüntü API’sini tanımlar ve kamera akışını üretir. Pillow, gelen baytların gerçekten açılabilir bir görüntü olduğunu doğrular; NumPy görüntüyü işlem dizisine dönüştürür; OpenCV renk dönüşümlerini, filtreleri, özellik tespitini ve çıktı kodlamasını yürütür. Framework kullanılmayan JavaScript katmanı dosya okuma, API çağrıları, işlem kilidi, önizleme ve geçmiş durumunu yönetir. HTML ve responsive CSS ise araçları işlev gruplarına ayıran iki bölümlü çalışma alanını oluşturur.

Kalıcı veri katmanı yoktur. Orijinal görüntü, güncel görüntü ve bütün geçmiş tarayıcı belleğinde; işlem sırasındaki ara görüntü ise yalnızca istek süresince sunucu belleğinde tutulur. Bu seçim yerel kullanım akışını sadeleştirirken oturumlar arası devamlılık sağlamaz.

### Öne çıkan teknik kararlar

#### Ortak görüntü işleme hattı

Filtre uç noktaları yalnızca kendi dönüşüm fonksiyonlarını tanımlar ve bunu `process_image` fonksiyonuna verir. Ortak fonksiyon isteği ayrıştırır, görüntüyü doğrular, dönüşümü çalıştırır, çıktıyı PNG’ye kodlar ve hata yanıtını üretir. Böylece Base64 çözme ve hata yönetimi her algoritmada yeniden yazılmaz. Buna karşılık dönüşümlerin route içinde iç içe fonksiyonlar olarak tanımlanması, algoritmaları HTTP katmanından bağımsız birim test etmeyi zorlaştırır.

#### Tek veri sözleşmesiyle zincirlenebilir işlemler

İstemci ve sunucu, görüntüyü Base64 taşıyan JSON ile PNG çıktısı etrafında birleşir. Sunucu RGB ve gri tonlu girdileri ortak biçime getirir; kayan noktalı Sobel çıktısı gibi sonuçları da kodlamadan önce 8 bit aralığına normalize eder. Aynı sözleşmenin bütün filtrelerde kullanılması işlemleri zincirlenebilir kılar. Trade-off, Base64 kodlamanın veri boyutunu büyütmesi ve büyük görüntülerin hem istemci hem sunucu belleğinde kopyalanmasıdır.

#### Dallanabilen istemci geçmişi

Geçmiş, veri URL’lerinden oluşan bir dizi ve etkin indekle tutulur. Geri alındıktan sonra yeni filtre uygulanırsa ileri durumlar kesilir; bu davranış doğrusal düzenleme geçmişinde beklenen dallanmayı açıkça yönetir. Sunucu tarafında oturum gerektirmeyen bu yaklaşım basittir, ancak geçmiş uzunluğu veya toplam bellek için sınır tanımlanmadığından büyük görüntülerle kaynak tüketimi artabilir.

### Uygulamanın dikkat gerektiren teknik noktaları

Girdi doğrulaması iki katmanda yürür: tarayıcı MIME türü ve dosya boyutunu erken kontrol eder; sunucu ise JSON yapısını, `image` alanını, Base64 bütünlüğünü ve Pillow ile gerçek görüntü içeriğini doğrular. Sunucudaki 8 MB sınır bütün HTTP gövdesine uygulanırken tarayıcı aynı sınırı ham dosyaya uygular. Base64 büyümesi nedeniyle sınıra yakın geçerli bir dosya sunucuda 413 yanıtına dönüşebilir; ikili `multipart/form-data` aktarımı veya uyumlu eşik hesaplaması bu sınırı daha tutarlı kılabilir.

Kamera akışında `try/finally` kullanılması bağlantı sona erdiğinde `VideoCapture` kaynağının bırakılmasını sağlar. Ancak kamera tarayıcı aygıtından değil Flask sürecinin çalıştığı makineden açılır. Bu nedenle özellik yerel çalışmada anlamlıdır; uzak dağıtımda kullanıcının kamerasına erişen bir tarayıcı akışıyla aynı davranışı vermez.

### Sonuç

Repository’deki uygulama, tek bir yüklemeden başlayarak art arda filtre uygulama, sonucu orijinalle karşılaştırma, düzenleme geçmişinde gezinme, sıfırlama ve PNG indirme akışını aynı arayüzde tamamlar. On farklı görüntü işleme uç noktası ortak doğrulama ve kodlama hattını kullanır. Geçersiz JSON, eksik görüntü, bozuk Base64, açılmayan dosya, geçersiz gamma ve aşırı büyük istekler için tanımlı hata yanıtları bulunur. Ayrı kamera uç noktası da kaynak temizliği içeren sürekli yüz tespiti akışı üretir.

### Geriye dönük teknik değerlendirme

Yapının güçlü tarafları, filtre eklemek için tekrar kullanılabilir bir sunucu hattı sunması, istemci durum geçişlerini küçük ve okunabilir fonksiyonlarla ayırması ve görüntü doğrulamasını yalnızca dosya uzantısına bırakmamasıdır. Git geçmişi de uygulamanın önce API ve doğrulama davranışı, ardından geçmiş kontrolleri ve çalışma alanı düzeni üzerinden geliştirildiğini gösterir.

En belirgin iyileştirme alanı otomatik test eksikliğidir: doğrulama dalları, her dönüşümün çıktı biçimi ve geçmiş davranışı için regresyon testleri eklenebilir. İkinci olarak geçmişe adet veya bellek bütçesi konması, büyük Base64 durumlarının sınırsız birikmesini önleyebilir. Üçüncü olarak dosya aktarım sözleşmesi ile kamera mimarisi hedef dağıtım ortamına göre yeniden ele alınabilir; ikili yükleme aktarım maliyetini azaltırken tarayıcı taraflı kamera yakalama uzak kullanım senaryosunu destekleyebilir. Bunlar mevcut yerel deney akışını geçersiz kılmaz, fakat uygulamanın daha geniş kullanıma açılması halinde belirginleşecek trade-off’lardır.

---

## Teknolojiler ve görevleri

| Teknoloji | Projedeki görevi |
|---|---|
| Python | HTTP katmanı ile görüntü dönüşümlerini aynı yerel uygulamada çalıştırır. |
| Flask | Statik arayüzü, filtre uç noktalarını, hata yanıtlarını ve kamera akışını sunar. |
| OpenCV | Filtreleme, eşikleme, kenar/köşe tespiti, yüz tespiti ve çıktı kodlamasını gerçekleştirir. |
| Pillow | Base64’ten çözülen baytların geçerli görüntü olup olmadığını denetler ve renk modunu normalize eder. |
| NumPy | Görüntüleri işlem dizilerine dönüştürür; kernel ve piksel tabanlı hesaplamaları taşır. |
| JavaScript | Dosya yükleme, API istekleri, işlem kilidi, karşılaştırma ve geri alma/ileri alma durumunu yönetir. |
| HTML | Araç gruplarını, yükleme alanını, önizlemeyi ve erişilebilir kontrol adlarını tanımlar. |
| CSS | İki panelli çalışma alanını, durum görünümlerini ve responsive yerleşimi oluşturur. |

---

## İşveren açısından öne çıkan teknik sinyaller

- Birden fazla görüntü algoritmasını ortak doğrulama, dönüşüm ve kodlama hattı altında birleştirme.
- İstemci ile sunucu arasında zincirlenebilir işlemleri destekleyen tutarlı görüntü sözleşmesi kurma.
- Geri alma sonrasında yeni işlem uygulandığında ileri dalı kesen açık durum ve geçmiş yönetimi.
- Sürekli kamera akışında bağlantı yaşam döngüsüyle birlikte donanım kaynağını temizleme.

---

## Görsel kanıt önerileri

| Görselin göstereceği içerik | Desteklediği teknik iddia | Önerilen alt metin | Görsel türü |
|---|---|---|---|
| Görsel yüklenmiş çalışma alanı ve işlev gruplarına ayrılmış araç paneli | Tek akışta birden fazla görüntü işleme ailesinin sunulması | Image Processing Workbench yükleme, filtre ve önizleme alanları | Uygulama ekran görüntüsü |
| Aynı görüntünün orijinal ve Canny uygulanmış durumları | Orijinal–işlenmiş karşılaştırma ve kenar tespiti çıktısı | Orijinal görüntü ile Canny kenar tespiti sonucunun karşılaştırması | Önce–sonra karşılaştırması |
| Yükleme, Base64 JSON isteği, doğrulama, OpenCV dönüşümü ve PNG yanıtı | Ortak görüntü sözleşmesi ve merkezi işleme hattı | Tarayıcıdan OpenCV dönüşümüne uzanan görüntü veri akışı | Veri akışı diyagramı |
| Üç ardışık filtre sonrası geri al/ileri al kontrolleri | İstemci tarafında doğrusal geçmiş ve durum geri yükleme | Ardışık görüntü durumları arasında geri alma ve ileri alma | Uygulama ekran görüntüsü |
| Yüzlerin dikdörtgenle işaretlendiği kamera görünümü | Haar cascade kullanan çok parçalı JPEG akışı | Kamera akışında Haar cascade ile işaretlenen yüzler | Uygulama ekran görüntüsü |
| Geçersiz dosya veya 8 MB sınırı için gösterilen hata durumu | İstemci ve sunucu katmanlarındaki girdi doğrulaması | Geçersiz görüntü yüklemesine verilen doğrulama geri bildirimi | Hata durumu ekranı |

---

## Eksik fakat gerekli bilgiler

- Projenin güncel durumu ve hedeflenen dağıtım ortamı
- Canlı demo bağlantısı ve portfolyoda kullanılabilecek gerçek ekran görüntüleri
- Kişisel motivasyon, bilinçli karar gerekçeleri ve geliştiricinin kendi geriye dönük değerlendirmesi
- Otomatik test sonuçları ve ölçülmüş performans ya da bellek kullanımı
- Yeniden kullanım ve dağıtım koşullarını açıklayan lisans

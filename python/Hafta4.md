# HAFTA 4

## 1. docker

**docker nedir, neden kullanılır?**
bir programı ihtiyacı olan her şeyle beraber (kütüphaneler, sürümler, ayarlar) paketleyip her bilgisayarda aynı şekilde çalıştırmaya yarıyor. ekipte herkesin bilgisayarı farklı olunca "bende çalışıyordu ya" durumu çıkıyor, docker bunu bitiriyor. bir de bilgisayarımı kirletmiyor: bir şey denemek istersem container'da denerim, beğenmezsem silerim.

sanal makineye benziyor ama ondan çok daha hafif. sanal makine koca bir işletim sistemi çalıştırıyor, docker ise bilgisayarın kendi çekirdeğini (kernel) kullanıyor. o yüzden saniyeler içinde açılıyor.

**image nedir?**
hazır kalıp gibi bir şey. içinde işletim sistemi katmanı, kurulu paketler ve kod var. kendi başına çalışmıyor, sadece duruyor ve değiştirilemiyor (salt okunur). image'ları docker hub'dan indirebiliyoruz ya da dockerfile yazıp kendimiz oluşturabiliyoruz.

**container nedir?**
image'ın çalışan hâli. image'ı çalıştırınca container oluşuyor. içine girip komut çalıştırabiliyorum, dosya oluşturabiliyorum.

**farkı?**
image tarif, container o tariften yapılan yemek. bir tariften istediğim kadar yemek yaparım, yani bir image'dan birden fazla container açabilirim. container'ı silince içinde yaptığım değişiklikler de gidiyor ama image yerinde duruyor.

**kullandığım temel komutlar:**

~~~bash
docker pull ubuntu              # image indir
docker images                   # elimdeki image'lar
docker run -it ubuntu bash      # image'dan container açıp içine gir
docker ps                       # çalışan container'lar
docker ps -a                    # durmuş olanlar dahil hepsi
docker stop <id>                # container'ı durdur
docker rm <id>                  # container'ı sil
docker rmi <image>              # image'ı sil
~~~

---

## 2. sensörler ve ros

### sensörler

**3D LiDAR**
etrafa lazer atıyor, ışığın geri dönme süresinden mesafeyi hesaplıyor. dönerek etrafın 3b haritasını çıkarıyor, buna **nokta bulutu (point cloud)** deniyor. engelleri, yayaları ve araçları çok net görüyor, mesafeyi de hassas ölçüyor. ışığa ihtiyacı yok, gece de çalışıyor. ama renk göremediği için levha okuyamıyor. yoğun yağmurda ve siste de performansı düşüyor.
ros'ta verisi `sensor_msgs/PointCloud2` tipinde geliyor.

**ZED 2 kamera**
stereo kamera, yani insan gözü gibi iki lensi var. iki görüntü arasındaki farktan derinliği hesaplıyor. hem normal renkli görüntü hem **derinlik haritası** veriyor, yaklaşık 20 metreye kadar derinlik ölçebiliyor. içinde imu, barometre ve manyetometre de var. renk gördüğü için levha okuma, şerit takibi ve nesne tanımada kullanılıyor. dezavantajı ışığa bağlı olması, karanlıkta zorlanıyor.
ros'ta görüntüsü `sensor_msgs/Image` olarak geliyor.

**GPS**
uydulardan gelen sinyallerle aracın dünyadaki konumunu (enlem, boylam, yükseklik) veriyor. normal gps birkaç metre şaşabiliyor. rtk gps gibi düzeltmeli sistemlerle bu hata santimetreye kadar iniyor. tünelde, kapalı alanda ve yüksek binaların arasında sinyal bozuluyor.
ros'ta verisi `sensor_msgs/NavSatFix` tipinde.

**IMU**
içinde ivmeölçer (accelerometer) ve jiroskop (gyroscope) var, bazılarında manyetometre de oluyor. aracın ivmesini, dönüş hızını ve hangi yöne baktığını ölçüyor. çok hızlı veri veriyor (yüzlerce hz) ve dışarıdan sinyale ihtiyacı yok. ama zamanla küçük hatalar birikip büyüyor, buna **drift** deniyor. o yüzden tek başına kullanılmıyor, gps'le birleştiriliyor. gps yavaş ama uzun vadede doğru, imu hızlı ama zamanla kayıyor. ikisi birbirinin açığını kapatıyor.
ros'ta verisi `sensor_msgs/Imu` tipinde.

### ros

**ros (robot operating system)**
adı işletim sistemi ama değil. ubuntu üstünde çalışan bir yazılım çerçevesi (framework). robotun parçalarının (sensörler, motorlar, algoritmalar) birbiriyle konuşmasını sağlıyor. her şeyi sıfırdan yazmak yerine hazır paketleri kullanabiliyoruz.

- **ros 1:** eski sürüm. çalışması için önce `roscore` (master) açmak gerekiyor, her şey ona bağlanıyor.
- **ros 2:** yeni sürüm. master yok, node'lar dds ile birbirini kendisi buluyor. daha güvenilir ve gerçek zamanlı işlere daha uygun. artık ros 2 kullanılıyor.

**rviz**
görselleştirme aracı. lidar nokta bulutunu, kamera görüntüsünü, robotun konumunu ve haritayı ekranda görmemi sağlıyor. kısacası robotun dünyayı nasıl gördüğünü gösteriyor.

**gazebo**
simülasyon ortamı. fiziği, robotu ve sensörleri sanal bir dünyada simüle ediyor. kodu önce burada deniyoruz, çalışırsa gerçek araca geçiyoruz. böylece aracı kırma riski olmuyor.

> **rviz veriyi gösterir, gazebo dünyayı simüle eder.** ikisi genelde birlikte açılıyor: gazebo sahte sensör verisi üretiyor, rviz o veriyi gösteriyor.

**node nedir?**
ros'ta tek bir işi yapan küçük program. örneğin bir node lidar'ı okuyor, bir node engel buluyor, bir node motora komut gönderiyor. işi parçalara böldüğümüz için bir node çökse bile diğerleri çalışmaya devam ediyor.

**topic nedir?**
node'ların mesajlaştığı kanal. bir node topic'e veri **yayınlıyor (publish)**, başka bir node o topic'e **abone olup (subscribe)** veriyi alıyor. radyo kanalı gibi: biri yayın yapıyor, isteyen açıp dinliyor. bir topic'i birden fazla node dinleyebiliyor. her topic'in belli bir mesaj tipi var (yukarıdaki `PointCloud2`, `Imu` gibi).

örnek: lidar node'u `/scan` topic'ine yayın yapıyor, engel tespit node'u `/scan`'e abone olup veriyi alıyor.

~~~bash
ros2 node list               # çalışan node'lar
ros2 topic list              # topic'ler
ros2 topic echo /scan        # topic'teki veriyi canlı gör
ros2 topic info /scan        # mesaj tipi, kaç yayıncı/abone var
ros2 topic hz /scan          # saniyede kaç mesaj geliyor
~~~

---

## 3. rosbag

**rosbag nedir, ne için kullanılır?**
topic'lerden akan veriyi kaydedip sonra aynen tekrar oynatmaya yarıyor. sensör verisinin videosu gibi düşünebiliriz.

neden işe yarıyor:
- aracı her seferinde sahaya çıkarmadan kayıt üstünde algoritmayı defalarca deneyebiliyoruz.
- bir şey ters gittiğinde o anı tekrar oynatıp sorunu bulabiliyoruz.
- ekipte herkes aynı veriyle çalışabiliyor.
- internetteki birçok hazır veri seti rosbag formatında paylaşılıyor.

ros 1'de kayıt tek bir `.bag` dosyası oluyor. ros 2'de ise bir klasör oluşuyor ve içinde `.db3` ya da `.mcap` dosyası bulunuyor.

**kayıt nasıl alınır, nasıl oynatılır? (ros 2)**

~~~bash
ros2 bag record -a                         # tüm topic'leri kaydet (ctrl+c ile durdur)
ros2 bag record /scan /imu -o kayit1       # sadece seçtiklerimi "kayit1" adıyla kaydet
ros2 bag info kayit1                       # süre, topic'ler, mesaj sayısı
ros2 bag play kayit1                       # oynat
ros2 bag play kayit1 --rate 0.5            # yarı hızda oynat
ros2 bag play kayit1 --loop                # sürekli tekrar et
~~~

**ros 1'de:**

~~~bash
rosbag record -a
rosbag info dosya.bag
rosbag play dosya.bag
~~~

oynatırken rviz'i açarsam kayıttaki veriyi canlıymış gibi görebiliyorum.

---

## 4. numpy ve pandas

**numpy dizisi neden listeden hızlı?**
- python listesinde her eleman ayrı bir nesne ve bellekte dağınık duruyor. liste sadece elemanların adresini tutuyor, her erişimde o adrese gitmek gerekiyor.
- numpy'de bütün elemanlar **aynı tipte** ve bellekte **yan yana** duruyor. bu yüzden erişim çok hızlı ve daha az yer kaplıyor.
- numpy'nin arkası **C ile yazılmış**. işlemleri python döngüsüyle tek tek değil, hepsine birden uyguluyor. buna **vektörizasyon** deniyor.

~~~python
import numpy as np

liste = [1, 2, 3, 4]
dizi = np.array([1, 2, 3, 4])

[x * 2 for x in liste]   # listede döngü lazım
dizi * 2                 # numpy'de direkt: [2 4 6 8]
~~~

**int8, int64, float64 ne demek?**
bunlar veri tipi. sondaki sayı o verinin bellekte kaç **bit** yer kapladığını gösteriyor (8 bit = 1 byte).

| tip | boyut | ne tutar |
|---|---|---|
| `int8` | 1 byte | -128 ile 127 arası tam sayı |
| `uint8` | 1 byte | 0 ile 255 arası (işaretsiz) |
| `int64` | 8 byte | çok büyük tam sayılar |
| `float32` | 4 byte | ondalıklı sayı |
| `float64` | 8 byte | ondalıklı sayı, daha hassas |

bit arttıkça daha büyük ve hassas sayı tutuyor ama daha çok bellek harcıyor. örneğin görüntüdeki pikseller 0–255 arası olduğu için `uint8` yetiyor. bir milyon piksel `uint8` ile 1 MB tutarken `int64` ile 8 MB tutuyor. dikkat edilmesi gereken bir şey de taşma: `int8`'e 127'den büyük bir sayı koyarsam sayı başa sarıyor.

**pandas ile numpy ilişkisi**
pandas, numpy'nin üstüne kurulu. arka planda veriyi numpy dizisi olarak tutuyor.
- **numpy** → sayılarla hesap, matrisler (`ndarray`)
- **pandas** → excel gibi tablolar. satır ve sütunların isimleri var, farklı tipleri bir arada tutabiliyor.
  - `Series` → tek sütun
  - `DataFrame` → tablo

csv okumak, veri filtrelemek ve eksik verileri temizlemek için pandas çok rahat.

~~~python
import numpy as np
import pandas as pd

hizlar = np.array([12.5, 15.0, 9.8])

df = pd.DataFrame({
    "sensor": ["lidar", "kamera", "imu"],
    "hiz": hizlar
})

print(df)
print(df[df["hiz"] > 10])        # hızı 10'dan büyük olanlar
print(type(df["hiz"].values))    # numpy.ndarray -> arkada numpy var
~~~

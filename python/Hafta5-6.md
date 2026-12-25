# Hafta 5-6 · Docker ve ROS 2 — Sayfa 1 Notlarım

> Araştırma notu. Kurulumu ve uygulamaları da yaptım, adımları "Uygulama Notlarım" bölümünde.

---

## 1. Docker nedir?

**Kısaca:** Docker, programı ve ihtiyacı olan her şeyi (kütüphaneler, Python sürümü, ayarlar) bir kutuya koyar. Bu kutu hangi bilgisayarda açılırsa açılsın aynı şekilde çalışır. "Bende çalışıyordu ama sende çalışmıyor" sorununu ortadan kaldırır.

| Kavram | Benim anladığım |
|---|---|
| **Image** | Hazır paket, şablon. Değişmez, sadece okunur. |
| **Container** | Image'dan açılan ve çalışan kopya. |
| **Dockerfile** | Image'ın nasıl hazırlanacağını adım adım yazan metin dosyası. |
| **Volume** | Kendi bilgisayarımdaki bir klasörü container'ın içine bağlamak. Container silinse bile dosyalar kaybolmaz. |
| **Docker Compose** | Container ayarlarını `docker-compose.yml` dosyasına yazıp tek komutla başlatmak. |

### ❓ Image ile container farkı nedir?
- Image **duran bir şablondur**, container ise ondan **açılmış, çalışan bir kopyadır**.
- Bir image'dan istediğim kadar container açabilirim.
- Container'ın içinde yaptığım değişiklikler image'ı etkilemez. Container silinince o değişiklikler de gider (volume kullanmadıysam).
- Benzetme: image bir **sınıf (class)**, container o sınıftan oluşturulan bir **nesne (object)**.

---

## 1.1 Detay: Dockerfile → Image → Container

```
Dockerfile  ──docker build──▶  Image  ──docker run──▶  Container
 (metin dosyası)              (paket)                (çalışan kopya)
```

- **Dockerfile:** Benim yazdığım düz metin dosyası. Adı tam olarak `Dockerfile`, uzantısı yok. Image'ın nasıl hazırlanacağını adım adım anlatır, kendisi çalışmaz.
- **Image:** Docker'ın Dockerfile'ı okuyup `docker build` ile ürettiği paket. Klasörde dosya olarak görünmez, Docker'ın içinde saklanır ve `docker images` ile listelenir.
- **Container:** Image'dan `docker run` ile açılan, çalışan kopya. Container açılınca image yerinde kalır, aynı image'dan yeni container'lar açılabilir.
- `FROM python:3.10-slim`: Başkasının hazırladığı hazır bir image. Benim Dockerfile'ım onu temel alır, üstüne kendi katmanlarımı ekler.

**Önemli:** Container build edilmez, build edilen her zaman Dockerfile'dır.

### Image'ın içi
- Image tek bir dosya değil, **üst üste dizilmiş salt okunur katmanlardır**.
- Dosya sistemini değiştiren her satır (`RUN`, `COPY`) yeni bir katman üretir.
- Image = katmanlar + bir ayar dosyası (config JSON: başlangıç komutu, ortam değişkenleri vb.).
- **Katmanların faydası:**
  - Aynı temel image'ı kullanan image'lar ortak katmanları paylaşır, diskte bir kez durur.
  - Build ederken değişmeyen adımlar tekrar yapılmaz (önbellek). Sık değişen satırları (`COPY kodum`) sona yazmak build'i hızlandırır.
- İsim: `isim:etiket` → `ubuntu:20.04`. Etiket yazılmazsa `latest` kullanılır.
- Image'lar Docker Hub gibi **registry**'lerde durur. `docker pull` katmanları tek tek indirir.
- Bakmak için: `docker history <image>` (katmanlar), `docker inspect <image>` (ayarlar).

### `ubuntu:20.04` ve temel image seçimi
- Ubuntu 20.04'ün resmi ve en sade hâli. İçinde temel komutlar ve `apt` var. Python, ROS ve kernel **yok**.
- PDF'te sadece alıştırma için kullanılıyor.
- **Projeye göre image değişir:** Python için `python:3.10-slim`, ROS'lu bir ortam için `ros:foxy` gibi. Benim projemde `python:3.10-slim`'i temel alıp üstüne kendi image'ımı yapacağım.

### CMD: başlangıç komutu
- Container açılınca **varsayılan olarak çalışacak komut**. Örnek: `CMD ["python", "arac.py"]`
- Dosyaya dokunmadığı için katman oluşturmaz, sadece config'e yazılır.
- **RUN ile farkı:** `RUN` image **yapılırken** (build) bir kez çalışır. `CMD` container **her başlarken** çalışır.
- `docker run arac-kodu bash` yazarsam CMD yok sayılır, onun yerine `bash` açılır.
- Birden fazla CMD varsa en sondaki geçerlidir.
- CMD ile başlayan işlem bitince container da durur.

### Container'ın içi
- Container = image katmanları + en üstte **ince, yazılabilir bir katman**.
- Değişiklikler sadece bu üst katmana yazılır (copy-on-write), image bozulmaz.
- Container silinince bu katman da gider. Kalıcı veri için **volume** kullanılır.
- Container sanal makine **değildir**. Ubuntu'da çalışan normal bir işlemdir (process), etrafına duvar örülmüştür:
  - **Namespaces:** İçeriden dışarıdaki programları, ağı ve dosyaları göremez.
  - **cgroups:** Ne kadar CPU ve RAM kullanacağını sınırlar.
  - **Kernel paylaşılır:** Ubuntu'nun kernel'ini kullanır. Bu yüzden hızlı açılır ve az yer tutar.
- `--network host` = ağ duvarını kaldır, Ubuntu'nun ağını kullan. Bu sayede `localhost:9090` Ubuntu'daki rosbridge'e ulaşır.
- **Yaşam döngüsü:** created → running → (paused) → exited → removed. Durmuş container `docker ps -a`'da görünür, `--rm` ile çıkınca otomatik silinir.

### Aynı image'dan açılan container'lar
Başta birebir aynılar, sonra birbirinden **bağımsız** yaşarlar.
1. Her birinin kendi adı ve ID'si var.
2. Birinin içindeki değişiklik diğerini etkilemez.
3. Biri çalışırken diğeri durmuş olabilir.
4. Farklı ayarlarla açılabilirler.

**Container'ları farklılaştırmanın iki yolu:**
- **Açarken (`docker run` ayarları):**

| Ayar | Ne değiştirir? |
|---|---|
| `--name` | Container'ın adı |
| Sondaki komut | İçeride ne çalışacağı (CMD'nin yerine geçer) |
| `-e` | Ortam değişkeni, yani koda dışarıdan değer vermek |
| `-v` | Bağlanacak klasör (volume) |
| `--network` | Ağ ayarı |
| `-p` | Dışarıya açılacak port |

- **Açtıktan sonra:** `docker exec` ile girip içinde değişiklik yaparım. Ama bunlar geçicidir, container silinince kaybolur.

### Kalıcı değişiklik yapmak
- Dockerfile'ı değiştir → `docker build` → yeni image → yeni container.
- Eski container image'a dönüşmez.
- `docker commit` ile container'ı image'a çevirmek mümkün ama nasıl yapıldığı hiçbir yerde yazılı kalmadığı için tekrarlanamaz. Hata anını saklamak gibi durumlar dışında gerek yok. **Dockerfile + build tercih edilir.**

### Image'ın kalıcılığı ve paylaşımı
- Build **bir kez** yapılır. Image ben `docker rmi` ile silene kadar bilgisayarımda kalır, istediğim kadar container açarım.
- Kodu ya da Dockerfile'ı değiştirirsem yeniden build ederim.
- Image **sadece benim bilgisayarımda**, arkadaşlarım ona kendiliğinden ulaşamaz. Paylaşmanın iki yolu var:
  1. **Dockerfile'ı paylaşmak (bizim yolumuz):** `Dockerfile` ve kodu GitHub'a koyarım. Herkes `docker build` ile aynı image'ı kendi bilgisayarında üretir.
  2. **Hazır image'ı paylaşmak:** `docker push` ile Docker Hub'a yüklerim, arkadaşım `docker pull` ile indirir.

### Denemek için
```bash
docker pull ubuntu:20.04
docker run -it --name kutu1 ubuntu:20.04 bash   # terminal 1
docker run -it --name kutu2 ubuntu:20.04 bash   # terminal 2
# kutu1 içinde:  echo "merhaba" > /notum.txt
# kutu2 içinde:  cat /notum.txt   → dosya yok (her container'ın kendi katmanı var)
docker diff kutu1          # A /notum.txt → yazılabilir katmandaki değişiklik
# içeride: ps aux          → sadece bash görünür (izolasyon)
# içeride ve dışarıda: uname -r → aynı kernel
docker rm kutu1 kutu2      # container'lar silinir, notum.txt da gider
docker images              # ubuntu:20.04 hâlâ duruyor
```

---

## 2. Kurulum

1. Ubuntu'da terminalden kurulur. Docker Desktop şart değil.
2. Resmi sayfadaki **apt repository** yöntemi izlenir: `docs.docker.com/engine/install/ubuntu`
   - Kısaca: Docker'ın kendi paket deposunu sisteme ekleyip `apt` ile kurmak. Böylece güncellemeler de `apt` üzerinden gelir.
3. `sudo usermod -aG docker $USER`
   - Kendimi `docker` grubuna eklerim. Böylece her komutun başına `sudo` yazmam gerekmez.
   - ⚠️ Bu ayarın geçerli olması için oturumu **kapatıp yeniden açmak** gerekir.
4. `docker run hello-world` → Kurulum çalışıyor mu diye test eder. Bir "Hello from Docker!" mesajı gelirse tamamdır.
5. `docker compose version` → Compose kurulu mu diye kontrol eder.

---

## 3. Temel komutlar

| Komut | Ne yapar? |
|---|---|
| `docker pull ubuntu:20.04` | Ubuntu 20.04 image'ını internetten indirir. `:20.04` kısmı sürüm etiketidir (tag). |
| `docker images` | Bilgisayarımdaki image'ları listeler. |
| `docker run -it --rm ubuntu:20.04` | Bu image'dan bir container açar ve içine girer. |
| `exit` | Container'ın terminalinden çıkar. |
| `docker ps` | Şu an **çalışan** container'ları gösterir. |
| `docker ps -a` | Durmuş olanlar dahil **tüm** container'ları gösterir. |
| `docker exec -it <container> bash` | Zaten çalışan bir container'ın içine yeni bir terminalle girer. |
| `docker stop <container>` | Çalışan container'ı durdurur. |
| `docker rm <container>` | Durmuş container'ı siler. |
| `docker rmi <image>` | Image'ı siler (**rm** + **i**mage). |

**`docker run` bayrakları:**
- `-i` → interactive: klavyeden yazdıklarımı container'a iletir.
- `-t` → terminal: düzgün bir terminal ekranı verir.
- `--rm` → `exit` deyince container otomatik silinir, ortalık dolmaz.

**`run` ile `exec` farkı:** `run` **yeni** bir container açar. `exec` **zaten çalışan** bir container'ın içine girer.

---

## 4. ROS'a bağlanma

**Durum:** Container'ın içinde ROS yok. ROS 2 (Foxy) doğrudan Ubuntu'da kurulu. Container'daki Python kodum Ubuntu'daki ROS 2 ile bir **köprü** üzerinden konuşacak.

```
[Container: Python kodum]  <--köprü-->  [Ubuntu: ROS 2 topic'leri]
```

### Seçenek 1: rosbridge
- Ubuntu'da kurulur: `sudo apt install ros-foxy-rosbridge-suite`
- Başlatılır: `ros2 launch rosbridge_server rosbridge_websocket_launch.xml` → **9090 portu** açılır.
- Container'daki Python kodu `roslibpy` kütüphanesiyle `localhost:9090`'a bağlanır. Topic'e mesaj yayınlar (publish) ve topic'i dinler (subscribe).
- Arka planda WebSocket üzerinden JSON formatında mesaj gönderilir.

### Seçenek 2: UDP köprüsü
- Container'daki Python kodu `socket` kütüphanesiyle Ubuntu'ya UDP paketi atar (örneğin hız ve mesafe).
- Ubuntu'da benim yazacağım küçük bir ROS 2 node'u bu paketi dinler ve bir topic'e yayınlar. `/karar` topic'ini de container'a geri yollar.
- Ek kurulum gerekmez ama köprü kodunu kendim yazarım.

> 💡 İki seçenekte de container'ın Ubuntu'ya `localhost` ile ulaşabilmesi için container'ı `--network host` ile çalıştırmak gerekiyor (bu sayfa 2'de geçiyor).

### ❓ Seçtiğim yolun artısı ve eksisi

| | rosbridge | UDP köprüsü |
|---|---|---|
| **Artısı** | Hazır ve standart bir araç, köprüyü yazmak zorunda değilim. Topic adlarını ve mesaj tiplerini doğrudan kullanırım. | Ek paket kurmam gerekmez. Hafif ve hızlı. Neyin nasıl gittiğini tam olarak anlarım. |
| **Eksisi** | Ek paket kurulumu gerekir. JSON/WebSocket biraz ek yük ve gecikme getirir. Bir kütüphaneye bağımlı olurum. | Köprü kodunu kendim yazarım. UDP paketin ulaştığını garanti etmez. Mesaj formatını kendim belirlemem gerekir. |

**Benim seçimim:** rosbridge

**Neden:**
- Köprü hazır geliyor. Ubuntu tarafında ayrıca bir ROS 2 node'u yazmam gerekmiyor, sadece container'daki Python kodunu yazıyorum.
- Topic adlarını ve mesaj tiplerini (`std_msgs/msg/Float32` gibi) kodda doğrudan kullanabiliyorum, kendi mesaj formatımı belirlemem gerekmiyor.
- İki yönlü çalışıyor: aynı bağlantı üzerinden hem `/hiz` ve `/mesafe` yayınlıyorum hem de `/karar`'ı dinliyorum.
- WebSocket TCP üzerinde çalıştığı için bağlantı açıkken kaybolan paketler yeniden gönderilir. UDP'de böyle bir garanti yok.

**Dikkat edeceklerim:**
- Container'dan önce Ubuntu'da rosbridge açık olmalı, yoksa `Failed to connect to ROS` hatası alırım.
- Container'ı `--network host` ile çalıştırmalıyım, yoksa `localhost:9090` Ubuntu'ya ulaşmaz.
- Dockerfile'a `RUN pip install roslibpy` eklemeliyim.
- JSON/WebSocket UDP'ye göre biraz ek yük getiriyor ama hız ve mesafe gibi küçük veriler için sorun değil.
- Container'daki kodda `rclpy` kullanmayacağım, orada ROS yok.

---

## 4.1 Detay: Köprüler, kodun yeri ve volume

### rosbridge'de ağ haberleşmesi
- rosbridge'de de container ile Ubuntu arasında gerçek bir ağ haberleşmesi var. Ağ kodunu ben yazmıyorum, `roslibpy` yazıyor.
- Arka planda olanlar:
  1. Ubuntu'da `rosbridge_server` 9090 portunu açıp bekler.
  2. `roslibpy`, `localhost:9090`'a **WebSocket** bağlantısı açar (TCP üzerinde, iki yönlü sürekli bağlantı).
  3. Yayınladığım mesaj JSON'a çevrilip gönderilir.
  4. `rosbridge_server` JSON'u gerçek ROS 2 mesajına çevirip topic'e yayınlar. Ters yönde de aynısı olur.
- Benim kodumda sadece ROS mantığı görünür:

```python
import roslibpy

ros = roslibpy.Ros(host='localhost', port=9090)
ros.run()

hiz = roslibpy.Topic(ros, '/hiz', 'std_msgs/Float32')
hiz.publish(roslibpy.Message({'data': 12.5}))
```

| | rosbridge | UDP köprüsü |
|---|---|---|
| Ağ haberleşmesi | Var (WebSocket/TCP) | Var (UDP) |
| Ağ kodunu yazan | `roslibpy` + `rosbridge_server` | Ben (`socket` ile) |
| Mesaj formatı | Hazır (JSON, ROS mesaj tipleri) | Ben belirlerim |
| Ubuntu'daki dönüştürücü | Hazır (`rosbridge_server`) | Benim yazdığım ROS 2 node'u |

- `--network host` olduğu için `localhost` aynı bilgisayarı gösterir. Veri ağ katmanından geçer ama bilgisayarın dışına çıkmaz.

### Köprülerin birlikte kullanımı
- İki köprü birlikte de kullanılabilir, çünkü farklı portlarda bağımsız çalışırlar ve ikisi de sonunda ROS 2 topic'lerine çıkar.
- Örnek hibrit kullanım: hız ve mesafe gibi sık gelen veriler UDP ile, `/karar` gibi kaybolmaması gereken mesajlar rosbridge ile.
- Bu proje için gereksiz karmaşıklık: PDF tek yol seçmeyi istiyor, iki köprüde hata ayıklamak zor ve veri miktarı az. Tek yol yeterli.

### Container'da ROS olmaması
- Sorun değil, sistem bilerek böyle kurulmuş. `roslibpy` ROS gerektirmeyen sıradan bir Python kütüphanesi, sadece JSON gönderip alır.
- Image'da olması gerekenler sadece: **Python + roslibpy + benim kodum**.

```
Container (ROS yok)                    Ubuntu (ROS 2 Foxy var)
┌────────────────────┐                ┌──────────────────────────┐
│ arac.py            │                │ rosbridge_server         │
│ roslibpy           │ ── JSON ────▶  │   ↓ ROS mesajına çevirir │
│ Python 3.10        │ ◀── JSON ───   │ ROS 2 topic'leri         │
└────────────────────┘                └──────────────────────────┘
```

- **Dikkat:**
  1. Container'daki kodda `import rclpy` kullanılamaz, `rclpy` ROS kurulu olmadan çalışmaz.
  2. Container'dan önce Ubuntu'da rosbridge çalışıyor olmalı, yoksa bağlantı hatası alınır.
  3. `--network host` olmadan container'daki `localhost` container'ın kendisini gösterir, bağlantı kurulamaz.
- Avantajı: Container ROS sürümünden bağımsız. Ubuntu'daki ROS 2 sürümü değişse bile container'da bir şey değiştirmem gerekmez.

### Kodun yeri
- Kodu Ubuntu'daki proje klasörümde normal bir `.py` dosyasına yazarım:

```
arac-kodu/
├── Dockerfile
├── docker-compose.yml
└── arac.py
```

- `docker build` sırasında `COPY arac.py .` satırı dosyanın **o anki hâlinin kopyasını** image'a koyar.
- Container açılınca `CMD` bu kopyayı çalıştırır.
- Yani kod iki yerde bulunur: asıl hâli benim klasörümde (düzenlediğim ve GitHub'a yüklediğim), kopyası image'ın içinde (container'ın çalıştırdığı).
- `roslibpy` ise kodumda değil, `RUN pip install roslibpy` ile **image'ın içine kurulu**. Kodum sadece `import` ile kullanır.

### Volume'süz ve volume'lü çalıştırma

| | Volume'süz | Volume'lü |
|---|---|---|
| Container hangi kodu çalıştırır? | Image'daki kopyayı (build anındaki hâli) | Klasörümdeki dosyayı (her zaman güncel) |
| Kodu değiştirince | Container değişikliği görmez | Container'daki dosya da anında değişir |
| Build gerekir mi? | Evet | Hayır, container'ı yeniden çalıştırmak yeterli |
| Image değişir mi? | Build edince yeni image oluşur | **Hayır**, image olduğu gibi durur, container ona bakmaz |

- Volume'lü çalıştırma komutu:

```bash
docker run --rm --network host -v $(pwd):/app -w /app arac-kodu
```

- Volume'le klasörümdeki `arac.py` ile container'daki `/app/arac.py` **aynı dosya** olur. Kontrol: `docker exec -it <container> cat /app/arac.py`
- Kod çalışırken değiştirirsem çalışan Python programı eski hâliyle devam eder. Yeni kod için container'ı yeniden başlatırım, build gerekmez.
- **Volume'ün değiştiremedikleri:** Python sürümü ve kurulu kütüphaneler image'dan gelir. Yeni bir kütüphane (ör. `numpy`) eklersem Dockerfile'a `RUN pip install numpy` yazıp **yeniden build** etmem gerekir.
- Geliştirirken volume ile çalışırım. Kod son hâlini alınca bir kez build alırım, böylece image'da da güncel kod olur ve volume olmadan da (arkadaşlarımda, Docker Compose'da) doğru çalışır.
# Hafta 5-6 · Docker ve ROS 2 — Sayfa 2 Notlarım
 
> Araştırma notu. Köprü olarak **rosbridge** seçtim, örnekler buna göre. Yaptığım adımlar "Uygulama Notlarım" bölümünde.
 
---
 
## 5. Kendi Dockerfile'ım
 
**Amaç:** Container'da çalışacak Python kodum için kendi image'ımı hazırlamak.
 
**Klasör yapısı:**
```
arac-kodu/
├── Dockerfile      ← adı tam olarak bu, uzantısı yok
└── arac.py         ← rosbridge'e bağlanan kodum
```
 
**Benim Dockerfile'ım (rosbridge için):**
```dockerfile
FROM python:3.10-slim
WORKDIR /app
RUN pip install roslibpy
COPY arac.py .
CMD ["python", "-u", "arac.py"]
```
 
- `RUN pip install roslibpy`: rosbridge'e bağlanmak için gereken kütüphaneyi image'ın içine kurar.
- İleride `numpy` gibi bir kütüphane gerekirse `RUN pip install numpy` satırını `COPY`'den önce eklerim.
- `WORKDIR /app` PDF'te yok ama işimi kolaylaştırıyor: container içindeki çalışma klasörünü `/app` yapıyor. `COPY` ve `CMD` bu klasörde çalışıyor.
- `-u` da PDF'te yok: Python'un çıktıyı bekletmeden hemen yazmasını sağlıyor. Olmazsa `print` çıktıları terminale geç düşebiliyor.
 
### Build ve çalıştırma
```bash
docker build -t arac-kodu .
docker run --rm --network host arac-kodu
```
 
| Parça | Anlamı |
|---|---|
| `docker build` | Dockerfile'ı okuyup image üretir. |
| `-t arac-kodu` | Image'a isim verir (tag). Vermezsem sadece uzun bir ID ile kalır. |
| `.` | "Dockerfile ve dosyalar bu klasörde" demek (build context). Sondaki nokta unutulmamalı. |
| `--rm` | Container durunca otomatik silinir. |
| `--network host` | Container Ubuntu'nun ağını kullanır. `localhost:9090` Ubuntu'daki rosbridge'e ulaşır. |
 
### ❓ FROM, RUN, COPY ve CMD ne işe yarar?
 
| Komut | Ne zaman çalışır? | Ne yapar? |
|---|---|---|
| `FROM` | Build başında | Temel alacağım hazır image'ı seçer. Dockerfile her zaman bununla başlar. |
| `RUN` | Build sırasında | Image'ın içinde komut çalıştırır (paket kurmak gibi). Sonucu yeni bir katman olarak kalır. |
| `COPY` | Build sırasında | Bilgisayarımdaki dosyayı image'ın içine kopyalar. Yeni bir katman oluşturur. |
| `CMD` | Container her başladığında | Container açılınca çalışacak varsayılan komut. Katman oluşturmaz, sadece ayar olarak kaydedilir. |
 
- `RUN` ile `CMD` farkı: `RUN` image yapılırken **bir kez** çalışır. `CMD` container **her açıldığında** çalışır.
- Sıralama önemli: Az değişen satırlar (`FROM`, `RUN pip install`) üstte, sık değişen satırlar (`COPY arac.py`) altta olmalı. Böylece kodu değiştirince sadece alttaki adımlar yeniden yapılır ve build hızlı biter.
 
---
 
## 6. Docker Compose
 
**Amaç:** `docker run` ile her seferinde yazdığım ayarları bir dosyaya yazmak ve tek komutla başlatmak.
 
**`docker-compose.yml` (Dockerfile ile aynı klasörde):**
```yaml
services:
  arac:
    build: .
    network_mode: host
```
 
| Satır | Anlamı |
|---|---|
| `services:` | Çalıştırılacak container'ların listesi. |
| `arac:` | Service'e verdiğim isim. |
| `build: .` | Image'ı bu klasördeki Dockerfile'dan üret. |
| `network_mode: host` | `docker run`'daki `--network host` ile aynı şey. |
 
**Girintiye dikkat:**
- YAML'da girinti anlam taşır. `arac:` `services:`'in altında, `build:` ve `network_mode:` da `arac:`'ın altında olmalı.
- **Tab değil boşluk** kullanılır, genelde 2 boşluk. Tab kullanırsam hata alırım.
 
### Komutlar
```bash
docker compose up            # image yoksa build eder, container'ı başlatır
docker compose up --build    # kodu değiştirdiysem: image'ı yeniden build edip başlatır
docker compose down          # container'ı durdurur ve siler
```
 
- ⚠️ `docker compose up` image zaten varsa **yeniden build etmez**. Kodu değiştirdiysem `--build` eklemezsem eski kod çalışır.
- `docker compose up -d` ile arka planda çalıştırırsam terminal boşa çıkar. Çıktıları `docker compose logs` ile görürüm.
- Geliştirirken volume'ü de buraya yazabilirim, böylece her değişiklikte build gerekmez:
```yaml
services:
  arac:
    build: .
    network_mode: host
    volumes:
      - .:/app
```
 
### ❓ docker run ile Compose arasındaki fark nedir?
 
| | `docker run` | Docker Compose |
|---|---|---|
| Ayarlar nerede? | Her seferinde komut satırında yazılır | `docker-compose.yml` dosyasında bir kez yazılır |
| Başlatma | Uzun komut, ayar unutulabilir | `docker compose up` yeterli |
| Build | Ayrıca `docker build` gerekir | `build: .` ile kendisi yapar |
| Birden fazla container | Her biri ayrı komutla | Hepsi tek dosyada, tek komutla |
| Paylaşım | Komutu arkadaşıma ayrıca anlatmam gerekir | Dosya GitHub'da durur, herkes aynı ayarla çalıştırır |
 
- Compose Docker'ın yerine geçmiyor, arka planda yine aynı Docker'ı kullanıyor. Sadece ayarları düzenli ve tekrar edilebilir hâle getiriyor.
 
---
 
## 7. rosbag2
 
**Ne işe yarar:** ROS 2 topic'lerinden geçen mesajları kaydeder, sonra aynı sırayla ve aynı zamanlamayla tekrar oynatır. Araç ya da sensör olmadan, kaydedilmiş gerçek veriyle test yapmamı sağlar.
 
> rosbag2 Ubuntu'da, ROS 2 tarafında çalışır. Container'da ROS olmadığı için orada kullanılmaz.
 
### Deneme adımları (3 terminal)
 
**Terminal 1: mesaj yayınlayan örnek node**
```bash
ros2 run demo_nodes_cpp talker
```
`/chatter` topic'ine sürekli "Hello World: 1, 2, 3..." mesajı yayınlar.
 
**Terminal 2: kaydet**
```bash
ros2 bag record -o kayit /chatter
```
- `-o kayit`: Kayıt klasörünün adı.
- `/chatter`: Kaydedilecek topic. Birden fazla topic yazılabilir, `-a` ile hepsi kaydedilir.
- Birkaç saniye sonra **Ctrl+C** ile kaydı durdururum.
 
**Kaydı incele**
```bash
ros2 bag info kayit
```
Kaydın süresini, mesaj sayısını, hangi topic'lerin ve hangi mesaj tiplerinin kaydedildiğini gösterir.
 
**Oynat (talker kapalıyken)**
```bash
# Terminal 1'deki talker'ı Ctrl+C ile kapatırım
ros2 bag play kayit                # Terminal 2
ros2 topic echo /chatter std_msgs/msg/String   # Terminal 3: mesajları izlerim
```
Talker kapalı olmasına rağmen `/chatter`'da mesajlar akar, çünkü artık onları kayıt yayınlıyor.
 
### Kendi node'larımla kullanma
- Container verileri rosbridge üzerinden topic'lere yayınlıyor. rosbag da bu topic'leri normal ROS 2 topic'i gibi kaydediyor:
```bash
ros2 bag record -o kayit_arac /hiz /mesafe
```
- Sonra `ros2 bag play kayit_arac` ile container çalışmadan aynı veriyi tekrar oynatıp karar veren node'umu test edebilirim.
- `/karar`'ı da kaydedersem oynatırken o da yayınlanır. Karar node'umu test ediyorsam sadece girdileri kaydetmek ya da oynatmak daha doğru olur, yoksa iki farklı `/karar` karışır.
 
### ❓ Kayıt klasöründe hangi dosyalar var?
```
kayit/
├── metadata.yaml
└── kayit_0.db3
```
- **`metadata.yaml`:** Kaydın bilgileri: süre, başlangıç zamanı, topic'ler, mesaj tipleri ve sayıları. `ros2 bag info` bu bilgileri gösterir.
- **`kayit_0.db3`:** Mesajların kendisi. SQLite veritabanı dosyası, Foxy'de varsayılan format bu.
- Kayıt büyürse ya da bölünürse `kayit_1.db3` gibi yeni dosyalar oluşabilir.
- Yeni ROS 2 sürümlerinde varsayılan format `.mcap` olabiliyor. Ben Foxy kullandığım için `.db3` görmeyi bekliyorum, kurulumdan sonra kendim bakıp kontrol edeceğim.
 
---
 
## Özet: Sayfa 2'deki komutlar
 
| Komut | Ne yapar? |
|---|---|
| `ros2 launch rosbridge_server rosbridge_websocket_launch.xml` | Ubuntu'da rosbridge'i başlatır (9090 portu) |
| `docker build -t arac-kodu .` | Dockerfile'dan `arac-kodu` image'ını üretir |
| `docker run --rm --network host arac-kodu` | Image'dan container açar, Ubuntu'nun ağını kullanır |
| `docker compose up` / `up --build` | Compose dosyasına göre başlatır / yeniden build edip başlatır |
| `docker compose down` | Compose container'larını durdurur ve siler |
| `ros2 bag record -o <ad> <topic>` | Topic'leri kaydeder |
| `ros2 bag info <ad>` | Kaydın bilgilerini gösterir |
| `ros2 bag play <ad>` | Kaydı tekrar oynatır |
| `ros2 topic echo <topic>` | Topic'teki mesajları ekrana yazar |

---

# Hafta 5-6 · Docker ve ROS 2 — Uygulama Notlarım

> Yaptığım kurulumlar ve denemeler. Ortam: Ubuntu 20.04, ROS 2 Foxy. Köprü: rosbridge.

---

## U1. Docker kurulumu

**1. Docker'ın apt deposunu ekledim:**
```bash
sudo apt update && sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu focal stable" | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update
```

**2. Docker'ı kurdum:**
```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**3. Test ettim:**
```bash
sudo docker run hello-world
docker compose version
```

**4. `sudo` yazmadan kullanmak için kendimi gruba ekledim**, sonra bilgisayarı yeniden başlattım:
```bash
sudo usermod -aG docker $USER
```

- **Karşılaştığım sorun:** İlk denemede `Command 'docker' not found` çıktı, yani Docker henüz kurulmamıştı. Terminalin önerdiği `snap` ve `docker.io` yerine resmi depoyu ekleyip kurunca düzeldi.
- **Not:** Docker'ın sayfası artık Ubuntu 20.04'ü desteklenen sürümler arasında göstermiyor, ama 20.04 (focal) paketleri depoda duruyor.

---

## U2. Temel komut denemeleri

```bash
docker pull ubuntu:20.04
docker images
docker run -it --rm ubuntu:20.04          # içeri girdim, exit ile çıktım
docker run -dit --name deneme ubuntu:20.04 # arka planda açtım
docker ps
docker exec -it deneme bash               # çalışan container'a girdim
docker stop deneme
docker ps -a                              # durmuş hâlde görünür
docker rm deneme
docker rmi ubuntu:20.04
```

- `-d` container'ı arka planda çalıştırır.
- `run` ile açılan bash'ten `exit` deyince container durur. `exec` ile girip `exit` deyince container çalışmaya devam eder.

---

## U3. rosbridge kurulumu

```bash
source /opt/ros/foxy/setup.bash
echo $ROS_DISTRO                          # foxy
sudo apt install -y ros-foxy-rosbridge-suite
ros2 launch rosbridge_server rosbridge_websocket_launch.xml
```

- Bu terminal sürekli açık kalmalı.
- Kontrol (başka terminalde): `ros2 node list` ve `ss -ltn | grep 9090`

---

## U4. Container'ı ROS 2'ye bağlama

`~/arac-kodu` klasöründe `arac.py` ve `Dockerfile` oluşturdum (Dockerfile 5. bölümdeki ile aynı).

**`arac.py`:** `/hiz` ve `/mesafe` topic'lerine saniyede bir yayın yapar, `/karar`'ı dinler.
```python
import time
import roslibpy

ros = roslibpy.Ros(host='localhost', port=9090)
ros.run()
print('rosbridge baglantisi:', ros.is_connected)

hiz_pub = roslibpy.Topic(ros, '/hiz', 'std_msgs/msg/Float32')
mesafe_pub = roslibpy.Topic(ros, '/mesafe', 'std_msgs/msg/Float32')
karar_sub = roslibpy.Topic(ros, '/karar', 'std_msgs/msg/String')

karar_sub.subscribe(lambda msg: print('Gelen karar:', msg['data']))

mesafe = 10.0
try:
    while True:
        hiz_pub.publish(roslibpy.Message({'data': 1.5}))
        mesafe_pub.publish(roslibpy.Message({'data': mesafe}))
        print(f'Gonderildi: hiz=1.5 mesafe={mesafe}')
        mesafe = mesafe - 0.5 if mesafe > 0.5 else 10.0
        time.sleep(1)
except KeyboardInterrupt:
    pass
finally:
    ros.terminate()
```

**Build edip çalıştırdım:**
```bash
docker build -t arac-kodu .
docker run --rm --network host arac-kodu
```

**İki yönü de test ettim (başka terminalde):**
```bash
ros2 topic echo /mesafe                   # container → ROS
ros2 topic pub -r 1 /karar std_msgs/msg/String "{data: 'DUR'}"   # ROS → container
```

- **Sonuç:** Container'ın terminalinde `Gelen karar: DUR` yazısını gördüm, köprü çalışıyor.
- **Karşılaştığım sorun:** `DUR` ilk denemede gelmedi, terminalleri kontrol edip tekrar deneyince geldi. Aynı anda üç şey açık olmalı: rosbridge, container ve `ros2 topic pub`. Mesaj, yayını yaptığım terminalde değil container'ın terminalinde görünür.
- Bağlantıyı kontrol etmek için: `ros2 topic info /karar` (1 publisher ve 1 subscription görünmeli).

---

## U5. Docker Compose denemesi

Aynı klasöre 6. bölümdeki `docker-compose.yml` dosyasını ekledim.
```bash
docker compose up                         # Ctrl+C ile durdurdum
docker compose down
```

- Uzun `docker run` komutuna gerek kalmadan aynı container açıldı.
- rosbridge yine önceden açık olmalı, Compose onu başlatmaz.

---

## U6. rosbag2 denemesi

**1. `/chatter` ile:**
```bash
ros2 run demo_nodes_cpp talker                 # Terminal 1
ros2 bag record -o kayit /chatter              # Terminal 2, Ctrl+C ile durdurdum
ros2 bag info kayit
ls kayit
# talker'ı kapattım
ros2 topic echo /chatter std_msgs/msg/String   # Terminal 3
ros2 bag play kayit                            # Terminal 2
```

**2. Kendi topic'lerimle:**
```bash
ros2 bag record -o kayit_arac /hiz /mesafe     # container çalışırken
# container'ı durdurdum
ros2 topic echo /mesafe std_msgs/msg/Float32
ros2 bag play kayit_arac
```

- **Sonuç:** Talker ve container kapalıyken de mesajlar aktı, çünkü onları kayıt yayınladı.
- `echo` komutuna mesaj tipini de yazdım. Topic'te henüz yayın yokken tip yazılmazsa komut hata verebilir.
- Aynı isimde bir kayıt klasörü varsa yeni kayıt başlamaz, başka bir ad vermek gerekir.

---

# Görüntü İşleme — Notlarım

> Görüntü işlemede kullanılan node'lar hakkında bilgi notu.

---

## 1. Genel mantık

ROS 2'de görüntü işleme tek bir programla yapılmıyor. Her biri tek bir iş yapan node'lar var ve bunlar topic'ler üzerinden birbirine bağlanıyor:

```
Kamera node'u → image_proc → Benim işleme node'um → Karar node'u
```

- Kamera node'u görüntüyü alıyor.
- `image_proc` görüntüyü düzeltiyor (bu adım isteğe bağlı).
- Benim node'um görüntüyü işleyip bir sonuç çıkarıyor.
- Karar node'u bu sonuca göre karar veriyor.

**Neden böyle:** Her parça ayrı olduğu için birini değiştirince diğerlerine dokunmam gerekmiyor. Mesela kamerayı değiştirirsem sadece kamera node'u değişiyor.

---

## 2. Kamera node'u

**Ne yapıyor:** Kameradan görüntüyü okuyup ROS'a topic olarak yayınlıyor.

- Kullanılan paketler: `v4l2_camera` veya `usb_cam`
- Çalıştırma: `ros2 run v4l2_camera v4l2_camera_node`

**Yayınladığı topic'ler:**

| Topic | İçinde ne var? |
|---|---|
| `/image_raw` | Kameradan gelen ham görüntü |
| `/camera_info` | Kameranın bilgileri: çözünürlük ve lensin görüntüyü ne kadar bozduğu |

---

## 3. Kamera kalibrasyonu

- Her kamera lensi görüntüyü biraz bozuyor. Özellikle kenarlarda düz çizgiler eğri görünüyor.
- `camera_calibration` paketiyle kameraya dama tahtası desenini farklı açılardan gösterince bu bozulma ölçülüyor.
- Sonuç bir dosyaya kaydediliyor ve kamera node'u bunu `/camera_info` ile yayınlıyor.

**Ne zaman gerekli:**
- Mesafe ölçmek gibi hassas işler yapacaksam → gerekli.
- Sadece nesne veya tabela tanıyacaksam → şart değil.

---

## 4. image_proc (ön işleme)

**Ne yapıyor:** `/image_raw` ve `/camera_info`'yu alıp görüntüyü düzeltiyor.

- **Rectify:** Lens bozulmasını düzeltiyor, sonucu `/image_rect` topic'ine yayınlıyor.
- **Debayer:** Bazı kameraların ham renk verisini normal renkli görüntüye çeviriyor.

Kalibrasyon yapmadıysam bu adımı atlayıp doğrudan `/image_raw` ile çalışabilirim.

---

## 5. Benim işleme node'um

Asıl işi yapan node bu ve onu ben yazıyorum. Yaptığı işler sırasıyla:
1. `/image_raw` topic'ine abone oluyor.
2. Gelen görüntüyü OpenCV ile işliyor.
3. Sonucu başka bir topic'e yayınlıyor.

### cv_bridge
- Node değil, kütüphane.
- ROS'un görüntü mesajını OpenCV'nin kullanabileceği hâle çeviriyor, gerekirse tersini de yapıyor.
- ROS ile OpenCV'yi birbirine bağlayan parça bu, mutlaka öğrenmem lazım.

| Fonksiyon | Yönü |
|---|---|
| `imgmsg_to_cv2(msg, 'bgr8')` | ROS mesajı → OpenCV görüntüsü |
| `cv2_to_imgmsg(goruntu, 'mono8')` | OpenCV görüntüsü → ROS mesajı |

### Örnek node
```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from cv_bridge import CvBridge
import cv2

class GoruntuIsleyici(Node):
    def __init__(self):
        super().__init__('goruntu_isleyici')
        self.bridge = CvBridge()
        # /image_raw'a abone ol, her görüntü gelince geldi() çalışsın
        self.create_subscription(Image, '/image_raw', self.geldi, 10)
        # sonucu /islenmis topic'ine yayınlayacağım
        self.yayinci = self.create_publisher(Image, '/islenmis', 10)

    def geldi(self, msg):
        kare = self.bridge.imgmsg_to_cv2(msg, 'bgr8')      # ROS → OpenCV
        gri = cv2.cvtColor(kare, cv2.COLOR_BGR2GRAY)       # gri tonlama
        kenarlar = cv2.Canny(gri, 50, 150)                 # kenar bulma
        self.yayinci.publish(self.bridge.cv2_to_imgmsg(kenarlar, 'mono8'))  # OpenCV → ROS

def main():
    rclpy.init()
    rclpy.spin(GoruntuIsleyici())

if __name__ == '__main__':
    main()
```

### Gerçek projede
- Genelde işlenmiş görüntü değil, **sonuç** yayınlanıyor: bulunan nesneler, şeridin konumu, tabelanın türü gibi.
- Karar node'u görüntüyle değil, bu sonuçla çalışıyor.
- YOLO gibi bir model kullanacaksam o da bu node'un içinde çalışıyor.

---

## 6. Mesaj tipleri

| Mesaj tipi | Ne taşıyor? |
|---|---|
| `sensor_msgs/Image` | Sıkıştırılmamış görüntü. En çok kullanılan. |
| `sensor_msgs/CompressedImage` | JPEG/PNG olarak sıkıştırılmış görüntü. Daha az yer kaplıyor. |
| `sensor_msgs/CameraInfo` | Kamera kalibrasyon bilgileri |

**image_transport:**
- Görüntü topic'ini otomatik olarak sıkıştırılmış hâlde de yayınlayan sistem.
- Kamera node'ları genelde `/image_raw` ile birlikte `/image_raw/compressed` topic'ini de açıyor.

---

## 7. Kontrol ve test araçları

| Araç | Ne işe yarıyor? |
|---|---|
| `ros2 run rqt_image_view rqt_image_view` | Görüntü topic'ini canlı izliyorum |
| `ros2 topic hz /image_raw` | Saniyede kaç kare geldiğini gösteriyor |
| `ros2 topic list` | Açık olan topic'leri listeliyor |
| `rqt_graph` | Hangi node'un hangi topic'e bağlı olduğunu şema olarak gösteriyor |
| `ros2 bag record /image_raw` | Görüntüyü kaydediyor, sonra kamera olmadan test yapabiliyorum |

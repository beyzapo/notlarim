# Hafta 5-6 · Docker ve ROS 2 — Sayfa 1 Notlarım

> Araştırma notu. Kurulum henüz yapılmadı.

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

### Denemek için (kurulumdan sonra)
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

## 2. Kurulum (sadece adımları öğrendim, henüz yapmadım)

1. Ubuntu'da terminalden kurulacak. Docker Desktop şart değil.
2. Resmi sayfadaki **apt repository** yöntemi izlenecek: `docs.docker.com/engine/install/ubuntu`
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

**Benim seçimim:** UDP köprüsü

**Neden:**
- rosbridge'de ağ kısmını kütüphane hallediyor ve arka planda ne olduğunu görmüyorum. UDP'de ise container'dan ROS'a giden yolu baştan sona kendim kuruyorum, böylece Docker ile ROS 2'nin birbirine nasıl bağlandığını tam olarak anlıyorum.
- Yazmam gereken kod da fazla değil. Container tarafında veriyi gönderen birkaç satırlık `socket` kodu, Ubuntu tarafında da gelen veriyi topic'e yayınlayan basit bir ROS 2 node'u yeterli.
- Göndereceğim veriler de UDP'ye uygun. Hız ve mesafe sürekli geliyor ve benim için önemli olan hep en son değer. Arada bir paket kaybolsa bile hemen arkasından yenisi geliyor.
- Ek kurulum gerekmiyor, Python'un kendi `socket` kütüphanesi yetiyor. Dockerfile'a `roslibpy` eklememe de gerek kalmıyor.

**Dikkat edeceklerim:**
- Her şey aynı bilgisayarda (`localhost`) çalıştığı için rosbridge ile aradaki hız farkı aslında çok az. Seçme sebebim hızdan çok hafif olması ve sürekli akan veriye uygun olması.
- UDP paketin ulaştığını garanti etmiyor. `/karar` kaybolmasın diye son kararı tek sefer değil, sürekli tekrar göndereceğim.
- Mesaj formatını kendim belirleyeceğim, en kolayı JSON: `{"hiz": 12.5, "mesafe": 3.2}`
- Ubuntu tarafındaki köprü node'unu `rclpy` ile yazacağım. Container'daki kodda ise `rclpy` kullanmayacağım, orada ROS yok.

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
arac-projesi/
├── Dockerfile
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

# HAFTA 4 ROS2

## 1. workspace

**workspace nedir?**
ros 2 paketlerimi tuttuğum ve derlediğim ana klasör. ben `~/ros2_ws` adını verdim. içinde `src` klasörü olması gerekiyor, paketler oraya yazılıyor.

~~~bash
source /opt/ros/foxy/setup.bash      # ros 2'yi terminale yükle
mkdir -p ~/ros2_ws/src               # workspace'i oluştur
cd ~/ros2_ws
colcon build                         # derle
source install/setup.bash            # workspace'i yükle
~~~

colcon bulunamazsa: `sudo apt install python3-colcon-common-extensions`

**src, build, install ve log ne işe yarıyor?**
`colcon build` dedikten sonra `src`'nin yanında üç klasör daha oluşuyor.

- **src** → kaynak kodlarım. paketleri burada oluşturup düzenliyorum. elle dokunduğum tek klasör bu.
- **build** → derleme sırasında oluşan ara dosyalar. buna karışmıyorum.
- **install** → derlenmiş, çalışmaya hazır hâli. `ros2 run` node'ları buradan buluyor. `setup.bash` dosyası da burada.
- **log** → her derlemenin kaydı. build hata verirse sebebine buradan bakılıyor.

build, install ve log silinse de sorun yok, `colcon build` hepsini yeniden oluşturuyor. asıl önemli olan **src**, yedeklenecek ve github'a atılacak olan o.

**iki tane source neden var?**
- `source /opt/ros/foxy/setup.bash` → ros 2'nin kendisini yüklüyor (`ros2` komutu, rclpy, turtlesim vs.)
- `source install/setup.bash` → benim yazdığım paketleri yüklüyor

her yeni terminal sıfırdan başladığı için ikisini de her terminalde tekrar yapmam lazım. ilkini her seferinde yazmamak için `.bashrc`'ye ekledim:

~~~bash
echo "source /opt/ros/foxy/setup.bash" >> ~/.bashrc
~~~

---

## 2. ilk publisher ve subscriber

### kavramlar

**node**
ros 2'ye bağlı çalışan tek bir program. `ros2 run` ile bir dosyayı çalıştırınca bir node açılmış oluyor. adı koddaki `super().__init__('yayinci')` satırından geliyor.

**topic**
node'ların veri gönderdiği, adı olan kanal. `/sohbet`, `/turtle1/cmd_vel` gibi. node'lar birbirinin adını bilmiyor, sadece topic adını biliyor.

**mesaj (msg)**
topic'ten giden verinin tipi. her topic tek bir tip taşıyor.

| tip | içinde ne var | nerede kullandım |
|---|---|---|
| `std_msgs/msg/String` | `data` (yazı) | `/sohbet` |
| `geometry_msgs/msg/Twist` | `linear`, `angular` (hızlar) | `/turtle1/cmd_vel` |
| `turtlesim/msg/Pose` | `x`, `y`, `theta` (konum) | `/turtle1/pose` |

**publisher ve subscriber**
- **publisher** → topic'e mesaj gönderiyor
- **subscriber** → topic'i dinliyor. her mesaj geldiğinde bir fonksiyon (**callback**) kendiliğinden çalışıyor.

konuşabilmeleri için **topic adı** ve **mesaj tipi** aynı olmalı. bir node aynı anda hem publisher hem subscriber olabiliyor. iletişim tek yönlü, mesaj gidiyor ama cevap gelmiyor.

### paket oluşturma

~~~bash
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_python ilk_paket --dependencies rclpy std_msgs
~~~

`--dependencies` yazınca rclpy ve std_msgs bağımlılıkları package.xml'e kendiliğinden ekleniyor. kodlar `ilk_paket/ilk_paket/` içine yazılıyor (iç içe aynı isim var, karıştırmamak lazım).

- **package.xml** → paketin bilgileri ve kullandığı kütüphaneler
- **setup.py** → hangi komutun hangi dosyayı çalıştıracağı

### publisher.py

saniyede bir `/sohbet` topic'ine yazı gönderiyor.

~~~python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String


class Yayinci(Node):
    def __init__(self):
        super().__init__('yayinci')
        self.publisher_ = self.create_publisher(String, 'sohbet', 10)
        self.timer = self.create_timer(1.0, self.timer_callback)
        self.sayac = 0

    def timer_callback(self):
        msg = String()
        msg.data = f'Merhaba ROS 2! Sayı: {self.sayac}'
        self.publisher_.publish(msg)
        self.get_logger().info(f'Yayınlandı: "{msg.data}"')
        self.sayac += 1


def main(args=None):
    rclpy.init(args=args)
    node = Yayinci()
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
~~~

### subscriber.py

`/sohbet`'i dinleyip gelen mesajı yazdırıyor.

~~~python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String


class Dinleyici(Node):
    def __init__(self):
        super().__init__('dinleyici')
        self.subscription = self.create_subscription(
            String, 'sohbet', self.listener_callback, 10)

    def listener_callback(self, msg):
        self.get_logger().info(f'Duyuldu: "{msg.data}"')


def main(args=None):
    rclpy.init(args=args)
    node = Dinleyici()
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
~~~

**kodda ne ne yapıyor?**
- `create_publisher(String, 'sohbet', 10)` → tip, topic adı, kuyruk boyutu
- `create_timer(1.0, ...)` → 1 saniyede bir fonksiyonu çağırıyor
- `publish(msg)` → mesajı gönderiyor
- `create_subscription(String, 'sohbet', callback, 10)` → topic'i dinliyor, mesaj gelince callback çalışıyor
- `10` → kuyruk boyutu. mesajlar hemen işlenemezse son 10 tanesi tutuluyor.
- `get_logger().info()` → ekrana yazdırıyor, ros'ta `print` yerine bu kullanılıyor

her node'da aynı olan kısım:

~~~python
rclpy.init()          # ros 2 iletişimini başlat
node = Yayinci()      # node'u oluştur
rclpy.spin(node)      # açık tut, callback'leri çalıştır
rclpy.shutdown()      # kapat
~~~

`spin` olmazsa ne timer çalışıyor ne de subscriber mesaj alıyor.

### setup.py

`entry_points` kısmına node'ları ekledim:

~~~python
entry_points={
    'console_scripts': [
        'talker = ilk_paket.publisher:main',
        'listener = ilk_paket.subscriber:main',
    ],
},
~~~

yazım şekli `komut_adı = paket_adı.dosya_adı:fonksiyon`. yani `ros2 run ilk_paket talker` deyince `publisher.py`'daki `main()` çalışıyor. buraya eklemezsem `ros2 run` node'u bulamıyor.

### derleme ve çalıştırma

~~~bash
cd ~/ros2_ws                                # src'nin içinde değil, kökte
colcon build --packages-select ilk_paket
source install/setup.bash
ros2 run ilk_paket talker                   # 1. terminal
ros2 run ilk_paket listener                 # 2. terminal
~~~

kodu her değiştirdiğimde tekrar `colcon build` yapmam lazım. her yeni terminalde de `source` gerekiyor.

```
/yayinci ---/sohbet (String)---> /dinleyici
```

---

## 3. turtlesim

**turtlesim nedir?**
ros 2'nin deneme programı. ekranda bir kaplumbağa var, klavyeyle hareket ettirip arkada node'lar ve topic'ler arasında neler olduğunu izliyoruz.

~~~bash
sudo apt install ros-foxy-turtlesim        # kurulu değilse

ros2 run turtlesim turtlesim_node          # 1. terminal: kaplumbağa penceresi
ros2 run turtlesim turtle_teleop_key       # 2. terminal: klavyeyle kontrol
~~~

ok tuşları çalışsın diye teleop terminalinin seçili olması lazım.

**hangi node hangi topic'e gönderiyor, hangisi dinliyor?**

| node | gönderdiği topic | dinlediği topic |
|---|---|---|
| `/teleop_turtle` | `/turtle1/cmd_vel` (Twist) | — |
| `/turtlesim` | `/turtle1/pose` (Pose) | `/turtle1/cmd_vel` (Twist) |

- `/teleop_turtle` bastığım tuşu hız komutuna çeviriyor ve `/turtle1/cmd_vel`'e gönderiyor.
- `/turtlesim` `/turtle1/cmd_vel`'i dinliyor ve gelen hıza göre kaplumbağayı hareket ettiriyor.
- `/turtlesim` aynı zamanda kaplumbağanın konumunu `/turtle1/pose`'a sürekli gönderiyor. yani turtlesim hem dinliyor hem gönderiyor.

```
/teleop_turtle ---/turtle1/cmd_vel---> /turtlesim ---/turtle1/pose---> (echo)
```

- **Twist** → `linear.x` ileri hız, `angular.z` dönme hızı
- **Pose** → `x`, `y` konum, `theta` baktığı yön

**izlemek için (3. terminal):**

~~~bash
ros2 node list                    # /teleop_turtle ve /turtlesim
ros2 topic list                   # /turtle1/cmd_vel, /turtle1/pose ...
ros2 topic echo /turtle1/pose     # kaplumbağa gidince x, y, theta değişiyor
ros2 topic info /turtle1/cmd_vel  # kaç gönderen, kaç dinleyen var
ros2 node info /turtlesim         # node neyi dinliyor, neye gönderiyor
rqt_graph                         # node'ları ve bağlantıları şema olarak gösteriyor
~~~

**rqt_graph**
node'ları ve aralarındaki topic'leri şema olarak gösteriyor. okun çıktığı node gönderen, girdiği node dinleyen. ilk açılışta pencere küçük geliyor, büyütmek gerekiyor. bütün topic'leri görmek için **Nodes/Topics (all)** seçip **Dead sinks** ve **Leaf topics** tiklerini kaldırıyorum, sonra ↻'ye basıyorum.

> **turtlesim'de teleop cmd_vel gönderir, turtlesim cmd_vel'i dinler ve pose gönderir.** bizim talker/listener'la aynı mantık, sadece mesaj yazı yerine hız.

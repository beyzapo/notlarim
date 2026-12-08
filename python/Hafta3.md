# HAFTA 3

## ubuntu

linux aslında bir işletim sistemi değil, sadece çekirdek (kernel). ubuntu da bu çekirdeğin üstüne yapılmış bir dağıtım, canonical diye bir şirket yapıyor. bedava, debian tabanlı. program kurmak için apt kullanılıyor.

LTS → long term support. 2 yılda bir nisanda çıkıyor, o yüzden hep .04 ile bitiyor. 5 yıl destek alıyor, ubuntu pro ile 5 yıl daha uzuyor. lts olmayanlar 9 ay falan destekleniyor o yüzden robotikte kimse kullanmıyor.

- 20.04 (focal) → desteği mayıs 2025'te bitti
- 22.04 (jammy) → mayıs 2027'ye kadar
- 24.04 (noble) → mayıs 2029'a kadar
- 26.04 (resolute) → en yenisi, 2031'e kadar

farkları: yeni olanlarda kernel, python vs. daha yeni, donanım desteği daha iyi. ama bizim için asıl olay şu → her ubuntu sürümüne farklı ros kuruluyor, o yüzden önemli.

neden robotikte linux?
- ros zaten ubuntu için yapılıyor
- açık kaynak, bedava, istersen çekirdeği bile değiştiriyorsun
- hafif, jetson / raspberry pi gibi kartlarda da çalışıyor
- sensör sürücüleri falan önce linux'a geliyor
- terminalden her şeyi yapabiliyorsun

### kurulum (kurmuyoruz sadece baktım)

dual boot = windows'un yanına ubuntu kurmak. açılışta hangisini istersen onu seçiyorsun (grub menüsü).
nasıl:
1. windows'ta disk yönetiminden yer aç
2. ubuntu iso'yu rufus ile usb'ye yaz
3. bios'tan usb ile aç
4. "install alongside windows" de
- fast startup ve bitlocker'ı kapatmak gerekebilir

kaç gb? ubuntu tek başına ~25gb ama ros, gazebo, docker derken en az 50gb lazım, 100gb verirsen rahat edersin.

sürüm yükseltme olur mu? olur, do-release-upgrade komutuyla. ama atlamalı olmuyor, 20.04'ten 24.04'e geçmek için önce 22.04'e geçmen lazım. bir de ros kuruluysa bozuluyor çünkü ros sürümü de değişmesi gerekiyor → sıfırdan kurmak daha mantıklı bence.

yedek neden? yanlış bölümü silersen ya da kurulumda bir şey olursa (elektrik gitti vs.) dosyalar gidebilir, windows açılmayabilir. o yüzden önce yedek.

---

## ros

ros = robot operating system ama adı yanıltıcı, işletim sistemi DEĞİL. linux'un üstünde çalışan bir ara katman. robotun yazılımını küçük parçalara bölüyor ve bu parçalar birbiriyle mesajlaşıyor.

kavramlar:
- node → tek bir iş yapan program. mesela biri lidar'ı okuyor, biri engeli buluyor, biri motoru sürüyor
- topic → node'ların konuştuğu kanal, adı var (/scan, /cmd_vel gibi)
- publisher → topic'e veri gönderen node
- subscriber → topic'i dinleyen node
  (birbirlerini tanımıyorlar, sadece topic adını biliyorlar, bence en mantıklı kısmı bu)
- package → node'ları, ayar dosyalarını vs. bir arada tutan klasör gibi bir şey

ros 1 vs ros 2:
- ros 1'de roscore diye bir merkez var, o çökerse her şey çöküyor. ros 2'de merkez yok
- ros 2 dds kullanıyor, daha güvenilir, gerçek zamanlıya daha uygun
- ros 2'de güvenlik var (sros2), ros 1'de yok
- ros 2 windows ve mac'te de çalışıyor
- ros 1'in son sürümü noetic'ti, mayıs 2025'te bitti → artık herkes ros 2 kullanmalı

sürümler (hangi ubuntu, ne zaman bitiyor):

| ros | ubuntu | bitiş | |
|---|---|---|---|
| noetic (ros 1) | 20.04 | mayıs 2025 | bitti |
| foxy | 20.04 | mayıs 2023 | bitti |
| galactic | 20.04 | aralık 2022 | bitti |
| humble | 22.04 | mayıs 2027 | aktif |
| iron | 22.04 | aralık 2024 | bitti |
| jazzy | 24.04 | mayıs 2029 | aktif |
| kilted | 24.04 | 2026 sonu | bitiyor |
| lyrical | 26.04 | mayıs 2031 | en yeni |

fark ettiğim şey: çift yıllarda çıkanlar lts (humble, jazzy, lyrical) ~5 yıl destekleniyor, tek yıllarda çıkanlar (galactic, iron, kilted) 1.5 yıl falan.

bizim eşleşmeler:
- 20.04 + noetic / foxy → hepsinin desteği bitmiş, sadece araştırma
- 22.04 + humble → 2027'de bitiyor
- 24.04 + jazzy → 2029'a kadar, bence bu daha mantıklı

---

## gazebo ve rviz

gazebo → 3d simülatör. robotu, sensörleri ve ortamı fizik kurallarıyla (yerçekimi, sürtünme) simüle ediyor. gerçek aracı çarpıştırmadan test etmiş oluyoruz. sanal sensörler ros'a gerçekmiş gibi veri yolluyor.

rviz → sadece görselleştirme. simülasyon yapmıyor, ros'taki veriyi ekranda gösteriyor (lidar noktaları, kamera, harita, robotun nerede olduğu, rotası).

farkı kısaca: gazebo veri üretiyor, rviz veriyi gösteriyor. rviz'i gerçek robotla da kullanabiliyorsun, gazebo şart değil.

otonom araçta: gazebo'da araç ve yol simüle ediliyor → sensör verisi ros'a geliyor → bizim kodumuz engeli bulup aracı sürüyor → rviz'de ne olduğuna bakıp hataları buluyoruz → simülasyonda çalışırsa gerçek araca geçiyor.

hangi ros hangi gazebo:
- humble → fortress
- jazzy → harmonic
- (kilted → ionic, lyrical → jetty)

---

## docker

docker → programı ihtiyacı olan her şeyle birlikte paketliyor, böylece her bilgisayarda aynı şekilde çalışıyor. sanal makineye benziyor ama daha hafif çünkü ayrı işletim sistemi açmıyor.

neden? "bende çalışıyordu" sorunu bitiyor. mesela bilgisayarda 24.04 var ama proje humble istiyor → docker'da humble çalıştırırsın, sorun yok.

- dockerfile → tarif (içine ne kurulacağı yazılıyor)
- image → tariften çıkan hazır kalıp
- container → kalıbın çalışan hali

kek gibi düşündüm: dockerfile tarif, image kalıp, container kek. bir kalıptan bir sürü kek çıkıyor.

kurulum (kurmuyoruz):
- docker desktop → siteden indirip kuruyorsun, arayüzü var. windows'ta wsl 2 lazım
- ubuntu'da terminalden docker engine → docker'ın kendi deposunu ekleyip `sudo apt install docker-ce` ile kuruluyor (komutların tamamı docs.docker.com'da)

`docker run hello-world` → kurulum düzgün mü diye test. image'ı indiriyor, çalıştırıyor, ekrana "Hello from Docker!" yazıyor. yazdıysa her şey tamam.

---

## terminal komutları

ubuntu:
- `pwd` → şu an hangi klasördeyim
- `ls` → klasördeki dosyalar
- `cd` → klasöre gir (`cd ..` geri çık)
- `mkdir` → yeni klasör
- `cp` → kopyala
- `mv` → taşı ya da adını değiştir
- `rm` → sil (dikkat geri gelmiyor!!)
- `cat` → dosyanın içini ekrana yaz
- `nano` → terminalde dosya düzenle (ctrl+o kaydet, ctrl+x çık)
- `sudo apt update` → paket listesini güncelle (bir şey kurmuyor)
- `sudo apt install` → program kur
- sudo = yönetici olarak çalıştır

ros 2:
- `source /opt/ros/<sürüm>/setup.bash` → ros'u o terminalde açıyor. her yeni terminalde yazmak lazım, .bashrc'ye eklersen otomatik oluyor
- `ros2 run` → node çalıştır
- `ros2 node list` → çalışan node'lar
- `ros2 topic list` → topic'ler
- `ros2 topic echo` → topic'e gelen mesajları canlı gösteriyor

docker:
- `docker ps` → çalışan container'lar
- `docker images` → bilgisayardaki image'lar
- `docker stop` → container'ı durdur

---

baktığım yerler: ubuntu.com, docs.ros.org, gazebosim.org, docs.docker.com

# Python Temelleri – Notlarım

## 1. Değişkenler ve Veri Tipleri

Değişkenler atanırken veri tipi yazılmaz python bunu otomatik yapar örnek olarak `yas=25` dediğimizde int oldugunu anlar

- **int** tam sayıları tutan veri tipidir
- **float** ondalıklı sayıları tutan veri tipidir
- **string** tırnak içinde kullanılan kelşmleri tutan veri tipidir

### type() kullanımı

atanan değerin tipini print ile döndür yani `print(type(25))` dediğimizde int dönmesini bekleriz

### input kullanımı

kullanıcıdan veri girmesini stirng olarak sağlarız `input("adınız:")` dediğimde ismini yazmasını bekleriz ve bu alınan değer string olarak gelir

## 2. Operatörler

### Aritmetik operatörler

| Operatör | Anlamı |
| --- | --- |
| `+` | Toplama |
| `-` | Çıkarma |
| `*` | Çarpma |
| `/` | Bölme (sonuç ondalıklı çıkar) |
| `%` | Mod |
| `//` | Tam bölme |
| `**` | Üs alma |

> **Not:** stringlerde toplama birleştirme yapar çarpma iki defa yazar

### Karşılaştırma operatörleri

| Operatör | Anlamı |
| --- | --- |
| `==` | Eşit mi |
| `!=` | Eşit değil mi |
| `>` | Büyük mü |
| `<` | Küçük mü |
| `>=` | Büyük veya eşit |
| `<=` | Küçük veya eşit |

> **Not:** sonuç true ve false olarak döner

### Mantıksal operatörler

| Operatör | Anlamı |
| --- | --- |
| `or` | En az biri doğruysa sonuç true çıkar `+` gibi |
| `not` | Değeri tersine çevirir true ise false çıakrır |
| `and` | İki koşul da doğruysa true çıkar bi yanlış varsa false `*` gibi |

## 3. Koşul Yapıları

### if, elif, else

- **if:** koşul doğruysa çalışır.
- **elif:** önceki koşullar yanlışsa yeni bir koşulu dener (istediğiniz kadar olabilir).
- **else:** hiçbir koşul sağlanmazsa çalışır.

### İç içe koşullar

Bir koşul bloğunun içine başka bir koşul yazılabilir. `if (....) if (...)` gibi

```python
if (....):
    if (...):
        ...
```

## 4. Fonksiyonlar

Fonksiyonlar `def` anahtar kelimesiyle tanımlanır. tekrar tekrar çagrılabilir fonksiyonu yazmak yeterli değil çagırılması lazım örnek olarak `çagır()` şeklinde fonksiyon ismi ve `()` yazıp çagırılır

### Parametreler

Parametre, fonksiyona dışarıdan gönderilen değerdir.

```python
def selamla(isim, mesaj="Hoş geldin"):
    print(mesaj + ", " + isim + "!")

selamla("Ali")                              # Hoş geldin, Ali!
selamla("Zeynep", "Günaydın")               # Günaydın, Zeynep!
selamla(mesaj="İyi akşamlar", isim="Can")   # isimli argüman
```

- **Zorunlu parametre:** `isim` — çağırırken verilmesi gerekir.
- **Varsayılan parametre:** `mesaj="Hoş geldin"` — verilmezse bu değer kullanılır.
- Varsayılan parametreler, zorunlu olanlardan sonra yazılır.

### return ifadesi

`return` fonksiyonun bir sonuç döndürmesini sağlar ve fonksiyonu o anda bitirir. `return` yoksa fonksiyon `None` döndürür. Sonucu başka bir hesapta kullanacaksanız `return` gerekir.

### Fonksiyonların modüler kod yazımına katkısı

- **Tekrarı önler:** Aynı kodu bir kez yazıp her yerde çağırırsınız.
- **Okunabilirlik:** `kdv_hesapla()` gibi bir isim, kodun ne yaptığını anlatır.
- **Kolay bakım:** Bir hatayı tek yerde düzeltmek yeterlidir.
- **Test edilebilirlik:** Her fonksiyon ayrı ayrı denenebilir.
- **İş bölümü:** Büyük bir problem küçük parçalara ayrılır.

## 5. Döngüler

Döngüler bir kod bloğunu tekrar tekrar çalıştırır. Kaç kez döneceği belliyse `for`, bir koşul sürdükçe dönmesi gerekiyorsa `while` kullanılır.

### for döngüsü

`for`, bir dizinin (liste, metin, range) elemanlarını sırayla gezer.

```python
for i in range(5):          # 0, 1, 2, 3, 4
    print(i)

for i in range(1, 11, 2):   # 1, 3, 5, 7, 9 (başlangıç, bitiş, adım)
    print(i)

for harf in "Python":
    print(harf)
```

`range(bitis)` bitiş değerini dahil etmez: `range(5)` 0–4 arasını üretir.

**Örnek – çarpım tablosu:**

```python
sayi = int(input("Sayı: "))
for i in range(1, 11):
    print(f"{sayi} x {i} = {sayi * i}")
```

### while döngüsü

`while`, koşul `True` olduğu sürece döner. Koşulun bir noktada `False` olmasını sağlamazsanız sonsuz döngü oluşur.

```python
sayac = 1
while sayac <= 5:
    print("Sayac:", sayac)
    sayac += 1   # unutulursa sonsuz döngü!
```

### break ve continue

- **break** Döngüyü tamamen sonlandırır.
- **continue** turu atlar, bir sonraki tura geçer.

```python
for i in range(1, 11):
    if i == 7:
        break        # 7'ye gelince döngü biter
    if i % 2 == 0:
        continue     # çift sayıları atla
    print(i)         # 1, 3, 5
```

## 6. Liste, Tuple, Dict, Set

Bu dört yapı birden fazla değeri tek değişkende saklar. Aralarındaki fark; sıralı olup olmamaları, değiştirilebilmeleri ve tekrar eden elemana izin vermeleridir.

| Yapı | Kullanım |
| --- | --- |
| list | Değişen kayıt listeleri |
| tuple | Sabit veriler (koordinat, RGB) |
| dict | Anahtar–değer eşleşmesi |
| set | Benzersiz elemanlar, küme işlemleri |

### List (Liste)

```python
meyveler = ["elma", "armut", "muz"]
print(meyveler[0])     # elma (indeks 0'dan başlar)
print(meyveler[-1])    # muz (sondan)
print(meyveler[0:2])   # ['elma', 'armut']

meyveler.append("kiraz")      # sona ekle
meyveler.insert(1, "çilek")   # araya ekle
meyveler.remove("armut")      # değere göre sil
son = meyveler.pop()          # sondakini çıkar ve döndür
meyveler.sort()               # alfabetik sırala
print(len(meyveler), "elma" in meyveler)
```

En çok kullanılanlar: `append()`, `insert()`, `remove()`, `pop()`, `sort()`, `reverse()`, `index()`, `count()`, `len()`, `sum()`, `min()`, `max()`.

### Tuple (Demet)

Oluşturulduktan sonra değiştirilemez; bu yüzden değişmemesi gereken veriler için güvenlidir.

```python
konum = (41.01, 28.97)
print(konum[0])        # 41.01
# konum[0] = 40        # TypeError: değiştirilemez

enlem, boylam = konum  # açma (unpacking)
renk = (255, 0, 0)
print(renk.count(0), renk.index(255))   # 2 0
```

Tek elemanlı tuple için virgül gerekir: `(5,)`.

### Dict (Sözlük)

Veriyi `anahtar: değer` çiftleri olarak tutar; erişim indeksle değil anahtarla yapılır.

```python
ogrenci = {"ad": "Elif", "yas": 21, "bolum": "Bilgisayar"}

print(ogrenci["ad"])               # Elif
print(ogrenci.get("not", "Yok"))   # anahtar yoksa varsayılan döner

ogrenci["yas"] = 22                # güncelle
ogrenci["sehir"] = "Ankara"        # yeni anahtar ekle
del ogrenci["bolum"]               # sil

for anahtar, deger in ogrenci.items():
    print(anahtar, ":", deger)
```

En çok kullanılanlar: `get()`, `keys()`, `values()`, `items()`, `update()`, `pop()`, `in`.

### Set (Küme)

Tekrar eden elemanları otomatik atar; sırasızdır, indeksle erişilemez.

```python
sayilar = {1, 2, 2, 3, 3, 3}
print(sayilar)   # {1, 2, 3}

sayilar.add(4)
sayilar.discard(1)

a = {1, 2, 3, 4}
b = {3, 4, 5}
print(a | b)   # birleşim {1, 2, 3, 4, 5}
print(a & b)   # kesişim {3, 4}
print(a - b)   # fark {1, 2}
```

Boş küme `set()` ile oluşturulur; `{}` boş sözlüktür.

### Mini uygulama örnekleri

**Alışveriş listesi (list)**

```python
sepet = []
while True:
    urun = input("Ürün (çıkmak için q): ")
    if urun == "q":
        break
    sepet.append(urun)
print("Sepetiniz:", sepet, "-", len(sepet), "ürün")
```

**Telefon rehberi (dict)**

```python
rehber = {"Ahmet": "0532 111 22 33", "Ayşe": "0505 444 55 66"}
isim = input("Aranacak kişi: ")
print(rehber.get(isim, "Kişi bulunamadı."))
```

**Kelime sayıcı (dict)**

```python
metin = "elma armut elma muz armut elma"
sayim = {}
for kelime in metin.split():
    sayim[kelime] = sayim.get(kelime, 0) + 1
print(sayim)   # {'elma': 3, 'armut': 2, 'muz': 1}
```

**Ortak öğrenciler (set)**

```python
matematik = {"Ali", "Elif", "Can", "Deniz"}
fizik = {"Can", "Deniz", "Mert"}
print("İki derse de kayıtlı:", matematik & fizik)
print("Sadece matematik:", matematik - fizik)
```

## 7. Sınıflar (class) ve Nesne Tabanlı Programlama

Nesne tabanlı programlamada (OOP) veriler ve o verilerle çalışan fonksiyonlar tek bir yapıda toplanır. Sınıf bir şablondur (kalıp); nesne o şablondan üretilmiş somut bir örnektir.

> **Benzetme:** “Araba” bir sınıftır; plakası 34 ABC 123 olan kırmızı araba bir nesnedir.

| Kavram | Açıklama | Gösterim |
| --- | --- | --- |
| Sınıf (class) | Nesnelerin şablonudur | `class Araba:` |
| Nesne (object) | Sınıftan üretilen örnektir genelde sınıfın baş harfiyle başlar | `a1 = Araba("Toyota")` |
| Özellik (attribute) | Nesnenin verisi markası parçası gibi | `a1.marka` |
| Metot (method) | Nesnenin davranışı (sınıf içindeki fonksiyon) | `a1.calistir()` |
| self | Metodun üzerinde çalıştığı nesnenin kendisi | `self.marka` |

### class oluşturma ve `__init__` kullanımı

`__init__` yapıcı (constructor) metottur; nesne oluşturulduğu anda otomatik çalışır ve başlangıç değerlerini atar.

```python
class Ogrenci:
    okul = "Atatürk Lisesi"   # sınıf değişkeni (tüm nesnelerde ortak)

    def __init__(self, ad, numara):
        self.ad = ad          # örnek (nesne) değişkeni
        self.numara = numara
        self.notlar = []
```

- Sınıf isimleri genelde BüyükHarfleBaşlar (`Ogrenci`, `BankaHesabi`).
- Her metodun ilk parametresi `self`'tir; çağırırken yazılmaz.

### Metot tanımlama ve nesne oluşturma

```python
class Ogrenci:
    def __init__(self, ad, numara):
        self.ad = ad
        self.numara = numara
        self.notlar = []

    def not_ekle(self, puan):
        self.notlar.append(puan)

    def ortalama(self):
        if not self.notlar:
            return 0
        return sum(self.notlar) / len(self.notlar)

    def bilgi(self):
        print(f"{self.numara} - {self.ad} | Ortalama: {self.ortalama():.1f}")


# Nesne oluşturma
o1 = Ogrenci("Ayşe", 101)
o2 = Ogrenci("Mehmet", 102)

o1.not_ekle(90)
o1.not_ekle(75)
o2.not_ekle(60)

o1.bilgi()   # 101 - Ayşe | Ortalama: 82.5
o2.bilgi()   # 102 - Mehmet | Ortalama: 60.0
```

Her nesnenin verisi kendine aittir: `o1.notlar` ile `o2.notlar` ayrı listelerdir.

### Basit sınıf temelli proje örnekleri

**Banka hesabı**

```python
class BankaHesabi:
    def __init__(self, sahip, bakiye=0):
        self.sahip = sahip
        self.bakiye = bakiye

    def para_yatir(self, miktar):
        if miktar > 0:
            self.bakiye += miktar
            print(f"{miktar} TL yatırıldı. Bakiye: {self.bakiye} TL")

    def para_cek(self, miktar):
        if miktar > self.bakiye:
            print("Yetersiz bakiye!")
        else:
            self.bakiye -= miktar
            print(f"{miktar} TL çekildi. Bakiye: {self.bakiye} TL")


hesap = BankaHesabi("Zeynep", 1000)
hesap.para_yatir(500)   # Bakiye: 1500 TL
hesap.para_cek(2000)    # Yetersiz bakiye!
```

**Kütüphane sistemi (birden fazla sınıf)**

```python
class Kitap:
    def __init__(self, ad, yazar):
        self.ad = ad
        self.yazar = yazar
        self.odunc_verildi = False


class Kutuphane:
    def __init__(self):
        self.kitaplar = []

    def kitap_ekle(self, kitap):
        self.kitaplar.append(kitap)

    def odunc_ver(self, ad):
        for k in self.kitaplar:
            if k.ad == ad and not k.odunc_verildi:
                k.odunc_verildi = True
                print(f"'{ad}' ödünç verildi.")
                return
        print(f"'{ad}' şu an mevcut değil.")

    def listele(self):
        for k in self.kitaplar:
            durum = "Ödünçte" if k.odunc_verildi else "Rafta"
            print(f"{k.ad} - {k.yazar} ({durum})")


kt = Kutuphane()
kt.kitap_ekle(Kitap("Sefiller", "Victor Hugo"))
kt.kitap_ekle(Kitap("Nutuk", "Mustafa Kemal Atatürk"))
kt.odunc_ver("Nutuk")
kt.listele()
```

### Kalıtıma kısa bir bakış

Bir sınıf, başka bir sınıfın özelliklerini ve metotlarını miras alabilir.

```python
class Hayvan:
    def __init__(self, ad):
        self.ad = ad

    def ses_cikar(self):
        print("...")


class Kedi(Hayvan):
    def ses_cikar(self):          # metodu yeniden tanımlama (override)
        print(f"{self.ad}: Miyav!")


class Kopek(Hayvan):
    def ses_cikar(self):
        print(f"{self.ad}: Hav hav!")


for h in [Kedi("Tekir"), Kopek("Karabaş")]:
    h.ses_cikar()
```



# HAFTA 2
NumPy

[!summary] Kısaca NumPy (Numerical Python), Python'da sayısal hesaplamanın temel taşı. Asıl gücü ndarray denen çok boyutlu dizi yapısından geliyor. [[#Pandas]] ve [[#Matplotlib]] dahil bilimsel Python ekosisteminin neredeyse tamamı NumPy'ın üzerine kurulu.

1. Neden NumPy'a ihtiyaç var?

Python'un kendi listeleri esnek ama sayısal işlem için yavaş. Bir listedeki her eleman aslında ayrı bir Python nesnesi; bellekte dağınık duruyor ve her işlemde tip kontrolü yapılıyor. Bir milyon sayıyı 2 ile çarpmak istediğimde listeyle bir döngü yazmam gerekiyor ve bu döngü Python yorumlayıcısında satır satır çalışıyor.

NumPy dizileri ise:

Tek tipte veri tutuyor (hepsi int64 ya da hepsi float64 gibi).
Veriyi bellekte bitişik bir blok halinde saklıyor.
İşlemleri arka planda C ile yazılmış döngülerle yapıyor.

Sonuç: aynı iş genelde 10–100 kat daha hızlı bitiyor ve kod da çok daha kısa oluyor.

python
import numpy as np

# Liste ile
liste = list(range(1_000_000))
sonuc = [x * 2 for x in liste]

# NumPy ile
dizi = np.arange(1_000_000)
sonuc = dizi * 2   # döngü yok, tek satır

[!tip] Kendime not import numpy as np kısaltması herkesin kullandığı bir gelenek. Başka bir isim vermek teknik olarak sorun değil ama okuyan kişinin kafasını karıştırır.

2. ndarray: temel yapı

ndarray, "n-dimensional array" yani n boyutlu dizi demek. Her dizinin birkaç önemli özelliği var:

Özellik	Ne anlatıyor	Örnek
ndim	Kaç boyutlu olduğu	2
shape	Her boyuttaki eleman sayısı	(3, 4)
size	Toplam eleman sayısı	12
dtype	Elemanların veri tipi	float64
itemsize	Bir elemanın bayt cinsinden boyutu	8
python
a = np.array([[1, 2, 3], [4, 5, 6]])
print(a.ndim)    # 2
print(a.shape)   # (2, 3)
print(a.size)    # 6
print(a.dtype)   # int64

Boyutları şöyle düşünüyorum:

0 boyut: tek bir sayı (skaler)
1 boyut: bir satır sayı, vektör
2 boyut: tablo, matris
3 boyut: üst üste konmuş tablolar (ör. renkli bir resim: yükseklik × genişlik × renk kanalı)
3. Dizi oluşturma yolları
Var olan veriden
python
np.array([1, 2, 3])
np.array([[1, 2], [3, 4]], dtype=float)
Hazır kalıplar
python
np.zeros((3, 4))        # hepsi 0
np.ones((2, 2))         # hepsi 1
np.full((2, 3), 7)      # hepsi 7
np.eye(3)               # 3x3 birim matris
np.empty((2, 2))        # başlatılmamış, içi rastgele çöp değer olabilir
Sayı aralıkları
python
np.arange(0, 10, 2)        # [0 2 4 6 8] — adım belirtiyorum
np.linspace(0, 1, 5)       # [0. 0.25 0.5 0.75 1.] — kaç nokta istediğimi belirtiyorum

[!note] arange mı linspace mı? arange adım büyüklüğünü sorar, bitiş değerini dahil etmez. linspace ise kaç parça istediğimi sorar ve bitişi dahil eder. Ondalıklı adımlarda arange yuvarlama hataları yüzünden bazen beklenmedik sayıda eleman verebiliyor, o yüzden ondalıklı aralıklarda linspace daha güvenli.

Rastgele sayılar

Yeni önerilen yol default_rng ile bir üreteç oluşturmak:

python
rng = np.random.default_rng(seed=42)
rng.random((2, 3))              # 0-1 arası düzgün dağılım
rng.integers(1, 7, size=10)     # zar atışı gibi 1-6 arası tam sayı
rng.normal(0, 1, size=1000)     # ortalama 0, std 1 olan normal dağılım

seed verince her çalıştırmada aynı "rastgele" sayılar geliyor. Sonuçları tekrar üretebilmek için önemli.

4. Veri tipleri (dtype)

Bir dizinin tüm elemanları aynı tipte olduğu için hangi tipi seçtiğim hem bellek kullanımını hem de doğruluğu etkiliyor.

Tam sayılar: int8, int16, int32, int64
Ondalıklı: float16, float32, float64
Diğer: bool, complex128, str_, object
python
a = np.array([1, 2, 3], dtype=np.int8)
b = a.astype(np.float32)   # tip dönüştürme yeni bir dizi döndürür

[!warning] Taşma tuzağı int8 en fazla 127 tutabiliyor. np.array([120], dtype=np.int8) + 10 hata vermeden -126 gibi saçma bir sonuç verir. Küçük tip seçerken değer aralığına dikkat etmek lazım.

Karışık tipte bir liste verirsem NumPy hepsini ortak bir tipe çeviriyor: np.array([1, 2.5]) → float64, np.array([1, "a"]) → string.

5. İndeksleme ve dilimleme
Temel indeksleme
python
a = np.array([10, 20, 30, 40, 50])
a[0]      # 10
a[-1]     # 50
a[1:4]    # [20 30 40]
a[::2]    # [10 30 50]
2 boyutlu dizilerde

Virgülle satır ve sütunu ayırıyorum: a[satir, sutun]

python
m = np.arange(12).reshape(3, 4)
# [[ 0  1  2  3]
#  [ 4  5  6  7]
#  [ 8  9 10 11]]

m[1, 2]      # 6
m[0]         # ilk satır: [0 1 2 3]
m[:, 1]      # ikinci sütun: [1 5 9]
m[1:, 2:]    # sağ alt köşe: [[6 7] [10 11]]
Boolean (mantıksal) indeksleme

Bence NumPy'ın en kullanışlı özelliklerinden biri. Bir koşul yazınca True/False dizisi oluşuyor, bunu indeks olarak verince sadece True olanlar geliyor.

python
notlar = np.array([45, 78, 92, 30, 65])
notlar > 50                 # [False True True False True]
notlar[notlar > 50]         # [78 92 65]
notlar[(notlar > 40) & (notlar < 80)]   # [45 78 65]

[!warning] Koşulları birleştirirken and/or değil &/| kullanılıyor ve her koşul parantez içine alınmalı.

Fancy indexing

Bir indeks listesi vererek istediğim elemanları istediğim sırada çekebiliyorum:

python
a = np.array([10, 20, 30, 40])
a[[3, 0, 0]]   # [40 10 10]
6. Görünüm (view) ve kopya (copy) farkı

Bu konu başta kafamı karıştırdı, o yüzden ayrı başlık açtım.

Dilimleme kopya oluşturmaz, görünüm oluşturur. Yani dilimi değiştirirsem asıl dizi de değişiyor:

python
a = np.array([1, 2, 3, 4])
b = a[1:3]
b[0] = 99
print(a)   # [ 1 99  3  4]  ← asıl dizi de değişti!

Bağımsız bir kopya istiyorsam açıkça .copy() demem gerekiyor:

python
b = a[1:3].copy()

Boolean ve fancy indexing ise her zaman kopya döndürüyor. Bir dizinin başka bir dizinin görünümü olup olmadığını b.base is a ile kontrol edebiliyorum.

7. Şekil değiştirme
python
a = np.arange(12)
a.reshape(3, 4)       # 3 satır 4 sütun
a.reshape(2, -1)      # -1: "sen hesapla" demek → (2, 6)
a.reshape(3, 4).T     # transpoz → (4, 3)
m.flatten()           # tek boyuta indir (kopya)
m.ravel()             # tek boyuta indir (mümkünse görünüm)

Boyut ekleme/çıkarma:

python
v = np.array([1, 2, 3])        # shape (3,)
v[np.newaxis, :]               # shape (1, 3) — satır vektörü
v[:, np.newaxis]               # shape (3, 1) — sütun vektörü
np.expand_dims(v, axis=0)      # aynısı
np.squeeze(...)                # 1 olan boyutları siler

Dizileri birleştirme ve bölme:

python
np.concatenate([a, b], axis=0)
np.vstack([a, b])     # alt alta
np.hstack([a, b])     # yan yana
np.split(a, 3)        # 3 eşit parçaya böl
8. Vektörel işlemler ve ufunc'lar

NumPy'da aritmetik operatörler eleman eleman çalışıyor:

python
a = np.array([1, 2, 3])
b = np.array([10, 20, 30])
a + b     # [11 22 33]
a * b     # [10 40 90]  ← matris çarpımı DEĞİL
a ** 2    # [1 4 9]

"Universal function" (ufunc) denen hazır fonksiyonlar da aynı şekilde her elemana uygulanıyor:

python
np.sqrt(a)
np.exp(a)
np.log(a)
np.sin(a)
np.abs(a)
np.round(a, 2)

Bunlara vektörleştirme deniyor: döngü yazmak yerine işlemi bütün diziye bir kerede uyguluyorum. NumPy ile çalışırken temel kural şu: Bir for döngüsü yazıyorsam muhtemelen daha iyi bir yolu vardır.

9. Broadcasting (yayınlama)

Farklı şekildeki diziler arasında işlem yapabilmeyi sağlayan kurallar bütünü. Küçük dizi, büyük dizinin şekline "uzatılmış" gibi davranıyor (gerçekte bellekte kopyalanmıyor).

python
m = np.array([[1, 2, 3],
              [4, 5, 6]])     # (2, 3)
m + 10                        # her elemana 10 ekler
m + np.array([100, 200, 300]) # her satıra aynı vektörü ekler

Kural: Şekiller sağdan sola karşılaştırılıyor. Her boyut için ya iki değer eşit olmalı ya da biri 1 olmalı. Eksik boyutlar 1 kabul ediliyor.

A	B	Sonuç
(2, 3)	(3,)	(2, 3) ✅
(2, 3)	(2, 1)	(2, 3) ✅
(4, 1)	(1, 5)	(4, 5) ✅
(2, 3)	(2,)	❌ hata

Pratik bir örnek, her sütunu kendi ortalamasına göre merkezlemek:

python
veri = rng.normal(size=(100, 3))
merkezli = veri - veri.mean(axis=0)   # (100,3) - (3,)
10. İstatistik ve toplama fonksiyonları
python
a = np.array([[1, 2, 3],
              [4, 5, 6]])
a.sum()          # 21 — hepsi
a.sum(axis=0)    # [5 7 9] — sütun toplamları
a.sum(axis=1)    # [6 15] — satır toplamları
a.mean(), a.std(), a.var()
a.min(), a.max()
a.argmin(), a.argmax()   # en küçük/büyüğün indeksi
np.median(a)
np.percentile(a, 90)
np.cumsum(a)             # kümülatif toplam

[!tip] axis'i hatırlama yolum axis=0 → "satırlar boyunca ezip" sütun başına bir sonuç bırakır. axis=1 → "sütunlar boyunca ezip" satır başına bir sonuç bırakır. Yani axis, kaybolacak boyut.

Diğer kullanışlı fonksiyonlar:

python
np.unique(a, return_counts=True)
np.sort(a)
np.argsort(a)
np.where(a > 3, "büyük", "küçük")   # koşula göre seçim
np.clip(a, 2, 5)                    # değerleri aralığa sıkıştır
np.any(a > 5), np.all(a > 0)
11. Lineer cebir
python
A = np.array([[2, 1], [1, 3]])
B = np.array([[1, 0], [0, 1]])

A @ B                    # matris çarpımı (np.dot ile aynı)
A.T                      # transpoz
np.linalg.det(A)         # determinant
np.linalg.inv(A)         # ters matris
np.linalg.eig(A)         # özdeğer ve özvektörler
np.linalg.norm(v)        # vektör uzunluğu

Doğrusal denklem sistemi çözmek: 2x + y = 5 ve x + 3y = 10

python
A = np.array([[2, 1], [1, 3]])
b = np.array([5, 10])
np.linalg.solve(A, b)    # [1. 3.]

[!note] Sistemi çözmek için inv(A) @ b yazmak yerine solve kullanmak hem daha hızlı hem sayısal olarak daha kararlı.

12. Eksik değerler ve dosya işlemleri

NumPy'da eksik değer genelde np.nan ile gösteriliyor (sadece float dizilerde çalışır).

python
a = np.array([1, np.nan, 3])
a.mean()           # nan — tek bir nan her şeyi bozar
np.nanmean(a)      # 2.0 — nan'ları yok sayar
np.isnan(a)        # [False True False]

Kaydetme ve yükleme:

python
np.save("dizi.npy", a)            # ikili format, hızlı
a = np.load("dizi.npy")
np.savetxt("dizi.csv", a, delimiter=",")
a = np.loadtxt("dizi.csv", delimiter=",")
13. Sık yaptığım hatalar
a * b yazıp matris çarpımı beklemek → @ kullanılmalı.
Dilimi değiştirip asıl dizinin değişmesine şaşırmak → .copy().
Koşullarda and kullanmak → & ve parantez.
shape (3,) ile (3, 1) aynı sanmak → broadcasting'de çok farklı sonuç verir.
Tam sayı dizisine ondalıklı değer atamak → a[0] = 2.7 sessizce 2 olur.
Özet
[x] ndarray tek tipli, bitişik bellekli, hızlı bir dizi.
[x] Döngü yerine vektörel işlemler ve ufunc'lar kullan.
[x] Broadcasting, farklı şekilleri sağdan sola eşleştirir.
[x] Dilim = görünüm, boolean/fancy indeks = kopya.
[x] axis parametresi hangi boyutun "ezileceğini" söyler.
[x] Lineer cebir için @ ve np.linalg.

Sonraki adım: NumPy dizilerine satır/sütun etiketleri eklenmiş hali gibi düşünülebilecek [[#Pandas]]'a geçmek.

Pandas

[!summary] Kısaca Pandas, tablo şeklindeki verilerle çalışmak için kullanılan kütüphane. Excel'de yaptığım filtreleme, sıralama, gruplama, birleştirme gibi işlerin hepsini kodla ve çok daha büyük verilerle yapabiliyorum. Arka planda [[#NumPy]] dizilerini kullanıyor ama bunlara satır ve sütun etiketleri ekliyor.

1. Neden Pandas?

NumPy sayısal hesaplama için harika ama gerçek dünyadaki veriler genelde:

farklı tipte sütunlar içeriyor (isim metin, yaş sayı, tarih tarih),
eksik değerler barındırıyor,
sütunlara isimle erişmeyi gerektiriyor ("yas" sütunu, 3. sütun değil).

Pandas tam olarak bu ihtiyaç için var. CSV, Excel, SQL, JSON gibi kaynaklardan veriyi okuyup temizlemek, dönüştürmek ve özetlemek için standart araç.

python
import pandas as pd
import numpy as np
2. İki temel yapı: Series ve DataFrame
Series

Tek boyutlu, etiketli bir dizi. Bir sütun gibi düşünüyorum.

python
s = pd.Series([90, 75, 60], index=["Ali", "Ayşe", "Can"])
s["Ayşe"]     # 75
s.values      # NumPy dizisi: [90 75 60]
s.index       # Index(['Ali', 'Ayşe', 'Can'])

Sözlükten de oluşturulabiliyor: pd.Series({"a": 1, "b": 2})

DataFrame

İki boyutlu tablo. Aslında aynı index'i paylaşan Series'lerin bir araya gelmesi.

python
df = pd.DataFrame({
    "isim":  ["Ali", "Ayşe", "Can", "Deniz"],
    "yas":   [21, 22, 20, 23],
    "bolum": ["Bilg", "Mat", "Bilg", "Fiz"],
    "not":   [85, 92, 70, 88]
})
	isim	yas	bolum	not
0	Ali	21	Bilg	85
1	Ayşe	22	Mat	92
2	Can	20	Bilg	70
3	Deniz	23	Fiz	88

Soldaki 0, 1, 2, 3 index. Ben belirtmezsem otomatik sayı veriliyor.

[!tip] Kendime not Bir DataFrame'den tek sütun seçince Series, çift köşeli parantezle seçince DataFrame dönüyor: df["not"] → Series, df[["not"]] → DataFrame

3. Veriyi okuma ve yazma
python
df = pd.read_csv("ogrenciler.csv")
df = pd.read_csv("veri.csv", sep=";", encoding="utf-8", index_col="id")
df = pd.read_excel("veri.xlsx", sheet_name="Sayfa1")
df = pd.read_json("veri.json")

df.to_csv("cikti.csv", index=False)   # index'i dosyaya yazma
df.to_excel("cikti.xlsx", index=False)

[!warning] Türkçe karakterler Türkçe Excel'den kaydedilmiş CSV'lerde ayraç çoğu zaman ; oluyor ve karakter kodlaması utf-8 yerine cp1254 ya da latin-1 olabiliyor. Dosya bozuk okunursa önce bu iki parametreyi deniyorum.

4. Veriyi ilk tanıma

Yeni bir veri setini açtığımda hep aynı birkaç komutu çalıştırıyorum:

python
df.head()          # ilk 5 satır
df.tail(3)         # son 3 satır
df.shape           # (satır, sütun)
df.columns         # sütun isimleri
df.dtypes          # her sütunun tipi
df.info()          # tipler + boş olmayan değer sayısı + bellek
df.describe()      # sayısal sütunların istatistik özeti
df["bolum"].value_counts()   # her kategoriden kaç tane var
df["bolum"].nunique()        # kaç farklı değer var

describe() sayım, ortalama, standart sapma, min, çeyrekler ve max değerlerini veriyor. Verinin genel dağılımını ve tuhaf değerleri (yaş = 250 gibi) hızlıca görmek için çok işe yarıyor.

5. Seçim: loc ve iloc

Pandas'ta en çok karıştırılan konu bu olabilir.

	loc	iloc
Neye göre seçer	Etikete (index adı, sütun adı)	Konuma (0, 1, 2…)
Dilimde bitiş	Dahil	Hariç (Python gibi)
python
df.loc[0, "isim"]             # 'Ali'
df.loc[0:2, ["isim", "not"]]  # 0, 1, 2. satırlar (2 dahil!)
df.iloc[0, 0]                 # 'Ali'
df.iloc[0:2, [0, 3]]          # 0 ve 1. satırlar
df.iloc[-1]                   # son satır

Index sayı olduğunda ikisi benzer görünüyor ama index'i değiştirdiğimde fark ortaya çıkıyor:

python
df2 = df.set_index("isim")
df2.loc["Ayşe", "not"]    # 92
df2.iloc[1, 2]            # 92 — aynı hücre, konumla
6. Filtreleme

NumPy'daki boolean indekslemenin aynısı:

python
df[df["not"] > 80]
df[(df["bolum"] == "Bilg") & (df["yas"] > 20)]
df[df["bolum"].isin(["Mat", "Fiz"])]
df[df["isim"].str.startswith("A")]
df[~(df["bolum"] == "Bilg")]       # ~ değil anlamına gelir

Daha okunaklı bir alternatif query:

python
df.query("not > 80 and bolum == 'Bilg'")

Filtreleyip aynı anda sütun seçmek için loc:

python
df.loc[df["not"] > 80, ["isim", "not"]]
7. Sütun ekleme, değiştirme, silme
python
df["gecti"] = df["not"] >= 60
df["not_100"] = df["not"] / 100
df["harf"] = np.where(df["not"] >= 85, "A", "B")

df = df.rename(columns={"not": "puan"})
df = df.drop(columns=["not_100"])
df = df.drop(index=[0, 2])

Birden fazla kategoriye ayırmak için pd.cut:

python
df["seviye"] = pd.cut(df["puan"],
                      bins=[0, 50, 70, 85, 100],
                      labels=["Kaldı", "Orta", "İyi", "Pekiyi"])
apply ve map

Kendi fonksiyonumu bir sütuna uygulamak:

python
df["isim_buyuk"] = df["isim"].apply(lambda x: x.upper())
df["bolum_tam"] = df["bolum"].map({"Bilg": "Bilgisayar",
                                   "Mat": "Matematik",
                                   "Fiz": "Fizik"})

[!note] apply esnek ama yavaş, çünkü her satır için Python fonksiyonu çağırıyor. Aynı işi yapan vektörel bir yol varsa (ör. .str.upper()) onu tercih etmek daha iyi.

[!warning] SettingWithCopyWarning df[df["yas"] > 20]["puan"] = 0 gibi zincirleme atama yapınca bu uyarı geliyor ve değişiklik asıl tabloya yansımayabiliyor. Doğrusu: df.loc[df["yas"] > 20, "puan"] = 0. Filtrelenmiş bir parçayla ayrıca çalışacaksam .copy() ekliyorum.

8. Eksik veriyle çalışma

Pandas eksik değerleri NaN (veya None, pd.NA) olarak gösteriyor.

python
df.isna()               # her hücre için True/False
df.isna().sum()         # sütun başına eksik sayısı
df.dropna()             # eksik içeren satırları sil
df.dropna(subset=["puan"])
df.dropna(axis=1)       # eksik içeren sütunları sil
df.fillna(0)
df["puan"] = df["puan"].fillna(df["puan"].mean())
df["sehir"] = df["sehir"].fillna("Bilinmiyor")
df.ffill()              # bir önceki değerle doldur (zaman serilerinde)

[!tip] Hangi yöntemi seçmeli?

Eksik çok azsa → silmek genelde sorun değil.
Sayısal sütunda → ortalama ya da medyan (aykırı değer varsa medyan daha güvenli).
Kategorik sütunda → en sık değer ya da "Bilinmiyor".
Zaman serisinde → önceki/sonraki değerle doldurma.

Tekrarlanan satırlar:

python
df.duplicated().sum()
df = df.drop_duplicates()
9. Sıralama
python
df.sort_values("puan")                       # artan
df.sort_values("puan", ascending=False)      # azalan
df.sort_values(["bolum", "puan"], ascending=[True, False])
df.sort_index()
df.nlargest(3, "puan")                       # en yüksek 3
10. Gruplama: groupby

"Böl – uygula – birleştir" mantığıyla çalışıyor:

Veriyi bir sütuna göre gruplara böl,
Her gruba bir fonksiyon uygula,
Sonuçları tek tabloda birleştir.
python
df.groupby("bolum")["puan"].mean()
df.groupby("bolum")["puan"].agg(["mean", "min", "max", "count"])
df.groupby(["bolum", "cinsiyet"])["puan"].mean()

Farklı sütunlara farklı fonksiyonlar, isimlendirerek:

python
ozet = df.groupby("bolum").agg(
    ort_puan=("puan", "mean"),
    ogrenci_sayisi=("isim", "count"),
    en_genc=("yas", "min")
)

Gruptaki değeri satır bazında geri yaymak için transform:

python
df["bolum_ort"] = df.groupby("bolum")["puan"].transform("mean")
df["ortalamadan_fark"] = df["puan"] - df["bolum_ort"]

agg grup başına bir satır döndürürken transform orijinal tablonun boyutunda sonuç döndürüyor. Fark bu.

11. Pivot tablo ve çapraz tablo

Excel'deki pivot tablonun aynısı:

python
pd.pivot_table(df, values="puan", index="bolum",
               columns="cinsiyet", aggfunc="mean")

pd.crosstab(df["bolum"], df["gecti"])   # frekans tablosu

Uzun ↔ geniş format dönüşümü:

python
genis = df.pivot(index="ogrenci", columns="ders", values="puan")
uzun = genis.melt(ignore_index=False, var_name="ders", value_name="puan")
12. Tabloları birleştirme
concat — alt alta veya yan yana yapıştırma
python
pd.concat([df_ocak, df_subat], ignore_index=True)
pd.concat([df1, df2], axis=1)
merge — SQL'deki JOIN
python
ogrenciler = pd.DataFrame({"ogr_id": [1, 2, 3], "isim": ["Ali", "Ayşe", "Can"]})
notlar     = pd.DataFrame({"ogr_id": [1, 2, 4], "puan": [85, 92, 60]})

pd.merge(ogrenciler, notlar, on="ogr_id", how="inner")
how	Ne döner
inner	Sadece iki tabloda da olanlar (1, 2)
left	Soldakilerin hepsi, sağda yoksa NaN (1, 2, 3)
right	Sağdakilerin hepsi (1, 2, 4)
outer	Hepsi (1, 2, 3, 4)

Anahtar sütunların isimleri farklıysa: left_on="id", right_on="ogr_id".

13. Metin ve tarih işlemleri
.str erişimcisi
python
df["isim"].str.lower()
df["isim"].str.strip()
df["isim"].str.contains("ay", case=False)
df["isim"].str.replace("ı", "i")
df["email"].str.split("@").str[1]     # alan adını al
df["isim"].str.len()
.dt erişimcisi ve tarihler
python
df["tarih"] = pd.to_datetime(df["tarih"], format="%d.%m.%Y")
df["yil"]   = df["tarih"].dt.year
df["ay"]    = df["tarih"].dt.month
df["gun"]   = df["tarih"].dt.day_name()
df["tarih"] + pd.Timedelta(days=7)

Zaman serilerinde tarihi index yapınca güzel şeyler mümkün oluyor:

python
ts = df.set_index("tarih")
ts.loc["2026-03"]                        # Mart ayının tüm verisi
ts["satis"].resample("M").sum()          # aylık toplam
ts["satis"].rolling(window=7).mean()     # 7 günlük hareketli ortalama
14. Veri tipleri ve bellek
python
df["yas"] = df["yas"].astype(int)
df["puan"] = pd.to_numeric(df["puan"], errors="coerce")  # çevrilemeyenler NaN olur
df["bolum"] = df["bolum"].astype("category")
df.memory_usage(deep=True)

Az sayıda farklı değeri olan metin sütunlarını category tipine çevirmek belleği ciddi şekilde azaltıyor ve gruplamayı hızlandırıyor.

15. Pandas ile hızlı grafik

Pandas'ın içinde [[#Matplotlib]] tabanlı bir plot metodu var:

python
df["puan"].plot(kind="hist", bins=10)
df.groupby("bolum")["puan"].mean().plot(kind="bar")
ts["satis"].plot()
df.plot(kind="scatter", x="yas", y="puan")

Keşif aşamasında çok pratik. Daha ince ayarlı grafikler için doğrudan Matplotlib kullanıyorum.

16. Örnek iş akışı
python
df = pd.read_csv("satislar.csv")
df.info()

# temizlik
df = df.drop_duplicates()
df["tarih"] = pd.to_datetime(df["tarih"])
df["tutar"] = df["tutar"].fillna(0)

# yeni sütun
df["ay"] = df["tarih"].dt.to_period("M")

# özet
aylik = (df.groupby(["ay", "kategori"])["tutar"]
           .sum()
           .reset_index()
           .sort_values("tutar", ascending=False))

aylik.to_csv("aylik_ozet.csv", index=False)

[!tip] Uzun işlemleri parantez içinde alt alta yazmak (method chaining) kodu okunaklı tutuyor.

Özet
[x] Series = etiketli tek sütun, DataFrame = etiketli tablo.
[x] loc etiketle, iloc konumla seçer; loc dilimde bitişi dahil eder.
[x] Filtrelemede &, |, ~ ve parantez.
[x] Eksik veri: isna, dropna, fillna.
[x] groupby + agg/transform analizlerin çoğunun temeli.
[x] merge = SQL JOIN, concat = yapıştırma.
[x] .str ve .dt ile metin ve tarih işlemleri.

Sonraki adım: Elde ettiğim sonuçları görselleştirmek için [[#Matplotlib]].

Matplotlib

[!summary] Kısaca Matplotlib, Python'da grafik çizmek için kullanılan en temel kütüphane. Çizgi, sütun, dağılım, histogram gibi grafiklerden tutun da yayın kalitesinde şekillere kadar hemen her şeyi yapabiliyor. Seaborn ve [[#Pandas]]'ın .plot() metodu gibi araçlar da arka planda Matplotlib kullanıyor.

1. Kurulum ve içe aktarma
python
import matplotlib.pyplot as plt
import numpy as np

pyplot, Matplotlib'in kullanıcıya en yakın modülü. plt kısaltması da tıpkı np ve pd gibi standart.

Jupyter'de grafiklerin hücrenin altında görünmesi için eskiden %matplotlib inline yazılıyordu; yeni sürümlerde genelde gerek kalmadı. Normal bir .py dosyasında ise grafiği görmek için en sonda plt.show() çağırmak şart.

2. Bir grafiğin anatomisi

Matplotlib'i anlamak için önce terimleri oturtmak gerekiyor. Ben şöyle düşünüyorum:

Figure (şekil): Tuvalin tamamı, yani pencere ya da kaydedilen resim dosyası.
Axes (eksen takımı): Tuvalin içindeki tek bir grafik alanı. Bir figürde birden fazla olabilir. İsim kafa karıştırıcı; "axis"in çoğulu gibi duruyor ama aslında "bir grafik" demek.
Axis (eksen): x ekseni ve y ekseni. Her Axes'ta iki tane (3B'de üç) var.
Artist: Ekranda görünen her şey: çizgiler, yazılar, işaretler, lejant…
Figure
 └── Axes (bir grafik)
      ├── XAxis  (tick'ler, etiket)
      ├── YAxis
      ├── Line2D, Text, Legend ...
3. İki farklı kullanım tarzı

Matplotlib'de aynı grafiği iki şekilde çizebiliyorum ve bu ilk başta kafamı çok karıştırdı.

a) pyplot tarzı (durum bazlı)

plt en son aktif olan grafiği hatırlıyor ve her komut ona uygulanıyor.

python
x = np.linspace(0, 10, 100)
plt.plot(x, np.sin(x))
plt.title("Sinüs")
plt.xlabel("x")
plt.ylabel("sin(x)")
plt.show()
b) Nesne yönelimli (OO) tarz

Figure ve Axes nesnelerini açıkça oluşturup metodlarını çağırıyorum.

python
fig, ax = plt.subplots()
ax.plot(x, np.sin(x))
ax.set_title("Sinüs")
ax.set_xlabel("x")
ax.set_ylabel("sin(x)")
plt.show()

[!tip] Hangisini kullanmalıyım? Hızlıca tek bir grafiğe bakacaksam pyplot tarzı yeterli. Ama birden fazla alt grafik varsa ya da grafik üzerinde detaylı ayar yapacaksam OO tarzı çok daha net. Ben varsayılan olarak fig, ax = plt.subplots() ile başlamayı alışkanlık haline getirdim.

Dikkat: İsimler iki tarzda biraz farklı. plt.title() ↔ ax.set_title(), plt.xlim() ↔ ax.set_xlim(). Genel kural OO tarzında başa set_ geliyor.

4. Temel grafik türleri
Çizgi grafiği — plot

Sürekli değişen ya da zamana bağlı veriler için.

python
fig, ax = plt.subplots()
ax.plot(x, np.sin(x), label="sin")
ax.plot(x, np.cos(x), label="cos")
ax.legend()
Dağılım grafiği — scatter

İki sayısal değişken arasındaki ilişkiyi görmek için.

python
rng = np.random.default_rng(0)
a = rng.normal(size=200)
b = 2 * a + rng.normal(size=200)
fig, ax = plt.subplots()
ax.scatter(a, b, alpha=0.6, s=20, c=b, cmap="viridis")

s nokta boyutu, c renk, alpha saydamlık. Renge bir değişken verip cmap ile renk skalası seçince üçüncü bir boyutu da gösterebiliyorum.

Sütun grafiği — bar / barh

Kategorileri karşılaştırmak için.

python
bolumler = ["Bilg", "Mat", "Fiz", "Kim"]
ortalama = [78, 82, 71, 75]
fig, ax = plt.subplots()
ax.bar(bolumler, ortalama, color="steelblue")
ax.barh(bolumler, ortalama)   # yatay versiyon

Kategori isimleri uzunsa yatay sütun grafiği daha okunaklı oluyor.

Histogram — hist

Tek bir değişkenin dağılımını görmek için. Veriyi aralıklara (bin) bölüp her aralıkta kaç değer olduğunu sayıyor.

python
veri = rng.normal(70, 10, 500)
fig, ax = plt.subplots()
ax.hist(veri, bins=20, edgecolor="black")

[!note] bins sayısı sonucu ciddi şekilde değiştiriyor. Çok az bin detayı gizliyor, çok fazla bin gürültü gibi görünüyor. Birkaç değer deneyip bakmak en iyisi.

Kutu grafiği — boxplot

Medyanı, çeyrekleri ve aykırı değerleri tek bakışta gösteriyor. Grupları karşılaştırmak için çok iyi.

python
fig, ax = plt.subplots()
ax.boxplot([rng.normal(70, 5, 100), rng.normal(75, 10, 100)],
           tick_labels=["A sınıfı", "B sınıfı"])

Kutunun ortasındaki çizgi medyan, kutunun alt ve üst kenarı 1. ve 3. çeyrek, bıyıklar normal aralığın sınırı, dışarıdaki noktalar aykırı değerler.

Pasta grafiği — pie
python
fig, ax = plt.subplots()
ax.pie([40, 30, 20, 10], labels=["A", "B", "C", "D"], autopct="%1.1f%%")

[!warning] Pasta grafiğinde dilimlerin büyüklüğünü göz kararı karşılaştırmak zor. Kategori sayısı 4-5'i geçiyorsa ya da değerler birbirine yakınsa sütun grafiği neredeyse her zaman daha iyi.

Diğerleri
ax.fill_between(x, y1, y2) → iki eğri arasını boyamak (ör. güven aralığı)
ax.errorbar(x, y, yerr=hata) → hata çubukları
ax.stackplot(...) → yığılmış alan grafiği
ax.imshow(matris) → matris ya da resmi renk haritası olarak göstermek (ısı haritası)
ax.step(...) → basamak grafiği
5. Görünümü özelleştirme
Çizgi stili, renk, işaretçi
python
ax.plot(x, y, color="red", linestyle="--", linewidth=2,
        marker="o", markersize=4, label="ölçüm")
ax.plot(x, y, "r--o")   # kısa yazım: renk + stil + işaretçi
Parametre	Örnek değerler
color	"red", "#1f77b4", "C0", (0.2, 0.4, 0.6)
linestyle	"-", "--", ":", "-."
marker	"o", "s", "^", "x", "."
Başlıklar ve etiketler
python
ax.set_title("Aylık Satışlar", fontsize=14, fontweight="bold")
ax.set_xlabel("Ay")
ax.set_ylabel("Tutar (TL)")
fig.suptitle("2026 Raporu")   # tüm figürün başlığı
Eksen sınırları ve tick'ler
python
ax.set_xlim(0, 10)
ax.set_ylim(-1.5, 1.5)
ax.set_xticks([0, 2, 4, 6, 8, 10])
ax.set_xticklabels(["Oca", "Mar", "May", "Tem", "Eyl", "Kas"], rotation=45)
ax.set_yscale("log")    # logaritmik eksen
Lejant ve ızgara
python
ax.legend(loc="upper right", frameon=False)
ax.grid(True, linestyle=":", alpha=0.5)

Lejantın çalışması için her çizimde label= vermiş olmam gerekiyor.

Not ve ok ekleme
python
ax.annotate("Zirve", xy=(1.57, 1), xytext=(3, 1.3),
            arrowprops=dict(arrowstyle="->"))
ax.text(5, 0, "Bir yazı", fontsize=10)
ax.axhline(0, color="gray", linewidth=0.8)   # yatay referans çizgisi
ax.axvline(5, color="gray", linestyle="--")  # dikey referans çizgisi
Gereksiz kenarları kaldırma
python
ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)

Bu küçük ayar grafiği çok daha sade gösteriyor.

6. Birden fazla grafik: subplots
python
fig, axes = plt.subplots(nrows=2, ncols=2, figsize=(10, 8))

axes[0, 0].plot(x, np.sin(x))
axes[0, 0].set_title("Sinüs")

axes[0, 1].hist(veri, bins=20)
axes[0, 1].set_title("Histogram")

axes[1, 0].scatter(a, b, s=10)
axes[1, 0].set_title("Dağılım")

axes[1, 1].bar(bolumler, ortalama)
axes[1, 1].set_title("Sütun")

fig.tight_layout()   # yazıların üst üste binmesini engeller
plt.show()
axes bir NumPy dizisi; axes[satir, sutun] ile erişiyorum.
Tek satır ya da tek sütun varsa axes tek boyutlu oluyor: axes[0], axes[1].
Hepsine aynı işlemi yapmak için: for ax in axes.flat: ax.grid(True)
sharex=True / sharey=True ile eksenleri ortak yapabiliyorum, karşılaştırmayı kolaylaştırıyor.
figsize=(genişlik, yükseklik) inç cinsinden.

Daha karmaşık yerleşimler için plt.subplot_mosaic çok pratik:

python
fig, axd = plt.subplot_mosaic([["ust", "ust"],
                               ["sol", "sag"]], figsize=(8, 6))
axd["ust"].plot(x, np.sin(x))
axd["sol"].hist(veri)
axd["sag"].scatter(a, b)
İkinci y ekseni

Farklı birimlerdeki iki veriyi aynı x ekseninde göstermek için:

python
fig, ax1 = plt.subplots()
ax1.plot(aylar, sicaklik, color="tab:red")
ax1.set_ylabel("Sıcaklık (°C)", color="tab:red")
ax2 = ax1.twinx()
ax2.bar(aylar, yagis, alpha=0.3)
ax2.set_ylabel("Yağış (mm)")
7. Stiller ve renk haritaları
python
print(plt.style.available)
plt.style.use("ggplot")
plt.style.use("seaborn-v0_8-whitegrid")
plt.style.use("default")    # varsayılana dön

Sadece bir blok için stil:

python
with plt.style.context("dark_background"):
    fig, ax = plt.subplots()
    ax.plot(x, y)

Genel ayarları rcParams ile değiştirebiliyorum:

python
plt.rcParams["font.size"] = 12
plt.rcParams["figure.figsize"] = (8, 5)
Renk haritası (colormap) seçimi
Sıralı (az→çok): viridis, plasma, Blues
Ayrışan (negatif↔pozitif, ortası anlamlı): coolwarm, RdBu
Kategorik (sırasız gruplar): tab10, Set2

[!tip] jet ve rainbow gibi gökkuşağı haritalarından kaçınmak gerekiyor; algıda eşit değil ve renk körü okuyucular için sorunlu. viridis hem renk körlüğüne uygun hem de siyah-beyaz baskıda bile sırası anlaşılıyor.

Isı haritasında renk çubuğu eklemek:

python
m = rng.random((10, 10))
fig, ax = plt.subplots()
im = ax.imshow(m, cmap="viridis")
fig.colorbar(im, ax=ax, label="Değer")
8. Kaydetme
python
fig.savefig("grafik.png", dpi=300, bbox_inches="tight")
fig.savefig("grafik.pdf")   # vektörel, ödev/makale için ideal
fig.savefig("grafik.svg")
dpi çözünürlük; ekran için 100, baskı için 300 yeterli.
bbox_inches="tight" kenardaki boşlukları kırpıyor ve dışarı taşan etiketlerin kesilmesini önlüyor.
PDF ve SVG vektörel olduğu için ne kadar büyütürsem büyüteyim bulanıklaşmıyor.

[!warning] savefig'i plt.show()'dan önce çağırmalıyım. show() pencereyi kapatınca figür temizlenebiliyor ve boş bir resim kaydediliyor.

9. NumPy ve Pandas ile birlikte kullanım

[[#NumPy]] dizileri doğrudan Matplotlib fonksiyonlarına verilebiliyor. [[#Pandas]] ile ise iki yol var:

python
import pandas as pd
df = pd.DataFrame({"ay": ["Oca", "Şub", "Mar", "Nis"],
                   "satis": [120, 150, 90, 180]})

# 1) Pandas'ın kendi plot metodu
ax = df.plot(x="ay", y="satis", kind="bar", legend=False)
ax.set_ylabel("Adet")

# 2) Doğrudan Matplotlib
fig, ax = plt.subplots()
ax.bar(df["ay"], df["satis"])

Pandas'ın plot metodu bir Axes döndürdüğü için sonrasında Matplotlib metodlarıyla ince ayar yapmaya devam edebiliyorum. Hatta var olan bir eksene çizdirebiliyorum: df.plot(ax=axes[0, 1]).

Zaman serilerinde tarih sütunu index ise Pandas x eksenini otomatik olarak tarih formatında düzenliyor.

10. İyi bir grafik için kendi kontrol listem
[ ] Grafik türü veriye uygun mu? (zaman → çizgi, kategori → sütun, dağılım → histogram/kutu, ilişki → scatter)
[ ] Başlık ne gösterdiğini söylüyor mu?
[ ] Eksen etiketleri ve birimleri var mı?
[ ] Birden fazla seri varsa lejant var mı?
[ ] Sütun grafiğinde y ekseni sıfırdan başlıyor mu? (başlamıyorsa farklar abartılı görünür)
[ ] Renkler anlamlı ve renk körlüğüne uygun mu?
[ ] Gereksiz süs (3B efekt, kalın çerçeve, fazla ızgara) var mı?
[ ] Yazılar okunacak boyutta mı, üst üste biniyor mu? (tight_layout)
11. Sık yaptığım hatalar
plt.title ile ax.set_title'ı karıştırmak → OO tarzında set_ eklemek gerekiyor.
plt.show()'dan sonra savefig → boş resim.
label= vermeden legend() çağırmak → boş lejant ve uyarı.
Döngüde her seferinde plt.figure() açıp kapatmamak → bellek doluyor; plt.close(fig) kullanmak lazım.
subplots(1, 3) sonrası axes[0, 1] yazmak → tek satırda dizi tek boyutlu, axes[1] olmalı.
Özet
[x] Figure = tuval, Axes = tek bir grafik alanı.
[x] Varsayılan başlangıç: fig, ax = plt.subplots().
[x] Temel türler: plot, scatter, bar, hist, boxplot, imshow.
[x] subplots / subplot_mosaic ile çoklu grafik, tight_layout ile düzen.
[x] savefig(..., dpi=300, bbox_inches="tight"), show()'dan önce.
[x] Pandas plot() bir Axes döndürür, Matplotlib ile ayar yapmaya devam edilebilir.

Bağlantılar: [[#NumPy]] (veri üretimi ve hesaplama) → [[#Pandas]] (veri temizleme ve özetleme) → Matplotlib (görselleştirme)

# hafta 3 notlarım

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
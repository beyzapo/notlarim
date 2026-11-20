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
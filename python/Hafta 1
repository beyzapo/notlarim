# HAFTA 1 – python temelleri

## değişkenler ve veri tipleri

python'da değişkene tip yazmıyorsun, kendisi anlıyor. `yas = 25` dersen int olduğunu biliyor.

- **int** → tam sayı (`25`)
- **float** → ondalıklı sayı (`3.14`)
- **str** → yazı, tırnak içinde (`"merhaba"`)
- **bool** → `True` / `False`

`type()` → değişkenin tipini söylüyor. `print(type(25))` → `<class 'int'>`

`input()` → kullanıcıdan veri alıyor. ama dikkat, ne yazılırsa yazılsın **string** geliyor. sayı lazımsa çevirmek gerekiyor:

~~~python
isim = input("adın: ")
yas = int(input("yaşın: "))   # int() ile sayıya çevirdim
~~~

---

## operatörler

aritmetik:

| operatör | ne yapıyor | örnek |
| --- | --- | --- |
| `+` | toplama | `5 + 2` → 7 |
| `-` | çıkarma | `5 - 2` → 3 |
| `*` | çarpma | `5 * 2` → 10 |
| `/` | bölme (hep ondalıklı çıkar) | `5 / 2` → 2.5 |
| `//` | tam bölme | `5 // 2` → 2 |
| `%` | mod (kalan) | `5 % 2` → 1 |
| `**` | üs | `5 ** 2` → 25 |

stringlerde → `+` birleştiriyor, `*` tekrarlıyor. `"ab" + "cd"` → `"abcd"`, `"ab" * 3` → `"ababab"`

karşılaştırma → `==`, `!=`, `>`, `<`, `>=`, `<=`. sonuç hep `True` ya da `False`.
(`=` atama, `==` karşılaştırma, karıştırma!!)

mantıksal:
- `and` → ikisi de doğruysa True (çarpma gibi düşündüm, bir tane 0 varsa sonuç 0)
- `or` → biri doğruysa yetiyor (toplama gibi)
- `not` → tersine çeviriyor

---

## koşullar

- `if` → koşul doğruysa çalışıyor
- `elif` → üstteki yanlışsa bunu deniyor, istediğin kadar yazabilirsin
- `else` → hiçbiri tutmazsa çalışıyor

~~~python
not_ = 75
if not_ >= 85:
    print("AA")
elif not_ >= 70:
    print("BB")
else:
    print("kaldı")
~~~

iç içe if de yazılabiliyor. python'da süslü parantez yok, **girinti (4 boşluk)** her şey. girintiyi bozarsan hata veriyor.

---

## fonksiyonlar

`def` ile tanımlanıyor. yazmak yetmiyor, çağırmak lazım → `isim()`

~~~python
def selamla(isim, mesaj="hoş geldin"):
    print(mesaj + ", " + isim)

selamla("ali")                   # hoş geldin, ali
selamla("zeynep", "günaydın")    # günaydın, zeynep
~~~

- `isim` → zorunlu parametre, vermezsen hata
- `mesaj="hoş geldin"` → varsayılan parametre, vermezsen bunu kullanıyor
- varsayılanlar hep zorunlulardan sonra yazılıyor

`return` → fonksiyondan sonuç döndürüyor ve fonksiyonu orada bitiriyor. return yoksa `None` dönüyor. sonucu başka yerde kullanacaksam return şart.

~~~python
def kare(x):
    return x * x

sonuc = kare(4) + 1   # 17
~~~

neden fonksiyon? aynı kodu tekrar tekrar yazmıyorsun, hata olursa tek yerden düzeltiyorsun, kod okunuyor (`kdv_hesapla()` adı zaten ne yaptığını söylüyor).

---

## döngüler

kaç kere döneceği belliyse → `for`, bir koşul sürdükçe → `while`

~~~python
for i in range(5):          # 0 1 2 3 4
    print(i)

for i in range(1, 11, 2):   # 1 3 5 7 9 (başla, bitir, adım)
    print(i)

for harf in "python":       # stringi harf harf geziyor
    print(harf)
~~~

`range(5)` → 5 dahil değil, 0'dan 4'e kadar.

~~~python
sayac = 1
while sayac <= 5:
    print(sayac)
    sayac += 1   # bunu unutursan sonsuz döngü!!
~~~

- `break` → döngüyü tamamen bitiriyor
- `continue` → o turu atlayıp sonrakine geçiyor

~~~python
for i in range(1, 11):
    if i == 7:
        break        # 7'de dur
    if i % 2 == 0:
        continue     # çiftleri atla
    print(i)         # 1 3 5
~~~

---

## list, tuple, dict, set

hepsi birden fazla değeri tek değişkende tutuyor. farkları:

| yapı | yazılışı | sıralı mı | değişir mi | tekrar olur mu | ne zaman |
| --- | --- | --- | --- | --- | --- |
| list | `[1, 2]` | evet | evet | evet | değişen listeler |
| tuple | `(1, 2)` | evet | **hayır** | evet | sabit veri (koordinat, rgb) |
| dict | `{"a": 1}` | evet | evet | anahtar tekrar olmaz | anahtar–değer |
| set | `{1, 2}` | hayır | evet | **hayır** | benzersiz elemanlar |

**list**

~~~python
meyveler = ["elma", "armut", "muz"]
meyveler[0]       # elma (indeks 0'dan başlıyor)
meyveler[-1]      # muz (sondan)
meyveler[0:2]     # ['elma', 'armut'] (2 dahil değil)

meyveler.append("kiraz")      # sona ekle
meyveler.insert(1, "çilek")   # araya ekle
meyveler.remove("armut")      # değere göre sil
meyveler.pop()                # sondakini çıkar
meyveler.sort()               # sırala
len(meyveler)                 # kaç eleman var
~~~

**tuple** → bir kere oluşturunca değiştiremiyorsun. değişmemesi gereken şeyler için güvenli.

~~~python
konum = (41.01, 28.97)
enlem, boylam = konum   # açma (unpacking)
# konum[0] = 40  → hata verir
~~~

tek elemanlı tuple için virgül şart → `(5,)`

**dict** → anahtar: değer. indeksle değil anahtarla ulaşıyorsun.

~~~python
ogrenci = {"ad": "elif", "yas": 21}
ogrenci["ad"]               # elif
ogrenci.get("not", "yok")   # anahtar yoksa hata vermeden "yok" dönüyor
ogrenci["yas"] = 22         # güncelle
ogrenci["sehir"] = "bursa"  # yeni ekle
del ogrenci["yas"]          # sil

for k, v in ogrenci.items():
    print(k, v)
~~~

**set** → tekrarları otomatik siliyor, sırası yok, indeksle ulaşılmıyor.

~~~python
a = {1, 2, 2, 3}    # {1, 2, 3}
b = {3, 4}
a | b   # birleşim {1, 2, 3, 4}
a & b   # kesişim {3}
a - b   # fark {1, 2}
~~~

boş set → `set()`. `{}` yazarsan boş dict oluyor, dikkat.

---

## class ve nesne tabanlı programlama (oop)

class → şablon, kalıp. nesne → o kalıptan çıkan somut şey.
"araba" bir class, plakası 16 ABC 16 olan kırmızı araba bir nesne.

- **attribute (özellik)** → nesnenin verisi (`a1.marka`)
- **method** → nesnenin yaptığı iş, class içindeki fonksiyon (`a1.calistir()`)
- **self** → "bu nesnenin kendisi". her metodun ilk parametresi, çağırırken yazmıyorsun
- **`__init__`** → constructor. nesne oluşturulduğu an otomatik çalışıyor, başlangıç değerlerini veriyor

~~~python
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


o1 = Ogrenci("ayşe", 101)
o1.not_ekle(90)
o1.not_ekle(75)
print(o1.ortalama())   # 82.5
~~~

her nesnenin verisi kendine ait. `o1.notlar` ile `o2.notlar` ayrı listeler.
class isimleri büyük harfle başlıyor (`Ogrenci`, `BankaHesabi`).

**kalıtım (inheritance)** → bir class başka bir class'ın her şeyini miras alabiliyor, istediğini de değiştirebiliyor (override).

~~~python
class Hayvan:
    def __init__(self, ad):
        self.ad = ad

    def ses(self):
        print("...")

class Kedi(Hayvan):          # Hayvan'dan miras aldı
    def ses(self):           # override
        print(self.ad + ": miyav")

Kedi("tekir").ses()   # tekir: miyav
~~~

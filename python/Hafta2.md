# HAFTA 2 – numpy, pandas, matplotlib

## numpy

numpy → python'da sayısal hesap kütüphanesi. asıl olayı `ndarray` denen çok boyutlu dizi. pandas da matplotlib de bunun üstüne kurulu.

~~~python
import numpy as np   # np kısaltmasını herkes kullanıyor
~~~

### neden liste değil de numpy?

- listede her eleman ayrı nesne, bellekte dağınık duruyor
- numpy'de hepsi **aynı tipte** ve bellekte **yan yana**
- arkası **C ile yazılmış**, döngü yazmadan hepsine birden işlem yapıyor (buna **vektörizasyon** deniyor)
- sonuç → 10-100 kat hızlı, kod da kısa

~~~python
liste = [1, 2, 3]
[x * 2 for x in liste]   # listede döngü lazım

dizi = np.array([1, 2, 3])
dizi * 2                 # [2 4 6] direkt
~~~

### ndarray özellikleri

~~~python
a = np.array([[1, 2, 3], [4, 5, 6]])
a.ndim    # 2 → kaç boyutlu
a.shape   # (2, 3) → 2 satır 3 sütun
a.size    # 6 → toplam eleman
a.dtype   # int64 → veri tipi
~~~

boyutlar → 0 boyut tek sayı, 1 boyut vektör, 2 boyut tablo (matris), 3 boyut üst üste tablolar (renkli resim: yükseklik × genişlik × renk)

### dizi oluşturma

~~~python
np.zeros((3, 4))        # hepsi 0
np.ones((2, 2))         # hepsi 1
np.full((2, 3), 7)      # hepsi 7
np.eye(3)               # birim matris
np.arange(0, 10, 2)     # [0 2 4 6 8] → adım veriyorsun, bitiş dahil değil
np.linspace(0, 1, 5)    # [0 0.25 0.5 0.75 1] → kaç parça istediğini veriyorsun, bitiş dahil

rng = np.random.default_rng(seed=42)   # seed verirsen hep aynı "rastgele" sayılar
rng.integers(1, 7, size=10)            # zar atar gibi 1-6
rng.normal(0, 1, size=1000)            # normal dağılım
~~~

### veri tipleri (dtype)

sondaki sayı → kaç **bit** yer kapladığı (8 bit = 1 byte)

| tip | boyut | ne tutar |
| --- | --- | --- |
| `int8` | 1 byte | -128 ile 127 |
| `uint8` | 1 byte | 0 ile 255 (resim pikselleri) |
| `int64` | 8 byte | çok büyük tam sayılar |
| `float32` | 4 byte | ondalıklı |
| `float64` | 8 byte | ondalıklı, daha hassas |

bit arttıkça büyük sayı tutuyor ama çok yer kaplıyor. `astype()` ile tip değiştiriliyor.

dikkat → **taşma**. `int8`'e 127'den büyük koyarsan hata vermiyor, başa sarıp saçma sayı çıkıyor.

### indeksleme

~~~python
a = np.array([10, 20, 30, 40, 50])
a[0]       # 10
a[-1]      # 50
a[1:4]     # [20 30 40]

m = np.arange(12).reshape(3, 4)
m[1, 2]    # 1. satır 2. sütun
m[:, 1]    # 1. sütunun hepsi

notlar = np.array([45, 78, 92, 30])
notlar[notlar > 50]                        # [78 92] → boolean indeksleme, en kullanışlısı
notlar[(notlar > 40) & (notlar < 80)]      # and değil & kullanılıyor, parantez şart
~~~

**view / copy olayı** → dilim kopya değil, aynı veriye bakıyor. dilimi değiştirirsen asıl dizi de değişiyor!! ayrı kopya istiyorsan → `.copy()`

### şekil değiştirme

~~~python
a = np.arange(12)
a.reshape(3, 4)     # 3x4 yap
a.reshape(2, -1)    # -1 → "sen hesapla"
m.T                 # transpoz
m.flatten()         # tek boyuta indir
np.vstack([a, b])   # alt alta birleştir
np.hstack([a, b])   # yan yana birleştir
~~~

### işlemler

- `a * b` → eleman eleman çarpım, **matris çarpımı değil**
- `a @ b` → matris çarpımı
- `np.sqrt`, `np.exp`, `np.sin`, `np.abs` → hepsine birden uygulanıyor (ufunc)
- kural → numpy'de for döngüsü yazıyorsan muhtemelen daha iyi yolu var

**broadcasting** → farklı şekildeki dizilerle işlem yapabilmek. küçük olan büyüğe uyuyor.
`m + 10` → her elemana 10 ekliyor. şekiller sağdan karşılaştırılıyor, ya eşit olmalı ya biri 1 olmalı. `(2,3)` ile `(3,)` olur, `(2,3)` ile `(2,)` hata.

### istatistik

~~~python
a.sum(), a.mean(), a.std(), a.min(), a.max()
a.argmax()       # en büyüğün indeksi
a.sum(axis=0)    # sütun sütun topla
a.sum(axis=1)    # satır satır topla
np.where(a > 3, "büyük", "küçük")
~~~

axis'i şöyle hatırlıyorum → axis = kaybolacak boyut. axis=0 satırları eziyor, sütun başına sonuç kalıyor.

lineer cebir → `np.linalg.det()` determinant, `np.linalg.inv()` ters matris, `np.linalg.solve(A, b)` denklem sistemi çözüyor.

eksik değer → `np.nan`. tek bir nan ortalamayı bozuyor, `np.nanmean()` nan'ları atlıyor.

---

## pandas

pandas → excel gibi tablolarla çalışmak için. filtreleme, sıralama, gruplama hepsi kodla. arkada numpy kullanıyor, üstüne satır ve sütun isimleri ekliyor.

numpy'den farkı → sütunlar farklı tipte olabiliyor (isim yazı, yaş sayı), sütunlara isimle ulaşılıyor, eksik veriyle uğraşmak kolay.

~~~python
import pandas as pd
~~~

### series ve dataframe

- **series** → tek sütun
- **dataframe** → tablo (series'lerin yan yana gelmiş hali)

~~~python
df = pd.DataFrame({
    "isim":  ["ali", "ayşe", "can"],
    "yas":   [21, 22, 20],
    "bolum": ["bilg", "mat", "bilg"],
    "not":   [85, 92, 70]
})
~~~

`df["not"]` → series döner, `df[["not"]]` → dataframe döner (çift parantez)

### okuma / yazma

~~~python
df = pd.read_csv("veri.csv")
df = pd.read_excel("veri.xlsx")
df.to_csv("cikti.csv", index=False)
~~~

türkçe excel'den gelen csv bozuk okunursa → `sep=";"` ve `encoding="cp1254"` dene.

### veriyi tanıma (ilk açınca hep bunlar)

~~~python
df.head()        # ilk 5 satır
df.shape         # (satır, sütun)
df.info()        # tipler, eksik var mı
df.describe()    # ortalama, min, max vs.
df["bolum"].value_counts()   # hangisinden kaç tane
~~~

### loc ve iloc (en çok karışan)

- `loc` → **isme** göre seçiyor, dilimde bitiş **dahil**
- `iloc` → **sıraya** göre seçiyor (0, 1, 2), bitiş **dahil değil**

~~~python
df.loc[0, "isim"]      # ali
df.iloc[0, 0]          # ali
df.iloc[-1]            # son satır
~~~

### filtreleme

~~~python
df[df["not"] > 80]
df[(df["bolum"] == "bilg") & (df["yas"] > 20)]
df[df["bolum"].isin(["mat", "fiz"])]
~~~

### sütun ekle / sil / değiştir

~~~python
df["gecti"] = df["not"] >= 60
df = df.rename(columns={"not": "puan"})
df = df.drop(columns=["gecti"])
df["isim"] = df["isim"].str.upper()
~~~

dikkat → `df[df["yas"] > 20]["puan"] = 0` gibi zincirleme atama çalışmayabiliyor (SettingWithCopyWarning). doğrusu → `df.loc[df["yas"] > 20, "puan"] = 0`

### eksik veri

~~~python
df.isna().sum()     # her sütunda kaç eksik var
df.dropna()         # eksik olan satırları sil
df.fillna(0)        # eksikleri 0 yap
df["puan"].fillna(df["puan"].mean())   # ortalamayla doldur
df.drop_duplicates()                   # tekrar eden satırları sil
~~~

hangisi? → eksik azsa sil, sayıysa ortalama/medyan, kategoriyse "bilinmiyor", zaman serisiyse bir öncekiyle doldur (`ffill`).

### sıralama ve gruplama

~~~python
df.sort_values("puan", ascending=False)   # büyükten küçüğe
df.groupby("bolum")["puan"].mean()        # her bölümün ortalaması
df.groupby("bolum")["puan"].agg(["mean", "min", "max"])
~~~

groupby mantığı → böl, her gruba işlem uygula, birleştir.

### tablo birleştirme

- `pd.concat([df1, df2])` → alt alta yapıştırıyor
- `pd.merge(df1, df2, on="id", how="inner")` → sql'deki join gibi, ortak sütuna göre eşleştiriyor
  - `inner` → ikisinde de olanlar
  - `left` → soldakilerin hepsi
  - `outer` → hepsi

tarih için → `pd.to_datetime()`, sonra `.dt.year`, `.dt.month` ile ayırabiliyorsun.

---

## matplotlib

matplotlib → python'da grafik çizme kütüphanesi. pandas'ın `.plot()`'u da arkada bunu kullanıyor.

~~~python
import matplotlib.pyplot as plt
~~~

### terimler

- **figure** → tuvalin tamamı (pencere / resim dosyası)
- **axes** → tuvalin içindeki tek bir grafik. adı kafa karıştırıyor ama "bir grafik" demek
- **axis** → x ve y ekseni

### iki yazım tarzı

~~~python
# 1) kısa yol
plt.plot(x, y)
plt.title("başlık")
plt.show()

# 2) nesne yönelimli (bence bu daha düzenli)
fig, ax = plt.subplots()
ax.plot(x, y)
ax.set_title("başlık")
plt.show()
~~~

ikinci tarzda başa `set_` geliyor → `plt.title()` = `ax.set_title()`

### grafik türleri, hangisi ne zaman

| grafik | komut | ne için |
| --- | --- | --- |
| çizgi | `ax.plot()` | zamana göre değişim |
| dağılım | `ax.scatter()` | iki değişken arası ilişki |
| sütun | `ax.bar()` | kategorileri karşılaştırma |
| histogram | `ax.hist()` | bir değişkenin dağılımı |
| kutu | `ax.boxplot()` | medyan, çeyrekler, aykırı değerler |
| pasta | `ax.pie()` | oranlar (ama genelde sütun daha iyi) |
| ısı haritası | `ax.imshow()` | matris / resim |

### süsleme

~~~python
ax.plot(x, y, color="red", linestyle="--", marker="o", label="ölçüm")
ax.set_xlabel("zaman")
ax.set_ylabel("hız")
ax.legend()      # label vermediysen boş çıkar
ax.grid(True)
~~~

### birden fazla grafik

~~~python
fig, axes = plt.subplots(2, 2, figsize=(10, 8))
axes[0, 0].plot(x, y)
axes[0, 1].hist(veri)
fig.tight_layout()    # yazılar üst üste binmesin
~~~

tek satırsa (`subplots(1, 3)`) → `axes[0]`, `axes[1]` diye yazılıyor, `axes[0, 1]` hata verir.

### kaydetme

~~~python
fig.savefig("grafik.png", dpi=300, bbox_inches="tight")
~~~

dikkat → `savefig` **show'dan önce** yazılmalı, yoksa boş resim kaydediyor.

renk haritası olarak `viridis` iyi (renk körlerine uygun), `jet` / `rainbow`'dan kaçın.

---

özetle akış → **numpy** (hesap) → **pandas** (tabloyu temizle, özetle) → **matplotlib** (grafiğini çiz)

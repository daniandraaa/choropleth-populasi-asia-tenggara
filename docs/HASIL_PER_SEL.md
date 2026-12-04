# Hasil notebook — panduan review per sel

Ekspor dari output yang tersimpan dalam notebook; **bukan hasil eksekusi ulang**. Nomor sel mengikuti urutan fisik notebook, termasuk sel Markdown.

[Kembali ke README](../README.md)


<a id="sel-1"></a>

## Sel 1 — markdown

# Choropleth Map Populasi Negara-Negara Asia Tenggara
### Tugas Visualisasi Data — Pemilihan Proyeksi Peta

**Anggota Kelompok:**
1. Daniandra Prayudisty Ilham - 103012300052
2. Celsyka Zahra Sabila - 103012300144
3. Zafira Nur Kamila - 103012330195
4. Ainun Widyah Astanti - 103012300101
5. Safira - 103012330038

**Deskripsi Tugas:**
> Buatlah choropleth map populasi negara-negara di Asia Tenggara. Pilih proyeksi peta yang paling sesuai. Pertimbangkan: *latitude range*, *area size variations*, dan tujuan visualisasi.

Pada pengerjaan ini, kami menyiapkan data batas negara dan populasi 2024, menganalisis karakteristik geografis Asia Tenggara (rentang lintang, rentang bujur, dan variasi luas wilayah), lalu membandingkan beberapa kandidat proyeksi secara kuantitatif dari sisi distorsi luas dan bentuk. Setelah proyeksi terbaik dipilih, kami menentukan skema klasifikasi warna yang sesuai dengan distribusi populasi, membuat choropleth utama beserta peta kepadatan sebagai pembanding, serta mengevaluasi dampaknya jika menggunakan proyeksi yang kurang tepat.


<a id="sel-2"></a>

## Sel 2 — markdown

## 1. Import Library

Library yang kami gunakan antara lain `geopandas` untuk pengolahan data spasial, `pyproj` untuk perhitungan luas geodesik dan faktor distorsi proyeksi, `mapclassify` untuk skema klasifikasi warna, serta `matplotlib` untuk visualisasi peta.


<a id="sel-3"></a>

## Sel 3 — code

<details>
<summary>Lihat kode</summary>

```python
import warnings
warnings.filterwarnings("ignore")

import numpy as np
import pandas as pd
import geopandas as gpd
import mapclassify as mc
import matplotlib.pyplot as plt
import matplotlib.patches as mpatches
import matplotlib.patheffects as pe
from matplotlib.colors import ListedColormap
from pyproj import Geod, Proj
from shapely.geometry import Point, box

pd.set_option("display.float_format", lambda x: f"{x:,.2f}")
plt.rcParams.update({"figure.dpi": 110, "font.size": 10})

print("geopandas :", gpd.__version__)
print("mapclassify:", mc.__version__)
```

</details>


```text
geopandas : 1.2.0
mapclassify: 2.11.0
```


<a id="sel-4"></a>

## Sel 4 — markdown

Seluruh library berhasil dimuat tanpa kendala, dengan `geopandas` versi 1.2.0 dan `mapclassify` versi 2.11.0.


<a id="sel-5"></a>

## Sel 5 — markdown

## 2. Memuat Data Batas Negara

Data batas negara diambil dari **Natural Earth skala 1:50 juta** (`ne_50m_admin_0_countries`), kemudian difilter berdasarkan `SUBREGION == "South-Eastern Asia"`. Kami memilih skala 1:50 juta dibanding 1:110 juta karena pada skala 1:110 juta wilayah Singapura tidak terpetakan, padahal Singapura sangat relevan untuk mengamati variasi luas antar-negara di kawasan ini.


<a id="sel-6"></a>

## Sel 6 — code

<details>
<summary>Lihat kode</summary>

```python
world = gpd.read_file("data/ne_50m_admin_0_countries.geojson")

sea = (world[world["SUBREGION"] == "South-Eastern Asia"]
       [["NAME", "ADM0_A3", "geometry"]]
       .rename(columns={"NAME": "negara", "ADM0_A3": "iso3"})
       .reset_index(drop=True))

print("CRS asli      :", world.crs)
print("Jumlah negara :", len(sea))
sea[["negara", "iso3"]]
```

</details>


```text
CRS asli      : EPSG:4326
Jumlah negara : 11
```


```text
         negara iso3
0       Vietnam  VNM
1   Timor-Leste  TLS
2      Thailand  THA
3     Singapore  SGP
4   Philippines  PHL
5      Malaysia  MYS
6          Laos  LAO
7     Indonesia  IDN
8      Cambodia  KHM
9       Myanmar  MMR
10       Brunei  BRN
```


<a id="sel-7"></a>

## Sel 7 — markdown

Terdapat **11 negara** Asia Tenggara yang terbaca (10 anggota ASEAN ditambah Timor-Leste). Data ini masih menggunakan sistem koordinat geografis WGS84 / CRS84 (lintang–bujur) sehingga belum diproyeksikan. Jika langsung di-plot tanpa transformasi, derajat bujur dan lintang akan diperlakukan seperti koordinat kartesian biasa (setara proyeksi *Plate Carrée*).


<a id="sel-8"></a>

## Sel 8 — markdown

## 3. Data Populasi 2024

Untuk data populasi, kami menggunakan estimasi tahun **2024** dari World Bank (`SP.POP.TOTL`, berbasis UN World Population Prospects) alih-alih kolom `POP_EST` bawaan Natural Earth yang masih merujuk data 2019. Kami juga menggabungkan data **luas daratan resmi** (`AG.LND.TOTL.K2`) untuk menghitung kepadatan penduduk.


<a id="sel-9"></a>

## Sel 9 — code

<details>
<summary>Lihat kode</summary>

```python
pop_data = pd.DataFrame({
    "iso3": ["IDN", "PHL", "VNM", "THA", "MMR", "MYS", "KHM", "LAO", "SGP", "TLS", "BRN"],
    "populasi": [283_487_931, 115_843_670, 100_987_686, 71_668_011, 54_500_091,
                 35_557_673, 17_638_801, 7_769_819, 6_036_860, 1_400_638, 462_721],
    "luas_daratan_km2": [1_877_519, 298_170, 313_429, 510_890, 652_670,
                         328_550, 176_520, 230_800, 718, 14_870, 5_270],
})

sea = sea.merge(pop_data, on="iso3", how="left")
sea["populasi_juta"] = sea["populasi"] / 1e6
sea["kepadatan"] = sea["populasi"] / sea["luas_daratan_km2"]

print("Data yang tidak match:", sea["populasi"].isna().sum())
sea.drop(columns="geometry").sort_values("populasi", ascending=False)
```

</details>


```text
Data yang tidak match: 0
```


```text
         negara iso3   populasi  luas_daratan_km2  populasi_juta  kepadatan
7     Indonesia  IDN  283487931           1877519         283.49     150.99
4   Philippines  PHL  115843670            298170         115.84     388.52
0       Vietnam  VNM  100987686            313429         100.99     322.20
2      Thailand  THA   71668011            510890          71.67     140.28
9       Myanmar  MMR   54500091            652670          54.50      83.50
5      Malaysia  MYS   35557673            328550          35.56     108.23
8      Cambodia  KHM   17638801            176520          17.64      99.93
6          Laos  LAO    7769819            230800           7.77      33.66
3     Singapore  SGP    6036860               718           6.04   8,407.88
1   Timor-Leste  TLS    1400638             14870           1.40      94.19
10       Brunei  BRN     462721              5270           0.46      87.80
```


<a id="sel-10"></a>

## Sel 10 — markdown

Proses penggabungan data berhasil untuk seluruh 11 negara tanpa nilai kosong. Dari tabel di atas sudah terlihat ketimpangan yang cukup mencolok:

- **Populasi sangat timpang:** Indonesia (~283 juta) memiliki jumlah penduduk sekitar **613 kali** lipat Brunei (~0,46 juta).
- **Luas wilayah sangat bervariasi:** Indonesia (~1,88 juta km²) sekitar **2.600 kali** lebih luas daripada Singapura (~718 km²).
- **Kepadatan berkebalikan dengan luas:** Singapura justru paling padat (~8.400 jiwa/km²) meski luas wilayahnya paling kecil.

Kondisi inilah yang membuat pemilihan proyeksi dan skema klasifikasi warna perlu dipertimbangkan secara cermat.


<a id="sel-11"></a>

## Sel 11 — markdown

## 4. Eksplorasi Distribusi Data Populasi

Sebelum menentukan skema warna, kami memeriksa distribusi data populasi terlebih dahulu untuk melihat tingkat kemiringan (*skewness*) serta proporsi Indonesia terhadap total kawasan.


<a id="sel-12"></a>

## Sel 12 — code

<details>
<summary>Lihat kode</summary>

```python
p = sea["populasi_juta"]
total = p.sum()

ringkas = pd.Series({
    "Total populasi (juta)": total,
    "Rata-rata (juta)": p.mean(),
    "Median (juta)": p.median(),
    "Skewness": p.skew(),
    "Rasio maks/min": p.max() / p.min(),
    "Porsi Indonesia (%)": p.max() / total * 100,
    "Porsi 3 negara terbesar (%)": p.nlargest(3).sum() / total * 100,
})
display(ringkas.to_frame("nilai"))

fig, axes = plt.subplots(1, 2, figsize=(11, 3.8))
urut = sea.sort_values("populasi_juta")
axes[0].barh(urut["negara"], urut["populasi_juta"], color="#4C72B0")
axes[0].set_title("Populasi (skala linear)")
axes[0].set_xlabel("juta jiwa")
axes[1].barh(urut["negara"], urut["populasi_juta"], color="#4C72B0")
axes[1].set_xscale("log")
axes[1].set_title("Populasi (skala log)")
axes[1].set_xlabel("juta jiwa (log)")
plt.tight_layout()
plt.show()
```

</details>


```text
                             nilai
Total populasi (juta)       695.35
Rata-rata (juta)             63.21
Median (juta)                35.56
Skewness                      2.08
Rasio maks/min              612.65
Porsi Indonesia (%)          40.77
Porsi 3 negara terbesar (%)  71.95
```


![Output sel 12](assets/sel-12-output-2.png)


<a id="sel-13"></a>

## Sel 13 — markdown

Dari ringkasan statistik dan grafik di atas:

- Total populasi Asia Tenggara mencapai sekitar **695 juta jiwa**, dengan **Indonesia menyumbang ~41%**. Tiga negara teratas (Indonesia, Filipina, Vietnam) sudah mencakup ~72% penduduk kawasan.
- **Mean (~63 juta) jauh lebih tinggi dari median (~35,6 juta)** dengan *skewness* positif yang tinggi (~2,1). Distribusinya sangat miring ke kanan karena keberadaan Indonesia sebagai *outlier* besar.
- Pada skala linear, Brunei, Timor-Leste, Singapura, dan Laos tampak sangat kecil, sedangkan pada skala logaritmik sebaran antar-negara jauh lebih terbaca.

Dengan distribusi seperti ini, pemakaian *equal interval* akan menumpuk 7 dari 11 negara pada kelas pertama sehingga peta menjadi kurang informatif. Batas kelas yang mengikuti pola logaritmik atau metode berbasis distribusi seperti *Natural Breaks* lebih cocok untuk diuji selanjutnya.


<a id="sel-14"></a>

## Sel 14 — markdown

## 5. Karakteristik Wilayah: Latitude Range dan Area Size Variation

Untuk menjawab pertimbangan **rentang lintang** dan **variasi luas**, kami menghitung langsung *bounding box* kawasan serta **luas geodesik** tiap negara pada elipsoid WGS84 menggunakan `pyproj.Geod`. Luas geodesik ini bebas dari distorsi proyeksi sehingga dapat dijadikan acuan saat mengevaluasi error luas tiap kandidat proyeksi.


<a id="sel-15"></a>

## Sel 15 — code

<details>
<summary>Lihat kode</summary>

```python
minx, miny, maxx, maxy = sea.total_bounds
print(f"Rentang bujur : {minx:.1f}°BT  s.d. {maxx:.1f}°BT  (lebar {maxx - minx:.1f}°)")
print(f"Rentang lintang: {miny:.1f}°   s.d. {maxy:.1f}°LU  (tinggi {maxy - miny:.1f}°)")
print(f"Titik tengah   : {(minx + maxx) / 2:.1f}°BT, {(miny + maxy) / 2:.1f}°")
print(f"Rasio lebar : tinggi = {(maxx - minx) / (maxy - miny):.2f} : 1")

geod = Geod(ellps="WGS84")
sea["luas_geodesik_km2"] = [abs(geod.geometry_area_perimeter(g)[0]) / 1e6 for g in sea.geometry]

sea["lat_min"] = sea.geometry.bounds["miny"]
sea["lat_max"] = sea.geometry.bounds["maxy"]

tabel_luas = (sea[["negara", "luas_geodesik_km2", "lat_min", "lat_max"]]
              .sort_values("luas_geodesik_km2", ascending=False))
display(tabel_luas)

print(f"Negara terbesar / terkecil (luas) = "
      f"{tabel_luas.luas_geodesik_km2.max() / tabel_luas.luas_geodesik_km2.min():,.0f} kali")
```

</details>


```text
Rentang bujur : 92.2°BT  s.d. 141.0°BT  (lebar 48.8°)
Rentang lintang: -10.9°   s.d. 28.5°LU  (tinggi 39.4°)
Titik tengah   : 116.6°BT, 8.8°
Rasio lebar : tinggi = 1.24 : 1
```


```text
         negara  luas_geodesik_km2  lat_min  lat_max
7     Indonesia       1,863,914.87   -10.91     5.91
9       Myanmar         660,975.35     9.88    28.52
2      Thailand         513,909.83     5.64    20.42
0       Vietnam         327,847.60     8.58    23.35
5      Malaysia         326,202.36     0.86     7.35
4   Philippines         289,182.38     5.06    20.84
6          Laos         228,233.13    13.92    22.50
8      Cambodia         180,669.81    10.41    14.71
1   Timor-Leste          14,958.30    -9.51    -8.14
10       Brunei           5,647.20     4.02     5.02
3     Singapore             482.78     1.27     1.45
```


```text
Negara terbesar / terkecil (luas) = 3,861 kali
```


<a id="sel-16"></a>

## Sel 16 — markdown

Berdasarkan hasil perhitungan geometri:

1. **Latitude range** kawasan ini membentang dari **10,9°LS hingga 28,5°LU** (rentang ~39,4°) dan melintasi garis khatulistiwa, mulai dari wilayah selatan Indonesia (Pulau Rote/Timor) hingga ujung utara Myanmar. Rentang lintang rendah hingga menengah ini membuat distorsi tidak akan seekstrem wilayah lintang tinggi, tetapi tetap ada perbedaan distorsi yang tidak seragam antara bagian utara dan selatan.
2. Kawasan ini **sedikit lebih lebar daripada tingginya** (~48,8° bujur berbanding ~39,4° lintang, rasio ~1,24 : 1) dengan titik tengah di sekitar **116,6°BT, 8,8°LU**, yang kemudian kami jadikan acuan pusat proyeksi.
3. **Variasi luas sangat ekstrem:** berdasarkan poligon skala 1:50 juta, luas Indonesia (~1,86 juta km²) mencapai sekitar **3.900 kali** luas Singapura (~480 km², karena garis pantai reklamasi tersederhanakan pada skala ini), sementara Brunei sekitar ~5.600 km².

Karena variasi luas yang sangat besar tersebut, negara kecil seperti Singapura dan Brunei berisiko sulit terlihat pada peta kawasan sehingga nantinya perlu dibantu dengan *inset*.


<a id="sel-17"></a>

## Sel 17 — markdown

## 6. Kandidat Proyeksi dan Perbandingan Visual

Pada choropleth map, warna merepresentasikan nilai pada suatu wilayah sehingga proporsi luas area di peta harus akurat agar bobot visual tiap negara tidak bias. Oleh karena itu, kami membandingkan empat kandidat proyeksi berikut:

| Proyeksi | Sifat | Alasan Evaluasi |
|---|---|---|
| **Plate Carrée** (Equirectangular) | Bukan conformal, bukan equal-area | Hasil default saat koordinat lat/lon langsung di-plot |
| **Web Mercator** (EPSG:3857) | Conformal (bentuk lokal terjaga) | Proyeksi yang umum dipakai pada peta web |
| **Lambert Azimuthal Equal-Area (LAEA)** | Equal-area, azimutal | Sesuai untuk kawasan yang bentuknya relatif kompak |
| **Albers Equal-Area Conic** | Equal-area, kerucut | Umum digunakan untuk wilayah yang memanjang timur–barat |

Parameter LAEA dan Albers disesuaikan dengan karakteristik wilayah dari Bagian 5:
- **Pusat proyeksi:** 118°BT, 8°LU (dibulatkan dari titik tengah kawasan).
- **Paralel standar Albers:** menggunakan *one-sixth rule* (1/6 rentang dari batas selatan dan utara), yakni −10,9 + 39,4/6 ≈ **−4°** dan 28,5 − 39,4/6 ≈ **22°**.


<a id="sel-18"></a>

## Sel 18 — code

<details>
<summary>Lihat kode</summary>

```python
PROYEKSI = {
    "Plate Carrée":   "+proj=eqc +lon_0=118 +datum=WGS84 +units=m",
    "Web Mercator":   "EPSG:3857",
    "LAEA (118°BT, 8°LU)": "+proj=laea +lat_0=8 +lon_0=118 +datum=WGS84 +units=m",
    "Albers (−4°, 22°)":   "+proj=aea +lat_1=-4 +lat_2=22 +lat_0=8 +lon_0=118 +datum=WGS84 +units=m",
}

bbox_konteks = box(82, -20, 152, 36)
konteks = gpd.clip(world[["NAME", "geometry"]], bbox_konteks)

def graticule(step=10):
    from shapely.geometry import LineString
    garis = []
    for lon in range(80, 160, step):
        garis.append(LineString([(lon, lat) for lat in np.linspace(-20, 36, 60)]))
    for lat in range(-20, 40, step):
        garis.append(LineString([(lon, lat) for lon in np.linspace(80, 155, 80)]))
    return gpd.GeoDataFrame(geometry=garis, crs="EPSG:4326")

grat = graticule()

fig, axes = plt.subplots(2, 2, figsize=(13, 10))
for ax, (nama, crs) in zip(axes.flat, PROYEKSI.items()):
    k = konteks.to_crs(crs)
    s = sea.to_crs(crs)
    g = grat.to_crs(crs)
    k.plot(ax=ax, color="#eeeeee", edgecolor="white", linewidth=0.4)
    g.plot(ax=ax, color="#9aa7b8", linewidth=0.5, linestyle="--")
    s.plot(ax=ax, color="#7fa7c9", edgecolor="#2b4c6f", linewidth=0.5)
    x0, y0, x1, y1 = s.total_bounds
    pad = 0.06 * max(x1 - x0, y1 - y0)
    ax.set_xlim(x0 - pad, x1 + pad); ax.set_ylim(y0 - pad, y1 + pad)
    ax.set_title(nama, fontsize=12, fontweight="bold")
    ax.set_xticks([]); ax.set_yticks([])
plt.suptitle("Asia Tenggara pada empat proyeksi (garis putus-putus = graticule tiap 10°)", fontsize=13)
plt.tight_layout()
plt.show()
```

</details>


![Output sel 18](assets/sel-18-output-1.png)


<a id="sel-19"></a>

## Sel 19 — markdown

Secara visual terlihat beberapa perbedaan antar-proyeksi:

- **Plate Carrée:** garis graticule membentuk kotak persegi yang seragam, membuat wilayah utara (Myanmar, Laos, Vietnam utara) tampak sedikit melebar ke arah timur–barat.
- **Web Mercator:** jarak antar-paralel makin renggang ke utara sehingga Myanmar dan kawasan Indocina terlihat lebih tinggi dan besar dibandingkan Indonesia di sekitar khatulistiwa.
- **LAEA dan Albers:** garis bujur sedikit menguncup ke arah utara mengikuti bentuk bumi, sehingga proporsi negara terlihat lebih natural.

Karena Asia Tenggara berada di lintang rendah, perbedaan visualnya tidak terlalu mencolok jika hanya dilihat sekilas. Untuk memastikan pilihan proyeksi lebih objektif, kami mengukur distorsinya secara kuantitatif pada bagian berikutnya.


<a id="sel-20"></a>

## Sel 20 — markdown

## 7. Mengukur Distorsi Secara Kuantitatif

Evaluasi kuantitatif dilakukan melalui dua metrik:

**(a) Distorsi luas per negara**, dengan membandingkan luas poligon hasil proyeksi terhadap luas geodesik acuan:

$$\text{error luas (\%)} = \left(\frac{\text{luas terproyeksi}}{\text{luas geodesik}} - 1\right)\times 100$$

**(b) Faktor distorsi Tissot di seluruh daratan Asia Tenggara**, menggunakan grid titik setiap 0,5° dan `Proj.get_factors()` untuk menghitung *areal scale* (1,0 berarti luas tepat; 1,28 berarti luas membesar 28%) serta *angular distortion* (0° berarti bentuk lokal tanpa distorsi).


<a id="sel-21"></a>

## Sel 21 — code

<details>
<summary>Lihat kode</summary>

```python
err = sea[["negara"]].copy()
for nama, crs in PROYEKSI.items():
    luas_proj = sea.to_crs(crs).area / 1e6
    err[nama] = (luas_proj / sea["luas_geodesik_km2"] - 1) * 100
err["lat_max"] = sea["lat_max"]
err = err.sort_values("lat_max", ascending=False).set_index("negara")
print("Error luas per negara (%), diurutkan dari negara paling utara:")
display(err.round(2))

daratan = sea.union_all()
grid = [(x, y) for x in np.arange(92, 141.5, 0.5) for y in np.arange(-11, 29, 0.5)
        if daratan.contains(Point(x, y))]
lon, lat = np.array(grid).T

rekap = []
for nama, crs in PROYEKSI.items():
    p = Proj("+proj=merc +datum=WGS84") if crs == "EPSG:3857" else Proj(crs)
    f = p.get_factors(lon, lat)
    rekap.append({
        "proyeksi": nama,
        "areal scale min": f.areal_scale.min(),
        "areal scale maks": f.areal_scale.max(),
        "selisih areal (%)": (f.areal_scale.max() / f.areal_scale.min() - 1) * 100,
        "distorsi sudut rata2 (°)": f.angular_distortion.mean(),
        "distorsi sudut maks (°)": f.angular_distortion.max(),
    })
rekap = pd.DataFrame(rekap).set_index("proyeksi")
print(f"Jumlah titik grid di daratan: {len(lon)}")
display(rekap.round(3))
```

</details>


```text
Error luas per negara (%), diurutkan dari negara paling utara:
```


```text
             Plate Carrée  Web Mercator  LAEA (118°BT, 8°LU)  \
negara                                                         
Myanmar              7.41         16.11                -0.00   
Vietnam              4.68         10.31                 0.00   
Laos                 5.48         11.96                -0.00   
Philippines          2.35          5.45                -0.00   
Thailand             3.73          8.30                 0.00   
Cambodia             2.51          5.77                -0.00   
Malaysia             0.25          1.18                -0.00   
Indonesia            0.24          1.15                -0.00   
Brunei               0.31          1.30                 0.00   
Singapore            0.03          0.73                -0.00   
Timor-Leste          1.19          3.07                 0.00   

             Albers (−4°, 22°)  lat_max  
negara                                   
Myanmar                  -0.00    28.52  
Vietnam                   0.00    23.35  
Laos                     -0.00    22.50  
Philippines              -0.00    20.84  
Thailand                  0.00    20.42  
Cambodia                 -0.00    14.71  
Malaysia                  0.00     7.35  
Indonesia                -0.00     5.91  
Brunei                    0.00     5.02  
Singapore                -0.00     1.45  
Timor-Leste               0.00    -8.14
```


```text
Jumlah titik grid di daratan: 1472
```


```text
                     areal scale min  areal scale maks  selisih areal (%)  \
proyeksi                                                                    
Plate Carrée                    1.00              1.13              13.17   
Web Mercator                    1.00              1.28              28.08   
LAEA (118°BT, 8°LU)             1.00              1.00               0.00   
Albers (−4°, 22°)               1.00              1.00               0.00   

                     distorsi sudut rata2 (°)  distorsi sudut maks (°)  
proyeksi                                                                
Plate Carrée                             1.47                     7.09  
Web Mercator                             0.00                     0.00  
LAEA (118°BT, 8°LU)                      1.35                     3.53  
Albers (−4°, 22°)                        1.63                     3.62
```


<a id="sel-22"></a>

## Sel 22 — markdown

Dari hasil perhitungan di atas:

**Distorsi luas per negara:**
- **Web Mercator** membesarkan luas secara tidak merata: Myanmar +16,1%, Laos +12,0%, Vietnam +10,3%, dan Thailand +8,3%, sedangkan Indonesia dan Malaysia hanya +1,2%. Akibatnya, Myanmar mendapat pembesaran luas visual sekitar 15 poin persen lebih besar dibanding Indonesia—sebuah bias sistematis ke arah utara.
- **Plate Carrée** menunjukkan pola bias serupa dengan besaran lebih kecil (Myanmar +7,4%, Indonesia +0,2%).
- **LAEA dan Albers** menghasilkan error luas **0,00%** di seluruh negara karena keduanya bersifat equal-area.

**Faktor Tissot:**
- **Web Mercator:** *areal scale* berkisar 1,00 hingga **1,28** (selaras dengan teori sec²(28,5°) ≈ 1,29), dengan distorsi sudut 0° karena bersifat conformal.
- **Plate Carrée:** *areal scale* mencapai ~1,13 dan distorsi sudut hingga ~7°, sehingga luas maupun bentuk sama-sama terdistorsi.
- **LAEA:** *areal scale* tepat 1,00 di semua titik dengan distorsi sudut maksimum **~3,5°** (rata-rata ~1,35°).
- **Albers:** *areal scale* juga tepat 1,00 dengan distorsi sudut maksimum **~3,6°** (rata-rata ~1,63°).

Kedua proyeksi equal-area sama-sama memenuhi syarat akurasi luas untuk choropleth, tetapi **LAEA sedikit lebih unggul** pada distorsi bentuk baik rata-rata maupun maksimumnya. Hal ini sesuai dengan bentuk Asia Tenggara yang relatif kompak (rasio lebar–tinggi ~1,24 : 1), sehingga proyeksi azimutal lebih pas dibandingkan proyeksi kerucut yang lebih ideal untuk wilayah memanjang timur–barat.


<a id="sel-23"></a>

## Sel 23 — markdown

### 7.1 Visualisasi Tissot Indicatrix

Untuk melihat pola distorsi secara langsung pada peta, kami memplot **lingkaran Tissot** berupa lingkaran geodesik berjari-jari 250 km yang ukurannya identik di permukaan bumi, lalu membandingkan tampilannya pada Web Mercator dan LAEA.


<a id="sel-24"></a>

## Sel 24 — code

<details>
<summary>Lihat kode</summary>

```python
from shapely.geometry import Polygon

def lingkaran_geodesik(lon0, lat0, r_km=250, n=72):
    az = np.linspace(0, 360, n)
    lons, lats, _ = geod.fwd(np.full(n, lon0), np.full(n, lat0), az, np.full(n, r_km * 1000))
    return Polygon(zip(lons, lats))

pusat = [(lo, la) for lo in range(95, 141, 9) for la in range(-8, 29, 9)]
tissot = gpd.GeoDataFrame(geometry=[lingkaran_geodesik(lo, la) for lo, la in pusat], crs="EPSG:4326")
tissot["lat"] = [la for _, la in pusat]

fig, axes = plt.subplots(1, 2, figsize=(13, 5.8))
for ax, nama in zip(axes, ["Web Mercator", "LAEA (118°BT, 8°LU)"]):
    crs = PROYEKSI[nama]
    konteks.to_crs(crs).plot(ax=ax, color="#eeeeee", edgecolor="white", linewidth=0.4)
    sea.to_crs(crs).plot(ax=ax, color="#cfdceb", edgecolor="#8aa1ba", linewidth=0.4)
    t = tissot.to_crs(crs)
    t.plot(ax=ax, column="lat", cmap="coolwarm", alpha=0.75, edgecolor="black", linewidth=0.5)
    x0, y0, x1, y1 = sea.to_crs(crs).total_bounds
    pad = 0.06 * max(x1 - x0, y1 - y0)
    ax.set_xlim(x0 - pad, x1 + pad); ax.set_ylim(y0 - pad, y1 + pad)
    ax.set_xticks([]); ax.set_yticks([]); ax.set_xlabel(""); ax.set_ylabel("")
    ax.set_title(nama, fontsize=12, fontweight="bold")
    ax.set_xlabel(""); ax.set_ylabel("")

    luas = t.area
    rasio = luas[tissot.lat == tissot.lat.max()].mean() / luas[tissot.lat == tissot.lat.min()].mean()
    ax.text(0.02, 0.02, f"Luas tampilan lingkaran 28°LU ÷ 8°LS = {rasio:.2f}×",
            transform=ax.transAxes, fontsize=10, bbox=dict(fc="white", ec="grey"))

plt.suptitle("Tissot indicatrix: lingkaran berjari-jari 250 km di permukaan bumi", fontsize=13)
plt.tight_layout()
plt.show()
```

</details>


![Output sel 24](assets/sel-24-output-1.png)


<a id="sel-25"></a>

## Sel 25 — markdown

Pada **Web Mercator**, lingkaran di 28°LU tampak sekitar **1,25 kali** lebih luas daripada lingkaran di 8°LS meski ukuran aslinya sama persis. Sebaliknya, pada **LAEA**, rasionya tepat **1,00** sehingga lingkaran di utara dan selatan berukuran sama, dengan sedikit pemanjangan bentuk di tepi peta sesuai distorsi sudut maksimum ~3,5°. Selisih luas ~25% pada Web Mercator cukup besar untuk memengaruhi persepsi perbandingan visual antar-wilayah utara dan ekuator.


<a id="sel-26"></a>

## Sel 26 — markdown

### 7.2 Keputusan Proyeksi

Merangkum ketiga aspek pertimbangan pada tugas:

| Pertimbangan | Temuan | Konsekuensi |
|---|---|---|
| **Latitude range** (~11°LS – 28,5°LU, melintasi ekuator) | Distorsi Mercator tidak seragam: +1% di ekuator hingga +28% di utara Myanmar | Proyeksi silinder conformal menimbulkan bias utara–selatan |
| **Area size variation** (Indonesia ≈ 3.900× Singapura) | Perbandingan luas antar-negara harus proporsional; negara kecil sulit terlihat | Membutuhkan proyeksi **equal-area** serta inset untuk negara kecil |
| **Tujuan visualisasi** (membandingkan populasi antar-negara lewat warna) | Luas bidang warna memengaruhi bobot visual yang ditangkap pembaca | Luas area tidak boleh membesar atau mengecil secara artifisial |

Berdasarkan evaluasi tersebut, kami memilih **Lambert Azimuthal Equal-Area (LAEA) yang berpusat di 118°BT, 8°LU** (`+proj=laea +lat_0=8 +lon_0=118 +datum=WGS84`). Proyeksi ini menjamin error luas 0% untuk semua negara, memiliki distorsi bentuk terkecil di antara kandidat equal-area (maksimum ~3,5°), serta menyebarkan distorsi secara simetris dari pusat kawasan. Albers dengan paralel standar −4° dan 22° juga layak sebagai alternatif dengan selisih performa yang tipis, sedangkan Web Mercator kurang tepat untuk choropleth ini.


<a id="sel-27"></a>

## Sel 27 — code

<details>
<summary>Lihat kode</summary>

```python
CRS_TERPILIH = PROYEKSI["LAEA (118°BT, 8°LU)"]
sea_p = sea.to_crs(CRS_TERPILIH)
konteks_p = konteks.to_crs(CRS_TERPILIH)
print(sea_p.crs.to_proj4())
```

</details>


```text
+proj=laea +lat_0=8 +lon_0=118 +x_0=0 +y_0=0 +datum=WGS84 +units=m +no_defs +type=crs
```


<a id="sel-28"></a>

## Sel 28 — markdown

Seluruh geometri Asia Tenggara kini sudah ditransformasikan ke CRS LAEA untuk digunakan pada tahap pemetaan berikutnya.


<a id="sel-29"></a>

## Sel 29 — markdown

## 8. Memilih Skema Klasifikasi Warna

Untuk mengelompokkan nilai populasi ke dalam kelas warna, kami membandingkan empat skema klasifikasi:

- **Equal Interval**: membagi rentang nilai dengan lebar kelas yang sama.
- **Quantiles**: membagi jumlah negara secara merata di tiap kelas.
- **Fisher–Jenks (Natural Breaks)**: mengelompokkan data dengan meminimalkan variasi internal kelas.
- **Manual (batas bulat, pola log)**: menggunakan batas 5, 20, 60, dan 150 juta (~3× lipat antar-kelas) menyesuaikan distribusi logaritmik dari Bagian 4.

Kualitas pengelompokan dievaluasi menggunakan **GADF (Goodness of Absolute Deviation Fit)**, di mana nilai yang makin mendekati 1 menandakan kelas yang makin homogen.


<a id="sel-30"></a>

## Sel 30 — code

<details>
<summary>Lihat kode</summary>

```python
y = sea["populasi_juta"].values
skema = {
    "Equal Interval": mc.EqualInterval(y, k=5),
    "Quantiles": mc.Quantiles(y, k=5),
    "Fisher-Jenks": mc.FisherJenks(y, k=5),
    "Manual (5/20/60/150 jt)": mc.UserDefined(y, bins=[5, 20, 60, 150, y.max()]),
}

baris = []
for nama, c in skema.items():
    baris.append({
        "skema": nama,
        "batas atas kelas (juta)": ", ".join(f"{b:.1f}" for b in c.bins),
        "jumlah negara per kelas": list(c.counts),
        "kelas kosong": int((c.counts == 0).sum()),
        "GADF": c.get_gadf(),
    })
display(pd.DataFrame(baris).set_index("skema"))

sea["kelas"] = skema["Manual (5/20/60/150 jt)"].yb
sea_p["kelas"] = sea["kelas"].values
display(sea.sort_values("populasi")[["negara", "populasi_juta", "kelas"]])
```

</details>


```text
                                  batas atas kelas (juta)  \
skema                                                       
Equal Interval           57.1, 113.7, 170.3, 226.9, 283.5   
Quantiles                   6.0, 17.6, 54.5, 101.0, 283.5   
Fisher-Jenks               17.6, 35.6, 71.7, 115.8, 283.5   
Manual (5/20/60/150 jt)     5.0, 20.0, 60.0, 150.0, 283.5   

                        jumlah negara per kelas  kelas kosong  GADF  
skema                                                                
Equal Interval                  [7, 2, 1, 0, 1]             1  0.78  
Quantiles                       [3, 2, 2, 2, 2]             0  0.61  
Fisher-Jenks                    [5, 1, 2, 2, 1]             0  0.91  
Manual (5/20/60/150 jt)         [2, 3, 2, 3, 1]             0  0.87
```


```text
         negara  populasi_juta  kelas
10       Brunei           0.46      0
1   Timor-Leste           1.40      0
3     Singapore           6.04      1
6          Laos           7.77      1
8      Cambodia          17.64      1
5      Malaysia          35.56      2
9       Myanmar          54.50      2
2      Thailand          71.67      3
0       Vietnam         100.99      3
4   Philippines         115.84      3
7     Indonesia         283.49      4
```


<a id="sel-31"></a>

## Sel 31 — markdown

Hasil perbandingan keempat skema:

- **Equal Interval** tidak efektif karena menyisakan **kelas kosong** dan menumpuk 7 negara pada kelas terbawah.
- **Quantiles** memang membagi rata (2–3 negara per kelas), tetapi menggabungkan Indonesia (283 juta) dan Filipina (116 juta) yang berselisih lebih dari 2,4 kali, sementara Singapura (6 juta) justru dipisahkan dari Laos (7,8 juta).
- **Fisher–Jenks** menghasilkan GADF tertinggi, namun menggabungkan Brunei (0,46 juta) dengan Kamboja (17,6 juta) yang berselisih 38 kali lipat, serta menghasilkan batas kelas tidak bulat.
- **Manual (5/20/60/150 juta)** menghasilkan pengelompokan yang lebih masuk akal sekaligus mudah dibaca pada legenda:
  - < 5 juta: Brunei, Timor-Leste
  - 5–20 juta: Singapura, Laos, Kamboja
  - 20–60 juta: Malaysia, Myanmar
  - 60–150 juta: Thailand, Vietnam, Filipina
  - > 150 juta: Indonesia

Dengan GADF yang tetap kompetitif, tanpa kelas kosong, dan batas angka yang bersih, kami memilih skema **manual berbasis log** untuk peta utama.


<a id="sel-32"></a>

## Sel 32 — markdown

## 9. Choropleth Utama: Populasi Asia Tenggara 2024 (Proyeksi LAEA)

Peta utama disusun dengan konfigurasi berikut:
- **Skema warna sekuensial** satu hue (`YlOrRd`, kuning ke merah tua) sesuai sifat data populasi yang searah dari rendah ke tinggi.
- **Konteks wilayah sekitar** menggunakan warna abu-abu muda agar tidak mengganggu fokus pada Asia Tenggara.
- **Inset perbesaran untuk Singapura dan Brunei** untuk mengatasi *area size variation* karena keduanya terlalu kecil pada skala kawasan.
- **Label nama negara dan angka populasi** agar nilai pastinya tetap terbaca langsung.


<a id="sel-33"></a>

## Sel 33 — code

<details>
<summary>Lihat kode</summary>

```python
WARNA = plt.get_cmap("YlOrRd")(np.linspace(0.15, 0.95, 5))
CMAP = ListedColormap(WARNA)
LABEL_KELAS = ["< 5 juta", "5 – 20 juta", "20 – 60 juta", "60 – 150 juta", "> 150 juta"]

POS_LABEL = {
    "Indonesia": (113.5, -1.5), "Philippines": (121.6, 16.8), "Vietnam": (105.6, 21.3),
    "Thailand": (101.0, 15.5), "Myanmar": (96.2, 21.5), "Malaysia": (102.2, 4.2),
    "Cambodia": (104.9, 12.7), "Laos": (102.6, 18.6), "Timor-Leste": (126.0, -10.4),
}
NAMA_ID = {"Philippines": "Filipina", "Cambodia": "Kamboja", "Singapore": "Singapura"}

def gambar_choropleth(ax, data, data_konteks, kolom_kelas, crs, label_fn, judul, posisi_label=POS_LABEL):
    data_konteks.plot(ax=ax, color="#ececec", edgecolor="white", linewidth=0.5)
    data.plot(ax=ax, color=[WARNA[k] for k in data[kolom_kelas]], edgecolor="#5a5a5a", linewidth=0.45)
    titik = gpd.GeoDataFrame(geometry=[Point(xy) for xy in posisi_label.values()],
                             crs="EPSG:4326").to_crs(crs)
    for (neg, _), pt in zip(posisi_label.items(), titik.geometry):
        baris = data[data["negara"] == neg].iloc[0]
        ax.text(pt.x, pt.y, label_fn(baris), ha="center", va="center", fontsize=8.5,
                color="#1a1a1a", fontweight="bold",
                path_effects=[pe.withStroke(linewidth=2.5, foreground="white")])
    x0, y0, x1, y1 = data.total_bounds
    pad = 0.05 * max(x1 - x0, y1 - y0)
    ax.set_xlim(x0 - pad, x1 + pad); ax.set_ylim(y0 - pad, y1 + pad)
    ax.set_xticks([]); ax.set_yticks([]); ax.set_xlabel(""); ax.set_ylabel("")
    ax.set_title(judul, fontsize=14, fontweight="bold", loc="left")

def tambah_inset(ax, data, data_konteks, nama, lon_lat_box, posisi_inset, label_fn, kolom_kelas="kelas"):
    lo0, la0, lo1, la1 = lon_lat_box
    kotak = gpd.GeoSeries([box(lo0, la0, lo1, la1)], crs="EPSG:4326").to_crs(data.crs)
    ins = ax.inset_axes(posisi_inset)
    data_konteks.plot(ax=ins, color="#ececec", edgecolor="white", linewidth=0.5)
    data.plot(ax=ins, color=[WARNA[k] for k in data[kolom_kelas]], edgecolor="#5a5a5a", linewidth=0.6)
    bx0, by0, bx1, by1 = kotak.total_bounds
    ins.set_xlim(bx0, bx1); ins.set_ylim(by0, by1)
    ins.set_xticks([]); ins.set_yticks([]); ins.set_xlabel(""); ins.set_ylabel("")
    for s in ins.spines.values():
        s.set_edgecolor("#333333"); s.set_linewidth(1)
    baris = data[data["negara"] == nama].iloc[0]
    ins.set_title(label_fn(baris).replace("\n", " · "), fontsize=8.5, pad=3)
    kotak.boundary.plot(ax=ax, color="#333333", linewidth=0.9)
    ax.indicate_inset([bx0, by0, bx1 - bx0, by1 - by0], ins, edgecolor="#333333", alpha=0.6)
    ax.set_xlabel(""); ax.set_ylabel("")

label_pop = lambda r: f"{NAMA_ID.get(r['negara'], r['negara'])}\n{r['populasi_juta']:.1f} jt"

fig, ax = plt.subplots(figsize=(13, 10))
gambar_choropleth(ax, sea_p, konteks_p, "kelas", CRS_TERPILIH, label_pop,
                  "Populasi Negara-Negara Asia Tenggara, 2024")
tambah_inset(ax, sea_p, konteks_p, "Singapore", (103.4, 1.05, 104.2, 1.6), [0.02, 0.02, 0.2, 0.2], label_pop)
tambah_inset(ax, sea_p, konteks_p, "Brunei", (113.9, 4.0, 115.5, 5.1), [0.74, 0.50, 0.2, 0.2], label_pop)

legenda = [mpatches.Patch(facecolor=WARNA[i], edgecolor="#5a5a5a", label=LABEL_KELAS[i]) for i in range(5)]
ax.legend(handles=legenda, title="Jumlah penduduk", loc="upper right", fontsize=10,
          title_fontsize=10.5, frameon=True)
ax.text(0.99, 0.005,
        "Proyeksi: Lambert Azimuthal Equal-Area (pusat 118°BT, 8°LU)\n"
        "Data: World Bank SP.POP.TOTL 2024 · Batas negara: Natural Earth 1:50m",
        transform=ax.transAxes, ha="right", va="bottom", fontsize=8, color="#555555")
plt.tight_layout()
plt.savefig("choropleth_populasi_asean_laea.png", dpi=200, bbox_inches="tight")
plt.show()
```

</details>


![Output sel 33](assets/sel-33-output-1.png)


<a id="sel-34"></a>

## Sel 34 — markdown

Dari peta choropleth utama terlihat beberapa pola utama:

1. **Indonesia** menjadi satu-satunya negara pada kelas tertinggi (> 150 juta). Dominasi warna merah tua di bagian selatan mencerminkan fakta bahwa Indonesia menyumbang ~41% penduduk Asia Tenggara, dan proyeksi LAEA memastikan proporsi luasnya tidak dilebih-lebihkan.
2. **Filipina, Vietnam, dan Thailand** menempati kelas kedua (60–150 juta), dengan Filipina dan Vietnam berada di sisi timur kawasan.
3. **Myanmar** berada di kelas menengah (20–60 juta) bersama Malaysia. Meski luas wilayahnya lebih besar daripada Thailand, jumlah penduduknya lebih sedikit.
4. **Laos dan Kamboja** (5–20 juta) memiliki populasi relatif kecil dibandingkan negara tetangganya di daratan Indocina.
5. **Singapura dan Brunei** tetap dapat terbaca jelas berkat kotak inset: Singapura berada di kelas 5–20 juta, sedangkan Brunei di kelas < 5 juta.

Karena choropleth jumlah total secara alami membuat negara berluas besar tampak lebih dominan, kami juga membuat peta **kepadatan penduduk** pada bagian berikutnya sebagai pembanding.


<a id="sel-35"></a>

## Sel 35 — markdown

## 10. Peta Pembanding: Kepadatan Penduduk (jiwa/km²)

Sebagai pelengkap peta populasi total, kami memetakan **kepadatan penduduk** (data yang sudah dinormalisasi terhadap luas daratan) menggunakan proyeksi LAEA dan gaya visual yang sama, dengan batas kelas bulat 50, 100, 200, dan 500 jiwa/km².


<a id="sel-36"></a>

## Sel 36 — code

<details>
<summary>Lihat kode</summary>

```python
kd = mc.UserDefined(sea["kepadatan"].values, bins=[50, 100, 200, 500, sea["kepadatan"].max()])
sea_p["kelas_kd"] = kd.yb
LABEL_KD = ["< 50", "50 – 100", "100 – 200", "200 – 500", "> 500"]
display(sea.assign(kelas_kd=kd.yb).sort_values("kepadatan", ascending=False)
        [["negara", "kepadatan", "kelas_kd", "populasi_juta"]])

label_kd = lambda r: f"{NAMA_ID.get(r['negara'], r['negara'])}\n{r['kepadatan']:,.0f}/km²"

fig, ax = plt.subplots(figsize=(13, 10))
gambar_choropleth(ax, sea_p, konteks_p, "kelas_kd", CRS_TERPILIH, label_kd,
                  "Kepadatan Penduduk Asia Tenggara, 2024")
tambah_inset(ax, sea_p, konteks_p, "Singapore", (103.4, 1.05, 104.2, 1.6), [0.02, 0.02, 0.2, 0.2], label_kd, "kelas_kd")
tambah_inset(ax, sea_p, konteks_p, "Brunei", (113.9, 4.0, 115.5, 5.1), [0.74, 0.50, 0.2, 0.2], label_kd, "kelas_kd")
legenda = [mpatches.Patch(facecolor=WARNA[i], edgecolor="#5a5a5a", label=LABEL_KD[i]) for i in range(5)]
ax.legend(handles=legenda, title="Jiwa per km²", loc="upper right", fontsize=10, title_fontsize=10.5)
ax.text(0.99, 0.005, "Proyeksi: Lambert Azimuthal Equal-Area (pusat 118°BT, 8°LU)\n"
        "Data: World Bank SP.POP.TOTL & AG.LND.TOTL.K2 2024",
        transform=ax.transAxes, ha="right", va="bottom", fontsize=8, color="#555555")
plt.tight_layout()
plt.savefig("choropleth_kepadatan_asean_laea.png", dpi=200, bbox_inches="tight")
plt.show()
```

</details>


```text
         negara  kepadatan  kelas_kd  populasi_juta
3     Singapore   8,407.88         4           6.04
4   Philippines     388.52         3         115.84
0       Vietnam     322.20         3         100.99
7     Indonesia     150.99         2         283.49
2      Thailand     140.28         2          71.67
5      Malaysia     108.23         2          35.56
8      Cambodia      99.93         1          17.64
1   Timor-Leste      94.19         1           1.40
10       Brunei      87.80         1           0.46
9       Myanmar      83.50         1          54.50
6          Laos      33.66         0           7.77
```


![Output sel 36](assets/sel-36-output-2.png)


<a id="sel-37"></a>

## Sel 37 — markdown

Peta kepadatan memperlihatkan pola yang jauh berbeda dibandingkan peta jumlah penduduk total:

- **Singapura** menempati kelas tertinggi dengan ~8.400 jiwa/km² (lebih dari 20 kali kepadatan Filipina), padahal pada peta populasi total berada di kelas kedua.
- **Filipina (~389/km²) dan Vietnam (~322/km²)** menjadi negara besar paling padat, keduanya lebih padat daripada **Indonesia (~151/km²)** meski total penduduk Indonesia jauh lebih tinggi.
- **Indonesia** turun ke kelas menengah karena penduduknya tersebar di wilayah kepulauan yang sangat luas (meski kepadatan nasional ini menutupi ketimpangan internal antara Pulau Jawa dan wilayah lainnya).
- **Laos (~34/km²)** paling jarang penduduknya, diikuti Myanmar dan Brunei.

Perbedaan kedua peta ini menunjukkan bahwa variabel yang dipilih harus disesuaikan dengan pertanyaan utamanya: peta populasi total untuk melihat besaran jumlah penduduk tiap negara, sedangkan peta kepadatan untuk melihat tekanan penduduk terhadap luas lahan.


<a id="sel-38"></a>

## Sel 38 — markdown

## 11. Dampak Proyeksi yang Salah: Web Mercator vs LAEA

Untuk menguji secara langsung efek pemilihan proyeksi terhadap tampilan choropleth, kami menghitung **porsi luas di peta ("tinta") untuk tiap kelas warna** pada Web Mercator dan LAEA, lalu membandingkannya dengan porsi luas geodesik sebenarnya.


<a id="sel-39"></a>

## Sel 39 — code

<details>
<summary>Lihat kode</summary>

```python
crs_merc = PROYEKSI["Web Mercator"]
sea_m = sea.to_crs(crs_merc)
sea_m["kelas"] = sea["kelas"].values

def porsi_per_kelas(luas):
    s = pd.Series(luas.values, index=sea["kelas"].values).groupby(level=0).sum()
    return s / s.sum() * 100

banding = pd.DataFrame({
    "luas sebenarnya (%)": porsi_per_kelas(sea["luas_geodesik_km2"]),
    "di LAEA (%)": porsi_per_kelas(sea_p.area),
    "di Web Mercator (%)": porsi_per_kelas(sea_m.area),
})
banding.index = [LABEL_KELAS[i] for i in banding.index]
banding["bias Mercator (poin %)"] = banding["di Web Mercator (%)"] - banding["luas sebenarnya (%)"]
display(banding.round(2))

fig, axes = plt.subplots(1, 2, figsize=(15, 6.5))
for ax, (data, kon, crs, judul) in zip(axes, [
        (sea_m, konteks.to_crs(crs_merc), crs_merc, "Web Mercator (kurang tepat)"),
        (sea_p, konteks_p, CRS_TERPILIH, "LAEA (terpilih)")]):
    gambar_choropleth(ax, data, kon, "kelas", crs, label_pop, judul)
legenda = [mpatches.Patch(facecolor=WARNA[i], edgecolor="#5a5a5a", label=LABEL_KELAS[i]) for i in range(5)]
axes[1].legend(handles=legenda, title="Jumlah penduduk", loc="upper right", fontsize=8.5)
plt.tight_layout()
plt.show()
```

</details>


```text
               luas sebenarnya (%)  di LAEA (%)  di Web Mercator (%)  \
< 5 juta                      0.47         0.47                 0.45   
5 – 20 juta                   9.28         9.28                 9.57   
20 – 60 juta                 22.37        22.37                23.48   
60 – 150 juta                25.63        25.63                26.17   
> 150 juta                   42.25        42.25                40.34   

               bias Mercator (poin %)  
< 5 juta                        -0.01  
5 – 20 juta                      0.29  
20 – 60 juta                     1.10  
60 – 150 juta                    0.54  
> 150 juta                      -1.91
```


![Output sel 39](assets/sel-39-output-2.png)


<a id="sel-40"></a>

## Sel 40 — markdown

Dari tabel dan perbandingan dua panel di atas:

- Pada **LAEA**, porsi luas tiap kelas warna di peta **identik** dengan porsi luas sebenarnya.
- Pada **Web Mercator**, kelas **> 150 juta (Indonesia)** justru berkurang porsi luasnya, sementara kelas di daratan utara seperti **20–60 juta (Myanmar)** dan **5–20 juta (Laos, Kamboja)** mendapat tambahan porsi. Penyebabnya adalah posisi Indonesia di sekitar ekuator (faktor pembesaran ~1), sedangkan negara Indocina berada di 10–28°LU (faktor pembesaran 1,03–1,28).
- Meski selisih persentasenya tampak hanya beberapa poin persen, **biasnya bersifat sistematis**: Web Mercator konsisten membesarkan negara di lintang utara dan mengecilkan negara di khatulistiwa. Secara visual pada panel Web Mercator, Myanmar dan Laos juga terlihat lebih tinggi dan besar dibandingkan pada panel LAEA.


<a id="sel-41"></a>

## Sel 41 — markdown

## 12. Kesimpulan

**1. Proyeksi Terpilih:**
Proyeksi yang paling sesuai untuk choropleth populasi Asia Tenggara adalah **Lambert Azimuthal Equal-Area (LAEA)** yang berpusat di 118°BT, 8°LU. Proyeksi ini menjaga kesetaraan luas (error luas 0% untuk seluruh negara) sekaligus memiliki distorsi bentuk terkecil di antara kandidat equal-area (maksimum ~3,5°). Albers Equal-Area (paralel standar −4° dan 22°) dapat menjadi alternatif dengan performa yang hampir setara.

**2. Evaluasi Tiga Pertimbangan Utama:**
- **Latitude range:** Asia Tenggara membentang ~11°LS hingga 28,5°LU dan melintasi khatulistiwa. Meskipun rentang lintangnya relatif rendah, Web Mercator tetap membesarkan luas hingga **+28%** di utara Myanmar dibanding ~1% di ekuator sehingga menimbulkan bias utara–selatan yang tidak seragam.
- **Area size variation:** Luas Indonesia sekitar 3.900 kali Singapura. Proyeksi equal-area memastikan perbandingan luas tetap proporsional, sementara keterbacaan negara kecil diatasi dengan menambahkan **inset** untuk Singapura dan Brunei.
- **Tujuan visualisasi:** Karena choropleth membandingkan nilai melalui warna pada luas wilayah, proporsi luas di peta harus sesuai dengan kenyataan sehingga dibutuhkan proyeksi equal-area, bukan conformal.

**3. Temuan Data Populasi 2024:**
- Total penduduk Asia Tenggara sekitar ~695 juta jiwa dengan ~41% berada di Indonesia.
- Distribusinya sangat miring (rasio maks/min ~613×), sehingga klasifikasi **manual berbasis log dengan batas bulat** (5/20/60/150 juta) lebih informatif dibandingkan *equal interval*.
- Peta kepadatan memberikan sudut pandang berbeda: Singapura, Filipina, dan Vietnam paling padat, sedangkan Indonesia berada di kelas menengah. Menyajikan peta populasi total dan kepadatan secara berdampingan membantu menghindari kesalahpahaman antara "banyak penduduk" dan "padat penduduk".

**4. Keterbatasan:**
Batas negara skala 1:50 juta menyederhanakan garis pantai (terutama Singapura dan pulau-pulau kecil), dan agregasi tingkat nasional belum menggambarkan variasi kepadatan di dalam masing-masing negara.

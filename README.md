# Choropleth Populasi Asia Tenggara

Visualisasi populasi dan kepadatan penduduk 11 negara Asia Tenggara menggunakan data tahun 2024, disertai perbandingan proyeksi peta dan klasifikasi warna.

## Review tanpa menjalankan Python

- **[Baca hasil lengkap per sel](docs/HASIL_PER_SEL.md)** — narasi, tabel output, enam grafik, dan kode yang bisa dibuka/tutup.
- **[Buka notebook asli](Choropleth_Populasi_Asia_Tenggara.ipynb)** — sumber analisis lengkap.
- Untuk versi PDF, buka notebook di Jupyter, ekspor ke HTML, lalu gunakan **Print → Save as PDF** di browser. PDF belum disertakan dalam repo.

> Dokumentasi ini merangkum output yang sudah tersimpan dalam notebook, bukan hasil eksekusi ulang. Nomor sel di bawah mengikuti urutan seluruh sel, termasuk Markdown. Sumber eksternal dan angka data belum diaudit ulang secara independen.

## Hasil utama

### Populasi total

![Choropleth populasi Asia Tenggara 2024](choropleth_populasi_asean_laea.png)

Indonesia berada pada kelas populasi tertinggi (>150 juta). Filipina, Vietnam, dan Thailand berada pada kelas 60–150 juta. Inset membantu pembacaan Singapura dan Brunei.

### Kepadatan penduduk

![Choropleth kepadatan Asia Tenggara 2024](choropleth_kepadatan_asean_laea.png)

Singapura memiliki kepadatan tertinggi dalam data notebook, sekitar 8.408 jiwa/km², disusul Filipina dan Vietnam. Indonesia memiliki populasi total terbesar, tetapi bukan kepadatan tertinggi.

## Ringkasan output dan lokasi sel

| Tahap | Sel | Hasil tersimpan |
|---|---|---|
| Pemuatan batas negara | 6 | 11 negara; CRS EPSG:4326 |
| Penggabungan populasi dan luas daratan | 9 | Tidak ada populasi yang gagal cocok |
| Statistik populasi | 12 | Total 695,35 juta; Indonesia 40,77%; tiga terbesar 71,95% |
| Karakteristik geografis | 15 | Sekitar 10,9°LS–28,5°LU dan 92,2°BT–141,0°BT |
| Perbandingan visual proyeksi | 18 | Plate Carrée, Web Mercator, LAEA, Albers |
| Distorsi luas dan bentuk | 21 | Error luas Myanmar pada Web Mercator +16,11%; LAEA dan Albers mendekati nol pada presisi tampilan |
| Tissot indicatrix | 24 | Perbandingan lingkaran geodesik pada Web Mercator dan LAEA |
| Klasifikasi warna | 30 | Manual GADF 0,87; Fisher–Jenks 0,91; Equal Interval memiliki satu kelas kosong |
| Peta populasi | 33 | LAEA; lima kelas; inset Singapura dan Brunei |
| Peta kepadatan | 36 | Singapura 8.407,88; Filipina 388,52; Vietnam 322,20 jiwa/km² |
| Bias proporsi area warna | 39 | Porsi area kelas Indonesia: LAEA 42,25%; Web Mercator 40,34% |

## Mengapa LAEA?

Notebook memilih **Lambert Azimuthal Equal-Area**, berpusat di **118°BT, 8°LU**:

```text
+proj=laea +lat_0=8 +lon_0=118 +datum=WGS84 +units=m
```

Proyeksi equal-area menjaga perbandingan luas. Pada evaluasi yang tersimpan, LAEA memiliki distorsi sudut rata-rata lebih rendah daripada konfigurasi Albers yang diuji. Ini adalah pilihan untuk tujuan dan kandidat dalam studi ini, bukan klaim bahwa LAEA selalu terbaik untuk semua peta.

Kelas populasi menggunakan batas manual **5, 20, 60, dan 150 juta**. Pilihan ini mengutamakan legenda yang mudah dibaca dan tidak memiliki kelas kosong; **bukan** metode dengan GADF tertinggi.

## Checklist untuk teman yang review

- [ ] Apakah sumber/tahun populasi dan luas daratan dapat ditelusuri?
- [ ] Apakah alasan memilih proyeksi sudah menjawab rentang lintang, variasi luas, dan tujuan visualisasi?
- [ ] Apakah legenda, label, dan inset mudah dibaca?
- [ ] Apakah perbedaan populasi total dan kepadatan dijelaskan dengan benar?
- [ ] Apakah pemilihan batas kelas manual dapat dipertanggungjawabkan?
- [ ] Apakah kesimpulan didukung tabel dan grafik pada sel terkait?

**Catatan metodologis yang perlu diperiksa:** pada sel 21, perhitungan faktor Tissot untuk label Web Mercator mengganti `EPSG:3857` dengan `+proj=merc +datum=WGS84` (Mercator elipsoidal). Karena keduanya tidak identik, faktor Tissot tersebut perlu ditinjau sebelum dianggap evaluasi persis EPSG:3857. Tabel luas poligon pada sel yang sama menggunakan CRS asli dari daftar proyeksi. Dokumentasi ini tidak mengubah kode atau hasil penelitian.

Sampaikan masukan melalui **Issues** di repo atau kirim catatan dengan format: **nomor sel → masalah/pertanyaan → usulan perbaikan**. Jangan sertakan informasi pribadi dalam Issue publik.

## Data dan keterbatasan

- Batas negara: [Natural Earth, Admin 0 skala 1:50 juta](https://www.naturalearthdata.com/downloads/50m-cultural-vectors/50m-admin-0-countries/), tersedia pada `data/ne_50m_admin_0_countries.geojson`.
- Populasi: notebook menyebut [World Bank SP.POP.TOTL](https://data.worldbank.org/indicator/SP.POP.TOTL), tahun 2024.
- Luas daratan: notebook menyebut [World Bank AG.LND.TOTL.K2](https://data.worldbank.org/indicator/AG.LND.TOTL.K2). Angka populasi dan luas ditulis langsung dalam kode; notebook tidak menyimpan proses pengunduhan atau tanggal akses.
- Luas geodesik dari poligon dan luas daratan untuk kepadatan adalah dua ukuran berbeda. Penyederhanaan batas terutama memengaruhi negara kecil.
- Cakupan mengikuti subregion geografis Asia Tenggara, termasuk Timor-Leste; bukan penetapan keanggotaan organisasi ASEAN pada tanggal tertentu.
- Warna populasi total tidak sama dengan persebaran penduduk di dalam negara. Agregasi nasional menyembunyikan variasi internal.
- Dependensi belum dipin versinya; eksekusi ulang penuh pada lingkungan baru belum diverifikasi dalam pembaruan dokumentasi ini.

## Menjalankan sendiri

Dari folder repo:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Buka `Choropleth_Populasi_Asia_Tenggara.ipynb` dan jalankan sel berurutan. Environment virtual tidak disertakan.

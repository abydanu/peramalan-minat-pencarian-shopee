# Peramalan Indeks Minat Pencarian Shopee di Indonesia (Google Trends)

Analisis deret waktu dan peramalan indeks minat pencarian kata kunci **Shopee** di Indonesia menggunakan **ARIMA, SARIMA, dan Holt-Winters**, dengan **Naive** dan **Seasonal Naive** sebagai pembanding. Repositori ini adalah lampiran kode dan data untuk artikel Project UAS *Probabilitas dan Statistika* (Analisis Statistik Terapan Bidang Informatika), Fakultas Teknik, Universitas Negeri Surabaya.

> **Judul artikel:** Peramalan Indeks Minat Pencarian Shopee di Indonesia Menggunakan ARIMA, SARIMA, dan Holt-Winters pada Data Google Trends Mingguan

## Ringkasan

| | |
|---|---|
| **Data** | Indeks pencarian mingguan Google Trends, kata kunci "Shopee", wilayah Indonesia, semua kategori |
| **Periode** | 26 Desember 2021 sampai 28 Desember 2025 |
| **Observasi** | 210 titik waktu mingguan, tanpa nilai hilang dan tanpa celah |
| **Pembagian data** | 168 minggu latih (80%) dan 42 minggu uji (20%), berurutan tanpa pengacakan |
| **Model** | ARIMA, SARIMA (m = 52), Holt-Winters (tren teredam, musiman aditif), Naive, Seasonal Naive |
| **Metrik** | MAE, RMSE, MAPE |
| **Taraf signifikansi** | α = 0,05 |

## Hasil Utama

Evaluasi pada 42 minggu data uji (diurutkan menurut RMSE):

| Model | MAE | RMSE | MAPE (%) |
|---|---:|---:|---:|
| Seasonal Naive | 3,310 | 5,143 | 6,265 |
| **SARIMA(1,1,2)(0,1,1)[52]** | 3,674 | 5,833 | 7,075 |
| ARIMA(1,1,2) | 5,293 | 6,054 | 9,963 |
| Naive | 6,976 | 7,642 | 13,075 |
| Holt-Winters (teredam, aditif) | 7,082 | 8,605 | 13,303 |

Temuan penting:

- Deret **tidak stasioner** (ADF pada data awal: p = 0,400) dan memiliki **tren menurun** yang dominan (kekuatan tren 0,801; kekuatan musiman 0,318). Rata-rata indeks tahunan turun dari 81,6 (2022) menjadi 56,2 (2025).
- Di antara model statistik, **SARIMA(1,1,2)(0,1,1)[52]** paling akurat. Residualnya tidak berautokorelasi (Ljung-Box lag 10: p = 0,822; lag 20: p = 0,829), tetapi tidak berdistribusi normal (Shapiro-Wilk p < 0,001).
- **Seasonal Naive sedikit lebih akurat** daripada SARIMA, sehingga keunggulan model yang lebih kompleks belum terbukti pada data ini. Hanya satu pembagian latih-uji yang dievaluasi, jadi selisih keduanya tidak disimpulkan signifikan.
- Semua model cenderung meramalkan **terlalu tinggi** selama tren penurunan berlangsung.

## Struktur Repositori

```
.
├── README.md
├── dataset
│   └── shopee_trends_mingguan.csv  
├── figs                            
│   ├── g1_alur.png
│   ├── g2_data.png
│   ├── g3_stl.png
│   ├── g4_acf.png
│   ├── g5_forecast.png
│   └── g6_resid.png
├── notebooks
│   └── analisis_shopee_trends.ipynb
└── requirements.txt
```

## Dataset

- **Sumber:** [Google Trends](https://trends.google.com/trends/explore?date=2022-01-01%202025-12-31&geo=ID&q=Shopee,Tokopedia,belanja%20online), diunduh pada **[tanggal unduh]**.
- **Berkas:** `shopee_trends_mingguan.csv` berisi dua kolom: `tanggal` (hari Minggu awal pekan) dan `shopee` (indeks 0 sampai 100).
- **Catatan penting:**
  - Nilai adalah **indeks relatif** (proporsi pencarian terhadap total pencarian pada wilayah dan periode yang sama, diskalakan 0 sampai 100), **bukan jumlah pencarian absolut** (Google, n.d.).
  - Data Google Trends berasal dari **sampel** pencarian, sehingga angka bisa sedikit berbeda jika diunduh pada waktu lain. Berkas CSV di repositori ini adalah data yang dipakai pada artikel.
  - Unduhan asli memuat dua kata kunci lain (Tokopedia dan "belanja online"). Hanya kolom Shopee yang dianalisis dan disertakan di sini.

## Cara Menjalankan

Disarankan Python 3.13 (versi yang dipakai pada penelitian ini).

```bash
# 1. Clone repositori
git clone https://github.com/abydanu/peramalan-minat-pencarian-shopee
cd peramalan-minat-pencarian-shopee

# 2. buat lingkungan virtual
python -m venv .venv
source .venv/bin/activate

# 3. Pasang dependensi
pip install -r requirements.txt
```

Pilih **Run All**. *Random seed* ditetapkan 42. Pemilihan model SARIMA memakai estimasi numerik sehingga proses berjalan beberapa menit.

## Alur Analisis

1. Pemeriksaan data (jumlah titik, nilai hilang, tanggal ganda, keseragaman interval) dan statistik deskriptif per tahun.
2. Dekomposisi STL (periode 52 minggu).
3. Uji stasioneritas ADF dan KPSS, serta ACF dan PACF.
4. Pembagian data latih dan uji (168/42).
5. Pemilihan orde pada data latih: ARIMA(p,1,q) dengan p, q = 0 sampai 3 menurut AIC; lima kandidat SARIMA dengan D = 1; Holt-Winters.
6. Peramalan 42 minggu dari akhir data latih tanpa menaksir ulang, lalu evaluasi dengan MAE, RMSE, dan MAPE, termasuk uji kepekaan.
7. Diagnostik residual (Ljung-Box, Shapiro-Wilk, ACF residual, plot Q-Q).

## Keterbatasan

- Indeks Google Trends bersifat relatif dan bersumber dari sampel; kesalahan pengukuran pada data Google Trends pernah dilaporkan (Liu, 2024). Hasil menggambarkan **minat pencarian**, bukan penjualan atau jumlah pengguna Shopee.
- Hanya sekitar empat siklus tahunan, sehingga estimasi komponen musiman kurang stabil.
- Hanya satu pembagian latih-uji; validasi *rolling-origin* belum dilakukan.
- Pengaruh hari raya dan peristiwa lain tidak dimodelkan.

## Referensi Utama

- Google. (n.d.). *FAQ about Google Trends data*. Google Trends Help. https://support.google.com/trends/answer/4365533
- Hyndman, R. J., & Athanasopoulos, G. (2021). *Forecasting: Principles and practice* (3rd ed.). OTexts. https://OTexts.com/fpp3/
- Liu, K. (2024). The measurement errors of Google Trends data. *Discover Data, 2*, Article 7. https://doi.org/10.1007/s44248-024-00013-3
- Seabold, S., & Perktold, J. (2010). Statsmodels: Econometric and statistical modeling with Python. In *Proceedings of the 9th Python in Science Conference* (pp. 92–96).

Daftar pustaka lengkap ada pada artikel.

## Tim Penulis

| Nama | NIM | Peran |
|---|---|---|
| Aby Danu Prasetyo | 26051214043 | Pemrograman dan analisis data: kode Python, pemodelan, evaluasi, dan diagnostik |
| Mohamad Najwan Zaki | 26051214120 | Pencarian dan pengumpulan data; penyempurnaan naskah akhir (.docx) |

**Mata kuliah:** Probabilitas dan Statistika, Analisis Statistik Terapan Bidang Informatika

**Dosen pengampu:** Dr. Wiyli Yustanti, S.Si, M.Kom

**Institusi:** S1 Sistem Informasi, Fakultas Teknik, Universitas Negeri Surabaya

## Lisensi

Kode dirilis di bawah [MIT License](LICENSE). Data berasal dari Google Trends dan mengikuti ketentuan layanan Google.
# Latihan Transformasi Data Event Budaya

## Identitas
- Nama: Putu Agus Arta Wiguna
- NIM: 2501010062
- Mata Kuliah: Akuisisi dan Manajemen Data

## Dataset
Dataset yang digunakan adalah event_budaya_bersih.csv
dengan jumlah awal 150 baris dan 10 kolom.

## Transformasi yang Dilakukan
1. Pemeriksaan kualitas data
2. Standardisasi kategori
3. Transformasi tanggal
4. Pembuatan fitur waktu
5. Pembersihan data teks
6. Perhitungan jumlah kata
7. Feature engineering pendapatan
8. Kategorisasi jumlah tiket
9. Transformasi Wide ke Long
10. Transformasi Long ke Wide
11. Min-Max Scaling
12. Standard Scaling
13. Visualisasi tren pendapatan dengan MA7
14. Visualisasi perbandingan scaling

## Struktur Project

Latihan_Transformasi_Data/
├── data/
│   ├── interim/
│   │   └── event_budaya_bersih.csv
│   └── processed/
│       ├── event_transformed.csv
│       ├── event_long.csv
│       └── event_wide.csv
├── docs/
│   ├── mapping_kategori.json
│   ├── scaler_params.json
│   └── catatan_transformasi.json
├── notebooks/
│   └── Pertemuan_9_Transformasi_Data_Event_Budaya.ipynb
├── reports/
│   └── figures/
│       ├── tren_pendapatan_ma7.png
│       └── perbandingan_scaling.png
└── README.md

## Output
- event_transformed.csv merupakan data utama hasil transformasi.
- event_long.csv merupakan hasil transformasi Wide ke Long.
- event_wide.csv merupakan hasil transformasi Long ke Wide.
- mapping_kategori.json berisi dokumentasi standardisasi kategori.
- scaler_params.json berisi parameter scaling.
- catatan_transformasi.json berisi dokumentasi proses transformasi.
- Folder reports/figures berisi visualisasi hasil transformasi.

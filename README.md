# Pertemuan 9 — Transformasi Data Event Budaya

Project ini merupakan implementasi praktikum **Pertemuan 9 — Transformasi Data**
pada mata kuliah **Akuisisi dan Manajemen Data**.

Project menggunakan dataset event budaya untuk melakukan proses transformasi,
pembersihan, feature engineering, reshape data, scaling, dan visualisasi.

---

## 👤 Identitas

| Informasi | Keterangan |
|---|---|
| Nama | Putu Agus Arta Wiguna |
| NIM | 2501010062 |
| Mata Kuliah | Akuisisi dan Manajemen Data |
| Program Studi | Informatika |
| Institusi | Institut Bisnis dan Teknologi Indonesia (INSTIKI) |

---

## Struktur Folder

Latihan_Transformasi_Data/
│
├── data/
│   ├── interim/
│   │   └── event_budaya_bersih.csv
│   │
│   └── processed/
│       ├── event_transformed.csv
│       ├── event_long.csv
│       └── event_wide.csv
│
├── docs/
│   ├── mapping_kategori.json
│   ├── scaler_params.json
│   └── catatan_transformasi.json
│
├── notebooks/
│   └── Pertemuan_9_Transformasi_Data_Event_Budaya.ipynb
│
├── reports/
│   └── figures/
│       ├── tren_pendapatan_ma7.png
│       └── perbandingan_scaling.png
│
└── README.md

---

## 📊 Dataset

Dataset yang digunakan adalah:

`event_budaya_bersih.csv`

Dataset awal memiliki:

- **150 baris**
- **10 kolom**
- **0 missing value**
- **0 data duplikat**

### Kolom Dataset

| Kolom | Keterangan |
|---|---|
| `id_tiket` | ID tiket |
| `tanggal_event` | Tanggal pelaksanaan event |
| `nama_event` | Nama event budaya |
| `kabupaten` | Kabupaten/kota lokasi event |
| `jenis_tiket` | Jenis tiket pengunjung |
| `asal_pengunjung` | Asal pengunjung |
| `jumlah_tiket` | Jumlah tiket yang dibeli |
| `harga_satuan` | Harga satuan tiket |
| `durasi_menit` | Durasi event dalam menit |
| `komentar` | Komentar pengunjung |

---

## 🔄 Alur Transformasi Data

Proses transformasi yang dilakukan dalam project ini adalah:

1. Pemeriksaan kualitas data
2. Standardisasi data kategori
3. Transformasi data tanggal
4. Pembuatan fitur waktu
5. Pembersihan data teks
6. Perhitungan jumlah kata
7. Feature engineering pendapatan
8. Kategorisasi jumlah tiket
9. Transformasi Wide ke Long
10. Transformasi Long ke Wide
11. Min-Max Scaling
12. Standard Scaling
13. Moving Average 7 Hari
14. Visualisasi hasil transformasi
15. Penyimpanan hasil dan dokumentasi

---

## 1. Pemeriksaan Kualitas Data

Sebelum melakukan transformasi, dataset diperiksa untuk mengetahui kondisi
awal data.

Hasil pemeriksaan:

- Jumlah baris: **150**
- Jumlah kolom: **10**
- Missing value: **0**
- Data duplikat: **0**

Dengan demikian, dataset dapat dilanjutkan ke tahap transformasi.

---

## 2. Standardisasi Data Kategori

Standardisasi dilakukan pada kolom:

- `jenis_tiket`
- `asal_pengunjung`

Tujuannya adalah menyamakan penulisan kategori yang memiliki makna sama.

### Jenis Tiket

| Nilai Awal | Nilai Hasil |
|---|---|
| `VIP`, `vip` | `VIP` |
| `Reguler`, `REGULER`, `reguler` | `REGULER` |
| `Student`, `Pelajar`, `pelajar` | `PELAJAR` |

Hasil akhir:

- `VIP`: 40 data
- `REGULER`: 60 data
- `PELAJAR`: 50 data

### Asal Pengunjung

| Nilai Awal | Nilai Hasil |
|---|---|
| `WNA`, `Turis Asing`, `Mancanegara` | `Mancanegara` |
| `domestik`, `Domestik`, `lokal` | `Domestik` |

Hasil akhir:

- `Mancanegara`: 83 data
- `Domestik`: 67 data

Mapping transformasi disimpan pada:

`docs/mapping_kategori.json`

---

## 3. Transformasi Data Tanggal

Kolom `tanggal_event` memiliki format tanggal yang perlu diseragamkan.

Data dikonversi menjadi tipe:

`datetime64[ns]`

Hasil pemeriksaan:

- Tanggal berhasil dikonversi: seluruh data
- Tanggal gagal dikonversi: **0**

---

## 4. Pembuatan Fitur Waktu

Berdasarkan kolom `tanggal_event`, dibuat beberapa fitur baru:

| Fitur | Keterangan |
|---|---|
| `tahun` | Tahun event |
| `bulan` | Nomor bulan |
| `nama_bulan` | Nama bulan |
| `hari` | Tanggal dalam bulan |
| `nama_hari` | Nama hari |
| `kuartal` | Kuartal event |
| `akhir_pekan` | Penanda event pada akhir pekan |

Fitur tersebut digunakan untuk memberikan informasi waktu yang lebih
mudah dianalisis.

---

## 5. Transformasi Data Teks

Kolom `komentar` dibersihkan menjadi kolom baru:

`komentar_bersih`

Proses yang dilakukan:

- Mengubah huruf menjadi lowercase
- Menghapus tanda baca
- Menghapus karakter khusus
- Menghilangkan spasi berlebih


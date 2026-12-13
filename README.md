# Database Analytics Dashboard (Chinook + Classicmodels)

Aplikasi dashboard analitik interaktif berbasis **Python + Streamlit** yang menganalisis dua database relasional:
**Chinook** (toko musik digital) dan **Classicmodels** (penjualan model kendaraan koleksi).
Data diambil dengan query **SQL** (JOIN, agregasi, GROUP BY, HAVING, CTE, window function), lalu ditampilkan
sebagai KPI, grafik interaktif, tabel, dan insight otomatis.

Dikembangkan di Universitas Negeri Yogyakarta. Identitas pengembang tampil di halaman Overview.

## Fitur

- Halaman **Overview**: identitas pengembang, ringkasan kedua database, dan tujuan proyek.
- Dua dashboard (**Chinook** dan **Classicmodels**), masing-masing berisi:
  - 3 kartu KPI dan grafik pendukung;
  - filter interaktif (tahun, negara, serta filter tambahan) dengan tombol reset;
  - tabel hasil analisis yang bisa dipilih dan diunduh sebagai CSV;
  - insight utama yang dihitung otomatis dan berubah mengikuti filter.
- Halaman **Tentang**: teknologi, versi database, dan definisi KPI.

## KPI

| Database | KPI |
|---|---|
| Chinook | Genre terlaris · Total pendapatan seluruh transaksi · Artis dengan album terbanyak · *(cadangan)* genre dengan track terbanyak |
| Classicmodels | Produk terlaris · Produk dengan keuntungan tertinggi · Karyawan dengan penjualan terbanyak |

## Prasyarat

- Python 3.10+
- MySQL 8 / MariaDB 10.4+ yang sedang berjalan (misalnya lewat XAMPP)
- Database sudah diimpor (lihat langkah 1)

## Instalasi dan menjalankan

### 1. Impor database

Buat dua database kosong bernama `chinook` dan `classicmodels`, lalu impor `chinook.sql` dan
`classicmodels.sql` ke masing-masing database (lewat tab **Import** di phpMyAdmin atau lewat terminal).
Langkah lengkapnya ada di `../database/petunjuk_import_database.md`.

### 2. Pasang dependensi

```bash
cd source_code
python -m venv .venv
# Windows: .venv\Scripts\activate      Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

### 3. Atur koneksi database

```bash
cp .env.example .env        # Windows: copy .env.example .env
```

Buka `.env`, lalu isi `DB_USER` dan `DB_PASSWORD` sesuai MySQL/MariaDB Anda
(pada XAMPP bawaan: user `root`, password kosong).

### 4. Jalankan aplikasi

```bash
streamlit run app.py
```

Buka <http://localhost:8501>. Halaman Overview menampilkan status koneksi kedua database
(🟢 Terhubung). Jika merah, lihat bagian Pemecahan masalah.

## Menyesuaikan identitas

Edit daftar `PENGEMBANG` (nama dan NIM) di bagian atas `pages/overview.py`.
Pastikan semua `ISI_NIM` sudah diganti sebelum dikumpulkan.

## Struktur

```source_code/
├── app.py                 # navigasi dan sidebar
├── assets/
│   └── style.css          # gaya tampilan
├── pages/
│   ├── overview.py        # halaman utama
│   ├── chinook.py         # dashboard Database 1
│   ├── classicmodels.py   # dashboard Database 2
│   └── tentang.py         # teknologi, versi database, definisi KPI
├── queries/
│   ├── chinook/           # 11 query analisis + query pembantu (00_*)
│   └── classicmodels/     # 11 query analisis + query pembantu (00_*)
├── requirements.txt
├── .env.example
└── README.md
```

Setiap file halaman memuat fungsi koneksi database dan komponen tampilan (kartu KPI, format angka, gaya grafik)
di bagian atasnya. Kredensial dibaca dari `.env`, dan query SQL disimpan terpisah di folder `queries/`.

## Definisi KPI

### Chinook

- Genre terlaris = genre dengan `SUM(invoiceline.Quantity)` terbesar.
- Total pendapatan = `SUM(UnitPrice × Quantity)` pada `invoiceline` (hasilnya sama dengan `SUM(invoice.Total)`).
- Artis album terbanyak = `COUNT(DISTINCT album)` per artis, dihitung dari album yang lagunya terjual sesuai filter.
- KPI cadangan: tabel `track` tidak punya tanggal rilis, sehingga "genre paling banyak dirilis" diukur dari jumlah track per genre.

### Classicmodels

- Produk terlaris = `SUM(quantityOrdered)` per produk.
- Produk keuntungan tertinggi = `SUM((priceEach − buyPrice) × quantityOrdered)` per produk.
- Karyawan penjualan terbanyak = `SUM(quantityOrdered × priceEach)` dari pelanggan yang ditangani tenaga penjualan (sales rep).
- Pesanan berstatus *Cancelled* dikecualikan secara default (bisa dimatikan lewat filter tambahan).

Semua nilai uang dalam **dolar AS (USD)**.

## Catatan

- Hasil query di-cache selama 10 menit. Jika data database diubah, tekan **C** lalu "Clear cache" atau jalankan ulang aplikasi.
- Grafik pembayaran di Classicmodels tidak mengikuti filter lini produk karena tabel `payments` tidak memuat informasi produk.

## Pemecahan masalah

- *Tidak dapat terhubung ke database*: pastikan MySQL/MariaDB berjalan, isi `.env` benar, dan database sudah diimpor.
- Nama database berbeda? Ubah `DB_CHINOOK` / `DB_CLASSICMODELS` di `.env`.
- Error `width="stretch"`: versi Streamlit terlalu lama, jalankan `pip install -U "streamlit>=1.50"`.
- Ikon atau gaya tidak berubah: tekan **Ctrl+Shift+R** di browser.
- Kredensial tidak pernah ditulis di source code. Jangan mengumpulkan atau meng-commit file `.env` (hanya `.env.example`).

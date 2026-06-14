# Big Data Final Project: ETL, ELT, Data Warehouse, dan Dashboard Analitik Cuaca Global

Repository ini berisi implementasi tugas besar mata kuliah **Big Data** dengan topik **Global Weather and Air Quality Analytics**. Project ini mengimplementasikan dua pendekatan pipeline Big Data, yaitu **ETL (Extract–Transform–Load)** dan **ELT (Extract–Load–Transform)**, dilengkapi dengan data warehouse berbasis star schema serta dashboard analitik interaktif.

## 1. Anggota Kelompok

| Nama | Fakultas | Universitas | Email |
|---|---|---|---|
| Ilham Ilyasa | Faculty of Electrical Engineering | Telkom University | lhamilyasa@student.telkomuniversity.ac.id |
| Ezra Daiva Keitaro | Faculty of Electrical Engineering | Telkom University | ezradaiva@student.telkomuniversity.ac.id |

## 2. Deskripsi Project

Project ini bertujuan untuk membangun sistem analitik data cuaca global dan kualitas udara menggunakan pipeline Big Data. Dataset utama berasal dari file `GlobalWeatherRepository.csv`, sedangkan sumber kedua berasal dari metadata negara dalam format JSON/API.

Analisis yang dilakukan mencakup:

- distribusi suhu global,
- kualitas udara berdasarkan PM2.5 dan PM10,
- perbandingan suhu dan kualitas udara berdasarkan region,
- analisis berdasarkan income level negara,
- distribusi kategori suhu, angin, dan kualitas udara,
- visualisasi KPI dan dashboard eksploratif.

## 3. Sumber Data

Project menggunakan dua sumber data utama:

| Sumber | Format | Keterangan |
|---|---|---|
| Source 1 | CSV | `GlobalWeatherRepository.csv`, berisi data cuaca global dan kualitas udara |
| Source 2 | JSON/API | Metadata negara, meliputi country code, region, income level, capital city, longitude, dan latitude |

Dataset memenuhi kebutuhan tugas karena mengandung:

- lebih dari 100.000 baris setelah preprocessing,
- lebih dari 12 kolom,
- data numerik,
- data kategorikal,
- data tanggal/waktu,
- missing value dan duplicate data pada tahap staging,
- primary key/foreign key untuk warehouse.

## 4. Struktur Folder Project

Struktur folder yang digunakan adalah sebagai berikut:

```text
bigdata_final_project/
├── etl_pipeline/
├── elt_pipeline/
├── raw/
├── datalake/
├── warehouse/
├── dashboard/
├── report/
├── architecture_diagram.pdf
├── report.pdf
└── README.md
```

Pada implementasi lokal/Google Drive, struktur folder dapat berbentuk:

```text
TUBES BIGDAT/
├── DATA KAGGLE MENTAHAN DOWNLOAD/
│   └── GlobalWeatherRepository.csv
├── RAW/
│   ├── raw_weather_final.csv
│   ├── raw_country_api.json
│   ├── weather_country_merged.csv
│   ├── weather_country_clean.csv
│   ├── weather_country_standardized.csv
│   └── weather_country_featured.csv
├── WAREHOUSE/
├── DATALAKE/
├── DASHBOARD/
├── ETL_PIPELINE/
├── ELT_PIPELINE/
├── REPORT/
├── warehouse_weather.db
└── elt_warehouse.db
```

## 5. Pipeline ETL

Pipeline ETL menggunakan urutan:

```text
Extract → Transform → Load
```

### 5.1 Extract

Tahap extract mengambil data dari dua sumber:

- `extract_etl_source1()` untuk membaca dataset CSV,
- `extract_etl_source2()` untuk mengambil metadata negara.

Pada tahap ini data disimpan dalam bentuk mentah tanpa proses cleaning atau transformasi. Output utama tahap extract adalah:

```text
RAW/raw_weather_final.csv
RAW/raw_country_api.json
RAW/extract_log.csv
```

Log extract mencatat:

- nama sumber data,
- jumlah baris dan kolom,
- ukuran data,
- waktu eksekusi.

### 5.2 Transform

Tahap transform dilakukan menggunakan Python sebelum data dimuat ke warehouse. Proses yang dilakukan meliputi:

#### Data Cleaning

- menghapus duplicate data berdasarkan primary key,
- menangani missing value,
- menstandarkan format tanggal/waktu,
- menangani outlier menggunakan metode IQR.

#### Standardisasi Data

- mengubah nama kolom menjadi lowercase dan snake_case,
- normalisasi minimal dua kolom numerik,
- encoding kolom kategorikal,
- memastikan konsistensi tipe data.

#### Enrichment dan Feature Engineering

Data cuaca digabungkan dengan metadata negara. Fitur baru yang dibuat antara lain:

- `year`,
- `month`,
- `day`,
- `aq_ratio`,
- `temp_category`,
- `wind_category`,
- `air_quality_category`,
- `comfort_index`.

#### Validasi Kualitas Data

Validasi kualitas data mencakup:

- uniqueness check,
- null check,
- range check,
- datatype consistency,
- referential integrity,
- distribusi data.

### 5.3 Load

Data hasil transformasi dimuat ke data warehouse SQLite dengan pendekatan star schema.

Tabel utama:

```text
fact_weather
dim_country
dim_date
dim_condition
```

Output utama pipeline ETL:

```text
warehouse_weather.db
```

## 6. Pipeline ELT

Pipeline ELT menggunakan urutan:

```text
Extract → Load → Transform
```

Berbeda dengan ETL, pada ELT data mentah dimuat terlebih dahulu ke raw table/data lake, kemudian proses cleaning dan transformasi dilakukan di sisi warehouse.

### 6.1 Extract dan Load

Data mentah dari CSV dan JSON/API dimuat langsung ke warehouse tanpa preprocessing.

Tabel raw yang digunakan:

```text
raw_weather
raw_country
load_metadata
```

### 6.2 Transform di Warehouse

Transformasi ELT dilakukan setelah data berada di warehouse. Proses transformasi meliputi:

- deduplikasi data,
- imputasi missing value,
- standardisasi nama negara,
- join antar raw table,
- feature engineering,
- agregasi metrik analitik.

Tabel hasil transformasi ELT:

```text
clean_weather_elt
weather_country_elt
region_summary
```

Output utama pipeline ELT:

```text
elt_warehouse.db
```

## 7. Data Warehouse

Data warehouse dirancang menggunakan pendekatan **star schema**. Tabel fakta menyimpan metrik cuaca dan kualitas udara, sedangkan tabel dimensi menyimpan informasi negara, tanggal, dan kondisi cuaca.

Contoh skema:

```text
fact_weather
├── record_id
├── country_code
├── date_id
├── condition_id
├── temperature_celsius
├── humidity
├── wind_kph
├── pressure_mb
├── air_quality_pm2_5
├── air_quality_pm10
├── aq_ratio
└── comfort_index

dim_country
├── country_code
├── country
├── region
├── income_level
└── capital_city

dim_date
├── date_id
├── year
├── month
└── day

dim_condition
├── condition_id
└── condition_text
```

## 8. Query SQL Analitik

Project menjalankan minimal delapan query SQL analitik untuk verifikasi dan eksplorasi data warehouse, yaitu:

1. total record pada fact table,
2. rata-rata suhu, kelembapan, dan PM2.5 per region,
3. 10 negara dengan suhu rata-rata tertinggi,
4. tren bulanan suhu dan PM2.5,
5. distribusi kondisi cuaca,
6. perbandingan suhu berdasarkan income level,
7. negara dengan PM2.5 tertinggi,
8. hubungan kategori angin dan tekanan udara.

## 9. Dashboard Analitik

Dashboard dibuat untuk menampilkan hasil analitik secara interaktif. Dashboard terdiri dari beberapa halaman utama:

### Executive Dashboard

Menampilkan:

- Total Record,
- Total Negara,
- filter region,
- filter income level,
- rata-rata PM2.5 berdasarkan income level,
- rata-rata suhu per region,
- distribusi kondisi cuaca.

### Air Quality and Temperature Analysis

Menampilkan:

- distribusi kategori suhu,
- distribusi kategori kualitas udara,
- Top 10 negara PM2.5 tertinggi,
- Top 10 negara PM10 tertinggi.

### Regional and Income Level Analysis

Menampilkan:

- suhu berdasarkan income level,
- AQ ratio per region,
- distribusi kecepatan angin,
- proporsi income level.

## 10. Cara Menjalankan Project

### 10.1 Jalankan di Google Colab

Mount Google Drive:

```python
from google.colab import drive
drive.mount('/content/drive')
```

Set path dataset:

```python
BASE_DIR = "/content/drive/MyDrive/ilham"
DATASET_PATH = f"{BASE_DIR}/GlobalWeatherRepository.csv"
```

Pastikan file dataset tersedia pada path:

```text
/content/drive/MyDrive/ilham/GlobalWeatherRepository.csv
```

Jalankan notebook dari cell paling atas sampai selesai agar seluruh file raw, hasil transformasi, dan database terbentuk dengan benar.

### 10.2 Jalankan Secara Lokal

Install dependency Python:

```bash
pip install pandas numpy scikit-learn sqlalchemy requests matplotlib
```

Jalankan notebook atau script pipeline:

```bash
jupyter notebook
```

atau:

```bash
python etl_pipeline/main_etl.py
python elt_pipeline/main_elt.py
```

Jika file script dipisahkan sesuai folder pipeline.

## 11. Output Project

Output utama dari project ini adalah:

```text
RAW/raw_weather_final.csv
RAW/raw_country_api.json
RAW/weather_country_merged.csv
RAW/weather_country_clean.csv
RAW/weather_country_standardized.csv
RAW/weather_country_featured.csv
warehouse_weather.db
elt_warehouse.db
dashboard/Global_Weather_Analytics_Dashboard.pdf
report/report_ieee.pdf
```

## 12. Perbandingan ETL dan ELT

| Aspek | ETL | ELT |
|---|---|---|
| Urutan proses | Extract → Transform → Load | Extract → Load → Transform |
| Lokasi transformasi | Python sebelum warehouse | SQL/Python di warehouse |
| Penyimpanan raw | File raw di direktori RAW | Raw table di warehouse/data lake |
| Kualitas data | Dibersihkan sebelum load | Dibersihkan setelah load |
| Fleksibilitas | Lebih stabil untuk dashboard final | Lebih fleksibel untuk eksplorasi ulang |
| Cocok untuk | Warehouse terstruktur | Audit dan eksplorasi data mentah |

## 13. Kesimpulan

Project ini berhasil mengimplementasikan pipeline ETL dan ELT untuk analitik cuaca global dan kualitas udara. Pipeline ETL menghasilkan data final yang bersih dan siap dimuat ke data warehouse, sedangkan pipeline ELT mempertahankan data mentah di warehouse sehingga transformasi dapat dilakukan ulang dengan lebih fleksibel. Dashboard analitik yang dibangun mampu menampilkan KPI, distribusi, tren, dan perbandingan data berdasarkan region serta income level.

## 14. Lisensi dan Catatan

Project ini dibuat untuk kebutuhan akademik mata kuliah **Big Data**. Dataset dan API digunakan untuk keperluan pembelajaran, eksperimen pipeline, data warehouse, dan dashboard analitik.

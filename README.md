# Big Data Project WFP Food Price Early Warning System

**Global Food Price Analysis, Time Series Decomposition, and Anomaly Detection**

## Deskripsi Proyek

WFP Food Price Early Warning System merupakan proyek analisis Big Data yang bertujuan untuk mengeksplorasi, menganalisis, dan mengidentifikasi pola perubahan harga pangan global berdasarkan dataset World Food Programme (WFP). Proyek ini menggunakan Python untuk mengolah data harga pangan, melakukan analisis deret waktu (*Time Series Analysis*), mengidentifikasi tren dan pola musiman, serta mendeteksi indikasi anomali harga pangan. Selain analisis data, proyek ini juga mencakup pembangunan database relasional menggunakan SQLite dan pengembangan dashboard interaktif menggunakan Streamlit untuk menyajikan hasil analisis secara lebih informatif.

## Tujuan Proyek

- Mengolah dan membersihkan dataset harga pangan global.
- Mengidentifikasi pola dan distribusi harga pangan berdasarkan negara, pasar, komoditas, dan jenis harga.
- Menganalisis tren perubahan harga pangan dari waktu ke waktu.
- Mengidentifikasi pola musiman menggunakan STL Decomposition.
- Mendeteksi kandidat anomali pada perubahan harga pangan.
- Membangun database relasional untuk menyimpan data hasil pengolahan.
- Menyajikan hasil analisis melalui dashboard interaktif.

## Tools & Technologies

| Teknologi | Kegunaan |
|---|---|
| Python | Bahasa pemrograman utama |
| Google Colab | Lingkungan pengembangan |
| Pandas | Pengolahan dan manipulasi data |
| NumPy | Komputasi numerik |
| Matplotlib | Visualisasi data |
| Seaborn | Visualisasi statistik |
| Statsmodels | Time Series dan STL Decomposition |
| PyMannKendall | Analisis tren Mann-Kendall |
| SciPy | Pengujian statistik Kruskal-Wallis |
| Scikit-learn | Anomaly Detection dengan Isolation Forest |
| SQLAlchemy | Integrasi dan pengelolaan database |
| SQLite | Database relasional |
| MySQL | Format ekspor database untuk migrasi |
| Streamlit | Pembuatan dashboard interaktif |

## 📂 Tahapan Analisis

### 1. Data Loading & Data Understanding
Memuat dataset harga pangan global dan memahami struktur data, tipe data, serta karakteristik setiap variabel.

### 2. Data Cleaning
Melakukan proses pembersihan data, meliputi:
- Pemeriksaan data kosong (*missing values*).
- Pemeriksaan data duplikat.
- Validasi format tanggal.
- Validasi nilai harga dalam USD.
- Penyesuaian tipe data untuk kebutuhan analisis.

### 3. Exploratory Data Analysis (EDA)
Melakukan eksplorasi data untuk memahami karakteristik harga pangan melalui:
- Statistik deskriptif.
- Distribusi harga pangan.
- Frekuensi kategori negara dan komoditas.
- Visualisasi histogram.
- Analisis korelasi variabel numerik.

### 4. Feature Engineering
Mengubah data harga menjadi agregasi median bulanan berdasarkan kombinasi:
- Negara (*country*).
- Pasar (*market*).
- Komoditas (*commodity*).
- Satuan (*unit*).
- Jenis harga (*price type*).

Tahapan ini juga mencakup pemeriksaan kelengkapan data deret waktu untuk menentukan seri yang memenuhi kriteria analisis.

### 5. Time Series Analysis
Melakukan analisis deret waktu menggunakan beberapa pendekatan:

- **STL Decomposition:** Memisahkan data menjadi komponen tren (*trend*), musiman (*seasonal*), dan residual.
- **Mann-Kendall Test:** Mengidentifikasi arah dan signifikansi tren.
- **Sen's Slope:** Mengestimasi perubahan tren harga.
- **Seasonal Index:** Mengidentifikasi pola perubahan harga berdasarkan bulan kalender.
- **Kruskal-Wallis Test:** Menguji perbedaan distribusi komponen musiman antarbulan.

### 6. Anomaly Detection
Mengidentifikasi kandidat anomali harga pangan menggunakan:

- **Modified Z-Score:** Mendeteksi nilai residual yang menyimpang dari pola normal berdasarkan Median Absolute Deviation (MAD).
- **Isolation Forest:** Mengidentifikasi observasi yang memiliki karakteristik berbeda dari pola data lainnya.
- **Threshold Sensitivity Analysis:** Menguji sensitivitas deteksi anomali menggunakan ambang 3.0, 3.5, dan 4.0.

### 7. Database Relasional
Membangun database menggunakan SQLite dengan struktur tabel dimensi dan tabel fakta.

Struktur database mencakup:
- `dim_countries`
- `dim_markets`
- `dim_commodities`
- `dim_units`
- `dim_pricetypes`
- `fact_food_prices`

Relasi antar tabel menggunakan Primary Key dan Foreign Key untuk menjaga integritas data.

Proyek juga menyediakan proses ekspor database ke format SQL yang kompatibel dengan MySQL.

### 8. Interactive Dashboard
Mengembangkan dashboard menggunakan Streamlit untuk menyajikan hasil analisis, termasuk:
- Perkembangan harga pangan.
- Hasil STL Decomposition.
- Analisis tren.
- Deteksi kandidat anomali.
- Analisis sensitivitas ambang deteksi.

## 📊 Output Analisis

Beberapa hasil pengolahan data yang dihasilkan dalam proyek ini meliputi:

| Output | Deskripsi |
|---|---|
| `wfp_cleaned.csv` | Dataset hasil pembersihan |
| `monthly_median_prices.csv` | Agregasi median harga bulanan |
| `series_quality_report.csv` | Laporan kualitas seri data |
| `stl_decomposition.csv` | Hasil dekomposisi STL |
| `trend_analysis.csv` | Hasil analisis tren |
| `seasonal_monthly_index.csv` | Indeks musiman bulanan |
| `seasonal_monthly_test.csv` | Hasil pengujian statistik musiman |
| `residual_anomaly_results.csv` | Hasil deteksi kandidat anomali |
| `threshold_sensitivity.csv` | Hasil analisis sensitivitas |
| `analysis_summary.json` | Ringkasan hasil analisis |

## 🗄️ Database Architecture

Database dirancang menggunakan pendekatan relasional dengan pemisahan tabel dimensi dan tabel fakta.

```text
                 food_prices
                      |
          +-----------+-----------+
          |                       |
    Dimension Tables         Fact Table
          |                       |
    dim_countries          fact_food_prices
    dim_markets                  |
    dim_commodities        Foreign Keys
    dim_units                    |
    dim_pricetypes         usdprice, date
```

## 🚀 Cara Menjalankan Proyek

1. Clone repository:

   ```bash
   git clone https://github.com/USERNAME/PROJECT-REPOSITORY.git
   ```

2. Masuk ke direktori proyek:

   ```bash
   cd PROJECT-REPOSITORY
   ```

3. Instal library yang dibutuhkan:

   ```bash
   pip install pandas numpy matplotlib seaborn scipy statsmodels scikit-learn pymannkendall sqlalchemy streamlit plotly
   ```

4. Buka notebook melalui Google Colab atau Jupyter Notebook.

5. Siapkan dataset WFP dan sesuaikan lokasi penyimpanan dataset dengan konfigurasi pada notebook.

6. Jalankan setiap bagian notebook secara berurutan untuk melakukan proses pengolahan, analisis, dan visualisasi data.

7. Untuk menjalankan dashboard Streamlit, pastikan file aplikasi dan seluruh file hasil analisis tersedia, kemudian jalankan:

   ```bash
   streamlit run app.py
   ```

## 📁 Repository Structure

```text
PROJECT_WFP_FOOD_PRICES_GLOBAL/
│
├── README.md
│
├── PROJECT_WFP_FOOD_PRICES_GLOBAL.ipynb
│
├── app.py
│
├── dataset/
│   └── wfp_food_prices.csv
│
├── output/
│   ├── wfp_cleaned.csv
│   ├── monthly_median_prices.csv
│   ├── stl_decomposition.csv
│   ├── trend_analysis.csv
│   ├── seasonal_monthly_index.csv
│   ├── residual_anomaly_results.csv
│   └── threshold_sensitivity.csv
│
└── database/
    ├── food_prices.db
    └── food_prices_mysql_dump.sql
```



## 👩‍💻 Author

**Fearda Agnesia Putri Dardiri** : **25051204332**

**Izaz Tsany Rismawan**

**Lufita Setiati**

Teknik Informatika | Universitas Negeri Surabaya

GitHub: https://github.com/feardaa


---

*This project was developed as part of Big Data Analytics learning and project development, focusing on global food price analysis, time series analysis, anomaly detection, relational database management, and interactive data visualization.*

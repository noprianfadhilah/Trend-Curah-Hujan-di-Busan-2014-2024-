
<div align="left">

# ✦ BUSAN RAIN FALL
### RAINFALL TREND & SPATIAL ANALYSIS (2014–2024)

**A Data-Driven Exploration of Rainfall Patterns in Busan, South Korea**

<p>
  <img src="https://img.shields.io/badge/PYTHON-DATA%20ANALYSIS-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/CLIMATE-ANALYSIS-2E8B57?style=for-the-badge" />
  <img src="https://img.shields.io/badge/PERIOD-2014--2024-7955C8?style=for-the-badge" />
  <img src="https://img.shields.io/badge/STATUS-COMPLETED-F08DB8?style=for-the-badge" />
</p>

<p>
  <a href="https://github.com/noprianfadhilah/Trend-Curah-Hujan-di-Busan-2014-2024-">
    <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=flat&logo=github" />
  </a>
</p>

</div>

---

## 🌧️ About the Project | Tentang Proyek

**Busan Rainfall Trend & Spatial Analysis (2014–2024)** is a data analysis project that explores historical rainfall patterns in Busan, South Korea, over an eleven-year period.

Proyek ini bertujuan untuk memahami karakteristik curah hujan melalui pendekatan analisis data, statistik deskriptif, visualisasi temporal, dan pemetaan spasial.

Using Python and climate data from the Open-Meteo Historical Weather API, this project examines daily rainfall records and transforms them into meaningful visualizations to explore rainfall characteristics across different periods and locations.

Analisis tidak hanya berfokus pada perubahan curah hujan dari waktu ke waktu, tetapi juga mengeksplorasi distribusi spasial curah hujan di wilayah Busan.

## 🎯 Research Objectives | Tujuan Analisis

The main objectives of this project are:

1. Mengumpulkan dan mengolah data historis curah hujan harian di Busan periode 2014–2024.
2. Menganalisis karakteristik curah hujan menggunakan statistik deskriptif.
3. Mengamati pola curah hujan berdasarkan variasi bulanan dan tahunan.
4. Mengevaluasi kecenderungan perubahan curah hujan tahunan menggunakan regresi linear.
5. Mengidentifikasi distribusi frekuensi dan kejadian curah hujan ekstrem.
6. Menganalisis jumlah hari hujan serta intensitas curah hujan.
7. Memvisualisasikan distribusi spasial curah hujan menggunakan peta dan interpolasi IDW.

## 📊 Key Features | Fitur Utama

| Feature | Description |
|---|---|
| Historical Data Collection | Mengambil data curah hujan harian periode 2014–2024 melalui Open-Meteo API. |
| Data Preprocessing | Mengolah tanggal, nilai curah hujan, dan kelengkapan data. |
| Descriptive Statistics | Menghitung mean, median, standard deviation, minimum, maximum, dan percentile. |
| Monthly Analysis | Menganalisis rata-rata curah hujan berdasarkan bulan. |
| Annual Trend Analysis | Mengamati perubahan total curah hujan tahunan menggunakan linear regression. |
| Rainfall Heatmap | Menampilkan variasi curah hujan berdasarkan bulan dan tahun. |
| Extreme Rainfall Analysis | Mengidentifikasi sepuluh kejadian curah hujan harian tertinggi. |
| Wet Days Analysis | Menghitung jumlah hari hujan dan rata-rata intensitasnya. |
| Spatial Analysis | Mengolah data curah hujan dari sembilan titik koordinat grid. |
| IDW Interpolation | Mengestimasi distribusi spasial curah hujan menggunakan Inverse Distance Weighting. |
| Interactive Mapping | Membuat peta distribusi curah hujan menggunakan Folium. |

## 🗺️ Study Area | Wilayah Kajian

<div align="center">

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/0/0c/Busan_in_South_Korea.svg/640px-Busan_in_South_Korea.svg.png" width="500" alt="Busan South Korea Map" />

**Busan, South Korea**

</div>

| Parameter | Information |
|---|---|
| Study Area | Busan, South Korea |
| Latitude | 35.1796 |
| Longitude | 129.0756 |
| Observation Period | January 2014 – December 2024 |
| Time Zone | Asia/Seoul |
| Climate Data Model | ERA5 |
| Main Variable | Daily Precipitation |
| Measurement Unit | Millimeters (mm) |
| Spatial Grid | 9 Coordinate Points |

## 📡 Data Source | Sumber Data

The rainfall dataset is retrieved from:

**Open-Meteo Historical Weather API**

- API: https://archive-api.open-meteo.com/v1/archive
- Climate Model: ERA5
- Daily Variable: `precipitation_sum`
- Period: 2014–2024
- Unit: Millimeters (mm)

Data spasial diperoleh melalui permintaan data pada sembilan titik koordinat grid di sekitar wilayah Busan.

Administrative boundaries digunakan untuk membatasi visualisasi distribusi spasial berdasarkan wilayah Busan.

## 🧪 Methodology | Metodologi

The project follows several data analysis stages:

### 1. Data Collection

Mengambil data historis curah hujan harian menggunakan Open-Meteo Historical Weather API.

### 2. Data Preprocessing

- Mengubah data tanggal menjadi format datetime.
- Mengonversi nilai curah hujan menjadi numerik.
- Mengurutkan data berdasarkan tanggal.
- Memeriksa missing values.
- Memeriksa kelengkapan tanggal pengamatan.
- Menambahkan atribut tahun dan bulan.

### 3. Descriptive Statistical Analysis

Menghitung beberapa parameter statistik:

- Mean
- Median
- Standard Deviation
- Minimum
- Maximum
- 95th Percentile
- 99th Percentile
- Total Rainfall

### 4. Temporal Analysis

Analisis temporal dilakukan melalui:

- Daily rainfall visualization.
- Monthly rainfall analysis.
- Annual rainfall aggregation.
- Linear regression.
- Monthly rainfall heatmap.

Linear regression digunakan untuk mengevaluasi kecenderungan perubahan total curah hujan tahunan.

Parameter yang diperhatikan meliputi:

- Slope
- R-squared
- P-value

### 5. Extreme Rainfall Analysis

Mengidentifikasi sepuluh nilai curah hujan harian tertinggi selama periode pengamatan.

### 6. Wet Days Analysis

Hari hujan didefinisikan menggunakan ambang curah hujan:

`Rainfall ≥ 1 mm/day`

Analisis mencakup jumlah hari hujan dan rata-rata intensitas curah hujan pada hari hujan.

### 7. Spatial Analysis

Analisis spasial dilakukan menggunakan sembilan titik koordinat grid yang tersebar di sekitar Busan.

Nilai rata-rata curah hujan tahunan pada setiap titik digunakan sebagai dasar visualisasi distribusi spasial.

### 8. IDW Interpolation

Metode **Inverse Distance Weighting (IDW)** digunakan untuk mengestimasi distribusi curah hujan di antara titik-titik koordinat yang tersedia.

Hasil interpolasi kemudian dibatasi menggunakan batas administratif Busan untuk menghasilkan visualisasi spasial.

## 📈 Data Visualization | Hasil Visualisasi

The project produces eight main visualization outputs.

### Figure 1 — Daily Rainfall

Menampilkan perubahan curah hujan harian di Busan selama periode 2014–2024.

![Daily Rainfall](Figure_1_Daily_Rainfall.png)

### Figure 2 — Monthly Rainfall

Menampilkan rata-rata curah hujan harian berdasarkan bulan.

![Monthly Rainfall](Figure_2_Monthly_Rainfall.png)

### Figure 3 — Annual Rainfall Trend

Menampilkan total curah hujan tahunan dan garis tren regresi linear.

![Annual Rainfall Trend](Figure_3_Annual_Trend.png)

### Figure 4 — Monthly Rainfall Heatmap

Memvisualisasikan distribusi total curah hujan bulanan berdasarkan tahun.

![Rainfall Heatmap](Figure_4_Rainfall_Heatmap.png)

### Figure 5 — Rainfall Distribution

Menampilkan distribusi frekuensi curah hujan harian menggunakan histogram dan KDE.

![Rainfall Distribution](Figure_5_Rainfall_Distribution.png)

### Figure 6 — Extreme Rainfall Events

Menampilkan sepuluh kejadian curah hujan harian tertinggi.

![Extreme Rainfall](Figure_6_Extreme_Rainfall.png)

### Figure 7 — Wet Days and Rainfall Intensity

Menampilkan jumlah hari hujan dan rata-rata intensitas curah hujan setiap tahun.

![Wet Days](Figure_7_Wet_Days.png)

### Figure 8 — Spatial Rainfall Distribution

Menampilkan estimasi distribusi spasial curah hujan di Busan menggunakan interpolasi IDW.

![Spatial Rainfall Heatmap](Figure_8_Busan_Rainfall_Heatmap.png)

**Interactive Map:** [Open Busan Rainfall Heatmap](Figure_8_Busan_Rainfall_Heatmap.html)

## 🛠️ Technology Stack | Teknologi

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Cloud-based development environment |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical computation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Statistical analysis and linear regression |
| Requests | API data retrieval |
| Folium | Interactive geographical mapping |
| GeoPandas | Geospatial data processing |
| Shapely | Geometric operations |
| Branca | Map color scale and legends |
| Selenium | Browser-based visualization support |

## 📁 Repository Structure | Struktur Repository

```text
Trend-Curah-Hujan-di-Busan-2014-2024/
│
├── Busan_Rainfall_Dataset_2014_2024.csv
├── Busan_Rainfall_Statistics.csv
├── Busan_Spatial_Rainfall.csv
│
├── Figure_1_Daily_Rainfall.png
├── Figure_2_Monthly_Rainfall.png
├── Figure_3_Annual_Trend.png
├── Figure_4_Rainfall_Heatmap.png
├── Figure_5_Rainfall_Distribution.png
├── Figure_6_Extreme_Rainfall.png
├── Figure_7_Wet_Days.png
│
├── Figure_8_Busan_Rainfall_Heatmap.html
├── Figure_8_Busan_Rainfall_Heatmap.png
│
├── Untitled4.ipynb
├── untitled4.py
│
└── README.md
```

## 📂 Dataset Description | Deskripsi Dataset

This repository contains three main CSV datasets.

### 1. Busan_Rainfall_Dataset_2014_2024.csv

Berisi data curah hujan harian di Busan selama periode pengamatan.

Dataset ini digunakan sebagai data utama untuk analisis temporal dan statistik.

### 2. Busan_Rainfall_Statistics.csv

Berisi ringkasan statistik curah hujan, termasuk parameter statistik deskriptif yang digunakan dalam analisis.

### 3. Busan_Spatial_Rainfall.csv

Berisi data curah hujan berdasarkan titik koordinat grid yang digunakan untuk analisis spasial.

## 🚀 Getting Started | Cara Menjalankan

Project ini dikembangkan menggunakan Google Colab.

### 1. Clone Repository

```bash
git clone https://github.com/noprianfadhilah/Trend-Curah-Hujan-di-Busan-2014-2024-.git
```

### 2. Open Google Colab

Buka notebook:

`Untitled4.ipynb`

Kemudian upload notebook tersebut ke Google Colab atau buka melalui repository GitHub.

### 3. Install Dependencies

Jalankan perintah berikut pada notebook:

```python
!pip install -q pandas numpy matplotlib seaborn requests folium scipy geopandas
```

### 4. Run the Notebook

Jalankan seluruh cell secara berurutan untuk:

- Retrieve historical rainfall data.
- Process and analyze the dataset.
- Generate statistical summaries.
- Create rainfall visualizations.
- Perform spatial analysis.
- Generate interactive rainfall maps.
- Export datasets and visualization outputs.

**Note:** Notebook membutuhkan koneksi internet untuk mengambil data melalui API dan memuat batas administratif wilayah.

## 📦 Project Outputs | Hasil Proyek

Hasil analisis dapat disimpan dan digunakan kembali dalam beberapa format:

| Output | Format |
|---|---|
| Rainfall Dataset | CSV |
| Statistical Summary | CSV |
| Spatial Dataset | CSV |
| Data Visualization | PNG |
| Interactive Rainfall Map | HTML |
| Combined Project Outputs | ZIP |

## ⚠️ Notes & Limitations | Catatan

- Data curah hujan menggunakan model reanalisis ERA5 melalui Open-Meteo, bukan pengukuran langsung dari stasiun cuaca.
- Analisis spasial menggunakan sembilan titik koordinat grid.
- IDW interpolation menghasilkan estimasi spasial berdasarkan titik data yang tersedia.
- Peta interpolasi tidak boleh diinterpretasikan sebagai pengukuran langsung pada setiap lokasi.
- Hasil analisis bergantung pada ketersediaan dan kualitas data sumber.

## 📌 Project Information

| Category | Details |
|---|---|
| Project Name | Busan Rainfall Trend & Spatial Analysis |
| Project Type | Data Analysis & Scientific Visualization |
| Study Area | Busan, South Korea |
| Observation Period | 2014–2024 |
| Research Domain | Climate and Rainfall Analysis |
| Main Variable | Precipitation |
| Programming Language | Python |
| Development Platform | Google Colab |
| Data Source | Open-Meteo Historical Weather API |

---

<div align="center">

### ✦ UNDERSTANDING CLIMATE THROUGH DATA

**Turning Historical Rainfall Data into Meaningful Insights.**

Exploring rainfall patterns through scientific computing, statistical analysis, and spatial visualization.

© 2026

</div>

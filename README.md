# 🚌 Geospatial Data Mining: Analisis Halte Transjakarta & Strategi Lokasi Minimarket

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![GeoPandas](https://img.shields.io/badge/GeoPandas-1.2.0-139C5A?logo=pandas&logoColor=white)](https://geopandas.org/)
[![Scikit-Learn](https://img.shields.io/badge/scikit--learn-1.9.1-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Folium](https://img.shields.io/badge/Folium-1.0.0-77B829?logo=leaflet&logoColor=white)](https://python-visualization.github.io/folium/)
[![CRS](https://img.shields.io/badge/CRS-EPSG%3A4326-0284C7)](#)
[![BPS Data](https://img.shields.io/badge/Data%20Penduduk-BPS%202023%20%26%202025-1D4ED8)](#-temuan-utama--perbandingan-penduduk-2023-vs-2025)
[![nbviewer](https://img.shields.io/badge/Interactive%20Maps-View%20on%20nbviewer-F37626?logo=jupyter&logoColor=white)](https://nbviewer.org/github/cahayamedina/Project-Busway/blob/main/Soal%20Halte%20Busway%20-%20Geospatial%20Data%20Mining.ipynb)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cahayamedina/Project-Busway/blob/main/Soal%20Halte%20Busway%20-%20Geospatial%20Data%20Mining.ipynb)

Proyek analisis **Geospatial Data Mining** terhadap **99 titik pemberhentian Transjakarta** (60 `Halte` dan 39 `Bus Stop`) di 5 kota administrasi DKI Jakarta. Proyek ini mencakup transformasi geospasial, analisis demografi komparatif (**2023 vs BPS 2025**), pemetaan zona jangkauan ritel minimarket (radius **500 meter**), kalkulasi matriks jarak **Haversine**, serta zonasi wilayah menggunakan **Agglomerative Clustering** (`k = 4` dan `k = 6`).

---

## 🧭 Navigasi Cepat

- [Alur Kerja Proyek](#-alur-kerja-proyek)
- [Struktur Folder & Dataset](#-struktur-folder--dataset)
- [Peta Materi & Rincian Tugas (1a – 5f)](#-peta-materi--rincian-tugas-1a--5f)
- [Temuan Utama & Perbandingan Penduduk 2023 vs 2025](#-temuan-utama--perbandingan-penduduk-2023-vs-2025)
- [Panduan Menjalankan Notebook](#-panduan-menjalankan-notebook)
- [Standar Visualisasi & Palet Peta](#-standar-visualisasi--palet-peta)

---

## 🔄 Alur Kerja Proyek

```mermaid
flowchart LR
    A["1a-1b: Load Excel & TopoJSON - GeoDataFrame EPSG:4326 (99 titik)"] --> B["2a-2b: Choropleth BPS 2025 & Komparasi 2023 vs 2025 + Overlay"]
    B --> C["3a-3b: Filter Target Minimarket Out==1 & Halte (39) + Buffer 500m"]
    A --> D["4a-4c: Matriks Haversine 99x99 & Rute Terjauh (34.02 km)"]
    D --> E["5a-5f: Agglomerative Clustering Average Linkage (k=4 & k=6)"]
    C --> F["Kesimpulan Strategis & Rekomendasi Ekspansi Ritel"]
    E --> F
```

---

## 📂 Struktur Folder & Dataset

| File | Jenis | Deskripsi & Peran dalam Analisis |
| :--- | :--- | :--- |
| [`Soal Halte Busway - Geospatial Data Mining.ipynb`](./Soal%20Halte%20Busway%20-%20Geospatial%20Data%20Mining.ipynb) | Notebook Utama | Berisi seluruh kode, visualisasi statis (`Matplotlib` + `contextily`), **7 peta interaktif Folium**, tabel analisis, serta pembahasan lengkap (`49` cell). |
| [`Data Lokasi Halte.xlsx`](./Data%20Lokasi%20Halte.xlsx) | Dataset Titik | **99 baris** titik pemberhentian (`60 Halte`, `39 Bus Stop`) dengan kolom `Nama Halte`, `Rute`, `Tipe`, `Lokasi`, `Lat`, `Long`, `In`, `Out`, `Transit`. |
| [`jakarta-simplified-topo.json`](./jakarta-simplified-topo.json) | Dataset Poligon | Peta TopoJSON 5 kota administrasi DKI Jakarta (di luar Kepulauan Seribu) untuk visualisasi batas wilayah. |
| [`topologi.json`](./topologi.json) | Dataset Poligon | Salinan identik dari TopoJSON batas wilayah DKI Jakarta. |
| [`Jumlah Penduduk Jakarta 2025.csv`](./Jumlah%20Penduduk%20Jakarta%202025.csv) | Dataset Demografi | Data resmi [BPS Provinsi DKI Jakarta Tahun 2025](https://jakarta.bps.go.id/id/statistics-table/2/MTI3MCMy/jumlah-penduduk-menurut-kabupaten-kota-di-provinsi-dki-jakarta-html) per kota administrasi (delimiter `;`). |
| [`Jumlah Penduduk Jakarta 2023.csv`](./Jumlah%20Penduduk%20Jakarta%202023.csv) | Dataset Demografi | Dataset bawaan penduduk tahun 2023 per kota administrasi (delimiter `;`), digunakan sebagai pembanding pertumbuhan **2023 → 2025**. |

<details>
<summary><strong>🔍 Klik untuk melihat detail skema kolom <code>Data Lokasi Halte.xlsx</code></strong></summary>

- **Identitas & Rute:** `Nama Halte` (unik, 0 duplikat), `Rute`, `Tipe` (`Halte` / `Bus Stop`), `Lokasi` (5 kota administrasi Jakarta).
- **Koordinat:** `Lat` dan `Long` (seluruhnya valid dan bersih tanpa nilai kosong, dikonversi menjadi `Point(Long, Lat)` pada `EPSG:4326`).
- **Perilaku Penumpang (biner `0/1`):**
  - `In = 1`: Titik sering digunakan untuk masuk (*tap-in*).
  - `Out = 1`: Titik sering digunakan untuk keluar (*tap-out* / tujuan).
  - `Transit = 1`: Titik sering digunakan untuk berpindah rute.

</details>

---

## 📋 Peta Materi & Rincian Tugas (1a – 5f)

Klik setiap bagian di bawah untuk melihat ringkasan implementasi dan hasil verifikasi pada notebook:

<details open>
<summary><strong>1️⃣ Bagian 1 — Load & Transform Geospatial Data (5 Poin)</strong></summary>

- **1a (2):** Import library geospasial, clustering, dan visualisasi interaktif (`geopandas`, `shapely`, `scikit-learn`, `contextily`, `folium`, `mapclassify`), lalu memuat `Data Lokasi Halte.xlsx` (`99 x 9`).
- **1b (3):** Mengubah koordinat `(Long, Lat)` menjadi objek `shapely.geometry.Point` dengan sistem koordinat **`EPSG:4326`**.

</details>

<details>
<summary><strong>2️⃣ Bagian 2 — Visualize Geospatial Data (10 Poin)</strong></summary>

- **2a (5):**
  - Memuat batas wilayah DKI Jakarta dan menggabungkannya dengan data resmi **BPS 2025**.
  - Menampilkan peta choropleth 2025 + **perbandingan side-by-side (2023 vs 2025)** + **peta perubahan (`RdBu` divergen)** + **grafik batang selisih** + **peta interaktif Folium**.
- **2b (5):**
  - Melakukan *overlay* 99 titik (`Halte` vs `Bus Stop`) di atas peta Jakarta, dilengkapi grafik batang distribusi per kota & rasio penduduk per titik + peta interaktif Folium.

</details>

<details>
<summary><strong>3️⃣ Bagian 3 — Analyze Geospatial Data: Strategi Minimarket (20 Poin)</strong></summary>

- **3a (10):**
  - **Asumsi Bisnis Eksplisit:** Filter **`(Out == 1) & (Tipe == 'Halte')`** dipilih karena konsumen cenderung berbelanja di tujuan akhir (*tap-out*) agar tidak membawa belanjaan ke dalam bus, dan gerai ritel diprioritaskan pada halte BRT permanen (`Halte`) dengan arus penumpang tinggi.
  - **Hasil:** Teridentifikasi **39 halte target** (`23` halte transit, `16` non-transit) yang dominan berada di **Jakarta Pusat (`13`)** dan **Jakarta Selatan (`12`)**.
- **3b (10):**
  - Membuat zona radius maksimal **500 meter** menggunakan `.buffer(0.0045)` pada `EPSG:4326`, divisualisasikan dalam **peta 2-panel** (keseluruhan Jakarta + *zoom-in* koridor padat Pusat–Selatan) serta peta interaktif Folium.
  - **Validasi Luas & Overlap:** Total luas 39 buffer adalah **30,32 km²**, sedangkan luas cakupan unik gabungannya **25,90 km²** (terjadi **reduksi *overlap* `14,58%`** di koridor padat; selisih luas rata-rata hanya **`0,84%`** terhadap proyeksi metrik `UTM EPSG:32748`).

</details>

<details>
<summary><strong>4️⃣ Bagian 4 — Haversine Distance (15 Poin)</strong></summary>

- **4a (5):** Membuat fungsi `haversine_distance(lat1, lon1, lat2, lon2)` berbasis `sklearn.metrics.pairwise.haversine_distances` dalam satuan **kilometer** ($R = 6371\text{ km}$).
- **4b (5):** Menghitung matriks jarak simetris **`99 x 99`** antar seluruh titik halte/bus stop.
- **4c (5):** Menemukan pasangan rute dengan jarak Haversine terjauh, menampilkan tabel Top-5 pasangan terjauh, peta garis `LineString`, serta peta interaktif Folium:
  - **Asal (`In=1`) → Tujuan (`Out=1`):** **`Fresh Market PIK`** (Bus Stop, Jakarta Utara) ↔ **`Cibubur Junction`** (Bus Stop, Jakarta Timur) dengan jarak **`34,02 km`**.

</details>

<details>
<summary><strong>5️⃣ Bagian 5 — Clustering Zonasi Wilayah (50 Poin)</strong></summary>

Menggunakan `AgglomerativeClustering` dengan **`metric="precomputed"`** (matriks jarak Haversine) dan **`linkage="average"`**:

| Model | Ringkasan Cluster & Sebaran Wilayah |
| :--- | :--- |
| **5a – 5c (`k = 4`)** | • **Cluster 0 (`57`):** Koridor Inti Pusat & Tengah–Selatan–Timur (Jakpus `26`, Jaksel `22`, Jakut `4`, Jaktim `4`, Jakbar `1`)<br>• **Cluster 1 (`33`):** Wilayah Barat & Barat Laut (Jakbar `21`, Jakut `12`)<br>• **Cluster 2 (`8`):** Jakarta Selatan Bagian Selatan — Ragunan, Lebak Bulus, Pondok Indah, Tanjung Barat, UI<br>• **Cluster 3 (`1`):** *Outlier* Ujung Tenggara — **`Cibubur Junction`** (Jaktim) |
| **5d – 5f (`k = 6`)** | Memecah `Cluster 0 (57)` menjadi 3 zona lebih spesifik:<br>• **Cluster 0 (`33`):** Barat & Barat Laut (Jakbar `21`, Jakut `12`)<br>• **Cluster 1 (`5`):** Utara–Timur Laut — JIS, Sunter, Kemayoran, Pulomas, Rawamangun<br>• **Cluster 2 (`8`):** Selatan Pinggiran (Jaksel `8`)<br>• **Cluster 3 (`1`):** *Outlier* Tenggara — **`Cibubur Junction`**<br>• **Cluster 4 (`49`):** Inti Pusat & Selatan-Tengah (Jakpus `26`, Jaksel `22`, Slipi `1`)<br>• **Cluster 5 (`3`):** Simpul Transit Timur Tengah — Cawang Sentral, PGC, Cililitan |

</details>

---

## 📊 Temuan Utama & Perbandingan Penduduk 2023 vs 2025

| Kota Administrasi | Penduduk 2023 | Penduduk 2025 (BPS) | Selisih | Perubahan | Total Titik Halte | Rasio (Jiwa/Titik) | Halte Target (3a) |
| :--- | ---: | ---: | ---: | :---: | :---: | ---: | :---: |
| **Jakarta Timur** | 3.079.618 | 3.085.058 | `+5.440` | 🔵 `+0,18%` | 5 | ~617.012 | 2 |
| **Jakarta Barat** | 2.470.054 | 2.487.199 | `+17.145` | 🔵 `+0,69%` | 22 | ~113.055 | 7 |
| **Jakarta Selatan** | 2.235.606 | 2.219.225 | `-16.381` | 🔴 `-0,73%` | 30 | ~73.974 | 12 |
| **Jakarta Utara** | 1.808.985 | 1.819.009 | `+10.024` | 🔵 `+0,55%` | 16 | ~113.688 | 5 |
| **Jakarta Pusat** | 1.049.314 | 1.038.396 | `-10.918` | 🔴 `-1,04%` | 26 | ~39.938 | 13 |
| **Total (5 Kota)** | **10.643.577** | **10.648.887** | **`+5.310`** | **`+0,05%`** | **99** | **~107.565** | **39** |

*Sumber resmi data penduduk 2025:* [BPS Provinsi DKI Jakarta — Jumlah Penduduk Menurut Kabupaten/Kota di Provinsi DKI Jakarta](https://jakarta.bps.go.id/id/statistics-table/2/MTI3MCMy/jumlah-penduduk-menurut-kabupaten-kota-di-provinsi-dki-jakarta-html) *(Kepulauan Seribu sebesar `29.088` jiwa dengan total provinsi `10.677.975` jiwa tidak dimasukkan karena peta hanya mencakup 5 kota administrasi daratan).*

> [!IMPORTANT]
> **Insight Demografis & Strategi Bisnis:**
> 1. **Desentralisasi Hunian ke Pinggiran:** Penduduk bergeser dari pusat (**Jakarta Pusat `-1,04%`** & **Jakarta Selatan `-0,73%`**) ke wilayah penyangga (**Jakarta Barat `+0,69%`**, **Utara `+0,55%`**, **Timur `+0,18%`**).
> 2. **Kontras Pusat Komuter vs Populasi:** Jakarta Pusat memiliki penduduk paling sedikit tetapi kepadatan halte target tertinggi (`13` dari `39` halte) karena berfungsi sebagai destinasi kerja/CBD (*tap-out*). Sebaliknya, Jakarta Timur berpenduduk terbanyak namun hanya memiliki `5` titik pada dataset (`~617 ribu` jiwa/titik).
> 3. **Rekomendasi Ekspansi Minimarket:** Prioritas **jangka pendek** difokuskan pada koridor komuter padat di Jakarta Pusat & Selatan (`Cluster 4`), sedangkan **jangka menengah–panjang** membidik area residensial bertumbuh di Jakarta Barat, Utara, dan Timur.

---

## ⚙️ Panduan Menjalankan Notebook

### 1. Prasyarat Library
Pastikan Python (`>= 3.10`) telah terpasang, lalu instal dependensi melalui [`requirements.txt`](./requirements.txt):

```bash
pip install -r requirements.txt
```

### 2. Menjalankan Secara Lokal
Buka [`Soal Halte Busway - Geospatial Data Mining.ipynb`](./Soal%20Halte%20Busway%20-%20Geospatial%20Data%20Mining.ipynb) di **VS Code / JupyterLab** lalu jalankan **Run All**, atau eksekusi via terminal:

```bash
python -m jupyter execute --inplace "Soal Halte Busway - Geospatial Data Mining.ipynb"
```

> [!NOTE]
> - Pastikan seluruh file dataset (`.xlsx`, `.csv`, `.json`) berada di folder yang sama dengan file `.ipynb`.
> - Koneksi internet diperlukan saat menjalankan notebook agar basemap **Esri WorldGrayCanvas** (`contextily`) dan tile **OpenStreetMap** (`Folium`) dapat dimuat. Jika dijalankan offline, peta statis tetap tampil berkat blok `try...except` pada fungsi `add_basemap_safe`.
>
> [!TIP]
> **Cara Melihat Peta Interaktif Folium (`OpenStreetMap`):**  
> Pratinjau `.ipynb` bawaan GitHub memblokir eksekusi JavaScript demi keamanan sehingga **7 peta interaktif Folium** tidak dirender langsung di halaman GitHub (hanya peta statis `PNG` yang tampil). Untuk melihat dan berinteraksi langsung dengan peta OpenStreetMap (*zoom*, *pan*, klik tooltip, dan *toggle layer*), buka notebook melalui:
> - **[nbviewer (Pratinjau Interaktif Instan)](https://nbviewer.org/github/cahayamedina/Project-Busway/blob/main/Soal%20Halte%20Busway%20-%20Geospatial%20Data%20Mining.ipynb)** *(tanpa perlu menjalankan kode ulang)*
> - **[Google Colab](https://colab.research.google.com/github/cahayamedina/Project-Busway/blob/main/Soal%20Halte%20Busway%20-%20Geospatial%20Data%20Mining.ipynb)** atau buka secara lokal di **VS Code / JupyterLab**.

---

## 🎨 Standar Visualisasi & Palet Peta

<details>
<summary><strong>Klik untuk melihat spesifikasi visualisasi yang diterapkan</strong></summary>

| Peta / Visual | Skema Warna & Styling | Tujuan Desain |
| :--- | :--- | :--- |
| **Basemap Statis** | `Esri.WorldGrayCanvas` + poligon `alpha=0.6` | Menampilkan konteks jaringan tol, sungai, dan tata kota secara bersih tanpa watermark API key. |
| **Choropleth 2a (2025 & 2023)** | `YlGnBu` + pemisah ribuan pada colorbar + anotasi centroid | Ramah buta warna dan memudahkan pembacaan sebaran jumlah penduduk. |
| **Peta Pergeseran (`2023 → 2025`)** | `RdBu` divergen (`TwoSlopeNorm(vcenter=0)`) | Membedakan secara instan wilayah bertumbuh (biru) dan menyusut (merah). |
| **Buffer Minimarket 3b** | Wilayah `#F2F4F7`, Buffer `#2B8CBE` (`alpha=0.25`), Halte `#E34A33` + **Zoom-In 2-Panel** | Menunjukkan area jangkauan 500 m dan detail *overlap* di koridor Sudirman–Thamrin–Blok M. |
| **Clustering 5b & 5e** | Palet kategorikal **Tableau 10** + `edgecolor='white'`, `linewidth=0.6` | Mencegah titik halte yang berdekatan di pusat kota menyatu menjadi satu blok warna. |
| **Peta Interaktif** | **7 Peta Folium (`Leaflet`)** dengan `LayerControl` & tooltip | Memungkinkan eksplorasi interaktif (*zoom*, *pan*, klik halte/wilayah, dan *toggle layer*). |

</details>

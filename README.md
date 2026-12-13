# PJBL Machine Learning
## Clustering Fasilitas Umum di Kota Tanjungpinang Menggunakan DBSCAN dan K-Means

### 1. Deskripsi Proyek
Proyek ini bertujuan untuk melakukan pengelompokan (clustering) fasilitas umum yang terdapat di Kota Tanjungpinang berdasarkan data dan lokasi geografis.

Metode Machine Learning yang digunakan adalah:
- **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)**
- **K-Means Clustering**

Hasil kedua metode dibandingkan untuk mengetahui karakteristik dan kualitas pengelompokan data fasilitas umum.

### 2. Tujuan Proyek
1. Melakukan eksplorasi dan analisis data fasilitas umum di Kota Tanjungpinang.
2. Melakukan preprocessing data sebelum proses clustering.
3. Mengelompokkan fasilitas umum menggunakan metode DBSCAN dan K-Means.
4. Memvisualisasikan hasil clustering dalam bentuk peta.
5. Membandingkan hasil clustering berdasarkan evaluasi model.

### 3. Struktur File Proyek

| Nama File | Keterangan |
|---|---|
| `EDA_DBSCAN_Tanjungpinang.ipynb` | Notebook analisis dan proses clustering |
| `LAPORAN PROYEK ML Kelompok 9.pdf` | Laporan akhir proyek |
| `dataset_tanjungpinang.csv` | Dataset fasilitas umum awal |
| `dataset_tanjungpinang_preprocessing.csv` | Dataset setelah preprocessing |
| `data_spasial_dbscan.csv` | Data koordinat untuk analisis spasial |
| `hasil_lengkap_dbscan_kmeans.csv` | Hasil pengelompokan kedua metode |
| `perbandingan_dbscan_kmeans.csv` | Data perbandingan hasil clustering |
| `requirements.txt` | Daftar library Python yang dibutuhkan |
| `README.md` | Dokumentasi proyek |

### 4. Teknologi dan Library
Proyek ini menggunakan:
- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Folium
- GeoPandas
- Shapely

### 5. Cara Menjalankan Proyek

#### A. Persiapan
1. Pastikan sudah memiliki akun Google.
2. Buka Google Colab melalui https://colab.research.google.com/
3. Unduh atau buka file `EDA_DBSCAN_Tanjungpinang.ipynb` dari repository GitHub.
4. Siapkan seluruh file dataset CSV yang tersedia di repository.

#### B. Menyiapkan Google Drive
1. Upload seluruh file CSV ke Google Drive.
2. Buat folder bernama `PJBL_ML_Tanjungpinang`.
3. Masukkan seluruh dataset ke dalam folder tersebut.
4. Buka notebook di Google Colab.

#### C. Menghubungkan Google Drive
Jalankan kode berikut pada sel pertama notebook:

```python
from google.colab import drive
drive.mount('/content/drive')
```

Ikuti proses autentikasi akun Google sampai muncul pesan bahwa Google Drive berhasil terhubung.

#### D. Menginstal Library
Jika library yang dibutuhkan belum tersedia, jalankan:

```python
!pip install pandas numpy matplotlib seaborn scikit-learn folium geopandas shapely
```

#### E. Menjalankan Notebook
1. Pastikan lokasi file dataset pada kode notebook sudah sesuai dengan lokasi folder Google Drive.
2. Periksa kembali nama file CSV yang digunakan.
3. Jalankan seluruh sel notebook secara berurutan dari bagian awal hingga akhir.
4. Amati hasil Exploratory Data Analysis (EDA).
5. Amati hasil preprocessing data.
6. Jalankan proses clustering menggunakan DBSCAN dan K-Means.
7. Perhatikan hasil evaluasi dan visualisasi clustering.

**Catatan:** Jika notebook dijalankan di luar Google Colab, bagian kode untuk menghubungkan Google Drive perlu disesuaikan dengan lokasi penyimpanan dataset.

### 6. Metode yang Digunakan

**DBSCAN**

Metode clustering berbasis kepadatan yang dapat mengidentifikasi kelompok data serta mendeteksi data pencilan (noise).

**K-Means**

Metode clustering yang mengelompokkan data berdasarkan kedekatan terhadap pusat cluster (centroid).

### 7. Evaluasi dan Perbandingan
Hasil clustering kedua metode dianalisis menggunakan metrik evaluasi yang digunakan dalam notebook, termasuk Silhouette Score apabila memenuhi syarat perhitungannya.

### 8. Hasil Proyek
Hasil akhir proyek berupa:
- Hasil clustering menggunakan DBSCAN.
- Hasil clustering menggunakan K-Means.
- Perbandingan hasil kedua metode.
- Visualisasi persebaran fasilitas umum pada peta.

### 9. Tim Proyek
**Kelompok 9 – Kelas C**

Proyek ini disusun untuk memenuhi tugas Project Based Learning (PJBL) mata kuliah Machine Learning.

# dbscan-fasilitas-umum-tanjungpinang
Penerapan Algoritma DBSCAN untuk Mengidentifikasi Pola Persebaran dan Kepadatan Fasilitas Umum di Kota Tanjungpinang
# DBSCAN Fasilitas Umum Kota Tanjungpinang

## Deskripsi Proyek
Proyek ini menerapkan algoritma **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)** untuk mengidentifikasi pola persebaran dan kepadatan fasilitas umum di Kota Tanjungpinang berbasis data geospasial.

DBSCAN merupakan metode utama yang digunakan dalam penelitian ini. Algoritma K-Means digunakan sebagai metode pembanding.

## Tujuan
- Mengidentifikasi pola persebaran fasilitas umum.
- Mengelompokkan fasilitas berdasarkan kepadatan lokasi.
- Mengidentifikasi lokasi yang termasuk kategori noise.
- Membandingkan hasil DBSCAN dengan K-Means.

## Dataset
Dataset berisi 815 data fasilitas umum dan 12 kolom, termasuk informasi kategori fasilitas serta koordinat latitude dan longitude.

Atribut yang digunakan dalam pemodelan:
- `@lat`
- `@lon`

### Data Dictionary

| No. | Nama Kolom | Keterangan |
|---|---|---|
| 1 | `@type` | Jenis objek dari OpenStreetMap. |
| 2 | `@id` | Identitas unik objek fasilitas. |
| 3 | `name` | Nama fasilitas umum. |
| 4 | `amenity` | Kategori fasilitas umum. |
| 5 | `shop` | Kategori toko atau perdagangan. |
| 6 | `leisure` | Kategori tempat rekreasi. |
| 7 | `tourism` | Kategori fasilitas pariwisata. |
| 8 | `healthcare` | Kategori fasilitas kesehatan. |
| 9 | `office` | Kategori perkantoran. |
| 10 | `craft` | Kategori usaha kerajinan. |
| 11 | `@lat` | Koordinat garis lintang (latitude). |
| 12 | `@lon` | Koordinat garis bujur (longitude). |

Atribut `@lat` dan `@lon` digunakan sebagai fitur utama dalam pemodelan DBSCAN.

## Metode
1. Exploratory Data Analysis (EDA)
2. Pra-pemrosesan data
3. Clustering menggunakan DBSCAN
4. Perbandingan menggunakan K-Means
5. Evaluasi hasil clustering

## Isi Repository
| File | Keterangan |
|---|---|
| `EDA_DBSCAN_Tanjungpinang.ipynb` | Notebook eksplorasi data dan pemodelan |
| `dataset_tanjungpinang.csv` | Dataset fasilitas umum |
| `hasil_lengkap_dbscan_kmeans.csv` | Hasil clustering DBSCAN dan K-Means |

## Hasil Utama

- DBSCAN menghasilkan 13 cluster dan 154 data noise.
- DBSCAN memperoleh Silhouette Score sebesar 0,4988.
- DBSCAN memperoleh Davies-Bouldin Index sebesar 0,4765.
- K-Means menggunakan 9 cluster.
- K-Means memperoleh Silhouette Score sebesar 0,5314 pada 661 data yang sama dengan evaluasi DBSCAN.

## Anggota Kelompok
1. Farez Ibra Rinaldi Kaban
2. Velano Esbi Parsaoran Gultom
3. Muhammad Faiz Arrahman
4. Grantly M.P.M Nainggolan

## Institusi
Universitas Maritim Raja Ali Haji (UMRAH)  
Program Studi Teknik Informatika

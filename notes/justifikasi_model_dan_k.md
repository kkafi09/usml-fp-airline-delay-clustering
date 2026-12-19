# Catatan Justifikasi Pemilihan Pendekatan dan k = 4

1. **Perbandingan tiga pendekatan clustering**
   Ketiga metode yang diuji sama-sama sesuai untuk data numerik kontinu hasil transformasi Yeo-Johnson + standardisasi:
   - `A: K-Means` sebagai pendekatan *partitional clustering* berbasis centroid dan jarak Euclidean.
   - `B: Agglomerative Ward` sebagai pembanding *hierarchical clustering* karena kriteria Ward juga meminimalkan *within-cluster variance*, sehingga konsisten dengan objektif K-Means.
   - `C: PCA + K-Means` (5 komponen utama, >= 85% varians kumulatif) untuk menguji apakah reduksi dimensi membantu menangani multikolinearitas antarfitur rasio (terutama antara porsi jumlah kejadian `*_ct_share` dan porsi menit `*_min_share`).

2. **Alasan penentuan k = 4**
   Pada grafik pemilihan `k`, skor silhouette untuk `k = 5` dan `k = 6` memang sedikit lebih tinggi (sekitar 0,242-0,243 dibandingkan 0,236 pada `k = 4`), namun selisihnya sangat tipis. Saat dicek dengan uji stabilitas bootstrap, `k = 4` menghasilkan Adjusted Rand Index (ARI) tertinggi (rata-rata 0,884 pada K-Means) dan cluster terkecilnya masih mencakup 28 bandara (~9% sampel), sehingga segmentasinya tidak terlalu terpecah dan tetap mudah diinterpretasikan.

3. **Alasan memilih K-Means (solusi A)**
   Pada `k = 4` di ruang fitur X, K-Means mencatat silhouette terbaik (0,236), Davies-Bouldin terendah (1,40), serta stabilitas bootstrap tertinggi (0,884 vs Ward 0,616). Kesepakatan hasilnya dengan PCA + K-Means juga tinggi (ARI antar-metode ~0,85), yang menunjukkan struktur empat segmen ini bukan artefak dari satu algoritma saja.

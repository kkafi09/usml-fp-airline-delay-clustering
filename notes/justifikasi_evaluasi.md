# Catatan Justifikasi Evaluasi, Stabilitas, dan Keterbatasan

1. **Konsistensi ruang evaluasi (ruang fitur X)**
   Seluruh metrik internal (Silhouette, Davies-Bouldin, Calinski-Harabasz) untuk ketiga pendekatan dievaluasi pada ruang fitur X yang sama (14 fitur Yeo-Johnson terstandardisasi). Skor silhouette `PCA + K-Means` di ruang komponen utama Z memang lebih tinggi (0,260 vs 0,220 di ruang X), tetapi tidak boleh dibandingkan langsung dengan K-Means/Ward karena metrik jaraknya dihitung pada dimensi yang berbeda (5 komponen PCA vs 14 fitur asli).

2. **Uji stabilitas sebagai validasi tambahan**
   Karena nilai silhouette keseluruhan berada pada kategori lemah-sedang (0,236), pemilihan solusi terbaik tidak hanya mengandalkan satu indeks internal. Evaluasi diperkuat dengan bootstrap resampling (rata-rata ARI 0,884 pada K-Means), uji konsistensi antar-seed (rata-rata ARI 0,969 dari 20 seed), serta sensitivitas terhadap perubahan `k`.

3. **Keterbatasan interpretasi yang perlu diperhatikan**
   - Pemisahan antar-segmen bersifat gradual (tidak terpisah tegas), terlihat dari rata-rata silhouette Segmen 2 (~0,17) dan Segmen 3 (~0,08) yang masih memuat nilai negatif.
   - Agregasi periode 2003-2020 merata-ratakan dinamika lintas waktu dan dampak pandemi 2020; pemeriksaan awal antar-periode (2015-2019 vs 2003-2020 pada 240 bandara yang sama) menunjukkan ARI sekitar 0,60.
   - Atribusi penyebab keterlambatan pada dataset BTS berasal dari pelaporan masing-masing maskapai, sehingga potensi bias pelaporan tetap ada.

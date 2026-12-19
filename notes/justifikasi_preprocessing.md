# Catatan Justifikasi Preprocessing dan Rekayasa Fitur

Ringkasan alasan di balik tahap persiapan data pada `notebooks/main.ipynb`:

1. **Agregasi ke level bandara (310 bandara)**
   Dataset mentah (279.182 baris) masih berstruktur bulanan per bandara x maskapai. Karena unit observasi yang ingin dikelompokkan adalah bandara, seluruh data diagregasi ke level bandara. Threshold minimal 5.000 kedatangan dan aktif minimal 36 bulan diterapkan supaya bandara kecil dengan sampel sangat sedikit tidak menghasilkan rasio ekstrem yang mengganggu pembentukan centroid maupun linkage.

2. **Representasi 14 fitur rasio**
   Clustering berbasis jarak Euclidean sangat sensitif terhadap skala besaran. Kalau memakai jumlah penerbangan atau total menit delay mentah, bandara hub besar (misalnya ATL atau ORD) akan otomatis terpisah hanya karena volumenya besar, bukan karena pola penyebab keterlambatannya. Dengan 14 fitur rasio (`delay_rate`, `cancel_rate`, `divert_rate`, `avg_delay_min`, serta `*_ct_share` dan `*_min_share`), bandara kecil dan besar berada pada skala proporsi yang setara.

3. **Transformasi Yeo-Johnson dan standardisasi**
   Sebaran fitur rasio keterlambatan cenderung *right-skewed* dan beberapa fitur bisa bernilai 0 (misalnya `security_ct_share` pada bandara tertentu). `PowerTransformer(method="yeo-johnson", standardize=True)` dipilih karena dapat menangani nilai nol dengan aman sekaligus meredam skewness sebelum z-score standardization, sehingga jarak antar-observasi pada K-Means dan Ward tidak didominasi oleh outlier.

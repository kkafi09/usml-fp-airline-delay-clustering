# Segmentasi Bandara AS Berdasarkan Penyebab Keterlambatan Penerbangan

Final Project **Unsupervised Machine Learning**, S1-SADA, Gasal 2026/2027, **Kelompok 7**

## Tujuan proyek

Mengelompokkan bandara kedatangan di Amerika Serikat berdasarkan **pola penyebab keterlambatan penerbangan** (maskapai, cuaca, sistem ruang udara nasional/NAS, keamanan, dan pesawat terlambat dari rute sebelumnya), lalu menentukan pendekatan clustering yang menghasilkan segmentasi paling stabil dan mudah ditafsirkan.

**Pertanyaan analisis:** Apakah bandara kedatangan di AS dapat dikelompokkan menjadi segmen dengan pola penyebab keterlambatan yang berbeda, dan pendekatan clustering mana yang memberikan segmentasi paling stabil serta mudah ditafsirkan?

- **Unit observasi:** satu bandara. Data bulanan per bandara × maskapai (2003–2020) diagregasi per bandara. Terdapat 310 bandara dengan ≥ 5.000 kedatangan dan aktif ≥ 36 bulan.
- **Fitur:** 14 rasio, yaitu tingkat keterlambatan, pembatalan, dan pengalihan, rata-rata menit keterlambatan, serta porsi jumlah dan porsi menit tiap penyebab. Fitur ditransformasi Yeo-Johnson lalu distandardisasi.
- **Pendekatan yang dibandingkan:** (A) K-Means, (B) Agglomerative Ward, (C) K-Means setelah PCA.
- **Rekomendasi:** K-Means dengan k = 4 (silhouette 0,236; Davies–Bouldin 1,40; bootstrap ARI 0,88). Empat segmen yang dihasilkan:

| Cluster | Segmen | Bandara | Contoh |
|---|---|---|---|
| 1 | Regional rentan cuaca | 154 | CVG, RIC, ORF |
| 2 | Rantai pesawat terlambat (*late aircraft*) | 89 | PHX, LAS, MDW |
| 3 | Dominan maskapai, keterlambatan rendah | 39 | HNL, SJU, OGG |
| 4 | Hub padat, kongesti ruang udara (NAS) | 28 | ATL, ORD, DFW |

Penjelasan lengkap, keterbatasan, dan pemeriksaan stabilitas ada di notebook.

## Anggota dan kontribusi

| Nama | NRP | Kontribusi |
|---|---|---|
| Muhammad Razan Thariq Aqil | 5052241025 | Menyusun kode analisis, membantu pembuatan infografis, dan membantu menyusun repositori GitHub. |
| Juan Glori | 5052241031 | Menyusun kode analisis, membantu pembuatan infografis, membantu brainstorming perencanaan project, dan membantu menyusun repositori GitHub. |
| Muhammad Kafanal Kafi | 5052241039 | Menyusun kode analisis, membantu pembuatan infografis, dan membantu menyusun repositori GitHub. |

## Sumber data

**Airline On-Time Statistics and Delay Causes** (Kaggle):
https://www.kaggle.com/datasets/anshuls235/airline-delay-causes

Data asli bersumber dari U.S. Department of Transportation, Bureau of Transportation Statistics (BTS).

- Berkas: `data/894233989_32020_056_airline_delay_causes.csv` (279.182 baris, 22 kolom, periode 2003–2020).
- Data ini adalah statistik publik pemerintah AS, teragregasi per bandara–maskapai–bulan, dan **tidak memuat data pribadi**.
- Jika berkas CSV tidak ada, unduh dari tautan Kaggle di atas, ekstrak, lalu simpan berkas CSV di folder `data/`. Notebook otomatis mencari berkas `*airline_delay_causes*.csv` di folder tersebut.

## Tautan notebook

- GitHub: https://github.com/kkafi09/usml-fp-airline-delay-clustering/blob/main/notebooks/main.ipynb

## Struktur repositori

```
.
├── data/
│   └── 894233989_32020_056_airline_delay_causes.csv   # dataset (Kaggle, sumber asli BTS)
├── notebooks/
│   └── main.ipynb          # alur lengkap: load data → kesimpulan
├── figures/                # grafik hasil notebook (PNG, untuk infografis)
├── outputs/                # label cluster per bandara & tabel evaluasi (CSV)
├── requirements.txt
└── README.md
```

## Cara menjalankan analisis

Diuji dengan Python 3.12 dan scikit-learn 1.x.

```bash
# 1. (opsional) buat lingkungan virtual
python -m venv .venv
# Windows: .venv\Scripts\activate   |   macOS/Linux: source .venv/bin/activate

# 2. pasang dependensi
pip install -r requirements.txt jupyter

# 3. jalankan notebook
jupyter notebook notebooks/main.ipynb
# atau jalankan seluruh sel tanpa antarmuka:
jupyter nbconvert --to notebook --execute --inplace notebooks/main.ipynb
```

Notebook dapat dijalankan dari root repositori maupun dari folder `notebooks/`. Grafik tersimpan ke `figures/` dan tabel hasil ke `outputs/`. Seluruh proses acak memakai `random_state = 42`, sehingga angka hasil dapat direproduksi. Waktu eksekusi sekitar 3–5 menit, sebagian besar untuk uji stabilitas bootstrap.

## Deklarasi penggunaan AI

- **Alat AI:** Claude (Anthropic), digunakan melalui Claude Code, dan ChatGPT (OpenAI) melalui Codex.
- **Tujuan penggunaan:** Sebagai asisten untuk menulis dan merapikan kode Python, menelusuri galat, menyunting teks penjelasan di notebook dan README, menyusun draf prompt tata letak infografis, serta mencari referensi tata letak infografis menggunakan Claude. Rumusan masalah, pemilihan variabel, metode yang dibandingkan, jumlah cluster, dan rekomendasi akhir diputuskan oleh tim.
- **Bagian yang dibantu:** Kode dan narasi `notebooks/main.ipynb`, penyuntingan teks `notebooks/main.ipynb` dan `README.md`, `.gitignore`, serta draf prompt dan referensi tata letak infografis.
- **Verifikasi oleh tim:** Tim menjalankan ulang seluruh notebook dari awal hingga akhir tanpa galat, memeriksa alasan setiap keputusan pra-pemrosesan (agregasi per bandara, fitur rasio, transformasi Yeo-Johnson) dan pemilihan k, serta mencocokkan angka pada infografis (silhouette, Davies–Bouldin, ARI bootstrap, ukuran dan profil cluster) dengan output notebook.

Tim bertanggung jawab atas seluruh kode, analisis, visualisasi, dan kesimpulan yang dikumpulkan.

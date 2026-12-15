# Studi Komparatif Algoritma Machine Learning untuk Klasifikasi Varietas Kacang Kering (Dry Bean)

Mini Project UTS & UAS, Machine Learning (2032TI057)
Program Studi Teknologi Informasi, Fakultas Sains dan Teknologi, UIN Ar-Raniry Banda Aceh
Dosen Pengampu: Dr. Muhammad Chaidir, S.Kom., M.Kom.
Kelompok 2, Kelas [U2/U3], Tahun 2026

## Anggota Kelompok

| No | Nama | NIM |
|----|------|-----|
| 1 | Abdul Aziz Ridha | 230705049 |
| 2 | Muhammad Hukman Fathir | 230705214 |
| 3 | Muhammad Asyraf | 230705128 |
| 4 | M. Deni Swara Ramadana | 230705066 |
| 5 | Raja Mulky Sulaiman | 230705016 |

## Deskripsi Singkat

Proyek ini membandingkan lima algoritma dari lima keluarga berbeda untuk mengklasifikasikan tujuh varietas kacang kering (Barbunya, Bombay, Cali, Dermason, Horoz, Seker, Sira) berdasarkan 16 fitur morfologi.

| Algoritma | Keluarga |
|-----------|----------|
| Logistic Regression (baseline) | Linear |
| SVM (kernel RBF) | Berbasis kernel |
| Random Forest | Ensemble bagging |
| XGBoost | Ensemble boosting |
| MLP | Jaringan saraf tiruan |

## Dataset

- **Sumber:** Dry Bean Dataset, UCI Machine Learning Repository (https://doi.org/10.24432/C50S4B), lisensi CC BY 4.0
- **Pengumpul data:** Koklu & Ozkan (2020)
- **Ukuran:** 13.611 sampel, 16 fitur numerik, 7 kelas
- **Pembersihan:** 68 baris duplikat (seluruhnya kelas Horoz) dihapus, sehingga tersisa 13.543 sampel
- **File:** `Dry_Bean_Dataset.xlsx`

## Protokol Eksperimen

- Split stratified 70/15/15 (train/validation/test) dengan `random_state = 42`, dilakukan **sebelum** pre-processing yang belajar dari data
- `StandardScaler` berada di dalam `sklearn.pipeline.Pipeline` (fit hanya pada data latih, tanpa data leakage)
- Hyperparameter tuning memakai `GridSearchCV` dengan `StratifiedKFold` 5 lipatan, metrik `f1_macro`, hanya pada data latih
- Test set (2.032 sampel) dipakai satu kali pada tahap pengujian akhir
- Metrik utama: F1-score macro
- Metrik lain: accuracy, precision, recall, F1 weighted, ROC-AUC (OVR), PR-AUC, MCC, waktu training dan inferensi, serta uji exact McNemar

## Hasil Utama (Test Set, n = 2.032)

| Model | Accuracy | F1 Macro | ROC-AUC Macro | MCC |
|-------|----------|----------|---------------|-----|
| Logistic Regression | 0,9218 | 0,9347 | 0,9943 | 0,9055 |
| **SVM (RBF)** | **0,9237** | **0,9367** | 0,9944 | **0,9078** |
| Random Forest | 0,9163 | 0,9296 | 0,9936 | 0,8988 |
| XGBoost | 0,9213 | 0,9353 | **0,9950** | 0,9048 |
| MLP | 0,9218 | 0,9334 | 0,9944 | 0,9054 |

- SVM (RBF) unggul pada F1-macro, akurasi, dan MCC. XGBoost unggul pada ROC-AUC dan PR-AUC.
- Uji exact McNemar menunjukkan tidak ada perbedaan signifikan pada seluruh 10 pasangan model (p > 0,05).
- Kesalahan terbesar berasal dari tumpang tindih kelas Dermason dan Sira.
- Logistic Regression dan MLP paling cepat pada inferensi, sehingga cocok untuk sistem berlatensi rendah.

## Struktur Repositori

```
.
├── uts_dry_bean_baseline.ipynb        # Notebook UTS: EDA, split, pre-processing, baseline
├── uas_dry_bean_experiment_v2.ipynb   # Notebook UAS: tuning, pengujian, evaluasi (output tersimpan)
├── Dry_Bean_Dataset.xlsx              # Dataset
├── requirements.txt                   # Daftar versi library
├── outputs_uas/                       # Grafik dan tabel hasil eksperimen UAS
└── README.md
```

## Lingkungan Eksperimen

- Komputer lokal Windows 11 (AMD64), Intel Core i5-13450HX (16 logical cores), RAM 12 GB, tanpa GPU
- Python 3.14.0

| Library | Versi |
|---------|-------|
| numpy | 2.5.0 |
| pandas | 3.0.4 |
| scikit-learn | 1.9.0 |
| xgboost | 3.4.1 |
| scipy | 1.18.0 |
| matplotlib | 3.11.0 |
| seaborn | 0.13.2 |
| openpyxl | 3.1.5 |

## Cara Menjalankan

1. Clone repositori ini, lalu masuk ke foldernya.
2. (Opsional) Buat virtual environment.
3. Install dependensi:
   ```bash
   pip install -r requirements.txt
   ```
4. Buka dan jalankan notebook dari atas ke bawah (Run All):
   - `uts_dry_bean_baseline.ipynb` untuk tahap UTS
   - `uas_dry_bean_experiment_v2.ipynb` untuk eksperimen lengkap UAS

Seluruh eksperimen memakai `random_state = 42` sehingga hasil dapat direproduksi.

## Referensi Utama

- Koklu, M., & Ozkan, I. A. (2020). Multiclass classification of dry beans using computer vision and machine learning techniques. *Computers and Electronics in Agriculture, 174*, 105507. https://doi.org/10.1016/j.compag.2020.105507
- Dry Bean [Dataset]. (2020). UCI Machine Learning Repository. https://doi.org/10.24432/C50S4B

Daftar pustaka lengkap ada di laporan.

## Pernyataan Penggunaan AI Generatif

Kelompok menggunakan AI generatif (Gemini dan Claude) sebagai alat bantu untuk menyempurnakan struktur notebook, menyunting bahasa akademik, meringkas literatur, dan memverifikasi konsistensi angka. Seluruh kode dijalankan langsung oleh kelompok, dan semua anggota mampu menjelaskan setiap baris kode serta isi laporan.

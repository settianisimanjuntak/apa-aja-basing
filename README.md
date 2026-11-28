# Eksperimen Klasifikasi ANN

Eksperimen membandingkan beberapa konfigurasi Artificial Neural Network (ANN) pada dua dataset klasifikasi:

- **Dry Bean** — 13.611 contoh, 16 fitur numerik, tujuh jenis kacang. Data ARFF yang dipakai ada di `DryBeanDataset/Dry_Bean_Dataset.arff`; file `.txt` di folder yang sama berisi dokumentasi dataset, bukan data.
- **CDC Diabetes Health Indicators** — 253.680 contoh, 21 fitur, target biner `Diabetes_binary` dari UCI ID 891. Data hasil fetch tersimpan di `CDCDiabetesDataset/cdc_diabetes_health_indicators.csv`; metadata dan deskripsi variabel ada di folder yang sama.

## Menjalankan notebook

Di Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\jupyter.exe notebook
```

Buka dan jalankan sel secara berurutan pada salah satu notebook:

- `dry_bean_classification.ipynb` untuk Dry Bean.
- `cdc_diabetes_classification.ipynb` untuk CDC Diabetes Health Indicators.

Masing-masing notebook memuat EDA, visualisasi distribusi kelas, pelatihan dan evaluasi ANN, serta menyimpan hasil ke folder terpisah di `ann_results/dry_bean/` atau `ann_results/cdc_diabetes/`. Notebook CDC menghitung bobot kelas dari data latih untuk menangani target yang tidak seimbang. Seed dan proporsi split dapat diubah pada sel konfigurasi notebook.

## Desain eksperimen

Data dibagi secara stratified menjadi 80% latih dan 20% uji. Standardisasi, imputasi, dan encoding dilakukan dalam pipeline yang hanya di-fit pada data latih. Tiga ANN berbasis `MLPClassifier` dibandingkan: baseline satu hidden layer, ANN dua hidden layer dengan regularisasi L2 dan early stopping, serta ANN tiga hidden layer yang lebih dalam. Seluruh model memakai ReLU dan Adam; notebook CDC menggunakan bobot kelas seimbang.

Metrik yang dicatat mencakup akurasi, balanced accuracy, macro-F1, weighted-F1, jumlah epoch, dan waktu latih. Macro-F1 dipakai sebagai metrik utama karena merangkum performa kelas secara seimbang.

## Hasil

Setelah notebook dijalankan, `ann_results/dry_bean/` dan `ann_results/cdc_diabetes/` masing-masing berisi laporan, ringkasan dataset dan distribusi kelas, metrik keseluruhan dan per kelas, confusion matrix tiap konfigurasi, serta catatan convergence warning. Hasil berasal dari satu hold-out split; gunakan cross-validation dan validasi eksternal sebelum menyimpulkan performa umum. Notebook CDC hanya untuk eksperimen, bukan diagnosis atau saran medis.
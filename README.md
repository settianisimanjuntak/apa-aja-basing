# Eksperimen Klasifikasi ANN

Eksperimen ini membandingkan beberapa konfigurasi Artificial Neural Network (ANN) untuk klasifikasi tujuh kelas pada dua dataset:

- **Dry Bean** — 13.611 contoh, 16 fitur numerik, tujuh jenis kacang. Data ARFF yang dipakai ada di `DryBeanDataset/Dry_Bean_Dataset.arff`; file `.txt` di folder yang sama berisi dokumentasi dataset, bukan data.
- **Obesity** — 2.111 contoh, 16 fitur campuran numerik/kategorikal, tujuh label `NObeyesdad`. Nama file menunjukkan data raw dan sintetik; skor tidak boleh dianggap mewakili performa pada populasi eksternal tanpa evaluasi tambahan.

## Menjalankan notebook

Di Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\jupyter.exe notebook ann_exploration.ipynb
```

Jalankan sel notebook secara berurutan untuk memuat kedua dataset. Notebook memuat EDA, visualisasi distribusi kelas, pelatihan ANN, evaluasi, dan ekspor hasil ke `ann_results/`. Seed dan proporsi split dapat diubah pada sel konfigurasi di bagian awal notebook.

## Desain eksperimen

Data dibagi secara stratified menjadi 80% latih dan 20% uji. Standardisasi fitur numerik, imputasi, dan one-hot encoding fitur kategorikal dilakukan dalam pipeline yang hanya di-fit pada bagian latih. Tiga ANN berbasis `MLPClassifier` dibandingkan: baseline satu hidden layer, ANN dua hidden layer dengan regularisasi L2 dan early stopping, serta ANN tiga hidden layer yang lebih dalam. Seluruh model memakai ReLU dan Adam.

Metrik yang dicatat mencakup akurasi, balanced accuracy, macro-F1, weighted-F1, jumlah epoch, dan waktu latih. Macro-F1 dipakai sebagai metrik utama karena merangkum performa kelas secara seimbang.

## Hasil

Setelah notebook dijalankan, `ann_results/` berisi `report.md`, ringkasan dataset dan distribusi kelas, metrik keseluruhan dan per kelas, confusion matrix tiap konfigurasi, serta catatan convergence warning. Hasil yang tercatat berasal dari satu hold-out split dan dapat berubah jika seed diubah; gunakan cross-validation sebelum menyimpulkan performa umum. Klasifikasi dataset obesity ini hanya untuk eksperimen, bukan diagnosis atau saran medis.
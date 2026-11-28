# Laporan Eksperimen Klasifikasi ANN

## Ringkasan data

| Dataset | Baris | Fitur | Numerik | Kategorikal | Kelas | Nilai kosong |
| --- | --- | --- | --- | --- | --- | --- |
| obesity | 2111 | 16 | 8 | 8 | 7 | 0 |

## Distribusi kelas

| Dataset | Kelas | Jumlah | Proporsi |
| --- | --- | --- | --- |
| obesity | Insufficient_Weight | 272 | 12.9% |
| obesity | Normal_Weight | 287 | 13.6% |
| obesity | Obesity_Type_I | 351 | 16.6% |
| obesity | Obesity_Type_II | 297 | 14.1% |
| obesity | Obesity_Type_III | 324 | 15.3% |
| obesity | Overweight_Level_I | 290 | 13.7% |
| obesity | Overweight_Level_II | 290 | 13.7% |

## Hasil pada data uji

Pemisahan stratified: 80% latih / 20% uji; random seed: 42.

| Dataset | ANN | Akurasi | Balanced acc. | Macro-F1 | Weighted-F1 | Epoch | Waktu (s) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| obesity | baseline_64 | 0.9314 | 0.9300 | 0.9298 | 0.9311 | 300 | 2.23 |
| obesity | modified_128_64 | 0.9314 | 0.9292 | 0.9297 | 0.9316 | 71 | 2.17 |
| obesity | deep_128_64_32 | 0.9527 | 0.9515 | 0.9513 | 0.9526 | 82 | 2.85 |

Metrik per kelas ada di `class_metrics.csv`; confusion matrix per model ada di `confusion_matrices/`.

## Catatan interpretasi

- Hasil berasal dari satu hold-out split, bukan cross-validation.
- Baseline mencapai batas iterasi 300 pada kedua dataset sebelum konvergen; lihat `convergence_warnings.json`.
- Nama file Obesity mengindikasikan data raw dan sintetis; skor belum diuji pada populasi eksternal dan bukan diagnosis medis.

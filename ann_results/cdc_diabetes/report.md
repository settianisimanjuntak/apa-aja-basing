# Laporan Eksperimen Klasifikasi ANN

## Ringkasan data

| Dataset | Baris | Fitur | Numerik | Kategorikal | Kelas | Nilai kosong |
| --- | --- | --- | --- | --- | --- | --- |
| cdc_diabetes | 253680 | 21 | 21 | 0 | 2 | 0 |

## Distribusi kelas

| Dataset | Kelas | Jumlah | Proporsi |
| --- | --- | --- | --- |
| cdc_diabetes | 0 | 218334 | 86.1% |
| cdc_diabetes | 1 | 35346 | 13.9% |

## Hasil pada data uji

Pemisahan stratified: 80% latih / 20% uji; random seed: 42.

| Dataset | ANN | Akurasi | Balanced acc. | Macro-F1 | Weighted-F1 | Epoch | Waktu (s) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| cdc_diabetes | baseline_64 | 0.7130 | 0.7517 | 0.6230 | 0.7559 | 16 | 8.85 |
| cdc_diabetes | modified_128_64 | 0.7174 | 0.7500 | 0.6253 | 0.7593 | 11 | 14.19 |
| cdc_diabetes | deep_128_64_32 | 0.7140 | 0.7497 | 0.6230 | 0.7566 | 14 | 27.43 |

Metrik per kelas ada di `class_metrics.csv`; confusion matrix per model ada di `confusion_matrices/`.

## Catatan interpretasi

- Hasil berasal dari satu hold-out split, bukan cross-validation.
- Bobot kelas seimbang digunakan saat pelatihan untuk mengimbangi kelas minoritas.
- Target 1 berarti prediabetes atau diabetes menurut metadata UCI; hasil model bukan diagnosis medis.

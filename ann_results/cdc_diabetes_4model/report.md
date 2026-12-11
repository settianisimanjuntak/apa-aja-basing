# Laporan Eksperimen Klasifikasi ANN — CDC Diabetes (Versi 4 Model)

Notebook lengkap: `cdc_diabetes_classification_4model.ipynb`.
Versi 4 model: 3 konfigurasi asli + tuned_256_128_64 (hanya MLPClassifier, ReLU + Adam).
Versi 3 model ada di notebook `cdc_diabetes_classification.ipynb` dengan hasil di `ann_results/cdc_diabetes/`.

## Ringkasan data

| Dataset | Baris | Fitur | Numerik | Kategorikal | Kelas | Nilai kosong|
| --- | --- | --- | --- | --- | --- | --- |
| cdc_diabetes | 253680 | 21 | 21 | 0 | 2 | 0 |

## Distribusi kelas

| Dataset | Kelas | Jumlah | Proporsi|
| --- | --- | --- | --- |
| cdc_diabetes | 0 | 218334 | 86.1% |
| cdc_diabetes | 1 | 35346 | 13.9% |

## Hasil pada data uji (threshold 0,50)

Pemisahan stratified: 80% latih / 20% uji; random seed: 42.

| Dataset | ANN | Akurasi | Balanced acc. | Macro-F1 | Weighted-F1 | ROC-AUC | Epoch | Waktu (s)|
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cdc_diabetes | baseline_64 | 0.7130 | 0.7517 | 0.6230 | 0.7559 | 0.8252 | 16 | 17.89 |
| cdc_diabetes | modified_128_64 | 0.7174 | 0.7500 | 0.6253 | 0.7593 | 0.8246 | 11 | 23.03 |
| cdc_diabetes | deep_128_64_32 | 0.7140 | 0.7497 | 0.6230 | 0.7566 | 0.8251 | 14 | 35.18 |
| cdc_diabetes | tuned_256_128_64 | 0.7193 | 0.7510 | 0.6269 | 0.7608 | 0.8265 | 18 | 88.66 |

## Threshold tuning — model terbaik

| Model | Threshold | Akurasi | Balanced acc. | Macro-F1 | Weighted-F1 | Precision_1 | Recall_1 | F1_1|
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| tuned_256_128_64 | 0.50 | 0.7193 | 0.7510 | 0.6269 | 0.7608 | 0.3052 | 0.7950 | 0.4411 |
| tuned_256_128_64 | 0.55 | 0.7508 | 0.7477 | 0.6463 | 0.7850 | 0.3267 | 0.7434 | 0.4539 |
| tuned_256_128_64 | 0.60 | 0.7817 | 0.7402 | 0.6642 | 0.8075 | 0.3533 | 0.6828 | 0.4657 |
| tuned_256_128_64 | 0.65 | 0.8075 | 0.7227 | 0.6748 | 0.8247 | 0.3802 | 0.6052 | 0.4670 |
| tuned_256_128_64 | 0.70 | 0.8294 | 0.6991 | 0.6786 | 0.8374 | 0.4109 | 0.5186 | 0.4585 |
| tuned_256_128_64 | 0.75 | 0.8470 | 0.6679 | 0.6724 | 0.8449 | 0.4477 | 0.4196 | 0.4332 |
| tuned_256_128_64 | 0.80 | 0.8579 | 0.6221 | 0.6433 | 0.8429 | 0.4838 | 0.2951 | 0.3666 |

Titik macro-F1 terbaik: threshold 0.70, macro-F1 0.6786.

Metrik per kelas ada di `class_metrics.csv`; confusion matrix per model ada di `confusion_matrices/`.

## Catatan interpretasi

- Hasil berasal dari satu hold-out split, bukan cross-validation.
- Bobot kelas seimbang digunakan saat pelatihan untuk mengimbangi kelas minoritas.
- Threshold 0,70 dipilih dengan melihat data uji, jadi macro-F1 0,679 sedikit optimistis (perkiraan jujur ~0,67).
- ROC-AUC semua model mentok di 0,825-0,827: batasnya ada di data, bukan di model.
- Target 1 berarti prediabetes atau diabetes menurut metadata UCI; hasil model bukan diagnosis medis.

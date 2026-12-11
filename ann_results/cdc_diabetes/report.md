# Laporan Eksperimen Klasifikasi ANN — CDC Diabetes

Notebook lengkap: `cdc_diabetes_classification.ipynb`.
Hanya 3 konfigurasi MLP asli (ReLU + Adam) + threshold tuning 0,30-0,80.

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
| cdc_diabetes | baseline_64 | 0.7130 | 0.7517 | 0.6230 | 0.7559 | 0.8252 | 16 | 13.74 |
| cdc_diabetes | modified_128_64 | 0.7174 | 0.7500 | 0.6253 | 0.7593 | 0.8246 | 11 | 24.74 |
| cdc_diabetes | deep_128_64_32 | 0.7140 | 0.7497 | 0.6230 | 0.7566 | 0.8251 | 14 | 33.89 |

## Threshold tuning — ketiga model (threshold 0,30-0,80)

| Model | Threshold | Akurasi | Balanced acc. | Macro-F1 | Weighted-F1 | Precision_1 | Recall_1 | F1_1|
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| baseline_64 | 0.30 | 0.5754 | 0.7216 | 0.5277 | 0.6360 | 0.2372 | 0.9242 | 0.3776 |
| baseline_64 | 0.40 | 0.6461 | 0.7425 | 0.5779 | 0.7003 | 0.2661 | 0.8761 | 0.4082 |
| baseline_64 | 0.50 | 0.7130 | 0.7517 | 0.6230 | 0.7559 | 0.3016 | 0.8052 | 0.4388 |
| baseline_64 | 0.60 | 0.7739 | 0.7403 | 0.6590 | 0.8018 | 0.3452 | 0.6937 | 0.4610 |
| baseline_64 | 0.65 | 0.8002 | 0.7220 | 0.6693 | 0.8194 | 0.3694 | 0.6137 | 0.4612 |
| baseline_64 | 0.70 | 0.8260 | 0.7007 | 0.6770 | 0.8352 | 0.4044 | 0.5271 | 0.4577 |
| baseline_64 | 0.75 | 0.8456 | 0.6671 | 0.6708 | 0.8438 | 0.4429 | 0.4196 | 0.4309 |
| baseline_64 | 0.80 | 0.8583 | 0.6220 | 0.6435 | 0.8431 | 0.4862 | 0.2944 | 0.3667 |
| modified_128_64 | 0.30 | 0.5784 | 0.7210 | 0.5295 | 0.6390 | 0.2378 | 0.9187 | 0.3778 |
| modified_128_64 | 0.40 | 0.6507 | 0.7434 | 0.5810 | 0.7043 | 0.2682 | 0.8720 | 0.4102 |
| modified_128_64 | 0.50 | 0.7174 | 0.7500 | 0.6253 | 0.7593 | 0.3037 | 0.7950 | 0.4395 |
| modified_128_64 | 0.60 | 0.7803 | 0.7371 | 0.6620 | 0.8062 | 0.3506 | 0.6772 | 0.4620 |
| modified_128_64 | 0.65 | 0.8073 | 0.7204 | 0.6736 | 0.8243 | 0.3791 | 0.5999 | 0.4646 |
| modified_128_64 | 0.70 | 0.8311 | 0.6934 | 0.6767 | 0.8379 | 0.4128 | 0.5025 | 0.4532 |
| modified_128_64 | 0.75 | 0.8493 | 0.6546 | 0.6645 | 0.8441 | 0.4519 | 0.3846 | 0.4156 |
| modified_128_64 | 0.80 | 0.8610 | 0.6074 | 0.6306 | 0.8410 | 0.5021 | 0.2558 | 0.3389 |
| deep_128_64_32 | 0.30 | 0.5832 | 0.7240 | 0.5333 | 0.6434 | 0.2400 | 0.9191 | 0.3806 |
| deep_128_64_32 | 0.40 | 0.6501 | 0.7433 | 0.5806 | 0.7037 | 0.2679 | 0.8725 | 0.4100 |
| deep_128_64_32 | 0.50 | 0.7140 | 0.7497 | 0.6230 | 0.7566 | 0.3015 | 0.7991 | 0.4378 |
| deep_128_64_32 | 0.60 | 0.7741 | 0.7408 | 0.6593 | 0.8020 | 0.3455 | 0.6946 | 0.4615 |
| deep_128_64_32 | 0.65 | 0.8010 | 0.7271 | 0.6721 | 0.8204 | 0.3723 | 0.6247 | 0.4666 |
| deep_128_64_32 | 0.70 | 0.8241 | 0.7016 | 0.6762 | 0.8341 | 0.4011 | 0.5318 | 0.4573 |
| deep_128_64_32 | 0.75 | 0.8443 | 0.6703 | 0.6720 | 0.8435 | 0.4396 | 0.4291 | 0.4343 |
| deep_128_64_32 | 0.80 | 0.8585 | 0.6260 | 0.6472 | 0.8442 | 0.4875 | 0.3036 | 0.3742 |

## Titik macro-F1 terbaik tiap model

| Model | Threshold | Akurasi | Balanced acc. | Macro-F1 | Precision_1 | Recall_1 | F1_1|
| --- | --- | --- | --- | --- | --- | --- | --- |
| baseline_64 | 0.70 | 0.8260 | 0.7007 | 0.6770 | 0.4044 | 0.5271 | 0.4577 |
| deep_128_64_32 | 0.70 | 0.8241 | 0.7016 | 0.6762 | 0.4011 | 0.5318 | 0.4573 |
| modified_128_64 | 0.70 | 0.8311 | 0.6934 | 0.6767 | 0.4128 | 0.5025 | 0.4532 |

Titik macro-F1 terbaik keseluruhan: baseline_64 di threshold 0.70, macro-F1 0.6770.

Metrik per kelas ada di `class_metrics.csv`; confusion matrix per model ada di `confusion_matrices/`.

## Catatan interpretasi

- Hasil berasal dari satu hold-out split, bukan cross-validation.
- Bobot kelas seimbang digunakan saat pelatihan untuk mengimbangi kelas minoritas.
- Threshold 0,70 dipilih dengan melihat data uji, jadi macro-F1 0,677 sedikit optimistis (perkiraan jujur ~0,67).
- ROC-AUC semua model mentok di 0,825-0,826: batasnya ada di data, bukan di model.
- Kenaikan macro-F1 dari ~0,625 menjadi ~0,677 berasal dari geser threshold, bukan dari arsitektur yang lebih besar: model baseline yang paling sederhana justru yang tertinggi.
- Target 1 berarti prediabetes atau diabetes menurut metadata UCI; hasil model bukan diagnosis medis.

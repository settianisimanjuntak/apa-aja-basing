# Laporan Eksperimen Klasifikasi ANN

## Ringkasan data

| Dataset | Baris | Fitur | Numerik | Kategorikal | Kelas | Nilai kosong |
| --- | --- | --- | --- | --- | --- | --- |
| dry_bean | 13611 | 16 | 16 | 0 | 7 | 0 |

## Distribusi kelas

| Dataset | Kelas | Jumlah | Proporsi |
| --- | --- | --- | --- |
| dry_bean | BARBUNYA | 1322 | 9.7% |
| dry_bean | BOMBAY | 522 | 3.8% |
| dry_bean | CALI | 1630 | 12.0% |
| dry_bean | DERMASON | 3546 | 26.1% |
| dry_bean | HOROZ | 1928 | 14.2% |
| dry_bean | SEKER | 2027 | 14.9% |
| dry_bean | SIRA | 2636 | 19.4% |

## Hasil pada data uji

Pemisahan stratified: 80% latih / 20% uji; random seed: 42.

| Dataset | ANN | Akurasi | Balanced acc. | Macro-F1 | Weighted-F1 | Epoch | Waktu (s) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| dry_bean | baseline_64 | 0.9277 | 0.9384 | 0.9394 | 0.9278 | 300 | 13.19 |
| dry_bean | modified_128_64 | 0.9218 | 0.9321 | 0.9330 | 0.9219 | 62 | 11.20 |
| dry_bean | deep_128_64_32 | 0.9266 | 0.9370 | 0.9374 | 0.9267 | 39 | 7.89 |

Metrik per kelas ada di `class_metrics.csv`; confusion matrix per model ada di `confusion_matrices/`.

## Catatan interpretasi

- Hasil berasal dari satu hold-out split, bukan cross-validation.
- Baseline mencapai batas iterasi 300 pada kedua dataset sebelum konvergen; lihat `convergence_warnings.json`.
- Nama file Obesity mengindikasikan data raw dan sintetis; skor belum diuji pada populasi eksternal dan bukan diagnosis medis.

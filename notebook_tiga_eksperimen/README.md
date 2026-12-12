# Tiga Eksperimen CDC Diabetes — Notebook Terpisah

Folder ini berisi tiga notebook terpisah untuk tiga eksperimen CDC Diabetes
Health Indicators (UCI ID 891) kelompok **apa aja basing**. Semuanya memakai
ANN berupa `MLPClassifier` saja (MLP-only), data yang sama (253.680 baris,
21 fitur, target `Diabetes_binary`), split stratified 80% latih / 20% uji,
SEED 42, ReLU + Adam, `sample_weight` balanced, dan `StandardScaler` yang
hanya di-fit pada data latih. Yang berbeda hanyalah jumlah model dan
perlakuan threshold-nya.

## Beda ketiga eksperimen

| | Eksperimen 1 — Awal | Eksperimen 2 — 4 Model | Eksperimen 3 — 3 Model + Threshold Tuning |
|---|---|---|---|
| File notebook | `eksperimen_1_awal_3model_threshold_050.ipynb` | `eksperimen_2_4model.ipynb` | `eksperimen_3_3model_threshold_tuning.ipynb` |
| Model | 3 model asli: `baseline_64`, `modified_128_64`, `deep_128_64_32` | 3 model asli **+** `tuned_256_128_64` | 3 model asli: `baseline_64`, `modified_128_64`, `deep_128_64_32` |
| Threshold | Hanya 0,50 (bawaan), tanpa threshold tuning | Threshold tuning (model tuned digeser) | Threshold digeser 0,30–0,80 untuk ketiga model |
| Hasil terbaik | `modified_128_64`, macro-F1 **0,6253** di threshold 0,50 | `tuned_256_128_64`, macro-F1 **0,6269** di 0,50 naik jadi **0,6786** di 0,70 | `baseline_64`, macro-F1 **0,6770** di threshold 0,70 |
| Dipakai di laporan? | Tidak, ini titik awalnya | Tidak, ini eksplorasi lanjutan | **Ya, ini yang dipakai di laporan UAS AI** |
| Sumber | Notebook asli commit `b1172be` | `cdc_diabetes_classification_4model.ipynb`, commit `e44d1f1` | `cdc_diabetes_classification.ipynb`, commit `9118228` |
| Folder hasil run | `hasil_eksperimen_1_awal/` | `hasil_eksperimen_2_4model/` | `hasil_eksperimen_3_3model_threshold_tuning/` |

Hasil lengkap tiap eksperimen:

- **Eksperimen 1 (threshold 0,50):** baseline macro-F1 0,6230,
  modified 0,6253 (terbaik), deep 0,6230.
- **Eksperimen 2 (4 model):** model tuned macro-F1 0,6269 di threshold 0,50,
  naik jadi 0,6786 di threshold 0,70. Kenaikan dari model yang lebih besar
  hanya sekitar 0,002; kenaikan besarnya datang dari menggeser threshold.
- **Eksperimen 3 (3 model + threshold tuning):** di threshold 0,70,
  baseline macro-F1 0,6770 (terbaik), modified 0,6767, deep 0,6762.
  Hampir sama dengan eksperimen 2, tanpa perlu model yang lebih rumit.

## Cara menjalankan

Jalankan tiap notebook dari folder ini (`notebook_tiga_eksperimen/` di dalam
repo), sel berurutan dari atas ke bawah. Dataset tidak disalin ke folder ini;
notebook mengambilnya dari folder dataset di root repo,
`../CDCDiabetesDataset/`. Hasil run tiap notebook disimpan ke folder
`hasil_eksperimen_*/` masing-masing di folder ini, jadi tidak menimpa
`ann_results/` yang sudah ada di repo.

Catatan: notebook di folder ini hanya diubah pada banner penjelasan
di sel paling atas, pencarian path dataset, dan folder output hasil.
Isi eksperimen, konfigurasi model, dan angkanya tidak diubah.
Notebook CDC lama di root repo (`cdc_diabetes_classification.ipynb` dan
`cdc_diabetes_classification_4model.ipynb`) sudah dihapus dan digantikan
oleh ketiga notebook di folder ini; `dry_bean_classification.ipynb` tetap
ada di root repo.

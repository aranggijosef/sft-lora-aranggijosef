# SFT + LoRA: Fine-Tuning Qwen2.5-0.5B pada Bahasa Gorontalo

## Model

- **Base:** `Qwen/Qwen2.5-0.5B` (494M parameter)
- **Instruct:** `Qwen/Qwen2.5-0.5B-Instruct` (sebagai perbandingan)

Qwen2.5-0.5B dipilih karena arsitekturnya modern dan ukurannya cukup kecil untuk dijalankan di Google Colab (T4) maupun GPU laptop tanpa kuantisasi. Instruct model diikutsertakan sebagai eksperimen tambahan untuk melihat dampak SFT+LoRA pada model yang sudah melalui post-training alignment dengan dataset berupa instruksi.

## Dataset

`indonlp/cendol_collection_v2` subset `wikipedia_gor`, 62K instruksi bahasa Gorontalo.
2000 sampel diambil secara acak (seed=42), dibagi 1800 training dan 200 validation. 5 sampel terpisah (diluar 2000) untuk evaluasi kualitatif.

Bahasa Gorontalo dipilih karena merupakan bahasa daerah dengan sumber daya rendah yang jarang ditemukan dalam data pre-training model, sehingga cocok untuk menguji kemampuan SFT+LoRA mengajarkan pola bahasa baru.

Format instruksi dari dataset sudah bervariasi:
- "X itu apa sih? Jelaskan dalam bahasa gorontalo ya"
- "Jelasin soal X dalam bahasa gorontalo dong"
- "Coba ceritain soal X dalam bahasa gorontalo"
- "Tolong jelaskan mengenai X dalam bahasa gorontalo"
- "Kamu bisa jelasin ke aku soal X dalam bahasa gorontalo?"

## Konfigurasi LoRA

| Parameter | Nilai |
|---|---|
| Rank (r) | 8 |
| Alpha | 16 |
| Dropout | 0.05 |
| Target modules | q/k/v/o/gate/up/down_proj (7 layer) |
| Trainable params | 4,399,104 / 498,431,872 (0.88%) |
| Ukuran adapter | ~17MB |

## Konfigurasi Training

| Parameter | Nilai |
|---|---|
| Epochs | 3 |
| Batch size | 1 |
| Gradient accumulation | 8 (effective batch = 8) |
| Learning rate | 2e-4 |
| FP16 | Ya |
| Max sequence length | 512 |
| Gradient checkpointing | Ya |

## Hasil Training

**Base (0.5B)**

| Epoch | Train Loss | Eval Loss |
|---|---|---|
| 1 | 1.268 | 1.226 |
| 2 | 1.000 | 1.163 |
| 3 | 1.127 | 1.147 |

**Instruct (0.5B)**

| Epoch | Train Loss | Eval Loss |
|---|---|---|
| 1 | 0.761 | 0.739 |
| 2 | 0.490 | 0.685 |
| 3 | 0.633 | 0.670 |

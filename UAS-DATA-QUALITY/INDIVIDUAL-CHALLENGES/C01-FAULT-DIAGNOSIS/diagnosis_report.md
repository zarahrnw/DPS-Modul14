# CHALLENGE OBSERVATION & EXECUTION LOG — C01 (FAULT DIAGNOSIS)

- **Student ID (NIM):** `3324600027` (`Zarah Berliana Erinawati`)
- **Group ID:** `GRP-06` | **Member Slot:** `M4`
- **Challenge ID:** `C01`
- **Dataset ID:** `DS-GRP-06` (`500` record, canonical SHA-256: `8ad1bc9822c99614f1385cd2797dfb633ac3ab2c39569d1ae66bbee3ff30ac42`)
- **Tanggal & Waktu Eksekusi (UTC):** `2026-12-15T00:24:40Z` (`E1`) & `2026-12-15T00:25:03Z` (`E3`)
- **Infrastruktur Lokal:** `CampusFlow local copy (Docker / Python 3.12.10, validation mode)`

---

## 1. Kondisi Awal & Perintah yang Dijalankan
Folder kerja C01 dibersihkan terlebih dahulu agar hanya berisi hasil eksekusi `M4`, kemudian dijalankan `1` repetisi (`run_01`) untuk skenario `E1` dan `E3` menggunakan `--member-id M4` secara terisolasi:

```powershell
python -m experiments.run_experiment --group-id GRP-06 --dataset-path "UAS-DATA-QUALITY\01-ENVIRONMENT\generated\GRP-06\GRP-06_DS-GRP-06.csv" --scenario E1 --repetitions 1 --mode validation --output-root "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C01-FAULT-DIAGNOSIS\work" --member-id M4

python -m experiments.run_experiment --group-id GRP-06 --dataset-path "UAS-DATA-QUALITY\01-ENVIRONMENT\generated\GRP-06\GRP-06_DS-GRP-06.csv" --scenario E3 --repetitions 1 --mode validation --output-root "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C01-FAULT-DIAGNOSIS\work" --member-id M4 --resume

python -c "import json; from pathlib import Path; [print(s, json.loads(Path(f'UAS-DATA-QUALITY/INDIVIDUAL-CHALLENGES/C01-FAULT-DIAGNOSIS/work/GRP-06/{s}/run_01/experiment_result.json').read_text())['ground_truth_comparison']['record_level_evaluation']['metrics']) for s in ('SCN-E1-ACC','SCN-E3-CONS')]"
```

---

## 2. Expected vs Actual Result
- **Expected:**
  - `SCN-E1-ACC run_01`: `BatchValidator` mengkarantina fault sintaks/aritmetika (`recall` sekitar `~0.55–0.68`) namun meloloskan fault semantik katalog ke `valid_output.json`.
  - `SCN-E3-CONS run_01`: menghasilkan `quarantine = 0` (`recall = 0.0`, `FN = 75`) karena validator baris-tunggal tidak mengecek duplikasi atau konflik relasional lintas-record.
- **Actual:**

| Skenario | Batch ID | Injected Fault | Valid | Quarantine | Quarantine Rate | TP | FP | TN | FN | Precision | Recall | F1-Score | Accuracy |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `SCN-E1-ACC` (`run_01`) | `BATCH-GRP-06-SCN-E1-ACC-R01` | 75 | 453 | 47 | 9.4% | 47 | 0 | 425 | 28 | 1.0 | 0.6267 | 0.7705 | 0.944 |
| `SCN-E3-CONS` (`run_01`) | `BATCH-GRP-06-SCN-E3-CONS-R01` | 75 | 500 | 0 | 0.0% | 0 | 0 | 425 | 75 | N/A | 0.0 | N/A | 0.85 |

---

## 3. Penjelasan Singkat & Diagnosis
1. **Analisis E1 — Accuracy (`TP = 47`, `FN = 28`, `Recall = 0.6267`):**
   - Komponen yang terlibat adalah `BatchValidator` (validasi schema Pydantic per-record) dan quarantine writer.
   - Sebanyak `47` fault berhasil ditangkap ke `quarantine_output.json` (`Precision = 1.0`, `FP = 0`) karena melanggar aturan aritmetika/tipe/enum pada satu baris. Contoh payload quarantine pada `TXN-20261127-D338Y`:
     ```json
     {
       "transaction_id": "TXN-20261127-D338Y",
       "quantity": 1,
       "unit_price": 10000.0,
       "total_amount": 22500.0,
       "error": "Value error, total_amount (22500.0) does not match quantity (1) * unit_price (10000.0) = 10000.0"
     }
     ```
   - Sebanyak `28` fault lolos (`FN = 28`) karena berupa kesalahan semantik seperti `E1_SEMANTIC_UNKNOWN_ITEM` (mis. `TXN-20261127-W0OE8`) dan `E1_SEMANTIC_PRICE_MISMATCH` (mis. `TXN-20261127-KJSIF`). Secara tipe dan aritmetika lokal barisnya sah, tetapi tidak sesuai katalog menu/harga. Jika diteruskan ke layer Bronze/Silver/Gold, data salah harga atau item fiktif ikut teragregasi ke laporan penjualan.

2. **Analisis E3 — Consistency (`TP = 0`, `FN = 75`, `Recall = 0.0`):**
   - Seluruh `75` fault E3 (`E3_DUPLICATE_CONFLICT`, `E3_STALL_NAME_MISMATCH`, `E3_STUDENT_MAJOR_MISMATCH`, `E3_MENU_STALL_MISMATCH`) lolos ke `valid_output.json` (`quarantine = 0`).
   - Penyebabnya, `BatchValidator` mengevaluasi record secara terisolasi per baris, sehingga konflik lintas-record (seperti duplikasi `transaction_id` `TXN-20261127-3G1SD` atau ketidaksesuaian relasi stan–menu dan mahasiswa–jurusan) tidak terdeteksi.
   - Konsekuensi hilirnya adalah potensi double-counting transaksi, distorsi metrik pendapatan per stan/jurusan di tabel Gold, serta penurunan integritas relasional di warehouse. Perbaikannya perlu validasi tingkat-dataset (uniqueness check + lookup tabel referensi) tanpa mengubah kode validator inti selama eksperimen.

---

## 4. Referensi Bukti & Checksum
- **Log & Artifact Path:**
  - `work/GRP-06/SCN-E1-ACC/run_01/execution_log.txt`
  - `work/GRP-06/SCN-E1-ACC/run_01/quarantine_output.json`
  - `work/GRP-06/SCN-E1-ACC/run_01/experiment_result.json`
  - `work/GRP-06/SCN-E3-CONS/run_01/execution_log.txt`
  - `work/GRP-06/SCN-E3-CONS/run_01/experiment_result.json`
  - `work/GRP-06/SCN-E3-CONS/run_01/valid_output.json`
  - `work/GRP-06/experiment_summary.csv`
- **Dataset Canonical SHA-256:** `8ad1bc9822c99614f1385cd2797dfb633ac3ab2c39569d1ae66bbee3ff30ac42`
- **Screenshot Evidence:**
  - ![C01 E1](screenshoot_C01/evidence_c01_e1.png)
  - ![C01 E3](screenshoot_C01/evidence_c01_e3.png)
  - ![C01 Metrics](screenshoot_C01/evidence_c01_metrics.png)

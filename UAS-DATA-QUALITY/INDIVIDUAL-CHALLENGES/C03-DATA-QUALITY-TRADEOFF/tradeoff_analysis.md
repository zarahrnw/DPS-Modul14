# CHALLENGE OBSERVATION & EXECUTION LOG — C03 (DATA QUALITY TRADE-OFF)

- **Student ID (NIM):** `3324600027` (`Zarah Berliana Erinawati`)
- **Group ID:** `GRP-06` | **Member Slot:** `M4`
- **Challenge ID:** `C03`
- **Dataset ID:** `DS-GRP-06` (`500` record, canonical SHA-256: `8ad1bc9822c99614f1385cd2797dfb633ac3ab2c39569d1ae66bbee3ff30ac42`)
- **Tanggal & Waktu Eksekusi (UTC):** `2026-12-15T01:09:20Z` (`E2`) & `2026-12-15T01:09:37Z`–`01:09:38Z` (`E4`)
- **Infrastruktur Lokal:** `CampusFlow local copy (Python 3.12.10, validation mode, gate threshold = 10%)`

---

## 1. Kondisi Awal & Perintah yang Dijalankan
Folder kerja C03 dibersihkan terlebih dahulu agar berisi hasil eksekusi `M4`, kemudian dijalankan `5` repetisi untuk skenario `E2` (Completeness) dan `5` repetisi untuk `E4` (Timeliness) dengan threshold produksi `max_error_rate_percent = 10%` tetap tidak diubah:

```powershell
python -m experiments.run_experiment --group-id GRP-06 --dataset-path "UAS-DATA-QUALITY\01-ENVIRONMENT\generated\GRP-06\GRP-06_DS-GRP-06.csv" --scenario E2 --repetitions 5 --mode validation --output-root "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C03-DATA-QUALITY-TRADEOFF\work" --member-id M4

python -m experiments.run_experiment --group-id GRP-06 --dataset-path "UAS-DATA-QUALITY\01-ENVIRONMENT\generated\GRP-06\GRP-06_DS-GRP-06.csv" --scenario E4 --repetitions 5 --mode validation --output-root "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C03-DATA-QUALITY-TRADEOFF\work" --member-id M4 --resume

python -c "import csv; [print(r['scenario_id'], 'r'+r['run_number'], 'valid='+r['valid_records'], 'quar='+r['invalid_records'], 'qrate='+r['quarantine_rate_percent']+'%', 'gate10=' + ('INVALID_REJECT' if float(r['quarantine_rate_percent'])>10.0 else 'VALID_PASS'), 'comp='+r['completeness_rate']) for r in csv.DictReader(open('UAS-DATA-QUALITY/INDIVIDUAL-CHALLENGES/C03-DATA-QUALITY-TRADEOFF/work/GRP-06/experiment_summary.csv'))]"
```

---

## 2. Expected vs Actual Result
- **Expected:** Variasi proporsi *omission* vs *missing value* pada `E2` menyebabkan sebagian run melewati threshold `10%` (`INVALID_REJECT`) dan sebagian lolos (`VALID_PASS`), sedangkan `E4` menghasilkan `quarantine_rate = 0%` (`VALID_PASS`) meskipun membawa pelanggaran SLA timeliness.
- **Actual:**

### Hasil E2 — Completeness (`SCN-E2-COMP`, target fault `15%`)
| Run | Input (Observed) | Omission | Valid | Quarantine | Quarantine Rate | Completeness Rate | Branch Gate 10% |
|---:|---:|---:|---:|---:|---:|---:|---|
| `run_01` | 476 | 24 | 425 | 51 | 10.7143% | 0.952 | `INVALID_REJECT` |
| `run_02` | 480 | 20 | 425 | 55 | 11.4583% | 0.960 | `INVALID_REJECT` |
| `run_03` | 477 | 23 | 425 | 52 | 10.9015% | 0.954 | `INVALID_REJECT` |
| `run_04` | 472 | 28 | 425 | 47 | 9.9576% | 0.944 | `VALID_PASS` |
| `run_05` | 475 | 25 | 425 | 50 | 10.5263% | 0.950 | `INVALID_REJECT` |

### Hasil E4 — Timeliness (`SCN-E4-TIME`, target fault `15%`)
| Run | Input (Observed) | Omission | Valid | Quarantine | Quarantine Rate | Completeness Rate | Branch Gate 10% |
|---:|---:|---:|---:|---:|---:|---:|---|
| `run_01` | 500 | 0 | 500 | 0 | 0.0000% | 1.0 | `VALID_PASS` |
| `run_02` | 500 | 0 | 500 | 0 | 0.0000% | 1.0 | `VALID_PASS` |
| `run_03` | 500 | 0 | 500 | 0 | 0.0000% | 1.0 | `VALID_PASS` |
| `run_04` | 500 | 0 | 500 | 0 | 0.0000% | 1.0 | `VALID_PASS` |
| `run_05` | 500 | 0 | 500 | 0 | 0.0000% | 1.0 | `VALID_PASS` |

*(Catatan: pada `E4`, nilai `precision` dan `f1_score` di `experiment_summary.csv` berstatus `N/A` karena `TP = 0` dan `FP = 0`, sehingga tidak diubah menjadi `0`.)*

---

## 3. Penjelasan Singkat & Analisis Trade-off
1. **Mengapa `E2 run_04` lolos gate 10% sedangkan `run_01..03, 05` ditolak:**
   - Pada `E2`, total fault `15%` terbagi menjadi *record omission* (baris tidak hadir di input) dan *missing value/field* (mis. `student_id: ""` pada `TXN-20261127-1EV0V` yang ditolak `BatchValidator`).
   - Pada `run_04`, jumlah omission lebih tinggi (`28` record hilang, `observed = 472`), sehingga fault yang masuk dan terdeteksi sebagai quarantine hanya `47` record (`9.9576% <= 10%` → `VALID_PASS`) meskipun `completeness_rate` justru paling rendah (`0.944`). Sebaliknya `run_01, 02, 03, 05` memiliki `quarantine_rate > 10%` (`10.5263%–11.4583%`) sehingga ditolak gate (`INVALID_REJECT`).
2. **Mengapa `E4` `quarantine_rate = 0%` tidak berarti aman:**
   - Di `E4 run_01`, `timeliness_summary` mencatat `sla_breach_count = 75` (`25` `future_event_violation` + `50` `simulated_delayed_arrival_violation` melewati SLA `86400s`), namun `quarantine = 0` (`FN = 75`, `Recall = 0.0`). `BatchValidator` hanya memeriksa format timestamp ISO-8601, bukan kepatuhan SLA bisnis.
3. **Konsekuensi threshold terlalu ketat vs terlalu longgar:**
   - Threshold terlalu ketat (mis. `2%`) memicu *false rejection* tinggi: batch yang sebagian besar record-nya bersih (`425` record valid) ikut ditahan/dibatalkan sehingga laporan tertunda.
   - Threshold terlalu longgar (mis. `25%`) memicu *false pass*: terlalu banyak record bermasalah atau omission lolos ke tabel analitik tanpa eskalasi. Gate `10%` harus dipadukan dengan rekonsiliasi jumlah record (`completeness_rate`) dan pemeriksaan SLA/watermark terpisah.

---

## 4. Referensi Bukti & Checksum
- **Log & Artifact Path:**
  - `work/GRP-06/experiment_summary.csv`
  - `work/GRP-06/group_execution_summary.json`
  - `work/GRP-06/SCN-E2-COMP/run_01/valid_output.json`
  - `work/GRP-06/SCN-E2-COMP/run_01/quarantine_output.json`
  - `work/GRP-06/SCN-E2-COMP/run_04/experiment_result.json`
  - `work/GRP-06/SCN-E4-TIME/run_01/experiment_result.json`
- **Dataset Canonical SHA-256:** `8ad1bc9822c99614f1385cd2797dfb633ac3ab2c39569d1ae66bbee3ff30ac42`
- **Screenshot Evidence:**
  - ![C03 E2](screenshoot_C03/c03_e2.png)
  - ![C03 E4](screenshoot_C03/c03_e4.png)
  - ![C03 Threshold Tradeoff](screenshoot_C03/c03_threshold_tradeoff.png)

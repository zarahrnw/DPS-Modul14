# CHALLENGE OBSERVATION & EXECUTION LOG — C02 (PIPELINE RECOVERY)

- **Student ID (NIM):** `3324600027` (`Zarah Berliana Erinawati`)
- **Group ID:** `GRP-06` | **Member Slot:** `M4`
- **Challenge ID:** `C02`
- **Dataset ID:** `DS-GRP-06` (`500` record, canonical SHA-256: `8ad1bc9822c99614f1385cd2797dfb633ac3ab2c39569d1ae66bbee3ff30ac42`)
- **Tanggal & Waktu Eksekusi (UTC):** `2026-12-15T00:34:09Z` (preflight) s.d. `2026-12-15T00:37:03Z` (recovery `run_04`)
- **Infrastruktur Lokal:** `CampusFlow local copy (Docker 13 containers active, Python 3.12.10)`

---

## 1. Kondisi Awal & Perintah yang Dijalankan
Stack Docker CampusFlow dipastikan aktif dan sehat (`ACTIVE_CONTAINERS=13`, `Airflow API = HEALTHY`, `dbt = READY`, `warehouse_exp_db = READY`), lalu disimulasikan gangguan non-destruktif pada `run_04` dengan menghapus hanya `run_04/run_manifest.json` di folder terisolasi C02 sebelum menjalankan `--resume`:

```powershell
powershell -ExecutionPolicy Bypass -File "UAS-DATA-QUALITY\scripts\uas-preflight.ps1" -CheckDocker -StudentUasRoot "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C02-PIPELINE-RECOVERY\preflight_before"

python -m experiments.run_experiment --group-id GRP-06 --dataset-path "UAS-DATA-QUALITY\01-ENVIRONMENT\generated\GRP-06\GRP-06_DS-GRP-06.csv" --scenario E0 --repetitions 5 --mode validation --output-root "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C02-PIPELINE-RECOVERY\work" --member-id M4

Remove-Item "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C02-PIPELINE-RECOVERY\work\GRP-06\SCN-E0-BASE\run_04\run_manifest.json" -Force

python -m experiments.run_experiment --group-id GRP-06 --dataset-path "UAS-DATA-QUALITY\01-ENVIRONMENT\generated\GRP-06\GRP-06_DS-GRP-06.csv" --scenario E0 --repetitions 5 --mode validation --output-root "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C02-PIPELINE-RECOVERY\work" --member-id M4 --resume

docker compose exec -T postgres psql -U warehouse_user -d warehouse_db -t -A -c "SELECT COUNT(*) FROM gold.fct_canteen_transactions;"
```

---

## 2. Expected vs Actual Result
- **Expected:** Preflight pasca-inspeksi melapor `ACTIVE_CONTAINERS=13`, Airflow API sehat, `--resume` melewati `run_01, run_02, run_03, run_05` (`SKIPPED_ALREADY_COMPLETED`) dan memulihkan tepat `run_04` (`COMPLETED`), serta `warehouse_db` tidak tercemar oleh uji recovery.
- **Actual:**
  - **Pre-Recovery Preflight (`2026-12-15T00:34:09Z`):** `status = PASS`, `onboarding_classification = READY`, `docker_status = ACTIVE_CONTAINERS=13`, `airflow_api_status = HEALTHY`, `dbt_runtime_status = READY`, `experiment_db_status = READY (warehouse_exp_db)`.
  - **Post-Resume Status (`work/GRP-06/group_execution_summary.json`):**

| Run | Batch ID | Status di `group_execution_summary.json` | Waktu Selesai (UTC) | Valid / Invalid |
|---:|---|---|---|---:|
| `run_01` | `BATCH-GRP-06-SCN-E0-BASE-R01` | `SKIPPED_ALREADY_COMPLETED` | `2026-12-15T00:34:24Z` | 500 / 0 |
| `run_02` | `BATCH-GRP-06-SCN-E0-BASE-R02` | `SKIPPED_ALREADY_COMPLETED` | `2026-12-15T00:34:24Z` | 500 / 0 |
| `run_03` | `BATCH-GRP-06-SCN-E0-BASE-R03` | `SKIPPED_ALREADY_COMPLETED` | `2026-12-15T00:34:25Z` | 500 / 0 |
| `run_04` | `BATCH-GRP-06-SCN-E0-BASE-R04` | `COMPLETED` | `2026-12-15T00:37:03Z` | 500 / 0 |
| `run_05` | `BATCH-GRP-06-SCN-E0-BASE-R05` | `SKIPPED_ALREADY_COMPLETED` | `2026-12-15T00:34:25Z` | 500 / 0 |

  - **Ringkasan Eksekusi:** `planned_runs = 5`, `completed_runs = 5`, `failed_runs_count = 0`, `overall_status = COMPLETED`, `dataset_immutability_verified = true`.
  - **Verifikasi `warehouse_db` (`gold.fct_canteen_transactions`):** tetap **`336` baris** (tidak berubah oleh eksekusi recovery C02).

---

## 3. Penjelasan Singkat & Diagnosis
- Mekanisme `--resume` memeriksa keberadaan `run_manifest.json` di tiap direktori run. Karena `run_01`, `run_02`, `run_03`, dan `run_05` sudah memiliki manifest lengkap dari eksekusi awal (`00:34:24Z–00:34:25Z`), keempatnya dilewati (`SKIPPED_ALREADY_COMPLETED`) tanpa di-overwrite.
- Hanya `run_04` yang manifest-nya dihapus dieksekusi ulang pada `00:37:03Z` hingga berstatus `COMPLETED`. Pendekatan ini jauh lebih aman dan hemat waktu daripada `-Force` yang menimpa seluruh run sukses.
- Proses recovery dijalankan di direktori terisolasi `INDIVIDUAL-CHALLENGES\C02-PIPELINE-RECOVERY\work` tanpa `docker compose down -v`, sehingga volume PostgreSQL, Dataset A/B, dan `warehouse_db` tetap utuh.

---

## 4. Referensi Bukti & Checksum
- **Log & Artifact Path:**
  - `preflight_before/01-ENVIRONMENT/preflight_GRP-06.json`
  - `work/GRP-06/group_execution_summary.json`
  - `work/GRP-06/experiment_summary.csv`
  - `work/GRP-06/SCN-E0-BASE/run_04/execution_log.txt`
  - `work/GRP-06/SCN-E0-BASE/run_04/run_manifest.json`
- **Dataset Canonical SHA-256:** `8ad1bc9822c99614f1385cd2797dfb633ac3ab2c39569d1ae66bbee3ff30ac42`
- **Screenshot Evidence:**
  - ![C02 Pre-Recovery](screenshoot_C02/c02_pre_recovery.png)
  - ![C02 Resume](screenshoot_C02/c02_resume.png)
  - ![C02 Warehouse](screenshoot_C02/c02_warehouse.png)

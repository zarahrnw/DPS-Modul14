# INDIVIDUAL CHALLENGE SUMMARY — `3324600027 (Zarah Berliana Erinawati)`

- **Group ID:** `GRP-06` | **Member Role:** `M4`
- **Tanggal Penyelesaian:** `2026-12-15`
- **Status Kesiapan Random Demonstration:** `SIAP UNTUK SEMUA C01–C04`

---

## Ringkasan Pelaksanaan C01–C04 (Infrastruktur Lokal Sendiri)

| Challenge | Judul | Status Eksekusi | Path Bukti Utama | Temuan Kunci & Checksum / Angka Aktual |
| :---: | :--- | :---: | :--- | :--- |
| **C01** | Fault Diagnosis | `DONE` | `C01-FAULT-DIAGNOSIS/diagnosis_report.md` & `C01-FAULT-DIAGNOSIS/work/GRP-06/` | `E1` (`TP=47`, `FN=28`, `Recall=0.6267`, `Precision=1.0`, `quarantine=9.4%`); `E3` (`TP=0`, `FN=75`, `Recall=0.0`, `quarantine=0%`) |
| **C02** | Pipeline Recovery | `DONE` | `C02-PIPELINE-RECOVERY/recovery_log.md` & `C02-PIPELINE-RECOVERY/work/GRP-06/group_execution_summary.json` | Preflight `READY` (`13` container, `dbt=READY`, `warehouse_exp_db=READY`); `--resume` memulihkan `run_04` (`COMPLETED`) & skip `run_01..03,05`; `warehouse_db=336` baris utuh |
| **C03** | Data Quality Trade-off | `DONE` | `C03-DATA-QUALITY-TRADEOFF/tradeoff_analysis.md` & `C03-DATA-QUALITY-TRADEOFF/work/GRP-06/` | `E2`: 4 run `INVALID_REJECT` (`10.5263%–11.4583%`) & `run_04` `VALID_PASS` (`9.9576%`, `completeness=0.944`); `E4`: 5 run `VALID_PASS` (`0%` quarantine, `75` SLA breach) |
| **C04** | Reproducibility | `DONE` | `C04-REPRODUCIBILITY/reproducibility_report.md` & `C04-REPRODUCIBILITY/run_seed*` | `run_seedA_1` & `run_seedA_2` (`seed=202601`) canonical SHA-256 identik `8ad1bc9822c99614f1385cd2797dfb633ac3ab2c39569d1ae66bbee3ff30ac42`; `run_seedB` (`202701`) `09b07ca52d66f5829f693d31745367dde1811b1cf34ce8f91eb43d07324c5119` |

---

## Refleksi Teknis Singkat per Challenge
1. **C01 (Fault Diagnosis):** `BatchValidator` berhasil mengkarantina 47 fault sintaks/aritmetika/enum pada `E1` dengan presisi 1.0 (`TXN-20261127-D338Y`), namun 28 fault semantik katalog (`E1_SEMANTIC_UNKNOWN_ITEM`, `E1_SEMANTIC_PRICE_MISMATCH`) serta seluruh 75 fault lintas-record `E3` (`FN=75`) lolos ke output valid karena validasi masih bekerja per baris tunggal.
2. **C02 (Pipeline Recovery):** Preflight `-CheckDocker` memastikan 13 container, Airflow API, `dbt`, dan `warehouse_exp_db` berstatus `READY`, lalu eksekusi `--resume` di folder terisolasi memulihkan tepat `run_04` yang kehilangan `run_manifest.json` sambil melewati 4 run sukses (`SKIPPED_ALREADY_COMPLETED`) tanpa mengubah isi `warehouse_db` (`336` baris).
3. **C03 (Data Quality Trade-off):** Variasi proporsi *omission* vs *missing value* pada `E2` membuat `run_04` lolos gate 10% (`9.9576%`, `VALID_PASS`) meski kelengkapannya paling rendah (`0.944`), sedangkan `E4` selalu `VALID_PASS` (`0%` quarantine) walau 75 record melanggar SLA 24 jam — sehingga gate quarantine rate tidak cukup tanpa rekonsiliasi count dan kontrol SLA terpisah.
4. **C04 (Reproducibility):** Dua kali pembangkitan Dataset B memakai `generation_seed=202601` menghasilkan `raw_file_sha256` dan `canonical_records_sha256` yang 100% identik dengan dataset resmi `GRP-06`, sementara perubahan seed menjadi `202701` menghasilkan hash kriptografis berbeda secara deterministik tanpa merusak validitas 500 record.

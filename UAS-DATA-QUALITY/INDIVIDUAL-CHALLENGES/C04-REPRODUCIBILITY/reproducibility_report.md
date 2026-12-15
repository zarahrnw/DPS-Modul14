# CHALLENGE OBSERVATION & EXECUTION LOG — C04 (REPRODUCIBILITY)

- **Student ID (NIM):** `3324600027` (`Zarah Berliana Erinawati`)
- **Group ID:** `GRP-06` | **Member Slot:** `M4`
- **Challenge ID:** `C04`
- **Dataset ID:** `DS-GRP-06` (`group_date = 2026-11-27`, `target_records = 500`)
- **Tanggal & Waktu Eksekusi (UTC):** `2026-12-15T01:22:11Z` (`run_seedA_1`), `2026-12-15T01:22:21Z` (`run_seedA_2`), `2026-12-15T01:23:26Z` (`run_seedB`)
- **Infrastruktur Lokal:** `CampusFlow local copy (Python 3.12.10, uas-generate-data.ps1)`

---

## 1. Kondisi Awal & Perintah yang Dijalankan
Config utama kelompok (`UAS-DATA-QUALITY\config\group_config.json`, `generation_seed = 202601`) dipertahankan utuh. Generator dijalankan 2 kali dengan Seed A (`202601`) dan 1 kali memakai salinan terisolasi `seedB_config.json` (`generation_seed = 202701`):

```powershell
powershell -ExecutionPolicy Bypass -File "UAS-DATA-QUALITY\scripts\uas-generate-data.ps1" -GroupConfigPath "UAS-DATA-QUALITY\config\group_config.json" -OutputDir "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C04-REPRODUCIBILITY\run_seedA_1"

powershell -ExecutionPolicy Bypass -File "UAS-DATA-QUALITY\scripts\uas-generate-data.ps1" -GroupConfigPath "UAS-DATA-QUALITY\config\group_config.json" -OutputDir "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C04-REPRODUCIBILITY\run_seedA_2"

python -c "import json; from pathlib import Path; cfg=json.loads(Path('UAS-DATA-QUALITY/config/group_config.json').read_text()); cfg['generation_seed']=int(cfg['generation_seed'])+100; Path('UAS-DATA-QUALITY/INDIVIDUAL-CHALLENGES/C04-REPRODUCIBILITY/seedB_config.json').write_text(json.dumps(cfg, indent=2))"

powershell -ExecutionPolicy Bypass -File "UAS-DATA-QUALITY\scripts\uas-generate-data.ps1" -GroupConfigPath "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C04-REPRODUCIBILITY\seedB_config.json" -OutputDir "UAS-DATA-QUALITY\INDIVIDUAL-CHALLENGES\C04-REPRODUCIBILITY\run_seedB"

python -c "import json; from pathlib import Path; dirs=['run_seedA_1','run_seedA_2','run_seedB']; [print(d, json.loads(Path(f'UAS-DATA-QUALITY/INDIVIDUAL-CHALLENGES/C04-REPRODUCIBILITY/{d}/GRP-06_dataset_manifest.json').read_text())['canonical_records_sha256']) for d in dirs]"
```

---

## 2. Expected vs Actual Result
- **Expected:** `run_seedA_1` dan `run_seedA_2` menghasilkan `canonical_records_sha256` yang 100% identik dengan Dataset B resmi kelompok, sedangkan `run_seedB` menghasilkan hash yang berbeda namun tetap 500 record valid (`0` quarantine).
- **Actual:**

| Run | Generation Seed | Records | Raw File SHA-256 | Canonical Records SHA-256 | Status |
|---|---:|---:|---|---|---|
| Dataset B Resmi (`01-ENVIRONMENT`) | `202601` | 500 | `4f11b1c6ff6be9497d8cbf116c1195b0094f873d4d305091bccb3860f8cb8c22` | `8ad1bc9822c99614f1385cd2797dfb633ac3ab2c39569d1ae66bbee3ff30ac42` | Baseline Kelompok |
| `run_seedA_1` | `202601` | 500 | `4f11b1c6ff6be9497d8cbf116c1195b0094f873d4d305091bccb3860f8cb8c22` | `8ad1bc9822c99614f1385cd2797dfb633ac3ab2c39569d1ae66bbee3ff30ac42` | Identik (`0` error) |
| `run_seedA_2` | `202601` | 500 | `4f11b1c6ff6be9497d8cbf116c1195b0094f873d4d305091bccb3860f8cb8c22` | `8ad1bc9822c99614f1385cd2797dfb633ac3ab2c39569d1ae66bbee3ff30ac42` | Identik (`0` error) |
| `run_seedB` | `202701` | 500 | `4cdac471aea01bac34dc8a707cd921e640e940bcaceb62cd25f17d39b1d04f37` | `09b07ca52d66f5829f693d31745367dde1811b1cf34ce8f91eb43d07324c5119` | Berbeda deterministik (`0` error) |

---

## 3. Penjelasan Singkat & Diagnosis
1. **Determinisme Seed A (`202601`):** Kedua eksekusi `run_seedA_1` dan `run_seedA_2` menghasilkan `raw_file_sha256` dan `canonical_records_sha256` yang persis sama dengan Dataset B resmi `GRP-06`. Ini membuktikan generator bersifat deterministik apabila `group_date`, `target_records`, `dataset_id`, dan `generation_seed` sama.
2. **Perbedaan `raw_file_sha256` vs `canonical_records_sha256`:** `raw_file_sha256` menghitung hash mentah byte file CSV (sensitif terhadap line ending LF/CRLF atau urutan byte), sedangkan `canonical_records_sha256` menghitung hash atas representasi record terkanonisasi sehingga tetap konsisten lintas OS selama isi datanya sama.
3. **Pemisahan `generation_seed` vs `fault_injection_seed`:** `generation_seed` (`202601`) mengunci Dataset B agar seluruh anggota (`M1–M4`) pada komputer berbeda menguji input data yang identik; `fault_injection_seed` dibuat terpisah per `(group_id, scenario_id, run_number)` untuk membangkitkan variasi fault antar repetisi E0–E4. Perubahan seed sekecil `+100` (`202701`) mengubah seluruh fingerprint kriptografis dataset, sehingga anggota tidak boleh meng-generate ulang Dataset B dengan seed lain.

---

## 4. Referensi Bukti & Checksum
- **Log & Artifact Path:**
  - `run_seedA_1/GRP-06_DS-GRP-06.csv` & `run_seedA_1/GRP-06_dataset_manifest.json`
  - `run_seedA_2/GRP-06_DS-GRP-06.csv` & `run_seedA_2/GRP-06_dataset_manifest.json`
  - `run_seedB/GRP-06_DS-GRP-06.csv` & `run_seedB/GRP-06_dataset_manifest.json`
  - `seedB_config.json`
- **Canonical SHA-256 Seed A:** `8ad1bc9822c99614f1385cd2797dfb633ac3ab2c39569d1ae66bbee3ff30ac42`
- **Canonical SHA-256 Seed B:** `09b07ca52d66f5829f693d31745367dde1811b1cf34ce8f91eb43d07324c5119`
- **Screenshot Evidence:**
  - ![C04 Seed A](screenshoot_C04/c04_seed_a.png)
  - ![C04 Seed B](screenshoot_C04/c04_seed_b.png)
  - ![C04 SHA-256 Comparison](screenshoot_C04/c04_sha256_comparison.png)

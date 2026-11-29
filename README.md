# 24SI2&3 — Group 01 — Simulated University Process Mining

Analisis Process Mining proses **Student Admission-to-Course Registration** di Simulated University untuk periode **Oktober 2025–September 2026**. Case notion: satu admission application. Seluruh nilai finansial disajikan dalam IDR dan USD dengan kurs referensi Bank Indonesia 13 Oktober 2026, yaitu **IDR 17.899 per USD**.

## Struktur Folder

- `01_DATA/raw/` — raw event log dan master data dari dosen.
- `01_DATA/cleaned/celonis_event_log_clean.csv` — cleaned event log (5.014 events, 417 cases, 16 activities), nominal IDR dengan kolom `_usd` pendamping.
- `01_DATA/validation/` — `data_quality_report.md` dan audit trail raw vs cleaned (`audit_*.csv`): 5.125 raw events − 109 duplicate − 2 invalid timestamp = 5.014.
- `02_SQL/` — pipeline DuckDB sesuai panduan: `00_import`, `01_profiling`, `02_cleaning`, `03_validation`, `04_financial_analysis`, `05_celonis_export`, ditambah `queries_by_question/Q01.sql`–`Q10.sql`.
- `03_CELONIS_EVIDENCE/` — evidence visual per soal (lihat Catatan Evidence).
- `04_JAWABAN/Q01–Q10/jawaban.md` — jawaban dengan struktur wajib tujuh bagian.
- `05_FINANCIAL/` — financial baseline, exchange rate, scenario comparison, sensitivity, dan `scenario_assumptions.md`.
- `06_PRESENTATION/slides.pdf` (+ `slides.pptx` yang dapat diedit) — 15 slide sesuai struktur panduan ditambah 2 appendix, beserta speaker notes dan estimasi waktu.
- `07_EXECUTIVE_SUMMARY/executive_summary.pdf` — ringkasan eksekutif satu halaman.
- `08_CONTRIBUTIONS/member_contributions.csv` — template kontribusi per workstream; **nama, NIM, peran, persentase, dan bukti wajib diisi tim**.
- `09_REFERENCES/sources.md` — daftar sumber.

## Cara Menjalankan SQL

Paket ini **tidak menyertakan CSV hasil**. Semua file output akan muncul sendiri setelah SQL dijalankan. Input yang tersedia hanya `01_DATA/raw/*.csv` dan `05_FINANCIAL/exchange_rate.csv` (kurs BI dari panduan).

Buka folder induk `24SI2dan3_Group01_University/` di VS Code (DuckDB, `:memory:`), lalu jalankan file berikut **berurutan tanpa menutup atau me-restart DuckDB**, karena langkah 1–5 berbagi tabel di memori:

1. `02_SQL/00_import.sql` — memuat raw CSV ke tabel `raw_events`.
2. `02_SQL/01_profiling.sql` — profiling data raw.
3. `02_SQL/02_cleaning.sql` — cleaning; membentuk tabel `celonis_event_log_clean`.
4. `02_SQL/03_validation.sql` — validasi. **Muncul:** 5 file `01_DATA/validation/audit_*.csv`.
5. `02_SQL/05_celonis_export.sql` — **muncul:** `01_DATA/cleaned/celonis_event_log_clean.csv`.
6. `02_SQL/04_financial_analysis.sql` — **muncul:** `05_FINANCIAL/financial_baseline.csv`. Dijalankan setelah langkah 5 karena membaca CSV cleaned.
7. `02_SQL/queries_by_question/Q01.sql` – `Q06.sql` — analisis descriptive dan diagnostic (membaca CSV cleaned).
8. `Q07.sql` — **muncul:** `05_FINANCIAL/q07_scenario_comparison.csv` dan `q07_sensitivity_analysis.csv`.
9. `Q08.sql` — **muncul:** `03_CELONIS_EVIDENCE/Q08/Q08_time_based_queue_analysis.csv`. Lalu `Q09.sql`.
10. `Q10.sql` — **muncul:** `05_FINANCIAL/scenario_comparison.csv`. Membutuhkan view dari Q07–Q09 pada sesi yang sama.

Bila muncul error seperti `Table ... does not exist` atau `No files found`, berarti ada langkah sebelumnya yang belum dijalankan atau sesi DuckDB ter-reset. Ulangi dari langkah 1. Sebagai alternatif, semua langkah dapat dijalankan sekaligus dalam satu sesi dengan:

```
pip install duckdb
python 00_START_HERE/run_all_duckdb.py
```

Hasil yang benar: 5.014 event dan 417 case pada CSV cleaned, contribution −Rp1.039.777.252,64 pada `financial_baseline.csv`. Pipeline ini sudah diuji dari kondisi kosong, dan seluruh output identik dengan hasil yang dilaporkan di jawaban.

## Grafik Evidence di DuckDB

Setiap `02_SQL/queries_by_question/Qnn.sql` memiliki bagian **VISUAL EVIDENCE** di akhir file. Bagian ini membuat grafik batang dengan fungsi bawaan DuckDB `bar(nilai, min, max, lebar)`, sesuai bukti yang disarankan panduan untuk soal tersebut. Contohnya variants dan process map untuk Q01, outcome distribution untuk Q02, performance per activity/department untuk Q03, dan scenario table untuk Q07. Kolom `grafik` tampil sebagai batang di panel Results, lalu di-screenshot dan disimpan di `03_CELONIS_EVIDENCE/Qnn/` dengan format nama panduan `Qnn_indikator.png`. Nama file untuk setiap grafik sudah ditulis pada komentar `-- Screenshot:` di atas query grafiknya (contoh: `Q03_waiting_time_by_activity.png`, `Q08_waiting_by_ready_window.png`). Bagian ini hanya berisi SELECT tambahan, sehingga tidak mengubah hasil query utama maupun file export.

## Ringkasan Hasil Utama

- **Baseline:** revenue Rp1.414.781.707,50, operational cost Rp2.454.558.960,14, Administrative Fee Contribution **-Rp1.039.777.252,64 (-USD 58.091,36)**. Completion rate 84,41% (352 dari 417).
- **Q01:** 18 variants; top 3 mencakup 341 cases (81,77%).
- **Q03/Q05/Q08:** waiting time terkonsentrasi pada pekerjaan yang ready setelah pukul 16:00. Kelompok ini menyumbang 98,64% waiting time dan 202 dari 205 SLA violations.
- **Q04/Q07:** 17 repeated Document Verification (Rp12,63 juta, 0,51% biaya). Automated verification menghasilkan net benefit -Rp18,98 juta.
- **Q09:** target +10% (93,05%) melebihi addressable pool 24 Offer Declined. Skenario realistis (+6 registrasi, 85,85%) menghasilkan net benefit -Rp28,22 juta.
- **Q10:** tidak ada proposal yang layak untuk full rollout. Q07 menjadi prioritas pertama dalam bentuk berbiaya rendah.

## Catatan Evidence

Seluruh analisis dan evidence dihasilkan dengan DuckDB SQL terhadap cleaned event log `01_DATA/cleaned/celonis_event_log_clean.csv`.

## Catatan Revisi

- Asumsi biaya Q07 dan Q09 diganti dari angka contoh panduan (USD 100 / USD 20) menjadi estimasi IDR yang didokumentasikan di `05_FINANCIAL/scenario_assumptions.md`.
- Addressable pool Q09 direvisi menjadi 24 Offer Declined; 41 cases tanpa Offer Issued dikecualikan agar academic controls tidak diturunkan. Biaya marginal Q09 dihitung mulai Offer Accepted.
- Q10 membaca hasil Q07 dan Q09 langsung dari view, sehingga angka tidak ditulis ulang secara manual.
- Q08 dilengkapi End-of-Day Queue Diagnostic (Step 6).
- Nama file SQL disesuaikan dengan panduan (`01_profiling`, `02_cleaning`, `03_validation`, `04_financial_analysis`, `05_celonis_export`). Isi `06_check_exchange_rate.sql` digabung ke `04_financial_analysis.sql` (Bagian B), dan `07_final_scenario_comparison.sql` menjadi Step 4 di `Q10.sql`.
- Latihan what-if di `04_financial_analysis.sql` memakai asumsi yang sama dengan `Q07.sql`.
- `03_validation.sql` mengekspor audit trail: 109 duplikat, 2 timestamp tidak valid, 4 koreksi format tanggal, 7 koreksi nilai finansial, dan 18 event lintas periode.
- Q06 dilengkapi Case-Level Evidence (korelasi dan kuartil throughput).
- Evidence process map dan performance analysis juga disalin ke folder `Q01/` dan `Q03/`.

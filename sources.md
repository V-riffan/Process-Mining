# Sources

## Dataset dan Panduan

- Dataset Simulated University — Student Admission-to-Course Registration event log (Oktober 2025–September 2026) beserta master data (`01_DATA/raw/`), disediakan dosen.
- Assignment Guide v2.0 (13 Oktober 2026) — *24SI2 dan 3 — Group 01 — University Management*: ketentuan case notion, workflow analisis, konvensi finansial, pertanyaan Q01–Q10, struktur jawaban tujuh bagian, struktur folder, dan quality checklist.

## Kurs Mata Uang

- Bank Indonesia — Kurs Transaksi BI, 13 Oktober 2026: Kurs Jual 17.988,49; Kurs Beli 17.809,51; Reference Rate (midpoint) 17.899,00 IDR per USD. Bukti: `05_FINANCIAL/bank_indonesia_evidence/evidence_bank.png`.

## Tools

- DuckDB — SQL engine untuk import, profiling, cleaning, validation, analisis Q01–Q10, dan financial scenarios.
- Microsoft Excel — penyajian tabel dan grafik dari output DuckDB.
- Python (matplotlib) — render tabel evidence Q07–Q10 dari output DuckDB.
- Mermaid — render Process Map dari direct-follows relations hasil `Q01.sql`.

## Konsep

- Process Mining: event log, case notion, process variants, direct-follows graph, throughput time, waiting time, rework.
- Financial decision logic: As-Is vs No-Action vs To-Be, avoidable cost savings, incremental revenue, marginal contribution, sensitivity analysis, dan break-even.
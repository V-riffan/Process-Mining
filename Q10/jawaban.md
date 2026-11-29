# Q10 — University Management Case

## 1. Evidence & Data Source

Analisis ini membandingkan dua improvement proposals untuk meningkatkan administrative effectiveness, service quality, dan financial contribution pada proses Student Admission-to-Course Registration di Simulated University.

Kelompok memilih dua proposal berikut untuk dibandingkan:

1. **Q07 — Automated Document Verification:** Mengurangi avoidable document verification rework melalui automated checks tanpa mengurangi academic controls.
2. **Q09 — Registration Completion Improvement:** Meningkatkan registration completion melalui application tracking dan targeted reminders kepada pelamar yang sudah menerima offer.

Kedua proposal dipilih karena sama-sama memiliki dampak finansial yang dapat dihitung, baik berupa avoidable cost savings maupun incremental fee. Q08 (Staff Scheduling Optimization) dianalisis terpisah, karena manfaat utamanya berupa penurunan waiting time yang tidak dimonetisasi. Pemisahan ini juga mencegah double-counting.

Analisis menggunakan cleaned event log periode **Oktober 2025–September 2026**, yang mencakup **5.014 activity events dari 417 admission applications**.

Sumber data utama adalah `01_DATA/cleaned/celonis_event_log_clean.csv`.

Analisis dilakukan menggunakan DuckDB SQL pada `02_SQL/queries_by_question/Q10.sql`, yang mengambil hasil langsung dari view `q07_financial_scenario` dan `q09_financial_scenario`. Karena itu, Q07.sql dan Q09.sql harus dijalankan lebih dulu pada sesi yang sama.

Evidence yang digunakan meliputi:

- Management Comparison Matrix.
- As-Is, No-Action, dan To-Be Scenario Comparison.
- Management Decision Analysis.
- Q07 Rework Baseline, Financial Simulation, dan Break-even Check.
- Q09 Addressable Pool, Target Feasibility, dan Marginal Contribution Analysis.
- Final Financial Scenario Comparison.

Financial values dilaporkan dalam USD dan IDR menggunakan kurs referensi Bank Indonesia tanggal **13 Oktober 2026 sebesar IDR 17.899 per USD**.

## 2. Descriptive Finding

### Management Comparison Matrix

| Indicator | Q07 — Automated Verification | Q09 — Completion Improvement |
|---|---|---|
| Primary Objective | Mengurangi avoidable verification rework | Meningkatkan registration completion |
| Administrative Effectiveness | Rework turun 20% (sekitar 2,7 dari 17 events) | +6 registrasi realistis (84,41% → 85,85%) |
| Service Quality | Lebih sedikit pemeriksaan ulang yang tidak perlu | Visibilitas status dan reminders bagi pelamar yang sudah menerima offer |
| Implementation Cost | Rp15.000.000 (USD 838,04) | Rp20.000.000 (USD 1.117,38) |
| Additional Operating Cost | Rp6.000.000 (USD 335,21) | Rp8.820.000 (USD 492,76) |
| Net Financial Benefit | USD -1.060,36 / IDR -18.979.303,13 | USD -1.576,51 / IDR -28.217.877,64 |
| Financial Priority Rank | 1 | 2 |

Biaya implementasi dan operasional merupakan estimasi kelompok yang didokumentasikan di `05_FINANCIAL/scenario_assumptions.md`, bukan vendor quotation.

### Q07 — Automated Document Verification

| Indicator | Result |
|---|---:|
| Total Document Verification Events | 434 |
| Repeated Verification Events | 17 |
| Rework-related Cost | Rp12.629.355,41 (USD 705,59) |
| Rework terhadap Total Operational Cost | 0,51% |
| Estimated Avoidable Savings (80% × 20%) | Rp2.020.696,87 (USD 112,89) |
| Net Financial Benefit | IDR -18.979.303,13 (USD -1.060,36) |
| Break-even Reduction Rate (tahun ke-2 dst.) | 59,4% |

Break-even pada tahun pertama tidak dapat dicapai walaupun seluruh avoidable rework hilang, karena maksimum penghematan sekitar Rp10,1 juta masih di bawah total biaya Rp21 juta.

### Q09 — Registration Completion Improvement

| Indicator | Result |
|---|---:|
| Baseline Completion Rate | 84,41% (352 dari 417) |
| Target Soal (+10% relatif) | 388 registrasi (93,05%) |
| Addressable Pool (Offer Declined) | 24 |
| Maksimum Completion Rate tanpa Menurunkan Academic Controls | 90,17% |
| Skenario Realistis (25% recovery) | +6 registrasi (85,85%) |
| Marginal Contribution per Registrasi | Rp100.340,68 (USD 5,61) |
| Net Financial Benefit | IDR -28.217.877,64 (USD -1.576,51) |

41 Other / Not Completed cases tidak pernah menerima Offer Issued dan berakhir karena admission decision, sehingga tidak dijadikan target konversi.

### Initial Comparison

Kedua proposal menghasilkan Net Financial Benefit negatif pada asumsi dasar. Q07 memiliki kerugian tambahan yang lebih kecil (sekitar Rp19,0 juta) dibandingkan Q09 (sekitar Rp28,2 juta).

Namun, penyebab negatifnya berbeda:

- **Q07:** Skala masalahnya terlalu kecil. Rework hanya 0,51% dari biaya, sehingga penghematan maksimal tidak dapat menutup biaya program.
- **Q09:** Marginal contribution per registrasi terlalu tipis (sekitar Rp100 ribu), dan addressable pool hanya 24 pelamar.

## 3. Diagnostic Reasoning

### Proposal Q07 — Automated Document Verification

Repeated document verification menambah workload staf Admissions, tetapi tidak selalu merupakan pemborosan. Sebagian pemeriksaan ulang mungkin diperlukan untuk kelengkapan dokumen, akurasi data, dan academic controls.

Simulasi hanya menghitung penghematan dari bagian rework yang diasumsikan avoidable (80%), dengan penurunan sebesar 20%. Belum ada bukti eksperimen bahwa automation benar-benar mencapai penurunan tersebut.

Sensitivity analysis menunjukkan bahwa seluruh kombinasi avoidable share (50–100%) dan implementation cost (Rp10–25 juta) tetap menghasilkan net benefit negatif. Artinya, kesimpulan Q07 tidak bergantung pada satu asumsi tertentu, melainkan pada kecilnya nilai rework itu sendiri.

### Proposal Q09 — Registration Completion Improvement

Dari 65 aplikasi yang tidak selesai, hanya 24 pelamar Offer Declined yang realistis dapat dipengaruhi oleh reminders dan tracking. Sisanya, 41 pelamar, tidak pernah menerima offer karena admission decision.

Karena itu, target soal (+36 registrasi) tidak dapat dicapai tanpa mengubah keputusan akademik. Completion rate maksimal yang wajar adalah 90,17%.

Selain keterbatasan pool, setiap registrasi tambahan hanya menambah contribution sekitar Rp100.341, karena fee registrasi hanya sedikit di atas biaya pemrosesan pasca-offer. Sensitivity analysis menunjukkan bahwa bahkan pada recovery 100% dan implementation cost Rp10 juta, net benefit masih negatif sekitar Rp16,4 juta.

Perlu dicatat bahwa dataset hanya mencakup administrative fee, bukan tuition revenue. Dalam praktik, mahasiswa tambahan membawa tuition revenue yang jauh lebih besar, sehingga nilai bisnis Q09 kemungkinan lebih tinggi daripada yang terlihat dalam model ini.

## 4. Business & Financial Implication

**Net Financial Benefit = Avoidable Cost Savings + Incremental Revenue − Incremental Processing Cost − Implementation Cost − Additional Operating Cost**

### Proposal Q07 — Financial Calculation

| Financial Indicator | IDR | USD |
|---|---:|---:|
| Rework-related Cost Baseline | 12.629.355,41 | 705,59 |
| Estimated Avoidable Savings | 2.020.696,87 | 112,89 |
| Incremental Revenue | 0,00 | 0,00 |
| Implementation Cost | 15.000.000,00 | 838,04 |
| Additional Operating Cost | 6.000.000,00 | 335,21 |
| **Net Financial Benefit** | **-18.979.303,13** | **-1.060,36** |

### Proposal Q09 — Financial Calculation

| Financial Indicator | IDR | USD |
|---|---:|---:|
| Incremental Registration Fee (6 registrasi) | 24.115.597,29 | 1.347,32 |
| Incremental Processing Cost | 23.513.553,24 | 1.313,68 |
| Incremental Contribution before Program Cost | 602.044,05 | 33,64 |
| Implementation Cost | 20.000.000,00 | 1.117,38 |
| Additional Operating Cost | 8.820.000,00 | 492,76 |
| **Net Financial Benefit** | **-28.217.877,64** | **-1.576,51** |

### Financial Comparison

| Indicator | Q07 | Q09 |
|---|---:|---:|
| Total Biaya Program Tahun ke-1 (IDR) | 21.000.000 | 28.820.000 |
| Manfaat Finansial Tahun ke-1 (IDR) | 2.020.696,87 | 602.044,05 |
| Net Benefit (IDR) | -18.979.303,13 | -28.217.877,64 |
| Net Benefit (USD) | -1.060,36 | -1.576,51 |
| Additional Benefit Needed to Break Even (USD) | 1.060,36 | 1.576,51 |
| Financial Priority Rank | 1 | 2 |

Q07 memiliki financial gap yang lebih kecil, tetapi gap tersebut tetap besar dibandingkan manfaat yang mungkin dicapai. Kedua proposal juga memiliki manfaat service quality yang belum dimonetisasi.

Administrative Fee Contribution dalam model ini bukan audited net profit universitas dan tidak mencakup tuition revenue.

## 5. As-Is vs No-Action vs To-Be

### Financial Baseline

| Financial Indicator | IDR | USD |
|---|---:|---:|
| Total Administrative Fee Revenue | 1.414.781.707,50 | 79.042,50 |
| Total Operational Cost | 2.454.558.960,14 | 137.133,86 |
| **As-Is Administrative Fee Contribution** | **-1.039.777.252,64** | **-58.091,36** |

### Financial Scenario Comparison — USD

| Proposal | Scenario | Net Benefit (USD) | Total Contribution (USD) |
|---|---|---:|---:|
| Q07 | As-Is | 0,00 | -58.091,36 |
| Q07 | No-Action | 0,00 | -58.091,36 |
| Q07 | To-Be | -1.060,36 | -59.151,72 |
| Q09 | As-Is | 0,00 | -58.091,36 |
| Q09 | No-Action | 0,00 | -58.091,36 |
| Q09 | To-Be | -1.576,51 | -59.667,87 |

### Currency Translation — IDR

| Proposal | Scenario | Net Benefit (IDR) | Total Contribution (IDR) |
|---|---|---:|---:|
| Q07 | As-Is | 0,00 | -1.039.777.252,64 |
| Q07 | No-Action | 0,00 | -1.039.777.252,64 |
| Q07 | To-Be | -18.979.303,13 | -1.058.756.555,77 |
| Q09 | As-Is | 0,00 | -1.039.777.252,64 |
| Q09 | No-Action | 0,00 | -1.039.777.252,64 |
| Q09 | To-Be | -28.217.877,64 | -1.067.995.130,28 |

### As-Is Interpretation

Pada Q07, terdapat 17 repeated Document Verification events dengan rework-related cost Rp12,63 juta. Pada Q09, completion rate sebesar 84,41%, dengan 24 pelamar menolak offer dan 41 pelamar tidak menerima offer.

Secara keseluruhan, operational cost melebihi administrative fee revenue sehingga contribution bernilai negatif.

### No-Action Consequences

No-Action mempertahankan kondisi As-Is pada volume dan horizon yang sebanding. Tanpa perbaikan, universitas tetap mengalami:

- Repeated document verification dan workload terkait.
- Kehilangan sebagian pelamar yang sudah diterima tanpa mengetahui alasannya.
- Keterbatasan visibilitas status aplikasi.
- Risiko penurunan kualitas student administrative experience.

Namun, berdasarkan financial assumptions saat ini, No-Action menghasilkan contribution yang lebih tinggi dibandingkan full rollout Q07 maupun Q09. Hal ini tidak berarti masalah operasional boleh diabaikan. Artinya, solusi yang dipilih harus berbiaya jauh lebih rendah daripada asumsi saat ini.

### To-Be — Q07

Automated checks menurunkan avoidable rework sebesar 20%, menghasilkan savings Rp2,02 juta. Setelah biaya program, total contribution turun menjadi **USD -59.151,72 atau IDR -1.058.756.555,77**.

### To-Be — Q09

Reminders dan tracking mempertahankan 6 pelamar Offer Declined, sehingga completion rate naik menjadi 85,85%. Setelah incremental processing cost dan biaya program, total contribution turun menjadi **USD -59.667,87 atau IDR -1.067.995.130,28**.

### Relationship to Final Scenario Comparison

File `05_FINANCIAL/scenario_comparison.csv` berisi 10 scenario rows: Q07 (3), Q08 (4), dan Q09 (3). Q10 menggunakan hasil Q07 dan Q09 sebagai dua proposal dalam management decision matrix tanpa menambah skenario finansial baru, sehingga tidak terjadi double-counting.

## 6. Recommendation, Risk, Assumptions

### Management Recommendation

Berdasarkan administrative effectiveness, service quality, implementation cost, dan net contribution, **tidak ada proposal yang layak untuk full rollout** pada asumsi saat ini.

Jika manajemen harus memilih satu prioritas, **Q07 direkomendasikan sebagai prioritas pertama**, tetapi dalam bentuk solusi berbiaya rendah, bukan automation penuh:

1. Net benefit Q07 lebih baik sekitar Rp9,2 juta dibandingkan Q09.
2. Masalahnya dapat ditelusuri langsung melalui event log (17 repeated verifications).
3. Langkah awal seperti rework reason tracking dan checklist kelengkapan dokumen hampir tanpa biaya, dan dapat mengungkap porsi avoidable rework yang sebenarnya.
4. Automation hanya layak dipertimbangkan jika tersedia solusi dengan total biaya jauh di bawah Rp10 juta per tahun, karena itu batas maksimum penghematan.

### Recommendation for Q09

**Q09 tidak direkomendasikan untuk full rollout** dalam cakupan Administrative Fee Contribution.

Langkah yang disarankan:

- Mencatat alasan setiap Offer Declined.
- Menggunakan reminders melalui kanal yang sudah ada (email atau WhatsApp manual) sebelum membangun modul tracking.
- Tidak menargetkan 41 pelamar tanpa offer, agar academic controls tetap terjaga.
- Mengevaluasi ulang Q09 jika data tuition revenue per mahasiswa tersedia, karena manfaat finansial sebenarnya kemungkinan berada di sana.

### Management Decision Matrix

| Decision Dimension | Q07 | Q09 |
|---|---|---|
| Administrative Effectiveness | Mengurangi avoidable repeated verification | Menambah registrasi dari pelamar yang menolak offer |
| Service Quality | Lebih sedikit pemeriksaan ulang | Visibilitas status dan tindak lanjut lebih baik |
| Implementation Cost | Rp15.000.000 | Rp20.000.000 |
| Additional Operating Cost | Rp6.000.000 per tahun | Rp8.820.000 per tahun |
| Net Financial Benefit | IDR -18.979.303,13 | IDR -28.217.877,64 |
| Operational Feasibility | Perlu validasi porsi avoidable rework | Target soal melebihi addressable pool |
| Financial Assessment | Negatif; break-even tahun ke-1 tidak mungkin | Negatif; marginal contribution tipis |
| Management Priority | 1 | 2 |
| Recommendation | Mulai dari rework tracking dan checklist; automation hanya jika biaya < Rp10 juta | Catat alasan penolakan; reminders berbiaya rendah; tunda full rollout |

### Risks

**Risiko Q07**

- Sebagian repeated verification mungkin wajib menurut academic controls.
- Automated checks dapat menimbulkan kesalahan validasi atau rework tambahan.
- Avoidable share 80% dapat melebihi porsi biaya yang benar-benar bisa dikurangi.
- Penurunan aktivitas tidak otomatis mengurangi pengeluaran kas.

**Risiko Q09**

- Recovery rate 25% belum divalidasi.
- Sebagian penolakan offer tidak dapat diatasi dengan reminders.
- Biaya pasca-offer menggunakan completed cases sebagai proxy.
- Tuition revenue tidak tersedia, sehingga manfaat finansial jangka panjang tidak terukur.

**Risiko Umum**

- Biaya program merupakan estimasi kelompok, bukan quotation.
- Perbaikan operasional belum divalidasi melalui eksperimen.
- Korelasi antara keterlambatan, aktivitas berulang, dan kinerja finansial bukan bukti kausalitas.
- Manfaat service quality belum dimonetisasi.

### Assumptions

| Parameter | Q07 | Q09 |
|---|---|---|
| Intervensi | Automated document checks | Reminders dan application tracking |
| Asumsi Utama | Rework turun 20% | Recovery 25% dari 24 Offer Declined |
| Asumsi Tambahan | Avoidable share 80% | Biaya marginal mulai Offer Accepted |
| Implementation Cost | Rp15.000.000 | Rp20.000.000 |
| Additional Operating Cost | Rp6.000.000 per tahun | Rp8.820.000 per tahun |
| Incremental Revenue | Rp0 | Rp24.115.597,29 |
| Incremental Processing Cost | Tidak dimodelkan terpisah | Rp23.513.553,24 |
| Reference Exchange Rate | IDR 17.899/USD | IDR 17.899/USD |
| Analysis Horizon | Oktober 2025–September 2026 | Oktober 2025–September 2026 |

No-Action diasumsikan mempertahankan baseline As-Is. Financial benefits kedua proposal tidak dijumlahkan, karena Q10 mengevaluasi alternatif secara independen.

### Final Management Decision

Simulated University sebaiknya **tidak melakukan full rollout** terhadap Q07 maupun Q09 pada asumsi saat ini. Prioritas pertama adalah **Q07 dalam bentuk berbiaya rendah**, yaitu rework reason tracking dan checklist kelengkapan dokumen, untuk memvalidasi porsi avoidable rework sebelum mempertimbangkan automation.

Q09 ditempatkan sebagai prioritas kedua, dengan fokus pada pencatatan alasan penolakan offer dan reminders melalui kanal yang sudah ada.

### Conclusion

Management comparison menunjukkan bahwa Q07 memiliki financial priority lebih tinggi dibandingkan Q09.

Q07 menghasilkan Net Financial Benefit **USD -1.060,36 atau IDR -18.979.303,13**, sedangkan Q09 menghasilkan **USD -1.576,51 atau IDR -28.217.877,64**.

Kedua proposal belum meningkatkan Administrative Fee Contribution. Q07 terbatas oleh kecilnya nilai rework (0,51% dari biaya), sedangkan Q09 terbatas oleh addressable pool 24 pelamar dan marginal contribution sekitar Rp100 ribu per registrasi.

Rekomendasi akhir adalah memprioritaskan langkah validasi berbiaya rendah daripada investasi penuh, dengan tetap menjaga academic controls dan transparansi financial assumptions.

## 7. Evidence File Paths / SQL References

### Cleaned Dataset

`01_DATA/cleaned/celonis_event_log_clean.csv`

### SQL References

`02_SQL/queries_by_question/Q07.sql`

`02_SQL/queries_by_question/Q09.sql`

`02_SQL/queries_by_question/Q10.sql`

`02_SQL/04_financial_analysis.sql`

### Q10 Evidence

`03_CELONIS_EVIDENCE/Q10/Q10_management_matrix.png`

`03_CELONIS_EVIDENCE/Q10/Q10_scenario_comparison.png`

`03_CELONIS_EVIDENCE/Q10/Q10_management_decision.png`

### Supporting Evidence

`03_CELONIS_EVIDENCE/Q07/Q07_financial_scenario.png`

`03_CELONIS_EVIDENCE/Q07/Q07_break_even.png`

`03_CELONIS_EVIDENCE/Q09/Q09_target_feasibility.png`

`03_CELONIS_EVIDENCE/Q09/Q09_marginal_contribution.png`

`03_CELONIS_EVIDENCE/Q09/Q09_financial_scenario_usd.png`

`03_CELONIS_EVIDENCE/Q09/Q09_financial_scenario_idr.png`

### Financial Documentation

`05_FINANCIAL/exchange_rate.csv`

`05_FINANCIAL/financial_baseline.csv`

`05_FINANCIAL/q07_scenario_comparison.csv`

`05_FINANCIAL/scenario_comparison.csv`

`05_FINANCIAL/scenario_assumptions.md`

`05_FINANCIAL/bank_indonesia_evidence/`

### Assignment References

- Assignment Guide, page 3 — Financial Conventions and BI Exchange Rate.
- Assignment Guide, page 7 — Q10 University Management Case.
- Assignment Guide, pages 14–16 — What-if Analysis and Financial Decision Logic.
- Assignment Guide, page 17 — Mandatory Seven-Section Answer Structure.
- Assignment Guide, pages 18–19 — Submission and Presentation Requirements.
- Assignment Guide, page 21 — Final Submission Quality Checklist.

### Catatan Evidence

Seluruh analisis dan evidence Q10 dihasilkan dengan DuckDB SQL terhadap cleaned event log `01_DATA/cleaned/celonis_event_log_clean.csv`.

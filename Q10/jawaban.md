# Q10 — University Management Case

## Jawaban Singkat

Dua proposal yang dibandingkan adalah Q07 Automated Document Verification dan Q09 Registration Completion Improvement. Q07 mengurangi pemeriksaan ulang dengan biaya Rp15.000.000 ditambah Rp6.000.000 per tahun, dan menghasilkan net contribution -Rp18.979.303,13 (USD -1.060,36). Q09 menambah 6 registrasi dengan biaya Rp20.000.000 ditambah Rp8.820.000 per tahun, dan menghasilkan net contribution -Rp28.217.877,64 (USD -1.576,51). Q07 menjadi prioritas pertama dalam bentuk berbiaya rendah, dan Q09 prioritas kedua. No-Action mempertahankan contribution -Rp1.039.777.252,64 (USD -58.091,36), yang secara finansial lebih baik daripada full rollout kedua proposal, tetapi rework, non-completion, dan keterbatasan visibilitas status aplikasi akan terus berlanjut.

## 1. Evidence & Data Source

Dua proposal yang dibandingkan:

1. **Q07 — Automated Document Verification:** Mengurangi avoidable document verification rework melalui automated checks tanpa mengurangi academic controls.
2. **Q09 — Registration Completion Improvement:** Meningkatkan registration completion melalui application tracking dan targeted reminders kepada pelamar dengan offer aktif.

Kedua proposal dipilih karena sama-sama memiliki dampak finansial yang dapat dihitung, baik berupa avoidable cost savings maupun incremental fee. Q08 (Staff Scheduling Optimization) dianalisis terpisah, karena manfaat utamanya berupa penurunan waiting time yang tidak dimonetisasi. Pemisahan ini juga mencegah double-counting.

Analisis menggunakan cleaned event log periode **Oktober 2025–September 2026**, yang mencakup **5.014 activity events dari 417 admission applications**.

Sumber data utama adalah `01_DATA/cleaned/celonis_event_log_clean.csv`.

Analisis dilakukan menggunakan DuckDB SQL pada `02_SQL/queries_by_question/Q10.sql`, yang mengambil hasil langsung dari view `q07_financial_scenario` dan `q09_financial_scenario`. Karena itu, Q07.sql dan Q09.sql harus dijalankan lebih dulu pada sesi yang sama.

Evidence yang digunakan meliputi:

- Management Comparison Matrix.
- As-Is, No-Action, dan To-Be Scenario Comparison.
- Management Decision Analysis.
- Q07 Rework Baseline, Financial Simulation, dan Break-even Check.
- Q09 Conversion Eligibility, Target Feasibility, dan Marginal Contribution Analysis.
- Final Financial Scenario Comparison.

Financial values dilaporkan dalam USD dan IDR menggunakan kurs referensi Bank Indonesia tanggal **13 Oktober 2026 sebesar IDR 17.899 per USD**.

## 2. Descriptive Finding

### Management Comparison Matrix

- **Primary Objective** — Q07 — Automated Verification: Mengurangi avoidable verification rework; Q09 — Completion Improvement: Meningkatkan registration completion
- **Administrative Effectiveness** — Q07 — Automated Verification: Rework turun 20% (sekitar 2,7 dari 17 events); Q09 — Completion Improvement: +6 registrasi pada asumsi recovery 25% (84,41% → 85,85%)
- **Service Quality** — Q07 — Automated Verification: Lebih sedikit pemeriksaan ulang yang tidak perlu; Q09 — Completion Improvement: Visibilitas status dan reminders bagi pelamar dengan offer aktif
- **Implementation Cost** — Q07 — Automated Verification: Rp15.000.000 (USD 838,04); Q09 — Completion Improvement: Rp20.000.000 (USD 1.117,38)
- **Additional Operating Cost** — Q07 — Automated Verification: Rp6.000.000 (USD 335,21); Q09 — Completion Improvement: Rp8.820.000 (USD 492,76)
- **Net Financial Benefit** — Q07 — Automated Verification: USD -1.060,36 / IDR -18.979.303,13; Q09 — Completion Improvement: USD -1.576,51 / IDR -28.217.877,64
- **Financial Priority Rank** — Q07 — Automated Verification: 1; Q09 — Completion Improvement: 2

Biaya implementasi dan operasional merupakan estimasi kelompok yang didokumentasikan di `05_FINANCIAL/scenario_assumptions.md`, bukan vendor quotation.

### Q07 — Automated Document Verification

- **Total Document Verification Events:** 434
- **Repeated Verification Events:** 17
- **Rework-related Cost:** Rp12.629.355,41 (USD 705,59)
- **Rework terhadap Total Operational Cost:** 0,51%
- **Estimated Avoidable Savings (80% × 20%):** Rp2.020.696,87 (USD 112,89)
- **Net Financial Benefit:** IDR -18.979.303,13 (USD -1.060,36)
- **Break-even Reduction Rate (tahun ke-2 dst.):** 59,4%

Break-even pada tahun pertama tidak dapat dicapai walaupun seluruh avoidable rework hilang, karena maksimum penghematan sekitar Rp10,1 juta masih di bawah total biaya Rp21 juta.

### Q09 — Registration Completion Improvement

- **Baseline Completion Rate:** 84,41% (352 dari 417)
- **Target Soal (+10% relatif):** 388 registrasi (93,05%)
- **Assumed Recovery Pool (Offer Declined):** 24
- **Batas Aritmetis Completion Rate dalam Pool Terpilih:** 90,17% (376 registrasi)
- **Skenario Asumsi Recovery 25%:** +6 registrasi (85,85%)
- **Marginal Contribution per Registrasi:** Rp100.340,68 (USD 5,61)
- **Net Financial Benefit:** IDR -28.217.877,64 (USD -1.576,51)

41 Other / Not Completed cases ditutup tanpa Offer Issued. Alasan penutupan dan eligibility kelompok ini belum diketahui dari event log, sehingga kelompok ini dikecualikan dari skenario dasar sampai diverifikasi.

### Initial Comparison

Kedua proposal menghasilkan Net Financial Benefit negatif pada asumsi dasar. Q07 memiliki kerugian tambahan yang lebih kecil (sekitar Rp19,0 juta) dibandingkan Q09 (sekitar Rp28,2 juta).

Namun, penyebab negatifnya berbeda:

- **Q07:** Skala masalahnya terlalu kecil. Rework hanya 0,51% dari biaya, sehingga penghematan maksimal tidak dapat menutup biaya program.
- **Q09:** Marginal contribution per registrasi terlalu tipis (sekitar Rp100 ribu), dan pool recovery yang dipilih hanya 24 pelamar.

## 3. Diagnostic Reasoning

### Proposal Q07 — Automated Document Verification

Repeated document verification menambah workload staf Admissions, tetapi tidak selalu merupakan pemborosan. Sebagian pemeriksaan ulang mungkin diperlukan untuk kelengkapan dokumen, akurasi data, dan academic controls.

Simulasi hanya menghitung penghematan dari bagian rework yang diasumsikan avoidable (80%), dengan penurunan sebesar 20%. Belum ada bukti eksperimen bahwa automation benar-benar mencapai penurunan tersebut.

Sensitivity analysis menunjukkan bahwa seluruh kombinasi avoidable share (50–100%) dan implementation cost (Rp10–25 juta) tetap menghasilkan net benefit negatif. Artinya, kesimpulan Q07 tidak bergantung pada satu asumsi tertentu, melainkan pada kecilnya nilai rework itu sendiri.

### Proposal Q09 — Registration Completion Improvement

Dari 65 aplikasi yang tidak selesai, model Q09 menggunakan 24 pelamar Offer Declined sebagai pool recovery, karena kelompok ini pernah memiliki offer. Sisanya, 41 aplikasi, ditutup tanpa offer, dan alasan penutupannya belum diketahui dari event log.

Dengan pool 24 kasus, batas aritmetis completion rate adalah 90,17%, sehingga target soal (+36 registrasi, 93,05%) tidak dapat dicapai hanya dari pool tersebut. Ini bukan bukti bahwa target mustahil dicapai melalui jalur lain, tetapi jalur lain memerlukan verifikasi eligibility dan biaya yang belum dimodelkan.

Selain keterbatasan pool, setiap registrasi tambahan hanya menambah contribution sekitar Rp100.341, karena fee registrasi hanya sedikit di atas biaya pemrosesan pasca-offer. Sensitivity analysis menunjukkan bahwa bahkan pada recovery 100% dan implementation cost Rp10 juta, net benefit masih negatif sekitar Rp16,4 juta.

Perlu dicatat bahwa dataset hanya mencakup administrative fee, bukan tuition revenue. Mahasiswa tambahan dapat membawa tuition revenue, tetapi pendapatan tersebut juga disertai biaya pendidikan, sehingga tidak boleh langsung dianggap sebagai tambahan laba tanpa data yang dapat diverifikasi.

## 4. Business & Financial Implication

**Net Financial Benefit = Avoidable Cost Savings + Incremental Revenue − Incremental Processing Cost − Implementation Cost − Additional Operating Cost**

### Proposal Q07 — Financial Calculation

- **Rework-related Cost Baseline** — IDR: 12.629.355,41; USD: 705,59
- **Estimated Avoidable Savings** — IDR: 2.020.696,87; USD: 112,89
- **Incremental Revenue** — IDR: 0,00; USD: 0,00
- **Implementation Cost** — IDR: 15.000.000,00; USD: 838,04
- **Additional Operating Cost** — IDR: 6.000.000,00; USD: 335,21
- **Net Financial Benefit** — IDR: **-18.979.303,13**; USD: **-1.060,36**

### Proposal Q09 — Financial Calculation

- **Incremental Registration Fee (6 registrasi)** — IDR: 24.115.597,29; USD: 1.347,32
- **Incremental Processing Cost** — IDR: 23.513.553,24; USD: 1.313,68
- **Incremental Contribution before Program Cost** — IDR: 602.044,05; USD: 33,64
- **Implementation Cost** — IDR: 20.000.000,00; USD: 1.117,38
- **Additional Operating Cost** — IDR: 8.820.000,00; USD: 492,76
- **Net Financial Benefit** — IDR: **-28.217.877,64**; USD: **-1.576,51**

### Financial Comparison

- **Total Biaya Program Tahun ke-1 (IDR)** — Q07: 21.000.000; Q09: 28.820.000
- **Manfaat Finansial Tahun ke-1 (IDR)** — Q07: 2.020.696,87; Q09: 602.044,05
- **Net Benefit (IDR)** — Q07: -18.979.303,13; Q09: -28.217.877,64
- **Net Benefit (USD)** — Q07: -1.060,36; Q09: -1.576,51
- **Additional Benefit Needed to Break Even (USD)** — Q07: 1.060,36; Q09: 1.576,51
- **Financial Priority Rank** — Q07: 1; Q09: 2

Q07 memiliki financial gap yang lebih kecil, tetapi gap tersebut tetap besar dibandingkan manfaat yang mungkin dicapai. Kedua proposal juga memiliki manfaat service quality yang belum dimonetisasi.

Administrative Fee Contribution dalam model ini bukan audited net profit universitas dan tidak mencakup tuition revenue.

## 5. As-Is vs No-Action vs To-Be

### Financial Baseline

- **Total Administrative Fee Revenue** — IDR: 1.414.781.707,50; USD: 79.042,50
- **Total Operational Cost** — IDR: 2.454.558.960,14; USD: 137.133,86
- **As-Is Administrative Fee Contribution** — IDR: **-1.039.777.252,64**; USD: **-58.091,36**

### Financial Scenario Comparison — USD

- **Q07** — Scenario: As-Is; Net Benefit (USD): 0,00; Total Contribution (USD): -58.091,36
- **Q07** — Scenario: No-Action; Net Benefit (USD): 0,00; Total Contribution (USD): -58.091,36
- **Q07** — Scenario: To-Be; Net Benefit (USD): -1.060,36; Total Contribution (USD): -59.151,72
- **Q09** — Scenario: As-Is; Net Benefit (USD): 0,00; Total Contribution (USD): -58.091,36
- **Q09** — Scenario: No-Action; Net Benefit (USD): 0,00; Total Contribution (USD): -58.091,36
- **Q09** — Scenario: To-Be; Net Benefit (USD): -1.576,51; Total Contribution (USD): -59.667,87

### Currency Translation — IDR

- **Q07** — Scenario: As-Is; Net Benefit (IDR): 0,00; Total Contribution (IDR): -1.039.777.252,64
- **Q07** — Scenario: No-Action; Net Benefit (IDR): 0,00; Total Contribution (IDR): -1.039.777.252,64
- **Q07** — Scenario: To-Be; Net Benefit (IDR): -18.979.303,13; Total Contribution (IDR): -1.058.756.555,77
- **Q09** — Scenario: As-Is; Net Benefit (IDR): 0,00; Total Contribution (IDR): -1.039.777.252,64
- **Q09** — Scenario: No-Action; Net Benefit (IDR): 0,00; Total Contribution (IDR): -1.039.777.252,64
- **Q09** — Scenario: To-Be; Net Benefit (IDR): -28.217.877,64; Total Contribution (IDR): -1.067.995.130,28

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

Dengan asumsi recovery 25%, reminders dan tracking mempertahankan 6 pelamar Offer Declined, sehingga completion rate naik menjadi 85,85%. Setelah incremental processing cost dan biaya program, total contribution turun menjadi **USD -59.667,87 atau IDR -1.067.995.130,28**.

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
- Memeriksa alasan penutupan 41 aplikasi tanpa offer sebelum memasukkannya ke target konversi, agar academic controls tetap terjaga.
- Mengevaluasi ulang Q09 jika data tuition revenue dan biaya pendidikan terkait tersedia, tanpa menganggap tuition otomatis menjadi tambahan contribution.

### Management Decision Matrix

- **Administrative Effectiveness** — Q07: Mengurangi avoidable repeated verification; Q09: Menambah registrasi dari pelamar yang menolak offer
- **Service Quality** — Q07: Lebih sedikit pemeriksaan ulang; Q09: Visibilitas status dan tindak lanjut lebih baik
- **Implementation Cost** — Q07: Rp15.000.000; Q09: Rp20.000.000
- **Additional Operating Cost** — Q07: Rp6.000.000 per tahun; Q09: Rp8.820.000 per tahun
- **Net Financial Benefit** — Q07: IDR -18.979.303,13; Q09: IDR -28.217.877,64
- **Operational Feasibility** — Q07: Perlu validasi porsi avoidable rework; Q09: Target soal melebihi pool recovery 24 kasus
- **Financial Assessment** — Q07: Negatif; break-even tahun ke-1 tidak mungkin; Q09: Negatif; marginal contribution tipis
- **Management Priority** — Q07: 1; Q09: 2
- **Recommendation** — Q07: Mulai dari rework tracking dan checklist; automation hanya jika biaya < Rp10 juta; Q09: Catat alasan penolakan; reminders berbiaya rendah; tunda full rollout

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
- Alasan penutupan 41 aplikasi dan alasan Offer Declined belum tercatat.
- Tuition revenue dan biaya pendidikan terkait tidak tersedia, sehingga manfaat finansial jangka panjang tidak terukur.

**Risiko Umum**

- Biaya program merupakan estimasi kelompok, bukan quotation.
- Perbaikan operasional belum divalidasi melalui eksperimen.
- Korelasi antara keterlambatan, aktivitas berulang, dan kinerja finansial bukan bukti kausalitas.
- Manfaat service quality belum dimonetisasi.

### Assumptions

- **Intervensi** — Q07: Automated document checks; Q09: Reminders dan application tracking
- **Asumsi Utama** — Q07: Rework turun 20%; Q09: Recovery 25% dari 24 Offer Declined
- **Asumsi Tambahan** — Q07: Avoidable share 80%; Q09: Biaya marginal mulai Offer Accepted
- **Implementation Cost** — Q07: Rp15.000.000; Q09: Rp20.000.000
- **Additional Operating Cost** — Q07: Rp6.000.000 per tahun; Q09: Rp8.820.000 per tahun
- **Incremental Revenue** — Q07: Rp0; Q09: Rp24.115.597,29
- **Incremental Processing Cost** — Q07: Tidak dimodelkan terpisah; Q09: Rp23.513.553,24
- **Reference Exchange Rate** — Q07: IDR 17.899/USD; Q09: IDR 17.899/USD
- **Analysis Horizon** — Q07: Oktober 2025–September 2026; Q09: Oktober 2025–September 2026

No-Action diasumsikan mempertahankan baseline As-Is. Financial benefits kedua proposal tidak dijumlahkan, karena Q10 mengevaluasi alternatif secara independen.

### Final Management Decision

Simulated University sebaiknya **tidak melakukan full rollout** terhadap Q07 maupun Q09 pada asumsi saat ini. Prioritas pertama adalah **Q07 dalam bentuk berbiaya rendah**, yaitu rework reason tracking dan checklist kelengkapan dokumen, untuk memvalidasi porsi avoidable rework sebelum mempertimbangkan automation.

Q09 ditempatkan sebagai prioritas kedua, dengan fokus pada pencatatan alasan penolakan offer dan reminders melalui kanal yang sudah ada.

### Conclusion

Management comparison menunjukkan bahwa Q07 memiliki financial priority lebih tinggi dibandingkan Q09.

Q07 menghasilkan Net Financial Benefit **USD -1.060,36 atau IDR -18.979.303,13**, sedangkan Q09 menghasilkan **USD -1.576,51 atau IDR -28.217.877,64**.

Kedua proposal belum meningkatkan Administrative Fee Contribution. Q07 terbatas oleh kecilnya nilai rework (0,51% dari biaya), sedangkan Q09 terbatas oleh pool recovery 24 pelamar dan marginal contribution sekitar Rp100 ribu per registrasi.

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

### Catatan Evidence

Seluruh analisis dan evidence Q10 dihasilkan dengan DuckDB SQL terhadap cleaned event log `01_DATA/cleaned/celonis_event_log_clean.csv`.
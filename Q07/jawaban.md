# Q07 — Automated Document Verification

## Jawaban Singkat

Penurunan avoidable verification rework sebesar 20% melalui automated checks, dengan avoidable share 80%, menghasilkan savings Rp2.020.696,87 (USD 112,89) per tahun. Implementation cost Rp15.000.000 (USD 838,04) dan running cost Rp6.000.000 per tahun (USD 335,21) membuat Net Financial Benefit sebesar -Rp18.979.303,13 (USD -1.060,36). Revised Administrative Fee Contribution menjadi -Rp1.058.756.555,77 (USD -59.151,72), turun dari baseline -Rp1.039.777.252,64. Break-even tidak tercapai pada tahun pertama, dan mulai tahun kedua memerlukan penurunan rework minimal 59,4%.

## 1. Evidence & Data Source

Analisis menggunakan cleaned event log periode **Oktober 2025–September 2026**. Setiap `case_id` mewakili satu admission application, dan setiap event mewakili satu completed activity execution.

Sumber data utama adalah `01_DATA/cleaned/celonis_event_log_clean.csv`.

Analisis dilakukan menggunakan DuckDB SQL (`02_SQL/queries_by_question/Q07.sql`) untuk mengidentifikasi repeated Document Verification, menghitung rework-related cost, menyimulasikan financial scenario, menjalankan sensitivity analysis, dan menghitung titik break-even.

Evidence utama yang digunakan meliputi:

- Jumlah Document Verification events dan cases.
- Repeated Document Verification events dan cases yang terdampak.
- Rework-related cost dalam USD dan IDR.
- Financial baseline dan scenario comparison.
- Sensitivity analysis terhadap avoidable share dan implementation cost.
- Break-even check terhadap reduction rate.

Nilai finansial disajikan dalam USD dan IDR menggunakan kurs referensi Bank Indonesia tanggal **13 Oktober 2026 sebesar IDR 17.899 per USD**.

## 2. Descriptive Finding

Hasil DuckDB menunjukkan baseline document verification berikut.

- **Total Document Verification Events:** 434
- **Total Verified Cases:** 417
- **Rework Events:** 17
- **Rework Cases:** 17
- **Rework-related Cost (USD):** 705,59
- **Rework-related Cost (IDR):** Rp12.629.355,41
- **Rework Cost terhadap Total Operational Cost:** 0,51%
- **As-Is Contribution (USD):** -58.091,36
- **As-Is Contribution (IDR):** -Rp1.039.777.252,64

Repeated verification diidentifikasi ketika satu case memiliki lebih dari satu event Document Verification. Eksekusi pertama dianggap initial verification, sedangkan eksekusi berikutnya dihitung sebagai repeated verification.

Analisis menemukan **17 repeated verification events pada 17 cases**, atau sekitar **4,08% dari seluruh verified cases**.

Aktivitas berulang tersebut berkaitan dengan rework-related cost sebesar **USD 705,59 atau Rp12.629.355,41**.

Namun, angka tersebut merupakan rework-related cost, bukan otomatis jumlah biaya yang dapat dihilangkan.

## 3. Diagnostic Reasoning

Repeated Document Verification dapat terjadi karena dokumen tidak lengkap, koreksi administratif, kebutuhan validasi tambahan, atau kondisi operasional lain.

Pengulangan tersebut menambah workload staf Admissions dan menggunakan administrative processing resources.

Namun, repeated verification tidak otomatis menunjukkan kesalahan, inefisiensi, atau aktivitas yang tidak diperlukan. Sebagian pengulangan mungkin sah dan diperlukan untuk menjaga akurasi data mahasiswa, admission eligibility, dan academic compliance.

Karena itu, analisis membedakan tiga kategori:

- **Legitimate Rework:** Verifikasi ulang yang memang diwajibkan oleh kontrol operasional, kualitas, atau akademik.
- **Avoidable Rework:** Verifikasi ulang yang berpotensi dicegah melalui pemeriksaan data, validasi dokumen, atau prosedur administrasi yang lebih baik.
- **Source Duplicate:** Record ganda akibat masalah data quality, bukan eksekusi aktivitas yang benar-benar terjadi. Kategori ini sudah ditangani pada tahap Data Cleaning, sehingga tidak dihitung sebagai rework.

Dataset tidak menyediakan alasan spesifik untuk setiap repeated verification (`exception_type` bernilai NULL). Oleh karena itu, porsi avoidable rework tidak dapat dibuktikan langsung dari event log dan dimodelkan dengan asumsi eksplisit sebesar 80%.

Automated document checks dapat membantu mendeteksi dokumen yang hilang atau tidak valid lebih awal. Namun, efektivitas solusi tersebut belum diuji secara eksperimental.

## 4. Business & Financial Implication

### Scenario Assumptions

- **Rework Reduction Rate** — Nilai Asumsi: 20%; Dasar: Instruksi Q07 pada panduan dosen
- **Avoidable Share** — Nilai Asumsi: 80%; Dasar: Estimasi kelompok; alasan rework tidak tercatat
- **Implementation Cost** — Nilai Asumsi: Rp15.000.000 (USD 838,04); Dasar: Konfigurasi rule checker dokumen pada workflow platform yang sudah ada, estimasi 5 hari kerja × Rp3.000.000
- **Additional Operating Cost** — Nilai Asumsi: Rp6.000.000 per tahun (USD 335,21); Dasar: Lisensi dan maintenance Rp500.000 per bulan × 12 bulan
- **Incremental Revenue** — Nilai Asumsi: Rp0; Dasar: Automated checks tidak menambah fee
- **Exchange Rate** — Nilai Asumsi: IDR 17.899/USD; Dasar: Reference Rate BI 13 Oktober 2026
- **Analysis Horizon** — Nilai Asumsi: 12 bulan; Dasar: Sama dengan periode dataset

Biaya implementasi dan operasional merupakan estimasi kelompok, bukan vendor quotation. Rinciannya didokumentasikan di `05_FINANCIAL/scenario_assumptions.md`.

### Estimated Avoidable Cost Savings

**Avoidable Cost Savings = Rework-related Cost × Avoidable Share × Rework Reduction Rate**

**Rp12.629.355,41 × 80% × 20% = Rp2.020.696,87 (USD 112,89)**

Penghematan ini bersyarat. Penurunan frekuensi aktivitas tidak otomatis menghasilkan cash savings apabila gaji staf, peralatan, atau overhead tetap sama.

### Net Financial Benefit

**Net Financial Benefit = Avoidable Cost Savings + Incremental Revenue − Implementation Cost − Additional Operating Cost**

- **Avoidable Cost Savings** — IDR: 2.020.696,87; USD: 112,89
- **Incremental Revenue** — IDR: 0,00; USD: 0,00
- **Implementation Cost** — IDR: 15.000.000,00; USD: 838,04
- **Additional Operating Cost** — IDR: 6.000.000,00; USD: 335,21
- **Net Financial Benefit** — IDR: **-18.979.303,13**; USD: **-1.060,36**

Estimated savings jauh lebih kecil daripada biaya program. Penyebab utamanya adalah skala masalah yang kecil: rework hanya 0,51% dari total operational cost.

### Break-even Check

- **Maksimum Avoidable Rework Cost (80% × rework cost):** Rp10.103.484,33
- **Reduction rate minimal agar savings menutup operating cost (tahun ke-2 dst.):** 59,4%
- **Reduction rate minimal agar savings menutup seluruh biaya tahun ke-1:** 207,8%

Pada tahun pertama, break-even **tidak mungkin tercapai** walaupun seluruh avoidable rework hilang, karena maksimum penghematan (sekitar Rp10,1 juta) masih di bawah total biaya Rp21 juta. Mulai tahun kedua, program baru menutup biaya operasionalnya jika rework berkurang minimal 59,4%, hampir tiga kali target soal.

Dari sisi bisnis, automation tetap berpotensi meningkatkan konsistensi verifikasi dan pengalaman pelamar. Manfaat service quality tersebut belum dimonetisasi dalam model.

Nilai finansial merupakan Administrative Fee Contribution, bukan audited net profit universitas.

## 5. As-Is vs No-Action vs To-Be

Ketiga skenario dibandingkan menggunakan volume operasional dan horizon analisis 12 bulan yang sama.

### Financial Scenario Comparison — USD

- **Rework-related Cost** — As-Is: 705,59; No-Action: 705,59; To-Be: 592,70
- **Avoidable Cost Savings** — As-Is: 0,00; No-Action: 0,00; To-Be: 112,89
- **Incremental Revenue** — As-Is: 0,00; No-Action: 0,00; To-Be: 0,00
- **Implementation Cost** — As-Is: 0,00; No-Action: 0,00; To-Be: 838,04
- **Additional Operating Cost** — As-Is: 0,00; No-Action: 0,00; To-Be: 335,21
- **Net Financial Benefit** — As-Is: 0,00; No-Action: 0,00; To-Be: -1.060,36
- **Total Contribution** — As-Is: **-58.091,36**; No-Action: **-58.091,36**; To-Be: **-59.151,72**

### Financial Scenario Comparison — IDR

- **Rework-related Cost** — As-Is: 12.629.355,41; No-Action: 12.629.355,41; To-Be: 10.608.658,54
- **Net Financial Benefit** — As-Is: 0,00; No-Action: 0,00; To-Be: -18.979.303,13
- **Total Contribution** — As-Is: **-1.039.777.252,64**; No-Action: **-1.039.777.252,64**; To-Be: **-1.058.756.555,77**

Nilai IDR menggunakan kurs referensi BI sebesar IDR 17.899 per USD, dengan presisi dipertahankan sebelum pembulatan akhir.

### As-Is Interpretation

As-Is mencerminkan kinerja document verification saat ini, yaitu 17 repeated verification executions dengan rework-related cost sebesar USD 705,59. Administrative Fee Contribution keseluruhan sebesar USD -58.091,36.

### No-Action Consequences

No-Action mengasumsikan tidak ada intervensi automated verification, dengan volume dan horizon yang sama dengan As-Is.

Universitas akan tetap mengalami pola repeated verification yang ada, beban kerja tambahan staf Admissions, dan risiko keterlambatan terkait verifikasi.

Meskipun tidak membutuhkan biaya baru, masalah operasionalnya tetap belum terselesaikan.

### To-Be Interpretation

To-Be menerapkan automated document checks dengan asumsi penurunan avoidable rework sebesar 20%.

Model memperkirakan savings sebesar Rp2.020.696,87 sebelum biaya program. Setelah implementation cost dan operating cost, total contribution menjadi **USD -59.151,72 atau IDR -1.058.756.555,77**.

Dengan demikian, To-Be menghasilkan contribution lebih rendah daripada As-Is dan No-Action pada asumsi yang dipilih. Penurunan rework dalam simulasi tidak boleh ditafsirkan sebagai perbaikan yang sudah terjadi atau cash saving yang terjamin.

## 6. Recommendation, Risk, Assumptions

### Recommendation

Berdasarkan analisis finansial, **full implementation automated document verification tidak direkomendasikan** jika hanya didasarkan pada penghematan biaya langsung. Estimated savings sebesar Rp2,02 juta per tahun jauh di bawah biaya program Rp21 juta pada tahun pertama.

Jika universitas tetap ingin meningkatkan kualitas verifikasi, langkah yang disarankan adalah:

1. Mencatat alasan setiap repeated Document Verification (rework reason tracking) agar avoidable rework dapat dibedakan dari mandatory rework.
2. Menerapkan checklist kelengkapan dokumen di awal proses sebagai solusi berbiaya rendah sebelum membeli atau mengonfigurasi automation.
3. Mengidentifikasi pemeriksaan berulang yang dapat diotomatisasi tanpa melemahkan academic controls.
4. Menjalankan limited pilot hanya jika tersedia solusi dengan biaya jauh di bawah Rp10 juta per tahun, karena itu batas maksimum penghematan yang mungkin.
5. Memantau repeated verification events, processing time, administrative cost, dan service quality setelah implementasi.

Pilot harus dievaluasi sebagai eksperimen dengan biaya dan success criteria sendiri, bukan sebagai investasi yang sudah pasti menguntungkan.

### Sensitivity Analysis

- **50%** — Implementation Cost: Rp10.000.000; Savings (IDR): 1.262.935,54; Net Benefit (IDR): -14.737.064,46
- **50%** — Implementation Cost: Rp15.000.000; Savings (IDR): 1.262.935,54; Net Benefit (IDR): -19.737.064,46
- **50%** — Implementation Cost: Rp25.000.000; Savings (IDR): 1.262.935,54; Net Benefit (IDR): -29.737.064,46
- **80%** — Implementation Cost: Rp10.000.000; Savings (IDR): 2.020.696,87; Net Benefit (IDR): -13.979.303,13
- **80%** — Implementation Cost: Rp15.000.000; Savings (IDR): 2.020.696,87; Net Benefit (IDR): -18.979.303,13
- **80%** — Implementation Cost: Rp25.000.000; Savings (IDR): 2.020.696,87; Net Benefit (IDR): -28.979.303,13
- **100%** — Implementation Cost: Rp10.000.000; Savings (IDR): 2.525.871,08; Net Benefit (IDR): -13.474.128,92
- **100%** — Implementation Cost: Rp15.000.000; Savings (IDR): 2.525.871,08; Net Benefit (IDR): -18.474.128,92
- **100%** — Implementation Cost: Rp25.000.000; Savings (IDR): 2.525.871,08; Net Benefit (IDR): -28.474.128,92

Semua kombinasi menghasilkan Net Financial Benefit negatif. Hasil ini menegaskan bahwa keputusan Q07 lebih sensitif terhadap skala masalah (nilai rework yang kecil) daripada terhadap asumsi avoidable share.

### Risks and Limitations

- Dataset tidak mencatat penyebab setiap repeated verification.
- Repeated verification belum tentu merupakan kesalahan operasional.
- Avoidable share 80% belum divalidasi secara empiris.
- Sebagian repeated verification mungkin wajib untuk compliance akademik atau administratif.
- Implementation cost dan operating cost merupakan estimasi kelompok, bukan quotation.
- Pengurangan aktivitas pemrosesan belum tentu mengurangi pengeluaran kas.
- Model tidak mengasumsikan tambahan fee revenue dari automation.
- Manfaat operasional seperti konsistensi layanan belum diberi nilai finansial.
- Simulasi merupakan skenario hipotetis, bukan hasil sistem yang sudah diterapkan.

### Assumptions

- Dataset mencakup 417 admission applications dan 434 Document Verification events.
- Repeated verification = eksekusi Document Verification kedua dan seterusnya dalam satu case.
- Source duplicates sudah dihapus saat Data Cleaning.
- Avoidable share 80% dan reduction rate 20%.
- Implementation cost Rp15.000.000 (one-off) dan operating cost Rp6.000.000 per tahun.
- Horizon analisis 12 bulan; No-Action mempertahankan baseline As-Is.
- Kurs BI 13 Oktober 2026 sebesar IDR 17.899/USD.

### Conclusion

Analisis mengidentifikasi 17 repeated Document Verification pada 17 admission applications, dengan rework-related cost sebesar **USD 705,59 atau Rp12.629.355,41**.

Dengan asumsi 80% avoidable rework dan penurunan 20% melalui automated checks, estimated savings mencapai **Rp2.020.696,87 (USD 112,89)**.

Setelah implementation cost dan operating cost, Net Financial Benefit menjadi **USD -1.060,36 atau IDR -18.979.303,13**, dan break-even tahun pertama tidak dapat dicapai bahkan pada penurunan rework 100%.

Oleh karena itu, automated document verification **tidak layak secara finansial untuk full implementation** pada asumsi saat ini. Prioritasnya adalah rework reason tracking dan checklist kelengkapan dokumen berbiaya rendah, sebelum mempertimbangkan pilot automation yang jauh lebih murah.

## 7. Evidence File Paths / SQL References

### Cleaned Dataset

`01_DATA/cleaned/celonis_event_log_clean.csv`

### SQL References

`02_SQL/queries_by_question/Q04.sql`

`02_SQL/queries_by_question/Q07.sql`

`02_SQL/04_financial_analysis.sql`

`02_SQL/queries_by_question/Q10.sql` (Step 4 — final scenario comparison)

### Supporting Evidence

`03_CELONIS_EVIDENCE/Q07/Q07_rework_baseline.png`

`03_CELONIS_EVIDENCE/Q07/Q07_financial_scenario.png`

`03_CELONIS_EVIDENCE/Q07/Q07_sensitivity_analysis.png`

`03_CELONIS_EVIDENCE/Q07/Q07_break_even.png`

### Financial Documentation

`05_FINANCIAL/financial_baseline.csv`

`05_FINANCIAL/q07_scenario_comparison.csv`

`05_FINANCIAL/q07_sensitivity_analysis.csv`

`05_FINANCIAL/scenario_comparison.csv`

`05_FINANCIAL/scenario_assumptions.md`

`05_FINANCIAL/exchange_rate.csv`

`05_FINANCIAL/bank_indonesia_evidence/`

File `scenario_comparison.csv` memuat skenario gabungan Q07–Q09. Q10 menggunakan hasil tersebut untuk membandingkan proposal tanpa menghitung manfaat finansial dua kali.

### Catatan Evidence

Seluruh analisis dan evidence Q07 dihasilkan dengan DuckDB SQL terhadap cleaned event log `01_DATA/cleaned/celonis_event_log_clean.csv`.
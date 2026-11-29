# Q04 — Document Verification Rework

## 1. Evidence & Data Source

Analisis **Document Verification Rework** dilakukan untuk mengidentifikasi repeated document verification dalam proses Student Admission-to-Course Registration pada Simulated University.

Tujuan utama analisis adalah membedakan pengulangan aktivitas yang benar-benar terjadi dari source duplicates, mempelajari pola administrative rework berdasarkan karakteristik aplikasi, serta menghitung associated rework-related cost.

Analisis menggunakan DuckDB SQL terhadap cleaned event log `01_DATA/cleaned/celonis_event_log_clean.csv`, yang telah melalui Data Cleaning dan Data Validation.

Setiap `case_id` mewakili satu admission application, sedangkan setiap `event_id` merepresentasikan satu activity execution.

Periode analisis mencakup **Oktober 2025–September 2026**.

### Rework Baseline Summary

| Indicator | Result |
|---|---:|
| Total Document Verification Events | 434 |
| Total Cases Verified | 417 |
| Repeated Verification Events | 17 |
| Cases with Rework | 17 |
| Flagged Rework Events | 17 |
| Rework Case Rate | 4,08% |
| Rework-related Cost (IDR) | Rp12.629.355,41 |
| Rework-related Cost (USD) | USD 705,59 |

Repeated Document Verification diidentifikasi ketika satu admission application memiliki lebih dari satu eksekusi aktivitas Document Verification.

Eksekusi pertama dianggap sebagai initial verification, sedangkan eksekusi kedua dan seterusnya dihitung sebagai repeated verification.

Biaya rework-related dihitung hanya dari aktivitas verifikasi kedua dan seterusnya, bukan seluruh biaya Document Verification.

### Rework Pattern Analysis

Analisis terhadap 17 cases yang mengalami repeated verification menunjukkan karakteristik berikut.

| Indicator | Result |
|---|---:|
| Undergraduate Cases | 8 |
| Postgraduate Cases | 5 |
| Transfer Cases | 4 |
| Low Complexity | 6 |
| Medium Complexity | 6 |
| High Complexity | 5 |
| Rework by the Same Employee | 17 cases |
| Recorded Gap of 0 Minutes | 16 cases |
| Recorded Gap of 46 Minutes | 1 case |
| Exception Type | NULL pada seluruh repeated verification |

Seluruh 17 repeated verification memiliki `rework_flag = TRUE`.

Setiap initial verification dan repeated verification memiliki `event_id` yang berbeda. Pemeriksaan Data Quality juga menunjukkan tidak terdapat duplicate event ID dalam cleaned dataset.

Dengan demikian, repeated verification yang dianalisis merupakan aktivitas berbeda yang tercatat dalam event log, bukan pengulangan baris dengan event ID yang sama.

Namun, status sebagai aktivitas yang benar-benar tercatat belum membuktikan apakah setiap rework merupakan aktivitas yang wajib dilakukan atau dapat dihindari.

### Financial Reference

Analisis menggunakan dua representasi mata uang, yaitu USD dan IDR, berdasarkan kurs referensi Bank Indonesia tanggal **13 Oktober 2026 sebesar IDR 17.899 per USD**.

Nilai USD dan IDR tidak dijumlahkan karena merepresentasikan nominal finansial yang sama.

## 2. Descriptive Finding

### Repeated Document Verification

Hasil analisis menunjukkan bahwa terdapat **434 Document Verification events pada 417 admission applications**.

Sebanyak 17 cases memiliki dua eksekusi Document Verification.

Dengan demikian, terdapat 17 repeated verification events atau **4,08% dari seluruh verified cases**.

Rework-related cost yang tercatat mencapai:

- **IDR 12.629.355,41**
- **USD 705,59**

Angka tersebut merupakan associated processing cost dari repeated verification, bukan jumlah penghematan yang sudah terbukti dapat direalisasikan.

### Rework Execution Pattern

Pada seluruh 17 cases yang mengalami rework, verifikasi pertama memiliki `rework_flag = FALSE`, sedangkan verifikasi kedua memiliki `rework_flag = TRUE`.

Hal tersebut menunjukkan konsistensi antara repeated activity yang diidentifikasi melalui urutan event dan penandaan rework dalam cleaned dataset.

Hasil analisis juga menunjukkan bahwa seluruh repeated verification ditangani oleh karyawan yang sama dengan initial verification.

Dengan demikian, tidak ditemukan perpindahan karyawan antara eksekusi pertama dan kedua pada 17 pasangan verifikasi tersebut.

Namun, hasil ini hanya menjelaskan pola alokasi pekerjaan dan belum menunjukkan penyebab terjadinya repeated verification.

### Rework Timing Pattern

Analisis timeline menemukan dua pola jeda waktu:

| Gap Between Verifications | Cases |
|---|---:|
| 0 minutes | 16 |
| 46 minutes | 1 |
| **Total** | **17** |

Sebanyak 16 cases memiliki recorded gap sebesar 0 menit antara akhir initial verification dan awal repeated verification.

Satu case, yaitu `UNI-00372`, memiliki gap sebesar 46 menit.

Nilai gap 0 menit perlu ditafsirkan sesuai ketelitian timestamp dan perhitungan waktu pada dataset. Nilai tersebut tidak otomatis menunjukkan bahwa kedua aktivitas terjadi pada detik yang persis sama atau bahwa aktivitas kedua merupakan source duplicate.

### Rework by Case Type and Complexity

Repeated verification ditemukan pada beberapa kelompok aplikasi.

**Case Type Distribution**

| Case Type | Rework Cases |
|---|---:|
| Undergraduate | 8 |
| Postgraduate | 5 |
| Transfer | 4 |
| **Total** | **17** |

**Case Complexity Distribution**

| Complexity | Rework Cases |
|---|---:|
| Low | 6 |
| Medium | 6 |
| High | 5 |
| **Total** | **17** |

Rework tidak hanya terjadi pada satu case type atau tingkat kompleksitas tertentu.

Namun, jumlah rework pada setiap kategori belum cukup untuk menentukan kategori mana yang memiliki risiko tertinggi tanpa membandingkannya dengan jumlah seluruh cases pada kategori tersebut.

### Exception Information

Seluruh repeated verification memiliki `exception_type = NULL` dan tidak tercatat sebagai exception berdasarkan hasil analisis.

Tidak adanya informasi exception menunjukkan bahwa dataset belum menyediakan alasan operasional spesifik yang menjelaskan setiap repeated verification.

Oleh karena itu, penyebab rework belum dapat diidentifikasi hanya dari penandaan exception.

## 3. Diagnostic Reasoning

### Distinguishing Source Duplicates and Operational Rework

Dalam Process Mining, repeated activity perlu dibedakan dari duplikasi data.

**Source Duplicate** adalah pengulangan record karena masalah data quality, misalnya satu event tercatat beberapa kali meskipun hanya terjadi satu activity execution.

**Operational Rework** merupakan pelaksanaan kembali suatu aktivitas dalam business process.

Operational rework selanjutnya dapat diklasifikasikan menjadi:

- **Legitimate or Mandatory Rework:** Pengulangan yang memang diperlukan untuk memenuhi persyaratan akademik, validasi, atau kontrol administrasi.
- **Avoidable Rework:** Pengulangan yang berpotensi dicegah melalui perbaikan proses, pemeriksaan awal, atau sistem pendukung.

Hasil Data Validation menunjukkan bahwa cleaned dataset tidak memiliki duplicate event ID.

Sementara itu, 17 repeated Document Verification memiliki event ID berbeda dan `rework_flag = TRUE`.

Dengan demikian, data mendukung identifikasi 17 recorded operational rework executions.

Namun, **data belum cukup untuk menentukan apakah seluruh 17 executions merupakan mandatory rework atau avoidable rework**.

Perbedaan tersebut penting karena tidak semua aktivitas pemeriksaan ulang boleh dihilangkan demi efisiensi biaya.

### Same-Employee Rework Pattern

Seluruh repeated verification dilakukan oleh staf yang sama dengan initial verification.

Pola tersebut menunjukkan bahwa pasangan aktivitas verifikasi tidak melibatkan handover antarstaf.

Meskipun demikian, fakta bahwa staf yang sama melakukan pemeriksaan ulang tidak membuktikan bahwa individu tersebut menyebabkan rework.

Pengulangan dapat dipengaruhi oleh kondisi dokumen, perubahan informasi aplikasi, ketentuan akademik, atau kebutuhan validasi tambahan.

Oleh karena itu, investigasi penyebab rework perlu dilakukan berdasarkan alasan pemeriksaan ulang, bukan hanya berdasarkan employee ID.

### Short Rework Gap

Sebanyak 16 repeated verification memiliki recorded gap sebesar 0 menit.

Pola ini dapat menjadi indikasi adanya aktivitas pemeriksaan ulang yang terjadi segera setelah verifikasi sebelumnya.

Namun, ketelitian timestamp dan definisi waktu pada dataset perlu diperhatikan.

Gap 0 menit tidak cukup untuk membuktikan adanya data duplicate, kesalahan input, atau tindakan staf yang tidak efisien.

Pemeriksaan lebih lanjut terhadap dokumen dan riwayat validasi diperlukan untuk menjelaskan alasan operasionalnya.

### Case Type and Complexity

Rework terjadi pada Undergraduate, Postgraduate, dan Transfer applications, serta pada tingkat kompleksitas Low, Medium, dan High.

Temuan tersebut menunjukkan bahwa repeated verification tidak terbatas pada satu kelompok aplikasi.

Namun, analisis belum membuktikan hubungan kausal antara case complexity dan repeated verification.

Untuk menilai apakah jenis atau kompleksitas aplikasi meningkatkan kemungkinan rework, diperlukan perbandingan rework rate terhadap jumlah seluruh cases dalam setiap kategori.

### Missing Rework Reasons

Keterbatasan utama analisis adalah tidak tersedianya informasi alasan spesifik pengulangan pada `exception_type`.

Beberapa kemungkinan penyebab yang perlu diuji adalah:

1. Incomplete or missing documents.
2. Administrative corrections.
3. Document format or validation issues.
4. Additional academic eligibility requirements.
5. Mandatory compliance or quality verification.

Faktor-faktor tersebut merupakan hipotesis yang memerlukan validasi lebih lanjut dan bukan penyebab yang sudah terbukti melalui event log.

### Diagnostic Conclusion

Hasil Q04 membuktikan adanya repeated Document Verification sebagai aktivitas operasional yang tercatat.

Namun, analisis belum membuktikan bahwa seluruh rework bersifat tidak diperlukan atau dapat dihilangkan.

Oleh karena itu, langkah diagnostik yang paling penting adalah mengidentifikasi alasan repeated verification serta menentukan bagian biaya yang benar-benar avoidable sebelum membuat keputusan automatisasi.

## 4. Business & Financial Implication

### Administrative Workload

Repeated Document Verification menambah jumlah activity executions yang harus ditangani oleh staf administrasi.

Aktivitas tersebut dapat menggunakan processing time dan sumber daya yang berpotensi diperlukan untuk menangani admission applications lainnya.

Namun, besarnya dampak rework terhadap waiting time, calendar throughput, atau processing capacity tidak dapat dipastikan hanya dari jumlah repeated events.

Analisis tambahan terhadap waiting time, resource workload, dan throughput diperlukan untuk mengukur hubungan tersebut.

### Rework-related Cost

Total biaya repeated verification yang teridentifikasi adalah:

| Financial Indicator | Amount |
|---|---:|
| Rework-related Cost (USD) | 705,59 |
| Rework-related Cost (IDR) | 12.629.355,41 |
| Total Rework Events | 17 |
| Cases with Rework | 17 |

Rework-related cost menunjukkan biaya aktivitas verifikasi ulang yang dicatat dalam event log.

Namun, angka tersebut tidak dapat langsung diklasifikasikan sebagai cash savings.

Sebagian repeated verification mungkin harus tetap dilakukan untuk menjaga kualitas dokumen dan kelayakan akademik.

Selain itu, pengurangan jumlah aktivitas belum tentu menurunkan gaji staf atau biaya overhead jika pengeluaran tersebut tetap berlangsung.

### Connection to Q07 — Automated Document Verification

Q07 mengembangkan temuan Q04 menjadi simulasi peningkatan proses melalui automated document checks.

Simulasi Q07 menggunakan asumsi:

| Parameter | Assumption |
|---|---:|
| Rework Reduction Rate | 20% |
| Avoidable Share | 80% |
| Implementation Cost | Rp15.000.000 (USD 838,04) |
| Additional Operating Cost | Rp6.000.000 per tahun (USD 335,21) |
| Incremental Revenue | Rp0 |

Asumsi penurunan rework sebesar 20% mengikuti instruksi Q07 pada panduan dosen.

Avoidable share 80% serta biaya implementasi (konfigurasi rule checker dokumen pada workflow platform yang sudah ada) dan biaya operasional (lisensi dan maintenance Rp500.000 per bulan) merupakan estimasi kelompok, bukan vendor quotation. Rinciannya tercatat di `05_FINANCIAL/scenario_assumptions.md`.

### Estimated Avoidable Savings

Rumus simulasi adalah:

**Avoidable Cost Savings = Rework-related Cost × Avoidable Share × Rework Reduction Rate**

Dengan menggunakan baseline Q04:

**USD 705,59 × 80% × 20% ≈ USD 112,89**

Hasil model menunjukkan estimated avoidable savings:

- **USD 112,89**
- **IDR 2.020.696,87**

Angka tersebut merupakan potential savings berdasarkan asumsi.

Penghematan kas aktual hanya dapat diklaim jika universitas benar-benar dapat mengurangi expenditure yang terkait dengan aktivitas tersebut.

### Net Financial Benefit

Perhitungan manfaat finansial mengikuti:

**Net Financial Benefit = Avoidable Cost Savings + Incremental Revenue − Implementation Cost − Additional Operating Cost**

| Financial Component | USD |
|---|---:|
| Estimated Avoidable Savings | 112,89 |
| Incremental Revenue | 0,00 |
| Implementation Cost | 838,04 |
| Additional Operating Cost | 335,21 |
| **Net Financial Benefit** | **-1.060,36** |

Net Financial Benefit Q07 adalah:

- **USD -1.060,36**
- **IDR -18.979.303,13**

Hasil tersebut menunjukkan bahwa estimated savings jauh di bawah biaya implementasi dan biaya operasional. Bahkan jika seluruh avoidable rework hilang, maksimum penghematan hanya sekitar Rp10,1 juta per tahun karena rework hanya 0,51% dari total operational cost.

Karena itu, otomatisasi belum dapat dinyatakan layak secara finansial untuk full implementation berdasarkan asumsi dasar.

### Financial Interpretation

Temuan Q04 memberikan dasar untuk menghitung potensi penghematan rework pada Q07.

Namun, perhitungan finansial harus mempertimbangkan bahwa:

- Recorded rework cost berbeda dari genuinely avoidable cost.
- Legitimate rework tidak boleh dihapus hanya untuk menurunkan biaya.
- Pengurangan processing workload tidak otomatis menurunkan cash expenditure.
- Program automated verification memiliki biaya implementasi dan operasional.
- Manfaat layanan yang belum terukur tidak boleh langsung dimasukkan sebagai financial savings.

Administrative Fee Contribution yang digunakan dalam model merupakan hasil recorded administrative/registration fee revenue dikurangi operational costs, bukan audited net profit universitas.

## 5. As-Is vs No-Action vs To-Be

Q04 merupakan Diagnostic Analysis yang menjelaskan karakteristik dan biaya Document Verification Rework.

Simulasi kuantitatif perbaikannya menggunakan hasil Q07 Automated Document Verification sebagai analisis lanjutan.

### Operational Scenario Comparison

| Indicator | As-Is | No-Action | To-Be (Q07 Simulation) |
|---|---|---|---|
| Rework Cases | 17 | Diasumsikan tetap pada volume sebanding | Menargetkan penurunan avoidable rework |
| Repeated Verification Events | 17 | Pola berpotensi berlanjut | Assumed 20% reduction in avoidable rework |
| Rework-related Cost | USD 705,59 | USD 705,59 | Estimated USD 592,70 |
| Document Verification Quality | Pemeriksaan ulang tetap dilakukan | Academic controls dipertahankan | Mengurangi unnecessary checks tanpa menghilangkan mandatory checks |
| Administrative Workload | Terdapat pekerjaan verifikasi ulang | Beban kerja berulang dapat berlanjut | Berpotensi menurunkan workload yang avoidable |

Nilai estimated rework-related cost pada To-Be merupakan hasil pengurangan potential savings dari baseline berdasarkan asumsi.

Jumlah aktual repeated verification events setelah implementasi belum dapat dipastikan karena program belum diterapkan.

### Financial Scenario Comparison — USD

| Financial Indicator | As-Is | No-Action | To-Be |
|---|---:|---:|---:|
| Rework-related Cost | 705,59 | 705,59 | 592,70 |
| Avoidable Cost Savings | 0,00 | 0,00 | 112,89 |
| Incremental Revenue | 0,00 | 0,00 | 0,00 |
| Implementation Cost | 0,00 | 0,00 | 838,04 |
| Additional Operating Cost | 0,00 | 0,00 | 335,21 |
| Net Financial Benefit | 0,00 | 0,00 | -1.060,36 |
| **Total Contribution** | **-58.091,36** | **-58.091,36** | **-59.151,72** |

### Financial Scenario Comparison — IDR

| Financial Indicator | As-Is | No-Action | To-Be |
|---|---:|---:|---:|
| Net Financial Benefit | 0,00 | 0,00 | -18.979.303,13 |
| **Total Contribution** | **-1.039.777.252,64** | **-1.039.777.252,64** | **-1.058.756.555,77** |

Konversi IDR menggunakan kurs referensi Bank Indonesia tanggal 13 Oktober 2026 sebesar IDR 17.899 per USD, dengan presisi dipertahankan sebelum pembulatan akhir.

### As-Is Interpretation

As-Is menunjukkan bahwa universitas memiliki 17 repeated Document Verification executions pada 17 application cases.

Aktivitas tersebut berkaitan dengan rework-related cost sebesar USD 705,59 atau IDR 12.629.355,41.

Namun, data belum dapat menentukan berapa besar bagian biaya tersebut yang benar-benar avoidable.

### No-Action Consequences

No-Action mengasumsikan bahwa volume, pola rework, dan financial contribution tetap sebanding dengan As-Is.

Apabila tidak dilakukan perbaikan, repeated verification dapat terus menggunakan processing resources dan menyebabkan associated administrative costs.

Universitas juga berisiko mempertahankan aktivitas yang sebenarnya dapat dicegah melalui pemeriksaan awal yang lebih efektif.

Namun, No-Action tidak memerlukan implementation cost tambahan pada model ini.

Selain itu, tidak semua repeated verification merupakan masalah proses yang harus dihilangkan karena sebagian mungkin merupakan mandatory academic controls.

### To-Be Interpretation

To-Be menyimulasikan penggunaan automated document checks untuk mengurangi avoidable verification rework sebesar 20%.

Dengan asumsi 80% rework-related cost bersifat avoidable, estimated savings mencapai USD 112,89.

Setelah implementation cost Rp15.000.000 dan operating cost Rp6.000.000, Net Financial Benefit menjadi USD -1.060,36 atau IDR -18.979.303,13.

Total Administrative Fee Contribution menurun dari USD -58.091,36 menjadi USD -59.151,72.

Dengan demikian, perbaikan operasional yang disimulasikan belum menghasilkan positive financial contribution pada asumsi dasar.

Oleh karena itu, full implementation membutuhkan validasi manfaat dan biaya lebih lanjut.

## 6. Recommendation, Risk, Assumptions

### Recommendation

Berdasarkan hasil Document Verification Rework Analysis, universitas direkomendasikan untuk melakukan tindakan berikut.

1. **Early Document Completeness Check.** Memeriksa kelengkapan dokumen sejak tahap awal admission application untuk mencegah pengulangan yang berkaitan dengan dokumen tidak lengkap.

2. **Verification Checklist Standardization.** Mengembangkan checklist verifikasi yang konsisten berdasarkan persyaratan akademik dan administratif setiap jenis aplikasi.

3. **Rework Reason Tracking.** Mewajibkan pencatatan alasan repeated verification sehingga mandatory rework dapat dibedakan dari avoidable rework.

4. **Review Rework by Case Type and Complexity.** Menganalisis distribusi repeated verification berdasarkan karakteristik aplikasi serta membandingkan rework rate antargrup.

5. **Monitor Rework Cost and Processing Performance.** Memantau frekuensi rework, associated costs, processing duration, dan dampaknya terhadap alur admission.

6. **Evaluate Automated Document Validation.** Menguji pemeriksaan dokumen otomatis yang dapat membantu mendeteksi masalah administrasi tanpa mengurangi academic controls.

7. **Conduct a Limited Pilot.** Melaksanakan pilot automated verification dengan scope dan biaya terukur sebelum memutuskan full implementation.

### Risks

Risiko operasional dan finansial meliputi:

- Sebagian repeated verification merupakan mandatory academic control.
- Penghapusan verification steps yang tidak tepat dapat menurunkan validitas data mahasiswa.
- Automated checks dapat menghasilkan kesalahan validasi atau kebutuhan rework tambahan.
- Implementation dan operating costs dapat melebihi asumsi.
- Penurunan frekuensi rework belum tentu menurunkan pengeluaran kas.
- Berbagai case types dan complexities mungkin membutuhkan prosedur validasi yang berbeda.
- Rework dapat dipengaruhi oleh faktor yang belum tercatat dalam event log.
- Penghematan aktual mungkin lebih kecil daripada simulated savings.

### Assumptions

Analisis menggunakan asumsi berikut:

- Dataset mencakup 417 admission applications.
- Setiap `case_id` merepresentasikan satu admission application.
- Repeated verification diidentifikasi melalui eksekusi Document Verification kedua dan seterusnya.
- Seluruh 17 repeated verification yang teridentifikasi memiliki `rework_flag = TRUE`.
- Source duplicates telah ditangani dalam Data Cleaning dan tidak terdapat duplicate event ID pada cleaned dataset.
- Rework-related cost dihitung hanya dari repeated verification executions.
- `exception_type = NULL` menunjukkan bahwa alasan exception tidak tersedia dalam catatan tersebut.
- Recorded gap dihitung dari akhir verifikasi sebelumnya hingga awal verifikasi ulang.
- Tidak seluruh recorded rework-related cost dianggap avoidable.
- No-Action mempertahankan volume dan kondisi dasar As-Is pada horizon yang sebanding.
- Q07 menggunakan asumsi 80% avoidable share dan 20% rework reduction.
- Implementation Cost Rp15.000.000 dan Additional Operating Cost Rp6.000.000 per tahun merupakan estimasi kelompok yang didokumentasikan di `05_FINANCIAL/scenario_assumptions.md`.
- Kurs referensi menggunakan IDR 17.899/USD sesuai Bank Indonesia tanggal 13 Oktober 2026.
- Penurunan rework belum dianggap sebagai realized cash savings tanpa bukti pengurangan expenditure.

### Conclusion

Hasil Document Verification Rework Analysis menunjukkan bahwa terdapat **17 repeated verification events pada 17 dari 417 admission applications**, dengan rework case rate sebesar **4,08%**.

Associated rework-related cost mencapai **USD 705,59 atau IDR 12.629.355,41**.

Repeated verification ditemukan pada berbagai jenis dan tingkat kompleksitas aplikasi, serta seluruhnya dilakukan oleh staf yang sama dengan verifikasi sebelumnya.

Sebanyak 16 cases memiliki recorded rework gap 0 menit, sementara satu case memiliki gap 46 menit.

Namun, dataset belum menyediakan alasan spesifik untuk memastikan apakah seluruh repeated verification merupakan mandatory atau avoidable rework.

Simulasi lanjutan Q07 menunjukkan estimated avoidable savings sebesar USD 112,89 dengan Net Financial Benefit **USD -1.060,36 atau IDR -18.979.303,13** setelah implementation dan operating costs.

Karena itu, universitas disarankan memprioritaskan pencatatan alasan rework, meningkatkan pemeriksaan kelengkapan dokumen, dan menjalankan limited pilot automated verification sebelum mempertimbangkan full implementation.

Keputusan finansial harus didasarkan pada genuinely avoidable costs dan manfaat yang dapat diverifikasi tanpa mengurangi mandatory academic controls.

## 7. Evidence File Paths / SQL References

### SQL Analysis

`02_SQL/queries_by_question/Q04.sql`

### Cleaned Dataset

`01_DATA/cleaned/celonis_event_log_clean.csv`

### Q04 Evidence

`03_CELONIS_EVIDENCE/Q04/Q04_rework_summary.png`

`03_CELONIS_EVIDENCE/Q04/Q04_rework_timeline.png`

`03_CELONIS_EVIDENCE/Q04/Q04_rework_pattern.png`

### Supporting Q07 Analysis

`02_SQL/queries_by_question/Q07.sql`

`03_CELONIS_EVIDENCE/Q07/`

`02_SQL/queries_by_question/Q10.sql` (Step 4 — final scenario comparison)

### Financial Documentation

`05_FINANCIAL/financial_baseline.csv`

`05_FINANCIAL/scenario_comparison.csv`

`05_FINANCIAL/scenario_assumptions.md`

`05_FINANCIAL/exchange_rate.csv`

`05_FINANCIAL/bank_indonesia_evidence/`

### Assignment References

- Assignment Guide, page 3 — Financial Conventions and Exchange Rate.
- Assignment Guide, page 6 — Q04 Document Verification Rework.
- Assignment Guide, page 7 — Q07 Automated Document Verification.
- Assignment Guide, pages 13–16 — Rework Cost and Financial What-if Analysis.
- Assignment Guide, page 17 — Mandatory Seven-Section Answer Structure.
- Assignment Guide, pages 18 and 21 — Submission and Quality Checklist.

### Catatan Evidence

Seluruh analisis dan evidence dihasilkan dengan DuckDB SQL terhadap cleaned event log `01_DATA/cleaned/celonis_event_log_clean.csv`.

Tabel rework summary, timeline, dan pattern berasal dari output `Q04.sql` yang disajikan melalui Excel.

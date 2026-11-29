# Q03 — Administrative Delays and SLA

## 1. Evidence & Data Source

Analisis ini mengevaluasi **Administrative Delays and Service Level Agreement (SLA) Violations** dalam proses Student Admission-to-Course Registration pada Simulated University.

Tujuan utama analisis adalah mengidentifikasi aktivitas dengan waiting time, processing time, dan SLA violations yang tinggi, serta menjelaskan implikasinya terhadap administrative effectiveness, Cost per Completed Registration, dan processing capacity.

Analisis dilakukan menggunakan DuckDB SQL terhadap cleaned event log `01_DATA/cleaned/celonis_event_log_clean.csv`.

Setiap `case_id` merepresentasikan satu admission application, sedangkan setiap event merupakan satu completed activity execution.

Periode analisis mencakup **Oktober 2025–September 2026**, dengan timestamp dataset menggunakan UTC.

### Dataset Summary

| Indicator | Result |
|---|---:|
| Total Events | 5.014 |
| Total Cases | 417 |
| Unique Activities | 16 |
| Completed Registrations | 352 |
| SLA Violation Events | 205 |

Analisis menggunakan beberapa indikator utama:

- **Waiting Time:** Waktu tunggu yang tercatat sebelum aktivitas mulai diproses.
- **Processing Time:** Durasi pelaksanaan aktivitas yang tercatat pada event log.
- **SLA Violation:** Event yang ditandai melanggar batas waktu pelayanan berdasarkan kolom `sla_violation`.
- **Cost per Completed Registration:** Total administrative cost seluruh aplikasi dibagi jumlah completed registrations.
- **Processing Capacity:** Kemampuan sumber daya administratif untuk menangani aktivitas atau aplikasi selama periode tertentu.

### Waiting Time and Processing Time Analysis

Hasil Performance Analysis berdasarkan activity dan department adalah:

| Activity | Department | Avg Waiting (Minutes) | Avg Processing (Minutes) |
|---|---|---:|---:|
| Placement Test | Academic Affairs | 251,88 | 70,78 |
| Registration Fee Adjustment | Finance | 225,00 | 16,75 |
| Academic Advising | Academic Affairs | 127,65 | 42,62 |
| Financial Clearance | Finance | 106,42 | 29,80 |
| Course Selection | Registry | 95,57 | 34,47 |
| Eligibility Review | Academic Affairs | 91,01 | 48,67 |
| Registration Finalized | Registry | 87,94 | 26,14 |
| Fee Invoice Issued | Finance | 73,97 | 18,12 |

Nilai pada tabel merupakan rata-rata per event untuk masing-masing aktivitas, bukan total durasi seluruh admission application.

### SLA Violation Analysis

| Activity | Total Events | SLA Violations | Violation Rate |
|---|---:|---:|---:|
| Eligibility Review | 414 | 31 | 7,49% |
| Academic Advising | 352 | 30 | 8,52% |
| Course Selection | 352 | 24 | 6,82% |
| Financial Clearance | 352 | 22 | 6,25% |
| Registration Finalized | 352 | 21 | 5,97% |
| Fee Invoice Issued | 352 | 19 | 5,40% |
| Offer Issued | 376 | 17 | 4,52% |
| Placement Test | 49 | 7 | 14,29% |

Secara keseluruhan, terdapat **205 events dengan SLA violation** dalam cleaned dataset.

Angka tersebut merupakan jumlah event yang melanggar SLA, bukan jumlah unique admission applications yang mengalami pelanggaran.

### Financial and Capacity Indicators

| Indicator | Result |
|---|---:|
| Total Cases | 417 |
| Completed Registrations | 352 |
| Total Administrative Cost (IDR) | Rp2.454.558.960,14 |
| Total Administrative Cost (USD) | USD 137.133,86 |
| Cost per Completed Registration (IDR) | Rp6.973.178,86 |
| Cost per Completed Registration (USD) | USD 389,58 |
| Average Accumulated Processing Time per Case | 308,17 menit |
| Average Accumulated Waiting Time per Case | 722,98 menit |

Cost per Completed Registration dihitung dengan membagi total administrative cost seluruh 417 applications dengan 352 completed registrations.

Average accumulated processing time dan waiting time per case dihitung dengan menjumlahkan durasi event dalam masing-masing case, kemudian mengambil rata-rata antarcase.

Kedua indikator tersebut **tidak otomatis sama dengan calendar throughput time**, terutama jika terdapat aktivitas paralel atau waktu tunggu yang saling tumpang tindih.

## 2. Descriptive Finding

### Activities with High Waiting Time

Hasil Performance Analysis menunjukkan adanya perbedaan waiting time yang cukup besar antaraktivitas administratif.

**Placement Test** memiliki average waiting time tertinggi, yaitu **251,88 menit**, dengan average processing time sebesar 70,78 menit.

Aktivitas ini hanya memiliki 49 events, sehingga interpretasinya perlu mempertimbangkan jumlah observasi dan karakteristik aplikasi yang membutuhkan Placement Test.

**Registration Fee Adjustment** memiliki average waiting time sebesar **225,00 menit**, tetapi hanya mencakup empat events.

Karena jumlah observasinya sangat kecil, hasil tersebut belum cukup untuk menyimpulkan bahwa Registration Fee Adjustment merupakan bottleneck sistematis pada keseluruhan proses.

Pada aktivitas dengan volume lebih besar, waiting time yang menonjol ditemukan pada:

| Activity | Total Events | Avg Waiting (Minutes) |
|---|---:|---:|
| Academic Advising | 352 | 127,65 |
| Financial Clearance | 352 | 106,42 |
| Course Selection | 352 | 95,57 |
| Eligibility Review | 414 | 91,01 |
| Registration Finalized | 352 | 87,94 |

Academic Advising memiliki average waiting time tertinggi di antara aktivitas utama dengan ratusan executions.

Financial Clearance dan Course Selection juga menunjukkan waiting time yang lebih tinggi daripada rata-rata durasi pemrosesan aktivitas masing-masing.

### Accumulated Waiting Time

Sebagai analisis pendukung, Bottleneck Baseline pada Q08 menunjukkan tiga aktivitas dengan accumulated waiting time tertinggi.

| Activity | Total Waiting (Minutes) | SLA Violations |
|---|---:|---:|
| Academic Advising | 44.933 | 30 |
| Eligibility Review | 37.677 | 31 |
| Financial Clearance | 37.459 | 22 |
| **Total** | **120.069** | **83** |

Ketiga aktivitas tersebut menjadi target utama analisis Staff Scheduling Optimization pada Q08.

Perlu diperhatikan bahwa average waiting time yang tinggi tidak selalu menunjukkan bahwa seluruh events mengalami keterlambatan yang sama. Distribusi waiting time, termasuk median, percentile, dan outliers, perlu diperiksa sebelum menentukan prioritas operasional.

### SLA Violation Findings

Dari sisi jumlah SLA violations, aktivitas dengan pelanggaran terbanyak adalah:

- Eligibility Review: 31 events.
- Academic Advising: 30 events.
- Course Selection: 24 events.
- Financial Clearance: 22 events.
- Registration Finalized: 21 events.

Eligibility Review mencatat jumlah pelanggaran terbanyak, sedangkan Placement Test memiliki violation rate sebesar **14,29%** pada 49 events.

Perbedaan antara jumlah pelanggaran dan violation rate penting karena aktivitas dengan volume kecil dapat memiliki persentase pelanggaran tinggi, tetapi dampak totalnya berbeda dibandingkan aktivitas dengan volume ratusan events.

### Overall Delay Findings

Rata-rata akumulasi waiting time per case mencapai **722,98 menit**, sedangkan rata-rata akumulasi processing time sebesar **308,17 menit**.

Hasil ini menunjukkan bahwa recorded waiting time merupakan komponen yang penting dalam evaluasi durasi administratif.

Namun, angka tersebut tidak boleh langsung dijumlahkan atau dianggap sebagai calendar throughput time tanpa memeriksa urutan dan kemungkinan overlap antaraktivitas.

## 3. Diagnostic Reasoning

### Relationship between Waiting and Processing Time

Perbedaan antara waiting time dan processing time menunjukkan bahwa sejumlah aktivitas mengalami waktu tunggu yang lebih panjang dibandingkan waktu pelaksanaan aktivitasnya.

Sebagai contoh:

| Activity | Avg Waiting | Avg Processing |
|---|---:|---:|
| Academic Advising | 127,65 menit | 42,62 menit |
| Financial Clearance | 106,42 menit | 29,80 menit |
| Course Selection | 95,57 menit | 34,47 menit |
| Eligibility Review | 91,01 menit | 48,67 menit |

Pada Academic Advising, average waiting time hampir tiga kali average processing time.

Pada Financial Clearance, average waiting time juga jauh lebih tinggi daripada average processing time.

Pola tersebut mengindikasikan perlunya investigasi terhadap aktivitas yang menunggu sebelum dapat diproses.

Namun, perbedaan durasi ini **belum membuktikan bahwa keterlambatan disebabkan oleh kekurangan staf**.

### Possible Sources of Administrative Delays

Beberapa faktor yang mungkin berkaitan dengan waiting time dan SLA violations adalah:

1. **Queue and Workload Distribution:** Pekerjaan dapat terkonsentrasi pada periode atau aktivitas tertentu.
2. **Staff Allocation:** Jumlah atau ketersediaan staf dapat berbeda dari kebutuhan pemrosesan.
3. **Interdepartmental Handover:** Aktivitas mungkin perlu menunggu penyelesaian pekerjaan dari departemen lain.
4. **Case Complexity:** Aplikasi yang lebih kompleks dapat membutuhkan pemeriksaan atau persetujuan tambahan.
5. **Administrative Dependencies:** Beberapa aktivitas hanya dapat dimulai setelah tahapan lain selesai.
6. **Scheduling and Prioritization:** Penjadwalan atau prioritas pemrosesan dapat memengaruhi urutan pelayanan.

Faktor-faktor tersebut merupakan hipotesis diagnostik dan membutuhkan analisis lanjutan untuk menentukan penyebab sebenarnya.

### Placement Test and Registration Fee Adjustment

Placement Test mempunyai average waiting time tertinggi, tetapi hanya mencakup 49 events.

Aktivitas tersebut dapat berkaitan dengan persyaratan akademik tambahan yang berlaku pada kelompok aplikasi tertentu.

Oleh karena itu, evaluasi Placement Test harus mempertimbangkan program studi, case complexity, dan academic requirements.

Registration Fee Adjustment hanya memiliki empat events.

Walaupun average waiting time-nya mencapai 225 menit, ukuran sampel yang kecil membatasi kemampuan analisis untuk menyimpulkan pola keterlambatan yang konsisten.

Kedua aktivitas ini sebaiknya dianalisis secara terpisah dari aktivitas utama dengan volume besar.

### SLA Violations and Administrative Performance

SLA violations menunjukkan bahwa sejumlah aktivitas tidak memenuhi service-level threshold yang tercatat dalam dataset.

Namun, adanya SLA violation tidak secara otomatis menunjukkan biaya tambahan yang dapat dihindari.

Konsekuensi finansial perlu ditelusuri melalui mekanisme yang lebih jelas, misalnya tambahan overtime yang benar-benar terjadi, repeated work, atau pengeluaran lain yang berkaitan dengan keterlambatan.

Data saat ini belum membuktikan besarnya biaya yang secara langsung disebabkan oleh setiap SLA violation.

### Diagnostic Limitations

Hasil Q03 menunjukkan pola waiting time, processing time, dan SLA violations, tetapi belum membuktikan hubungan kausal antara keterlambatan dan kondisi staf.

Analisis yang lebih terarah diperlukan untuk:

- Menguji workload dan resource allocation pada Q05.
- Memeriksa pengaruh throughput dan case complexity pada Q06.
- Mengevaluasi staffing alternatives melalui what-if simulation pada Q08.

## 4. Business & Financial Implication

### Implications for Administrative Effectiveness

Waiting time yang tinggi dapat memengaruhi kecepatan pelayanan mahasiswa dan efektivitas proses administratif.

Aktivitas dengan antrean panjang berpotensi memperlambat kemajuan aplikasi menuju tahapan berikutnya.

Apabila keterlambatan berlangsung pada aktivitas yang menjadi dependency bagi aktivitas berikutnya, waktu penyelesaian admission application dapat meningkat.

Namun, besarnya pengaruh waiting time terhadap calendar throughput harus diuji berdasarkan urutan aktivitas dan case-level timing.

### Cost per Completed Registration

Financial baseline menunjukkan:

| Financial Indicator | USD | IDR |
|---|---:|---:|
| Total Administrative Fee Revenue | 79.042,50 | 1.414.781.707,50 |
| Total Operational Cost | 137.133,86 | 2.454.558.960,14 |
| **Administrative Fee Contribution** | **-58.091,36** | **-1.039.777.252,64** |

Dengan 352 completed registrations:

**Cost per Completed Registration = Total Operational Cost / Completed Registrations**

Cost per Completed Registration = Rp2.454.558.960,14 / 352

**Cost per Completed Registration = Rp6.973.178,86 atau sekitar USD 389,58**

Biaya tersebut mencakup seluruh administrative cost, termasuk biaya pada aplikasi yang tidak mencapai Registration Finalized.

### Relationship between Delays and Cost

Waiting time yang tinggi dapat menandakan risiko ketidakseimbangan antrean atau pemanfaatan sumber daya.

Namun, **waiting time bukan komponen biaya tambahan yang otomatis dapat dikonversi menjadi cash savings**.

Sebagai contoh, apabila waktu tunggu berkurang tetapi employee wages dan overhead tetap sama, penghematan kas belum tentu terjadi.

Biaya administrasi baru dapat berkurang apabila terdapat pengeluaran yang benar-benar dapat dihindari, seperti overtime yang dapat dikurangi atau aktivitas pemrosesan ulang yang tidak lagi diperlukan.

Oleh karena itu, Cost per Completed Registration tidak dapat secara langsung dikaitkan secara kausal dengan waiting time hanya berdasarkan hasil Q03.

### Relationship with Processing Capacity

Waiting time yang tinggi dapat mengindikasikan adanya hambatan terhadap kelancaran proses dan pemanfaatan sumber daya.

Akan tetapi, pengurangan waiting time tidak selalu meningkatkan kapasitas pemrosesan aktual.

Processing capacity bergantung pada faktor-faktor seperti:

- Durasi aktivitas yang benar-benar membutuhkan pekerjaan staf.
- Jumlah staf yang tersedia.
- Jam kerja dan jadwal pelayanan.
- Keahlian dan kewenangan staf.
- Beban kerja serta kedatangan aplikasi.
- Dependencies antara aktivitas.

Dataset belum menyediakan informasi staffing availability dan employee shifts yang cukup untuk menghitung kapasitas maksimum secara pasti.

Oleh karena itu, analisis Q03 mengidentifikasi area risiko kapasitas, bukan mengukur secara langsung tambahan kapasitas atau registrasi yang dapat dihasilkan.

### Financial Implication of Improvement

Perbaikan administratif dapat memberikan manfaat bisnis berupa waiting time yang lebih singkat, SLA compliance yang lebih baik, dan pelayanan mahasiswa yang lebih konsisten.

Namun, manfaat tersebut belum tentu menghasilkan tambahan revenue atau penghematan biaya.

Simulasi Q08 menunjukkan contoh trade-off:

- Staff Reallocation mengasumsikan penurunan waiting time sebesar 10% pada tiga aktivitas prioritas tanpa tambahan paid labor hours dalam model.
- Temporary Overtime mengasumsikan penurunan waiting time sebesar 20%, tetapi membutuhkan additional labor cost sekitar USD 43.405,45.

Kedua hasil tersebut merupakan asumsi what-if, bukan dampak yang sudah terukur setelah implementasi.

Analisis ini menunjukkan pentingnya memperhitungkan biaya intervensi sebelum menyimpulkan bahwa pengurangan waiting time akan memperbaiki Administrative Fee Contribution.

Administrative Fee Contribution dalam dataset tidak sama dengan audited net profit universitas, karena pendapatan yang dicatat hanya administrative/registration fees.

## 5. As-Is vs No-Action vs To-Be

Q03 termasuk Descriptive Analysis, sehingga skenario To-Be digunakan sebagai rekomendasi awal yang dijelaskan lebih lanjut melalui Prescriptive Analysis Q08.

### Operational Scenario Comparison

| Indicator | As-Is | No-Action | To-Be (Proposed) |
|---|---|---|---|
| Waiting Time | Placement Test: 251,88 menit; Academic Advising: 127,65 menit | Pola waiting time diasumsikan berlanjut | Mengurangi antrean yang benar-benar dapat ditangani |
| SLA Violations | 205 events | Risiko pelanggaran tetap ada | Monitoring dan penanganan keterlambatan lebih awal |
| Processing Time | Akumulasi rata-rata 308,17 menit per case | Kebutuhan pemrosesan diperkirakan tetap | Evaluasi koordinasi dan alokasi pekerjaan |
| Cost per Completed Registration | Rp6.973.178,86 | Berpotensi tetap tinggi pada kondisi sebanding | Mengendalikan biaya tambahan dan aktivitas yang genuinely avoidable |
| Processing Capacity | Kapasitas maksimum belum terukur | Hambatan pelayanan berpotensi tetap terjadi | Menguji pengaturan beban kerja berdasarkan kapasitas aktual |
| Service Quality | Terdapat waiting time dan SLA violations | Potensi keterlambatan layanan berlanjut | Meningkatkan konsistensi layanan tanpa mengurangi academic controls |

### As-Is Interpretation

Pada kondisi As-Is, terdapat 205 event SLA violations dan perbedaan waiting time yang besar antaraktivitas.

Academic Advising, Financial Clearance, dan Eligibility Review merupakan aktivitas penting untuk investigasi lebih lanjut karena volume dan accumulated waiting time yang tinggi.

Cost per Completed Registration mencapai Rp6.973.178,86, yang mencakup seluruh operational cost pada 417 applications.

### No-Action Consequences

No-Action mengasumsikan bahwa pola operasional, volume, dan horizon analisis tetap sebanding dengan As-Is.

Jika tidak dilakukan perbaikan, universitas berisiko terus mengalami:

- Waiting time yang tinggi pada aktivitas prioritas.
- SLA violations yang belum ditangani.
- Ketidakseimbangan beban kerja yang mungkin terjadi.
- Potensi keterlambatan kemajuan aplikasi.
- Tekanan pada kualitas dan konsistensi pelayanan administratif.

Namun, No-Action tidak menimbulkan biaya implementasi baru dalam model.

Tidak ada klaim bahwa seluruh waiting time dan SLA violations akan menghasilkan kerugian finansial tambahan dengan jumlah tertentu.

### To-Be Interpretation

To-Be menekankan evaluasi antrean dan penjadwalan staf yang lebih efektif, dengan mempertahankan persyaratan akademik.

Sebagai analisis lanjutan, Q08 menguji dua alternatif untuk Academic Advising, Eligibility Review, dan Financial Clearance.

| Q08 What-if Scenario | Assumed Waiting Reduction | Estimated Waiting Saved |
|---|---:|---:|
| Staff Reallocation | 10% | 12.006,90 menit |
| Temporary Overtime | 20% | 24.013,80 menit |

Angka tersebut merupakan hasil simulasi berdasarkan asumsi, bukan hasil observasi setelah intervensi.

Staff Reallocation tidak memiliki tambahan paid labor cost yang dimodelkan, tetapi biaya transisi dan implementasi belum diketahui.

Temporary Overtime membutuhkan additional labor cost sebesar USD 43.405,45, sehingga tidak dapat dinilai layak hanya berdasarkan waiting time reduction.

Dengan demikian, To-Be yang direkomendasikan pada Q03 adalah **evaluasi dan pilot perbaikan scheduling terlebih dahulu**, bukan otomatis menambah staf atau overtime.

## 6. Recommendation, Risk, Assumptions

### Recommendation

Berdasarkan hasil Administrative Delays and SLA Analysis, universitas direkomendasikan untuk melakukan tindakan berikut:

1. **Prioritize High-Volume Bottlenecks.** Memprioritaskan Academic Advising, Financial Clearance, dan Eligibility Review untuk investigasi antrean karena aktivitas tersebut memiliki accumulated waiting time yang tinggi.

2. **Improve Waiting Time Monitoring.** Memantau waiting time berdasarkan activity, department, case type, dan periode waktu untuk mengidentifikasi pola keterlambatan.

3. **Strengthen SLA Monitoring.** Mengembangkan monitoring SLA violations, khususnya pada Eligibility Review, Academic Advising, Course Selection, dan Financial Clearance.

4. **Evaluate Staff Scheduling.** Memeriksa kesesuaian antara workload arrival patterns, staff availability, dan penjadwalan kerja sebelum memutuskan redistribusi staf.

5. **Improve Interdepartmental Coordination.** Meninjau handover serta dependencies antara Admissions, Academic Affairs, Finance, dan Registry untuk mengurangi potensi administrative delays.

6. **Investigate Low-Volume Outliers.** Mengevaluasi Placement Test dan Registration Fee Adjustment secara terpisah karena average waiting time yang tinggi tidak diikuti jumlah observasi yang besar.

7. **Monitor Cost per Completed Registration.** Menghubungkan operational performance dengan administrative cost dan completed registrations tanpa mengasumsikan adanya penghematan kas yang belum terbukti.

8. **Run a Limited Scheduling Pilot.** Menguji perbaikan penjadwalan pada aktivitas prioritas, mengukur dampak terhadap waiting time dan SLA, serta mencatat seluruh implementation dan operating costs.

### Risks

Risiko yang perlu diperhatikan meliputi:

- Penambahan staf atau overtime dapat meningkatkan labor cost.
- Staff reallocation dapat menimbulkan delay pada aktivitas lain.
- Tidak semua staf memiliki kualifikasi dan kewenangan yang dapat dipertukarkan.
- Pengurangan waiting time belum tentu menghasilkan cash savings.
- Percepatan aktivitas tidak boleh mengurangi academic controls.
- Case complexity dan kebutuhan layanan berbeda antaraplikasi.
- Aktivitas dengan jumlah event kecil dapat menghasilkan average waiting time yang tidak representatif.
- Penurunan waktu tunggu tidak otomatis menghasilkan tambahan completed registrations.
- Biaya implementasi dan perubahan operasional dapat lebih tinggi daripada manfaat yang diperoleh.

### Assumptions

Analisis menggunakan asumsi berikut:

- Dataset mencakup 5.014 events dan 417 admission applications.
- Satu `case_id` mewakili satu admission application.
- Waiting time mengikuti nilai `waiting_time_minutes` dalam cleaned event log.
- Processing time mengikuti nilai `activity_duration_minutes`.
- SLA violation ditentukan berdasarkan kolom `sla_violation`.
- Completed registration diidentifikasi melalui aktivitas Registration Finalized.
- Average waiting dan processing time per case merupakan akumulasi event-level durations, bukan otomatis calendar throughput.
- Periode simulasi mencakup Oktober 2025–September 2026.
- Timestamp menggunakan UTC.
- Perhitungan finansial menggunakan USD dan IDR dengan kurs referensi Bank Indonesia tanggal 13 Oktober 2026 sebesar IDR 17.899/USD.
- No-Action mempertahankan volume dan kondisi dasar As-Is.
- Skenario To-Be Q08 menggunakan waiting time reduction assumptions sebesar 10% dan 20%.
- Penurunan waiting time belum dianggap sebagai penghematan kas atau tambahan processing capacity yang terbukti.

### Conclusion

Hasil Administrative Delays and SLA Analysis menunjukkan adanya perbedaan waiting time, processing time, dan tingkat SLA violations pada aktivitas administratif Simulated University.

Placement Test memiliki average waiting time tertinggi sebesar **251,88 menit**, tetapi hanya mencakup 49 events.

Pada aktivitas dengan volume tinggi, Academic Advising dan Financial Clearance menunjukkan average waiting time yang signifikan.

Eligibility Review mencatat jumlah SLA violations tertinggi, yaitu **31 events**, sedangkan total seluruh SLA violations mencapai **205 events**.

Cost per Completed Registration sebesar **Rp6.973.178,86 atau sekitar USD 389,58** menunjukkan besarnya administrative cost yang dialokasikan terhadap completed registrations.

Namun, angka tersebut tidak membuktikan bahwa waiting time merupakan penyebab langsung tingginya biaya.

Untuk meningkatkan efektivitas administrasi, universitas sebaiknya memprioritaskan waiting time dan SLA monitoring, evaluasi resource allocation, serta perbaikan koordinasi antarbagian.

Analisis lanjutan Q05 dan Q08 diperlukan untuk menguji resource bottlenecks, operational feasibility, dan financial implications dari staffing optimization.

## 7. Evidence File Paths / SQL References

### SQL Analysis

`02_SQL/queries_by_question/Q03.sql`

### Cleaned Dataset

`01_DATA/cleaned/celonis_event_log_clean.csv`

### Q03 Evidence

`03_CELONIS_EVIDENCE/Q03/Q03_performance_results.png`

`03_CELONIS_EVIDENCE/Q03/Q03_cost_per_completion.png`

### Performance Analysis Evidence

`03_CELONIS_EVIDENCE/performance_analysis/Q03_waiting_time.png`

`03_CELONIS_EVIDENCE/performance_analysis/Q03_sla_analysis.png`

### Supporting Analysis

`02_SQL/queries_by_question/Q05.sql`

`02_SQL/queries_by_question/Q06.sql`

`02_SQL/queries_by_question/Q08.sql`

`03_CELONIS_EVIDENCE/Q08/Q08_queue_analysis.png`

`03_CELONIS_EVIDENCE/Q08/Q08_financial_scenario.png`

### Financial Documentation

`05_FINANCIAL/financial_baseline.csv`

`05_FINANCIAL/scenario_comparison.csv`

`05_FINANCIAL/scenario_assumptions.md`

`05_FINANCIAL/exchange_rate.csv`

### Assignment References

- Assignment Guide, page 3 — Financial Conventions and BI Exchange Rate.
- Assignment Guide, page 5 — Q03 Administrative Delays and SLA.
- Assignment Guide, page 7 — Q08 Staff Scheduling Optimization.
- Assignment Guide, pages 14–16 — Financial What-if Analysis and Decision Logic.
- Assignment Guide, page 17 — Mandatory Seven-Section Answer Structure.
- Assignment Guide, pages 18 and 21 — Submission Structure and Quality Checklist.

### Catatan Evidence

Seluruh analisis dan evidence dihasilkan dengan DuckDB SQL terhadap cleaned event log `01_DATA/cleaned/celonis_event_log_clean.csv`.

Grafik waiting time dan SLA berasal dari output `Q03.sql` yang disajikan melalui Excel.

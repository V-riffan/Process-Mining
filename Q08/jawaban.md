# Q08 — Staff Scheduling Optimization

## Jawaban Singkat

Rancangan yang diuji adalah staff reallocation, misalnya staggered shift, pada tiga aktivitas dengan waiting time tertinggi: Academic Advising, Eligibility Review, dan Financial Clearance, dengan baseline 120.069 menit. Dengan asumsi reduction 10%, waiting time turun 12.006,90 menit tanpa tambahan jam berbayar, dengan net benefit USD 0. Alternatif temporary overtime dengan reduction 20% menurunkan waiting time 24.013,80 menit, tetapi membutuhkan 986 jam kerja tambahan dengan extra labor cost Rp776.914.149,55 (USD 43.405,45), sehingga contribution turun menjadi -Rp1.816.691.402,19. Tidak ada biaya yang diklaim sebagai savings, karena penurunan waiting time tidak otomatis mengurangi pengeluaran kas. Potential processing benefit berupa waktu tunggu lebih pendek dan SLA compliance yang lebih baik perlu dibuktikan melalui pilot setelah jadwal kerja dan zona waktu divalidasi.

## 1. Evidence & Data Source

Analisis menggunakan cleaned event log periode **Oktober 2025–September 2026**. Setiap `case_id` mewakili satu admission application.

Dataset utama adalah `01_DATA/cleaned/celonis_event_log_clean.csv`, yang berisi **5.014 events dari 417 admission applications**.

Analisis dilakukan menggunakan DuckDB SQL pada `02_SQL/queries_by_question/Q08.sql`, meliputi Bottleneck Baseline Analysis, Employee Workload Analysis, Department Staffing Analysis, Time-Based Queue Analysis, End-of-Day Queue Diagnostic, Staffing Alternatives, dan Financial Scenario Comparison.

Timestamp dataset menggunakan **UTC**. Oleh karena itu, kelompok jam dan hari pada time-based analysis dibaca sebagai waktu UTC, bukan langsung dianggap sebagai jam operasional lokal universitas.

Analisis finansial menggunakan kurs referensi Bank Indonesia tanggal **13 Oktober 2026 sebesar IDR 17.899 per USD**, sebagaimana didokumentasikan dalam `05_FINANCIAL/exchange_rate.csv`.

## 2. Descriptive Finding

### Administrative Bottleneck Baseline

Tiga aktivitas dengan accumulated waiting time tertinggi adalah:

- **Academic Advising** — Department: Academic Affairs; Assigned Employees: 2; Total Waiting (menit): 44.933; Average Waiting (menit): 127,65; Median Waiting (menit): 0; SLA Violations: 30
- **Eligibility Review** — Department: Academic Affairs; Assigned Employees: 2; Total Waiting (menit): 37.677; Average Waiting (menit): 91,01; Median Waiting (menit): 0; SLA Violations: 31
- **Financial Clearance** — Department: Finance; Assigned Employees: 2; Total Waiting (menit): 37.459; Average Waiting (menit): 106,42; Median Waiting (menit): 0; SLA Violations: 22
- **Total** — Total Waiting (menit): **120.069**; SLA Violations: **83**

Academic Advising memiliki accumulated waiting time tertinggi, diikuti Eligibility Review dan Financial Clearance. Ketiganya menjadi target simulasi Q08.

Median waiting time pada ketiga aktivitas adalah **0 menit**. Karena nilai waiting time tidak negatif, hasil tersebut menunjukkan bahwa setidaknya separuh observasi pada masing-masing aktivitas memiliki waiting time nol.

Perbedaan antara median nol dan average waiting time yang lebih tinggi menunjukkan bahwa distribusi waiting time tidak merata. Median saja tidak menjelaskan berapa banyak event yang mengalami penantian panjang atau penyebabnya.

Assigned employees merupakan jumlah employee IDs berbeda yang tercatat menangani aktivitas sepanjang periode analisis. Angka ini bukan jumlah staf yang pasti tersedia secara bersamaan pada setiap jam.

### Employee Workload and Department Staffing

- **Admissions Officer** — Employees: 3; Total Work (menit): 32.955; Total Waiting (menit): 45.569; SLA Violations: 31
- **Registrar** — Employees: 2; Total Work (menit): 26.171; Total Waiting (menit): 76.033; SLA Violations: 51
- **Bursar** — Employees: 2; Total Work (menit): 24.448; Total Waiting (menit): 83.119; SLA Violations: 53
- **Academic Reviewer** — Employees: 2; Total Work (menit): 23.617; Total Waiting (menit): 50.019; SLA Violations: 38
- **Academic Advisor** — Employees: 2; Total Work (menit): 15.001; Total Waiting (menit): 44.933; SLA Violations: 30

Bursar dan Registrar mencatat accumulated waiting time dan SLA violations yang tinggi. Academic Advisor menangani Academic Advising, yaitu aktivitas dengan total waiting time tertinggi dalam analisis.

Total work minutes merupakan akumulasi recorded activity processing duration, bukan total jam kerja tersedia, kehadiran, atau utilisasi karyawan.

Waiting time yang dikaitkan dengan employee juga merupakan waiting time aktivitas yang ditanganinya. Nilai tersebut tidak otomatis menunjukkan bahwa employee sedang sibuk, menganggur, atau tidak tersedia.

### Time-Based Queue Diagnostic

Analisis mengelompokkan event berdasarkan department, activity, hari, dan jam ketika aktivitas siap diproses melalui `activity_ready_time`.

- **Total Events:** 5.014
- **Events dengan Waiting Time > 0:** 303
- **Median Waiting Time:** 0 menit
- **Total Waiting Time:** 301.484 menit
- **Events dengan Ready Time pukul ≥16.00 UTC:** 514
- **Porsi Total Waiting Time dari Events Ready ≥16.00 UTC:** **98,64%**
- **Porsi Total Waiting Time dari Events Ready Jumat ≥16.00 UTC:** **49,07%**
- **SLA Violations pada Events Ready ≥16.00 UTC:** **202 dari 205**

Angka **98,64%** merupakan porsi dari total waiting minutes yang terkait dengan event yang ready pukul 16.00 UTC atau lebih. Angka ini bukan persentase seluruh event dan tidak berarti seluruh durasi penantiannya berlangsung pada jam tersebut.

Angka **49,07%** menggunakan denominator yang sama, yaitu total waiting time seluruh dataset.

Pada tiga aktivitas prioritas, porsi waiting time yang berasal dari event ready pukul ≥16.00 UTC adalah:

- **Academic Advising:** 97,8%
- **Eligibility Review:** 94,3%
- **Financial Clearance:** 99,9%

Hasil tersebut menunjukkan konsentrasi waiting time yang kuat berdasarkan jam aktivitas siap diproses.

Namun, dataset tidak menyediakan jadwal shift, kalender layanan, atau zona waktu operasional lokal yang terverifikasi. Karena itu, pukul 16.00 UTC belum dapat ditetapkan sebagai akhir jam kerja universitas.

Nama **End-of-Day Queue Diagnostic** pada SQL digunakan sebagai label pemeriksaan pola waktu, bukan bukti bahwa akhir shift telah diketahui.

## 3. Diagnostic Reasoning

### Hipotesis Cakupan Jam Layanan

Konsentrasi waiting time pada event ready ≥16.00 UTC mendukung pemeriksaan lebih lanjut terhadap kemungkinan ketidaksesuaian antara waktu pekerjaan siap diproses dan ketersediaan layanan.

Salah satu hipotesisnya adalah pekerjaan menunggu sampai periode layanan berikutnya. Porsi waiting time pada kelompok Jumat juga mendukung perlunya pemeriksaan kemungkinan penantian lintas hari atau akhir pekan.

Namun, pola tersebut **belum membuktikan bahwa cakupan shift merupakan penyebab utama bottleneck**. Tanpa kalender layanan dan data availability, analisis tidak dapat memastikan bahwa semua pekerjaan tersebut menunggu karena staf telah selesai bekerja atau baru diproses pada Senin.

### Recorded Workload Bukan Utilisasi

Terdapat perbedaan volume pekerjaan antarstaf. Sebagai contoh, EMP-011 menangani 187 events dengan average waiting time 90,65 menit, sedangkan EMP-010 menangani 872 events dengan average waiting time 75,88 menit.

Perbedaan ini menunjukkan bahwa volume event lebih rendah tidak selalu disertai waiting time lebih rendah.

Namun, data tersebut **tidak cukup untuk menyatakan EMP-011 memiliki utilisasi rendah atau kapasitas menganggur**. Perbandingan utilisasi memerlukan informasi jam kerja tersedia, tugas di luar event log, kompleksitas pekerjaan, dan pembagian tanggung jawab.

Karena itu, pemilihan staf untuk reallocation tidak boleh hanya didasarkan pada jumlah event yang lebih sedikit.

### Faktor Lain yang Perlu Diperiksa

Selain cakupan layanan, waiting time dapat berkaitan dengan dependencies antaraktivitas, interdepartmental handovers, case complexity, prioritas antrean, keahlian staf, atau konsentrasi kedatangan pekerjaan pada waktu tertentu.

Pola waiting time berdasarkan jam juga tidak menyingkirkan kemungkinan workload overload. Beban kerja dapat berubah menurut waktu dan jenis aktivitas.

Kesimpulan diagnostik yang dapat dipertahankan adalah:

**Waiting time terkonsentrasi pada aktivitas tertentu dan kelompok ready time ≥16.00 UTC. Penyebabnya masih perlu diuji menggunakan informasi operasional tambahan.**

Staff reallocation diperlakukan sebagai hipotesis intervensi. Perpindahan pekerjaan harus mempertimbangkan kualifikasi, hak akses, dan kewenangan akademik maupun finansial.

## 4. Business & Financial Implication

### Staffing Alternatives

- **No-Action** — Deskripsi: Mempertahankan kondisi staffing dalam baseline; Assumed Waiting Reduction: 0%
- **Staff Reallocation** — Deskripsi: Menyesuaikan penugasan atau jadwal staf yang memenuhi syarat; Assumed Waiting Reduction: 10%
- **Temporary Overtime** — Deskripsi: Menambah jam kerja pada aktivitas target; Assumed Waiting Reduction: 20%

Persentase reduction merupakan asumsi what-if, bukan hasil observasi atau efek kausal yang telah tervalidasi.

Salah satu bentuk Staff Reallocation yang dapat diuji adalah **staggered shift**, yaitu pengaturan jam mulai dan selesai kerja yang berbeda antarkaryawan tanpa otomatis menambah total paid labor hours.

Contoh jadwal 10.00–18.00 hanya dapat dipertimbangkan setelah zona waktu operasional, jam kerja aktual, dan kebutuhan layanan dikonfirmasi. Jadwal tersebut bukan kesimpulan langsung dari pola ≥16.00 UTC dan bukan rekomendasi untuk langsung memindahkan staf tertentu.

Asumsi reduction 10% tidak diklaim sebagai estimasi konservatif yang sudah terbukti. Besarnya konsentrasi waiting time pada satu kelompok jam tidak menunjukkan berapa persen penantian yang dapat dihilangkan melalui perubahan jadwal.

### Estimated Waiting Time Effect

- **Academic Advising** — Scenario: Staff Reallocation; Waiting Time Saved (menit): 4.493,30; Waiting Hours Saved: 74,89
- **Academic Advising** — Scenario: Temporary Overtime; Waiting Time Saved (menit): 8.986,60; Waiting Hours Saved: 149,78
- **Eligibility Review** — Scenario: Staff Reallocation; Waiting Time Saved (menit): 3.767,70; Waiting Hours Saved: 62,80
- **Eligibility Review** — Scenario: Temporary Overtime; Waiting Time Saved (menit): 7.535,40; Waiting Hours Saved: 125,59
- **Financial Clearance** — Scenario: Staff Reallocation; Waiting Time Saved (menit): 3.745,90; Waiting Hours Saved: 62,43
- **Financial Clearance** — Scenario: Temporary Overtime; Waiting Time Saved (menit): 7.491,80; Waiting Hours Saved: 124,86

- **Assumed Waiting Reduction** — Staff Reallocation: 10%; Temporary Overtime: 20%
- **Estimated Waiting Minutes Saved** — Staff Reallocation: 12.006,90; Temporary Overtime: 24.013,80
- **Estimated Waiting Hours Saved** — Staff Reallocation: 200,12; Temporary Overtime: 400,23
- **Additional Labor Hours** — Staff Reallocation: 0; Temporary Overtime: 986

Perhitungan menggunakan:

**Estimated Waiting Minutes Saved = Baseline Waiting Minutes × Assumed Waiting Reduction**

Baseline ketiga aktivitas adalah 120.069 menit. Hasil tersebut tidak diterapkan sebagai penurunan terhadap seluruh waiting time universitas.

Staff Reallocation diasumsikan tidak menambah paid labor hours. Temporary Overtime menggunakan asumsi tambahan dua labor hours per tanggal aktivitas teramati untuk masing-masing aktivitas target, dengan total 986 jam.

Jumlah tersebut merupakan alokasi skenario, bukan kebutuhan overtime minimum yang sudah dibuktikan atau hasil optimasi jadwal aktual.

### Potential Processing Benefit

Model menghitung `potential_activity_capacity_equivalent` dengan membagi assumed waiting minutes saved dengan average processing duration.

Indikator ini hanya perbandingan teoretis antarkuantitas waktu. **Waiting time yang berkurang tidak otomatis menjadi productive staff hours**, sehingga hasil pembagian tersebut bukan bukti tambahan kapasitas, additional completed activities, atau registrations.

Manfaat operasional yang dapat diuji melalui pilot adalah waiting time lebih pendek, perbaikan SLA compliance, pembagian pekerjaan lebih seimbang, dan konsistensi pelayanan.

Angka 202 dari 205 SLA violations merupakan temuan untuk seluruh dataset. Angka tersebut tidak berarti bahwa intervensi pada tiga aktivitas Q08 akan menghilangkan seluruh pelanggaran tersebut. Ketiga aktivitas target memiliki total 83 SLA violation events pada baseline, dan jumlah penurunan SLA belum disimulasikan.

### Additional Labor Cost

- **Academic Advising** — Extra Labor Hours: 318; Estimated Extra Labor Cost (USD): 13.723,95
- **Eligibility Review** — Extra Labor Hours: 350; Estimated Extra Labor Cost (USD): 17.000,00
- **Financial Clearance** — Extra Labor Hours: 318; Estimated Extra Labor Cost (USD): 12.681,50
- **Total** — Extra Labor Hours: **986**; Estimated Extra Labor Cost (USD): **43.405,45**

Estimasi hourly labor cost dihitung dari recorded labor cost dibagi total processing duration, kemudian dikalikan dengan additional labor hours.

Model menghasilkan tambahan biaya **USD 43.405,45 atau IDR 776.914.149,55**, sekitar 32% dari recorded operational cost pada periode analisis.

Nilai ini mengikuti `q08_financial_scenario` dan final `scenario_comparison.csv`. Estimasi tersebut bukan tarif overtime berdasarkan payroll atau kebijakan upah lembur yang sudah diverifikasi.

Waiting hours saved sebesar 400,23 jam merupakan akumulasi penantian aktivitas, sedangkan 986 jam merupakan tambahan jam tenaga kerja. Kedua ukuran ini tidak boleh diperlakukan sebagai jenis jam yang sama.

Pada Staff Reallocation, biaya pelatihan, koordinasi, penjadwalan, shift allowance, dan gangguan produktivitas belum dikuantifikasi.

### Financial Implication

**Net Financial Benefit = Avoidable Cost Savings + Incremental Revenue − Implementation Cost − Additional Operating Cost**

Model Q08 menetapkan avoidable cost savings dan incremental fee revenue sebesar nol. Penurunan waiting time tidak diberi nilai uang.

Staff Reallocation menggunakan implementation cost dan additional operating cost nol sebagai asumsi model. Temporary Overtime memasukkan estimasi additional labor expenditure.

Akibatnya:

- Staff Reallocation: modeled net benefit **USD 0**.
- Temporary Overtime: modeled net benefit **USD -43.405,45**.

Hasil USD 0 tidak membuktikan bahwa Staff Reallocation gratis atau menguntungkan. Nilai tersebut mencerminkan asumsi nol pada komponen biaya dan manfaat finansial yang belum didukung estimasi tambahan.

Administrative Fee Contribution bukan audited net profit universitas karena dataset hanya memodelkan administrative/registration fees, bukan seluruh tuition income.

## 5. As-Is vs No-Action vs To-Be

Perbandingan menggunakan baseline volume dan horizon analisis yang sebanding.

As-Is Administrative Fee Contribution adalah **USD -58.091,36 atau IDR -1.039.777.252,64**.

### Financial Scenario Comparison — USD

- **As-Is** — Waiting Saved (menit): 0; Extra Labor Hours: 0; Additional Operating Cost (USD): 0,00; Net Financial Benefit (USD): 0,00; Total Contribution (USD): -58.091,36
- **No-Action** — Waiting Saved (menit): 0; Extra Labor Hours: 0; Additional Operating Cost (USD): 0,00; Net Financial Benefit (USD): 0,00; Total Contribution (USD): -58.091,36
- **To-Be: Staff Reallocation** — Waiting Saved (menit): 12.006,90; Extra Labor Hours: 0; Additional Operating Cost (USD): 0,00; Net Financial Benefit (USD): 0,00; Total Contribution (USD): -58.091,36
- **To-Be: Temporary Overtime** — Waiting Saved (menit): 24.013,80; Extra Labor Hours: 986; Additional Operating Cost (USD): 43.405,45; Net Financial Benefit (USD): -43.405,45; Total Contribution (USD): -101.496,81

### Financial Scenario Comparison — IDR

- **As-Is** — Net Financial Benefit (IDR): 0,00; Total Contribution (IDR): -1.039.777.252,64
- **No-Action** — Net Financial Benefit (IDR): 0,00; Total Contribution (IDR): -1.039.777.252,64
- **To-Be: Staff Reallocation** — Net Financial Benefit (IDR): 0,00; Total Contribution (IDR): -1.039.777.252,64
- **To-Be: Temporary Overtime** — Net Financial Benefit (IDR): -776.914.149,55; Total Contribution (IDR): -1.816.691.402,19

Seluruh nilai IDR menggunakan kurs referensi IDR 17.899 per USD.

Angka Waiting Saved sebesar nol pada As-Is dan No-Action berarti tidak ada pengurangan terhadap baseline, bukan berarti kondisi tersebut tidak memiliki waiting time.

### As-Is Interpretation

Academic Advising, Eligibility Review, dan Financial Clearance menyumbang 120.069 menit recorded waiting time.

Sebagian besar waiting time pada ketiga aktivitas terkait dengan event ready ≥16.00 UTC. Temuan ini menjadi dasar investigasi scheduling, tetapi belum menetapkan penyebabnya.

Administrative Fee Contribution bernilai negatif karena recorded operational costs melebihi administrative/registration fee revenue dalam model dataset.

### No-Action Consequences

No-Action mengasumsikan bahwa pola operasional dan finansial tetap seperti As-Is pada volume sebanding.

Tanpa evaluasi, konsentrasi waiting time dan SLA violations berisiko berlanjut. Dampak potensialnya meliputi keterlambatan penyelesaian aktivitas dan pelayanan yang kurang konsisten.

Namun, analisis tidak memastikan bahwa semua event ready pada Jumat akan menunggu sampai Senin, ataupun bahwa pola tersebut seluruhnya disebabkan berakhirnya shift.

No-Action tidak menimbulkan biaya implementasi atau overtime tambahan dalam model.

### To-Be: Staff Reallocation

Dengan asumsi reduction 10%, estimated waiting time saved mencapai **12.006,90 menit** pada tiga aktivitas target.

Model mempertahankan total contribution sebesar **USD -58.091,36 atau IDR -1.039.777.252,64** karena belum memasukkan biaya transisi atau manfaat finansial tambahan.

Staggered shift merupakan salah satu rancangan yang dapat diuji, bukan intervensi dengan hasil 10% yang sudah terbukti.

### To-Be: Temporary Overtime

Dengan asumsi reduction 20%, estimated waiting time saved mencapai **24.013,80 menit**.

Additional labor cost sebesar **USD 43.405,45 atau IDR 776.914.149,55** menghasilkan net benefit negatif karena tidak ada incremental revenue atau avoidable savings yang dimonetisasi.

Total contribution menjadi **USD -101.496,81 atau IDR -1.816.691.402,19**.

Oleh karena itu, implementasi overtime secara luas belum memiliki justifikasi finansial berdasarkan manfaat yang dikuantifikasi dalam model ini.

## 6. Recommendation, Risk, Assumptions

### Recommendation

**Evaluasi Staff Reallocation melalui limited pilot direkomendasikan sebelum mempertimbangkan penambahan overtime secara luas.**

Rancangan pilot yang disarankan adalah:

1. **Validasi waktu dan kalender layanan.** Konfirmasi zona waktu operasional, jam kerja, jam istirahat, kalender layanan, serta perbedaan `activity_ready_time` dan waktu pekerjaan benar-benar diterima staf.

2. **Uji cakupan layanan secara terbatas.** Pertimbangkan staggered shift hanya jika pola ready time yang sudah dikonversi ke waktu operasional menunjukkan ketidaksesuaian dengan availability. Contoh 10.00–18.00 tetap merupakan opsi ilustratif, bukan jadwal yang langsung ditetapkan.

3. **Fokus pada tiga aktivitas model.** Evaluasi Academic Advisor untuk Academic Advising, Academic Reviewer untuk Eligibility Review, dan Bursar untuk Financial Clearance. Perubahan jadwal Registrar memerlukan evaluasi tersendiri karena manfaatnya belum tercakup dalam simulasi tiga aktivitas ini.

4. **Pilih staf berdasarkan kapasitas yang diverifikasi.** Jangan otomatis memindahkan “staf kedua” hanya karena event count lebih sedikit. Periksa jam kerja, kompetensi, tugas lain, serta risiko berkurangnya layanan pada jam asal. Pola Jumat diperiksa sebagai prioritas diagnostik, bukan langsung diasumsikan sebagai akhir pekan operasional.

5. **Ukur hasil dan biaya pilot.** Bandingkan waiting time, median dan percentile, SLA violations, workload, service quality, serta biaya aktual pada kondisi yang sebanding. Perluasan intervensi atau overtime dipertimbangkan setelah manfaat dan capacity constraint dapat dibuktikan.

Pilot tidak boleh menghilangkan mandatory academic controls atau memindahkan antrean ke aktivitas lain tanpa evaluasi.

### Scenario Assumptions

- **Assumed Waiting Reduction** — Staff Reallocation: 10%; Temporary Overtime: 20%
- **Additional Labor Hours** — Staff Reallocation: 0; Temporary Overtime: 986
- **Modeled Implementation Cost (USD)** — Staff Reallocation: 0; Temporary Overtime: 0
- **Modeled Additional Operating Cost (USD)** — Staff Reallocation: 0; Temporary Overtime: 43.405,45
- **Avoidable Cost Savings (USD)** — Staff Reallocation: 0; Temporary Overtime: 0
- **Incremental Fee Revenue (USD)** — Staff Reallocation: 0; Temporary Overtime: 0
- **Exchange Rate** — Staff Reallocation: IDR 17.899/USD; Temporary Overtime: IDR 17.899/USD
- **Analysis Horizon** — Staff Reallocation: Oktober 2025–September 2026; Temporary Overtime: Oktober 2025–September 2026

Biaya implementasi nol adalah asumsi karena estimasi transisi belum tersedia, bukan biaya riil yang terverifikasi.

Reduction 10% dan 20% merupakan parameter simulasi. Persentase ini belum dikaitkan dengan model antrean, kapasitas shift aktual, atau hasil eksperimen yang membuktikan efektivitas intervensi.

### Risks and Limitations

- Dataset tidak menyediakan verified shift schedules, jam istirahat, atau available working hours. Analisis tidak dapat menetapkan utilisasi staf hanya dari event count dan processing duration.
- Timestamp menggunakan UTC. Ambang ≥16.00 UTC merupakan kelompok analitis, bukan batas akhir layanan yang telah dikonfirmasi.
- Konsentrasi waiting time berdasarkan jam belum membuktikan penyebab tunggal. Dependencies, prioritas, case complexity, dan workload pada waktu tertentu masih perlu diperiksa.
- Staff reallocation dapat mengurangi coverage pada jam atau aktivitas asal. Keahlian dan kewenangan antarkaryawan tidak selalu dapat dipertukarkan.
- Biaya pelatihan, koordinasi, transisi, dan shift allowance belum dikuantifikasi. Estimasi overtime juga belum menggunakan payroll atau kebijakan upah yang terverifikasi.
- Penurunan waiting time tidak otomatis menghasilkan cash savings, productive staff hours, tambahan registrations, atau pengurangan seluruh SLA violations.
- Hasil finansial merupakan skenario berdasarkan asumsi, bukan dampak perubahan jadwal yang sudah dilaksanakan.

### Conclusion

Academic Advising, Eligibility Review, dan Financial Clearance merupakan tiga aktivitas dengan accumulated waiting time tertinggi dalam analisis.

Secara keseluruhan, **98,64% recorded waiting time dan 202 dari 205 SLA violations terkait dengan event yang ready pukul ≥16.00 UTC**.

Temuan tersebut mendukung investigasi terhadap kesesuaian waktu pekerjaan dan cakupan layanan, tetapi **belum membuktikan bahwa bottleneck terutama disebabkan berakhirnya shift atau bahwa staf dengan volume event lebih rendah memiliki utilisasi rendah**.

Staff Reallocation, termasuk kemungkinan staggered shift, dapat diuji melalui limited pilot setelah kalender layanan, availability, dan kualifikasi staf divalidasi.

Temporary Overtime memiliki assumed waiting reduction lebih besar, yaitu 20%, tetapi membutuhkan additional labor cost **USD 43.405,45 atau IDR 776.914.149,55**, sehingga contribution menurun pada skenario dasar.

Rekomendasi akhirnya adalah memprioritaskan validasi operasional dan pilot terukur, kemudian mempertimbangkan overtime secara selektif berdasarkan manfaat serta biaya yang dapat dibuktikan.

## 7. Evidence File Paths / SQL References

### Cleaned Dataset

`01_DATA/cleaned/celonis_event_log_clean.csv`

### SQL References

`02_SQL/queries_by_question/Q05.sql`

`02_SQL/queries_by_question/Q08.sql` — termasuk Time-Based Queue Analysis, End-of-Day Queue Diagnostic, Staffing Alternatives, dan Financial Scenario Comparison.

`02_SQL/04_financial_analysis.sql`

`02_SQL/queries_by_question/Q10.sql` — Step 4: final scenario comparison.

### Q08 Evidence

`03_CELONIS_EVIDENCE/Q08/Q08_queue_analysis.png`

`03_CELONIS_EVIDENCE/Q08/Q08_employee_workload.png`

`03_CELONIS_EVIDENCE/Q08/Q08_department_staffing.png`

`03_CELONIS_EVIDENCE/Q08/Q08_time_based_queue_analysis.csv`

`03_CELONIS_EVIDENCE/Q08/Q08_end_of_day_queue.png`

`03_CELONIS_EVIDENCE/Q08/Q08_end_of_day_queue_2.png`

`03_CELONIS_EVIDENCE/Q08/Q08_staffing_alternatives.png`

`03_CELONIS_EVIDENCE/Q08/Q08_financial_scenario.png`

`03_CELONIS_EVIDENCE/Q08/Q08_financial_scenario_2.png`

### Financial Documentation

`05_FINANCIAL/financial_baseline.csv`

`05_FINANCIAL/scenario_comparison.csv`

`05_FINANCIAL/scenario_assumptions.md`

`05_FINANCIAL/exchange_rate.csv`

`05_FINANCIAL/bank_indonesia_evidence/`

Final scenario comparison memuat As-Is, No-Action, dan dua alternatif To-Be Q08, bersama skenario finansial Q07 dan Q09. Alternatif tersebut tidak dijumlahkan sebagai manfaat intervensi yang diterapkan serentak.

### Catatan Evidence

Seluruh analisis dan evidence Q08 dihasilkan dengan DuckDB SQL terhadap cleaned event log `01_DATA/cleaned/celonis_event_log_clean.csv`.
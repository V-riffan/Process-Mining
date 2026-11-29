# Scenario Assumptions — University Process Mining

## 1. General Financial Assumptions

Dokumen ini menjelaskan asumsi yang digunakan dalam Prescriptive Analysis Q07–Q10 pada proyek Process Mining Simulated University.

Tujuannya adalah memastikan setiap improvement proposal menggunakan asumsi yang transparan, dapat ditelusuri ke SQL, dan membedakan temuan dataset, hipotesis operasional, serta parameter simulasi.

Manfaat operasional tidak dianggap sebagai cash savings tanpa bukti bahwa pengeluaran terkait benar-benar dapat dihindari.

### Dataset and Analysis Scope

- **Organization:** Simulated University
- **Business Process:** Student Admission-to-Course Registration
- **Case Notion:** Satu admission application
- **Analysis Period:** Oktober 2025–September 2026
- **Total Events:** 5.014
- **Total Cases:** 417
- **Completed Registrations:** 352
- **Baseline Completion Rate:** 84,41%
- **Financial Currency:** USD dan IDR
- **Reference Exchange Rate:** IDR 17.899 per USD
- **Exchange Rate Date:** 13 Oktober 2026

Timestamp dataset menggunakan UTC. Jam dan hari pada analisis waktu tidak langsung dianggap sebagai jam operasional lokal tanpa konfirmasi zona waktu dan kalender layanan.

Skenario menggunakan volume dan horizon yang sebanding dengan baseline. Hasilnya merupakan simulasi, bukan perubahan yang sudah terjadi pada outcome historis.

### Financial Baseline

- **Total Administrative Fee Revenue** — USD: 79.042,50; IDR: 1.414.781.707,50
- **Total Operational Cost** — USD: 137.133,86; IDR: 2.454.558.960,14
- **As-Is Contribution** — USD: **-58.091,36**; IDR: **-1.039.777.252,64**

Source: `05_FINANCIAL/financial_baseline.csv`.

Financial baseline merupakan recorded administrative dan registration fee contribution, bukan audited net profit universitas.

Model tidak mencakup seluruh tuition revenue, pendapatan lain, maupun biaya penyelenggaraan pendidikan yang diperlukan untuk menilai profitabilitas institusi secara menyeluruh.

### Exchange Rate Assumptions

Kurs berikut mengikuti referensi yang ditetapkan dalam panduan tugas tanggal 13 Oktober 2026.

- **BI Selling Rate:** 17.988,49
- **BI Buying Rate:** 17.809,51
- **Reference Midpoint Rate:** 17.899,00

**Reference Rate = (Selling Rate + Buying Rate) / 2**

**IDR Value = USD Value × 17.899**

**USD Value = IDR Value / 17.899**

Kurs digunakan untuk analytical translation pada seluruh skenario, bukan rekonsiliasi kurs historis setiap transaksi.

Nominal USD dan IDR merepresentasikan nilai finansial yang sama dan tidak dijumlahkan sebagai manfaat atau biaya yang berbeda.

### Cost Assumption Policy

Biaya implementasi dan operasional Q07 dan Q09 didefinisikan dalam IDR berdasarkan estimasi kelompok, kemudian dikonversi ke USD menggunakan kurs referensi.

Angka USD 100 dan USD 20 dalam contoh latihan panduan tidak digunakan sebagai parameter kedua proposal ini. Kelompok memilih asumsi biaya yang dijelaskan melalui komponen pekerjaan, biaya platform, dan komunikasi.

Namun, estimasi kelompok belum diverifikasi melalui vendor quotation atau biaya implementasi aktual. Karena itu, angka tersebut tidak diklaim pasti lebih realistis daripada contoh latihan.

Ketersediaan platform yang sudah ada, harga konfigurasi, biaya lisensi, dan biaya pesan juga merupakan asumsi yang perlu dikonfirmasi sebelum keputusan investasi.

### General Scenario Definitions

**As-Is:** Kinerja operasional dan finansial yang tercatat pada cleaned dataset.

**No-Action:** Tidak ada intervensi baru. Volume dan contribution diasumsikan sama dengan baseline untuk horizon sebanding. Ini merupakan asumsi pembanding, bukan prediksi bahwa kondisi masa depan pasti tidak berubah.

**To-Be:** Perubahan hipotetis berdasarkan parameter intervensi, biaya tambahan, dan manfaat yang didokumentasikan.

**Net Financial Benefit = Avoidable Cost Savings + Incremental Revenue − Incremental Processing Cost − Implementation Cost − Additional Operating Cost**

**To-Be Contribution = As-Is Contribution + Net Financial Benefit**

Incremental processing cost dipisahkan dari biaya operasional program. Komponen biaya yang sama tidak boleh dimasukkan ke keduanya.

Implementation cost dibebankan pada horizon awal skenario. Analisis ini bukan perhitungan NPV atau penilaian investasi multi-tahun.

### Reporting and Rounding

Nilai skenario utama mengacu pada:

`05_FINANCIAL/scenario_comparison.csv`

Output marginal contribution, skenario utama, dan sensitivity tidak seluruhnya menggunakan tahap pembulatan yang sama. Beberapa view menggunakan kembali nilai USD atau IDR yang sudah dibulatkan.

Karena itu:

- Angka skenario utama tidak dihitung ulang hanya dengan menjumlahkan angka tampilan yang telah dibulatkan.
- Perbedaan antara nilai USD yang ditampilkan dan ekuivalen IDR tidak dianggap sebagai manfaat atau biaya tambahan.
- Selisih yang ditemukan antara skenario utama dan sensitivity dijelaskan pada bagian Q07 dan Q09.
- Dokumen ini mempertahankan output yang tersimpan, tanpa mengklaim bahwa semua jalur perhitungan telah menggunakan kebijakan presisi yang identik.

---

## 2. Q07 — Automated Document Verification

### 2.1 Baseline Data

- **Document Verification Events:** 434
- **Verified Cases:** 417
- **Repeated Verification Events:** 17
- **Rework-related Cost:** Rp12.629.355,41 / USD 705,59
- **Rework-related Cost terhadap Total Operational Cost:** Sekitar 0,51%

Source: `02_SQL/queries_by_question/Q07.sql`.

Rework-related cost berasal dari Document Verification kedua dan seterusnya pada setiap case.

Repeated verification tidak otomatis merupakan pekerjaan yang tidak diperlukan. Sebagian pengulangan mungkin berkaitan dengan mandatory academic controls.

### 2.2 Scenario Assumptions

- **Rework Reduction Rate** — Value: 20%; Dasar Asumsi: Parameter Q07 dalam panduan
- **Avoidable Share** — Value: 80%; Dasar Asumsi: Asumsi kelompok; belum tervalidasi dari alasan rework
- **Implementation Cost** — Value: Rp15.000.000 / USD 838,04; Dasar Asumsi: Konfigurasi rule checker pada workflow platform yang diasumsikan sudah tersedia; 5 hari kerja × Rp3.000.000
- **Additional Operating Cost** — Value: Rp6.000.000 per tahun / USD 335,21; Dasar Asumsi: Asumsi lisensi dan maintenance Rp500.000 per bulan × 12
- **Incremental Revenue** — Value: Rp0; Dasar Asumsi: Tidak ada tambahan fee yang dimodelkan
- **Incremental Processing Cost** — Value: Rp0; Dasar Asumsi: Tidak ada tambahan biaya pemrosesan lain yang dikuantifikasi
- **Horizon** — Value: 12 bulan; Dasar Asumsi: Sebanding dengan periode dataset

Nilai `exception_type` yang NULL tidak membuktikan bahwa 80% rework dapat dihindari. Ketiadaan alasan rework merupakan keterbatasan data, bukan dasar empiris untuk menetapkan avoidable share.

Model mengalikan biaya rework dengan avoidable share dan reduction rate. Hasilnya adalah estimasi pengurangan biaya pada bagian rework yang diasumsikan avoidable, bukan bukti bahwa jumlah rework events pasti turun tepat 20%.

### 2.3 Financial Calculation

**Avoidable Cost Savings = Rework-related Cost × Avoidable Share × Rework Reduction Rate**

- **Estimated Avoidable Cost Savings** — IDR: 2.020.696,87; USD: 112,89
- **Implementation Cost** — IDR: 15.000.000,00; USD: 838,04
- **Additional Operating Cost** — IDR: 6.000.000,00; USD: 335,21
- **Net Financial Benefit** — IDR: **-18.979.303,13**; USD: **-1.060,36**

Estimated savings belum tentu menjadi cash savings. Pengeluaran tenaga kerja atau biaya lain harus benar-benar dapat dihindari sebelum manfaat tersebut dianggap terealisasi.

### 2.4 As-Is vs No-Action vs To-Be

- **As-Is** — Net Benefit (IDR): 0,00; Contribution (IDR): -1.039.777.252,64; Contribution (USD): -58.091,36
- **No-Action** — Net Benefit (IDR): 0,00; Contribution (IDR): -1.039.777.252,64; Contribution (USD): -58.091,36
- **To-Be** — Net Benefit (IDR): -18.979.303,13; Contribution (IDR): -1.058.756.555,77; Contribution (USD): -59.151,72

No-Action tidak menambah biaya program. Pola repeated verification dapat berlanjut pada volume sebanding, tetapi tidak seluruh biaya terkait diasumsikan dapat dihapus.

### 2.5 Sensitivity dan Break-even

Sensitivity analysis menguji avoidable share 50%, 80%, dan 100% terhadap implementation cost Rp10 juta, Rp15 juta, dan Rp25 juta.

Reduction rate tetap 20% dan operating cost tetap Rp6 juta per tahun.

Source: `05_FINANCIAL/q07_sensitivity_analysis.csv`.

Seluruh kombinasi menghasilkan net benefit negatif, sekitar **-Rp13,5 juta sampai -Rp29,7 juta**.

#### Break-even Bersyarat

- **Biaya rework yang diasumsikan avoidable pada share 80%:** Rp10.103.484,33
- **Estimated savings pada reduction 20%:** Rp2.020.696,87
- **Reduction rate minimum untuk menutup operating cost Rp6 juta per tahun:** Sekitar 59,4%
- **Reduction rate minimum untuk menutup implementation + operating cost Rp21 juta pada tahun pertama:** Sekitar 207,8%

Angka Rp10.103.484,33 adalah biaya rework yang diasumsikan avoidable, bukan savings pada reduction 20%.

Reduction rate 207,8% tidak mungkin dicapai dalam batas model yang hanya dapat menghilangkan paling banyak 100% biaya avoidable tersebut.

Perhitungan 59,4% untuk periode berikutnya mengasumsikan bahwa baseline rework, avoidable share, dan operating cost tetap sama, serta tidak ada implementation cost tambahan. Ini bukan proyeksi multi-tahun yang sudah tervalidasi.

Pada asumsi dasar reduction 20%, total biaya program harus paling tinggi sekitar **Rp2.020.696,87 per horizon** agar mencapai break-even hanya dari estimated rework savings. Operating cost Rp6 juta saja sudah melebihi nilai tersebut.

Dengan demikian, biaya “di bawah Rp10 juta per tahun” belum cukup untuk menyatakan proposal layak.

#### Catatan Presisi Sensitivity

Pada avoidable share 80% dan implementation cost Rp15 juta, CSV sensitivity menampilkan net benefit **USD -1.060,35**, sedangkan skenario utama menampilkan **USD -1.060,36**.

Keduanya menampilkan net benefit IDR **-18.979.303,13**.

Perbedaan USD 0,01 muncul karena sensitivity menggunakan kembali running cost USD yang sudah dibulatkan dari view skenario. Untuk perbandingan utama Q10, angka acuan tetap berasal dari `scenario_comparison.csv`.

### 2.6 Risks and Recommendation

Full rollout belum memiliki justifikasi finansial berdasarkan estimated direct savings dan biaya yang dimodelkan.

Rekomendasi awal adalah rework reason tracking dan checklist kelengkapan dokumen untuk memahami bagian pekerjaan yang benar-benar dapat dihindari.

Alternatif berbiaya rendah tersebut belum memiliki estimasi biaya dan net benefit tersendiri dalam model ini. Karena itu, alternatif tersebut tidak otomatis dinyatakan menguntungkan.

Automation dapat dinilai kembali setelah avoidable share, biaya implementasi, biaya operasional, dan manfaat lain yang dapat dibuktikan tersedia. Mandatory academic controls tetap dipertahankan.

---

## 3. Q08 — Staff Scheduling Optimization

### 3.1 Bottleneck Baseline

- **Academic Advising** — Assigned Employees: 2; Total Waiting (menit): 44.933; SLA Violations: 30
- **Eligibility Review** — Assigned Employees: 2; Total Waiting (menit): 37.677; SLA Violations: 31
- **Financial Clearance** — Assigned Employees: 2; Total Waiting (menit): 37.459; SLA Violations: 22
- **Total** — Total Waiting (menit): **120.069**; SLA Violations: **83**

Assigned employees menunjukkan jumlah employee IDs berbeda yang tercatat menangani aktivitas selama periode analisis. Angka tersebut bukan jumlah staf yang pasti tersedia bersamaan pada setiap jam.

Recorded processing duration dan event count tidak cukup untuk menghitung utilisasi tanpa data available working hours serta pekerjaan di luar event log.

### 3.2 Time-Based Queue Diagnostic

- **Porsi total waiting time dari events ready ≥16.00 UTC:** 98,64%
- **Porsi total waiting time dari events ready Jumat ≥16.00 UTC:** 49,07%
- **SLA violations pada events ready ≥16.00 UTC:** 202 dari 205
- **Median waiting time seluruh dataset:** 0 menit

Source: bagian End-of-Day Queue Diagnostic dalam `02_SQL/queries_by_question/Q08.sql`.

Persentase 98,64% dan 49,07% menggunakan total waiting minutes seluruh dataset sebagai denominator. Angka tersebut bukan persentase seluruh event.

Label End-of-Day Queue Diagnostic merupakan nama pemeriksaan. Pukul 16.00 UTC belum terbukti sebagai akhir jam kerja universitas.

Konsentrasi waiting time tersebut mendukung investigasi terhadap kesesuaian waktu pekerjaan siap diproses dan ketersediaan layanan. Namun, data belum membuktikan bahwa penyebab utamanya adalah berakhirnya shift atau bahwa pekerjaan Jumat pasti menunggu sampai Senin.

Jumlah 202 SLA violations berlaku untuk seluruh dataset, sedangkan tiga aktivitas target memiliki total 83 SLA violation events. Model tidak menghitung berapa pelanggaran yang akan dihilangkan melalui intervensi.

### 3.3 Scenario Assumptions

- **Assumed Waiting Reduction** — Staff Reallocation: 10%; Temporary Overtime: 20%
- **Additional Labor Hours** — Staff Reallocation: 0; Temporary Overtime: 986
- **Modeled Implementation Cost (USD)** — Staff Reallocation: 0; Temporary Overtime: 0
- **Modeled Additional Operating Cost (USD)** — Staff Reallocation: 0; Temporary Overtime: 43.405,45
- **Avoidable Cost Savings (USD)** — Staff Reallocation: 0; Temporary Overtime: 0
- **Incremental Revenue (USD)** — Staff Reallocation: 0; Temporary Overtime: 0

Reduction 10% dan 20% merupakan parameter what-if, bukan hasil implementasi, efek kausal, atau estimasi konservatif yang telah terbukti.

Staff Reallocation dapat berupa penyesuaian penugasan atau staggered shift setelah jadwal operasional dan kapasitas staf diverifikasi.

Contoh jadwal 10.00–18.00 bersifat ilustratif. Zona waktu, jam kerja resmi, kompetensi, dan coverage pada jam asal harus dikonfirmasi sebelum memilih jadwal atau staf.

Staf dengan event count lebih sedikit tidak otomatis dianggap memiliki utilisasi rendah atau kapasitas menganggur.

Implementation cost nol berarti biaya transisi belum dikuantifikasi. Nilai ini bukan bukti bahwa implementasi gratis.

### 3.4 Waiting Time Effect dan Labor Cost

**Estimated Waiting Minutes Saved = Baseline Waiting Minutes × Assumed Waiting Reduction**

- **Waiting Minutes Saved** — Staff Reallocation: 12.006,90; Temporary Overtime: 24.013,80
- **Waiting Hours Saved** — Staff Reallocation: 200,12; Temporary Overtime: 400,23
- **Extra Labor Hours** — Staff Reallocation: 0; Temporary Overtime: 986
- **Additional Operating Cost (IDR)** — Staff Reallocation: 0; Temporary Overtime: 776.914.149,55

Persentase reduction diterapkan pada 120.069 menit waiting time dari tiga aktivitas target, bukan pada seluruh waiting time universitas.

Temporary Overtime mengasumsikan tambahan dua labor hours untuk setiap tanggal aktivitas teramati pada masing-masing aktivitas target. Totalnya 986 jam.

Jumlah tersebut bukan kebutuhan overtime minimum yang sudah dibuktikan dan bukan hasil optimasi jadwal.

Hourly labor cost diestimasi dari recorded labor cost dibagi recorded processing hours. Estimasi tersebut bukan tarif payroll atau kebijakan upah lembur yang terverifikasi.

Waiting hours saved adalah akumulasi penantian aktivitas. Extra labor hours adalah tambahan waktu tenaga kerja. Keduanya tidak boleh dianggap sebagai jenis jam yang sama.

Indikator potential activity capacity equivalent, yaitu waiting minutes saved dibagi average processing duration, hanya merupakan perbandingan teoretis. Indikator ini tidak membuktikan tambahan productive staff hours, completed activities, atau registrations.

### 3.5 As-Is vs No-Action vs To-Be

- **As-Is** — Net Benefit (IDR): 0,00; Contribution (IDR): -1.039.777.252,64; Contribution (USD): -58.091,36
- **No-Action** — Net Benefit (IDR): 0,00; Contribution (IDR): -1.039.777.252,64; Contribution (USD): -58.091,36
- **To-Be: Staff Reallocation** — Net Benefit (IDR): 0,00; Contribution (IDR): -1.039.777.252,64; Contribution (USD): -58.091,36
- **To-Be: Temporary Overtime** — Net Benefit (IDR): -776.914.149,55; Contribution (IDR): -1.816.691.402,19; Contribution (USD): -101.496,81

Staff Reallocation menghasilkan modeled net benefit nol karena tidak ada biaya tambahan atau manfaat finansial yang dikuantifikasi dalam skenario.

Temporary Overtime menghasilkan net benefit **USD -43.405,45**, karena additional labor expenditure tidak diimbangi incremental revenue atau avoidable savings yang dimonetisasi.

No-Action mempertahankan baseline tanpa biaya program baru. Konsentrasi waiting time dan SLA violations berisiko berlanjut, tetapi penyebab operasionalnya belum dapat ditetapkan hanya dari pola jam.

### 3.6 Recommendation and Limitations

Prioritaskan validasi kalender layanan, zona waktu operasional, ketersediaan staf, serta waktu pekerjaan benar-benar diterima sebelum merancang limited pilot.

Staggered shift merupakan salah satu hipotesis intervensi. Pemilihan staf tidak didasarkan hanya pada status “staf kedua” atau jumlah event lebih rendah.

Pilot berfokus pada Academic Advising, Eligibility Review, dan Financial Clearance. Manfaat perubahan jadwal pada aktivitas lain, termasuk pekerjaan Registrar, belum dimasukkan ke simulasi tiga aktivitas ini.

Ukur waiting time, SLA compliance, kualitas layanan, biaya transisi, dan dampak terhadap coverage pada jam asal.

Overtime dipertimbangkan secara selektif setelah kebutuhan kapasitas dan manfaatnya dapat dibuktikan. Waiting time reduction tidak otomatis menjadi cash savings.

---

## 4. Q09 — Registration Completion Improvement

### 4.1 Conversion Baseline dan Kelompok Acuan Simulasi

- **Registration Completed** — Cases: 352; Perlakuan dalam Model: Baseline completed registrations
- **Offer Declined** — Cases: 24; Perlakuan dalam Model: Assumed recovery pool
- **Other / Not Completed tanpa Offer Issued** — Cases: 41; Perlakuan dalam Model: Dikecualikan sampai alasan penutupan dan eligibility diverifikasi

Seluruh 41 kasus tanpa Offer Issued memiliki Admission Decision dan Application Closed.

Temuan tersebut menunjukkan penutupan tanpa offer yang tercatat, tetapi tidak menjelaskan isi keputusan akademik atau alasan penutupan. Karena itu, seluruh kasus tidak boleh langsung dianggap ditolak karena ketidaklayakan akademik.

Reopening melalui prosedur yang sah tidak otomatis berarti menurunkan academic controls. Kelayakannya tetap harus diverifikasi.

Sebanyak 24 Offer Declined digunakan sebagai kelompok acuan historis, bukan daftar pelamar aktif yang sudah terbukti bersedia melanjutkan atau memiliki offer yang masih berlaku.

Reminders dapat diuji secara preventif pada offer aktif dan valid. Follow-up setelah penolakan hanya dipertimbangkan sesuai kebijakan serta kesediaan pelamar.

### 4.2 Target dan Feasibility

Target 10% diinterpretasikan sebagai relative increase dengan denominator tetap 417 applications.

**Target Completed Registrations = CEIL(352 × 1,10) = 388**

- **Baseline Completed Registrations:** 352
- **Target Tugas:** 388 registrasi / 93,05%
- **Additional Registrations Needed:** 36
- **Assumed Recovery Pool:** 24
- **Batas Aritmetis Completed dalam Pool Terpilih:** 376
- **Batas Aritmetis Completion Rate dalam Pool Terpilih:** 90,17%
- **Kekurangan terhadap Target setelah Recovery 100%:** 12 registrasi
- **Skenario Alternatif: Recovery 25%:** +6 registrasi
- **Completed pada Skenario Alternatif:** 358 / 85,85%

Target +36 tidak dapat dicapai hanya dari pool 24 kasus. Namun, ini bukan bukti bahwa setiap jalur lain pasti membutuhkan perubahan keputusan akademik.

Kandidat tambahan di luar pool terpilih, eligibility, demand, dan biaya pemrosesannya belum tervalidasi.

Skenario +6 belum memenuhi target kenaikan relatif 10%. Skenario tersebut merupakan alternatif what-if, bukan pengganti target tugas atau prediksi yang sudah terbukti realistis.

Sebagai referensi bersyarat, output target +36 menunjukkan incremental contribution sebelum biaya program sekitar Rp3,61 juta dan net benefit sekitar **-Rp25,21 juta**.

Referensi +36 memakai proxy margin dan biaya program yang sama. Perhitungan tersebut belum mencakup seluruh kemungkinan biaya untuk memperoleh kandidat tambahan di luar pool, sehingga bukan rencana operasional lengkap.

### 4.3 Marginal Contribution

Incremental processing cost menggunakan rata-rata biaya aktivitas yang dimulai pada atau setelah Offer Accepted pertama pada 352 completed registrations.

- **Average Fee per Completed Case** — IDR: 4.019.266,21; USD: 224,55
- **Average Post-Acceptance Cost** — IDR: 3.918.925,54; USD: 218,95
- **Estimated Marginal Contribution per Registration** — IDR: 100.340,68; USD: 5,61

Biaya historis yang sudah terjadi tetap berada dalam baseline dan tidak dihitung ulang sebagai biaya tambahan yang sama.

Average post-acceptance cost merupakan proxy, bukan biaya marginal aktual yang telah terbukti. Reopening, pemeriksaan ulang, penerbitan ulang offer, dan tindak lanjut tambahan dapat memerlukan biaya lain.

Tidak ada savings atas biaya Offer Declined atau pengeluaran historis lain yang diklaim.

### 4.4 Program Cost Assumptions

- **Implementation Cost** — IDR: 20.000.000; Dasar Asumsi: Modul application tracking dan template reminder
- **Reminder Messages** — IDR: 2.820.000; Dasar Asumsi: Rp2.500 × 3 reminder × 376 Offer Issued
- **Platform Running Cost** — IDR: 6.000.000; Dasar Asumsi: Rp500.000 per bulan × 12
- **Additional Operating Cost** — IDR: 8.820.000; Dasar Asumsi: Reminder messages + platform

Anggaran reminder menggunakan volume 376 Offer Issued sebagai cakupan program preventif pada cohort sebanding.

Manfaat tambahan registrasi dihitung dari assumed recovery pool 24 Offer Declined. Dengan demikian, model tidak hanya menganggarkan komunikasi kepada 24 pelamar.

Frekuensi tiga reminder per offer dan biaya Rp2.500 per pesan adalah asumsi, bukan jumlah komunikasi yang sudah diamati atau kebutuhan minimum yang terbukti.

Komunikasi aktual harus disesuaikan dengan status aplikasi, validitas offer, dan kesediaan pelamar.

### 4.5 Financial Calculation

- **Incremental Fee — 6 registrasi** — IDR: 24.115.597,29; USD: 1.347,32
- **Incremental Processing Cost** — IDR: 23.513.553,24; USD: 1.313,68
- **Implementation Cost** — IDR: 20.000.000,00; USD: 1.117,38
- **Additional Operating Cost** — IDR: 8.820.000,00; USD: 492,76
- **Net Financial Benefit — Output Skenario Utama** — IDR: **-28.217.877,64**; USD: **-1.576,51**

Incremental fee dan processing cost IDR pada daftar tersebut berasal dari output marginal contribution. Net benefit utama berasal dari financial scenario yang menggunakan incremental USD yang sudah dibulatkan.

Karena jalur perhitungannya berbeda, penjumlahan langsung seluruh komponen IDR yang ditampilkan menghasilkan **-Rp28.217.955,95**, berbeda **Rp78,31** dari net benefit skenario utama.

Selisih tersebut merupakan perbedaan presisi antaroutput yang belum diselaraskan, bukan biaya atau manfaat ekonomi tambahan.

Untuk laporan skenario utama dan Q10, nilai acuan tetap **USD -1.576,51 / IDR -28.217.877,64** dari `scenario_comparison.csv`.

### 4.6 As-Is vs No-Action vs To-Be

- **As-Is** — Completed: 352; Completion Rate: 84,41%; Contribution (IDR): -1.039.777.252,64; Contribution (USD): -58.091,36
- **No-Action** — Completed: 352; Completion Rate: 84,41%; Contribution (IDR): -1.039.777.252,64; Contribution (USD): -58.091,36
- **To-Be: Asumsi Recovery 25%** — Completed: 358; Completion Rate: 85,85%; Contribution (IDR): -1.067.995.130,28; Contribution (USD): -59.667,87

No-Action tidak menambah biaya program. Tanpa investigasi, universitas berisiko tidak mengenali sebagian kendala administratif atau komunikasi yang mungkin dapat ditangani.

Namun, data tidak membuktikan bahwa seluruh penolakan dapat dicegah atau bahwa universitas sama sekali tidak memiliki application tracking.

To-Be meningkatkan completed registrations dalam simulasi, tetapi menurunkan contribution setelah biaya pemrosesan dan program.

### 4.7 Sensitivity Analysis

Recovery rate 25%, 50%, dan 100% diuji terhadap implementation cost Rp10 juta, Rp20 juta, dan Rp30 juta.

Operating cost dipertahankan sesuai perhitungan sensitivity.

Seluruh kombinasi menghasilkan net benefit negatif, sekitar **-Rp16,4 juta sampai -Rp38,2 juta**.

Recovery rate dan implementation cost tetap memengaruhi hasil, tetapi perubahan dalam rentang pengujian belum cukup menutup biaya program.

Recovery 100% merupakan batas uji sensitivitas, bukan tingkat keberhasilan yang dianggap pasti dapat dicapai.

Pada recovery 25% dan implementation cost Rp20 juta:

- **Skenario utama:** -28.217.877,64
- **Sensitivity:** -28.217.867,16
- **Selisih:** 10,48

Sensitivity menggunakan marginal contribution per case IDR yang sudah dibulatkan serta operating cost yang dikonversi kembali dari nilai USD keluaran skenario.

Skenario utama menggunakan jalur perhitungan berbeda. Selisih ini tidak mengubah kesimpulan negatif, tetapi tidak boleh disebut identik secara presisi.

### 4.8 Risks and Recommendation

Risiko utama meliputi ketidakjelasan alasan penutupan dan penolakan, validitas offer, kesediaan pelamar, recovery rate yang belum teruji, serta biaya pemrosesan tambahan yang belum seluruhnya terukur.

Label “Academic Decision”, “Addressable by Reminders”, atau “Realistic” pada output lama merupakan label model, bukan bukti penyebab maupun kelayakan conversion.

Rekomendasinya adalah memvalidasi eligibility, mencatat alasan Offer Declined, menguji reminders melalui kanal yang sudah tersedia, dan menunda full rollout sampai biaya serta manfaat dapat dinilai lebih kuat.

Pilot berbiaya rendah belum memiliki net benefit tersendiri dalam model ini dan tidak otomatis dianggap menguntungkan.

Tuition revenue tidak tersedia dalam dataset. Evaluasi yang lebih luas harus memasukkan pendapatan serta biaya pendidikan terkait, bukan menganggap seluruh tuition sebagai contribution tambahan.

---

## 5. Q10 — University Management Case

### 5.1 Purpose

Q10 membandingkan Q07 dan Q09 sebagai dua proposal yang dipilih kelompok. Q08 tetap dianalisis sebagai alternatif staffing terpisah.

Hasil finansial Q10 menggunakan view `q07_financial_scenario` dan `q09_financial_scenario`.

Q09 yang dipakai pada management comparison adalah skenario recovery 25% atau +6 registrations, bukan target referensi +36.

Final `scenario_comparison.csv` memuat 10 baris: tiga skenario Q07, empat skenario Q08, dan tiga skenario Q09.

Q10 tidak ditambahkan sebagai manfaat finansial baru karena menggunakan hasil proposal yang sama.

### 5.2 Management Comparison

- **Implementation Cost (IDR)** — Q07: 15.000.000; Q09: 20.000.000
- **Additional Operating Cost (IDR)** — Q07: 6.000.000; Q09: 8.820.000
- **Net Financial Benefit (IDR)** — Q07: -18.979.303,13; Q09: -28.217.877,64
- **Net Financial Benefit (USD)** — Q07: -1.060,36; Q09: -1.576,51
- **To-Be Contribution (IDR)** — Q07: -1.058.756.555,77; Q09: -1.067.995.130,28
- **To-Be Contribution (USD)** — Q07: -59.151,72; Q09: -59.667,87
- **Financial Priority Rank** — Q07: 1; Q09: 2

Financial priority menunjukkan urutan berdasarkan modeled net benefit, bukan peringkat efektivitas yang sudah terbukti atau ukuran risiko investasi yang lengkap.

Q07 memiliki modeled financial gap lebih kecil, tetapi keduanya masih menghasilkan net benefit negatif.

### 5.3 Management Recommendation

Full rollout kedua proposal belum memiliki justifikasi finansial yang cukup berdasarkan biaya dan manfaat yang dimonetisasi dalam skenario dasar.

Q07 diprioritaskan untuk investigasi avoidable rework dan evaluasi alternatif berbiaya rendah, seperti pencatatan alasan rework serta checklist dokumen.

Q09 diprioritaskan untuk validasi conversion eligibility, pencatatan alasan penolakan, dan pilot komunikasi melalui kanal yang tersedia.

Alternatif sederhana tersebut berbeda dari program penuh yang dihitung dalam financial scenario. Biaya dan manfaat alternatif harus diestimasi tersendiri sebelum dinyatakan layak.

No-Action mempertahankan contribution baseline tanpa biaya intervensi tambahan. Secara finansial dalam model dasar, hasil ini lebih baik daripada full rollout kedua proposal, tetapi belum menjawab peluang perbaikan pelayanan yang perlu diteliti.

Q07 dan Q09 dibandingkan sebagai alternatif independen. Manfaat, biaya, dan total contribution masing-masing tidak dijumlahkan seolah-olah keduanya sudah diterapkan bersamaan.

### 5.4 Risks and Limitations

- Biaya program merupakan estimasi kelompok, bukan vendor quotation.
- Avoidable share, recovery rate, dan waiting reduction belum tervalidasi.
- Ketersediaan platform serta kapasitas staf belum sepenuhnya terverifikasi.
- Manfaat service quality belum dimonetisasi.
- Tuition revenue dan biaya pendidikan terkait berada di luar cakupan model.
- Beberapa output menggunakan tahap pembulatan berbeda sebagaimana dicatat pada Q07 dan Q09.
- Hasil merupakan simulasi, bukan dampak implementasi aktual.

Keputusan akhir harus mempertimbangkan administrative effectiveness, service quality, academic controls, biaya aktual, dan manfaat yang dapat dibuktikan, bukan hanya urutan financial priority.
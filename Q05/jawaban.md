# Q05 — Administrative Resource Bottlenecks

## Jawaban Singkat

Bottleneck tidak berasal dari satu faktor tunggal. Academic Affairs memiliki average waiting time tertinggi (116,51 menit) dan SLA violation terbanyak (68). Handover Finance → Academic Affairs memiliki average waiting 124,97 menit. Case dengan complexity High menunggu lebih lama di setiap department, misalnya 194,13 menit di Academic Affairs dibandingkan 78,17 menit untuk Low. Volume event per staf tidak cukup untuk membuktikan kekurangan staf, karena data jam kerja dan shift tidak tersedia. Tanpa perubahan, antrean dan 205 SLA violation berisiko berulang, processing capacity tetap tertahan, dan biaya operasional Rp2.454.558.960,14 per periode tidak berkurang.

## 1. Evidence & Data Source

Analisis menggunakan DuckDB SQL terhadap cleaned event log `01_DATA/cleaned/celonis_event_log_clean.csv` yang telah melalui Data Cleaning dan Data Validation.

Setiap `case_id` merepresentasikan satu admission application, sedangkan setiap event merupakan satu completed activity execution.

Periode analisis mencakup **Oktober 2025–September 2026**.

### Dataset Summary

- **Total Events:** 5.014
- **Total Cases:** 417
- **Unique Activities:** 16
- **Departments:** 4
- **Recorded Employee IDs:** 13
- **SLA Violation Events:** 205

Dari 13 employee IDs yang tercatat, terdapat **11 employee IDs dengan peran staf manusia dan 2 employee IDs dengan peran Portal Automation**.

Perbedaan tersebut penting karena automated resources tidak dapat diperlakukan sebagai staf manusia dalam perhitungan ketersediaan tenaga kerja atau skenario staff reallocation.

Analisis dilakukan melalui beberapa pendekatan:

1. **Department Workload Analysis:** Membandingkan volume aktivitas, recorded processing time, waiting time, dan SLA violations berdasarkan departemen.
2. **Staff Workload Analysis:** Mengidentifikasi distribusi pekerjaan pada masing-masing employee.
3. **Handover Analysis:** Memeriksa hubungan antaraktivitas dengan employee yang berbeda dalam urutan case.
4. **Queue and Case Complexity Analysis:** Menguji variasi waiting time berdasarkan departemen dan kompleksitas aplikasi.
5. **Financial and Capacity Analysis:** Mengevaluasi recorded administrative cost serta batasan dalam interpretasi processing capacity.

### Department Workload and Performance

- **Admissions** — Total Events: 2.019; Recorded Resources: 5; Processing Hours: 654,47; Avg Waiting (Minutes): 23,47; SLA Violations: 33
- **Academic Affairs** — Total Events: 815; Recorded Resources: 4; Processing Hours: 643,63; Avg Waiting (Minutes): 116,51; SLA Violations: 68
- **Registry** — Total Events: 1.121; Recorded Resources: 2; Processing Hours: 436,18; Avg Waiting (Minutes): 67,83; SLA Violations: 51
- **Finance** — Total Events: 1.059; Recorded Resources: 2; Processing Hours: 407,47; Avg Waiting (Minutes): 78,49; SLA Violations: 53
- **Total** — Total Events: **5.014**; Recorded Resources: **13**; SLA Violations: **205**

Admissions memiliki lima recorded employee IDs, tetapi dua di antaranya merupakan Portal Automation. Oleh karena itu, jumlah staf manusia yang tercatat untuk Admissions adalah tiga Admissions Officers.

Jumlah cases antar-departemen tidak dijumlahkan karena satu admission application dapat melalui beberapa departemen selama proses admission dan registration.

Processing hours dihitung dari akumulasi recorded activity processing duration, bukan dari total jam kehadiran atau jadwal kerja karyawan.

### Staff Workload Analysis

Hasil analisis menunjukkan beberapa employee dengan volume pekerjaan dan processing time yang relatif tinggi.

- **EMP-003** — Department: Admissions; Total Events: 982; Processing Minutes: 25.785; SLA Violations: 29
- **EMP-012** — Department: Registry; Total Events: 946; Processing Minutes: 21.786; SLA Violations: 47
- **EMP-010** — Department: Finance; Total Events: 872; Processing Minutes: 20.432; SLA Violations: 44
- **EMP-006** — Department: Academic Affairs; Total Events: 382; Processing Minutes: 19.449; SLA Violations: 34
- **EMP-008** — Department: Academic Affairs; Total Events: 298; Processing Minutes: 12.643; SLA Violations: 28

EMP-008 memiliki average waiting time sebesar **134,91 menit** dan SLA violation rate sebesar **9,40%**.

Employee-level waiting time merupakan waktu tunggu yang dikaitkan dengan aktivitas yang ditangani oleh employee tersebut. Nilai ini tidak otomatis menunjukkan waktu ketika employee sedang menganggur atau tidak tersedia.

### Handover Analysis

Analisis urutan aktivitas menemukan **3.006 transisi antar-employee IDs yang berbeda** dalam case yang sama.

Beberapa pola utama adalah:

- **Admissions → Admissions** — Total Transitions: 846; Avg Waiting (Minutes): 5,41
- **Academic Affairs → Admissions** — Total Transitions: 414; Avg Waiting (Minutes): 44,82
- **Admissions → Academic Affairs** — Total Transitions: 414; Avg Waiting (Minutes): 91,01
- **Finance → Academic Affairs** — Total Transitions: 360; Avg Waiting (Minutes): 124,97
- **Admissions → Finance** — Total Transitions: 352; Avg Waiting (Minutes): 73,97
- **Academic Affairs → Registry** — Total Transitions: 328; Avg Waiting (Minutes): 88,16

Transisi tersebut dihitung berdasarkan urutan event dengan employee IDs yang berbeda.

Oleh karena itu, jumlah transisi tidak otomatis membuktikan adanya perpindahan tanggung jawab secara manual atau handover administratif yang memerlukan tindakan tambahan.

Pola Admissions → Admissions juga menunjukkan bahwa sebagian transisi terjadi di dalam departemen yang sama.

Average waiting time pada daftar tersebut merupakan waktu tunggu aktivitas penerima pekerjaan, **bukan waktu yang diperlukan untuk melakukan handover itu sendiri**.

### Queue and Case Complexity Analysis

Hasil analisis average waiting time berdasarkan departemen dan case complexity adalah:

- **Academic Affairs** — High Complexity: 194,13; Medium Complexity: 118,15; Low Complexity: 78,17
- **Admissions** — High Complexity: 30,89; Medium Complexity: 29,49; Low Complexity: 13,17
- **Finance** — High Complexity: 108,03; Medium Complexity: 94,55; Low Complexity: 47,31
- **Registry** — High Complexity: 61,79; Medium Complexity: 95,30; Low Complexity: 39,21

Seluruh nilai pada daftar tersebut dinyatakan dalam menit.

Academic Affairs pada kelompok High Complexity memiliki SLA violation rate sebesar **14,38%**.

Hasil tersebut menjadi dasar untuk mengevaluasi apakah kompleksitas aplikasi berkaitan dengan variasi waiting time pada proses administratif.

### Department Financial Performance

Berdasarkan Department Financial Analysis, recorded administrative costs adalah:

- **Admissions:** Rp645,63 juta
- **Academic Affairs:** Rp826,43 juta
- **Registry:** Rp513,55 juta
- **Finance:** Rp468,94 juta
- **Overall Operational Cost:** **Rp2.454.558.960,14**

Nilai per departemen ditampilkan dalam pembulatan jutaan rupiah, sedangkan overall operational cost menggunakan total dengan presisi yang lebih tinggi.

Total operational cost setara dengan **USD 137.133,86** berdasarkan financial baseline dataset.

## 2. Descriptive Finding

### Department Workload Distribution

Hasil analisis menunjukkan adanya perbedaan recorded workload dan waiting time antardepartemen.

**Admissions** menangani jumlah aktivitas terbanyak, yaitu **2.019 events**, dengan total recorded processing time sebesar **654,47 jam**.

Namun, sebagian aktivitas Admissions ditangani oleh Portal Automation. Dengan demikian, jumlah seluruh event pada Admissions tidak boleh diasumsikan seluruhnya diproses oleh staf manusia.

**Academic Affairs** mencatat average waiting time tertinggi, yaitu **116,51 menit**, serta jumlah SLA violations terbanyak, yaitu **68 events**.

Walaupun Academic Affairs hanya mencatat 815 events, total recorded processing time mencapai **643,63 jam**, mendekati Admissions.

**Finance** mencatat average waiting time sebesar **78,49 menit** dengan 53 SLA violations.

Sementara itu, **Registry** mencatat average waiting time sebesar **67,83 menit** dengan 51 SLA violations.

Perbedaan tersebut menunjukkan bahwa jumlah event saja tidak cukup untuk menjelaskan administrative workload atau service performance.

### Employee Workload Concentration

Analisis staff workload menunjukkan bahwa sejumlah employee menangani volume aktivitas yang jauh lebih besar dibandingkan employee lain dalam peran terkait.

EMP-003 memiliki **982 events** dengan total recorded processing time sebesar **25.785 menit**.

EMP-012 mencatat 946 events dan 47 SLA violations.

EMP-010 mencatat 872 events dan 44 SLA violations.

Pada Academic Affairs, EMP-006 dan EMP-008 juga memiliki recorded processing workload yang tinggi.

Temuan tersebut menunjukkan konsentrasi aktivitas pada employee tertentu.

Namun, total event dan processing duration belum cukup untuk menyatakan bahwa employee tersebut mengalami overload karena data actual shifts, jam kerja tersedia, dan tingkat kapasitas maksimum belum terverifikasi.

### Handover Patterns

Analisis menemukan beberapa transisi antardepartemen yang berkaitan dengan waiting time tinggi.

Transisi **Finance → Academic Affairs** terjadi sebanyak **360 kali** dengan average waiting time aktivitas penerima sebesar **124,97 menit**.

Transisi **Admissions → Academic Affairs** terjadi sebanyak **414 kali** dengan average waiting time sebesar **91,01 menit**.

Selain itu, transisi Academic Affairs → Registry terjadi sebanyak 328 kali dengan average waiting time sebesar 88,16 menit.

Temuan ini menunjukkan bahwa aktivitas yang mengikuti perpindahan antardepartemen merupakan area yang relevan untuk evaluasi koordinasi dan antrean.

Namun, waktu tunggu yang tercatat tidak membuktikan bahwa proses handover menyebabkan keterlambatan.

### Case Complexity Patterns

Academic Affairs memiliki average waiting time sebesar:

- High Complexity: 194,13 menit.
- Medium Complexity: 118,15 menit.
- Low Complexity: 78,17 menit.

Finance dan Admissions juga menunjukkan average waiting time lebih tinggi pada kelompok High Complexity dibandingkan Low Complexity.

Sebaliknya, pada Registry, Medium Complexity memiliki average waiting time lebih tinggi daripada High Complexity.

Hal tersebut menunjukkan bahwa kompleksitas aplikasi berkaitan dengan variasi waiting time, tetapi hubungan tersebut berbeda antardepartemen.

Karena itu, case complexity tidak dapat dianggap sebagai satu-satunya penyebab administrative delays.

## 3. Diagnostic Reasoning

### Staff Allocation and Workload Distribution

Konsentrasi processing workload pada sejumlah employee menunjukkan perlunya pemeriksaan lebih lanjut terhadap pembagian tugas.

Employee dengan volume pekerjaan tinggi mungkin menangani lebih banyak aktivitas karena perbedaan penugasan, keahlian, jadwal, atau karakteristik aplikasi.

Namun, **high workload tidak otomatis membuktikan staff overload**.

Untuk menentukan apakah staff allocation merupakan penyebab bottleneck, diperlukan informasi tambahan mengenai:

- Actual employee working hours.
- Staff availability dan shift schedules.
- Assigned responsibilities dan role specialization.
- Workload arrival patterns.
- Utilization dan idle capacity.
- Processing requirements berdasarkan case complexity.

Dataset menyediakan recorded activity processing durations, tetapi tidak menyediakan seluruh informasi tersebut secara memadai.

Oleh karena itu, analisis menunjukkan kemungkinan ketidakseimbangan pembagian pekerjaan, bukan bukti pasti bahwa staf yang tersedia tidak mencukupi.

### Queue-Related Bottlenecks

Academic Affairs memiliki average waiting time tertinggi sekaligus SLA violations terbanyak.

Aktivitas seperti Eligibility Review, Academic Advising, dan Placement Test perlu menjadi prioritas investigasi antrean.

Analisis tambahan Q08 menunjukkan bahwa tiga aktivitas dengan accumulated waiting time tertinggi adalah:

- **Academic Advising** — Total Waiting (Minutes): 44.933; SLA Violations: 30
- **Eligibility Review** — Total Waiting (Minutes): 37.677; SLA Violations: 31
- **Financial Clearance** — Total Waiting (Minutes): 37.459; SLA Violations: 22
- **Total** — Total Waiting (Minutes): **120.069**; SLA Violations: **83**

Hasil ini menunjukkan bahwa sebagian besar fokus perbaikan dapat diarahkan pada aktivitas Academic Affairs dan Finance.

Namun, waiting time yang tinggi belum membuktikan bahwa kekurangan staf merupakan penyebabnya.

Antrean dapat dipengaruhi oleh activity dependencies, case priority, resource availability, dan perbedaan kompleksitas.

Distribusi waiting time juga perlu diperhatikan karena average waiting time dapat dipengaruhi oleh sejumlah events dengan nilai ekstrem.

### Interdepartmental Handover

Transisi Finance → Academic Affairs memiliki average waiting time aktivitas penerima sebesar 124,97 menit.

Pola tersebut menunjukkan adanya waiting time yang cukup tinggi pada aktivitas yang mengikuti transisi antarbagian.

Namun, **handover sequence dan waiting time tidak boleh langsung dianggap memiliki hubungan kausal**.

Waiting time dapat timbul akibat antrean pada aktivitas berikutnya, kebutuhan pemeriksaan akademik, penjadwalan, atau dependencies lain.

Untuk mengetahui apakah handover menimbulkan delay tambahan, universitas perlu memeriksa actual transfer procedures, status pekerjaan saat dialihkan, dan timestamp yang relevan.

### Case Complexity

Analisis menunjukkan bahwa High Complexity pada Academic Affairs memiliki average waiting time sebesar 194,13 menit.

Nilai tersebut lebih tinggi dibandingkan kelompok Medium dan Low Complexity.

Namun, Registry memperlihatkan pola yang berbeda karena Medium Complexity memiliki average waiting time lebih tinggi daripada High Complexity.

Oleh karena itu, case complexity merupakan salah satu faktor yang perlu diuji, tetapi belum dapat dinyatakan sebagai root cause utama untuk seluruh departemen.

Analisis lebih lanjut perlu membandingkan jumlah cases, processing requirements, dan aktivitas tambahan berdasarkan tingkat kompleksitas.

### Automation versus Human Resources

Dua employee IDs dengan peran Portal Automation tidak dapat diperlakukan sebagai human staff yang tersedia untuk redistribusi jadwal.

Automation memiliki fungsi dan keterbatasan yang berbeda dari Admissions Officers, Academic Reviewers, Academic Advisors, Bursars, dan Registrars.

Selain itu, staf manusia dari satu department belum tentu dapat dipindahkan ke department lain karena perbedaan keahlian, akses sistem, dan kewenangan administratif maupun akademik.

Dengan demikian, rekomendasi staff reallocation harus mempertimbangkan role eligibility dan operational feasibility.

### Diagnostic Conclusion

Hasil Q05 menunjukkan adanya pola resource concentration, waiting time, handover-associated delays, dan complexity-related variation.

Temuan tersebut mendukung perlunya investigasi terhadap staff allocation, queue management, dan koordinasi antardepartemen.

Namun, data belum membuktikan satu penyebab tunggal dari seluruh bottleneck.

Oleh karena itu, rekomendasi perbaikan harus diuji melalui pilot operational improvement dan analisis lanjutan, bukan hanya berdasarkan perbedaan average waiting time atau employee workload.

## 4. Business & Financial Implication

### Administrative Effectiveness

Resource bottlenecks berpotensi memengaruhi kecepatan penyelesaian aktivitas administratif dan kualitas student service.

Konsentrasi pekerjaan pada employee tertentu dapat menimbulkan risiko antrean apabila incoming workload melebihi kapasitas sumber daya yang tersedia pada periode tertentu.

Interdepartmental dependencies juga dapat memengaruhi kelancaran alur admission hingga registration.

Namun, dampak terhadap completion rate atau calendar throughput perlu diukur secara terpisah.

### Processing Capacity

Processing capacity merupakan kemampuan sumber daya untuk menyelesaikan aktivitas dalam waktu tertentu.

Untuk menghitung kapasitas aktual, diperlukan informasi mengenai jumlah human resources, working hours, skill availability, processing duration, dan operational constraints.

Total processing time yang dicatat dalam dataset menunjukkan banyaknya waktu pemrosesan aktivitas, **bukan kapasitas maksimum staf atau persentase utilisasi**.

Demikian pula, jumlah events per employee tidak otomatis menunjukkan kapasitas yang tersisa.

Karena itu, Q05 belum dapat menentukan secara pasti berapa banyak tambahan applications yang dapat diselesaikan hanya dengan redistribusi pekerjaan.

### Administrative Cost

Recorded department costs menunjukkan bahwa Academic Affairs memiliki administrative cost tertinggi, yaitu sekitar Rp826,43 juta.

Admissions mencatat biaya sekitar Rp645,63 juta, Registry sekitar Rp513,55 juta, dan Finance sekitar Rp468,94 juta.

Secara keseluruhan:

- **Total Operational Cost (IDR):** Rp2.454.558.960,14
- **Total Operational Cost (USD):** USD 137.133,86
- **Total Administrative Fee Revenue (USD):** USD 79.042,50
- **Administrative Fee Contribution (USD):** USD -58.091,36
- **Administrative Fee Contribution (IDR):** Rp-1.039.777.252,64

Administrative Fee Contribution dihitung dari administrative/registration fee revenue dikurangi recorded operational cost.

Nilai tersebut bukan audited net profit universitas karena dataset tidak mencakup seluruh tuition income.

### Financial Implication of Resource Bottlenecks

Waiting time dan workload concentration dapat mencerminkan potensi masalah efisiensi pelayanan.

Namun, **waiting time tidak otomatis menjadi cash savings**.

Apabila penjadwalan diperbaiki tetapi employee salaries dan overhead tetap sama, pengeluaran kas belum tentu berkurang.

Tambahan revenue juga tidak dapat diklaim hanya karena waiting time diperkirakan menurun.

Untuk mengakui manfaat finansial, universitas harus membuktikan adanya genuinely avoidable operating expenditure atau incremental revenue yang dapat direalisasikan.

### Connection to Q08 — Staff Scheduling Optimization

Q08 mengembangkan temuan resource bottlenecks menjadi simulasi staff scheduling.

Dua alternatif To-Be yang dianalisis adalah:

- **Assumed Waiting Reduction** — Staff Reallocation: 10%; Temporary Overtime: 20%
- **Estimated Waiting Saved (Minutes)** — Staff Reallocation: 12.006,90; Temporary Overtime: 24.013,80
- **Additional Labor Hours** — Staff Reallocation: 0; Temporary Overtime: 986
- **Additional Operating Cost (USD)** — Staff Reallocation: 0,00; Temporary Overtime: 43.405,45
- **Net Financial Benefit (USD)** — Staff Reallocation: 0,00; Temporary Overtime: -43.405,45

Staff Reallocation mengasumsikan pengurangan waiting time sebesar 10% tanpa tambahan paid labor hours dalam model.

Namun, implementation, coordination, dan transition costs belum dikuantifikasi sehingga net benefit sebesar USD 0 tidak berarti bahwa intervensi tersebut pasti gratis.

Temporary Overtime mengasumsikan pengurangan waiting time sebesar 20%, tetapi memerlukan additional labor expenditure sebesar USD 43.405,45.

Pengurangan waiting time pada kedua alternatif merupakan asumsi what-if, bukan hasil implementasi aktual.

Hasil ini memperlihatkan bahwa keputusan staff scheduling harus mempertimbangkan operational benefit sekaligus incremental cost.

## 5. As-Is vs No-Action vs To-Be

Q05 merupakan Diagnostic Analysis, sedangkan simulasi finansial dari proposed staff scheduling improvement dilakukan melalui Q08.

### Operational Scenario Comparison

- **Staff Workload** — As-Is: Aktivitas terkonsentrasi pada beberapa employee; No-Action: Distribusi pekerjaan diasumsikan berlanjut; To-Be (Proposed): Evaluasi workload balancing berdasarkan role dan actual availability
- **Waiting Time** — As-Is: Academic Affairs rata-rata 116,51 menit; No-Action: Potensi antrean tetap ada; To-Be (Proposed): Penjadwalan dan queue management yang lebih terarah
- **SLA Violations** — As-Is: 205 events; No-Action: Risiko pelanggaran SLA berlanjut; To-Be (Proposed): Monitoring dan tindak lanjut aktivitas berisiko
- **Handover** — As-Is: 3.006 transisi antar-employee IDs; No-Action: Pola transisi diperkirakan berlanjut; To-Be (Proposed): Memperbaiki koordinasi dan prosedur perpindahan pekerjaan
- **Case Complexity** — As-Is: Waiting time berbeda berdasarkan complexity; No-Action: Kebutuhan penanganan khusus tetap ada; To-Be (Proposed): Alokasi pekerjaan sesuai kompleksitas dan keahlian
- **Administrative Cost** — As-Is: IDR 2,45 miliar; No-Action: Biaya dasar diasumsikan tetap pada volume sebanding; To-Be (Proposed): Menguji manfaat operasional terhadap additional costs

### As-Is Interpretation

As-Is menunjukkan perbedaan workload, waiting time, dan SLA violations antara departemen dan employee.

Admissions menangani volume events terbanyak, sedangkan Academic Affairs memiliki average waiting time dan SLA violations tertinggi.

Transisi Finance → Academic Affairs memiliki waiting time aktivitas penerima yang tinggi, sementara High Complexity pada Academic Affairs juga berkaitan dengan waiting time lebih besar.

Temuan tersebut mendukung evaluasi staff scheduling dan queue management.

### No-Action Consequences

No-Action mengasumsikan bahwa kondisi operasional, volume, dan horizon analisis tetap sebanding dengan As-Is.

Jika tidak dilakukan perbaikan, universitas berisiko mempertahankan:

- Konsentrasi workload pada sejumlah employee.
- Waiting time tinggi pada beberapa aktivitas akademik dan finansial.
- SLA violations yang belum ditangani.
- Hambatan koordinasi antardepartemen.
- Ketidakseimbangan pelayanan terhadap aplikasi dengan kompleksitas berbeda.

Namun, No-Action tidak menimbulkan implementation cost baru dalam model.

Besarnya kerugian tambahan akibat mempertahankan bottleneck belum dapat dihitung secara kausal dari data yang tersedia.

### To-Be — Staff Reallocation

Berdasarkan Q08, Staff Reallocation menyimulasikan penurunan waiting time sebesar **10%** pada tiga aktivitas prioritas.

Estimated waiting time reduction adalah **12.006,90 menit**.

Dalam financial scenario, tidak ada tambahan paid labor hours, avoidable savings, atau incremental revenue yang dikuantifikasi.

Dengan demikian, modeled net financial benefit adalah **USD 0**, dan total contribution tetap sebesar:

- USD -58.091,36.
- IDR -1.039.777.252,64.

Nilai tersebut tidak membuktikan bahwa staff reallocation dapat dilaksanakan tanpa biaya karena training, coordination, dan transition costs belum dimasukkan.

### To-Be — Temporary Overtime

Temporary Overtime menyimulasikan penurunan waiting time sebesar **20%**, dengan estimated waiting time reduction sebesar **24.013,80 menit**.

Model membutuhkan tambahan **986 labor hours** dengan estimated additional operating cost sebesar:

- USD 43.405,45.
- IDR 776.914.149,55.

Karena tidak terdapat additional revenue atau avoidable cash savings yang dibuktikan dalam model, Net Financial Benefit menjadi:

- **USD -43.405,45**.
- **IDR -776.914.149,55**.

Total contribution pada skenario overtime adalah:

- **USD -101.496,81**.
- **IDR -1.816.691.402,19**.

Dengan demikian, broad implementation Temporary Overtime tidak dapat dinyatakan layak secara finansial hanya berdasarkan asumsi pengurangan waiting time.

### Financial Scenario Comparison

- **As-Is** — Net Benefit (USD): 0,00; Total Contribution (USD): -58.091,36; Total Contribution (IDR): -1.039.777.252,64
- **No-Action** — Net Benefit (USD): 0,00; Total Contribution (USD): -58.091,36; Total Contribution (IDR): -1.039.777.252,64
- **To-Be: Staff Reallocation** — Net Benefit (USD): 0,00; Total Contribution (USD): -58.091,36; Total Contribution (IDR): -1.039.777.252,64
- **To-Be: Temporary Overtime** — Net Benefit (USD): -43.405,45; Total Contribution (USD): -101.496,81; Total Contribution (IDR): -1.816.691.402,19

Seluruh financial scenario menggunakan kurs referensi Bank Indonesia tanggal 13 Oktober 2026 sebesar **IDR 17.899 per USD**.

Hasil To-Be merupakan simulasi bersyarat dan belum menunjukkan dampak aktual setelah perubahan jadwal staf.

## 6. Recommendation, Risk, Assumptions

### Recommendation

Berdasarkan hasil Administrative Resource Bottlenecks Analysis, universitas direkomendasikan untuk melakukan tindakan berikut.

1. **Workload Balancing.** Mengevaluasi pembagian pekerjaan berdasarkan jumlah cases, processing requirements, role specialization, dan actual employee availability.

2. **Academic Affairs Scheduling Review.** Memprioritaskan Eligibility Review dan Academic Advising karena memiliki accumulated waiting time dan SLA violations yang tinggi.

3. **Finance Queue Review.** Meninjau Financial Clearance dan hubungan aktivitas Finance → Academic Affairs untuk menentukan apakah antrean berkaitan dengan dependency atau scheduling.

4. **Handover Standardization.** Mengembangkan prosedur perpindahan pekerjaan dan pelacakan status yang jelas agar hambatan koordinasi dapat diidentifikasi secara terukur.

5. **Complexity-Based Work Allocation.** Mempertimbangkan case complexity saat mengalokasikan pekerjaan, tanpa mengasumsikan bahwa seluruh High Complexity cases memerlukan solusi yang sama.

6. **Separate Human and Automated Resources.** Memisahkan Portal Automation dari human resources ketika menghitung staffing capacity dan merancang rescheduling.

7. **Resource Performance Monitoring.** Memantau event volume, recorded processing time, waiting time, SLA violations, serta administrative cost berdasarkan department dan employee.

8. **Limited Staff Reallocation Pilot.** Menguji penyesuaian jadwal staf yang memenuhi syarat pada periode antrean tinggi, dengan memantau dampaknya terhadap aktivitas asal maupun aktivitas tujuan.

9. **Financial Evaluation Before Overtime.** Mempertimbangkan tambahan jam kerja hanya jika manfaat pelayanan yang terukur dapat membenarkan incremental labor cost.

### Risks

Risiko utama yang perlu diperhatikan meliputi:

- Penambahan staf atau overtime dapat meningkatkan operational cost.
- Staff reallocation dapat menyebabkan antrean baru pada aktivitas asal.
- Tidak semua employee memiliki keahlian atau kewenangan yang dapat dipertukarkan.
- Portal Automation tidak dapat diperlakukan sebagai tenaga kerja manusia.
- Handover-associated waiting time tidak membuktikan penyebab keterlambatan.
- Perbedaan case complexity dapat membutuhkan penanganan khusus.
- Penurunan waiting time belum tentu menghasilkan additional completed registrations.
- Pengurangan processing delay tidak otomatis mengurangi cash expenditure.
- Training, coordination, dan transition costs belum dikuantifikasi.
- Estimated hourly labor cost belum tentu sesuai dengan real payroll atau overtime wage.
- Perubahan penjadwalan tidak boleh mengurangi kualitas pelayanan dan academic controls.

### Assumptions

Analisis menggunakan asumsi berikut:

- Dataset mencakup 5.014 events dan 417 admission applications.
- Setiap event dihubungkan dengan employee ID dan department yang tercatat.
- Terdapat 13 recorded employee IDs, termasuk dua Portal Automation.
- Human staff dan automation dibedakan dalam rekomendasi staffing.
- Recorded workload dihitung dari event count dan akumulasi activity processing duration.
- Handover analysis menggunakan transisi antar-employee IDs yang berbeda dalam urutan event suatu case.
- Waiting time pada handover analysis merupakan waiting time aktivitas penerima.
- Ambang 60 menit pada Queue Analysis merupakan indikator analitis, bukan official SLA threshold.
- Total processing hours tidak dianggap sebagai available work hours atau verified staff utilization.
- Timestamp dataset menggunakan UTC.
- No-Action mempertahankan volume, horizon, dan financial baseline As-Is.
- Staff Reallocation menggunakan asumsi 10% waiting time reduction.
- Temporary Overtime menggunakan asumsi 20% waiting time reduction.
- Implementation dan transition costs Staff Reallocation belum dimasukkan ke model.
- Estimated waiting reduction tidak otomatis dikonversi menjadi cash savings atau incremental revenue.
- Financial conversion menggunakan kurs BI tanggal 13 Oktober 2026 sebesar IDR 17.899/USD.

### Conclusion

Analisis Administrative Resource Bottlenecks menunjukkan adanya variasi recorded workload, waiting time, SLA violations, dan handover patterns pada proses Student Admission-to-Course Registration.

Admissions menangani volume aktivitas terbanyak, yaitu **2.019 events**, sementara Academic Affairs memiliki average waiting time tertinggi sebesar **116,51 menit** dan jumlah SLA violations terbanyak, yaitu **68 events**.

Pada employee level, sejumlah staf menangani volume dan durasi aktivitas yang relatif besar.

Analisis handover menemukan 3.006 transisi antar-employee IDs, dengan beberapa pola yang berkaitan dengan waiting time tinggi, khususnya Finance → Academic Affairs.

Case complexity juga berhubungan dengan perbedaan waiting time, tetapi tidak sepenuhnya menjelaskan seluruh pola keterlambatan.

Namun, data belum cukup untuk membuktikan bahwa staff shortage, handover, atau complexity merupakan penyebab tunggal bottleneck.

Simulasi lanjutan Q08 menunjukkan bahwa Staff Reallocation dapat menjadi hipotesis perbaikan awal dengan asumsi pengurangan waiting time sebesar 10%, sementara Temporary Overtime memerlukan additional operating cost yang besar.

Oleh karena itu, universitas direkomendasikan untuk memprioritaskan investigasi queue, workload balancing, koordinasi antardepartemen, dan limited staff reallocation pilot sebelum memutuskan penambahan jam kerja.

Rekomendasi perlu mempertahankan academic controls dan didasarkan pada operational results serta genuinely avoidable costs yang dapat diverifikasi.

## 7. Evidence File Paths / SQL References

### SQL Analysis

`02_SQL/queries_by_question/Q05.sql`

### Cleaned Dataset

`01_DATA/cleaned/celonis_event_log_clean.csv`

### Q05 Evidence

`03_CELONIS_EVIDENCE/Q05/Q05_staff_workload.png`

`03_CELONIS_EVIDENCE/Q05/Q05_handover_analysis.png`

`03_CELONIS_EVIDENCE/Q05/Q05_queue_complexity.png`

`03_CELONIS_EVIDENCE/Q05/Q05_financial_capacity.png`

### Supporting Q08 Analysis

`02_SQL/queries_by_question/Q08.sql`

`03_CELONIS_EVIDENCE/Q08/Q08_queue_analysis.png`

`03_CELONIS_EVIDENCE/Q08/Q08_employee_workload.png`

`03_CELONIS_EVIDENCE/Q08/Q08_department_staffing.png`

`03_CELONIS_EVIDENCE/Q08/Q08_financial_scenario.png`

### Financial Documentation

`05_FINANCIAL/financial_baseline.csv`

`05_FINANCIAL/scenario_comparison.csv`

`05_FINANCIAL/scenario_assumptions.md`

`05_FINANCIAL/exchange_rate.csv`

### Catatan Evidence

Seluruh analisis dan evidence dihasilkan dengan DuckDB SQL terhadap cleaned event log `01_DATA/cleaned/celonis_event_log_clean.csv`.

Hasil query dan grafik `bar()` workload, handover, queue, dan financial capacity diambil sebagai screenshot langsung dari panel Results DuckDB di VS Code.
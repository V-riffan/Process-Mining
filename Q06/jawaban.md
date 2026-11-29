# Q06 — Throughput and Fee Contribution

## 1. Evidence & Data Source

Analisis **Throughput and Fee Contribution** dilakukan untuk mengevaluasi hubungan antara Application Throughput Time, application outcomes, administrative cost, administrative fee revenue, dan profit contribution dalam proses Student Admission-to-Course Registration pada Simulated University.

Tujuan utama analisis adalah membandingkan kinerja operasional dan finansial berdasarkan kelompok admission applications serta menjawab pertanyaan apakah aplikasi yang membutuhkan waktu penyelesaian lebih lama selalu menghasilkan financial contribution yang lebih rendah.

Analisis menggunakan DuckDB SQL terhadap cleaned event log `01_DATA/cleaned/celonis_event_log_clean.csv` yang telah melalui Data Cleaning dan Data Validation.

Setiap `case_id` merepresentasikan satu admission application, sedangkan setiap event merepresentasikan satu completed activity execution.

Periode analisis mencakup **Oktober 2025–September 2026**.

### Dataset Summary

| Indicator | Result |
|---|---:|
| Total Events | 5.014 |
| Total Cases | 417 |
| Unique Activities | 16 |
| Registration Completed | 352 |
| Offer Declined | 24 |
| Other / Not Completed | 41 |
| Registration Completion Rate | 84,41% |

Analisis dilakukan melalui beberapa pendekatan utama:

1. **Throughput by Application Outcome and Case Type:** Membandingkan average throughput berdasarkan outcome dan jenis admission application.
2. **Fast vs Slow Case Analysis:** Mengelompokkan aplikasi berdasarkan throughput time untuk membandingkan financial performance.
3. **Financial Comparison:** Membandingkan administrative cost, fee revenue, contribution, dan Fee Cost Coverage.
4. **Overall Financial Baseline:** Menghubungkan hasil kelompok dengan financial performance seluruh dataset.

### Application Throughput Time

Throughput time dihitung berdasarkan waktu mulai aktivitas paling awal hingga waktu selesai aktivitas paling akhir pada setiap case.

**Application Throughput Time = Latest Activity End Time − Earliest Activity Start Time**

Pengukuran ini merepresentasikan elapsed time pada tingkat case, bukan jumlah seluruh activity processing durations.

### Throughput by Application Outcome and Case Type

| Application Outcome | Case Type | Cases | Avg Throughput (Days) |
|---|---|---:|---:|
| Offer Declined | Postgraduate | 11 | 0,30 |
| Offer Declined | Transfer | 10 | 0,17 |
| Offer Declined | Undergraduate | 3 | 0,09 |
| Other / Not Completed | Postgraduate | 12 | 0,10 |
| Other / Not Completed | Transfer | 15 | 0,10 |
| Other / Not Completed | Undergraduate | 14 | 0,10 |
| Registration Completed | Postgraduate | 110 | 0,67 |
| Registration Completed | Transfer | 125 | 0,75 |
| Registration Completed | Undergraduate | 117 | 0,69 |

Pada kelompok Registration Completed, aplikasi Transfer memiliki average throughput time tertinggi sebesar **0,75 hari**, diikuti Undergraduate sebesar 0,69 hari dan Postgraduate sebesar 0,67 hari.

### Fast vs Slow Case Classification

Untuk membandingkan aplikasi dengan outcome yang sebanding, setiap kelompok application outcome dibagi menjadi Fast dan Slow menggunakan fungsi SQL `NTILE(2)` berdasarkan throughput time.

Pengelompokan dilakukan **di dalam masing-masing application outcome**, bukan dengan menggunakan satu threshold durasi yang sama untuk seluruh aplikasi.

| Application Outcome | Group | Cases | Avg Throughput (Days) | Avg Contribution (IDR) |
|---|---|---:|---:|---:|
| Offer Declined | Fast | 12 | 0,09 | -2.425.046,02 |
| Offer Declined | Slow | 12 | 0,35 | -3.327.528,51 |
| Other / Not Completed | Fast | 21 | 0,08 | -2.188.800,52 |
| Other / Not Completed | Slow | 20 | 0,11 | -2.976.657,40 |
| Registration Completed | Fast | 176 | 0,20 | -2.190.438,94 |
| Registration Completed | Slow | 176 | 1,21 | -2.725.745,15 |

Nilai average contribution merupakan rata-rata contribution per admission application pada kelompok terkait.

Kelompok Fast dan Slow tidak otomatis menunjukkan perbedaan efisiensi yang disebabkan oleh kecepatan proses karena case complexity, jumlah aktivitas, dan faktor operasional lainnya belum dikendalikan secara statistik.

### Financial Comparison — Registration Completed

| Financial Indicator | Fast | Slow |
|---|---:|---:|
| Total Cases | 176 | 176 |
| Total Cost (IDR) | 1.089.878.702,00 | 1.190.151.405,00 |
| Total Revenue (IDR) | 704.361.448,00 | 710.420.259,50 |
| Total Contribution (IDR) | -385.517.253,50 | -479.731.145,90 |
| Avg Contribution (IDR) | -2.190.438,94 | -2.725.745,15 |
| Total Cost (USD) | 60.890,48 | 66.492,62 |
| Total Revenue (USD) | 39.352,00 | 39.690,50 |
| Total Contribution (USD) | -21.538,48 | -26.802,12 |
| Fee Cost Coverage | 64,63% | 59,69% |

Perbedaan kecil akibat pembulatan pada angka ringkasan IDR perlu dirujuk kembali ke hasil SQL berpresisi penuh apabila dilakukan rekonsiliasi nominal.

**Fee Cost Coverage = Total Administrative Fee Revenue / Total Administrative Cost × 100%**

Indikator tersebut menunjukkan persentase recorded administrative cost yang tertutup oleh administrative fee revenue.

Fee Cost Coverage bukan profit margin dan tidak mewakili keseluruhan profitability universitas.

### Overall Financial Performance

| Financial Indicator | IDR | USD |
|---|---:|---:|
| Total Administrative Cost | 2.454.558.960,14 | 137.133,86 |
| Total Administrative Fee Revenue | 1.414.781.707,50 | 79.042,50 |
| **Administrative Fee Contribution** | **-1.039.777.252,64** | **-58.091,36** |

Nilai USD dan IDR merepresentasikan nominal finansial yang sama sehingga tidak boleh dijumlahkan.

Konversi analitis menggunakan kurs referensi Bank Indonesia tanggal **13 Oktober 2026 sebesar IDR 17.899 per USD**.

## 2. Descriptive Finding

### Throughput Differences by Application Outcome

Hasil analisis menunjukkan adanya perbedaan Application Throughput Time antarapplication outcomes dan case types.

Kelompok Registration Completed secara umum memiliki throughput time lebih panjang dibandingkan kelompok Other / Not Completed.

Hal tersebut berkaitan dengan perbedaan jalur proses yang ditempuh.

Completed applications menjalani tahapan administratif, akademik, finansial, dan registrasi yang lebih lengkap.

Sementara itu, aplikasi yang berakhir pada tahap lebih awal memiliki lebih sedikit aktivitas yang harus diselesaikan.

Oleh karena itu, perbandingan throughput antaroutcome harus mempertimbangkan perbedaan jumlah dan jenis aktivitas.

Durasi yang lebih pendek tidak otomatis menunjukkan proses yang lebih efisien karena sebagian aplikasi memang berhenti sebelum registrasi.

### Throughput by Case Type

Pada Registration Completed, average throughput time adalah:

| Case Type | Cases | Avg Throughput (Days) |
|---|---:|---:|
| Postgraduate | 110 | 0,67 |
| Transfer | 125 | 0,75 |
| Undergraduate | 117 | 0,69 |

Aplikasi Transfer mencatat rata-rata throughput tertinggi sebesar 0,75 hari.

Namun, perbedaan tersebut belum membuktikan bahwa jenis aplikasi Transfer secara langsung menyebabkan keterlambatan.

Perbedaan kebutuhan dokumen, case complexity, program requirements, dan aktivitas tambahan dapat turut memengaruhi throughput time.

### Fast vs Slow Financial Performance

Hasil pengelompokan menunjukkan bahwa kelompok Slow memiliki average contribution yang lebih negatif daripada kelompok Fast pada ketiga application outcomes.

**Registration Completed**

- Fast: average throughput 0,20 hari dan average contribution -Rp2.190.438,94.
- Slow: average throughput 1,21 hari dan average contribution -Rp2.725.745,15.

**Offer Declined**

- Fast: average throughput 0,09 hari dan average contribution -Rp2.425.046,02.
- Slow: average throughput 0,35 hari dan average contribution -Rp3.327.528,51.

**Other / Not Completed**

- Fast: average throughput 0,08 hari dan average contribution -Rp2.188.800,52.
- Slow: average throughput 0,11 hari dan average contribution -Rp2.976.657,40.

Perbandingan ini menunjukkan bahwa dalam kelompok data yang dianalisis, aplikasi dengan throughput lebih panjang cenderung memiliki average contribution lebih negatif.

Namun, pola tersebut hanya merupakan **hubungan deskriptif pada tingkat kelompok**.

### Financial Difference in Completed Registrations

Pada Registration Completed, terdapat 176 cases dalam kelompok Fast dan 176 cases dalam kelompok Slow.

Average contribution kelompok Fast adalah -Rp2.190.438,94, sedangkan kelompok Slow sebesar -Rp2.725.745,15.

Selisih average contribution adalah:

**Rp2.725.745,15 − Rp2.190.438,94 = Rp535.306,21 per application**

Kelompok Slow juga memiliki total administrative cost yang lebih tinggi dibandingkan kelompok Fast.

Walaupun kelompok Slow mencatat fee revenue sedikit lebih tinggi, kenaikan revenue tersebut tidak cukup menutup perbedaan recorded administrative cost.

Hal ini menyebabkan total contribution kelompok Slow lebih negatif.

### Fee Cost Coverage

Fee Cost Coverage kelompok Fast sebesar **64,63%**, sedangkan kelompok Slow sebesar **59,69%**.

Artinya, pada kelompok Fast, recorded administrative fee revenue menutup sekitar 64,63% administrative cost.

Pada kelompok Slow, recorded administrative fee revenue menutup sekitar 59,69% administrative cost.

Dengan demikian, kelompok Slow memiliki cost coverage yang lebih rendah.

Namun, perbedaan tersebut belum membuktikan bahwa mempercepat aplikasi Slow secara otomatis akan meningkatkan financial contribution.

### Case-Level Evidence

Perbandingan Fast vs Slow menunjukkan rata-rata kelompok lambat lebih rugi. Namun, pertanyaan Q06 adalah apakah kasus lambat **selalu** kurang menguntungkan, sehingga perlu diuji pada level case.

| Application Outcome | Cases | Korelasi Throughput vs Contribution |
|---|---:|---:|
| Registration Completed | 352 | -0,124 |
| Other / Not Completed | 41 | -0,979 |
| Offer Declined | 24 | -0,786 |

| Kuartil Throughput (Registration Completed) | Rentang (hari) | Avg Contribution (IDR) | % High Complexity |
|---|---:|---:|---:|
| Q1 (tercepat) | 0,14–0,19 | -1.382.809,62 | 0,0% |
| Q2 | 0,19–0,31 | -2.998.068,26 | 17,0% |
| Q3 | 0,33–0,86 | -2.079.320,73 | 1,1% |
| Q4 (terlambat) | 0,86–2,97 | -3.372.169,57 | 51,1% |

Pada Registration Completed, korelasi throughput dengan contribution hanya **-0,124 (lemah)**. Kuartil Q2 bahkan lebih rugi daripada Q3 walaupun lebih cepat. Selain itu, **48 dari 176 kasus lambat (27,3%)** memiliki contribution lebih tinggi daripada median kasus cepat.

Sebaliknya, pada Other / Not Completed dan Offer Declined, korelasinya kuat (-0,979 dan -0,786). Pada kasus yang tidak selesai, fee tidak diterima, sehingga setiap tambahan aktivitas dan waktu hampir langsung menambah kerugian.

Kuartil terlambat didominasi High complexity (51,1%), sehingga perbedaan contribution lebih banyak dijelaskan oleh complexity dan aktivitas tambahan (misalnya Placement Test) daripada oleh durasi itu sendiri.

Sumber: `02_SQL/queries_by_question/Q06.sql` bagian Case-Level Evidence.

## 3. Diagnostic Reasoning

### Relationship between Throughput and Financial Contribution

Hasil analisis menunjukkan adanya perbedaan financial contribution antara kelompok Fast dan Slow.

Secara deskriptif, kelompok Slow memiliki average contribution yang lebih negatif pada seluruh application outcomes yang dianalisis.

Akan tetapi, **perbedaan tersebut tidak membuktikan bahwa durasi proses yang lebih panjang merupakan penyebab langsung rendahnya contribution**.

Throughput time dapat berkaitan dengan berbagai faktor lain yang juga memengaruhi operational cost dan revenue.

Oleh karena itu, penjelasan diagnostik perlu mempertimbangkan karakteristik proses secara lebih luas.

### Activity Count and Process Variants

Salah satu faktor yang perlu diperhatikan adalah jumlah dan jenis aktivitas pada setiap admission application.

Completed applications menjalani aktivitas lebih lengkap dibandingkan aplikasi yang berhenti sebelum Registration Finalized.

Selain itu, beberapa jalur proses dapat memiliki aktivitas tambahan seperti Placement Test atau repeated Document Verification.

Hasil Q01 menunjukkan bahwa Process Variants memiliki perbedaan throughput time, administrative cost, dan contribution.

Variasi tersebut menunjukkan pentingnya membandingkan aplikasi berdasarkan jalur dan persyaratan proses yang relevan.

Namun, keberadaan aktivitas tambahan tidak otomatis membuktikan bahwa aktivitas tersebut tidak diperlukan atau menyebabkan pemborosan.

### Waiting Time and Administrative Delays

Hasil Q03 menunjukkan bahwa beberapa aktivitas memiliki waiting time yang tinggi, terutama:

- Placement Test.
- Academic Advising.
- Financial Clearance.
- Eligibility Review.
- Course Selection.

Waiting time dapat berkontribusi terhadap elapsed time suatu application case.

Namun, **waiting time tidak otomatis menjadi additional financial cost**.

Sebagai contoh, aplikasi mungkin menunggu lebih lama tanpa menyebabkan tambahan biaya tenaga kerja apabila gaji dan overhead tetap sama.

Diperlukan bukti mengenai overtime, repeated processing, atau genuinely avoidable expenditure sebelum keterlambatan dapat dikaitkan dengan biaya tambahan secara langsung.

### Staff Allocation and Handover

Hasil Q05 menunjukkan variasi recorded workload pada employee dan department serta beberapa handover patterns yang berkaitan dengan waiting time tinggi.

Resource allocation dan interdepartmental coordination dapat memengaruhi kelancaran proses administratif.

Namun, handover-associated waiting time tidak membuktikan bahwa handover menyebabkan throughput menjadi lebih panjang.

Selain itu, dataset belum menyediakan informasi actual employee shifts dan available capacity yang cukup untuk menentukan tingkat utilisasi staf secara pasti.

Oleh karena itu, hubungan antara workload, waiting time, dan throughput membutuhkan investigasi lanjutan.

### Case Complexity

Perbedaan case complexity juga dapat memengaruhi jumlah aktivitas dan kebutuhan pemrosesan.

Aplikasi High Complexity mungkin membutuhkan lebih banyak pemeriksaan, tetapi hubungan antara complexity dan throughput dapat berbeda berdasarkan department maupun case type.

Karena itu, pengaruh case complexity belum dapat diisolasi hanya melalui perbandingan Fast vs Slow.

Analisis lanjutan perlu membandingkan aktivitas, complexity, dan cost pada kelompok aplikasi yang lebih homogen.

### Application Outcomes

Application outcome juga penting dalam menjelaskan perbedaan throughput dan financial contribution.

Sebanyak 352 applications mencapai Registration Finalized, sedangkan 65 applications tidak menyelesaikan registrasi.

Hasil audit Q09 menunjukkan bahwa 41 Other / Not Completed cases sudah memiliki Application Closed dan Admission Decision, tetapi tidak memiliki Offer Issued.

Kelompok tersebut tidak dapat dianggap sebagai aplikasi aktif yang hanya sedang menunggu registrasi.

Selain itu, 24 cases memiliki Offer Declined.

Dengan demikian, aplikasi yang berhenti lebih awal tidak otomatis mencerminkan proses yang lebih efisien atau peluang revenue yang pasti hilang.

Penilaian financial performance harus mempertimbangkan outcome dan admission eligibility.

### Are Slower Cases Always Less Profitable?

**Tidak. Kasus yang lebih lambat tidak selalu kurang menguntungkan.**

Dalam analisis kelompok Q06, seluruh kelompok Slow memang menunjukkan average contribution lebih negatif dibandingkan kelompok Fast pada outcome yang sama.

Namun, Case-Level Evidence menunjukkan bahwa hal ini tidak berlaku untuk setiap case. Pada Registration Completed, korelasi throughput dengan contribution hanya -0,124, kuartil Q2 lebih rugi daripada Q3, dan 27,3% kasus lambat lebih untung daripada median kasus cepat. Pola "lebih lambat berarti lebih rugi" hanya kuat pada kasus yang tidak selesai (korelasi -0,979 dan -0,786), karena kasus tersebut tidak menghasilkan fee.

Beberapa aplikasi dapat membutuhkan waktu tambahan karena aktivitas wajib, case complexity, atau persyaratan akademik tertentu.

Financial contribution juga dipengaruhi oleh revenue, activity cost, dan jumlah aktivitas yang dijalankan.

Karena itu, hasil Q06 hanya menunjukkan **asosiasi deskriptif**, bukan hubungan sebab-akibat antara throughput time dan profit contribution.

Untuk menguji hubungan yang lebih kuat, diperlukan analisis lebih lanjut yang mengendalikan outcome, case type, complexity, jumlah aktivitas, dan faktor resource.

## 4. Business & Financial Implication

### Administrative Effectiveness

Perbedaan throughput time menunjukkan bahwa university admission applications memiliki kebutuhan pemrosesan dan durasi penyelesaian yang berbeda.

Aplikasi dengan proses panjang dapat berpotensi mengalami administrative delays yang memengaruhi student experience.

Namun, proses yang lebih lama juga dapat disebabkan oleh tahapan akademik yang memang diperlukan.

Oleh karena itu, efektivitas administrasi tidak boleh dinilai hanya berdasarkan throughput time.

Universitas perlu mempertimbangkan completion outcome, kualitas pelayanan, academic controls, dan financial contribution secara bersama-sama.

### Financial Comparison of Fast and Slow Completed Cases

Pada kelompok Registration Completed:

| Financial Indicator | Fast | Slow |
|---|---:|---:|
| Total Cases | 176 | 176 |
| Average Throughput (Days) | 0,20 | 1,21 |
| Total Administrative Cost (IDR) | 1.089.878.702,00 | 1.190.151.405,00 |
| Total Administrative Fee Revenue (IDR) | 704.361.448,00 | 710.420.259,50 |
| Total Contribution (IDR) | -385.517.253,50 | -479.731.145,90 |
| Average Contribution (IDR) | -2.190.438,94 | -2.725.745,15 |
| Fee Cost Coverage | 64,63% | 59,69% |

Kelompok Slow mengonsumsi total administrative cost lebih tinggi daripada kelompok Fast.

Perbedaan fee revenue antara kedua kelompok relatif kecil jika dibandingkan dengan perbedaan biaya administrasi.

Akibatnya, kelompok Slow mencatat financial contribution yang lebih negatif.

Namun, nilai tersebut tidak dapat langsung diinterpretasikan sebagai jumlah penghematan yang akan diperoleh apabila seluruh aplikasi Slow dipercepat.

Penghematan hanya dapat direalisasikan apabila terdapat pengurangan pengeluaran yang benar-benar avoidable.

### Overall Financial Baseline

Financial baseline Simulated University menunjukkan:

| Financial Indicator | USD | IDR |
|---|---:|---:|
| Total Administrative Fee Revenue | 79.042,50 | 1.414.781.707,50 |
| Total Operational Cost | 137.133,86 | 2.454.558.960,14 |
| **Administrative Fee Contribution** | **-58.091,36** | **-1.039.777.252,64** |

Contribution dihitung menggunakan:

**Administrative Fee Contribution = Total Revenue − Total Operational Cost**

Hasil tersebut menunjukkan bahwa administrative fee revenue dalam dataset belum menutup seluruh recorded operational cost.

Namun, nilai tersebut bukan audited net profit universitas karena dataset tidak mencakup keseluruhan tuition income dan sumber pendapatan lainnya.

### Cost per Completed Registration

Dengan total operational cost sebesar Rp2.454.558.960,14 dan 352 completed registrations:

**Cost per Completed Registration = Total Operational Cost / Completed Registrations**

**Cost per Completed Registration = Rp6.973.178,86**

Indikator tersebut mencakup biaya seluruh admission applications, termasuk aplikasi yang tidak mencapai Registration Finalized.

Perbaikan completion rate dapat memengaruhi cost per completed registration, tetapi tambahan registrasi juga memerlukan biaya pemrosesan tambahan.

Oleh karena itu, peningkatan completion rate tidak dapat langsung dianggap sebagai peningkatan contribution.

### Financial Implication of Reducing Throughput

Pengurangan administrative delays dapat memberikan manfaat seperti:

- Penyelesaian aplikasi lebih cepat.
- Peningkatan konsistensi pelayanan mahasiswa.
- Pengurangan antrean pada aktivitas tertentu.
- Potensi peningkatan pemanfaatan sumber daya.

Namun, manfaat tersebut belum tentu menjadi cash savings.

Apabila operating costs tetap sama meskipun throughput time berkurang, administrative contribution belum tentu berubah.

Manfaat finansial yang dapat dihitung harus berasal dari genuinely avoidable cost savings atau incremental fee revenue yang dapat dibuktikan setelah memperhitungkan seluruh biaya tambahan.

### Connection to Prescriptive Analysis Q07–Q10

Hasil Q06 digunakan sebagai dasar evaluasi improvement pada analisis prescriptive.

Q07 mengevaluasi pengurangan avoidable verification rework.

Q08 mengevaluasi staff scheduling alternatives dan waiting time reduction.

Q09 mengevaluasi peningkatan registration completion melalui application tracking dan targeted reminders.

Q10 membandingkan dua improvement proposals berdasarkan efektivitas administrasi, kualitas pelayanan, implementation cost, dan net contribution.

Hasil simulasi menunjukkan bahwa improvement operasional belum tentu menghasilkan financial benefit positif.

Sebagai contoh, Q08 Staff Reallocation mengasumsikan waiting time reduction sebesar 10% tetapi tidak mengklaim cash savings.

Sementara itu, Q09 menunjukkan target +10% (93,05%) melebihi addressable pool, sedangkan skenario realistis (85,85%) menghasilkan Net Financial Benefit sebesar **USD -1.576,51** pada asumsi dasar.

Temuan tersebut memperkuat kesimpulan bahwa peningkatan kinerja operasional harus diuji bersama incremental cost dan financial contribution.

## 5. As-Is vs No-Action vs To-Be

Q06 merupakan Diagnostic Analysis, sehingga skenario To-Be digunakan sebagai rekomendasi perbaikan proses yang didukung hasil analisis prescriptive Q07–Q10.

### Operational Scenario Comparison

| Indicator | As-Is | No-Action | To-Be (Proposed) |
|---|---|---|---|
| Throughput Time | Completed Fast: 0,20 hari; Slow: 1,21 hari | Perbedaan throughput diasumsikan berlanjut | Mengurangi delay yang benar-benar dapat dihindari |
| Administrative Cost | Rp2.454.558.960,14 | Struktur biaya diperkirakan tetap | Mengendalikan genuinely avoidable processing costs |
| Administrative Fee Revenue | Rp1.414.781.707,50 | Pola revenue diasumsikan tetap | Memperbaiki completion pada aplikasi eligible |
| Administrative Fee Contribution | -Rp1.039.777.252,64 | Contribution dasar diasumsikan tetap | Menguji improvement dengan net financial benefit yang terukur |
| Fee Cost Coverage | Completed Fast: 64,63%; Slow: 59,69% | Perbedaan coverage berpotensi bertahan | Memperbaiki efisiensi penggunaan sumber daya |
| Service Quality | Throughput berbeda berdasarkan outcome dan case type | Potensi administrative delays tetap terjadi | Monitoring dan perbaikan pelayanan tanpa mengurangi academic controls |

### As-Is Interpretation

As-Is menunjukkan bahwa throughput time dan financial contribution bervariasi berdasarkan application outcome serta case type.

Pada completed registrations, kelompok Slow memiliki average throughput time lebih panjang dan average contribution lebih negatif dibandingkan kelompok Fast.

Namun, perbedaan tersebut masih bersifat deskriptif dan belum membuktikan bahwa throughput time merupakan penyebab langsung perbedaan cost atau contribution.

### No-Action Consequences

No-Action mengasumsikan bahwa volume, operational patterns, dan financial contribution tetap sebanding dengan As-Is.

Jika tidak dilakukan perbaikan, universitas berisiko mempertahankan:

- Administrative delays pada sejumlah aktivitas.
- Perbedaan throughput yang belum sepenuhnya dipahami penyebabnya.
- Ketidakseimbangan workload yang mungkin terjadi.
- Recorded administrative costs yang lebih tinggi daripada administrative fee revenue.
- Peluang perbaikan pelayanan yang belum dimanfaatkan.

Namun, No-Action tidak menimbulkan implementation cost baru dalam financial model.

Tidak semua proses yang lebih panjang perlu diperpendek karena sebagian durasi berkaitan dengan aktivitas akademik yang memang diperlukan.

### To-Be Interpretation

Usulan To-Be menekankan pengurangan administrative delays yang benar-benar dapat diperbaiki serta pengendalian biaya pemrosesan.

Universitas dapat menguji:

1. Pemeriksaan kelengkapan dokumen lebih awal untuk mengurangi avoidable rework.
2. Perbaikan staff scheduling dan queue management.
3. Peningkatan koordinasi antar-departemen.
4. Application tracking untuk mengidentifikasi kasus yang membutuhkan tindak lanjut.
5. Cost dan contribution monitoring berdasarkan application outcome, case type, dan complexity.

Namun, setiap intervensi perlu memperhitungkan implementation cost dan additional operating cost.

Perbaikan throughput tidak boleh diasumsikan otomatis menghasilkan cash savings.

### Supporting Financial What-if Results

Sebagai konteks lanjutan, final financial scenarios menunjukkan:

| Proposal / Alternative | Net Financial Benefit (USD) |
|---|---:|
| Q07 — Automated Document Verification | -1.060,36 |
| Q08 — Staff Reallocation | 0,00 |
| Q08 — Temporary Overtime | -43.405,45 |
| Q09 — Registration Completion Improvement | -1.576,51 |

Angka tersebut merupakan hasil simulasi berdasarkan asumsi dan bukan manfaat finansial yang telah direalisasikan.

Q08 Staff Reallocation memiliki modeled net benefit USD 0 karena biaya transisi dan manfaat finansial belum dikuantifikasi, bukan karena intervensi terbukti tidak memerlukan biaya.

Q10 menggunakan hasil Q07 dan Q09 sebagai dua alternatif management decision tanpa menghitung manfaat yang sama dua kali.

## 6. Recommendation, Risk, Assumptions

### Recommendation

Berdasarkan hasil Throughput and Fee Contribution Analysis, universitas direkomendasikan untuk melakukan tindakan berikut.

1. **Throughput Monitoring.** Memantau Application Throughput Time berdasarkan outcome, case type, complexity, dan Process Variant.

2. **Case-Level Financial Monitoring.** Menggunakan case-level cost, fee revenue, dan contribution untuk mengidentifikasi kelompok yang memiliki recorded administrative cost tinggi.

3. **Compare Similar Application Groups.** Melakukan perbandingan throughput dan contribution pada aplikasi dengan outcome serta karakteristik yang sebanding.

4. **Administrative Delay Investigation.** Meninjau aktivitas dengan waiting time tinggi, khususnya Academic Advising, Financial Clearance, dan Placement Test.

5. **Resource Scheduling Review.** Mengevaluasi staff allocation, queue management, dan koordinasi antar-departemen berdasarkan hasil Q05 dan Q08.

6. **Case Complexity Assessment.** Mempertimbangkan additional processing requirements dan academic controls ketika membandingkan aplikasi Fast dan Slow.

7. **Completion Monitoring.** Memantau aplikasi yang belum mencapai Registration Finalized dan membedakan closed applications, declined applications, dan active eligible applications.

8. **Evaluate Avoidable Costs.** Mengidentifikasi aktivitas atau pengeluaran yang benar-benar dapat dikurangi sebelum mengklaim cash savings.

9. **Use Controlled Pilot Projects.** Menguji proposed improvements dengan biaya terkendali dan mengukur perubahan throughput, service quality, dan financial contribution sebelum full implementation.

### Risks

Risiko yang perlu diperhatikan meliputi:

- Mempercepat proses tanpa mempertahankan academic controls dapat menurunkan kualitas verifikasi.
- Perbedaan case complexity dapat membatasi standardisasi.
- Kelompok Slow mungkin memiliki lebih banyak mandatory activities.
- Pengurangan waiting time belum tentu menurunkan cash operating costs.
- Peningkatan completion dapat membutuhkan additional processing cost.
- Implementation dan operating costs dapat melebihi manfaat perbaikan.
- Perbedaan financial contribution dapat dipengaruhi faktor lain di luar throughput time.
- Hasil Fast vs Slow tidak membuktikan bahwa semua aplikasi Slow kurang menguntungkan.
- Average group performance dapat menyembunyikan variasi contribution antarcase.
- Application tracking dan reminders tidak otomatis dapat mengonversi closed applications.
- Pengurangan aktivitas yang sebenarnya wajib dapat menurunkan service quality.

### Assumptions

Analisis menggunakan asumsi berikut:

- Dataset mencakup 5.014 events dan 417 admission applications.
- Satu `case_id` merepresentasikan satu admission application.
- Throughput time dihitung berdasarkan earliest activity start dan latest activity end pada setiap case.
- Application outcomes diklasifikasikan menggunakan Registration Finalized dan Offer Declined.
- Fast dan Slow ditentukan melalui fungsi SQL `NTILE(2)` di dalam masing-masing application outcome.
- Cost, revenue, dan contribution dihitung pada tingkat case sebelum dilakukan agregasi kelompok.
- Fee Cost Coverage dihitung sebagai total administrative fee revenue dibagi total administrative cost.
- Nilai USD dan IDR merupakan representasi nominal finansial yang sama.
- Konversi analitis menggunakan kurs referensi Bank Indonesia tanggal 13 Oktober 2026 sebesar IDR 17.899/USD.
- No-Action mempertahankan baseline volume dan horizon As-Is.
- Perbedaan throughput dan contribution tidak dianggap sebagai bukti hubungan kausal.
- Penurunan throughput time tidak otomatis dianggap sebagai cash savings.
- Skenario To-Be menggunakan asumsi serta financial results dari Q07–Q09 sebagai konteks pendukung, bukan hasil implementasi aktual.

### Conclusion

Hasil Throughput and Fee Contribution Analysis menunjukkan bahwa Application Throughput Time dan Administrative Fee Contribution berbeda berdasarkan application outcomes, case types, dan kelompok Fast versus Slow.

Pada Registration Completed, kelompok Slow memiliki average throughput time **1,21 hari** dan average contribution **-Rp2.725.745,15**, sedangkan kelompok Fast memiliki average throughput time **0,20 hari** dan average contribution **-Rp2.190.438,94**.

Fee Cost Coverage kelompok Fast sebesar **64,63%**, lebih tinggi daripada kelompok Slow sebesar **59,69%**.

Walaupun kelompok Slow menunjukkan average contribution yang lebih negatif pada ketiga application outcomes, **tidak dapat disimpulkan bahwa setiap kasus yang lebih lambat selalu kurang menguntungkan atau bahwa keterlambatan secara langsung menyebabkan biaya lebih tinggi**.

Perbedaan financial contribution dapat dipengaruhi oleh jumlah aktivitas, case complexity, application outcome, resource allocation, dan persyaratan akademik.

Overall Administrative Fee Contribution sebesar **USD -58.091,36 atau IDR -1.039.777.252,64** menunjukkan bahwa recorded administrative fees belum menutup seluruh operational costs dalam model simulasi.

Namun, angka tersebut bukan audited net profit universitas karena tidak mencakup seluruh tuition income.

Oleh karena itu, universitas sebaiknya mengevaluasi throughput time dan financial contribution secara terpadu, mengidentifikasi genuinely avoidable delays dan costs, serta mempertahankan academic controls ketika menerapkan improvement initiatives.

Rekomendasi finansial harus didasarkan pada manfaat dan biaya yang dapat diuji melalui controlled pilot projects, bukan hanya berdasarkan hubungan deskriptif antara durasi proses dan contribution.

## 7. Evidence File Paths / SQL References

### SQL Analysis

`02_SQL/queries_by_question/Q06.sql`

### Cleaned Dataset

`01_DATA/cleaned/celonis_event_log_clean.csv`

### Q06 Evidence

`03_CELONIS_EVIDENCE/Q06/Q06_throughput_outcome.png`

`03_CELONIS_EVIDENCE/Q06/Q06_fast_vs_slow.png`

`03_CELONIS_EVIDENCE/Q06/Q06_financial_comparison.png`

`03_CELONIS_EVIDENCE/Q06/Q06_cost_vs_revenue_idr.png`

`03_CELONIS_EVIDENCE/Q06/Q06_throughput_vs_contribution.png`

`03_CELONIS_EVIDENCE/Q06/Q06_case_level_evidence.png`

### Supporting SQL Analysis

`02_SQL/queries_by_question/Q01.sql`

`02_SQL/queries_by_question/Q03.sql`

`02_SQL/queries_by_question/Q05.sql`

`02_SQL/queries_by_question/Q08.sql`

`02_SQL/queries_by_question/Q09.sql`

`02_SQL/queries_by_question/Q10.sql` (Step 4 — final scenario comparison)

### Financial Documentation

`05_FINANCIAL/financial_baseline.csv`

`05_FINANCIAL/scenario_comparison.csv`

`05_FINANCIAL/scenario_assumptions.md`

`05_FINANCIAL/exchange_rate.csv`

`05_FINANCIAL/bank_indonesia_evidence/`

### Assignment References

- Assignment Guide, page 3 — Financial Conventions and BI Exchange Rate.
- Assignment Guide, page 6 — Q06 Throughput and Fee Contribution.
- Assignment Guide, pages 14–16 — Financial What-if Analysis and Decision Logic.
- Assignment Guide, page 17 — Mandatory Seven-Section Answer Structure.
- Assignment Guide, pages 18 and 21 — Submission Structure and Quality Checklist.

### Catatan Evidence

Seluruh analisis dan evidence dihasilkan dengan DuckDB SQL terhadap cleaned event log `01_DATA/cleaned/celonis_event_log_clean.csv`.

Tabel dan grafik throughput, Fast vs Slow, serta cost dan contribution berasal dari output `Q06.sql` yang disajikan melalui Excel.

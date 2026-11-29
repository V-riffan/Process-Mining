# Q01 — Admissions Process Discovery

## Jawaban Singkat

Proses Student Admission-to-Course Registration terdiri atas 16 aktivitas, 28 relasi directly-follows, dan 18 process variant. Tiga variant teratas mencakup 341 dari 417 case (81,77%). Variant 1, jalur utama sampai registrasi, mencakup 264 case dengan throughput 0,69 hari, activity cost Rp6.108.905,65, dan contribution -Rp2.087.393,58 per case. Variant 2, aplikasi yang ditutup setelah Admission Decision, mencakup 39 case dengan throughput 0,10 hari dan contribution -Rp2.516.585,63 per case. Variant 3, jalur utama dengan Placement Test, mencakup 38 case dengan throughput 0,79 hari, activity cost Rp8.286.257,27, dan contribution -Rp4.261.337,40 per case. Kesenjangan efisiensi terbesar ada pada Variant 3, yang paling lama dan paling mahal, dan ketiga variant sama-sama memiliki Administrative Fee Contribution negatif.

## 1. Evidence & Data Source

Dataset yang digunakan adalah `celonis_event_log_clean.csv`, yaitu hasil Data Cleaning dan Data Validation terhadap raw event log yang diberikan dalam paket dataset.

Setiap `case_id` merepresentasikan satu admission application, sedangkan setiap event merepresentasikan satu completed activity execution.

Periode analisis mencakup Oktober 2025–September 2026.

### Dataset Summary

- **Total Events:** 5.014
- **Total Cases:** 417
- **Unique Activities:** 16
- **Total Columns:** 47
- **Unique Directly-Follows Relationships:** 28

Analisis Process Discovery dilakukan menggunakan dua pendekatan utama:

1. **Process Variants Analysis:** Mengidentifikasi urutan aktivitas pada setiap application case dan menentukan tiga Process Variants dengan frekuensi tertinggi.
2. **Directly-Follows Analysis:** Mengidentifikasi hubungan langsung antaraktivitas beserta frekuensinya sebagai dasar penyusunan Process Map.

Analisis finansial mencakup throughput time, activity cost, administrative fee revenue, dan profit contribution pada masing-masing Process Variant.

### Top 3 Process Variants

- **Total Cases** — Variant 1: 264; Variant 2: 39; Variant 3: 38
- **Average Throughput (Days)** — Variant 1: 0,69; Variant 2: 0,10; Variant 3: 0,79
- **Average Cost (IDR)** — Variant 1: 6.108.905,65; Variant 2: 2.516.585,63; Variant 3: 8.286.257,27
- **Average Revenue (IDR)** — Variant 1: 4.021.512,06; Variant 2: 0,00; Variant 3: 4.024.919,87
- **Average Contribution (IDR)** — Variant 1: -2.087.393,58; Variant 2: -2.516.585,63; Variant 3: -4.261.337,40
- **Average Cost (USD)** — Variant 1: 341,30; Variant 2: 140,60; Variant 3: 462,95
- **Average Revenue (USD)** — Variant 1: 224,68; Variant 2: 0,00; Variant 3: 224,87
- **Average Contribution (USD)** — Variant 1: -116,62; Variant 2: -140,60; Variant 3: -238,08

Ketiga Process Variants tersebut mencakup **341 dari 417 admission applications atau sekitar 81,77%** dari seluruh cases.

Nilai pada daftar tersebut merupakan rata-rata per case untuk masing-masing variant, bukan total biaya atau revenue seluruh universitas.

## 2. Descriptive Finding

### Overall Process Discovery

Berdasarkan hasil analisis, proses Student Admission-to-Course Registration terdiri atas **16 unique activities** dengan **28 unique directly-follows relationships**.

Secara umum, proses dimulai dari Application Submitted, kemudian melewati verifikasi dokumen, eligibility review, admission decision, dan tahapan penawaran.

Aplikasi yang melanjutkan proses dapat memasuki fee processing, academic advising, course selection, hingga Registration Finalized dan Application Closed.

Namun, tidak semua aplikasi mengikuti jalur yang sama. Beberapa aplikasi ditutup lebih awal, mengalami repeated verification, atau membutuhkan tahapan tambahan seperti Placement Test.

### Variant 1 — Main Registration Path

Variant 1 merupakan Process Variant paling dominan dengan **264 cases**.

Urutan aktivitasnya adalah:

`Application Submitted → Document Verification → Eligibility Review → Admission Decision → Offer Issued → Offer Accepted → Fee Invoice Issued → Fee Payment Recorded → Financial Clearance → Academic Advising → Course Selection → Registration Finalized → Application Closed`

Variant ini menggambarkan jalur utama aplikasi yang berhasil mencapai registrasi.

Rata-rata throughput time sebesar **0,69 hari**, dengan average administrative cost Rp6.108.905,65 dan average fee revenue Rp4.021.512,06.

Average contribution pada Variant 1 adalah **-Rp2.087.393,58 atau sekitar USD -116,62 per case**.

### Variant 2 — Application Closed After Admission Decision

Variant 2 mencakup **39 cases** dengan rata-rata throughput time sebesar **0,10 hari**.

Urutan aktivitasnya adalah:

`Application Submitted → Document Verification → Eligibility Review → Admission Decision → Application Closed`

Variant ini menunjukkan aplikasi yang berakhir pada Application Closed setelah Admission Decision, tanpa melalui Offer Issued dan Registration Finalized.

Tidak terdapat administrative fee revenue yang tercatat pada kelompok Variant 2.

Rata-rata administrative cost sebesar Rp2.516.585,63, sehingga average contribution menjadi **-Rp2.516.585,63 atau sekitar USD -140,60 per case**.

Temuan tersebut menunjukkan bahwa proses yang lebih singkat tidak selalu menghasilkan financial contribution yang lebih baik.

Namun, tidak adanya Offer Issued tidak otomatis membuktikan adanya administrative error. Penutupan aplikasi dapat berkaitan dengan hasil keputusan admission atau persyaratan yang belum terpenuhi.

### Variant 3 — Registration Path with Placement Test

Variant 3 mencakup **38 cases** dengan rata-rata throughput time sebesar **0,79 hari**.

Urutan aktivitasnya adalah:

`Application Submitted → Document Verification → Eligibility Review → Admission Decision → Offer Issued → Offer Accepted → Fee Invoice Issued → Fee Payment Recorded → Financial Clearance → Academic Advising → Placement Test → Course Selection → Registration Finalized → Application Closed`

Perbedaan utama dibandingkan Variant 1 adalah adanya tahapan **Placement Test** sebelum Course Selection.

Variant 3 memiliki average throughput time dan administrative cost tertinggi di antara tiga variant utama.

Rata-rata administrative cost sebesar Rp8.286.257,27, sedangkan average fee revenue sebesar Rp4.024.919,87.

Average contribution menjadi **-Rp4.261.337,40 atau sekitar USD -238,08 per case**.

Placement Test berpotensi menambah processing requirements, tetapi dari hasil Process Discovery saja belum dapat disimpulkan bahwa Placement Test merupakan penyebab langsung seluruh perbedaan biaya dan waktu.

### Directly-Follows Relationships

Analisis hubungan antaraktivitas menunjukkan frekuensi utama berikut.

- **Application Submitted** — To Activity: Document Verification; Frequency: 417
- **Document Verification** — To Activity: Eligibility Review; Frequency: 414
- **Eligibility Review** — To Activity: Admission Decision; Frequency: 413
- **Admission Decision** — To Activity: Offer Issued; Frequency: 375
- **Offer Issued** — To Activity: Offer Accepted; Frequency: 352
- **Document Verification** — To Activity: Document Verification; Frequency: 17

Sebanyak 17 hubungan langsung Document Verification menuju Document Verification menunjukkan adanya repeated verification pada sejumlah application cases.

Hal ini membuktikan bahwa proses penerimaan mahasiswa tidak sepenuhnya linear dan memiliki variasi maupun pengulangan aktivitas.

## 3. Diagnostic Reasoning

Perbedaan Process Variants menunjukkan bahwa application cases memiliki jalur administrasi, kompleksitas, dan kebutuhan pemrosesan yang berbeda.

### Differences in Process Outcomes

Variant 1 menggambarkan jalur registrasi utama yang paling sering ditemukan.

Variant 2 menunjukkan aplikasi yang ditutup setelah Admission Decision tanpa menghasilkan Offer Issued atau Registration Finalized.

Variant 3 menunjukkan jalur registrasi dengan tahapan tambahan berupa Placement Test.

Perbedaan tersebut relevan untuk evaluasi proses karena durasi yang lebih panjang atau lebih pendek dapat berkaitan dengan persyaratan dan outcome yang berbeda.

Namun, tidak semua perbedaan proses menunjukkan inefisiensi.

### Throughput and Cost Differences

Variant 2 memiliki throughput time paling singkat, tetapi tidak menghasilkan revenue yang tercatat.

Sebaliknya, Variant 3 memiliki throughput time dan administrative cost tertinggi di antara tiga variant utama.

Hal ini menunjukkan bahwa throughput time tidak dapat digunakan sebagai satu-satunya indikator efektivitas atau financial performance.

Analisis harus mempertimbangkan outcome, administrative fee revenue, operational cost, dan case complexity.

### Repeated Document Verification

Sebanyak 17 hubungan Document Verification → Document Verification mengindikasikan repeated verification.

Pengulangan tersebut mungkin terjadi karena incomplete documents, administrative corrections, atau persyaratan validasi tambahan.

Namun, repeated verification tidak otomatis dikategorikan sebagai kesalahan atau pemborosan.

Analisis lebih lanjut perlu membedakan:

- **Legitimate Rework:** Pemeriksaan ulang yang diperlukan untuk memenuhi persyaratan akademik atau administratif.
- **Avoidable Rework:** Pemeriksaan ulang yang berpotensi dicegah melalui perbaikan proses.
- **Source Duplicate:** Duplikasi data yang bukan aktivitas operasional sebenarnya.

Perbedaan ini menjadi dasar analisis lebih lanjut pada Q04 dan Q07.

### Diagnostic Limitations

Hasil Process Discovery menunjukkan pola proses dan perbedaan kinerja, tetapi belum membuktikan hubungan sebab-akibat.

Sebagai contoh, keberadaan Placement Test tidak otomatis membuktikan bahwa aktivitas tersebut menyebabkan seluruh peningkatan biaya pada Variant 3.

Begitu juga, aplikasi yang ditutup setelah Admission Decision belum tentu menunjukkan kegagalan operasional.

Untuk menentukan root cause, diperlukan analisis tambahan terhadap waiting time, case complexity, resource allocation, handover, dan admission outcomes.

## 4. Business & Financial Implication

Perbedaan Process Variants dapat memengaruhi administrative effectiveness, kebutuhan sumber daya, operational cost, dan fee contribution.

### Financial Comparison

- **Average Cost (IDR)** — Variant 1: 6.108.905,65; Variant 2: 2.516.585,63; Variant 3: 8.286.257,27
- **Average Revenue (IDR)** — Variant 1: 4.021.512,06; Variant 2: 0,00; Variant 3: 4.024.919,87
- **Average Contribution (IDR)** — Variant 1: -2.087.393,58; Variant 2: -2.516.585,63; Variant 3: -4.261.337,40
- **Average Contribution (USD)** — Variant 1: -116,62; Variant 2: -140,60; Variant 3: -238,08

Variant 3 memiliki average contribution paling negatif di antara ketiga variant utama, sedangkan Variant 2 tidak menghasilkan fee revenue walaupun terdapat administrative cost.

Temuan tersebut menunjukkan pentingnya mengevaluasi biaya administrasi berdasarkan jalur proses dan outcome masing-masing aplikasi.

Akan tetapi, negative contribution pada dataset tidak otomatis merepresentasikan kerugian keseluruhan universitas.

Revenue dalam dataset hanya mencakup **administrative/registration fees**, bukan seluruh tuition income atau pendapatan universitas lainnya.

### Overall Financial Baseline

Berdasarkan cleaned dataset, baseline keuangan seluruh application cases adalah:

- **Total Revenue** — USD: 79.042,50; IDR: 1.414.781.707,50
- **Total Operational Cost** — USD: 137.133,86; IDR: 2.454.558.960,14
- **Administrative Fee Contribution** — USD: **-58.091,36**; IDR: **-1.039.777.252,64**

Nilai tersebut menggambarkan financial contribution dari model administratif dalam dataset, bukan audited net profit universitas.

### Currency Convention

Raw event log menggunakan USD sebagai mata uang transaksi awal.

Pada cleaned event log kelompok, kolom finansial utama telah dinyatakan dalam IDR, sedangkan kolom dengan akhiran `_usd` mempertahankan representasi nominal dalam USD.

Konversi analitis menggunakan kurs referensi Bank Indonesia tanggal 13 Oktober 2026 sebesar **IDR 17.899 per USD**.

Kurs tersebut merupakan midpoint dari BI Selling Rate dan BI Buying Rate.

Nilai USD dan IDR merupakan dua representasi mata uang atas nominal finansial yang sama, sehingga tidak boleh dijumlahkan sebagai dua sumber revenue atau cost yang berbeda.

### Business Implication

Hasil Q01 menunjukkan bahwa universitas perlu:

- Memantau perbedaan administrative cost dan throughput antar-Process Variant.
- Mengidentifikasi repeated verification yang benar-benar avoidable.
- Mengevaluasi jalur dengan aktivitas tambahan tanpa menghapus mandatory academic controls.
- Mempertimbangkan outcome aplikasi saat menilai efisiensi proses.
- Menghubungkan process performance dengan financial contribution dan biaya per completed registration.

Penghematan biaya belum dapat diklaim hanya berdasarkan perbedaan throughput atau aktivitas tambahan.

## 5. As-Is vs No-Action vs To-Be

Perbandingan pada Q01 merupakan evaluasi kondisi proses dan rekomendasi awal.

Skenario To-Be dalam Q01 belum berupa simulasi finansial tersendiri karena Q01 termasuk Descriptive Analysis.

- **Process Variants** — As-Is: Terdapat beberapa jalur proses dengan throughput dan biaya berbeda; No-Action: Pola variasi berpotensi tetap berlangsung; To-Be (Proposed): Standardisasi tahapan administratif yang sesuai
- **Document Verification** — As-Is: Terdapat 17 repeated verification relationships; No-Action: Pemeriksaan berulang dapat tetap terjadi; To-Be (Proposed): Pemeriksaan kelengkapan dan validitas dokumen lebih awal
- **Admission Outcomes** — As-Is: Sebagian aplikasi berhasil registrasi, sebagian ditutup atau menolak penawaran; No-Action: Distribusi outcome diasumsikan tidak berubah pada volume sebanding; To-Be (Proposed): Perbaikan tracking dan evaluasi penyebab aplikasi tidak selesai
- **Throughput Time** — As-Is: Variant 1: 0,69 hari; Variant 3: 0,79 hari; No-Action: Perbedaan durasi dapat tetap terjadi; To-Be (Proposed): Mengurangi delay yang benar-benar dapat dihindari
- **Administrative Cost** — As-Is: Terdapat perbedaan biaya antarvariant; No-Action: Struktur biaya diasumsikan tetap pada horizon sebanding; To-Be (Proposed): Mengendalikan biaya pemrosesan tanpa mengurangi academic controls
- **Fee Contribution** — As-Is: Ketiga variant memiliki average contribution negatif; No-Action: Risiko financial performance yang sama dapat berlanjut; To-Be (Proposed): Menguji intervensi dengan biaya dan manfaat yang terukur

### As-Is Interpretation

As-Is menunjukkan bahwa proses admission memiliki variasi jalur, perbedaan throughput time, serta administrative cost dan contribution yang berbeda antarvariant.

### No-Action Consequences

Apabila universitas tidak melakukan evaluasi dan perbaikan, repeated verification dan perbedaan kinerja antarjalur proses dapat tetap terjadi.

Pada volume dan horizon yang sebanding, No-Action diasumsikan mempertahankan kondisi operasional dan financial contribution As-Is.

Namun, tidak semua variasi proses perlu dihilangkan karena sebagian mencerminkan persyaratan dan outcome yang sah.

### To-Be Interpretation

Usulan To-Be menekankan monitoring Process Variants, peningkatan kelengkapan dokumen sejak awal, serta evaluasi jalur yang memiliki waktu dan biaya lebih tinggi.

Intervensi kuantitatif terkait document verification, staff scheduling, dan registration completion dievaluasi lebih lanjut melalui What-if Analysis Q07–Q09 dan Management Decision Q10.

Hasil simulasi tersebut tetap membutuhkan validasi asumsi dan biaya aktual sebelum diterapkan.

## 6. Recommendation, Risk, Assumptions

### Recommendation

Berdasarkan hasil Process Discovery, universitas direkomendasikan untuk melakukan tindakan berikut.

1. **Standardisasi proses admission yang memungkinkan.** Menetapkan prosedur administratif yang konsisten tanpa menghilangkan jalur khusus yang diperlukan oleh case complexity dan academic requirements.

2. **Optimalisasi Document Verification.** Memeriksa kelengkapan serta validitas dokumen lebih awal untuk mengurangi potensi repeated verification yang sebenarnya dapat dicegah.

3. **Evaluasi jalur yang memiliki Placement Test.** Menelusuri processing time, waiting time, dan resource requirements guna mengidentifikasi peluang perbaikan tanpa mengurangi academic controls.

4. **Monitoring Process Variants dan Throughput Time.** Menggunakan Process Map dan Process Variants untuk mengidentifikasi perubahan frekuensi jalur, aktivitas berulang, dan potensi bottleneck.

5. **Evaluasi application outcomes.** Menganalisis alasan aplikasi ditutup setelah Admission Decision dan membedakannya dari kasus yang sudah menyelesaikan registrasi.

6. **Monitoring Administrative Cost dan Fee Contribution.** Membandingkan biaya berdasarkan variant serta outcome, termasuk cost per completed registration, agar rekomendasi memiliki dasar bisnis dan finansial yang jelas.

### Risks

Risiko perbaikan proses meliputi:

- Standardisasi yang berlebihan dapat mengabaikan perbedaan kebutuhan akademik.
- Pengurangan aktivitas verifikasi dapat menurunkan kualitas atau akurasi admission records.
- Perubahan proses dapat memerlukan biaya implementasi, pelatihan, dan koordinasi.
- Penurunan waiting time atau processing time belum tentu menghasilkan cash savings.
- Aplikasi dengan outcome berbeda tidak selalu dapat dibandingkan secara langsung.
- Perbedaan cost atau throughput tidak otomatis membuktikan hubungan kausal.

### Assumptions

Analisis menggunakan cleaned event log yang mencakup 417 application cases dan 5.014 events.

Throughput time dihitung dari waktu mulai aktivitas paling awal hingga waktu selesai aktivitas paling akhir pada setiap case.

Urutan Process Variants dan Directly-Follows Relationships ditentukan berdasarkan `timestamp` dan `event_id` pada Q01 SQL.

Perhitungan finansial menggunakan operational costs serta administrative/registration fees yang tersedia dalam dataset.

No-Action diasumsikan mempertahankan volume, horizon, dan kondisi dasar As-Is.

Rekomendasi To-Be pada Q01 belum dianggap sebagai hasil implementasi atau financial savings yang terbukti.

### Conclusion

Admissions Process Discovery menunjukkan bahwa Student Admission-to-Course Registration memiliki beberapa variasi proses dengan perbedaan throughput time, administrative cost, dan administrative fee contribution.

Variant 1 merupakan jalur utama dengan 264 cases dan average throughput sebesar 0,69 hari.

Variant 2 mencakup 39 cases yang ditutup setelah Admission Decision tanpa menghasilkan recorded fee revenue.

Variant 3 mencakup 38 cases dengan Placement Test dan memiliki average throughput time serta administrative cost tertinggi di antara tiga variant utama.

Selain itu, terdapat 17 repeated Document Verification relationships yang memerlukan analisis lanjutan untuk menentukan bagian rework yang benar-benar avoidable.

Oleh karena itu, universitas perlu meningkatkan monitoring proses, mengevaluasi perbedaan kinerja antarvariant, memperkuat document verification, dan mempertahankan academic controls dalam setiap improvement initiative.

Temuan Q01 menjadi dasar bagi Diagnostic Analysis Q04–Q06 dan Prescriptive Analysis Q07–Q10.

## 7. Evidence File Paths / SQL References

### SQL Analysis

`02_SQL/queries_by_question/Q01.sql`

### Cleaned Dataset

`01_DATA/cleaned/celonis_event_log_clean.csv`

### Process Map Evidence

`03_CELONIS_EVIDENCE/process_map/Q01_process_map_1.png`

`03_CELONIS_EVIDENCE/process_map/Q01_process_map_2.png`

`03_CELONIS_EVIDENCE/process_map/Q01_process_map_3.png`

### Process Transitions Evidence

`03_CELONIS_EVIDENCE/process_map/Q01_process_transitions.png`

### Process Variants Evidence

`03_CELONIS_EVIDENCE/process_variants/Q01_top3_variants.png`

`03_CELONIS_EVIDENCE/Q01/Q01_top3_variants.png`

### Financial References

`05_FINANCIAL/financial_baseline.csv`

`05_FINANCIAL/exchange_rate.csv`

`05_FINANCIAL/scenario_comparison.csv`

`05_FINANCIAL/scenario_assumptions.md`

### Supporting Analysis

`02_SQL/queries_by_question/Q04.sql`

`02_SQL/queries_by_question/Q06.sql`

`02_SQL/queries_by_question/Q07.sql`

### Catatan Evidence

Seluruh analisis dan evidence dihasilkan dengan DuckDB SQL terhadap cleaned event log `01_DATA/cleaned/celonis_event_log_clean.csv`.

Process map disajikan sebagai daftar relasi directly-follows dari bagian V3 `Q01.sql` dan disimpan di `03_CELONIS_EVIDENCE/process_map/Q01_process_map_1.png` sampai `Q01_process_map_3.png`. Hasil variant dan KPI diambil sebagai screenshot langsung dari panel Results DuckDB di VS Code.
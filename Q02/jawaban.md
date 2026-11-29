# Q02 — Application Outcomes and Completion

## Jawaban Singkat

Sebanyak 352 dari 417 aplikasi (84,41%) selesai registrasi, 24 aplikasi berakhir dengan Offer Declined, dan 41 aplikasi ditutup tanpa Offer Issued. Ke-65 aplikasi yang tidak selesai sudah mengonsumsi biaya administrasi Rp174.528.853,24 tanpa fee yang diakui. Secara keseluruhan, fee yang diakui sebesar Rp1.414.781.707,50 lebih kecil daripada biaya Rp2.454.558.960,14, sehingga Administrative Fee Contribution sebesar -Rp1.039.777.252,64 (USD -58.091,36). Jika completion rate stagnan di 84,41%, biaya pada aplikasi yang tidak selesai akan terus berulang tanpa pendapatan dan contribution tetap negatif pada level yang sama.

## 1. Evidence & Data Source

Analisis dilakukan menggunakan DuckDB SQL terhadap cleaned event log `01_DATA/cleaned/celonis_event_log_clean.csv`, yang telah melalui Data Cleaning dan Data Validation.

Setiap `case_id` mewakili satu admission application, sedangkan setiap event merepresentasikan satu completed activity execution.

Periode analisis adalah **Oktober 2025–September 2026**.

### Dataset Summary

- **Total Events:** 5.014
- **Total Cases:** 417
- **Completed Registrations:** 352
- **Not Completed:** 65
- **Registration Completion Rate:** 84,41%
- **Not Completed Rate:** 15,59%

Completed registration diidentifikasi berdasarkan keberadaan aktivitas **Registration Finalized** pada suatu case.

Financial analysis menggunakan administrative/registration fees dan operational costs yang tercatat pada seluruh event dalam masing-masing case.

Konversi mata uang menggunakan kurs referensi Bank Indonesia tanggal 13 Oktober 2026 sebesar **IDR 17.899 per USD**.

### Application Outcome Distribution

- **Registration Completed** — Total Cases: 352; Percentage: 84,41%
- **Other / Not Completed** — Total Cases: 41; Percentage: 9,83%
- **Offer Declined** — Total Cases: 24; Percentage: 5,76%
- **Total** — Total Cases: **417**; Percentage: **100%**

### Financial Performance by Outcome — IDR

- **Registration Completed** — Total Cost (IDR): 2.280.030.106,90; Total Revenue (IDR): 1.414.781.707,50; Contribution (IDR): -865.248.399,40
- **Other / Not Completed** — Total Cost (IDR): 105.497.958,93; Total Revenue (IDR): 0,00; Contribution (IDR): -105.497.958,93
- **Offer Declined** — Total Cost (IDR): 69.030.894,31; Total Revenue (IDR): 0,00; Contribution (IDR): -69.030.894,31
- **Total** — Total Cost (IDR): **2.454.558.960,14**; Total Revenue (IDR): **1.414.781.707,50**; Contribution (IDR): **-1.039.777.252,64**

Daftar tersebut menunjukkan biaya administrasi, revenue, dan contribution berdasarkan application outcome yang tercatat dalam cleaned event log.

Nilai USD tersedia dalam dataset dan financial baseline. Nominal IDR dan USD merupakan dua representasi mata uang dari nilai finansial yang sama sehingga tidak boleh dijumlahkan.

## 2. Descriptive Finding

### Registration Completion Rate

Hasil analisis menunjukkan bahwa **352 dari 417 admission applications atau 84,41%** berhasil mencapai aktivitas Registration Finalized.

Sebanyak **65 applications atau 15,59%** tidak mencapai tahap registrasi final.

Kelompok yang tidak menyelesaikan registrasi terdiri atas:

- **41 Other / Not Completed cases (9,83%)**.
- **24 Offer Declined cases (5,76%)**.

Hasil ini menunjukkan bahwa sebagian besar admission applications berhasil menyelesaikan registrasi, tetapi masih terdapat kelompok aplikasi yang berhenti pada tahapan sebelum registration completion.

### Financial Performance of Completed Applications

Sebanyak 352 completed registrations mengonsumsi administrative cost sebesar **Rp2.280.030.106,90** dan menghasilkan recorded administrative fee revenue sebesar **Rp1.414.781.707,50**.

Dengan demikian, contribution kelompok completed registrations adalah **-Rp865.248.399,40**.

Meskipun aplikasi berhasil menyelesaikan registrasi, biaya administrasi yang tercatat dalam model masih lebih besar daripada administrative/registration fees yang diakui.

Hal tersebut tidak otomatis menunjukkan bahwa mahasiswa atau registrasi tersebut merugikan universitas secara keseluruhan, karena dataset tidak mencakup seluruh tuition revenue.

### Financial Performance of Non-Completed Applications

Sebanyak 65 non-completed applications mengonsumsi administrative cost sebesar:

**Rp105.497.958,93 + Rp69.030.894,31 = Rp174.528.853,24**

Rinciannya adalah:

- **Other / Not Completed** — Cases: 41; Administrative Cost (IDR): 105.497.958,93; Recorded Revenue (IDR): 0,00
- **Offer Declined** — Cases: 24; Administrative Cost (IDR): 69.030.894,31; Recorded Revenue (IDR): 0,00
- **Total Non-Completed** — Cases: **65**; Administrative Cost (IDR): **174.528.853,24**; Recorded Revenue (IDR): **0,00**

Kelompok non-completed applications tetap menggunakan sumber daya administrasi meskipun tidak menghasilkan recorded administrative fee revenue.

Namun, biaya tersebut tidak otomatis dapat dianggap sebagai pemborosan atau avoidable cash savings karena sebagian aktivitas mungkin merupakan proses admission yang sah dan diperlukan.

### Additional Finding — Closed Applications

Closed Application Audit pada Q09 memberikan informasi tambahan mengenai 41 kasus Other / Not Completed.

- **Other / Not Completed Cases:** 41
- **Cases with Application Closed:** 41
- **Cases without Offer Issued:** 41
- **Closed Cases without Offer Issued:** 41
- **Cases with Admission Decision:** 41

Hasil tersebut menunjukkan bahwa **seluruh 41 kasus Other / Not Completed sudah memiliki event Application Closed dan Admission Decision, tetapi belum memiliki Offer Issued**.

Artinya, 41 kasus tersebut bukan aplikasi aktif yang hanya sedang menunggu mahasiswa menyelesaikan registrasi.

Status penutupan tersebut perlu diperhatikan saat merancang improvement untuk meningkatkan completion rate.

## 3. Diagnostic Reasoning

### Differences in Application Outcomes

Tidak semua admission applications mencapai Registration Finalized karena proses admission memiliki beberapa kemungkinan outcome.

Registration Completed menunjukkan bahwa aplikasi telah menyelesaikan tahapan administrasi sampai registrasi final.

Offer Declined menunjukkan bahwa terdapat event penolakan penawaran, sehingga aplikasi tidak dilanjutkan menuju completed registration.

Sementara itu, Other / Not Completed menunjukkan aplikasi yang tidak mencapai Registration Finalized dan tidak diklasifikasikan sebagai Offer Declined.

### Analysis of the 41 Closed Applications

Hasil Closed Application Audit menunjukkan bahwa 41 Other / Not Completed cases telah mencapai Admission Decision, tetapi tidak memiliki Offer Issued sebelum aplikasi ditutup.

Temuan tersebut tidak cukup untuk menyimpulkan bahwa universitas gagal menerbitkan penawaran akibat administrative delay.

Kemungkinan penyebab yang memerlukan investigasi meliputi:

- Admission decision yang tidak menghasilkan penawaran.
- Persyaratan akademik atau administratif yang belum terpenuhi.
- Penutupan aplikasi sesuai kebijakan admission.
- Hambatan dalam tindak lanjut proses admission.
- Perbedaan case complexity atau eligibility requirements.

Keberadaan Admission Decision tidak otomatis membuktikan bahwa keputusan penerimaan bersifat positif.

Selain itu, keberadaan Application Closed tidak menunjukkan alasan penutupan secara spesifik.

Dengan demikian, **41 closed applications tidak boleh langsung diasumsikan dapat dikonversi melalui automated reminders**.

Pemeriksaan alasan penutupan dan admission eligibility diperlukan sebelum menentukan peluang improvement.

### Administrative Cost of Non-Completed Cases

Non-completed applications telah mengonsumsi biaya pada aktivitas administrasi sebelum menghasilkan registration completion.

Namun, biaya yang dikeluarkan tidak otomatis merupakan avoidable cost.

Sebagian biaya dapat berkaitan dengan document verification, eligibility review, dan admission decision yang tetap diperlukan untuk menjaga keakuratan proses penerimaan mahasiswa.

Oleh karena itu, analisis perlu membedakan:

- Biaya administrasi yang merupakan bagian sah dari proses admission.
- Biaya repeated activities yang mungkin dapat dikurangi.
- Biaya tambahan akibat operational deviations yang benar-benar dapat dihindari.

Analisis Q02 menunjukkan hubungan antara outcomes dan financial performance, tetapi **belum membuktikan penyebab utama non-completion atau hubungan kausal antara delay dan contribution**.

Investigasi lanjutan terhadap waiting time, SLA, rework, resource allocation, dan case complexity dilakukan melalui Q03–Q06.

## 4. Business & Financial Implication

### Financial Impact of Application Outcomes

Application completion merupakan salah satu indikator penting efektivitas proses administrasi universitas.

Semakin banyak aplikasi yang tidak menyelesaikan registrasi, semakin besar kemungkinan terdapat administrative processing costs yang tidak diikuti dengan recorded registration fee revenue.

Namun, hal tersebut tidak berarti bahwa seluruh biaya non-completed applications dapat dihindari.

### Overall Financial Baseline

Berdasarkan cleaned dataset, financial baseline Simulated University adalah:

- **Total Administrative Fee Revenue** — USD: 79.042,50; IDR: 1.414.781.707,50
- **Total Operational Cost** — USD: 137.133,86; IDR: 2.454.558.960,14
- **Administrative Fee Contribution** — USD: **-58.091,36**; IDR: **-1.039.777.252,64**

Contribution dihitung dengan rumus:

**Administrative Fee Contribution = Total Revenue − Total Operational Cost**

Hasil menunjukkan bahwa operational cost pada dataset lebih besar daripada recorded administrative fee revenue.

Namun, negative contribution ini bukan audited net profit universitas, karena model pendapatan hanya mencakup administrative/registration fees, bukan keseluruhan tuition income dan sumber pendapatan lainnya.

### Cost per Completed Registration

Dengan total operational cost Rp2.454.558.960,14 dan 352 completed registrations:

**Cost per Completed Registration = Total Operational Cost / Completed Registrations**

Cost per Completed Registration = Rp2.454.558.960,14 / 352

**Cost per Completed Registration = Rp6.973.178,86**

Indikator ini mengalokasikan seluruh recorded operational cost, termasuk biaya aplikasi yang tidak selesai, terhadap completed registrations.

Oleh karena itu, perbaikan completion rate dapat memengaruhi cost per completed registration apabila jumlah completed registrations meningkat dengan perubahan biaya yang terkendali.

Namun, peningkatan completed registrations juga dapat membutuhkan additional processing costs.

### Potential Business Implication

Untuk meningkatkan efektivitas administrasi, universitas perlu memantau application outcomes, status admission, serta biaya pemrosesan yang dikonsumsi sebelum Registration Finalized.

Perbaikan application tracking dapat membantu meningkatkan visibilitas proses dan memastikan tindakan administratif dilakukan pada tahap yang tepat.

Automated reminders dapat membantu aplikasi aktif yang membutuhkan tindakan lanjutan, tetapi tidak otomatis menyelesaikan kasus yang sudah ditutup atau tidak memenuhi admission requirements.

Karena itu, setiap usulan peningkatan completion rate harus mengevaluasi additional fee revenue, marginal processing cost, implementation cost, dan additional operating cost.

## 5. As-Is vs No-Action vs To-Be

Q02 merupakan Descriptive Analysis, sehingga simulasi kuantitatif peningkatan Registration Completion Rate dilakukan secara lebih rinci pada Q09.

Hasil Q09 digunakan di sini sebagai konteks lanjutan untuk mengevaluasi konsekuensi bisnis dan finansial dari application completion.

### Completion Scenario Comparison

- **Total Applications** — As-Is: 417; No-Action: 417; To-Be (Q09 Simulation): 417
- **Completed Registrations** — As-Is: 352; No-Action: 352; To-Be (Q09 Simulation): 358
- **Not Completed** — As-Is: 65; No-Action: 65; To-Be (Q09 Simulation): 59
- **Completion Rate** — As-Is: 84,41%; No-Action: 84,41%; To-Be (Q09 Simulation): 85,85%
- **Additional Completed Registrations** — As-Is: 0; No-Action: 0; To-Be (Q09 Simulation): 6

Target soal berupa kenaikan completion rate 10% relatif membutuhkan **36 additional completed registrations** (388 registrasi atau 93,05%).

Model Q09 menggunakan **24 Offer Declined cases sebagai assumed recovery pool**, karena kelompok ini pernah memiliki Offer Issued tetapi tidak menyelesaikan registrasi. Pemilihan ini merupakan batas model, bukan bukti bahwa seluruh 24 pelamar masih dapat dihubungi atau dikonversi.

41 Other / Not Completed cases ditutup tanpa Offer Issued. Alasan penutupan dan eligibility kelompok ini belum diketahui dari event log, sehingga kelompok ini dikecualikan dari skenario dasar sampai diverifikasi. Dengan pool 24 kasus, batas aritmetis completion rate adalah **90,17%** (376 registrasi), masih di bawah target.

Skenario To-Be Q09 menggunakan asumsi recovery 25% dari pool tersebut, yaitu **6 additional registrations** dengan completion rate **85,85%**. Angka 25% adalah asumsi what-if kelompok, bukan prediksi yang sudah terbukti.

### Financial Scenario Comparison — USD

- **Incremental Fee Revenue** — As-Is: 0,00; No-Action: 0,00; To-Be (Q09): 1.347,32
- **Incremental Processing Cost** — As-Is: 0,00; No-Action: 0,00; To-Be (Q09): 1.313,68
- **Implementation Cost** — As-Is: 0,00; No-Action: 0,00; To-Be (Q09): 1.117,38
- **Additional Operating Cost** — As-Is: 0,00; No-Action: 0,00; To-Be (Q09): 492,76
- **Net Financial Benefit** — As-Is: 0,00; No-Action: 0,00; To-Be (Q09): -1.576,51
- **Total Contribution** — As-Is: **-58.091,36**; No-Action: **-58.091,36**; To-Be (Q09): **-59.667,87**

### Financial Scenario Comparison — IDR

- **Net Financial Benefit** — As-Is: 0,00; No-Action: 0,00; To-Be (Q09): -28.217.877,64
- **Total Contribution** — As-Is: **-1.039.777.252,64**; No-Action: **-1.039.777.252,64**; To-Be (Q09): **-1.067.995.130,28**

### As-Is Interpretation

Kondisi As-Is menunjukkan bahwa 352 applications telah mencapai Registration Finalized, sementara 65 applications belum menyelesaikan registrasi.

Sebagian non-completed applications telah ditutup setelah Admission Decision, sedangkan sebagian lainnya memiliki event Offer Declined.

Universitas tetap mengonsumsi administrative costs pada kedua kelompok tersebut.

### No-Action Consequences

No-Action mengasumsikan bahwa application volume, completion rate, dan financial contribution tetap seperti kondisi As-Is pada horizon analisis yang sebanding.

Jika tidak dilakukan perbaikan, universitas berisiko mempertahankan:

- Completion rate sebesar 84,41%.
- Administrative cost pada applications yang tidak mencapai registrasi final.
- Keterbatasan visibilitas terhadap status dan alasan penutupan aplikasi.
- Peluang peningkatan layanan yang belum dimanfaatkan pada aplikasi aktif dan eligible.

Namun, tidak semua non-completed applications merupakan kegagalan proses. Penolakan penawaran atau penutupan aplikasi dapat menjadi outcome yang sah, tetapi alasannya perlu diverifikasi.

### To-Be Interpretation

To-Be Q09 menyimulasikan perbaikan melalui application tracking dan targeted reminders, disertai investigasi hambatan upstream admission.

Dengan asumsi recovery 25% dari 24 pelamar Offer Declined, simulasi menghasilkan 6 additional registrations, sehingga completion rate naik menjadi 85,85%.

Target soal (+36 registrasi, 93,05%) melebihi pool 24 kasus yang dipilih. Jalur lain untuk mencapai target memerlukan verifikasi eligibility dan biaya yang belum dimodelkan, sehingga target tersebut dibahas sebagai referensi, bukan skenario To-Be dasar.

Dari sisi finansial, setiap registrasi tambahan memberi marginal contribution kecil sekitar Rp100.341, tetapi biaya program (implementation Rp20.000.000 dan operating Rp8.820.000) membuat Net Financial Benefit menjadi **USD -1.576,51 atau IDR -28.217.877,64**.

Hasil ini menunjukkan bahwa peningkatan completion rate tidak otomatis meningkatkan Administrative Fee Contribution.

Tambahan fee revenue perlu dibandingkan dengan incremental processing cost serta biaya program.

## 6. Recommendation, Risk, Assumptions

### Recommendation

Berdasarkan hasil application outcomes dan financial analysis, universitas direkomendasikan untuk:

1. **Meningkatkan Application Tracking.** Memantau status setiap admission application agar aplikasi aktif, completed, declined, dan closed dapat dibedakan secara jelas.

2. **Mengevaluasi alasan Application Closure.** Menyelidiki alasan 41 cases ditutup setelah Admission Decision tanpa Offer Issued.

3. **Memvalidasi Admission Eligibility.** Memastikan aplikasi yang ditindaklanjuti telah memenuhi academic requirements dan kebijakan universitas.

4. **Menggunakan Targeted Reminders.** Mengirim reminders kepada mahasiswa dengan aplikasi aktif dan eligible yang membutuhkan tindakan administratif, bukan secara otomatis kepada seluruh closed applications.

5. **Menganalisis Administrative Delays.** Memeriksa waiting time, processing time, serta handover untuk menentukan hambatan yang relevan terhadap registration completion.

6. **Memantau Financial Performance.** Mengevaluasi additional fee revenue, marginal processing cost, implementation cost, dan administrative fee contribution.

7. **Menguji Improvement melalui Limited Pilot.** Melaksanakan uji coba application tracking dan reminders dengan biaya terkendali sebelum mempertimbangkan full implementation.

Seluruh rekomendasi tetap menjaga academic controls.

### Risks

Risiko yang perlu diperhatikan meliputi:

- Tidak semua incomplete applications memenuhi syarat untuk menyelesaikan registrasi.
- Sebagian non-completed applications memiliki outcome penolakan yang sah.
- Seluruh 41 Other / Not Completed cases telah tercatat Application Closed.
- Kebijakan universitas mungkin tidak mengizinkan reopening.
- Automated reminders tidak menjamin peningkatan completed registrations.
- Tambahan completed registrations dapat meningkatkan processing costs.
- Implementation dan operating costs dapat melebihi estimasi.
- Peningkatan completion rate belum tentu menghasilkan positive financial contribution.

### Assumptions

Analisis menggunakan asumsi berikut:

- Satu `case_id` merepresentasikan satu admission application.
- Completed registration diidentifikasi melalui aktivitas Registration Finalized.
- Cost dan revenue dihitung berdasarkan seluruh event dalam masing-masing case.
- Periode analisis mencakup Oktober 2025–September 2026.
- No-Action mempertahankan volume dan financial baseline As-Is.
- Target soal kenaikan 10% relatif (+36 registrasi) dibandingkan terhadap assumed recovery pool 24 Offer Declined cases.
- Skenario To-Be mengacu pada simulasi Q09 dengan asumsi recovery 25% pelamar Offer Declined (+6 registrasi).
- 41 Other / Not Completed cases (tanpa Offer Issued) dikecualikan dari skenario dasar sampai alasan penutupan dan eligibility diverifikasi.
- Nominal USD dan IDR merupakan representasi finansial yang sama.
- Konversi menggunakan kurs referensi Bank Indonesia tanggal 13 Oktober 2026 sebesar IDR 17.899/USD.
- Biaya non-completed applications tidak otomatis dianggap avoidable cash savings.

### Conclusion

Analisis Application Outcomes and Completion menunjukkan bahwa Simulated University memiliki Registration Completion Rate sebesar **84,41%**, dengan 352 completed registrations dari total 417 admission applications.

Sebanyak 65 applications tidak mencapai registrasi final dan telah mengonsumsi total administrative cost sebesar **Rp174.528.853,24**, tanpa recorded administrative fee revenue.

Namun, 41 Other / Not Completed cases sudah tercatat Application Closed tanpa Offer Issued, sehingga belum dapat dianggap sebagai aplikasi aktif yang otomatis dapat dikonversi.

Hasil financial baseline menunjukkan Administrative Fee Contribution sebesar **USD -58.091,36 atau IDR -1.039.777.252,64**.

Simulasi Q09 menunjukkan bahwa target +10% (93,05%) melebihi pool recovery 24 Offer Declined yang dipilih, sedangkan skenario recovery 25% (85,85%) belum meningkatkan contribution karena biaya program melebihi marginal contribution dari registrasi tambahan.

Oleh karena itu, universitas perlu memperbaiki application tracking, memahami penyebab penutupan aplikasi, menggunakan reminders pada aplikasi yang eligible, dan mengevaluasi seluruh biaya tambahan sebelum menerapkan improvement secara penuh.

## 7. Evidence File Paths / SQL References

### SQL Analysis

`02_SQL/queries_by_question/Q02.sql`

### Cleaned Dataset

`01_DATA/cleaned/celonis_event_log_clean.csv`

### Q02 Evidence

`03_CELONIS_EVIDENCE/Q02/Q02_application_outcomes.png`

### Supporting Q09 Analysis

`02_SQL/queries_by_question/Q09.sql`

`03_CELONIS_EVIDENCE/Q09/Q09_conversion_baseline.png`

`03_CELONIS_EVIDENCE/Q09/Q09_closed_case_audit.png`

`03_CELONIS_EVIDENCE/Q09/Q09_financial_scenario_usd.png`

`03_CELONIS_EVIDENCE/Q09/Q09_financial_scenario_idr.png`

### Financial Documentation

`05_FINANCIAL/financial_baseline.csv`

`05_FINANCIAL/scenario_comparison.csv`

`05_FINANCIAL/scenario_assumptions.md`

`05_FINANCIAL/exchange_rate.csv`

### Catatan Evidence

Seluruh analisis dan evidence dihasilkan dengan DuckDB SQL terhadap cleaned event log `01_DATA/cleaned/celonis_event_log_clean.csv`.

Hasil query dan grafik `bar()` application outcomes diambil sebagai screenshot langsung dari panel Results DuckDB di VS Code.
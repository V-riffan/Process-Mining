# Q02 — Application Outcomes and Completion

## 1. Evidence & Data Source

Analisis ini mengevaluasi distribusi application outcomes dan Registration Completion Rate dalam proses **Student Admission-to-Course Registration** pada Simulated University.

Tujuan utama analisis adalah mengidentifikasi jumlah admission applications yang berhasil menyelesaikan registrasi, membandingkan administrative cost dan fee revenue berdasarkan outcome, serta mengevaluasi dampak bisnis dan finansial apabila completion rate tidak mengalami peningkatan.

Analisis dilakukan menggunakan DuckDB SQL terhadap cleaned event log `01_DATA/cleaned/celonis_event_log_clean.csv`, yang telah melalui Data Cleaning dan Data Validation.

Setiap `case_id` mewakili satu admission application, sedangkan setiap event merepresentasikan satu completed activity execution.

Periode analisis adalah **Oktober 2025–September 2026**.

### Dataset Summary

| Indicator | Result |
|---|---:|
| Total Events | 5.014 |
| Total Cases | 417 |
| Completed Registrations | 352 |
| Not Completed | 65 |
| Registration Completion Rate | 84,41% |
| Not Completed Rate | 15,59% |

Completed registration diidentifikasi berdasarkan keberadaan aktivitas **Registration Finalized** pada suatu case.

Financial analysis menggunakan administrative/registration fees dan operational costs yang tercatat pada seluruh event dalam masing-masing case.

Konversi mata uang menggunakan kurs referensi Bank Indonesia tanggal 13 Oktober 2026 sebesar **IDR 17.899 per USD**.

### Application Outcome Distribution

| Application Outcome | Total Cases | Percentage |
|---|---:|---:|
| Registration Completed | 352 | 84,41% |
| Other / Not Completed | 41 | 9,83% |
| Offer Declined | 24 | 5,76% |
| **Total** | **417** | **100%** |

### Financial Performance by Outcome — IDR

| Application Outcome | Total Cost (IDR) | Total Revenue (IDR) | Contribution (IDR) |
|---|---:|---:|---:|
| Registration Completed | 2.280.030.106,90 | 1.414.781.707,50 | -865.248.399,40 |
| Other / Not Completed | 105.497.958,93 | 0,00 | -105.497.958,93 |
| Offer Declined | 69.030.894,31 | 0,00 | -69.030.894,31 |
| **Total** | **2.454.558.960,14** | **1.414.781.707,50** | **-1.039.777.252,64** |

Tabel tersebut menunjukkan biaya administrasi, revenue, dan contribution berdasarkan application outcome yang tercatat dalam cleaned event log.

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

| Application Outcome | Cases | Administrative Cost (IDR) | Recorded Revenue (IDR) |
|---|---:|---:|---:|
| Other / Not Completed | 41 | 105.497.958,93 | 0,00 |
| Offer Declined | 24 | 69.030.894,31 | 0,00 |
| **Total Non-Completed** | **65** | **174.528.853,24** | **0,00** |

Kelompok non-completed applications tetap menggunakan sumber daya administrasi meskipun tidak menghasilkan recorded administrative fee revenue.

Namun, biaya tersebut tidak otomatis dapat dianggap sebagai pemborosan atau avoidable cash savings karena sebagian aktivitas mungkin merupakan proses admission yang sah dan diperlukan.

### Additional Finding — Closed Applications

Closed Application Audit pada Q09 memberikan informasi tambahan mengenai 41 kasus Other / Not Completed.

| Indicator | Result |
|---|---:|
| Other / Not Completed Cases | 41 |
| Cases with Application Closed | 41 |
| Cases without Offer Issued | 41 |
| Closed Cases without Offer Issued | 41 |
| Cases with Admission Decision | 41 |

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

| Financial Indicator | USD | IDR |
|---|---:|---:|
| Total Administrative Fee Revenue | 79.042,50 | 1.414.781.707,50 |
| Total Operational Cost | 137.133,86 | 2.454.558.960,14 |
| **Administrative Fee Contribution** | **-58.091,36** | **-1.039.777.252,64** |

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

| Indicator | As-Is | No-Action | To-Be (Q09 Simulation) |
|---|---:|---:|---:|
| Total Applications | 417 | 417 | 417 |
| Completed Registrations | 352 | 352 | 358 |
| Not Completed | 65 | 65 | 59 |
| Completion Rate | 84,41% | 84,41% | 85,85% |
| Additional Completed Registrations | 0 | 0 | 6 |

Target soal berupa kenaikan completion rate 10% relatif membutuhkan **36 additional completed registrations** (388 registrasi atau 93,05%).

Namun, hasil Q09 menunjukkan bahwa addressable pool yang dapat dijangkau reminders dan application tracking hanya **24 Offer Declined cases**, yaitu pelamar yang sudah menerima offer tetapi tidak melanjutkan.

41 Other / Not Completed cases tidak pernah menerima Offer Issued dan berakhir setelah Admission Decision, sehingga mengonversinya berarti mengubah keputusan akademik. Tanpa menurunkan academic controls, completion rate maksimal adalah **90,17%** (376 registrasi).

Karena itu, skenario To-Be menggunakan asumsi realistis: 25% pelamar Offer Declined dapat dipertahankan, yaitu **6 additional registrations** dengan completion rate **85,85%**.

### Financial Scenario Comparison — USD

| Indicator | As-Is | No-Action | To-Be (Q09) |
|---|---:|---:|---:|
| Incremental Fee Revenue | 0,00 | 0,00 | 1.347,32 |
| Incremental Processing Cost | 0,00 | 0,00 | 1.313,68 |
| Implementation Cost | 0,00 | 0,00 | 1.117,38 |
| Additional Operating Cost | 0,00 | 0,00 | 492,76 |
| Net Financial Benefit | 0,00 | 0,00 | -1.576,51 |
| **Total Contribution** | **-58.091,36** | **-58.091,36** | **-59.667,87** |

### Financial Scenario Comparison — IDR

| Indicator | As-Is | No-Action | To-Be (Q09) |
|---|---:|---:|---:|
| Net Financial Benefit | 0,00 | 0,00 | -28.217.877,64 |
| **Total Contribution** | **-1.039.777.252,64** | **-1.039.777.252,64** | **-1.067.995.130,28** |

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

Namun, tidak semua non-completed applications merupakan kegagalan proses. Penolakan penawaran atau penutupan berdasarkan admission decision dapat menjadi outcome yang sah.

### To-Be Interpretation

To-Be Q09 menyimulasikan perbaikan melalui application tracking dan targeted reminders, disertai investigasi hambatan upstream admission.

Simulasi realistis menargetkan 6 additional registrations dari 24 pelamar Offer Declined, sehingga completion rate naik menjadi 85,85%.

Target soal (+36 registrasi, 93,05%) melebihi addressable pool dan hanya dapat dicapai dengan mengubah admission decision, sehingga tidak digunakan sebagai skenario To-Be.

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

Rekomendasi tersebut bertujuan meningkatkan efektivitas administrasi dan kualitas layanan tanpa mengurangi academic controls.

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
- Target soal kenaikan 10% relatif (+36 registrasi) dibandingkan terhadap addressable pool 24 Offer Declined cases.
- Skenario To-Be mengacu pada simulasi realistis Q09: 25% pelamar Offer Declined dipertahankan (+6 registrasi).
- 41 Other / Not Completed cases (tanpa Offer Issued) tidak dikonversi karena merupakan hasil admission decision.
- Nominal USD dan IDR merupakan representasi finansial yang sama.
- Konversi menggunakan kurs BI tanggal 13 Oktober 2026 sebesar IDR 17.899/USD.
- Biaya non-completed applications tidak otomatis dianggap avoidable cash savings.

### Conclusion

Analisis Application Outcomes and Completion menunjukkan bahwa Simulated University memiliki Registration Completion Rate sebesar **84,41%**, dengan 352 completed registrations dari total 417 admission applications.

Sebanyak 65 applications tidak mencapai registrasi final dan telah mengonsumsi total administrative cost sebesar **Rp174.528.853,24**, tanpa recorded administrative fee revenue.

Namun, 41 Other / Not Completed cases sudah tercatat Application Closed tanpa Offer Issued, sehingga belum dapat dianggap sebagai aplikasi aktif yang otomatis dapat dikonversi.

Hasil financial baseline menunjukkan Administrative Fee Contribution sebesar **USD -58.091,36 atau IDR -1.039.777.252,64**.

Simulasi Q09 menunjukkan bahwa target +10% (93,05%) melebihi addressable pool, sedangkan skenario realistis (85,85%) belum meningkatkan contribution karena biaya program melebihi marginal contribution dari registrasi tambahan.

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

### Assignment References

- Assignment Guide, page 3 — Financial Conventions and BI Reference Rate.
- Assignment Guide, page 5 — Q02 Application Outcomes and Completion.
- Assignment Guide, page 7 — Q09 Registration Completion Improvement.
- Assignment Guide, pages 14–16 — Financial What-if Analysis and Decision Logic.
- Assignment Guide, page 17 — Mandatory Seven-Section Answer Structure.
- Assignment Guide, pages 18 and 21 — Submission and Quality Checklist.

### Catatan Evidence

Seluruh analisis dan evidence dihasilkan dengan DuckDB SQL terhadap cleaned event log `01_DATA/cleaned/celonis_event_log_clean.csv`.

Tabel dan grafik application outcomes berasal dari output `Q02.sql` yang disajikan melalui Excel.

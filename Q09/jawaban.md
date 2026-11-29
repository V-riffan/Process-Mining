# Q09 — Registration Completion Improvement

## Jawaban Singkat

Kenaikan 10% relatif berarti completed registration naik dari 352 menjadi 388 (84,41% menjadi 93,05%), atau 36 registrasi tambahan. Pool recovery yang digunakan, yaitu 24 Offer Declined, hanya cukup sampai 376 registrasi (90,17%). Dengan asumsi conversion 25% dari pool tersebut, tambahannya 6 registrasi (85,85%). Marginal contribution per registrasi sebesar Rp100.340,68, sehingga incremental contribution sebelum biaya program hanya Rp602.044,05. Setelah implementation cost Rp20.000.000 dan operating cost Rp8.820.000 per tahun, net incremental fee contribution sebesar -Rp28.217.877,64 (USD -1.576,51). Demand diasumsikan sebanding dengan periode baseline, yaitu 417 aplikasi.

## 1. Evidence & Data Source

Analisis menggunakan cleaned event log periode **Oktober 2025–September 2026**, dengan satu admission application sebagai satu case.

Sumber utama adalah `01_DATA/cleaned/celonis_event_log_clean.csv`, yang mencakup **5.014 events dari 417 admission applications**.

Analisis dilakukan menggunakan DuckDB SQL pada `02_SQL/queries_by_question/Q09.sql`, meliputi Conversion Baseline, Conversion Eligibility Analysis, Target Feasibility, Marginal Contribution Analysis, Financial Scenarios, Sensitivity Analysis, dan Closed Application Audit.

Hasil finansial disajikan dalam USD dan IDR menggunakan kurs referensi Bank Indonesia tanggal **13 Oktober 2026 sebesar IDR 17.899 per USD**, sebagaimana dicantumkan dalam panduan dan `05_FINANCIAL/exchange_rate.csv`.

## 2. Descriptive Finding

### Registration Completion Baseline

- **Registration Completed** — Cases: 352; Percentage: 84,41%
- **Other / Not Completed** — Cases: 41; Percentage: 9,83%
- **Offer Declined** — Cases: 24; Percentage: 5,76%
- **Total** — Cases: **417**; Percentage: **100%**

Registration Completion Rate As-Is sebesar **84,41%**, yaitu 352 completed registrations dari 417 admission applications.

Sebanyak 65 applications tidak mencapai Registration Finalized, terdiri atas 41 Other / Not Completed dan 24 Offer Declined.

### Closed Application Audit

- **Other / Not Completed Cases:** 41
- **Cases with Application Closed:** 41
- **Cases without Offer Issued:** 41
- **Closed Cases without Offer Issued:** 41
- **Cases with Admission Decision:** 41

Seluruh 41 kasus Other / Not Completed memiliki event Admission Decision dan Application Closed, tetapi tidak memiliki event Offer Issued.

Temuan tersebut menunjukkan bahwa kasus-kasus ini **telah ditutup tanpa offer yang tercatat**, bukan sekadar aplikasi aktif yang sedang menunggu registrasi.

Namun, keberadaan event Admission Decision tidak menjelaskan isi keputusan maupun alasan penutupan. Data yang digunakan belum membuktikan bahwa seluruh 41 aplikasi ditolak karena tidak memenuhi persyaratan akademik.

Kelayakan akademik, alasan penutupan, dan kemungkinan reopening melalui prosedur yang sah perlu diverifikasi sebelum kelompok ini dimasukkan ke simulasi konversi.

### Kelompok Acuan Simulasi Konversi

- **Already Completed** — Cases: 352; Perlakuan dalam Model: Baseline completed registrations
- **Offer Declined** — Cases: 24; Perlakuan dalam Model: Kelompok acuan untuk asumsi recovery
- **Closed Without Offer** — Cases: 41; Perlakuan dalam Model: Dikecualikan dari skenario dasar sampai alasan penutupan dan eligibility diverifikasi

Model Q09 menggunakan **24 Offer Declined cases sebagai assumed recovery pool**, karena kelompok ini pernah memiliki Offer Issued tetapi tidak menyelesaikan registrasi.

Pemilihan tersebut merupakan batas model, bukan bukti bahwa semua 24 kasus masih aktif, memiliki offer yang masih berlaku, bersedia melanjutkan, atau dapat dikonversi melalui reminders.

Sebanyak 41 closed cases dikecualikan karena kelayakan intervensinya belum diketahui. Pengecualian ini tidak berarti bahwa setiap reopening pasti mengubah keputusan akademik atau menurunkan academic controls.

Application tracking juga dapat berguna sebelum tahap offer. Namun, manfaat dari intervensi upstream tersebut belum dimonetisasi dalam skenario dasar Q09.

### Target Completion Rate dan Feasibility

Kenaikan 10% diinterpretasikan sebagai **relative increase**, bukan kenaikan 10 percentage points.

Dengan denominator tetap 417 applications:

**Target Completed Registrations = CEIL(352 × 1,10) = 388 cases**

- **Total Applications:** 417
- **Completed Registrations — As-Is:** 352
- **Baseline Completion Rate:** 84,41%
- **Target Completed Registrations:** 388
- **Target Completion Rate:** 93,05%
- **Additional Registrations Needed:** 36
- **Assumed Recovery Pool:** 24
- **Batas Aritmetis Completed dalam Pool Terpilih:** 376
- **Batas Aritmetis Completion Rate dalam Pool Terpilih:** 90,17%
- **Kekurangan terhadap Target setelah Seluruh Pool Dikonversi:** 12 registrations

Target membutuhkan **36 additional registrations**, sedangkan kelompok recovery yang dipilih hanya berisi 24 cases.

Bahkan dengan recovery 100% dari kelompok tersebut, total completed registrations menjadi 376 atau 90,17%.

Dengan demikian, **target 93,05% tidak dapat dicapai hanya dari pool 24 Offer Declined dalam model ini**.

Kesimpulan tersebut bukan bukti bahwa target universitas secara keseluruhan mustahil dicapai tanpa menurunkan academic controls. Jalur lain memerlukan penilaian eligibility, kebutuhan pemrosesan, demand, dan biaya yang belum dimodelkan.

### Skenario Alternatif: Recovery 25%

- **Assumed Recovery Rate:** 25%
- **Additional Registrations:** 6
- **Completed Registrations:** 358
- **Completion Rate:** 85,85%
- **Relative Increase terhadap Completed Baseline:** Sekitar 1,70%

Skenario ini menghasilkan **6 additional registrations**, bukan 36.

Karena itu, skenario +6 tidak memenuhi target kenaikan relatif 10%. Skenario tersebut digunakan sebagai alternatif what-if dan tidak menggantikan pembahasan target tugas.

Istilah “realistis” pada beberapa output SQL lama merupakan label skenario. Recovery rate 25% belum terbukti sebagai prediksi yang realistis secara empiris.

## 3. Diagnostic Reasoning

### Non-completion Tidak Memiliki Penyebab Tunggal yang Terbukti

Dua kelompok non-completion memiliki outcome yang berbeda, tetapi penyebabnya belum dapat dipastikan hanya dari nama aktivitas.

Pada **41 closed cases tanpa offer**, event log menunjukkan bahwa proses ditutup tanpa Offer Issued. Alasan penutupan perlu diperiksa sebelum menyimpulkan apakah terdapat kendala akademik, keputusan pelamar, masalah administratif, atau penyebab lain.

Pada **24 Offer Declined cases**, pernah terdapat offer, kemudian tercatat penolakan. Hal ini tidak membuktikan bahwa reminders dapat mengubah keputusan seluruh pelamar tersebut.

Kemungkinan yang dapat diteliti mencakup kejelasan biaya dan langkah registrasi, waktu tindak lanjut, pilihan institusi lain, serta kesesuaian program. Faktor-faktor tersebut merupakan hipotesis investigasi, bukan penyebab yang telah terbukti dari dataset.

### Mekanisme Intervensi yang Dimodelkan

Program dapat diuji secara preventif pada pelamar dengan offer aktif dan valid, sebelum keputusan penolakan terjadi.

Follow-up terhadap pelamar yang sudah menolak hanya dipertimbangkan apabila pelamar bersedia, offer atau eligibility masih dapat diproses sesuai kebijakan, dan tidak ada academic controls yang dilewati.

Kelompok 24 Offer Declined digunakan sebagai referensi historis untuk memperkirakan peluang yang diasumsikan dapat dipertahankan. Kelompok tersebut bukan daftar pelamar aktif yang sudah terverifikasi untuk segera dihubungi.

Skenario To-Be merupakan perubahan hipotetis pada cohort dengan volume sebanding, bukan perubahan otomatis terhadap outcome historis atau janji penerimaan tambahan pada periode berikutnya.

### Conversion Feasibility

Recovery rate 25% merupakan asumsi kelompok karena belum tersedia bukti efektivitas reminders pada kelompok ini.

Jumlah yang benar-benar dapat diproses kembali mungkin lebih kecil daripada 24. Sebaliknya, investigasi closed cases dapat menemukan peluang administratif yang sah, tetapi peluang tersebut belum dibuktikan dan belum dimasukkan ke skenario dasar.

Oleh karena itu, angka 90,17% adalah **batas aritmetis berdasarkan pool yang dipilih**, bukan batas maksimum universitas yang telah dibuktikan secara operasional.

## 4. Business & Financial Implication

### Marginal Contribution Analysis

Model mengestimasi incremental processing cost dari aktivitas yang dimulai pada atau setelah waktu Offer Accepted pertama pada completed cases.

Basis tersebut dipilih untuk merepresentasikan pemrosesan tambahan setelah penerimaan offer. Biaya historis yang sudah tercatat tetap berada dalam baseline dan tidak dihitung ulang sebagai tambahan biaya yang sama.

Estimasi menggunakan 352 completed registrations sebagai referensi.

- **Average Fee per Completed Case** — IDR: 4.019.266,21; USD: 224,55
- **Average Post-Acceptance Processing Cost** — IDR: 3.918.925,54; USD: 218,95
- **Estimated Marginal Contribution per Additional Registration** — IDR: **100.340,68**; USD: **5,61**
- **Additional Registrations** — IDR: 6; USD: 6
- **Incremental Fee Revenue** — IDR: 24.115.597,29; USD: 1.347,32
- **Incremental Processing Cost** — IDR: 23.513.553,24; USD: 1.313,68

Nilai tersebut mengikuti output `q09_marginal_contribution`. Rata-rata dan total dibulatkan secara terpisah, sehingga selisih angka tampilan tidak selalu identik dengan hasil perhitungan sebelum pembulatan.

Estimated marginal contribution sekitar Rp100.341 per registrasi bersifat positif, tetapi kecil dibandingkan biaya program.

Average post-acceptance cost merupakan proxy, bukan biaya marginal aktual yang telah dibuktikan. Reopening, pemeriksaan ulang, penerbitan ulang offer, atau tindak lanjut tambahan dapat membutuhkan biaya yang belum tercakup.

Tidak ada penghematan atas aktivitas Offer Declined atau biaya historis lainnya yang diklaim dalam model.

### Program Costs

- **Implementation Cost** — IDR: 20.000.000; USD: 1.117,38; Dasar Asumsi: Modul application tracking dan template reminder; one-off
- **Reminder Messages** — IDR: 2.820.000; USD: —; Dasar Asumsi: Rp2.500 × 3 reminder × 376 offer issued
- **Platform Running Cost** — IDR: 6.000.000; USD: —; Dasar Asumsi: Rp500.000 per bulan × 12 bulan
- **Additional Operating Cost** — IDR: **8.820.000**; USD: **492,76**; Dasar Asumsi: Reminder messages + platform
- **Avoidable Cost Savings** — IDR: 0; USD: 0,00; Dasar Asumsi: Tidak diklaim

Biaya reminder menggunakan volume 376 Offer Issued sebagai cakupan anggaran program preventif pada cohort sebanding, sedangkan manfaat konversi dihitung dari 24 Offer Declined sebagai kelompok acuan recovery.

Dengan demikian, model tidak hanya menganggarkan komunikasi kepada 24 pelamar. Asumsi tiga reminder per offer juga bukan jumlah pesan yang sudah diamati atau kebutuhan minimum yang terbukti.

Pada implementasi, komunikasi harus disesuaikan dengan status aplikasi, validitas offer, dan kesediaan pelamar. Tidak semua penerima offer harus menerima jumlah reminder yang sama.

Seluruh biaya program merupakan estimasi kelompok, bukan vendor quotation, dan didokumentasikan dalam `05_FINANCIAL/scenario_assumptions.md`.

### Net Financial Benefit — Skenario +6

**Net Financial Benefit = Avoidable Cost Savings + Incremental Revenue − Incremental Processing Cost − Implementation Cost − Additional Operating Cost**

Output financial scenario yang tersimpan menunjukkan:

**Net Financial Benefit = USD -1.576,51 atau IDR -28.217.877,64.**

Nilai tersebut menjadi hasil utama yang digunakan dalam `scenario_comparison.csv`.

SQL skenario menggunakan incremental fee dan processing cost yang sudah dibulatkan dalam USD, sedangkan biaya program dikonversi dari asumsi IDR sebelum pembulatan tampilan. Karena itu, menjumlahkan kembali semua komponen USD yang sudah ditampilkan dengan dua desimal dapat menghasilkan selisih USD 0,01.

Output marginal contribution juga menghitung beberapa nominal IDR langsung dari data IDR, sehingga nominal tersebut dapat berbeda sedikit dari hasil konversi komponen USD yang sudah dibulatkan. Perbedaan ini merupakan keterbatasan konsistensi presisi antaroutput, bukan biaya atau manfaat ekonomi tambahan.

### Referensi Target Tugas: +36 Registrasi

Target +36 tetap dievaluasi sebagai referensi what-if, meskipun melebihi pool recovery terpilih.

- **Additional Registrations:** 36
- **Completed Registrations:** 388
- **Completion Rate:** 93,05%
- **Estimated Incremental Contribution sebelum Biaya Program:** Sekitar USD 201,81 / IDR 3,61 juta
- **Estimated Net Benefit berdasarkan Output Referensi SQL:** Sekitar IDR -25,21 juta

Referensi ini menggunakan proxy contribution pasca-Offer Accepted dan biaya program yang sama. Hasilnya bukan rencana operasional lengkap untuk memperoleh 36 tambahan registrasi.

Model belum mengidentifikasi sedikitnya 12 tambahan kandidat di luar pool 24 kasus, memvalidasi eligibility mereka, atau menghitung seluruh kemungkinan biaya upstream dan komunikasi tambahan.

Oleh karena itu, perhitungan target +36 menunjukkan implikasi finansial bersyarat, bukan bukti bahwa target dapat dicapai melalui reminders saja.

### Batas Interpretasi Finansial

Pada kedua skenario, peningkatan completion tidak otomatis memberikan net financial benefit positif. Tambahan fee harus dibandingkan dengan incremental processing cost dan biaya program.

Administrative Fee Contribution bukan audited net profit universitas. Tuition revenue dan biaya penyelenggaraan pendidikan tidak tersedia dalam model ini.

Manfaat tuition tidak boleh diasumsikan pasti besar atau langsung dianggap sebagai laba tambahan. Evaluasi yang lebih luas memerlukan data pendapatan serta biaya terkait yang dapat diverifikasi.

## 5. As-Is vs No-Action vs To-Be

### Financial Scenario Comparison — USD

- **Completed Registrations** — As-Is: 352; No-Action: 352; To-Be: Asumsi Recovery 25%: 358
- **Completion Rate** — As-Is: 84,41%; No-Action: 84,41%; To-Be: Asumsi Recovery 25%: 85,85%
- **Incremental Fee** — As-Is: 0,00; No-Action: 0,00; To-Be: Asumsi Recovery 25%: 1.347,32
- **Incremental Processing Cost** — As-Is: 0,00; No-Action: 0,00; To-Be: Asumsi Recovery 25%: 1.313,68
- **Implementation Cost** — As-Is: 0,00; No-Action: 0,00; To-Be: Asumsi Recovery 25%: 1.117,38
- **Additional Operating Cost** — As-Is: 0,00; No-Action: 0,00; To-Be: Asumsi Recovery 25%: 492,76
- **Net Financial Benefit** — As-Is: 0,00; No-Action: 0,00; To-Be: Asumsi Recovery 25%: -1.576,51
- **Total Contribution** — As-Is: **-58.091,36**; No-Action: **-58.091,36**; To-Be: Asumsi Recovery 25%: **-59.667,87**

### Financial Scenario Comparison — IDR

- **Net Financial Benefit** — As-Is: 0,00; No-Action: 0,00; To-Be: Asumsi Recovery 25%: -28.217.877,64
- **Total Contribution** — As-Is: **-1.039.777.252,64**; No-Action: **-1.039.777.252,64**; To-Be: Asumsi Recovery 25%: **-1.067.995.130,28**

Seluruh nilai utama mengikuti `scenario_comparison.csv` dengan kurs referensi IDR 17.899 per USD.

### As-Is Interpretation

As-Is mencakup 352 completed registrations dari 417 applications, dengan completion rate 84,41%.

Sebanyak 41 aplikasi ditutup tanpa Offer Issued dan 24 aplikasi tercatat sebagai Offer Declined. Alasan penutupan maupun penolakan belum dapat ditetapkan dari output tersebut saja.

Administrative Fee Contribution sebesar **USD -58.091,36 atau IDR -1.039.777.252,64**.

### No-Action Consequences

No-Action mempertahankan volume, completion, dan contribution As-Is pada horizon sebanding, tanpa biaya program baru.

Jika peluang perbaikan tidak diteliti, universitas berisiko tidak mengenali sebagian kendala administratif atau komunikasi yang mungkin dapat ditangani.

Namun, event log tidak membuktikan bahwa seluruh penolakan dapat dicegah, bahwa universitas sama sekali tidak memiliki sistem tracking, atau bahwa semua non-completion merupakan kehilangan revenue yang dapat dipulihkan.

### To-Be Interpretation

To-Be mengasumsikan recovery 25% dari pool historis 24 Offer Declined, sehingga completed registrations meningkat menjadi **358 atau 85,85%**.

Setelah incremental processing cost dan biaya program, total contribution menjadi **USD -59.667,87 atau IDR -1.067.995.130,28**.

Skenario tersebut belum memenuhi target kenaikan completion 10% relatif dan belum menghasilkan net financial benefit positif.

### Sensitivity Analysis

Sensitivity analysis mengombinasikan recovery rate 25%, 50%, dan 100% dengan implementation cost Rp10 juta, Rp20 juta, dan Rp30 juta.

- **25%** — Implementation Cost: Rp10.000.000; Additional Registrations: 6; Completion Rate: 85,85%; Net Benefit (IDR): -18.217.867,16
- **25%** — Implementation Cost: Rp20.000.000; Additional Registrations: 6; Completion Rate: 85,85%; Net Benefit (IDR): -28.217.867,16
- **25%** — Implementation Cost: Rp30.000.000; Additional Registrations: 6; Completion Rate: 85,85%; Net Benefit (IDR): -38.217.867,16
- **50%** — Implementation Cost: Rp10.000.000; Additional Registrations: 12; Completion Rate: 87,29%; Net Benefit (IDR): -17.615.823,08
- **50%** — Implementation Cost: Rp20.000.000; Additional Registrations: 12; Completion Rate: 87,29%; Net Benefit (IDR): -27.615.823,08
- **50%** — Implementation Cost: Rp30.000.000; Additional Registrations: 12; Completion Rate: 87,29%; Net Benefit (IDR): -37.615.823,08
- **100%** — Implementation Cost: Rp10.000.000; Additional Registrations: 24; Completion Rate: 90,17%; Net Benefit (IDR): -16.411.734,92
- **100%** — Implementation Cost: Rp20.000.000; Additional Registrations: 24; Completion Rate: 90,17%; Net Benefit (IDR): -26.411.734,92
- **100%** — Implementation Cost: Rp30.000.000; Additional Registrations: 24; Completion Rate: 90,17%; Net Benefit (IDR): -36.411.734,92

Recovery 100% adalah batas uji sensitivitas, bukan target yang dianggap pasti dapat dicapai.

Seluruh kombinasi menghasilkan net benefit negatif. Recovery rate dan implementation cost tetap memengaruhi hasil, tetapi perubahan dalam rentang yang diuji belum cukup menutup biaya program.

### Catatan Rekonsiliasi Pembulatan

Pada kombinasi recovery 25% dan implementation cost Rp20 juta, sensitivity menghasilkan **IDR -28.217.867,16**, sedangkan skenario utama menghasilkan **IDR -28.217.877,64**.

Selisihnya **Rp10,48**.

View sensitivity memakai marginal contribution per case dalam IDR yang sudah dibulatkan, serta operating cost yang dikonversi kembali dari nilai USD keluaran skenario. Skenario utama menggunakan jalur perhitungan yang berbeda.

Kedua nilai tersebut tidak dianggap identik secara presisi. Selisih tidak mengubah tanda negatif atau rekomendasi, tetapi menunjukkan perlunya satu kebijakan pembulatan yang konsisten apabila model diperbarui.

Untuk pelaporan skenario utama dan perbandingan Q10, angka acuan tetap berasal dari `scenario_comparison.csv`.

## 6. Recommendation, Risk, Assumptions

### Recommendation

**Full implementation belum direkomendasikan berdasarkan Administrative Fee Contribution yang dimodelkan.**

Skenario dasar menghasilkan net benefit negatif, sedangkan pencapaian target +36 belum didukung pool dan jalur operasional yang tervalidasi.

Langkah yang disarankan adalah:

1. **Validasi outcome dan eligibility.** Periksa alasan 41 closed applications, status offer, serta kebijakan reopening. Jangan menyimpulkan seluruh kasus gagal secara akademik atau langsung memasukkannya sebagai kandidat konversi.

2. **Catat alasan Offer Declined.** Bedakan kendala administratif atau komunikasi dari keputusan pelamar yang tidak dapat diatasi melalui reminders.

3. **Uji komunikasi berbiaya terbatas.** Gunakan kanal yang sudah tersedia untuk pelamar dengan offer aktif dan valid. Follow-up terhadap pelamar yang sudah menolak hanya dilakukan apabila sesuai kebijakan dan kesediaan pelamar.

4. **Evaluasi pilot sebelum investasi penuh.** Ukur conversion aktual, completion rate, biaya komunikasi, incremental processing cost, serta kualitas layanan pada kelompok yang sebanding. Recovery 25% diperlakukan sebagai asumsi yang diuji.

5. **Perluas cakupan finansial hanya dengan data.** Evaluasi tuition dan pendapatan lain bersama biaya pendidikan terkait apabila tersedia, bukan menganggap pendapatan tersebut otomatis menjadi net contribution.

Pilot berbiaya rendah merupakan alternatif desain yang belum memiliki estimasi net benefit tersendiri dalam model ini. Karena itu, pilot tidak otomatis dinyatakan layak secara finansial hanya karena biayanya lebih kecil.

### Scenario Assumptions

- **Target Tugas:** 10% relative increase; 388 completed registrations
- **Additional Registrations untuk Target:** 36
- **Assumed Recovery Pool:** 24 historical Offer Declined cases
- **Perlakuan 41 Closed Cases tanpa Offer:** Dikecualikan sampai alasan penutupan dan eligibility diverifikasi
- **Recovery Rate Skenario Dasar:** 25%; menghasilkan 6 additional registrations
- **Completion Rate Skenario Dasar:** 85,85%; belum memenuhi target 93,05%
- **Marginal Cost Basis:** Average cost aktivitas mulai Offer Accepted pada completed cases
- **Implementation Cost:** Rp20.000.000; sekitar USD 1.117,38
- **Additional Operating Cost:** Rp8.820.000 per tahun; sekitar USD 492,76
- **Cakupan Anggaran Reminder:** 3 reminder × 376 offer issued × Rp2.500
- **Avoidable Cost Savings:** Rp0
- **Exchange Rate:** IDR 17.899/USD
- **Analysis Horizon:** Volume dan horizon sebanding dengan Oktober 2025–September 2026

### Risks and Limitations

- Event log belum menjelaskan alasan penutupan 41 applications maupun alasan Offer Declined.
- Pool 24 kasus merupakan kelompok simulasi, bukan daftar kandidat recovery yang sudah diverifikasi.
- Validitas offer, kesediaan pelamar, eligibility, dan kebutuhan reopening dapat membatasi conversion aktual.
- Recovery rate 25% dan hubungan antara reminders dengan completion belum terbukti secara kausal.
- Average post-acceptance processing cost merupakan proxy dari completed cases; biaya pemeriksaan ulang dan tindak lanjut tambahan belum dikuantifikasi.
- Implementation cost, harga reminder, running cost, dan frekuensi pesan merupakan asumsi kelompok.
- Perhitungan skenario utama dan sensitivity menggunakan tahap pembulatan yang berbeda.
- Tuition revenue, biaya pendidikan terkait, serta manfaat service quality belum dimonetisasi.

### Conclusion

Registration Completion Rate As-Is sebesar **84,41%**, yaitu 352 dari 417 applications.

Target kenaikan relatif minimal 10% membutuhkan **36 additional registrations**, sehingga total menjadi 388 atau 93,05%.

Dalam model yang hanya menggunakan 24 Offer Declined sebagai pool recovery, batas aritmetis completed registrations adalah 376 atau 90,17%. Artinya, target tidak tercapai dalam cakupan pool tersebut, bukan berarti setiap jalur lain pasti melanggar academic controls.

Skenario recovery 25% menghasilkan **6 additional registrations** dan completion rate **85,85%**, dengan Net Financial Benefit **USD -1.576,51 atau IDR -28.217.877,64**.

Universitas disarankan memvalidasi alasan non-completion, eligibility, dan biaya aktual; menguji komunikasi berbiaya terbatas; serta menunda full rollout sampai terdapat bukti manfaat yang lebih kuat.

## 7. Evidence File Paths / SQL References

### Cleaned Dataset

`01_DATA/cleaned/celonis_event_log_clean.csv`

### SQL References

`02_SQL/queries_by_question/Q02.sql`

`02_SQL/queries_by_question/Q09.sql`

`02_SQL/04_financial_analysis.sql`

`02_SQL/queries_by_question/Q10.sql` — Step 4: final scenario comparison.

### Q09 Evidence

`03_CELONIS_EVIDENCE/Q09/Q09_conversion_baseline.png`

`03_CELONIS_EVIDENCE/Q09/Q09_conversion_eligibility.png`

`03_CELONIS_EVIDENCE/Q09/Q09_target_feasibility.png`

`03_CELONIS_EVIDENCE/Q09/Q09_marginal_contribution.png`

`03_CELONIS_EVIDENCE/Q09/Q09_financial_scenario_usd.png`

`03_CELONIS_EVIDENCE/Q09/Q09_financial_scenario_idr.png`

`03_CELONIS_EVIDENCE/Q09/Q09_sensitivity_analysis.png`

`03_CELONIS_EVIDENCE/Q09/Q09_closed_case_audit.png`

`03_CELONIS_EVIDENCE/Q09/Q09_brief_target_reference.png`

Screenshot lanjutan dengan akhiran `_2` atau `_3` pada folder yang sama melengkapi kolom hasil query yang tidak seluruhnya terlihat pada gambar pertama.

### Financial Documentation

`05_FINANCIAL/financial_baseline.csv`

`05_FINANCIAL/scenario_comparison.csv`

`05_FINANCIAL/scenario_assumptions.md`

`05_FINANCIAL/exchange_rate.csv`

`05_FINANCIAL/bank_indonesia_evidence/`

File `scenario_comparison.csv` memuat 10 scenario rows untuk Q07, Q08, dan Q09. Skenario utama To-Be Q09 menggunakan asumsi +6 registrations.

Target +36 ditampilkan terpisah sebagai referensi tugas, bukan ditambahkan atau dijumlahkan dengan manfaat skenario +6.

Q10 menggunakan hasil Q07 dan Q09 sebagai alternatif perbandingan, tanpa menghitung manfaat yang sama dua kali.

### Catatan Evidence dan Label Model

Seluruh analisis dan evidence Q09 dihasilkan dengan DuckDB SQL terhadap cleaned event log `01_DATA/cleaned/celonis_event_log_clean.csv`.

Label seperti “Academic Decision (Excluded)”, “Addressable by Reminders”, atau “Realistic” pada output lama merupakan label yang ditetapkan dalam SQL. Label tersebut bukan bukti penyebab penutupan, kepastian conversion eligibility, atau keberhasilan intervensi.

Interpretasi hasil mengikuti batasan dalam jawaban ini: alasan penutupan belum terverifikasi, pool recovery masih berupa asumsi, dan target +36 berbeda dari skenario alternatif +6.
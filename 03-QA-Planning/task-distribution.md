# Task Distribution — IdBotani

**Status:** Diperbarui 4 Desember 2026. Sebelumnya berupa template dengan seluruh peran
`TBD`. Isian di bawah ini ditetapkan dari artefak yang dihasilkan dan riwayat commit per
direktori (`git log -- <path>`), bukan dari asumsi pembagian tugas.

Jumlah commit per kontributor (per 4 Des 2026, total 212 commit): Ramanitia Khadifa 132,
Fachriz_aiss 50, fabianjsn 27, Sabilul Hikam 3.

| Peran | Tanggung jawab | Anggota | Dasar penetapan (bukti) |
| --- | --- | --- | --- |
| Koordinator QA / Lead | Koordinasi harian, pemantauan status, konsistensi dokumen | Ramanitia Khadifa | 132 commit; pemilik `05-Manual-Testing/` (94 commit) dan `07-Bug-Reports/` (22 commit); seluruh log retest 25 Nov–4 Des |
| Standards & Literature | Verifikasi standar 2022–2026, register standar, kajian literatur, pemetaan 25010 | Fachriz_aiss | 9 commit tunggal di `02-Standards-References/`; penulis `standard-register.md`, `standards-mapping.md`, `literature-review-2022-2026.md` |
| Test Design | Test scenario, test case, test data, flow pengujian | Ramanitia Khadifa (utama), fabianjsn (test flow) | 11 commit di `04-Test-Cases/`; `test-flows.md` FLOW-01–FLOW-10 dari fabianjsn |
| Manual Testing — Functional QA Auth | Eksekusi black-box autentikasi, keranjang, OJEK, responsivitas; retest harian | Ramanitia Khadifa | `05-Manual-Testing/testing-evidence/` seluruhnya; log harian; akun uji ramanitiak |
| Manual Testing — Login, SSO, dan Data Bank | Pengujian login, SSO Google, akun belum terdaftar, profil Data Bank | fabianjsn | IDB-BUG-007, 008, 009, 010 beserta execution notes di `07-Bug-Reports/` dan `05-Manual-Testing/testing-evidence/` |
| Automation | Skrip Playwright read-only, konfigurasi, rencana regresi | Fachriz_aiss | 8 commit tunggal di `06-Automation-Testing/` (spec, config, regression plan) |
| Metode & Perencanaan | Metode pengetesan ISO, strategi, test plan, timeline | fabianjsn (metode), Fachriz_aiss (strategi/rencana) | `metode-pengetesan.md` (fabianjsn), `test-plan.md`, `testing-strategy.md` |
| Interview & Report | Pertanyaan wawancara, draf dan finalisasi laporan akhir | Sabilul Hikam, Fachriz_aiss | `08-Interview/` (3 commit Fachriz, 1 Sabilul); `09-Final-Report/` (3 commit Fachriz, 1 Sabilul) |
| Dokumentasi & Profil Proyek | README, info akademik, timeline | Sabilul Hikam, fabianjsn | README (Sabilul, 21 Nov; fabianjsn 28 Nov); timeline (fabianjsn) |

## Catatan penetapan

- Peran disusun dari kepemilikan artefak, bukan dari struktur organisasi formal kelompok;
  tidak ada dokumen pembagian tugas sebelumnya yang dapat dirujuk.
- Ramanitia Khadifa memegang dua peran sekaligus (Lead dan eksekusi manual utama). Ini
  konsentrasi risiko: seluruh eksekusi manual bergantung pada satu orang.
- Tiga aktivitas belum memiliki pelaksana yang ditunjuk secara eksplisit: wawancara QA
  (narasumber eksternal), eksekusi ulang automation, dan test closure.
- Bila dosen meminta struktur peran formal, tabel ini dapat dipakai sebagai dasar tanpa
  mengubah pembagian kerja yang sudah berjalan.

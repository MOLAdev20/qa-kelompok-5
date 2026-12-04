# Testing Schedule — IdBotani

**Status:** Diperbarui 4 Desember 2026 dengan tanggal dan status aktual. Jadwal sebelumnya
berupa template `TBD`; isian di bawah ini diambil dari riwayat commit, log eksekusi
(`05-Manual-Testing/`), dan artefak tiap fase.

Acuan perencanaan: *QA Testing Idbotani Project Plan* (Week 0–8) di
`01-Project-Overview/`. Timeline sumber tidak mencantumkan tanggal kalender, sehingga
pemetaan Week ke tanggal di bawah ini bersifat rekonstruksi dari tanggal commit dan log,
bukan kutipan langsung dari timeline.

| Tahap | Aktivitas | Waktu | Status | Bukti / catatan |
| --- | --- | --- | --- | --- |
| 1 | Konfirmasi objek, pengelola, skala, dan izin | Mulai 21 Nov 2026 | **BELUM SELESAI** — izin tertulis belum dikonfirmasi | `01-Project-Overview/application-profile.md` (status izin: belum dikonfirmasi); semua pengujian dilakukan non-destruktif pada halaman publik |
| 2 | Verifikasi standar dan jurnal 2022–2026 | 21 Nov 2026 | **SELESAI SEBAGIAN** — 4 standar terdaftar; status SINTA jurnal 2–4 belum terverifikasi | `02-Standards-References/standard-register.md`, `literature-review-2022-2026.md` |
| 3 | Finalisasi test plan dan test case | 21–25 Nov 2026; diperluas 26 Nov 2026 (IDB-BB-011 s.d. 018); IDB-BB-019 ditambahkan 2 Des 2026 | **SELESAI SEBAGIAN** — test case lengkap, tetapi test plan masih Draft dan IDB-BB-019 belum masuk `test-cases.csv` | `03-QA-Planning/test-plan.md` (Draft), `04-Test-Cases/test-cases.csv` |
| 4 | Manual testing (black-box) | 25–28 Nov 2026 | **SELESAI** — 16 dari 18 test case dieksekusi; 2 BLOCKED | 18 test case: 15 PASS, 1 FAIL, 2 BLOCKED; log 25–28 Nov |
| 5 | Retest harian dan regression manual (selective) | 25 Nov – 4 Des 2026 | **SELESAI** — 11 sesi log; 4 sesi terblokir insiden 403 | 9 bug Open, 1 Fixed (IDB-BUG-007) per 4 Des 2026 |
| 6 | Automation testing (Playwright read-only) | Skrip 28 Nov 2026; percobaan eksekusi 28 Nov 2026 | **BELUM SELESAI** — 8 skrip belum pernah tereksekusi valid | `06-Automation-Testing/automation-run-2026-11-28.md` (8 gagal karena jaringan VM, bukan situs) |
| 7 | Wawancara QA/tester (pengalaman minimal 3 tahun) | Pertanyaan disiapkan 21 Nov 2026, diperluas 4 Des 2026 (22 pertanyaan) | **BELUM DIMULAI** — narasumber belum ada | `08-Interview/interview-questions.md` |
| 8 | Analisis, evaluasi, dan laporan akhir | Draf 28 Nov 2026; diperbarui 4 Des 2026 | **BERJALAN** — masih DRAF; menunggu tahap 6 dan 7 | `09-Final-Report/laporan-akhir-qa-idbotani.md` |

## Rencana penyelesaian

| Aktivitas | Target | Pemilik |
| --- | --- | --- |
| Konfirmasi izin tertulis dan persetujuan test plan | 5 Des 2026 | Koordinator kelompok |
| Eksekusi ulang automation dari jaringan yang diizinkan | 6 Des 2026 | Automation (Fachriz_aiss) |
| Retest IDB-BUG-010 dan penambahan IDB-BB-019 ke CSV | 6 Des 2026 | Pemilik bug report (fabianjsn) |
| Wawancara QA dan transkrip ringkas | 6–7 Des 2026 | Tim (Sabilul Hikam / Fachriz_aiss) |
| Finalisasi laporan akhir dan test closure | 7 Des 2026 | Lead QA |

## Catatan

- Tanggal pada tabel adalah tanggal aktual yang dapat dilacak dari commit dan log, bukan
  target yang direncanakan di awal.
- Tahap 1 tetap terbuka dan merupakan risiko utama: pengujian berjalan tanpa izin tertulis
  dan tanpa lingkungan staging.
- Tahap 4–5 selesai untuk black-box manual; grey-box dan white-box tetap BLOCKED karena
  tidak ada akses source code maupun dokumentasi API.

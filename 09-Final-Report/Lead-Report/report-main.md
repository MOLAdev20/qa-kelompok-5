# Laporan Lead QA Engineer — Proyek Pengujian Website IdBotani

**Repositori:** `qa-kelompok-5`
**Branch audit:** `lead-report` (HEAD `6b25ee4`, 4 Desember 2026)
**Tanggal penyusunan:** 4 Desember 2026
**Disusun oleh:** Lead QA Engineer — Kelompok 5
**Objek uji:** <https://idbotani.com/> (live production, non-destruktif)
**Acuan standar:** ISO/IEC/IEEE 29119-1:2022, ISO/IEC/IEEE 29119-2:2021 (pengecualian tahun), ISO/IEC 25010:2023, ISO/IEC 25002:2024

---

## 1. Ringkasan Eksekutif

Repositori ini merupakan dokumentasi pengujian perangkat lunak yang **lengkap secara struktur, disiplin dalam pelaksanaan retest, dan jujur dalam pelaporan batasan**, tetapi **belum memenuhi syarat untuk dinyatakan final** karena empat alasan utama: (a) satu jalur kritis (autentikasi OTP) masih memiliki dua defect High/P1 yang terbuka selama sembilan hari, (b) otomasi belum pernah tereksekusi secara valid, (c) cakupan metode masih tunggal (black-box, satu browser), dan (d) wawancara QA serta finalisasi laporan akhir belum diselesaikan.

Angka kunci per 4 Desember 2026:

| Indikator | Nilai | Status |
| --- | --- | --- |
| Test case terdefinisi | 18 (IDB-BB-001 s.d. 018) | Memadai untuk cakupan tamu |
| Test case dieksekusi | 16 (2 BLOCKED) | Cakupan eksekusi 89% |
| Hasil eksekusi | 15 PASS (83,3%) / 1 FAIL (5,6%) / 2 BLOCKED (11,1%) | Sesuai pelaporan repo |
| Defect terdaftar | 10 (IDB-BUG-001 s.d. 010) | 9 Open, 1 Fixed |
| Defect High terbuka | 4 (BUG-001, 002, 008, 010) | **Blocker rilis** |
| Sesi retest terdokumentasi | 11 log (25 Nov – 4 Des 2026) | Sangat baik |
| Otomasi tereksekusi valid | 0 dari 8 skrip (AT-01 s.d. AT-08) | Belum ada hasil |
| Cross-browser | Chrome saja | Gap terhadap test plan |
| Wawancara QA | Belum dilaksanakan | Gap |

**Keputusan Lead QA (release recommendation): No-Go untuk alur autentikasi; Go terbatas untuk alur tamu (guest browsing).**
Rincian dan syarat pencabutan keputusan ini ada pada Bagian 15.

---

## 2. Lingkup dan Metode Penyusunan Laporan

### 2.1 Lingkup audit

Laporan ini disusun melalui pembacaan menyeluruh atas seluruh isi repositori, yaitu 77 berkas Markdown dan 128 berkas total dalam sembilan direktori bernomor, ditambah penelusuran riwayat Git (212 commit, 4 kontributor, 21 November – 4 Desember 2026). Aspek yang diaudit:

1. Kelengkapan dan konsistensi artefak QA (rencana, desain, eksekusi, defect, bukti, pelaporan).
2. Kesesuaian praktik dengan standar yang diklaim (ISO/IEC/IEEE 29119 dan ISO/IEC 25010:2023).
3. Kualitas metrik, keterlacakan (*traceability*), dan keterauditan bukti.
4. Kematangan proses (kriteria masuk/keluar, manajemen defect, retest, regresi).
5. Kesiapan laporan akhir dan sign-off.

### 2.2 Batasan laporan

- Laporan ini **tidak melakukan pengujian ulang terhadap situs**; seluruh angka berasal dari artefak repo dan riwayat commit yang dapat diverifikasi.
- Tidak ada berkas di repositori yang diubah selain penambahan dokumen ini.
- Penilaian kematangan proses bersifat kualitatif dan berbasis bukti dokumen, bukan audit sertifikasi formal.

### 2.3 Sumber data utama

| Sumber | Kegunaan dalam laporan |
| --- | --- |
| `04-Test-Cases/test-cases.csv` | Basis metrik eksekusi dan status per test case |
| `05-Manual-Testing/test-execution-log-2026-11-25.md` s.d. `2026-12-04.md` (11 log) | Kronologi eksekusi dan retest harian |
| `07-Bug-Reports/Bug_Report_Idbotani.md` + 4 laporan bug terpisah | Basis analisis defect, severity, priority, status |
| `05-Manual-Testing/testing-evidence/**` (59 berkas bukti: 38 PNG, 21 catatan) | Verifikasi keterauditan bukti |
| `06-Automation-Testing/**` | Penilaian kesiapan otomasi dan regresi |
| `09-Final-Report/laporan-akhir-qa-idbotani.md` | Pembanding konsistensi pelaporan |
| Riwayat Git | Analisis beban kerja, ritme kontribusi, dan risiko *bus factor* |

---

## 3. Profil Objek dan Ruang Lingkup Pengujian

IdBotani adalah *marketplace* berbasis web untuk produk petani dan UMKM, dengan modul autentikasi (email/WhatsApp OTP, SSO Google, lupa password), katalog dan pencarian, keranjang, layanan Ojek/pengiriman (Instant/Regular, peta, ongkir), konfirmasi dan pelacakan pesanan, Idbotani Mall, afiliasi, blog/forum, serta multi-bahasa (ID/EN/ZH).

Ruang lingkup yang benar-benar diuji jauh lebih sempit daripada yang direncanakan, dan hal ini sudah dinyatakan terbuka di repo:

| Area | Direncanakan | Benar-benar diuji | Keterangan |
| --- | --- | --- | --- |
| Beranda, navigasi, kategori | Ya | Ya | 25 Nov 2026 |
| Pencarian (cocok/tidak cocok) | Ya | Ya | Termasuk *negative test* |
| Detail produk | Ya | Ya | Satu produk (Wingko) |
| Autentikasi (OTP, Google, lupa password) | Ya | Sebagian | Google SSO gagal (BUG-008); email reset tidak terverifikasi |
| Keranjang | Ya | Ya | Satu produk, satu akun uji |
| Pesanan/checkout | Ya | **Tidak** (BLOCKED) | Tidak ada sandbox; dilarang transaksi nyata |
| Pelacakan pesanan | Ya | **Tidak** (BLOCKED) | Bergantung pada pesanan uji |
| Layanan Ojek | Ya | Ya | 7 test case, 1 FAIL |
| Responsivitas & UI/UX | Ya | Ya | Satu viewport (390x844) |
| Data Bank (profil) | Tidak semula | Ya (ad hoc) | IDB-BB-019, di luar CSV |
| API, performa, keamanan | Ya (terbatas) | Tidak | Tidak ada akses/dokumentasi API |

**Penilaian Lead QA:** ruang lingkup yang diklaim di README/`test-plan.md` lebih luas daripada realisasi. Ini bukan pelanggaran integritas — repo secara konsisten menandai status BLOCKED dan tidak mengklaim hasil yang tidak ada — tetapi laporan akhir wajib memuat pernyataan cakupan efektif yang eksplisit agar tidak menimbulkan kesan cakupan penuh.

---

## 4. Tata Kelola QA dan Kematangan Artefak

### 4.1 Struktur organisasi kerja

Repositori menggunakan pembagian folder berbasis fase (01–09) yang mengikuti siklus ISO/IEC/IEEE 29119-2: dari konteks, standar, perencanaan, desain, eksekusi, otomasi, defect, wawancara, hingga laporan akhir. Struktur ini **baik dan patut dipertahankan**.

Beban kerja aktual dari riwayat Git:

| Kontributor | Commit | Porsi | Peran efektif terlihat dari artefak |
| --- | ---: | ---: | --- |
| Ramanitia Khadifa | 132 | 62,3% | Eksekusi manual harian, retest, defect, bukti, metrik |
| Fachriz_aiss | 50 | 23,6% | Otomasi Playwright, regression plan, draf laporan akhir |
| fabianjsn | 27 | 12,7% | Bug 007/008/009/010, metode pengetesan, test flow, timeline |
| Sabilul Hikam | 3 | 1,4% | README dan informasi proyek |

### 4.2 Scorecard kematangan artefak

| Artefak | Ketersediaan | Kualitas | Catatan Lead QA |
| --- | --- | --- | --- |
| Profil & latar belakang objek | Ada | Baik | Menyatakan izin belum dikonfirmasi — jujur, tetapi menjadi temuan proses (F-01) |
| Register standar & pemetaan | Ada | Sangat baik | Pengecualian 29119-2:2021 dinyatakan terbuka, tidak menyesatkan |
| Test plan | Ada | Cukup | Masih berstatus **Draft**, belum disetujui; kriteria masuk/keluar sudah jelas |
| Testing strategy | Ada | Cukup | Berbasis risiko, tetapi tabel prioritas belum pernah direkonsiliasi dengan hasil |
| Jadwal pengujian | Ada | **Lemah** | Seluruh tahap masih `TBD` / `NOT STARTED` padahal eksekusi sudah selesai |
| Pembagian tugas | Ada | **Lemah** | Seluruh peran masih `TBD`; tidak mencerminkan realitas beban kerja |
| Test case | Ada | Baik | 18 kasus, terstruktur; IDB-BB-019 tidak masuk CSV (F-04) |
| Test flow | Ada | Baik | FLOW-01 s.d. FLOW-10; status diperbarui 4 Des 2026 (F-05) |
| Log eksekusi | Ada | Sangat baik | 11 log harian, kronologis, dengan bukti dan kesimpulan per bug |
| Bug report | Ada | Baik | Template P15 konsisten; ringkasan tabel memuat 10 defect (F-03) |
| Evidence | Ada | Cukup | 59 berkas (38 PNG, 21 catatan); beberapa retest tidak memiliki PNG (F-07) |
| Otomasi | Ada | **Belum terbukti** | 8 skrip, 0 hasil eksekusi valid (F-06) |
| Wawancara | Sebagian | Belum | 22 pertanyaan, tanpa narasumber (F-08) |
| Laporan akhir | Ada | Cukup | Masih DRAF; angka konsisten dengan bug report |

**Skor kematangan keseluruhan: 7,0/10 — "Terdefinisi, belum terkelola sepenuhnya".**
Kekuatan utama ada pada disiplin eksekusi dan dokumentasi defect. Kelemahan utama ada pada perencanaan yang tidak diperbarui, ketiadaan baseline persetujuan, dan tidak adanya hasil otomasi.

---

## 5. Kepatuhan terhadap Standar dan Metode

### 5.1 ISO/IEC/IEEE 29119

| Klaster proses (29119-2) | Bukti di repo | Penilaian |
| --- | --- | --- |
| Konteks dan tujuan pengujian | `01-Project-Overview/`, `test-plan.md` §1–§3 | Terpenuhi |
| Perencanaan (strategi, jadwal, kriteria) | `testing-strategy.md`, `testing-schedule.md` | Terpenuhi sebagian — jadwal tidak diisi |
| Pemantauan dan pengendalian | Log harian, `test-metrics-summary`, laporan akhir §7 | Terpenuhi, kuat pada aspek retest |
| Analisis dan desain test case | `test-cases.csv`, `test-flows.md` | Terpenuhi |
| Implementasi dan eksekusi | 11 log eksekusi | Terpenuhi untuk black-box |
| Evaluasi kriteria keluar | Belum ada penetapan formal | **Belum terpenuhi** (F-09) |
| Penutupan pengujian (*test closure*) | Belum ada dokumen penutupan | **Belum terpenuhi** |

Catatan kepatuhan tahun: ISO/IEC/IEEE 29119-2:2021 berada di luar rentang 2022–2026, dan repo menyatakannya sebagai pengecualian yang memerlukan persetujuan dosen. **Tidak ada klaim palsu mengenai tahun terbit** di seluruh dokumen — ini praktik yang benar dan harus dipertahankan.

### 5.2 ISO/IEC 25010:2023

Repo memetakan sembilan karakteristik kualitas ke modul uji, tetapi realisasi pengukurannya baru mencakup tiga karakteristik:

| Karakteristik | Realisasi | Status |
| --- | --- | --- |
| Functional suitability | 18 test case black-box | Diuji |
| Interaction capability | IDB-BB-010, 018; temuan BUG-004, BUG-009 | Diuji sebagian |
| Compatibility | Chrome desktop + satu viewport mobile | **Sangat terbatas** |
| Reliability | Retest harian 11 sesi | Diuji (kuat) |
| Performance efficiency | Tidak diukur | Tidak diuji |
| Security | Observasi OTP (BUG-002), *user enumeration* (BUG-009) | Insidental, bukan pengujian keamanan |
| Maintainability | Tidak ada akses kode | BLOCKED (benar) |
| Flexibility | Tidak diuji | Tidak diuji |
| Safety | Tidak diuji | Tidak diuji |

**Penilaian:** pemetaan 25010 dipakai sebagai kerangka pemilihan metode, bukan sebagai model pengukuran. Untuk laporan akhir, sebaiknya dinyatakan sebagai *assessment framework* dengan cakupan tiga karakteristik terukur, agar tidak diklaim sebagai evaluasi kualitas menyeluruh.

### 5.3 Metode

| Metode | Status | Penilaian Lead QA |
| --- | --- | --- |
| Black-box (EP, BVA) | Dijalankan | Sesuai; bukti EP terlihat pada kasus pencarian dan validasi form |
| Grey-box | BLOCKED (tanpa dokumentasi/akses internal) | Ditangani benar — tidak ada klaim palsu |
| White-box | BLOCKED (tanpa source code) | Ditangani benar — folder hanya README |
| Automation | Skrip ada, eksekusi gagal | Belum menjadi bukti apa pun |
| Regression | Selective regression terdefinisi dan dijalankan manual | Rencana baik, eksekusi hanya manual |

Teknik *boundary value analysis* masih lemah dalam praktik: kuantitas keranjang hanya diuji pada nilai 1 (batas minimal order 10) dan tidak pada nilai 9, 10, 11, atau melebihi stok 10. Padahal justru di batas inilah BUG-003 muncul. Ini kesempatan perbaikan desain uji yang konkret (R-06).

---

## 6. Desain Pengujian dan Keterlacakan

### 6.1 Matriks keterlacakan (test case → defect)

| Test case | Status | Defect yang lahir | Severity tertinggi |
| --- | --- | --- | --- |
| IDB-BB-001 Beranda | PASS | — (sempat tertahan saat outage) | — |
| IDB-BB-002 Kategori | PASS | — | — |
| IDB-BB-003 Pencarian cocok | PASS | — | — |
| IDB-BB-004 Pencarian tidak cocok | PASS | — | — |
| IDB-BB-005 Detail produk | PASS | BUG-005 | Low |
| IDB-BB-006 Autentikasi | PASS | BUG-001, BUG-002, BUG-008, BUG-009 | **High** |
| IDB-BB-007 Keranjang | PASS | BUG-003, BUG-004 | Low |
| IDB-BB-008 Pesanan | BLOCKED | — | — |
| IDB-BB-009 Pelacakan | BLOCKED | — | — |
| IDB-BB-010 Mobile 390x844 | PASS | — | — |
| IDB-BB-011 Halaman Ojek | PASS | — | — |
| IDB-BB-012 Alamat jemput | PASS | — | — |
| IDB-BB-013 Alamat tujuan | PASS | — | — |
| IDB-BB-014 Ongkir | PASS | — (catatan: ongkir Rp 0) | — |
| IDB-BB-015 Daftar Produk Ojek | **FAIL** | BUG-006 | Low |
| IDB-BB-016 Validasi form Ojek | PASS | — | — |
| IDB-BB-017 History Ojek | PASS | — | — |
| IDB-BB-018 Ganti bahasa | PASS | — | — |
| *(Smoke akses homepage)* | — | BUG-007 | **Critical** |
| *(IDB-BB-019, di luar CSV)* | — | BUG-010 | **High** |

### 6.2 Temuan keterlacakan

1. **Tujuh dari sepuluh defect (70%) lahir dari test case berstatus PASS.** Ini bukan kesalahan status — status PASS berlaku pada level skenario — tetapi menunjukkan bahwa *PASS* tidak boleh dibaca sebagai "bebas cacat". Laporan akhir sudah menyinggung hal ini; metrik pada README belum.
2. **BUG-007 (Critical) tidak memiliki test case ber-ID.** Keterlacakan hanya melalui label "Smoke test". Sebaiknya dibuat IDB-BB-020 (akses homepage/HTTP 200) agar klaim regresi dapat dilacak.
3. **BUG-010 merujuk IDB-BB-019 yang tidak ada di `test-cases.csv`.** Test case tersebut hanya hidup sebagai rujukan di laporan bug dan catatan eksekusi. Ini celah keterlacakan paling nyata di repo (F-04).
4. **Tidak ada kolom requirement/PRD.** Karena objek tidak memiliki dokumen kebutuhan yang diberikan, repo memakai *oracle* perilaku yang diamati. Praktik ini dapat diterima, tetapi wajib dinyatakan sebagai batasan metodologis.
5. **Rasio cakupan otomasi:** 8 dari 18 test case dipetakan (44%), seluruhnya read-only guest.

---

## 7. Pelaksanaan dan Metrik Hasil

### 7.1 Ritme eksekusi

| Tanggal | Aktivitas | Hasil |
| --- | --- | --- |
| 25 Nov 2026 | Eksekusi awal 10 test case | 8 PASS, 2 BLOCKED; 5 defect ditemukan |
| 26 Nov 2026 | Retest pagi + sesi Ojek | 5 bug tetap Open; 7 test case Ojek, 1 FAIL (BUG-006) |
| 27–28 Nov 2026 | Retest harian | 6 bug tetap Open; BUG-007 (403) muncul 28 Nov 10:14 |
| 29–30 Nov 2026 | Retest terblokir outage | 0 keputusan baru |
| 1 Des 2026 (pagi) | Retest terblokir outage | 0 keputusan baru |
| 1 Des 2026 (sore) | Situs pulih; retest tamu | BUG-007 → **Fixed**; BUG-003/004/005/006 tetap Open |
| 2–4 Des 2026 | Retest harian dengan login | 8 bug Open stabil; BUG-010 masuk 2 Des |
| 4 Des 2026 (siang) | Inspeksi HTML live `/k/ojek` | BUG-006 terkonfirmasi sebagai defect nyata |

### 7.2 Metrik hasil

| Metrik | Formula | Nilai | Interpretasi |
| --- | --- | ---: | --- |
| *Test execution progress* | dieksekusi / total | 16/18 = 88,9% | Sisa 2 BLOCKED sah secara etis |
| *Pass rate* | PASS / total | 15/18 = 83,3% | Terlihat baik, tetapi menyesatkan tanpa konteks defect |
| *Effective pass rate* | PASS tanpa defect / total dieksekusi | 12/16 = 75,0% | **Metrik yang lebih jujur** |
| *Fail rate* | FAIL / dieksekusi | 1/16 = 6,3% | Sangat rendah |
| *Blocked rate* | BLOCKED / total | 2/18 = 11,1% | Wajar untuk produksi tanpa sandbox |
| Defect density | defect / test case | 10/18 = 0,56 | Tinggi untuk cakupan sempit |
| *Defect resolution rate* | Fixed / total | 1/10 = 10% | **Rendah** |
| *Retest coverage* | bug diretest / bug Open | 8/9 per hari (kecuali masa outage); BUG-010 belum diretest | Sangat baik, satu defect tertinggal |
| *Reopen rate* | bug dibuka ulang / Fixed | 0/1 = 0% | Baik, tetapi sampel hanya satu |
| Rata-rata umur defect Open | hari sejak pelaporan | 6,8 hari (median 9 hari) | Terlalu lama untuk High |
| MTTR satu-satunya defect Fixed | 28 Nov 10:14 → 1 Des 17:57 | ±79,7 jam (3 hari 7 jam) | Lambat untuk Critical, di luar kendali QA |

**Catatan metodologis penting:** *pass rate* 83,3% pada README dan laporan akhir benar secara aritmetika, tetapi tidak mencerminkan kualitas produk. Hanya 12 dari 16 test case yang dieksekusi benar-benar bersih dari temuan; tiga test case PASS (BB-005, BB-006, BB-007) justru melahirkan tujuh defect. Lead QA merekomendasikan agar laporan akhir menampilkan **kedua angka** (pass rate dan effective pass rate) dengan penjelasan satu baris.

### 7.3 Dampak insiden outage

IDB-BUG-007 (`403 Forbidden`, `Server: hcdn`, `platform: hostinger`) berlangsung dari 28 November 10:14 WIB hingga 1 Desember 17:57 WIB — sekitar **79,7 jam**. Dampaknya:

- Tiga sesi retest harian (29 Nov, 30 Nov, 1 Des pagi) tidak menghasilkan keputusan.
- Retest BUG-001 s.d. 006 tertunda tiga hari; usia defect High bertambah tanpa dasar teknis.
- Smoke test beranda tidak dapat dijalankan ulang selama empat hari.

**Penilaian:** penanganan insiden sudah benar — status tidak diubah menjadi PASS, seluruh dampak dicatat sebagai BLOCKED, dan bukti curl disertakan. Ini contoh praktik yang baik. Namun tidak ada **eskalasi formal** ke pemilik sistem/dosen selama insiden berlangsung; catatan "sampaikan ke dosen" hanya muncul sebagai rencana di log, tanpa bukti tindak lanjut. Ini temuan proses (F-10).

---

## 8. Analisis Defect

### 8.1 Distribusi

| Severity | Open | Fixed | Total |
| --- | ---: | ---: | ---: |
| Critical | 0 | 1 (BUG-007) | 1 |
| High | 4 (BUG-001, 002, 008, 010) | 0 | 4 |
| Medium | 1 (BUG-009) | 0 | 1 |
| Low | 4 (BUG-003, 004, 005, 006) | 0 | 4 |
| **Total** | **9** | **1** | **10** |

| Priority | Jumlah | Komposisi |
| --- | ---: | --- |
| P1 | 3 | BUG-001, BUG-002, BUG-007 (Fixed) |
| P2 | 2 | BUG-008, BUG-010 |
| P3 | 4 | BUG-003, BUG-004, BUG-006, BUG-009 |
| P4 | 1 | BUG-005 |

### 8.2 Klaster akar masalah

Defect yang ditemukan bukan tersebar acak; terdapat tiga klaster yang menunjukkan masalah sistemik:

**Klaster A — Autentikasi dan pengiriman pesan (4 defect, 44% defect High terbuka).**
BUG-001 (OTP tidak terkirim), BUG-002 (OTP tampil di halaman), BUG-008 (callback SSO gagal), BUG-009 (pesan enumerasi akun). Keempatnya berbagi satu akar: **jalur identitas pengguna belum matang dan tidak tervalidasi end-to-end**. BUG-001 dan BUG-002 bersifat komplementer dan sangat berbahaya bila digabung: pengguna tidak bisa menerima kode, tetapi halaman sendiri menampilkan kode yang valid — artinya faktor kedua tidak memberikan perlindungan apa pun. Ini bukan dua defect kosmetik, melainkan **satu kegagalan desain autentikasi** dan seharusnya diperlakukan sebagai satu paket perbaikan.

**Klaster B — Sinkronisasi state klien (2 defect).**
BUG-003 (kuantitas naik tanpa pemberitahuan) dan BUG-004 (mini-cart/ringkasan basi setelah hapus). Keduanya menunjukkan lemahnya pengelolaan *state* dan umpan balik UI. Keduanya bertahan dari 25 November hingga 4 Desember dengan perilaku yang konsisten (termasuk variasi 4 Desember: nilai basi masih ada di DOM meski panel tidak terlihat). Konsistensi ini **memperkuat validitas defect** dan menyingkirkan dugaan gangguan sesaat.

**Klaster C — Validasi input dan konsistensi penyajian (4 defect).**
BUG-005 (format harga), BUG-006 (opsi pemicu Daftar Produk hilang), BUG-009 (pesan error tidak netral), BUG-010 (Data Bank tanpa validasi field wajib). Pola: validasi dan konsistensi format tidak diterapkan seragam. BUG-010 paling berisiko karena menyangkut **data keuangan** (rekening bank) dan tidak memiliki umpan balik sukses/gagal.

### 8.3 Kualitas triase severity/priority

| Defect | Severity/ Priority | Penilaian Lead QA |
| --- | --- | --- |
| BUG-001 | High/P1 | Tepat. Dampak: pengguna normal tidak dapat menyelesaikan login |
| BUG-002 | High/P1 | Tepat. Dampak keamanan; meniadakan verifikasi dua faktor |
| BUG-003 | Low/P3 | Dapat diterima, tetapi pertimbangkan Medium: pengguna bisa terlanjur membayar 10× lipat tanpa persetujuan |
| BUG-004 | Low/P3 | Tepat |
| BUG-005 | Low/P4 | Tepat |
| BUG-006 | Low/P3 | **Severity patut ditinjau.** Fitur yang dijanjikan teks bantuan tidak pernah dapat diakses; bila layanan Delivery/Belanja memang produk aktif, ini Medium |
| BUG-007 | Critical/P1 | Tepat |
| BUG-008 | High/P2 | Tepat; alasan P2 (ada workaround OTP) lemah karena OTP sendiri rusak — pertimbangkan P1 |
| BUG-009 | Medium/P3 | Tepat; aspek *user enumeration* dapat menaikkan prioritas |
| BUG-010 | High/P2 | Tepat; data keuangan tanpa validasi |

**Kesimpulan triase:** konsisten dan terdokumentasi baik. Dua catatan eskalasi: **BUG-008 layak P1** karena tidak ada jalur login alternatif yang bersih, dan **BUG-003 layak Medium** karena berpotensi menimbulkan kerugian finansial bagi pengguna.

### 8.4 Kualitas bukti defect

| Aspek | Penilaian |
| --- | --- |
| Langkah reproduksi | Sangat baik; spesifik, dengan URL dan nilai yang teramati |
| Expected vs actual | Sangat baik; teks aktual dikutip apa adanya |
| Bukti visual | Cukup; 1 defect (BUG-008, BUG-009) hanya berupa catatan eksekusi tanpa PNG |
| Bukti retest | Baik untuk halaman publik; **lemah untuk halaman ber-login** (keranjang, `/k/ojek` saat login) sejak 2 Des |
| Konsistensi tanggal/waktu | Sangat baik |
| Analisis akar masalah | Sangat baik untuk BUG-006 (inspeksi HTML/JS membuktikan opsi pemicu tidak ada) |

Contoh praktik terbaik yang layak dijadikan standar tim: **BUG-006**. Awalnya diduga *precondition* test case kurang, lalu dibuktikan lewat inspeksi HTML live (`#kurirJenis`, `isDeliveryBelanjaType()`, `#kurirProdukWrap`) bahwa jalur pemicu memang tidak ada. Draf koreksi yang menyatakan "Closed – Not a Bug" dibatalkan karena bukti. Ini adalah contoh **penolakan kesimpulan yang nyaman demi bukti**, dan merupakan indikator kematangan QA yang paling kuat di repo ini.

---

## 9. Keterauditan Bukti

| Kategori | Kondisi |
| --- | --- |
| Cakupan folder evidence | 18 folder test case + 4 folder bug |
| Format bukti | PNG untuk halaman publik; catatan Markdown untuk halaman ber-login |
| Konsistensi penamaan | Baik, berpola `step-NN-<konteks>-YYYY-MM-DD.png` |
| Keterlacakan ke bug report | Baik melalui `evidence-index.md` |
| Kelemahan 1 | Screenshot halaman publik sebagian diambil via Microlink dengan angka "Dilihat" yang berbeda dari live (mis. 97 vs 98) karena cache — sudah dicatat jujur, tetapi menurunkan kekuatan bukti |
| Kelemahan 2 | Retest keranjang 2–4 Des tidak memiliki PNG sama sekali (keterbatasan alat) |
| Kelemahan 3 | BUG-008 dan BUG-009 tidak memiliki screenshot; hanya catatan eksekusi |
| Kelemahan 4 | `evidence-index.md` memiliki tabel terpisah di bagian bawah (penambahan bertahap), sehingga sulit dibaca sebagai satu indeks |

**Rekomendasi:** satukan `evidence-index.md` menjadi satu tabel berurutan, dan untuk setiap retest wajib ada minimal satu artefak (PNG atau rekaman HTTP) yang dapat direproduksi pihak ketiga.

---

## 10. Otomasi dan Regresi

### 10.1 Status otomasi

| Aspek | Kondisi |
| --- | --- |
| Alat | Playwright (Node.js) — pilihan tepat, sejalan P10 |
| Skrip | 8 (AT-01 s.d. AT-08), read-only guest |
| Konfigurasi | Chromium + Firefox, `workers: 1`, `retries: 0`, timeout 60 s |
| Eksekusi valid | **0** |
| Percobaan eksekusi | 1 (28 Nov), 8/8 gagal `ERR_TUNNEL_CONNECTION_FAILED` |
| Diagnosis kegagalan | Benar: masalah jaringan VM, bukan kegagalan situs; tidak mengubah status apa pun |
| Hasil di `test-results/` | Kosong (folder di-.gitignore) |

**Penilaian:** keputusan teknis dan etika otomasi sudah benar (read-only, satu worker, tanpa kredensial, tidak membanjiri produksi). Namun **tanpa eksekusi, otomasi bernilai nol sebagai bukti**. Klaim "cross-browser akan ditutup lewat Playwright" belum dapat diterima sampai ada laporan hasil berisi versi tool, browser, waktu, dan status per AT-ID.

### 10.2 Regresi

`regression-plan.md` adalah dokumen terbaik di folder otomasi: membedakan lima jenis regresi P11, memilih *selective regression* dengan alasan, serta menyatakan risikonya (dapat melewatkan bug di area yang tidak dipilih). Eksekusinya berjalan manual dan konsisten setiap hari.

Kelemahan: **baseline regresi tidak pernah diperbarui setelah 28 November.** Smoke suite masih menyebut 6 bug Open, sedangkan kondisi aktual 9 Open. Rencana regresi yang tidak diperbarui akan menuntun retest ke cakupan yang salah.

---

## 11. Analisis Kualitas Produk

### 11.1 Kekuatan produk berdasarkan bukti

1. Alur tamu inti berfungsi: beranda, kategori, pencarian (cocok dan tidak cocok), detail produk, halaman Ojek, validasi form kosong, dan riwayat kosong.
2. Penanganan *empty state* informatif ("Terdapat 0 Produk", "Oops produk gak ditemukan", "Belum ada history pemesanan").
3. Validasi form Ojek menolak pengiriman tidak lengkap dengan pesan jelas dan tidak membuat pesanan.
4. Layout mobile 390x844 tetap dapat digunakan tanpa elemen terpotong.
5. Pengalih bahasa berfungsi untuk tiga bahasa, meski melalui Google Translate (bukan terjemahan native).

### 11.2 Kelemahan produk berdasarkan bukti

1. **Autentikasi tidak dapat diandalkan**: OTP tidak terkirim, kode tampil di halaman, SSO gagal di callback, pesan login membocorkan keberadaan akun.
2. **Validasi input tidak konsisten**: Data Bank menyimpan rekening tanpa nomor dan atas nama, tanpa umpan balik.
3. **Sinkronisasi UI lemah**: keranjang menaikkan kuantitas tanpa persetujuan dan menampilkan data basi setelah penghapusan.
4. **Fitur tidak sesuai janji antarmuka**: opsi pemicu Daftar Produk Ojek tidak ada di formulir.
5. **Ketersediaan**: satu insiden `403 Forbidden` selama ±79,7 jam tanpa jalur komunikasi resmi.

### 11.3 Pernyataan kualitas yang dapat dipertanggungjawabkan

> Berdasarkan 16 test case yang dieksekusi dan 10 defect yang terverifikasi, IdBotani **layak digunakan secara terbatas untuk penelusuran katalog sebagai tamu**, tetapi **belum layak untuk alur akun, transaksi, dan data keuangan**. Klaim ini tidak mencakup kinerja, keamanan menyeluruh, aksesibilitas, dan kompatibilitas lintas peramban karena tidak diuji.

---

## 12. Temuan Audit Lead QA

| ID | Temuan | Kategori | Dampak | Tingkat |
| --- | --- | --- | --- | --- |
| F-01 | Pengujian pada produksi dijalankan sementara `application-profile.md` menyatakan **status izin belum dikonfirmasi** dan test plan masih Draft | Tata kelola | Risiko etis/hukum; keabsahan akademik | **Tinggi** |
| F-02 | Empat defect High terbuka 2–9 hari tanpa rencana perbaikan dari pemilik sistem | Manajemen defect | Jalur kritis tidak dapat dinyatakan layak | **Tinggi** |
| F-03 | Ringkasan pada `Bug_Report_Idbotani.md` hanya memuat 9 baris (BUG-001–009); BUG-010 tidak ada di tabel meski dihitung di README dan laporan akhir | Konsistensi dokumen | Salah hitung risiko oleh pembaca | Sedang — **ditutup 4 Des 2026** |
| F-04 | BUG-010 merujuk IDB-BB-019 yang tidak terdaftar di `test-cases.csv` | Keterlacakan | Defect tidak dapat diregresi secara terukur | Sedang — **sebagian ditutup** 4 Des 2026 (status BB-019 didokumentasikan, baris CSV belum ada) |
| F-05 | `metode-pengetesan.md` dan `test-flows.md` masih memuat status 28 Nov (6 bug Open, 0 Fixed) | Konsistensi dokumen | Membingungkan pembaca laporan | Sedang — **ditutup 4 Des 2026** |
| F-06 | Otomasi 8 skrip tidak pernah tereksekusi valid; tidak ada hasil di `test-results/` | Verifikasi | Klaim efisiensi/cross-browser tidak terbukti | **Tinggi** |
| F-07 | Retest halaman ber-login (keranjang, `/k/ojek`) tidak memiliki bukti PNG sejak 2 Des; BUG-008/009 tanpa PNG | Keterauditan | Sulit diverifikasi pihak ketiga | Sedang |
| F-08 | Wawancara QA belum dilaksanakan; 22 pertanyaan tanpa narasumber | Kelengkapan tugas | Laporan akhir belum dapat difinalkan | **Tinggi** |
| F-09 | Tidak ada penetapan formal kriteria keluar dan dokumen penutupan pengujian | Proses 29119 | Sign-off tidak berbasis kriteria | Sedang |
| F-10 | Insiden Critical 79,7 jam tidak memiliki bukti eskalasi formal ke pemilik sistem/dosen | Manajemen insiden | Risiko reputasi dan keterlambatan proyek | Sedang |
| F-11 | `testing-schedule.md` dan `task-distribution.md` masih template `TBD` padahal pekerjaan sudah berjalan | Perencanaan | Tidak ada baseline jadwal/peran untuk diaudit | Rendah — **ditutup 4 Des 2026** |
| F-12 | Beban kerja sangat timpang (62% commit oleh satu anggota) dan seluruh eksekusi manual oleh satu tester | Risiko tim | *Bus factor* = 1 untuk aktivitas inti | **Tinggi** |
| F-13 | Cakupan data uji sangat sempit: satu produk (Wingko), satu akun uji, satu viewport | Desain uji | Generalisasi hasil terbatas | Sedang |
| F-14 | Table area pada README (Autentikasi/Pencarian/Keranjang/Ojek/Konfirmasi/Antarmuka) tidak sama dengan pengelompokan laporan akhir (Homepage/Navigation/…) | Konsistensi dokumen | Total tetap 18, tetapi rincian per area berbeda | Rendah — **ditutup 4 Des 2026** |

---

## 13. Register Risiko

| ID | Risiko | Probabilitas | Dampak | Eksposur | Mitigasi |
| --- | --- | --- | --- | --- | --- |
| R-01 | Defect OTP tidak diperbaiki sebelum penilaian akhir | Tinggi | Tinggi | **Kritis** | Eskalasi tertulis ke dosen; sajikan bukti retest 9 hari; nyatakan sebagai *known issue* yang terdokumentasi |
| R-02 | Laporan akhir dinilai tidak lengkap karena wawancara kosong | Tinggi | Tinggi | **Kritis** | Jadwalkan wawancara 5–6 Des; bila gagal, dokumentasikan sebagai keterbatasan dengan bukti upaya |
| R-03 | Repositori dinilai mengklaim hasil otomasi tanpa eksekusi | Sedang | Tinggi | Tinggi | Jalankan AT-01 s.d. AT-07 dari jaringan yang diizinkan, unggah hasil nyata, atau hapus klaim cross-browser |
| R-04 | Bukti retest tidak dapat diverifikasi penguji luar | Sedang | Sedang | Sedang | Lengkapi PNG/rekaman HTTP untuk sesi 2–4 Des; satukan `evidence-index.md` |
| R-05 | Situs berubah sewaktu-waktu (outage kedua) saat finalisasi | Sedang | Sedang | Sedang | Bekukan angka per 4 Des dan beri tanggal pada setiap klaim; retest penutup sebelum sign-off |
| R-06 | Ketergantungan pada satu anggota untuk seluruh eksekusi | Tinggi | Sedang | Tinggi | Transfer pengetahuan: pasangkan tester kedua pada minimal satu sesi retest penuh |
| R-07 | Data Bank (BUG-010) tidak diretest sebelum penutupan | Sedang | Tinggi | Tinggi | Jadwalkan retest BUG-010 dan masukkan IDB-BB-019 ke CSV |
| R-08 | Hasil uji disalahartikan sebagai evaluasi kualitas menyeluruh | Sedang | Sedang | Sedang | Tambahkan pernyataan cakupan efektif dan karakteristik 25010 yang tidak diukur |

---

## 14. Rekomendasi dan Rencana Tindak Lanjut

### 14.1 Perbaikan produk (untuk pemilik sistem)

| ID | Rekomendasi | Terkait | Prioritas | Kriteria penerimaan |
| --- | --- | --- | --- | --- |
| P-01 | Perbaiki pengiriman OTP ke WhatsApp dan email, termasuk kirim ulang; uji end-to-end | BUG-001 | P1 | Kode diterima di channel resmi dalam waktu wajar, minimal 3 percobaan berturut-turut |
| P-02 | Hentikan penayangan kode OTP di halaman verifikasi; kosongkan field sampai pengguna mengisi | BUG-002 | P1 | Verifikasi hanya berhasil dengan kode dari channel resmi; kode di halaman tidak ada |
| P-03 | Perbaiki callback SSO Google (`Referral google_login`) | BUG-008 | P1 | Login Google berhasil sampai halaman utama dengan sesi aktif |
| P-04 | Tambahkan validasi wajib dan umpan balik simpan pada Data Bank | BUG-010 | P2 | No Rekening dan Atas Nama kosong ditolak dengan pesan inline; ada notifikasi sukses/gagal |
| P-05 | Beri notifikasi minimal order sebelum kuantitas dinaikkan | BUG-003 | P2 | Konfirmasi eksplisit atau kuantitas tetap 1 dengan pesan |
| P-06 | Sinkronkan mini-cart, badge, dan ringkasan segera setelah hapus item | BUG-004 | P2 | Semua bagian kosong tanpa reload; tidak ada nilai basi di DOM |
| P-07 | Kembalikan opsi Delivery/Belanja atau hapus teks bantuan dan logika kondisionalnya | BUG-006 | P3 | Opsi pemicu tersedia dan Daftar Produk tampil, **atau** teks bantuan dihapus |
| P-08 | Seragamkan format harga dengan awalan "Rp" di detail produk | BUG-005 | P4 | `Rp 3.500` konsisten di daftar dan detail |
| P-09 | Ganti pesan login dengan pesan generik dan ejaan yang benar | BUG-009 | P3 | Pesan netral, tidak mengungkap keberadaan akun, ada tautan daftar |
| P-10 | Verifikasi tarif ongkir untuk jarak sangat pendek | Catatan IDB-BB-014 | P3 | Tarif resmi terdokumentasi; Rp 0 terbukti benar atau diperbaiki |

### 14.2 Perbaikan proses QA (internal tim)

| ID | Tindakan | PIC | Target | Ukuran keberhasilan |
| --- | --- | --- | --- | --- |
| Q-01 | Dapatkan konfirmasi izin tertulis; perbarui `application-profile.md` dan naikkan test plan dari Draft | Koordinator (Sabilul/Fachriz) | 5 Des 2026 | Status izin = Confirmed; test plan = Approved |
| Q-02 | Tambahkan IDB-BB-019 ke `test-cases.csv` dan IDB-BB-020 (akses homepage) | Pemilik laporan bug (Fabian) | 5 Des 2026 | CSV berisi 20 baris; seluruh defect memiliki TC ID |
| Q-03 | Rekonsiliasi dokumen: tabel ringkasan BUG-010, `metode-pengetesan.md`, `test-flows.md`, tabel area README | Ramanitia | **selesai 4 Des 2026** (kecuali tabel area README) | Tidak ada perbedaan angka antar dokumen |
| Q-04 | Isi `testing-schedule.md` dan `task-distribution.md` dengan tanggal dan peran aktual | Ketua kelompok | **selesai 4 Des 2026** | Semua baris `TBD` hilang |
| Q-05 | Eksekusi Playwright AT-01 s.d. AT-07 dari jaringan yang diizinkan; unggah hasil | Fachriz | 6 Des 2026 | Laporan berisi versi Playwright, browser, waktu, PASS/FAIL per AT-ID |
| Q-06 | Retest BUG-010 dan lengkapi PNG bukti untuk sesi 2–4 Des | Ramanitia/Fabian | 6 Des 2026 | BUG-010 punya hasil retest; bukti keranjang/Ojek tersedia |
| Q-07 | Laksanakan wawancara QA (minimal 3 tahun pengalaman) dan unggah transkrip ringkas | Seluruh tim | 6–7 Des 2026 | Profil narasumber terverifikasi + ringkasan disetujui |
| Q-08 | Susun dokumen *Test Closure* berisi kriteria keluar, ringkasan hasil, known issues, dan sign-off | Lead QA | 7 Des 2026 | Dokumen disetujui seluruh anggota |
| Q-09 | Tetapkan proses eskalasi insiden (kontak, SLA, bukti komunikasi) | Lead QA | 5 Des 2026 | Prosedur tertulis di `03-QA-Planning/` |
| Q-10 | Perluas data uji: minimal 3 produk, batas stok/kuantitas (9, 10, 11), dua akun uji | Test designer | 7 Des 2026 | Skenario BVA terdokumentasi dan dieksekusi bila situs memungkinkan |

---

## 15. Kriteria Keluar dan Keputusan Go/No-Go

### 15.1 Kriteria keluar yang diusulkan

Pengujian dapat dinyatakan selesai apabila **seluruh** kondisi berikut terpenuhi:

1. Seluruh defect Critical dan High memiliki status akhir (Fixed + tervalidasi, atau *accepted risk* tertulis dari pemilik sistem).
2. Setiap defect memiliki test case ber-ID dan hasil retest terakhir ≤ 48 jam sebelum sign-off.
3. Otomasi read-only telah dieksekusi minimal satu kali dengan hasil terdokumentasi, atau klaim otomasi dicabut dari laporan.
4. Bukti untuk setiap defect dan retest dapat diverifikasi pihak ketiga.
5. Wawancara QA selesai dan terdokumentasi, atau dinyatakan sebagai keterbatasan dengan bukti upaya.
6. Test plan berstatus disetujui dan dokumen penutupan pengujian ditandatangani.

### 15.2 Keputusan saat ini

| Area | Keputusan | Alasan |
| --- | --- | --- |
| Penelusuran katalog sebagai tamu | **Go (terbatas)** | 15 test case PASS pada alur tamu; defect yang tersisa minor/kosmetik, kecuali Ojek |
| Layanan Ojek (Daftar Produk) | **No-Go (terbatas)** | BUG-006: fitur yang dijanjikan tidak dapat diakses |
| Autentikasi (OTP, SSO, lupa password) | **No-Go** | BUG-001, BUG-002, BUG-008 terbuka; jalur login tidak dapat diandalkan |
| Data Bank / data keuangan | **No-Go** | BUG-010: data keuangan tersimpan tidak lengkap tanpa validasi |
| Keranjang | **Go dengan catatan** | BUG-003/004 berdampak pada kejelasan biaya; perlu perbaikan sebelum transaksi nyata |
| Pesanan dan pelacakan | **Tidak dapat diputuskan** | BLOCKED; tidak ada bukti |

**Status sign-off keseluruhan: BELUM LAYAK (NOT SIGNED OFF).**

---

## 16. Kesiapan Laporan Akhir

| Bagian laporan akhir | Kondisi | Tindakan |
| --- | --- | --- |
| Pendahuluan & profil objek | Siap | Tambahkan pernyataan izin setelah Q-01 |
| Standar & literatur | Siap | Tambahkan status verifikasi SINTA jurnal 2–4 secara eksplisit |
| Metodologi | Siap | Status sudah diperbarui ke 4 Des 2026 |
| Hasil manual | Siap | Tambahkan *effective pass rate* 75% dan penjelasan |
| Hasil automation | **Kosong** | Isi setelah Q-05 atau nyatakan sebagai keterbatasan |
| Defect & severity | Siap | Tambahkan BUG-010 pada tabel ringkasan |
| Wawancara | **Kosong** | Isi setelah Q-07 |
| Analisis kualitas 25010 | Sebagian | Nyatakan tiga karakteristik terukur, enam lainnya tidak diuji |
| Kesimpulan & rekomendasi | Siap | Selaraskan dengan keputusan Bagian 15 |
| Keterbatasan | Siap dan kuat | Pertahankan; ini bagian terbaik laporan |

---

## 17. Penutup

Secara keseluruhan, tim telah menghasilkan dokumentasi pengujian yang **jujur, tertib, dan dapat diaudit** — kualitas yang tidak selalu dimiliki proyek mahasiswa. Tiga hal yang layak dibanggakan: disiplin retest harian selama 11 sesi, penolakan terhadap verdict "FIXED" yang tidak berdasar bukti (BUG-009), dan pembuktian akar masalah BUG-006 melalui inspeksi kode live alih-alih berhenti pada dugaan *precondition*.

Yang masih menahan laporan ini dari status final bukanlah kurangnya usaha, melainkan **empat hal yang harus diselesaikan dalam tiga hari ke depan**: kepastian izin dan persetujuan test plan, satu kali eksekusi otomasi yang valid, pelaksanaan wawancara, serta konsistensi angka antar dokumen. Bila keempatnya selesai, laporan akhir dapat difinalkan tanpa mengubah satu pun angka yang sudah terverifikasi.

**Rekomendasi Lead QA: tunda sign-off, selesaikan Q-01 s.d. Q-08, lalu tinjau ulang keputusan pada Bagian 15.2.**

---

### Lampiran A — Inventaris repositori

| Direktori | Jumlah dokumen | Fungsi |
| --- | ---: | --- |
| `01-Project-Overview` | 4 Markdown + 4 berkas timeline (PDF, XLSX, JPG) | Profil, latar belakang, ruang lingkup |
| `02-Standards-References` | 7 dokumen | Register standar, ISO 29119, ISO 25010, literatur, pemetaan, rasional metode |
| `03-QA-Planning` | 6 dokumen | Test plan, strategi, jadwal, tugas, metode |
| `04-Test-Cases` | 2 dokumen + `test-cases.csv` | 18 test case, 10 flow |
| `05-Manual-Testing` | 13 dokumen (11 log) + 59 berkas bukti | Eksekusi, evidence, metrik |
| `06-Automation-Testing` | 7 dokumen + 5 berkas skrip/konfigurasi | Otomasi Playwright, regresi |
| `07-Bug-Reports` | 9 dokumen | 10 defect, severity, evidence index, template |
| `08-Interview` | 3 dokumen | 22 pertanyaan, template profil |
| `09-Final-Report` | 2 dokumen | Draf laporan akhir |

### Lampiran B — Statistik riwayat Git

| Item | Nilai |
| --- | --- |
| Total commit | 212 |
| Rentang | 21 November – 4 Desember 2026 |
| Kontributor | 4 |
| Commit per hari (puncak) | 45 (21 Nov — inisialisasi), 29 (28 Nov), 23 (26 Nov) |
| Branch aktif | `master`, `interview`, `lead-report`, `0v` |
| Berkas terlacak saat audit | 128 (77 Markdown), sebelum penambahan laporan ini |

### Lampiran C — Definisi metrik yang digunakan

- **Pass rate:** PASS ÷ total test case.
- **Effective pass rate:** (PASS yang tidak melahirkan defect) ÷ test case dieksekusi. Metrik ini mencegah pembacaan berlebihan terhadap pass rate.
- **Defect density:** jumlah defect ÷ jumlah test case.
- **Defect resolution rate:** defect Fixed ÷ total defect.
- **Retest coverage:** defect Open yang diretest ÷ defect Open.
- **MTTR:** waktu dari pelaporan sampai status Fixed terverifikasi.
- **Umur defect:** hari kalender dari tanggal pelaporan sampai 4 Desember 2026.

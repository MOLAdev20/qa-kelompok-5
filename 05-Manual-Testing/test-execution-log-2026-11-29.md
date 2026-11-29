# Test Execution Log — IdBotani Manual Testing (Retest Harian)
**Tanggal:** Minggu, 29 November 2026
**Tester:** RAMA NITTIA KHADIFA — 231011403642 — Functional QA Auth (Kelompok 5)
**Objek uji:** https://idbotani.com/ (Website Idbotani, Live Production, Non-Destructive)
**Repo:** https://github.com/MOLAdev20/qa-kelompok-5 (Kelompok 5, kelas V.714)
**Standar:** ISO/IEC/IEEE 29119 (black-box, sesuai test-plan.md repo)
**Sumber test case:** 04-Test-Cases/test-cases.csv (IDB-BB-001 s.d. IDB-BB-018)

Retest harian 08.43–08.45 WIB lewat browser Chrome tester — BLOCKED oleh IDB-BUG-007. Semua pengujian non-destructive: tidak ada pesanan dibuat, tidak ada pembayaran, tidak ada data diubah. Keranjang ditinggalkan dalam keadaan KOSONG/tidak disentuh. Kode OTP tidak ditulis di log ini.

## Ringkasan
- **IDB-BUG-007 (Critical/P1) masih reproduksi: homepage tetap `403 Forbidden`** — terkonfirmasi di browser Chrome tester (judul tab "403 Forbidden", teks "Access to this resource on the server is denied!") dan via curl (homepage 403; /produk/detail/wingko-171448 dan /k/ojek 404). Situs tidak bisa diakses sejak insiden 28 Nov 2026 10:14 WIB.
- **Retest IDB-BUG-001 s.d. 006 hari ini BLOCKED: 0 Fixed, 0 putusan baru** — keenam bug tetap Open karena halaman login, OTP, detail produk, keranjang, dan /k/ojek tidak bisa dibuka. Statusnya tidak berubah, hanya tidak terverifikasi ulang hari ini.
- **IDB-BB-006 (sisa):** Lupa Password — permintaan reset TIDAK dilakukan hari ini (halaman tidak bisa dibuka); email reset IdBotani tetap TIDAK DITEMUKAN di Gmail — tapi karena tidak ada permintaan baru, ketiadaan ini adalah hal yang diharapkan dan BUKAN bukti baru soal BUG-001; password tidak diubah. Google Login — MASIH PENDING; tidak ada tab pemilih akun Google yang terbuka.
- **IDB-BB-015 (re-check saat login):** tidak bisa dijalankan hari ini (halaman /k/ojek tidak bisa dibuka) — IDB-BUG-006 tetap Open.
- **IDB-BB-008/009:** tetap BLOCKED (tidak ada pesanan uji di situs live).

## Hasil retest per bug

### IDB-BUG-007 Homepage 403 Forbidden — masih reproduksi (re-test pertama)
- **Langkah:** Buka https://idbotani.com/ di browser Chrome tester; cek juga via curl dari VM.
- **Hasil aktual:** Tab menampilkan judul "403 Forbidden" dan teks "403 / Forbidden / Access to this resource on the server is denied!". Tidak ada katalog, pencarian, menu, maupun tombol login/daftar. curl: homepage 403; /produk/detail/wingko-171448 dan /k/ojek 404. Tidak dilakukan reload berulang. Ini retest pertama sejak laporan 28 Nov 10:14 WIB — bug masih reproduksi, situs tetap tidak bisa diakses.
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BUG-007/step-02-homepage-403-2026-11-29.png (Microlink)

### IDB-BUG-001 Kode OTP tidak terkirim — BLOCKED, tetap Open
- **Langkah:** Login ulang sebagai ramanitiak — tidak bisa dilakukan (homepage 403).
- **Hasil aktual:** Tidak ada putusan baru hari ini. Permintaan reset Lupa Password tidak dilakukan; email reset IdBotani tetap tidak ditemukan di Gmail (pencarian "idbotani" hanya undangan GitHub 21 Nov; "in:spam idbotani" tanpa hasil) — diharapkan, karena tidak ada permintaan baru. Status tetap Open.
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-006/execution-notes.md

### IDB-BUG-002 Kode OTP ditampilkan di halaman verifikasi — BLOCKED, tetap Open
- **Langkah:** Buka halaman login/OTP — tidak bisa dilakukan (homepage 403).
- **Hasil aktual:** Tidak ada putusan baru hari ini. Status tetap Open.
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-006/execution-notes.md

### IDB-BUG-003 Kuantitas otomatis naik ke minimal order — BLOCKED, tetap Open
- **Langkah:** Buka detail Wingko, tambah ke keranjang — tidak bisa dilakukan (homepage 403).
- **Hasil aktual:** Tidak ada item ditambahkan; keranjang ditinggalkan kosong/tidak disentuh. Tidak ada putusan baru hari ini. Status tetap Open.
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-007/execution-notes.md

### IDB-BUG-004 Mini-keranjang dan ringkasan tidak refresh — BLOCKED, tetap Open
- **Langkah:** Hapus item tanpa reload — tidak bisa dilakukan (halaman keranjang tidak bisa dibuka).
- **Hasil aktual:** Tidak ada putusan baru hari ini. Status tetap Open.
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-007/execution-notes.md

### IDB-BUG-005 Format harga detail tanpa "Rp" — BLOCKED, tetap Open
- **Langkah:** Buka halaman detail Wingko https://idbotani.com/produk/detail/wingko-171448 — tidak bisa dilakukan (homepage 403; curl 404).
- **Hasil aktual:** Tidak ada putusan baru hari ini. Status tetap Open.
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-005/execution-notes.md

### IDB-BUG-006 Daftar Produk OJEK tidak tampil — BLOCKED, tetap Open (re-check saat login tidak bisa dijalankan)
- **Langkah:** Login sebagai ramanitiak, buka https://idbotani.com/k/ojek — tidak bisa dilakukan (homepage 403; curl 404).
- **Hasil aktual:** Tidak ada putusan baru hari ini. Formulir tidak diisi dan tidak dikirim. Status tetap Open.
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-015/execution-notes.md

## Tes sisa IDB-BB-006

### Lupa Password — tidak ada permintaan baru; email reset tetap tidak ditemukan (diharapkan)
- **Langkah:** Buka Gmail ramanitiak@gmail.com; cari email reset IdBotani di Inbox, Spam, dan All Mail (pencarian "idbotani", "reset password", "in:spam idbotani", "in:anywhere idbotani").
- **Hasil aktual:** TIDAK DITEMUKAN. Pencarian "idbotani" hanya 1 hasil: undangan GitHub dari Fachriz_aiss (21 Nov 2026, repo qa-kelompok-5-idbotani). "reset password" hanya email layanan lain (Soundcore, Discord, dll.). "in:spam idbotani" tanpa hasil; "in:anywhere idbotani" 12 hasil, hanya undangan GitHub terkait IdBotani. Email terbaru di Inbox: wondr "Transaksi berhasil!" 29 Nov 01.34 WIB, lalu wondr "Top-up berhasil!" 28 Nov 22.54 WIB. Karena permintaan reset hari ini TIDAK dilakukan (situs 403), ketiadaan email reset adalah hal yang diharapkan — BUKAN bukti BUG-001 fixed maupun memburuk. Tautan reset tidak diklik, password tidak diubah.
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-006/execution-notes.md

### Google Login — MASIH PENDING (tidak ada tab pemilih akun)
- **Langkah:** Periksa tab pemilih akun Google di jendela browser.
- **Hasil aktual:** Tidak ada tab pemilih akun Google yang terbuka — hanya tab IdBotani (403) dan tab Gmail. Akun Google ramanitiak@gmail.com sendiri aktif (Gmail terbuka sebagai akun tersebut). Uji Google Login tetap pending klik pengguna.
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-006/execution-notes.md

## Cek repo
- **Tanggal cek:** 29 Nov 2026, 08.42 WIB (GitHub API).
- **Hasil:** 20 commit baru sejak cek terakhir (HEAD f08f66b, 28 Nov 09:03 WIB) — HEAD kini 665f170 (28 Nov 16:44 WIB, fabianjsn: "Add test-flows.md (FLOW-01 to FLOW-10) to 04-Test-Cases"). Progres anggota kelompok 28 Nov siang:
  - Fachriz_aiss (6 commit, 09:52–09:56 WIB): Playwright read-only AT-01–AT-08, regression plan, retest checklist 28 Nov, automation run notes (8 gagal karena tunnel VM, bukan situs), draf laporan akhir (09-Final-Report/laporan-akhir-qa-idbotani.md); README jadi 15 PASS / 1 FAIL / 2 BLOCKED.
  - fabianjsn (7 commit, 10:14–14:17 WIB): IDB-BUG-007 homepage 403 Forbidden (baru, Critical/P1) + bukti screenshot; timeline image Week 0–8 + Gantt di README; metode pengetesan (ISO 29119 & 25010); Plan Pengetesan (ISO) di README; test-flows.md FLOW-01–FLOW-10.
  - Ramanitia Khadifa (7 commit, 11:30–13:53 WIB): revert bagian Timeline README (2x, commit 2fbc87c/ffbf52c/23deceb/f7d2428) + Update README.
  - Commit anggota kelompok lain terakhir sebelumnya: Sabilul Hikam, 21 Nov 2026.
- **Catatan:** File baru kelompok (test-flows.md, metode-pengetesan.md, 06-Automation-Testing, 09-Final-Report, IDB-BUG-007) sudah ada di repo; staging lokal hanya dimirror untuk file yang diubah run ini (IDB-BUG-007 + retest 29 Nov).

## Tidak dijalankan (sesuai CSV — BLOCKED)
- **IDB-BB-008 Order** — BLOCKED: perlu approved sandbox and test account (pesanan sungguhan tidak boleh dibuat di situs live).
- **IDB-BB-009 Tracking** — BLOCKED: perlu ada pesanan uji (tergantung 008).

## Catatan bukti
- Screenshot retest IDB-BUG-007 hari ini diambil lewat Microlink (step-02-homepage-403-2026-11-29.png, 2560x1600).
- Halaman yang butuh login (keranjang IDB-BB-007, /k/ojek IDB-BB-015) tidak bisa di-capture jadi PNG lewat Microlink — tidak relevan hari ini karena situs 403; hasil dicatat di execution-notes masing-masing.

## Langkah selanjutnya
1. Tunggu perbaikan IDB-BUG-007 di sisi hosting/server (di luar kendali QA) — retest 001–006 baru bisa jalan lagi setelah homepage kembali normal. Bila 403 berlanjut beberapa hari, sampaikan ke dosen/kelompok sebagai blocker laporan akhir.
2. Tester memilih akun Google di pemilih akun untuk menyelesaikan uji Google Login (IDB-BB-006), atau menyampaikan bila tidak jadi diuji.
3. Retest harian berikutnya (30 Nov): cek dulu apakah homepage sudah pulih; bila sudah, ulangi 7 bug terbuka; bila ada yang Fixed, ubah status di bug report + evidence-index + log dan upload ke repo.

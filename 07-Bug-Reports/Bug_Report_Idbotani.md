# Bug Report — Website IdBotani

- **Tanggal pelaporan:** Rabu, 25 November 2026
- **Pelapor:** RAMA NITTIA KHADIFA — 231011403642 — Functional QA Auth (Kelompok 5)
- **Objek uji:** https://idbotani.com/ (Live Production, Non-Destructive)
- **Lingkungan:** Cloud browser, desktop Chrome, viewport 1920x1080; Chrome di laptop tester (screenshot keranjang IDB-BB-007)
- **Akun uji:** ramanitiak (ID Konsumen 20261125-0950), dibuat 25 Nov 2026 untuk pengujian
- **Catatan:** Semua defect di bawah ini sudah diverifikasi lewat pengujian langsung, bukan asumsi. Pengujian non-destructive: tidak ada pesanan, pembayaran, atau data yang dibuat/dibuat.
- **Retest:** Kamis, 26 November 2026, 08:43–08:49 WIB — kelima bug masih reproduksi (lihat "Retest result" tiap bug). Lupa Password: permintaan reset terkirim ("Permintaan terkirim!, Cek email anda"); kedatangan email reset di Gmail masih menunggu pengecekan. Google Login: pending klik pengguna di pemilih akun Google. Sore harinya, pengujian OJEK (IDB-BB-011–018) menemukan IDB-BUG-006.
- **Retest:** Jumat, 27 November 2026, 08:43–08:49 WIB — keenam bug masih reproduksi (lihat "Retest result" tiap bug). Lupa Password: permintaan reset terkirim lagi 08.47 WIB; email reset TIDAK DITEMUKAN di Gmail per 08.48 WIB (cek ulang 28 Nov). Google Login: masih pending klik pengguna. Re-check IDB-BB-015 saat login: Daftar Produk tetap tidak ada — login bukan penyebab IDB-BUG-006.
- **Retest:** Sabtu, 28 November 2026, 08:43–08:48 WIB — keenam bug masih reproduksi (lihat "Retest result" tiap bug). Lupa Password: email reset yang diminta 27 Nov 08.47 WIB TIDAK DITEMUKAN di Gmail setelah ~24 jam (Inbox/Spam/All Mail dicari; email terbaru wondr 28 Nov 02.25 WIB) — keterlambatan kini tersingkir, mendukung IDB-BUG-001. Google Login: tab pemilih akun dari 27 Nov sudah tertutup; masih pending klik pengguna. Re-check IDB-BB-015 saat login: Daftar Produk tetap tidak ada.
- **Retest:** Minggu, 29 November 2026, 08:43–08:45 WIB — BLOCKED oleh IDB-BUG-007: homepage masih `403 Forbidden` di browser Chrome tester (juga 403 via curl), jadi retest IDB-BUG-001 s.d. 006 tidak bisa dijalankan hari ini — status keenamnya tetap Open tanpa putusan baru. Lupa Password: tidak ada permintaan reset baru (halaman tidak bisa dibuka); email reset IdBotani tetap TIDAK DITEMUKAN di Gmail (pencarian "idbotani" hanya undangan GitHub 21 Nov; email terbaru wondr 29 Nov 01.34 WIB) — tapi karena tidak ada permintaan baru, ketiadaan ini adalah hal yang diharapkan dan bukan bukti baru soal BUG-001. Google Login: masih pending, tidak ada tab pemilih akun terbuka. Re-check IDB-BB-015: tidak bisa dijalankan. Lihat log 29 Nov.
- **Retest:** Senin, 30 November 2026, 08:42–08:50 WIB — BLOCKED oleh IDB-BUG-007: homepage masih `403 Forbidden` di browser Chrome tester (08.44 WIB) dan via curl, jadi retest IDB-BUG-001 s.d. 006 tidak bisa dijalankan hari ini — status keenamnya tetap Open tanpa putusan baru. Lupa Password: tidak ada permintaan reset baru (halaman tidak bisa dibuka); email reset tidak dicek ulang karena tidak ada permintaan baru. Google Login: masih pending, tidak ada tab pemilih akun terbuka. Re-check IDB-BB-015: tidak bisa dijalankan. Lihat log 30 Nov.
- **Retest:** Selasa, 1 Desember 2026, 08:42–08:55 WIB — BLOCKED oleh IDB-BUG-007: homepage masih `403 Forbidden` di browser Chrome tester (08.43 WIB) dan via curl, jadi retest IDB-BUG-001 s.d. 006 tidak bisa dijalankan hari ini — status keenamnya tetap Open tanpa putusan baru. Lupa Password: tidak ada permintaan reset baru (halaman tidak bisa dibuka); email reset tidak dicek ulang karena tidak ada permintaan baru. Google Login: masih pending, tidak ada tab pemilih akun terbuka. Re-check IDB-BB-015: tidak bisa dijalankan. Lihat log 1 Des.
- **Retest:** Selasa, 1 Desember 2026, 21:14–21:17 WIB (sore, sebagai tamu) — situs pulih (homepage 200; BUG-007 Fixed, sudah dikonfirmasi Fabian 17:57 WIB dan terverifikasi ulang sebagai tamu 21:14 WIB). Retest tamu: BUG-003, 004, 005, 006 masih reproduksi, tetap Open. BUG-001, 002, Lupa Password, Google Login tidak ter-retest sore ini (butuh login; percobaan login menunggu email di kartu, tugas berakhir tanpa login). Lihat log 1 Des sore.
- **Retest:** Rabu, 2 Desember 2026, 08:44–08:49 WIB — situs normal (homepage, detail Wingko, /k/ojek, halaman OTP semua HTTP 200). Login sebagai ramanitiak berhasil 2 kali lewat kode yang tampil di halaman OTP: BUG-001, 002 masih reproduksi; BUG-003, 004, 005, 006, 009 masih reproduksi, tetap Open. BUG-008 tetap Open — pemilih akun Google terbuka, tidak ada akun yang dipilih (pending klik pengguna). Lupa Password: permintaan reset dikirim lagi ("Permintaan terkirim!, Cek email anda"); kedatangan email reset di Gmail BELUM TERVERIFIKASI — masuk Gmail terhalang kata sandi Google (tidak ada login tersimpan; tab halaman kata sandi dibiarkan terbuka, menunggu pengguna). Keranjang ditinggalkan kosong. Lihat log 2 Des.
- **Retest:** Kamis, 3 Desember 2026, 08:43–08:45 WIB — situs normal (homepage, detail Wingko, /k/ojek, halaman OTP semua HTTP 200 via curl 08:42 WIB). Login sebagai ramanitiak: BUG-001, 002 masih reproduksi; BUG-003, 004, 005, 006, 009 masih reproduksi, tetap Open. BUG-008 tetap Open — pemilih akun Google terbuka normal, tidak ada akun yang dipilih (pending klik pengguna). Lupa Password: permintaan reset dikirim lagi ("Permintaan terkirim!, Cek email anda"); kedatangan email reset di Gmail BELUM TERVERIFIKASI — masuk Gmail terhalang kata sandi Google (tab halaman kata sandi dibiarkan terbuka sejak 2 Des, menunggu pengguna). Keranjang ditinggalkan kosong, sesi diakhiri logout. Repo: Fabian menambahkan IDB-BUG-010 + IDB-BB-019 (Data Bank) pada 2 Des 2026, HEAD terbaru 7f31b23. Lihat log 3 Des.
- **Retest:** Jumat, 4 Desember 2026, 08:43–08:48 WIB — situs normal (homepage, detail Wingko, /k/ojek, halaman OTP semua HTTP 200 via curl 08:42 WIB). Login sebagai ramanitiak: BUG-001, 002 masih reproduksi; BUG-003, 004, 005, 006, 009 masih reproduksi, tetap Open. BUG-008 tetap Open — pemilih akun Google terbuka normal, tidak ada akun yang dipilih (pending klik pengguna). Lupa Password: permintaan reset dikirim lagi ("Permintaan terkirim!, Cek email anda"); kedatangan email reset di Gmail BELUM TERVERIFIKASI — masuk Gmail terhalang kata sandi Google (tab halaman kata sandi dibiarkan terbuka sejak 2 Des, menunggu pengguna). Keranjang ditinggalkan kosong, sesi diakhiri logout. Repo: TIDAK ADA commit baru sejak upload retest 3 Des; HEAD masih dd7e89b. Lihat log 4 Des.
- **Retest:** Sabtu, 5 Desember 2026, 08:45–08:52 WIB — situs normal (homepage, detail Wingko, /k/ojek, halaman OTP semua HTTP 200 via curl 08:42 WIB). Login sebagai ramanitiak: BUG-001, 002 masih reproduksi; BUG-003, 004, 005, 006, 009 masih reproduksi, tetap Open. BUG-008 tetap Open — pemilih akun Google terbuka normal, tidak ada akun yang dipilih (pending klik pengguna). Lupa Password: permintaan reset dikirim lagi ("Permintaan terkirim!, Cek email anda"); kedatangan email reset di Gmail BELUM TERVERIFIKASI — masuk Gmail terhalang kata sandi Google (tab halaman kata sandi dibiarkan terbuka sejak 2 Des, menunggu pengguna). Keranjang ditinggalkan kosong, sesi diakhiri logout. Repo: ADA commit baru anggota kelompok sejak upload retest 4 Des — Fachriz (README + final report + konfirmasi kode live BUG-006) dan Sabiilul (PR #2 wawancara, #3 lead-report, #4 align status 4 Des); HEAD terbaru 46c77ee. Lihat log 5 Des.
- **Retest:** Minggu, 6 Desember 2026, 08:42–08:47 WIB — situs normal (homepage, detail Wingko, /k/ojek, halaman login semua HTTP 200 via curl 08:42 WIB). Login sebagai ramanitiak: BUG-001, 002 masih reproduksi; BUG-003, 005, 006, 009 masih reproduksi, tetap Open. BUG-004 masih reproduksi dengan nuansa baru: ringkasan membersihkan diri setelah jeda ~5 detik tanpa reload, tetapi panel samping tersembunyi di DOM masih memuat Wingko sampai reload — refresh tertunda, bukan Fixed. BUG-008 tetap Open — pemilih akun Google terbuka normal, tidak ada akun yang dipilih (pending klik pengguna). Lupa Password: permintaan reset dikirim lagi ("Permintaan terkirim!, Cek email anda"); kedatangan email reset di Gmail BELUM TERVERIFIKASI — masuk Gmail terhalang kata sandi Google (tab halaman kata sandi dibiarkan terbuka sejak 2 Des, menunggu pengguna). Keranjang ditinggalkan kosong, sesi diakhiri logout. Observasi baru: lencana keranjang header menampilkan "0" saat keranjang berisi 10 item (berbeda dari 5 Des: "1") — perlu konfirmasi. Repo: TIDAK ADA commit baru sejak upload retest 5 Des; HEAD masih ea5e0ce. Lihat log 6 Des.
- **Retest:** Senin, 7 Desember 2026, 08:43–08:52 WIB — situs normal (homepage, detail Wingko, /k/ojek, halaman login semua HTTP 200 via curl 08:42 WIB). Login sebagai ramanitiak (percobaan pertama terblokir karena tidak ada login tersimpan untuk idbotani.com; diulang dengan email uji, alur OTP tanpa kata sandi, berhasil ke /main): BUG-001, 002 masih reproduksi; BUG-003, 005, 006, 009 masih reproduksi, tetap Open. BUG-004 masih reproduksi (pola sama seperti 6 Des: ringkasan hilang sendiri setelah jeda ~8 detik, panel samping masih memuat Wingko sampai reload — refresh tertunda, bukan Fixed). BUG-008 tetap Open — pemilih akun Google terbuka normal (diuji 2 kali), tidak ada akun yang dipilih (pending klik pengguna). Lupa Password: permintaan reset dikirim lagi ("Permintaan terkirim!, Cek email anda"); kedatangan email reset di Gmail BELUM TERVERIFIKASI — masuk Gmail terhalang kata sandi Google (tab halaman kata sandi dibiarkan terbuka sejak 2 Des, menunggu pengguna). Keranjang ditinggalkan kosong, sesi diakhiri logout. Observasi lencana TERKONFIRMASI: lencana keranjang menampilkan "1" saat berisi 10 item (lonceng "0") — sama seperti 5 Des; observasi "0" pada 6 Des kemungkinan salah baca lencana lonceng, ditutup. Repo: TIDAK ADA commit baru sejak upload retest 6 Des; HEAD masih 38503be. Lihat log 7 Des.
- **Retest:** Selasa, 8 Desember 2026, 08:43–08:47 WIB — situs normal (homepage, detail Wingko, /k/ojek, halaman login semua HTTP 200 via curl 08:42 WIB). Login sebagai ramanitiak: BUG-001, 002 masih reproduksi (hanya teks kecil "Kode token yang kami kirimkan ke WA anda." di bawah judul halaman Token, tanpa banner pengiriman; keenam kotak kode tetap terisi otomatis); BUG-003, 005, 006, 009 masih reproduksi, tetap Open. BUG-004 masih reproduksi (pola sama: ringkasan hilang sendiri setelah jeda — hari ini paling lambat 15 detik, jeda persis tidak terukur; mini-keranjang dropdown menampilkan "Wah keranjang belanjaanmu kosong!" dengan benar; status panel samping tidak dilaporkan hari ini). BUG-008 tetap Open — pemilih akun Google terbuka normal (menampilkan ramanitiak@gmail.com dan okinguppy@gmail.com, keduanya "Signed out"), tidak ada akun yang dipilih (pending klik pengguna). Lupa Password: permintaan reset dikirim lagi ("Permintaan terkirim!, Cek email anda"); kedatangan email reset di Gmail BELUM TERVERIFIKASI — masuk Gmail terhalang kata sandi Google (tab halaman kata sandi dibiarkan terbuka sejak 2 Des, menunggu pengguna). Keranjang ditinggalkan kosong, sesi diakhiri logout. Observasi kecil: gambar slider beranda sempat abu-abu saat pertama dimuat, lalu tampil setelah halaman selesai dimuat. Repo: TIDAK ADA commit baru sejak upload retest 7 Des; HEAD masih 7e4add2. Lihat log 8 Des.
- **Retest:** Jumat, 4 Desember 2026, 11.06 WIB — inspeksi kode live `/k/ojek` (HTTP 200, 199.545 byte, dicek ulang setelah cek 3 Des 11.08 WIB): dropdown `#kurirJenis` tetap hanya berisi `Pilih jenis kurir`, `Instant` (value 1), `Regular` (value 2); tidak ada opsi Delivery/Belanja. Fungsi `isDeliveryBelanjaType()` tidak pernah bisa true, jadi `#kurirProdukWrap` (Daftar Produk) tidak pernah bisa tampil. IDB-BUG-006 tetap Open — kini terkonfirmasi sebagai defect (jenis layanan pemicu hilang dari formulir), bukan precondition test case yang kurang. Test case tetap 15 PASS / 1 FAIL / 2 BLOCKED dari 18; bug: 9 Open (IDB-BUG-001–006, 008–010), 1 Fixed (IDB-BUG-007).

## Ringkasan

| Bug ID | Judul | Severity | Priority | Test Case | Status |
|---|---|---|---|---|---|
| IDB-BUG-001 | Kode OTP tidak terkirim ke WhatsApp maupun email | High | P1 | IDB-BB-006 | Open |
| IDB-BUG-002 | Kode OTP ditampilkan langsung di halaman verifikasi | High | P1 | IDB-BB-006 | Open |
| IDB-BUG-003 | Kuantitas otomatis naik ke minimal order tanpa pemberitahuan | Low | P3 | IDB-BB-007 | Open |
| IDB-BUG-004 | Mini-keranjang dan ringkasan tidak refresh setelah item dihapus | Low | P3 | IDB-BB-007 | Open |
| IDB-BUG-005 | Format harga di detail produk tanpa awalan "Rp" | Low | P4 | IDB-BB-005 | Open |
| IDB-BUG-006 | Daftar Produk OJEK tidak tampil untuk tamu | Low | P3 | IDB-BB-015 | Open |
| IDB-BUG-007 | Homepage mengembalikan 403 Forbidden, situs tidak bisa diakses | Critical | P1 | Smoke test | Fixed |
| IDB-BUG-008 | Daftar/masuk via SSO Google gagal di callback ("Referral google_login Tidak ditemukan") | High | P2 | IDB-BB-006 | Open |
| IDB-BUG-009 | Login dengan akun belum terdaftar: notifikasi "Gagal! Akun tidak ditemukan didatabase!" | Medium | P3 | IDB-BB-006 | Open |
| IDB-BUG-010 | Data Bank bisa disimpan tanpa nomor rekening dan atas nama | High | P2 | IDB-BB-019 | Open |

> IDB-BUG-007 dilaporkan terpisah di `07-Bug-Reports/IDB-BUG-007-homepage-403-forbidden.md` (pelapor raouy, 28 Nov 2026 10:14 WIB); retest 29 Nov 2026: masih reproduksi; retest 30 Nov 2026: masih reproduksi (hari ke-3); retest 1 Des 2026 pagi: masih reproduksi (hari ke-4); retest 1 Des 2026 sore (17.57–17.58 WIB via curl, ~18.00–18.03 WIB di browser): homepage PULIH, HTTP 200, beranda tampil normal — status diubah ke Fixed, Issue #1 ditutup kembali dengan komentar retest.
>
> IDB-BUG-008 dan IDB-BUG-009 dilaporkan terpisah di `07-Bug-Reports/IDB-BUG-008-google-sso-callback-gagal.md` dan `07-Bug-Reports/IDB-BUG-009-login-akun-tidak-ditemukan.md` (pelapor raouy, 1 Des 2026 ~18:00 WIB, pengujian login setelah situs pulih dari 403).
>
> IDB-BUG-010 dilaporkan terpisah di `07-Bug-Reports/IDB-BUG-010-data-bank-tanpa-validasi-field-wajib.md` (pelapor raouy, 2 Des 2026 ~23:47 WIB). Terkait IDB-BB-019, test case baru yang **belum terdaftar di `04-Test-Cases/test-cases.csv`**; BUG-010 belum diretest per 4 Des 2026.

---

## IDB-BUG-001 — Kode OTP tidak terkirim ke WhatsApp maupun email

- **Bug ID:** IDB-BUG-001
- **Title:** Kode OTP tidak terkirim ke WhatsApp maupun email
- **Related Test Case ID:** IDB-BB-006
- **Environment / browser / device:** https://idbotani.com/ (live), Cloud browser, desktop Chrome, viewport 1920x1080
- **Precondition:** Akun baru terdaftar (ramanitiak, email ramanitiak@gmail.com, No. WA terdaftar); halaman verifikasi OTP terbuka
- **Steps to reproduce:**
  1. Daftar akun baru lewat tab Daftar (email + No. WA), klik "Mendaftar".
  2. Halaman OTP tampil dengan pesan kode dikirim ke WA dan email.
  3. Periksa WhatsApp dan Gmail (Inbox, Spam, All Mail).
  4. Klik "klik disini" untuk kirim ulang, lalu periksa lagi.
- **Expected result:** Kode OTP 6 digit sampai ke WA dan/atau email dalam waktu wajar.
- **Actual result:** Kode tidak pernah sampai — tidak ada di WhatsApp, tidak ada di Gmail (Inbox, Spam, dan All Mail sudah diperiksa), bahkan setelah kirim ulang. Pengguna biasa tidak bisa menyelesaikan verifikasi/login lewat jalur normal.
- **Severity:** High
- **Priority:** P1
- **Evidence path:** `05-Manual-Testing/testing-evidence/IDB-BB-006/execution-notes.md`
- **Reporter / date:** RAMA NITTIA KHADIFA / 25 Nov 2026
- **Status:** Open
- **Retest result:** 26 Nov 2026, 08:45 WIB — OTP diminta lagi saat login ulang sebagai ramanitiak; kode tetap tampil di halaman OTP (IDB-BUG-002 masih ada), jadi pengiriman ke WA/email tidak terverifikasi ulang dari sisi situs. Kedatangan email reset/Lupa Password di Gmail masih menunggu pengecekan. Status tetap Open.
- **Retest result:** 27 Nov 2026, 08.44 WIB — OTP diminta lagi; kode tetap tampil di halaman OTP. Email reset Lupa Password (diminta 08.47 WIB) tidak ditemukan di Gmail per 08.48 WIB (Inbox/Spam/All Mail dicari) — jeda baru ~1 menit, cek ulang 28 Nov. Status tetap Open.
- **Retest result:** 28 Nov 2026, 08.44 WIB — OTP diminta lagi; kode tetap tampil di halaman OTP. Email reset Lupa Password yang diminta 27 Nov 08.47 WIB TIDAK DITEMUKAN di Gmail setelah ~24 jam (Inbox/Spam/All Mail dicari; email terbaru di Inbox wondr 28 Nov 02.25 WIB; Kredivo 27 Nov 08.40 WIB — 7 menit sebelum permintaan reset — juga tidak ada email IdBotani di antaranya) — keterlambatan kini tersingkir, pengiriman email situs bermasalah. Status tetap Open.
- **Retest result:** 29 Nov 2026, 08.43–08.45 WIB — BLOCKED oleh IDB-BUG-007 (homepage 403): login dan halaman OTP tidak bisa dibuka, jadi tidak ada putusan baru hari ini. Permintaan reset Lupa Password tidak dilakukan; email reset IdBotani tetap tidak ditemukan di Gmail (pencarian "idbotani" hanya undangan GitHub 21 Nov) — ketiadaan ini diharapkan karena tidak ada permintaan baru, bukan bukti baru. Status tetap Open.
- **Retest result:** 30 Nov 2026, 08.42–08.50 WIB — BLOCKED oleh IDB-BUG-007 (homepage 403): login dan halaman OTP tidak bisa dibuka, tidak ada putusan baru hari ini. Permintaan reset Lupa Password tidak dilakukan; email reset tidak dicek ulang karena tidak ada permintaan baru. Status tetap Open.
- **Retest result:** 1 Des 2026, 08.42–08.55 WIB — BLOCKED oleh IDB-BUG-007 (homepage 403): login dan halaman OTP tidak bisa dibuka, tidak ada putusan baru hari ini. Permintaan reset Lupa Password tidak dilakukan; email reset tidak dicek ulang karena tidak ada permintaan baru. Status tetap Open.
- **Retest result:** 2 Des 2026, 08.45 dan 08.48 WIB — login ulang sebagai ramanitiak 2 kali; tidak ada pemberitahuan pengiriman kode ke WA/email; halaman token menampilkan sendiri kodenya dan login hanya berhasil lewat kode di halaman itu (ke /main). Lupa Password: permintaan reset dikirim lagi ("Permintaan terkirim!, Cek email anda"); kedatangan email reset di Gmail BELUM TERVERIFIKASI — masuk Gmail terhalang kata sandi Google ramanitiak@gmail.com (tidak ada login tersimpan; tab halaman kata sandi dibiarkan terbuka). Status tetap Open.
- **Retest result:** 3 Des 2026, 08.43–08.44 WIB — login ulang sebagai ramanitiak; tidak ada pemberitahuan pengiriman kode ke WA/email; halaman langsung menampilkan formulir Token; login hanya berhasil lewat kode yang tampil di halaman itu (ke /main). Lupa Password: permintaan reset dikirim lagi ("Permintaan terkirim!, Cek email anda"); kedatangan email reset di Gmail BELUM TERVERIFIKASI — masuk Gmail terhalang kata sandi Google (tab halaman kata sandi dibiarkan terbuka sejak 2 Des). Status tetap Open.
- **Retest result:** 4 Des 2026, 08.43–08.48 WIB — login ulang sebagai ramanitiak; tidak ada pemberitahuan pengiriman kode ke WA/email; halaman langsung menampilkan formulir Token ("Masukkan Token anda. Belum menerima kode token? Kirimkan Ulang"); login hanya berhasil lewat kode yang tampil di halaman itu (ke /main). Lupa Password: permintaan reset dikirim lagi ("Permintaan terkirim!, Cek email anda"); kedatangan email reset di Gmail BELUM TERVERIFIKASI — masuk Gmail terhalang kata sandi Google (tab halaman kata sandi dibiarkan terbuka sejak 2 Des). Status tetap Open.
- **Retest result:** 5 Des 2026, 08.45–08.52 WIB — login ulang sebagai ramanitiak; tidak ada pemberitahuan pengiriman kode ke WA/email; halaman langsung menampilkan formulir Token; login hanya berhasil lewat kode yang tampil di halaman itu (ke /main, sapaan "Hi, ramanitiak"). Lupa Password: permintaan reset dikirim lagi ("Permintaan terkirim!, Cek email anda"); kedatangan email reset di Gmail BELUM TERVERIFIKASI — masuk Gmail terhalang kata sandi Google (tab halaman kata sandi dibiarkan terbuka sejak 2 Des). Status tetap Open.
- **Retest result:** 6 Des 2026, 08.43 WIB — login ulang sebagai ramanitiak; tidak ada pemberitahuan pengiriman kode ke WA/email; halaman Token hanya menampilkan "Masukkan Token anda. Belum menerima kode token? Kirimkan Ulang"; login hanya berhasil lewat kode yang tampil di halaman itu (ke /main). Lupa Password: permintaan reset dikirim lagi ("Permintaan terkirim!, Cek email anda"); kedatangan email reset di Gmail BELUM TERVERIFIKASI — masuk Gmail terhalang kata sandi Google (tab halaman kata sandi dibiarkan terbuka sejak 2 Des). Status tetap Open.
- **Retest result:** 7 Des 2026, 08.47 WIB — login ulang sebagai ramanitiak (percobaan pertama terblokir karena tidak ada login tersimpan untuk idbotani.com; diulang dengan memasukkan email uji — alur situs setelah email langsung ke halaman Token/OTP, tanpa kolom kata sandi — berhasil ke /main); tidak ada pemberitahuan pengiriman kode ke WA/email; halaman Token hanya menampilkan "Masukkan Token anda. Belum menerima kode token? Kirimkan Ulang"; login hanya berhasil lewat kode yang tampil di halaman itu (ke /main). Lupa Password: permintaan reset dikirim lagi ("Permintaan terkirim!, Cek email anda"); kedatangan email reset di Gmail BELUM TERVERIFIKASI — masuk Gmail terhalang kata sandi Google (tab halaman kata sandi dibiarkan terbuka sejak 2 Des). Status tetap Open.
- **Retest result:** 8 Des 2026, 08.43 WIB — login ulang sebagai ramanitiak; tidak ada banner/notifikasi pengiriman kode yang jelas — hanya teks kecil di bawah judul halaman Token: "Kode token yang kami kirimkan ke WA anda." (tanpa menyebut email, tanpa status pengiriman); login hanya berhasil lewat kode yang tampil di halaman itu (ke /main). Lupa Password: permintaan reset dikirim lagi ("Permintaan terkirim!, Cek email anda"); kedatangan email reset di Gmail BELUM TERVERIFIKASI — masuk Gmail terhalang kata sandi Google (tab halaman kata sandi dibiarkan terbuka sejak 2 Des, menunggu pengguna). Status tetap Open.

---

## IDB-BUG-002 — Kode OTP ditampilkan langsung di halaman verifikasi

- **Bug ID:** IDB-BUG-002
- **Title:** Kode OTP ditampilkan langsung di halaman verifikasi
- **Related Test Case ID:** IDB-BB-006
- **Environment / browser / device:** https://idbotani.com/ (live), Cloud browser, desktop Chrome, viewport 1920x1080
- **Precondition:** Halaman verifikasi OTP terbuka setelah daftar/login
- **Steps to reproduce:**
  1. Minta kode OTP (daftar atau login).
  2. Perhatikan keenam kotak "Two Factor Code" di halaman https://idbotani.com/members/otp.
  3. Klik "Verifikasi" tanpa memasukkan kode dari WA/email.
- **Expected result:** Kode hanya dikirim lewat channel resmi (WA/email); kolom form kosong sampai pengguna memasukkan kode yang diterimanya.
- **Actual result:** Keenam kotak sudah terisi kode 6 digit yang benar oleh halaman itu sendiri; verifikasi berhasil ("SUKSES - Two Factor Verification") tanpa kode dari channel resmi. Kode berubah setelah kirim ulang — yang tampil memang kode aktif. Ini meniadakan fungsi verifikasi dua faktor.
- **Severity:** High
- **Priority:** P1
- **Evidence path:** `05-Manual-Testing/testing-evidence/IDB-BB-006/execution-notes.md`
- **Reporter / date:** RAMA NITTIA KHADIFA / 25 Nov 2026
- **Status:** Open
- **Retest result:** 26 Nov 2026, 08:45 WIB — keenam kotak kode tetap terisi otomatis oleh halaman saat pertama tampil; verifikasi berhasil tanpa kode dari channel resmi. Status tetap Open.
- **Retest result:** 27 Nov 2026, 08.44 WIB — keenam kotak kode tetap terisi otomatis ("Two Factor Code"); klik "Proses Token" → verifikasi berhasil, login selesai ke /main. Status tetap Open.
- **Retest result:** 28 Nov 2026, 08.44–08.45 WIB — keenam kotak kode tetap terisi otomatis oleh halaman saat pertama tampil; klik "Proses Token" → verifikasi berhasil, login selesai ke /main. Status tetap Open.
- **Retest result:** 29 Nov 2026, 08.43–08.45 WIB — BLOCKED oleh IDB-BUG-007 (homepage 403): halaman login/OTP tidak bisa dibuka, tidak ada putusan baru hari ini. Status tetap Open.
- **Retest result:** 30 Nov 2026, 08.42–08.50 WIB — BLOCKED oleh IDB-BUG-007 (homepage 403): halaman login/OTP tidak bisa dibuka, tidak ada putusan baru hari ini. Status tetap Open.
- **Retest result:** 1 Des 2026, 08.42–08.55 WIB — BLOCKED oleh IDB-BUG-007 (homepage 403): halaman login/OTP tidak bisa dibuka, tidak ada putusan baru hari ini. Status tetap Open.
- **Retest result:** 2 Des 2026, 08.45 dan 08.48 WIB — pada kedua halaman token, keenam kotak "Two Factor Code" sudah terisi otomatis oleh halaman; klik "Proses Token" → verifikasi berhasil memakai kode yang tampil di halaman itu, login selesai ke /main. Status tetap Open. Catatan: halaman token OTP beralamat di https://idbotani.com/auth/login (bukan /members/otp seperti dicatat sebelumnya).
- **Retest result:** 3 Des 2026, 08.43–08.44 WIB — keenam kotak "Two Factor Code" sudah terisi otomatis oleh halaman; klik "Proses Token" → verifikasi berhasil memakai kode yang tampil di halaman itu, login selesai ke /main. Status tetap Open.
- **Retest result:** 4 Des 2026, 08.43–08.48 WIB — keenam kotak "Two Factor Code" sudah terisi otomatis oleh halaman; klik "Proses Token" → verifikasi berhasil memakai kode yang tampil di halaman itu, login selesai ke /main. Status tetap Open.
- **Retest result:** 5 Des 2026, 08.45–08.52 WIB — keenam kotak "Two Factor Code" sudah terisi otomatis oleh halaman saat pertama tampil; klik "Proses Token" → verifikasi berhasil memakai kode yang tampil di halaman itu, login selesai ke /main. Status tetap Open. Catatan: laporan tugas browser sempat memberi verdict "FIXED" untuk bug ini — DITOLAK, karena pengamatan yang dilaporkan sendiri (kotak sudah terisi otomatis sebelum klik apa pun) justru adalah defect-nya.
- **Retest result:** 6 Des 2026, 08.43 WIB — keenam kotak "Two Factor Code" sudah terisi otomatis oleh halaman saat pertama tampil; klik "Proses Token" → verifikasi berhasil memakai kode yang tampil di halaman itu, login selesai ke /main. Perilaku yang diharapkan (kolom form kosong) tidak terjadi — bukan Fixed. Status tetap Open.
- **Retest result:** 7 Des 2026, 08.47 WIB — keenam kotak "Two Factor Code" sudah terisi otomatis oleh halaman saat pertama tampil; klik "Proses Token" → verifikasi berhasil memakai kode yang tampil di halaman itu, login selesai ke /main. Perilaku yang diharapkan (kolom form kosong) tidak terjadi — bukan Fixed. Status tetap Open.
- **Retest result:** 8 Des 2026, 08.43 WIB — pada kedua kali login (login awal dan login ulang setelah tes BUG-009), keenam kotak "Two Factor Code" sudah terisi otomatis oleh halaman saat pertama tampil (sebelum ada interaksi); klik "Proses Token" → verifikasi berhasil memakai kode yang tampil di halaman itu, login selesai ke /main. Perilaku yang diharapkan (kolom form kosong) tidak terjadi — bukan Fixed. Status tetap Open.

---

## IDB-BUG-003 — Kuantitas otomatis naik ke minimal order tanpa pemberitahuan

- **Bug ID:** IDB-BUG-003
- **Title:** Kuantitas otomatis naik ke minimal order tanpa pemberitahuan
- **Related Test Case ID:** IDB-BB-007
- **Environment / browser / device:** https://idbotani.com/ (live), Cloud browser, desktop Chrome, viewport 1920x1080; login sebagai ramanitiak
- **Precondition:** Keranjang kosong; halaman detail Wingko (Minimal Order 10 Pc, Stok 10 Pc)
- **Steps to reproduce:**
  1. Buka halaman detail Wingko https://idbotani.com/produk/detail/wingko-171448.
  2. Kuantitas awal 1, klik tombol "+ Keranjang".
  3. Buka halaman keranjang https://idbotani.com/produk/keranjang.
- **Expected result:** Pengguna diberi tahu bahwa minimal order 10 Pc (atau kuantitas tetap 1 dengan pesan yang jelas).
- **Actual result:** Popup "Berhasil Ditambahkan"; keranjang berisi Qty. 10 x Rp 3.500, Subtotal Rp 35.000, Total Rp 35.000 — tanpa pemberitahuan apa pun saat menambah.
- **Severity:** Low
- **Priority:** P3
- **Evidence path:** `05-Manual-Testing/testing-evidence/IDB-BB-007/step-01-keranjang-wingko.png`, `05-Manual-Testing/testing-evidence/IDB-BB-007/execution-notes.md`
- **Reporter / date:** RAMA NITTIA KHADIFA / 25 Nov 2026
- **Status:** Open
- **Retest result:** 26 Nov 2026, 08:46 WIB — tambah Wingko qty 1 → keranjang tercatat Qty 10, Subtotal/Total Rp 35.000, tanpa pemberitahuan minimal order. Status tetap Open.
- **Retest result:** 27 Nov 2026, 08.44–08.45 WIB — keranjang awal kosong; tambah qty 1 → keranjang Qty 10, Subtotal Rp 35.000, Total 35.000, tanpa pemberitahuan (bukti step-02-retest-keranjang-2026-11-27.png). Status tetap Open.
- **Retest result:** 28 Nov 2026, 08.46 WIB — keranjang awal kosong; tambah qty 1 → popup "Berhasil Ditambahkan" tanpa pemberitahuan; keranjang Qty 10, Subtotal Rp 35.000, Total Rp 35.000. Status tetap Open.
- **Retest result:** 29 Nov 2026, 08.43–08.45 WIB — BLOCKED oleh IDB-BUG-007 (homepage 403): halaman detail/keranjang tidak bisa dibuka, tidak ada item ditambahkan, tidak ada putusan baru hari ini. Keranjang ditinggalkan kosong/tidak disentuh. Status tetap Open.
- **Retest result:** 30 Nov 2026, 08.42–08.50 WIB — BLOCKED oleh IDB-BUG-007 (homepage 403): halaman detail/keranjang tidak bisa dibuka, tidak ada item ditambahkan, tidak ada putusan baru hari ini. Keranjang ditinggalkan kosong/tidak disentuh. Status tetap Open.
- **Retest result:** 1 Des 2026, 08.42–08.55 WIB — BLOCKED oleh IDB-BUG-007 (homepage 403): halaman detail/keranjang tidak bisa dibuka, tidak ada item ditambahkan, tidak ada putusan baru hari ini. Keranjang ditinggalkan kosong/tidak disentuh. Status tetap Open.
- **Retest result:** 1 Des 2026, 21:14–21:17 WIB (sore, sebagai tamu) — masih reproduksi: Wingko ditambah dengan Quantity 1, di keranjang menjadi "Qty. 10 x Rp 3.500", Subtotal/Total Rp 35.000; modal hanya "Berhasil Ditambahkan" tanpa pemberitahuan kenaikan jumlah. Terjadi pada 3 pengulangan. Produk mencantumkan "Minimal Order 10 Pc" dan "Stok 10 Pc". Keranjang dikembalikan kosong. Bukti: step-02-retest-keranjang-qty-2026-12-01.png. Status tetap Open.
- **Retest result:** 2 Des 2026, 08.46–08.48 WIB (saat login) — masih reproduksi: tambah Wingko qty 1 → keranjang "Qty. 10 x Rp 3.500", Subtotal Rp 35.000, Total 35.000, tanpa pemberitahuan. Keranjang dikembalikan kosong. Bukti PNG tidak ada (halaman keranjang butuh login; tugas browser tidak dapat menyimpan tangkapan layar sebagai file) — hasil dicatat di execution-notes IDB-BB-007. Status tetap Open.
- **Retest result:** 3 Des 2026, 08.44 WIB (saat login) — masih reproduksi: tambah Wingko qty 1 → modal "Berhasil Ditambahkan", mini-keranjang "Qty.10 x3,500"; keranjang "Qty. 10 x Rp 3.500", Subtotal Rp 35.000, Total 35.000 (tanpa "Rp" pada angka Total), tanpa pemberitahuan. Keranjang dikembalikan kosong. Bukti PNG tidak ada (alasan sama) — hasil dicatat di execution-notes IDB-BB-007. Status tetap Open.
- **Retest result:** 4 Des 2026, 08.44–08.48 WIB (saat login) — masih reproduksi: tambah Wingko qty 1 → modal "Berhasil Ditambahkan", badge keranjang 1; keranjang "Qty. 10 x Rp 3.500", Subtotal Rp 35.000, Total 35.000, tanpa pemberitahuan. Keranjang dikembalikan kosong. Bukti PNG tidak ada (alasan sama) — hasil dicatat di execution-notes IDB-BB-007. Status tetap Open.
- **Retest result:** 5 Des 2026, 08.45–08.52 WIB (saat login) — masih reproduksi: tambah Wingko qty 1 → modal "Berhasil Ditambahkan", badge keranjang 1; keranjang "Qty. 10 x Rp 3.500", Subtotal Rp 35.000, Total 35.000, tanpa pemberitahuan. Keranjang dikembalikan kosong. Bukti PNG tidak ada (halaman keranjang butuh login; tugas browser tidak dapat menyimpan tangkapan layar sebagai file) — hasil dicatat di execution-notes IDB-BB-007. Status tetap Open.
- **Retest result:** 6 Des 2026, 08.43–08.44 WIB (saat login) — masih reproduksi: tambah Wingko qty 1 → modal "Berhasil Ditambahkan" / "Produk telah ditambahkan ke keranjang" tanpa pemberitahuan; keranjang "Qty. 10 x Rp 3.500", Subtotal Rp 35.000, Total "35.000". Keranjang dikembalikan kosong. Bukti PNG tidak ada (alasan sama) — hasil dicatat di execution-notes IDB-BB-007. Status tetap Open.
- **Retest result:** 7 Des 2026, 08.47–08.48 WIB (saat login) — masih reproduksi: tambah Wingko qty 1 → modal "Berhasil Ditambahkan" (Wingko, "Qty.10 x3,500") tanpa pemberitahuan; keranjang "Qty 10", "x Rp 3.500", Subtotal Rp 35.000, Total "35.000", Berat "1 Kg", Status Order "Pending". Keranjang dikembalikan kosong. Bukti PNG tidak ada (alasan sama) — hasil dicatat di execution-notes IDB-BB-007. Status tetap Open.
- **Retest result:** 8 Des 2026, 08.44 WIB (saat login) — masih reproduksi: tambah Wingko qty 1 → modal "Berhasil Ditambahkan" (Wingko, "Harga : Rp 3.500", "Qty : 1 Pcs") tanpa pemberitahuan; keranjang "Qty 10", "x Rp 3.500", Subtotal Rp 35.000, Total "35.000". Keranjang dikembalikan kosong. Bukti PNG tidak ada (alasan sama) — hasil dicatat di execution-notes IDB-BB-007. Status tetap Open.

---

## IDB-BUG-004 — Mini-keranjang dan ringkasan tidak refresh setelah item dihapus

- **Bug ID:** IDB-BUG-004
- **Title:** Mini-keranjang dan ringkasan tidak refresh setelah item dihapus
- **Related Test Case ID:** IDB-BB-007
- **Environment / browser / device:** https://idbotani.com/ (live), Cloud browser, desktop Chrome, viewport 1920x1080; login sebagai ramanitiak
- **Precondition:** Keranjang berisi Wingko (Qty. 10, Total Rp 35.000)
- **Steps to reproduce:**
  1. Buka halaman keranjang https://idbotani.com/produk/keranjang.
  2. Hapus Wingko lewat tombol X pada item.
  3. Perhatikan panel mini-keranjang dan kotak ringkasan tanpa memuat ulang halaman.
- **Expected result:** Semua bagian halaman langsung menunjukkan keranjang kosong.
- **Actual result:** Area utama menampilkan "Maaf, Keranjang belanja anda saat ini masih kosong,..." dan badge keranjang kembali 0, tetapi panel mini-keranjang dan kotak ringkasan masih menampilkan Wingko dan total Rp 35.000 sampai halaman dimuat ulang.
- **Severity:** Low
- **Priority:** P3
- **Evidence path:** `05-Manual-Testing/testing-evidence/IDB-BB-007/execution-notes.md`
- **Reporter / date:** RAMA NITTIA KHADIFA / 25 Nov 2026
- **Status:** Open
- **Retest result:** 26 Nov 2026, 08:47 WIB — setelah hapus tanpa reload, ringkasan tetap Subtotal/Total Rp 35.000 + tombol 'Lanjut ke Pembayaran'; panel mini-keranjang masih menampilkan Wingko; setelah reload keranjang kosong. Status tetap Open.
- **Retest result:** 27 Nov 2026, 08.45 WIB — setelah hapus tanpa reload, ringkasan tetap Subtotal/Total Rp 35.000 + tombol 'Lanjut ke Pembayaran'; daftar halaman masih memuat entri Wingko kedaluwarsa; setelah reload keranjang kosong. Status tetap Open.
- **Retest result:** 28 Nov 2026, 08.46–08.47 WIB — setelah hapus tanpa reload, daftar keranjang, ringkasan (Subtotal/Total Rp 35.000 + tombol 'Lanjut ke Pembayaran'), panel mini-keranjang, dan badge 1 masih menampilkan item; sesaat kemudian area utama kosong dan badge 0, tetapi panel mini-keranjang MASIH menampilkan Wingko Qty.10 x3,500; setelah reload keranjang kosong di semua tempat. Status tetap Open.
- **Retest result:** 29 Nov 2026, 08.43–08.45 WIB — BLOCKED oleh IDB-BUG-007 (homepage 403): halaman keranjang tidak bisa dibuka, tidak ada putusan baru hari ini. Status tetap Open.
- **Retest result:** 30 Nov 2026, 08.42–08.50 WIB — BLOCKED oleh IDB-BUG-007 (homepage 403): halaman keranjang tidak bisa dibuka, tidak ada putusan baru hari ini. Status tetap Open.
- **Retest result:** 1 Des 2026, 08.42–08.55 WIB — BLOCKED oleh IDB-BUG-007 (homepage 403): halaman keranjang tidak bisa dibuka, tidak ada putusan baru hari ini. Status tetap Open.
- **Retest result:** 1 Des 2026, 21:14–21:17 WIB (sore, sebagai tamu) — masih reproduksi: setelah item dihapus (tombol ×) tanpa reload, baris item hilang dan lencana keranjang 0, tetapi panel ringkasan kanan masih menampilkan "Subtotal Rp 35.000", "Total 35.000" beserta tombol "Lanjut ke Pembayaran" (terlihat di tangkapan langsung sesaat setelah hapus; file PDF yang diekspor beberapa detik kemudian me-render ulang halaman sehingga menampilkan keranjang kosong). Terjadi pada 3 pengulangan. Bukti: step-03-retest-hapus-keranjang-2026-12-01.png. Status tetap Open.
- **Retest result:** 2 Des 2026, 08.46–08.48 WIB (saat login) — masih reproduksi: setelah hapus tanpa reload, baris item hilang dan lencana 0, tetapi panel ringkasan kanan masih menampilkan "Subtotal Rp 35.000", "Total 35.000" + tombol "Lanjut ke Pembayaran", dan mini-keranjang masih menampilkan Wingko Qty. 10 x 3,500; setelah reload keranjang terkonfirmasi kosong dan ditinggalkan kosong. Bukti PNG tidak ada (halaman keranjang butuh login; tugas browser tidak dapat menyimpan tangkapan layar sebagai file) — hasil dicatat di execution-notes IDB-BB-007. Status tetap Open.
- **Retest result:** 3 Des 2026, 08.44 WIB (saat login) — masih reproduksi: setelah hapus tanpa reload, baris item hilang dan lencana keranjang 0, tetapi panel ringkasan kanan masih menampilkan "Subtotal Rp 35.000", "Total 35.000" + tombol "Lanjut ke Pembayaran", dan mini-keranjang masih menampilkan Wingko "Qty.10 x3,500"; setelah reload keranjang terkonfirmasi kosong dan ditinggalkan kosong. Bukti PNG tidak ada (alasan sama) — hasil dicatat di execution-notes IDB-BB-007. Status tetap Open.
- **Retest result:** 4 Des 2026, 08.44–08.48 WIB (saat login) — masih reproduksi: setelah hapus tanpa reload, baris item hilang dan lencana keranjang 0; panel ringkasan tidak lagi tampak secara visual, TETAPI nilai ringkasan lama (Subtotal Rp 35.000, Total 35.000, tombol "Lanjut ke Pembayaran") dan entri Wingko di mini-keranjang ("Qty.10 x3,500") masih tersimpan di DOM halaman; mini-keranjang baru tampil kosong setelah ikon tas diklik ulang; setelah reload keranjang terkonfirmasi kosong dan ditinggalkan kosong. Bukti PNG tidak ada (alasan sama) — hasil dicatat di execution-notes IDB-BB-007. Status tetap Open.
- **Retest result:** 5 Des 2026, 08.45–08.52 WIB (saat login) — masih reproduksi: tepat setelah hapus tanpa reload, baris item, panel ringkasan (Subtotal Rp 35.000, Total 35.000, tombol "Lanjut ke Pembayaran") dan lencana 1 masih tampil secara visual dan nilai lama masih ada di DOM; beberapa detik kemudian area utama kosong dan lencana 0, TETAPI mini-keranjang masih menampilkan Wingko "Qty.10 x3,500"; setelah reload keranjang terkonfirmasi kosong dan ditinggalkan kosong. Bukti PNG tidak ada (alasan sama) — hasil dicatat di execution-notes IDB-BB-007. Status tetap Open.
- **Retest result:** 6 Des 2026, 08.44 WIB (saat login) — masih reproduksi: tepat setelah hapus tanpa reload, baris item langsung hilang tetapi panel ringkasan (Subtotal Rp 35.000, Total "35.000", tombol "Lanjut ke Pembayaran") MASIH tampil; setelah jeda ~5 detik panel ringkasan hilang sendiri dan area utama kosong, TETAPI panel samping tersembunyi (off-canvas) di DOM masih memuat Wingko "Qty. 10 x 3,500" sampai reload; setelah reload keranjang terkonfirmasi kosong dan ditinggalkan kosong. Refresh tertunda, bukan langsung — bukan Fixed. Bukti PNG tidak ada (alasan sama) — hasil dicatat di execution-notes IDB-BB-007. Status tetap Open.
- **Retest result:** 7 Des 2026, 08.48 WIB (saat login) — masih reproduksi: tepat setelah hapus tanpa reload, baris item langsung hilang tetapi panel ringkasan (Status Order "Pending", Berat "0 Gram", Subtotal Rp 35.000, Total "35.000", tombol "Lanjut ke Pembayaran") MASIH tampil; setelah jeda ~8 detik panel ringkasan hilang sendiri dan area utama kosong; dropdown mini-keranjang di header menampilkan "Wah keranjang belanjaanmu kosong!", TETAPI panel samping di halaman masih memuat Wingko "Qty.10 x3,500" sampai reload; setelah reload keranjang terkonfirmasi kosong dan ditinggalkan kosong. Refresh tertunda, bukan langsung — bukan Fixed. Bukti PNG tidak ada (alasan sama) — hasil dicatat di execution-notes IDB-BB-007. Status tetap Open.
- **Retest result:** 8 Des 2026, 08.44–08.45 WIB (saat login) — masih reproduksi: tepat setelah hapus tanpa reload, baris item langsung hilang dan lencana keranjang langsung 0, tetapi panel ringkasan (Status Order "Pending", Berat "0 Gram", Subtotal Rp 35.000, Total "35.000", tombol "Lanjut ke Pembayaran") MASIH tampil; setelah menunggu ~15 detik panel ringkasan hilang sendiri dan area utama kosong; dropdown mini-keranjang di header menampilkan "Wah keranjang belanjaanmu kosong!" dengan benar; pengulangan kedua memberi hasil sama. Jeda persis tidak terukur hari ini (lebih dari 0 detik, paling lambat 15 detik); setelah reload keranjang terkonfirmasi kosong dan ditinggalkan kosong. Refresh tertunda, bukan langsung — bukan Fixed. Status panel samping (off-canvas) tidak dilaporkan hari ini. Bukti PNG tidak ada (alasan sama) — hasil dicatat di execution-notes IDB-BB-007. Status tetap Open.

---

## IDB-BUG-005 — Format harga di detail produk tanpa awalan "Rp"

- **Bug ID:** IDB-BUG-005
- **Title:** Format harga di detail produk tanpa awalan "Rp"
- **Related Test Case ID:** IDB-BB-005
- **Environment / browser / device:** https://idbotani.com/ (live), Cloud browser, desktop Chrome, viewport 1920x1080
- **Precondition:** Halaman daftar produk tersedia
- **Steps to reproduce:**
  1. Buka kategori Makanan https://idbotani.com/produk/kategori/makanan.
  2. Buka halaman detail Wingko https://idbotani.com/produk/detail/wingko-171448.
  3. Bandingkan format harga di daftar produk dan di detail produk.
- **Expected result:** Format harga konsisten ("Rp 3.500").
- **Actual result:** Di daftar produk tertulis "Rp 3.500", di halaman detail tertulis "3,500" tanpa awalan "Rp".
- **Severity:** Low
- **Priority:** P4
- **Evidence path:** `05-Manual-Testing/testing-evidence/IDB-BB-005/step-01-detail-wingko.png`, `05-Manual-Testing/testing-evidence/IDB-BB-005/execution-notes.md`
- **Reporter / date:** RAMA NITTIA KHADIFA / 25 Nov 2026
- **Status:** Open
- **Retest result:** 26 Nov 2026, 08:43 WIB — harga detail Wingko tetap '3,500' tanpa 'Rp' (bukti: step-02-retest-detail-wingko-2026-11-26.png). Status tetap Open.
- **Retest result:** 27 Nov 2026, 08.43 WIB — harga detail tetap '3,500' tanpa 'Rp' (bukti: step-03-retest-detail-wingko-2026-11-27.png; Dilihat 62–63 kali). Status tetap Open.
- **Retest result:** 28 Nov 2026, 08.46 WIB — harga detail tetap '3,500' tanpa 'Rp' (bukti: step-04-retest-detail-wingko-2026-11-28.png; Dilihat 65 kali, 67 kali pada tangkapan Microlink sesudahnya). Status tetap Open.
- **Retest result:** 29 Nov 2026, 08.43–08.45 WIB — BLOCKED oleh IDB-BUG-007 (homepage 403): halaman detail tidak bisa dibuka, tidak ada putusan baru hari ini. Status tetap Open.
- **Retest result:** 30 Nov 2026, 08.42–08.50 WIB — BLOCKED oleh IDB-BUG-007 (homepage 403): halaman detail tidak bisa dibuka, tidak ada putusan baru hari ini. Status tetap Open.
- **Retest result:** 1 Des 2026, 08.42–08.55 WIB — BLOCKED oleh IDB-BUG-007 (homepage 403): halaman detail tidak bisa dibuka, tidak ada putusan baru hari ini. Status tetap Open.
- **Retest result:** 1 Des 2026, 21:14–21:17 WIB (sore, sebagai tamu) — masih reproduksi: harga utama Wingko masih "3,500" tanpa awalan "Rp" (di bawahnya "Minimal Order 10 Pc"); produk terkait di bawahnya justru sudah memakai "Rp 3.500". Bukti: step-03-retest-detail-wingko-2026-12-01.png. Status tetap Open.
- **Retest result:** 2 Des 2026, 08.47 WIB — masih reproduksi: harga utama Wingko masih "3,500" tanpa awalan "Rp" (di bawahnya "Minimal Order 10 Pc"); produk terkait di bawahnya memakai "Rp 3.500". Bukti: step-03-retest-detail-wingko-2026-12-02.png (Microlink; "Dilihat 85 kali"). Status tetap Open.
- **Retest result:** 3 Des 2026, 08.44 WIB — masih reproduksi: harga utama Wingko masih "3,500" tanpa awalan "Rp" (di bawahnya "Minimal Order 10 Pc"); produk terkait di bawahnya memakai "Rp 3.500". "Dilihat 91 kali" (di daftar beranda sebelumnya 90 kali). Bukti: step-03-retest-detail-wingko-2026-12-03.png (Microlink; tangkapan ini menunjukkan "Dilihat 85 kali" — kemungkinan cache Microlink). Status tetap Open.
- **Retest result:** 4 Des 2026, 08.44–08.48 WIB — masih reproduksi: harga utama Wingko masih "3,500" tanpa awalan "Rp" (di bawahnya "Minimal Order 10 Pc"); produk terkait di bawahnya memakai "Rp 3.500". "Dilihat 98 kali" (di kartu beranda sebelumnya 97 kali). Bukti: step-03-retest-detail-wingko-2026-12-04.png (Microlink; tangkapan ini menunjukkan "Dilihat 97 kali" — kemungkinan cache Microlink). Status tetap Open.
- **Retest result:** 5 Des 2026, 08.45–08.52 WIB — masih reproduksi: harga utama Wingko masih "3,500" tanpa awalan "Rp" (di bawahnya "Minimal Order 10 Pc"); produk terkait di bawahnya memakai "Rp 3.500". "Dilihat 103 kali" di halaman detail (kartu beranda: 99 kali sebelum login, 102 kali setelah login, 103 kali setelah logout). Bukti: step-03-retest-detail-wingko-2026-12-05.png (Microlink; tangkapan ini menunjukkan "Dilihat 102 kali" — kemungkinan cache Microlink). Status tetap Open.
- **Retest result:** 6 Des 2026, 08.43–08.44 WIB — masih reproduksi: harga utama Wingko masih "3,500" tanpa awalan "Rp" (di bawahnya "Minimal Order 10 Pc"); produk terkait di bawahnya memakai "Rp 3.500". "Dilihat 108 kali" di halaman detail saat diuji browser. Bukti: step-03-retest-detail-wingko-2026-12-06.png (Microlink; tangkapan ini menunjukkan "Dilihat 107 kali" — kemungkinan cache Microlink). Status tetap Open.
- **Retest result:** 7 Des 2026, 08.47–08.48 WIB — masih reproduksi: harga utama Wingko masih "3,500" tanpa awalan "Rp" (teks persis "3,500 /Pc", di bawahnya "Minimal Order 10 Pc", "Stok 10 Pc"); produk terkait di bawahnya memakai "Rp 3.500"; kartu Wingko di beranda menampilkan "Rp 3.500". "Dilihat 115 kali" di halaman detail saat login (sebelum login 113 kali). Bukti: step-03-retest-detail-wingko-2026-12-07.png (Microlink; tangkapan ini menunjukkan "Dilihat 111 kali" — kemungkinan cache Microlink). Status tetap Open.
- **Retest result:** 8 Des 2026, 08.44–08.46 WIB — masih reproduksi: harga utama Wingko masih "3,500" tanpa awalan "Rp" (di bawahnya "Minimal Order 10 Pc", "Stok 10 Pc"); harga coret tertulis "Rp 4.000" dan di keranjang "Rp 3.500"; produk terkait di bawahnya memakai "Rp 3.500". "Dilihat 122 kali" pada kunjungan pertama, naik menjadi "Dilihat 123 kali" pada kunjungan kedua. Bukti: step-03-retest-detail-wingko-2026-12-08.png (Microlink; tangkapan ini menunjukkan "Dilihat 121 kali" — kemungkinan cache Microlink). Status tetap Open.

---

## IDB-BUG-006 — Daftar Produk OJEK tidak tampil untuk tamu

- **Bug ID:** IDB-BUG-006
- **Title:** Daftar Produk OJEK tidak tampil untuk tamu
- **Related Test Case ID:** IDB-BB-015
- **Environment / browser / device:** https://idbotani.com/k/ojek (live), Chrome di laptop tester, sebagai tamu (tanpa login)
- **Precondition:** Halaman Pemesanan Kurir terbuka
- **Steps to reproduce:**
  1. Buka https://idbotani.com/k/ojek sebagai tamu.
  2. Perhatikan formulir: Nama, No. WhatsApp, Alamat Jemput, Alamat Tujuan, Hitung Ongkir, Catatan, "Pesan Sekarang".
  3. Cari bagian "Daftar Produk" atau kolom nama produk dan qty.
- **Expected result:** Ada bagian "Daftar Produk" dengan kolom nama barang dan qty, sesuai teks "Khusus layanan Delivery/Belanja. Isi nama barang dan qty." yang tampil di halaman.
- **Actual result:** Tidak ada bagian "Daftar Produk" maupun kolom nama produk dan qty. Pencarian teks "Produk" di seluruh halaman hanya menemukan menu "Kategori Produk". Widget OJEK di beranda juga tidak memiliki Daftar Produk.
- **Severity:** Low
- **Priority:** P3
- **Evidence path:** `05-Manual-Testing/testing-evidence/IDB-BB-015/execution-notes.md`
- **Reporter / date:** RAMA NITTIA KHADIFA / 26 Nov 2026
- **Status:** Open
- **Retest result:** 27 Nov 2026, 08.46 WIB — dicek SAAT LOGIN sebagai ramanitiak: Daftar Produk tetap tidak ada di /k/ojek (bukti: step-02-ojek-login-2026-11-27.png). Login bukan penyebab; fitur memang tidak ada di halaman. Status tetap Open.
- **Retest result:** 28 Nov 2026, 08.47 WIB — dicek SAAT LOGIN sebagai ramanitiak: Daftar Produk tetap tidak ada di /k/ojek (hanya Instant/Regular, Nama, No. WA, Alamat Jemput/Tujuan, Hitung Ongkir, Catatan, "Pesan Sekarang", "History Pemesanan — Belum ada history"). Formulir tidak diisi/dikirim. Status tetap Open.
- **Retest result:** 29 Nov 2026, 08.43–08.45 WIB — BLOCKED oleh IDB-BUG-007 (homepage 403): halaman /k/ojek tidak bisa dibuka, tidak ada putusan baru hari ini. Status tetap Open.
- **Retest result:** 30 Nov 2026, 08.42–08.50 WIB — BLOCKED oleh IDB-BUG-007 (homepage 403): halaman /k/ojek tidak bisa dibuka, tidak ada putusan baru hari ini. Status tetap Open.
- **Retest result:** 1 Des 2026, 08.42–08.55 WIB — BLOCKED oleh IDB-BUG-007 (homepage 403): halaman /k/ojek tidak bisa dibuka, tidak ada putusan baru hari ini. Status tetap Open.
- **Retest result:** 1 Des 2026, 21:14–21:17 WIB (sore, sebagai tamu) — masih reproduksi: halaman /k/ojek hanya menampilkan formulir kurir (Instant/Regular, Nama, No. WhatsApp, Alamat Jemput/Tujuan, Hitung Ongkir, Catatan, Pesan Sekarang) dan History kosong; tidak ada bagian "Daftar Produk" maupun kolom nama produk/jumlah. Bukti: step-02-tanpa-daftar-produk-2026-12-01.png. Status tetap Open.
- **Retest result:** 2 Des 2026, 08.48 WIB (saat login) — masih reproduksi: halaman /k/ojek hanya menampilkan formulir kurir (Instant/Regular, Nama terisi ramanitiak, No. WhatsApp, Alamat Jemput "Pakai Lokasi Saya", Alamat Tujuan "Tukar", Hitung Ongkir, Catatan, Pesan Sekarang) dan History "Belum ada history pemesanan."; tidak ada bagian "Daftar Produk" maupun kolom nama produk/jumlah. Formulir tidak diisi/dikirim. Bukti: step-02-tanpa-daftar-produk-2026-12-02.png (Microlink tampilan tamu; tampilan saat login diverifikasi langsung di browser). Status tetap Open.
- **Retest result:** 3 Des 2026, 08.44 WIB (saat login) — masih reproduksi: halaman /k/ojek hanya menampilkan formulir kurir (Instant/Regular, Nama terisi ramanitiak, No. WhatsApp 085159972206, Alamat Jemput "Pakai Lokasi Saya", Alamat Tujuan "Tukar", Hitung Ongkir, Catatan, Pesan Sekarang) dan History "Belum ada history pemesanan."; tidak ada bagian "Daftar Produk" maupun kolom nama produk/jumlah. Formulir tidak diisi/dikirim. Bukti: step-02-tanpa-daftar-produk-2026-12-03.png (Microlink tampilan tamu; tampilan saat login diverifikasi langsung di browser). Status tetap Open.
- **Retest result:** 4 Des 2026, 08.44–08.48 WIB (saat login) — masih reproduksi: halaman /k/ojek hanya menampilkan formulir kurir (Instant/Regular, Nama terisi "ramanitia khadifa", No. WhatsApp 085159972206, Alamat Jemput "Pakai Lokasi Saya", Alamat Tujuan "Tukar", Hitung Ongkir, Catatan, Pesan Sekarang) dan History "Belum ada history pemesanan."; tidak ada bagian "Daftar Produk" maupun kolom nama produk/jumlah. Formulir tidak diisi/dikirim. Bukti: step-02-tanpa-daftar-produk-2026-12-04.png (Microlink tampilan tamu; tampilan saat login diverifikasi langsung di browser). Status tetap Open.
- **Retest result:** 5 Des 2026, 08.45–08.52 WIB (saat login) — masih reproduksi: halaman /k/ojek hanya menampilkan formulir kurir (Instant/Regular, Nama terisi "ramanitiak", No. WhatsApp 085159972206, Alamat Jemput "Pakai Lokasi Saya", Alamat Tujuan "Tukar", Hitung Ongkir, Catatan, Pesan Sekarang) dan History "Belum ada history pemesanan."; tidak ada bagian "Daftar Produk" maupun kolom nama produk/jumlah. Formulir tidak diisi/dikirim. Bukti: step-02-tanpa-daftar-produk-2026-12-05.png (Microlink tampilan tamu; tampilan saat login diverifikasi langsung di browser). Status tetap Open.
- **Retest result:** 6 Des 2026, 08.44 WIB (saat login) — masih reproduksi: halaman /k/ojek hanya menampilkan formulir kurir (Instant/Regular, Nama, No. WhatsApp, Alamat Jemput/Tujuan, Hitung Ongkir, Catatan, Pesan Sekarang) dan History "Belum ada history pemesanan."; tidak ada bagian "Daftar Produk" maupun kolom nama produk/jumlah. Formulir tidak diisi/dikirim. Bukti: step-02-tanpa-daftar-produk-2026-12-06.png (Microlink tampilan tamu; tampilan saat login diverifikasi langsung di browser). Status tetap Open.
- **Retest result:** 7 Des 2026, 08.48 WIB (saat login) — masih reproduksi: halaman /k/ojek hanya menampilkan formulir kurir (Instant/Regular, Nama terisi ramanitiak, No. WhatsApp 085159972206, Alamat Jemput "Pakai Lokasi Saya", Alamat Tujuan "Tukar", Hitung Ongkir, Catatan, Pesan Sekarang) dan History "Belum ada history pemesanan."; tidak ada bagian "Daftar Produk" maupun kolom nama produk/jumlah. Formulir tidak diisi/dikirim. Tampilan yang sama juga terlihat saat belum login. Bukti: step-02-tanpa-daftar-produk-2026-12-07.png (Microlink tampilan tamu; tampilan saat login diverifikasi langsung di browser). Status tetap Open.
- **Retest result:** 8 Des 2026, 08.46 WIB (saat login) — masih reproduksi: halaman /k/ojek hanya menampilkan formulir kurir (tombol Instant/Regular — belum ada yang dipilih, Nama terisi "ramanitiak", No. WhatsApp 085159972206, Alamat Jemput "Klik untuk pilih titik jemput" + "Pakai Lokasi Saya", Alamat Tujuan + "Tukar", tombol "Hitung Ongkir", teks "Pilih kurir dan tujuan untuk menghitung ongkir.", Catatan opsional, tombol "Pesan Sekarang") dan History "Belum ada history pemesanan."; tidak ada bagian "Daftar Produk" maupun kolom nama produk/jumlah. Formulir tidak diisi/dikirim. Inspeksi HTML live /k/ojek (08:43 WIB): `<select id="kurirJenis">` tetap hanya berisi Instant (value 1) dan Regular (value 2) — jalur pemicu Daftar Produk tetap hilang. Bukti: step-02-tanpa-daftar-produk-2026-12-08.png (Microlink tampilan tamu; tampilan saat login diverifikasi langsung di browser). Status tetap Open.
- **Retest result:** 4 Des 2026, 11.06 WIB — inspeksi HTML live `/k/ojek` (HTTP 200, 199.545 byte; konfirmasi ulang cek 3 Des 11.08 WIB): `<select id="kurirJenis">` hanya berisi `Pilih jenis kurir`, `Instant` (value 1), `Regular` (value 2); tombol layanan juga hanya `data-id='1'` (Instant) dan `data-id='2'` (Regular). Opsi ditulis statis di HTML, bukan via AJAX, jadi `isDeliveryBelanjaType()` (cek teks option mengandung 'delivery'/'belanja') tidak pernah bisa true dan `#kurirProdukWrap` tidak pernah bisa tampil untuk tamu. Status tetap Open — akar penyebab terkonfirmasi: jenis layanan pemicu Daftar Produk hilang dari formulir.
- **Catatan:** Precondition IDB-BB-015 perlu ditinjau — bukan soal login; dan bukan sekadar precondition yang kurang, karena jalur pemicu (Delivery/Belanja) tidak tersedia di formulir.

---

## IDB-BUG-008 — Daftar/masuk via SSO Google gagal di callback ("Referral google_login Tidak ditemukan")

- **Bug ID:** IDB-BUG-008
- **Title:** Daftar/masuk via SSO Google gagal di callback ("Referral google_login Tidak ditemukan")
- **Related Test Case ID:** IDB-BB-006
- **Environment / browser / device:** https://idbotani.com/ (live), Chrome Extension di Windows (device browser), 1 Des 2026 ~18:00–18:03 WIB
- **Steps to reproduce:**
  1. Buka https://idbotani.com/auth/login.
  2. Pada tab Masuk, klik tombol "Google" (merah, di bawah pemisah "metode lainnya").
  3. Di pemilih akun Google, pilih akun pengguna.
  4. Di layar persetujuan Google "Login ke idbotani.com", klik "Lanjutkan".
- **Expected result:** Pengguna berhasil masuk (atau terdaftar, bila akun belum ada) dan diarahkan ke halaman utama sebagai pengguna yang sudah login.
- **Actual result:** Situs kembali ke https://idbotani.com/auth/login dan menampilkan spanduk error merah muda: "Maaf, Referral google_login Tidak ditemukan, Silahkan coba lagi!" — formulir Daftar tampil dan pengguna tetap belum login.
- **Severity:** High
- **Priority:** P2
- **Evidence path:** `05-Manual-Testing/testing-evidence/IDB-BUG-008/execution-notes.md`
- **Reporter / date:** raouy / 1 Des 2026
- **Status:** Open
- **Retest result:** 1 Des 2026, ~18:13–18:17 WIB — direproduksi ulang di browser: setelah pilih akun dan klik "Lanjutkan" di layar persetujuan Google, spanduk error tampil lagi. Status tetap Open.
- **Retest result:** 2 Des 2026, 08.48 WIB — tombol Google diklik lagi; pemilih akun Google terbuka ("Choose an account to continue to idbotani.com", redirect_uri https://idbotani.com/google_login); berhenti di pemilih akun, tidak ada akun yang dipilih — callback belum teruji ulang hari ini. Status tetap Open (pending klik pengguna).
- **Retest result:** 3 Des 2026, 08.45 WIB — tombol Google diklik lagi; pemilih akun Google terbuka normal ("Sign in with Google — Choose an account to continue to idbotani.com", menampilkan akun ramanitia khadifa / ramanitiak@gmail.com "Signed out" dan "Use another account"); berhenti di pemilih akun, tidak ada akun yang dipilih — callback belum teruji ulang hari ini. Status tetap Open (pending klik pengguna).
- **Retest result:** 4 Des 2026, 08.45–08.48 WIB — tombol Google diklik lagi; pemilih akun Google terbuka normal ("Sign in with Google — Choose an account to continue to idbotani.com", menampilkan akun ramanitia khadifa / ramanitiak@gmail.com "Signed out" dan "Use another account"); berhenti di pemilih akun, tidak ada akun yang dipilih — callback belum teruji ulang hari ini. Status tetap Open (pending klik pengguna).
- **Retest result:** 5 Des 2026, 08.45–08.52 WIB — tombol Google diklik lagi; pemilih akun Google terbuka normal ("Sign in with Google — Choose an account to continue to idbotani.com", menampilkan akun ramanitia khadifa / ramanitiak@gmail.com "Signed out" dan "Use another account"); berhenti di pemilih akun, tidak ada akun yang dipilih — callback belum teruji ulang hari ini. Status tetap Open (pending klik pengguna).
- **Retest result:** 6 Des 2026, 08.46 WIB — tombol Google diklik lagi; pemilih akun Google terbuka normal ("Choose an account to continue to idbotani.com", menampilkan akun ramanitia khadifa dan akun Google lain, plus "Use another account"); berhenti di pemilih akun, tidak ada akun yang dipilih — callback belum teruji ulang hari ini. Status tetap Open (pending klik pengguna).
- **Retest result:** 7 Des 2026, 08.50 WIB — tombol Google diklik lagi (diuji dua kali); pemilih akun Google terbuka normal ("Choose an account to continue to idbotani.com", menampilkan akun ramanitia khadifa "Signed out" dan "Use another account"); berhenti di pemilih akun, tidak ada akun yang dipilih — callback belum teruji ulang hari ini. Status tetap Open (pending klik pengguna).
- **Retest result:** 8 Des 2026, 08.46 WIB — tombol Google diklik lagi; pemilih akun Google terbuka normal ("Sign in with Google", "Choose an account to continue to idbotani.com", menampilkan akun ramanitiak@gmail.com dan okinguppy@gmail.com, keduanya "Signed out", serta "Use another account"); berhenti di pemilih akun, tidak ada akun yang dipilih — callback belum teruji ulang hari ini. Status tetap Open (pending klik pengguna).

---

## IDB-BUG-009 — Login dengan akun belum terdaftar: notifikasi "Gagal! Akun tidak ditemukan didatabase!"

- **Bug ID:** IDB-BUG-009
- **Title:** Login dengan akun belum terdaftar: notifikasi "Gagal! Akun tidak ditemukan didatabase!"
- **Related Test Case ID:** IDB-BB-006
- **Environment / browser / device:** https://idbotani.com/ (live), Chrome Extension di Windows (device browser), 1 Des 2026 ~18:00–18:03 WIB
- **Steps to reproduce:**
  1. Buka https://idbotani.com/auth/login (tab Masuk).
  2. Isi field "Email / No. Handphone" dengan alamat email yang jelas belum terdaftar.
  3. Klik tombol "Masuk".
- **Expected result:** Pesan error yang netral/generik — tidak mengungkapkan apakah email/nomor tersebut terdaftar atau tidak — dengan penulisan yang benar dan arahan yang jelas (mis. tautan langsung ke pendaftaran).
- **Actual result:** Notifikasi persisten: "Gagal! Akun tidak ditemukan didatabase!" — halaman otomatis beralih ke tab Daftar, tetapi tidak ada tautan atau ajakan eksplisit di dalam notifikasi itu sendiri.
- **Severity:** Medium
- **Priority:** P3
- **Evidence path:** `05-Manual-Testing/testing-evidence/IDB-BUG-009/execution-notes.md`
- **Reporter / date:** raouy / 1 Des 2026
- **Status:** Open
- **Retest result:** 1 Des 2026, ~18:13–18:17 WIB — direproduksi ulang di browser: login dengan qa-unregistered-test@example.com menampilkan lagi notifikasi "Gagal! Akun tidak ditemukan didatabase!" (persisten, halaman beralih ke tab Daftar). Status tetap Open.
- **Retest result:** 2 Des 2026, 08.48 WIB — login dengan qa-tidak-terdaftar-2026@example.com menampilkan lagi notifikasi merah "Gagal! Akun tidak ditemukan didatabase!" dan tidak ada proses lanjutan. Status tetap Open.
- **Retest result:** 3 Des 2026, 08.44–08.45 WIB — login dengan qa-tidak-terdaftar-2026@example.com menampilkan lagi notifikasi merah muda "Gagal! Akun tidak ditemukan didatabase!" (termasuk ejaan "didatabase") dan tidak ada proses lanjutan. Status tetap Open.
- **Retest result:** 4 Des 2026, 08.45–08.48 WIB — login dengan qa-tidak-terdaftar-2026@example.com menampilkan lagi notifikasi merah muda "Gagal! Akun tidak ditemukan didatabase!" (termasuk ejaan "didatabase") dan tidak ada proses lanjutan. Status tetap Open. Catatan: laporan tugas browser sempat memberi verdict "FIXED" untuk bug ini — DITOLAK, karena pesan tersebut justru adalah defect-nya (yang diharapkan: pesan netral/generik, ejaan benar, ada tautan daftar).
- **Retest result:** 5 Des 2026, 08.45–08.52 WIB — login dengan qa-tidak-terdaftar-2026@example.com menampilkan lagi notifikasi merah muda "Gagal! Akun tidak ditemukan didatabase!" (termasuk ejaan "didatabase") lalu halaman beralih ke formulir pendaftaran; tidak ada proses lanjutan. Status tetap Open.
- **Retest result:** 6 Des 2026, 08.45–08.46 WIB — login dengan qa-tidak-terdaftar-2026@example.com tidak berpindah ke halaman Token (URL tetap https://idbotani.com/auth/login); notifikasi merah muda "Gagal! Akun tidak ditemukan didatabase!" (termasuk ejaan "didatabase") lalu halaman beralih ke formulir pendaftaran ("Ayo Gabung dan Daftar Sekarang juga!"); tidak ada proses lanjutan. Status tetap Open.
- **Retest result:** 7 Des 2026, 08.49–08.51 WIB — login dengan qa-tidak-terdaftar-2026@example.com diuji dua kali (sebelum dan sesudah login ulang, hasil identik): URL tetap https://idbotani.com/auth/login; notifikasi merah muda "Gagal! Akun tidak ditemukan didatabase!" (termasuk ejaan "didatabase") lalu halaman beralih ke formulir pendaftaran ("Ayo Gabung dan Daftar Sekarang juga!"); tidak ada proses lanjutan. Status tetap Open.
- **Retest result:** 8 Des 2026, 08.45 WIB — login dengan tidakadaakun12345@gmail.com menampilkan lagi notifikasi merah muda "Gagal! Akun tidak ditemukan didatabase!" (termasuk ejaan "didatabase") lalu halaman beralih ke formulir pendaftaran ("Ayo Gabung dan Daftar Sekarang juga!"); tidak ada proses lanjutan. Status tetap Open.

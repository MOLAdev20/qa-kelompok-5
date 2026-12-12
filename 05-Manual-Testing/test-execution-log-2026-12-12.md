# Test Execution Log — IdBotani Manual Testing (Retest Pagi)
**Tanggal:** Sabtu, 12 Desember 2026, 08:42–08:48 WIB
**Tester:** RAMA NITTIA KHADIFA — 231011403642 — Functional QA Auth (Kelompok 5)
**Objek uji:** https://idbotani.com/ (Website Idbotani, Live Production, Non-Destructive)
**Repo:** https://github.com/MOLAdev20/qa-kelompok-5 (Kelompok 5, kelas V.714)
**Standar:** ISO/IEC/IEEE 29119 (black-box, sesuai test-plan.md repo)
**Sumber test case:** 04-Test-Cases/test-cases.csv (IDB-BB-001 s.d. IDB-BB-018)

Retest pagi lewat cloud browser (login sebagai akun uji ramanitiak, tanpa checkout/pesanan/pembayaran). Situs normal — homepage, detail Wingko, /k/ojek HTTP 200 (dicek via curl 08:42 WIB; /login 307 redirect normal). Keranjang ditinggalkan kosong, sesi diakhiri logout. Kode OTP tidak ditulis di log ini.

## Ringkasan
- **0 Fixed hari ini — 8 bug Open tetap Open (001–006, 008, 009).** IDB-BUG-007 tetap Fixed (situs normal).
- **PERUBAHAN: pesan IDB-BUG-009 berubah** — banner kini "Email atau No. Handphone tidak terdaftar, silahkan daftar terlebih dahulu!" (sebelumnya "Gagal! Akun tidak ditemukan didatabase!"). Redaksi membaik, tetapi sistem tetap membocorkan status akun tidak terdaftar lalu mengalihkan ke pendaftaran — status tetap Open, belum Fixed; perlu keputusan tester/dev apakah pesan baru diterima sebagai perbaikan.
- **IDB-BUG-001, 002 masih reproduksi** — halaman Token hanya "Masukkan Token anda." / "Belum menerima kode token? Kirimkan Ulang", tanpa banner pengiriman; keenam kotak OTP terisi otomatis; login berhasil ke /main memakai kode yang tampil di halaman.
- **IDB-BUG-003 masih reproduksi** — qty 1 → popup "Berhasil Ditambahkan" tanpa pemberitahuan; mini-cart "Wingko — Qty.10 x 3,500", Total Rp 35.000; keranjang Qty 10, Subtotal Rp 35.000, Total 35.000; badge header 1.
- **IDB-BUG-004 masih reproduksi (refresh tertunda, diulang 2 kali)** — baris item hilang hampir seketika (<0,2 detik pada pengulangan kedua), panel ringkasan hilang sendiri sekitar ±1 detik setelah klik ×; panel mini-cart tersembunyi di DOM sesaat masih memuat sisa "Qty.10 x 3,500". Jeda bervariasi antar hari (~5 detik 6 Des, ~8 detik 7 Des, ~15 detik 8 Des, ≤5 detik 9 Des, ±15 detik 10 Des, ≤5/≤3 detik 11 Des, ±1 detik hari ini) — bukan Fixed.
- **IDB-BUG-005 masih reproduksi** — harga detail Wingko tetap "3,500" tanpa "Rp" ("Dilihat 150 kali" tangkapan Microlink; 151–152 kali live).
- **IDB-BUG-006 masih reproduksi** — /k/ojek saat login tetap tanpa "Daftar Produk" (pencarian teks 0 hasil); halaman kini menampilkan "Selamat datang di Layanan OJEK" dan "History Pemesanan Kurir" (tabel kosong).
- **IDB-BUG-008 tetap Open, pending** — pemilih akun Google terbuka normal (ramanitiak@gmail.com tanpa label logout, okinguppy@gmail.com "Telah logout"), tidak ada akun dipilih; callback belum teruji ulang.
- **Lupa Password: email reset TETAP TIDAK SAMPAI** — permintaan dikirim lagi ("Permintaan terkirim!, Cek email anda."); Gmail dicek 08:45 dan 08:48 WIB (±2 menit): in:anywhere "idbotani" 13 hasil (teratas undangan GitHub Fachriz_aiss 21 Nov 2026), Spam 0 hasil. Password tidak diubah.
- **IDB-BB-008/009:** tetap BLOCKED (tidak ada pesanan uji di situs live).

## Hasil retest per bug

### IDB-BUG-001 Kode OTP tidak terkirim — masih reproduksi
- **Langkah:** Login ulang sebagai ramanitiak (08:42–08:43 WIB).
- **Hasil aktual:** Tidak ada banner/notifikasi pengiriman kode ke WA/email; halaman Token hanya "Masukkan Token anda." dan "Belum menerima kode token? Kirimkan Ulang". Login berhasil ke /main lewat kode yang tampil di halaman. Email reset Lupa Password juga tetap tidak sampai di Gmail (jendela ±2 menit).

### IDB-BUG-002 Kode OTP ditampilkan di halaman verifikasi — masih reproduksi
- **Hasil aktual:** Keenam kotak OTP sudah terisi otomatis saat halaman Token pertama tampil; verifikasi berhasil tanpa mengetik kode. Status tetap Open.

### IDB-BUG-003 Kuantitas otomatis naik ke minimal order — masih reproduksi
- **Hasil aktual:** Tambah Wingko Quantity 1 → popup "Berhasil Ditambahkan" tanpa pemberitahuan; mini-cart "Qty.10 x 3,500", "Total Rp 35.000"; keranjang Qty 10, Subtotal Rp 35.000, Total 35.000. Badge header 1.
- **Bukti:** tidak ada PNG (halaman keranjang butuh login) — dicatat di execution-notes IDB-BB-007.

### IDB-BUG-004 Mini-keranjang dan ringkasan tidak refresh — masih reproduksi
- **Hasil aktual (diulang 2 kali, 08:44 WIB):** Baris item hilang hampir seketika (<0,2 detik pengulangan kedua); panel ringkasan masih tampil sesaat, hilang sendiri ±1 detik setelah klik ×; mini-cart tersembunyi di DOM sesaat masih memuat "Qty.10 x 3,500" meski badge 0. Setelah reload keranjang kosong ("Wah, Keranjang Belanjamu Kosong") dan ditinggalkan kosong.
- **Bukti:** tidak ada PNG (alasan sama) — dicatat di execution-notes IDB-BB-007.

### IDB-BUG-005 Format harga detail tanpa "Rp" — masih reproduksi
- **Hasil aktual:** Harga utama "3,500" tanpa "Rp"; "Minimal Order : 10 Pc", "Stok : 10 Pc", "Dilihat 150 kali" (Microlink), 151–152 kali live.
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-005/step-03-retest-detail-wingko-2026-12-12.png (Microlink)

### IDB-BUG-006 Daftar Produk OJEK tidak tampil — masih reproduksi
- **Hasil aktual:** /k/ojek saat login: "Selamat datang di Layanan OJEK", formulir kurir (nama ramanitiak terisi otomatis), "History Pemesanan Kurir" tabel kosong ("Belum ada data pesanan"); tidak ada "Daftar Produk". Formulir tidak diisi/dikirim.
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-015/step-02-tanpa-daftar-produk-2026-12-12.png (Microlink tampilan tamu; tampilan login diverifikasi di browser)

### IDB-BUG-008 SSO Google gagal di callback — tetap Open, pending klik pengguna
- **Hasil aktual:** Pemilih akun Google terbuka normal ("Pilih akun — untuk melanjutkan ke idbotani.com"; ramanitiak@gmail.com tanpa label logout, okinguppy@gmail.com "Telah logout", "Gunakan akun lain"); tidak ada akun dipilih. Callback belum teruji ulang.

### IDB-BUG-009 Login akun belum terdaftar — pesan berubah, tetap Open
- **Hasil aktual:** Login tidakadaakun12345@gmail.com kini menampilkan banner merah "Email atau No. Handphone tidak terdaftar, silahkan daftar terlebih dahulu!" lalu beralih ke formulir pendaftaran. Redaksi membaik dari "Gagal! Akun tidak ditemukan didatabase!", tetapi kebocoran status akun tetap ada — belum Fixed.

### Lupa Password — email reset tetap tidak sampai (terverifikasi)
- **Hasil aktual:** Banner "Permintaan terkirim!, Cek email anda."; Gmail dicek 08:45 dan 08:48 WIB: in:anywhere "idbotani" 13 hasil (teratas undangan GitHub Fachriz_aiss, 21 Nov 2026), Spam 0 hasil — email reset tidak ada. Tautan reset tidak diklik, password tidak diubah.

## Cek repo
- **Tanggal cek:** 12 Des 2026, 08:42 WIB (GitHub API).
- **Hasil:** TIDAK ADA commit baru dari anggota kelompok sejak upload retest 11 Des. HEAD masih 8b5be3c (upload retest 11 Des sendiri).
- **Catatan:** IDB-BUG-010 + IDB-BB-019 (Data Bank, Fabian) masih belum di-retest — bukan bagian retest harian ini.

## Tidak dijalankan (sesuai CSV — BLOCKED)
- **IDB-BB-008 Order** — BLOCKED: pesanan sungguhan tidak boleh dibuat di situs live.
- **IDB-BB-009 Tracking** — BLOCKED: perlu ada pesanan uji (tergantung 008).

## Catatan bukti
- Screenshot halaman publik (detail Wingko, /k/ojek) via Microlink, diverifikasi langsung isinya.
- Screenshot keranjang tidak tersedia (butuh login; browser tidak dapat menyimpan PNG) — dicatat di execution-notes IDB-BB-007; bila perlu PNG, ambil dari Chrome tester.

## Langkah selanjutnya
1. Putuskan status IDB-BUG-009: pesan baru lebih baik, tetapi kebocoran status akun tetap ada — konfirmasi ke dev/tester apakah diterima sebagai Fixed.
2. Retest IDB-BUG-008 begitu pengguna memilih akun di pemilih akun Google.
3. Retest harian berikutnya (13 Des): cek 8 bug Open (001–006, 008, 009).

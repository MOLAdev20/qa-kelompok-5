# Test Execution Log — IdBotani Manual Testing (Retest Pagi)
**Tanggal:** Kamis, 3 Desember 2026, 08:43–08:45 WIB
**Tester:** RAMA NITTIA KHADIFA — 231011403642 — Functional QA Auth (Kelompok 5)
**Objek uji:** https://idbotani.com/ (Website Idbotani, Live Production, Non-Destructive)
**Repo:** https://github.com/MOLAdev20/qa-kelompok-5 (Kelompok 5, kelas V.714)
**Standar:** ISO/IEC/IEEE 29119 (black-box, sesuai test-plan.md repo)
**Sumber test case:** 04-Test-Cases/test-cases.csv (IDB-BB-001 s.d. IDB-BB-018)

Retest pagi lewat cloud browser (login sebagai akun uji ramanitiak, tanpa checkout/pesanan/pembayaran). Situs normal — homepage, detail Wingko, /k/ojek, dan halaman OTP semua HTTP 200 (dicek via curl 08:42 WIB). Keranjang ditinggalkan kosong, sesi diakhiri logout. Kode OTP tidak ditulis di log ini.

## Ringkasan
- **0 Fixed hari ini — 8 bug Open tetap Open (001–006, 008, 009).** IDB-BUG-007 tetap Fixed (situs normal).
- **IDB-BUG-001, 002 masih reproduksi** — login ulang sebagai ramanitiak (08.43–08.44 WIB); tidak ada pemberitahuan pengiriman kode ke WA/email; keenam kotak kode OTP tetap terisi otomatis oleh halaman; verifikasi berhasil memakai kode yang tampil di halaman itu, login selesai ke /main.
- **IDB-BUG-003, 004 masih reproduksi** — tambah Wingko qty 1 → keranjang Qty. 10 x Rp 3.500, Total Rp 35.000 tanpa pemberitahuan; setelah hapus tanpa reload, ringkasan dan mini-keranjang masih menampilkan item basi; setelah reload keranjang kosong.
- **IDB-BUG-005 masih reproduksi** — harga detail Wingko tetap "3,500" tanpa "Rp" ("Dilihat 91 kali" saat diuji browser; tangkapan Microlink menunjukkan 85 kali — kemungkinan cache).
- **IDB-BUG-006 masih reproduksi** — /k/ojek saat login tetap tanpa bagian "Daftar Produk".
- **IDB-BUG-009 masih reproduksi** — login akun belum terdaftar menampilkan lagi "Gagal! Akun tidak ditemukan didatabase!".
- **IDB-BUG-008 tetap Open, pending** — pemilih akun Google terbuka normal, tidak ada akun yang dipilih (butuh klik pengguna); callback belum teruji ulang hari ini.
- **Lupa Password: permintaan reset dikirim lagi** ("Permintaan terkirim!, Cek email anda"); tautan reset tidak diklik, password tidak diubah. **Kedatangan email reset di Gmail BELUM TERVERIFIKASI** — masuk Gmail terhalang kata sandi Google ramanitiak@gmail.com (tidak ada login tersimpan untuk google.com; tab halaman kata sandi dibiarkan terbuka sejak 2 Des, menunggu pengguna memasukkan kata sandi sendiri).
- **IDB-BB-008/009:** tetap BLOCKED (tidak ada pesanan uji di situs live).

## Hasil retest per bug

### IDB-BUG-001 Kode OTP tidak terkirim — masih reproduksi
- **Langkah:** Login ulang sebagai ramanitiak (email ramanitiak@gmail.com), 08.43–08.44 WIB.
- **Hasil aktual:** Tidak ada pemberitahuan pengiriman kode ke WA/email; halaman langsung menampilkan formulir Token ("Masukkan Token anda. Belum menerima kode token? Kirimkan Ulang"). Login hanya berhasil lewat kode yang tampil di halaman itu. Login berhasil ke /main.

### IDB-BUG-002 Kode OTP ditampilkan di halaman verifikasi — masih reproduksi
- **Langkah:** Perhatikan halaman token OTP saat login ulang.
- **Hasil aktual:** Keenam kotak "Two Factor Code" sudah terisi otomatis oleh halaman; klik "Proses Token" → verifikasi berhasil, login selesai ke /main.
- **Catatan:** Halaman token OTP beralamat di https://idbotani.com/auth/login (bukan /members/otp seperti dicatat sebelumnya).

### IDB-BUG-003 Kuantitas otomatis naik ke minimal order — masih reproduksi
- **Langkah:** Tambah Wingko ke keranjang saat login dengan Quantity 1.
- **Hasil aktual:** Modal "Berhasil Ditambahkan"; mini-keranjang menampilkan "Qty.10 x3,500". Di keranjang jumlah menjadi "Qty. 10 x Rp 3.500", Subtotal Rp 35.000, Total 35.000 (tanpa "Rp" pada angka Total) — tanpa pemberitahuan kenaikan jumlah.
- **Bukti:** tidak ada PNG (halaman keranjang butuh login; tugas browser tidak dapat menyimpan tangkapan layar sebagai file) — hasil dicatat di execution-notes IDB-BB-007.

### IDB-BUG-004 Mini-keranjang dan ringkasan tidak refresh — masih reproduksi
- **Langkah:** Hapus item keranjang (tombol ×) tanpa reload halaman.
- **Hasil aktual:** Baris item hilang dan lencana keranjang 0, tetapi panel ringkasan kanan masih menampilkan "Subtotal Rp 35.000", "Total 35.000" beserta tombol "Lanjut ke Pembayaran", dan mini-keranjang masih menampilkan Wingko Qty. 10 x 3,500. Setelah reload, keranjang terkonfirmasi KOSONG dan ditinggalkan kosong.
- **Bukti:** tidak ada PNG (alasan sama seperti BUG-003) — hasil dicatat di execution-notes IDB-BB-007.

### IDB-BUG-005 Format harga detail tanpa "Rp" — masih reproduksi
- **Langkah:** Buka https://idbotani.com/produk/detail/wingko-171448.
- **Hasil aktual:** Harga utama Wingko masih "3,500" tanpa awalan "Rp" (di bawahnya "Minimal Order 10 Pc"); produk terkait di bawahnya justru sudah memakai "Rp 3.500". "Dilihat 91 kali" (di daftar beranda sebelumnya 90 kali; naik 1 setelah kunjungan ini).
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-005/step-03-retest-detail-wingko-2026-12-03.png (Microlink; tangkapan ini menunjukkan "Dilihat 85 kali" — kemungkinan cache Microlink, angka live 91 kali)

### IDB-BUG-006 Daftar Produk OJEK tidak tampil — masih reproduksi
- **Langkah:** Buka https://idbotani.com/k/ojek saat login sebagai ramanitiak.
- **Hasil aktual:** Hanya formulir kurir (Instant/Regular, Nama terisi ramanitiak, No. WhatsApp 085159972206, Alamat Jemput "Pakai Lokasi Saya", Alamat Tujuan "Tukar", Hitung Ongkir, Catatan, Pesan Sekarang) dan History "Belum ada history pemesanan." Tidak ada bagian "Daftar Produk" maupun kolom nama produk/jumlah. Formulir tidak diisi dan tidak dikirim.
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-015/step-02-tanpa-daftar-produk-2026-12-03.png (Microlink tampilan tamu; tampilan saat login diverifikasi langsung di browser)

### IDB-BUG-008 SSO Google gagal di callback — tetap Open, pending klik pengguna
- **Langkah:** Klik tombol "Google" di halaman login.
- **Hasil aktual:** Pemilih akun Google terbuka normal ("Sign in with Google — Choose an account to continue to idbotani.com", menampilkan akun ramanitia khadifa / ramanitiak@gmail.com "Signed out" dan "Use another account"); berhenti di situ, tidak ada akun yang dipilih. Callback belum teruji ulang hari ini.
- **Catatan:** Alur ini sudah pernah dituntaskan Fabian 1 Des ~18:00 WIB (pilih akun sendiri → spanduk "Maaf, Referral google_login Tidak ditemukan, Silahkan coba lagi!"); file laporan + notes-nya ada di repo dan di-mirror ke staging.

### IDB-BUG-009 Login akun belum terdaftar — masih reproduksi
- **Langkah:** Login dengan qa-tidak-terdaftar-2026@example.com (email yang jelas belum terdaftar).
- **Hasil aktual:** Notifikasi merah muda "Gagal! Akun tidak ditemukan didatabase!" (termasuk ejaan "didatabase") dan tidak ada proses lanjutan.

### Lupa Password — permintaan dikirim, email reset belum terverifikasi
- **Langkah:** Dari halaman login, minta reset dengan email ramanitiak@gmail.com.
- **Hasil aktual:** Situs menampilkan "Permintaan terkirim!, Cek email anda." Tautan reset tidak diklik, password tidak diubah.
- **Pemeriksaan Gmail:** BELUM TERVERIFIKASI. Masuk Gmail terhalang kata sandi Google ramanitiak@gmail.com — agen login melaporkan tidak ada login tersimpan untuk google.com dan tidak ada yang bisa memasukkannya saat run terjadwal. Tab halaman kata sandi Google dibiarkan terbuka sejak 2 Des; pengguna dapat memasukkan kata sandi sendiri di sana lalu memeriksa Gmail (Inbox, Spam, All Mail, cari "idbotani").

## Cek repo
- **Tanggal cek:** 3 Des 2026, 08:42 WIB (halaman commit GitHub).
- **Hasil:** ADA commit baru dari anggota kelompok sejak upload retest 2 Des (HEAD 49343aa). Fabian (fabianjsn) menambahkan IDB-BUG-010 (Data Bank tanpa validasi required-field) dan test case IDB-BB-019 (validasi Data Bank) pada 2 Des 2026 — 10 commit: 7f31b23 (terbaru), ded7f36, 1d49e21, f079df4, e0f0ee0, 1c8bcb3, 8685747, a06284e, ca8f911, dan satu lagi di antaranya. HEAD terbaru 7f31b23 "Add IDB-BUG-010 (Data Bank without required-field validation) — 2 Dec 2026". Commit 7f31b23 tercatat "0 file changed" di tampilan commit (kemungkinan commit kosong/duplikat pesan); isi laporan BUG-010/BB-019 tidak dibaca detail pada run ini — itu pekerjaan Fabian, dicatat di sini sebagai progres kelompok.
- **Catatan:** GitHub API unauthenticated kena rate limit pada run ini; pengecekan dilakukan lewat halaman commits GitHub (crawl 3 Des 01:42 UTC).

## Tidak dijalankan (sesuai CSV — BLOCKED)
- **IDB-BB-008 Order** — BLOCKED: pesanan sungguhan tidak boleh dibuat di situs live.
- **IDB-BB-009 Tracking** — BLOCKED: perlu ada pesanan uji (tergantung 008).

## Catatan bukti
- Screenshot halaman publik (detail Wingko, /k/ojek) diambil lewat Microlink screenshot API, 3 Des 2026.
- Screenshot keranjang (BUG-003/004) tidak tersedia hari ini: halaman butuh login (tidak bisa via Microlink) dan tugas browser tidak dapat menyimpan tangkapan layar sebagai file PNG ke workspace. Hasil dicatat di execution-notes IDB-BB-007; bila perlu PNG, ambil dari Chrome tester.

## Langkah selanjutnya
1. Verifikasi email reset Lupa Password di Gmail (pengguna memasukkan kata sandi Google di tab yang terbuka, atau cek pada run berikutnya bila login Gmail sudah tersedia).
2. Retest IDB-BUG-008 begitu pengguna memilih akun di pemilih akun Google (klik sadar pengguna).
3. Retest harian berikutnya (4 Des): cek 8 bug Open (001–006, 008, 009); bila ada yang Fixed, ubah status di bug report + evidence-index + log dan upload ke repo.
4. Perhatian: Fabian menambahkan IDB-BUG-010 + IDB-BB-019 (Data Bank) — bila diminta, retest mandiri untuk bug baru itu bisa dijadwalkan; bukan bagian retest harian ini.

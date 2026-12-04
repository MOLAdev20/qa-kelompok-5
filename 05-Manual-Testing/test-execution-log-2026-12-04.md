# Test Execution Log — IdBotani Manual Testing (Retest Pagi)
**Tanggal:** Jumat, 4 Desember 2026, 08:43–08:48 WIB
**Tester:** RAMA NITTIA KHADIFA — 231011403642 — Functional QA Auth (Kelompok 5)
**Objek uji:** https://idbotani.com/ (Website Idbotani, Live Production, Non-Destructive)
**Repo:** https://github.com/MOLAdev20/qa-kelompok-5 (Kelompok 5, kelas V.714)
**Standar:** ISO/IEC/IEEE 29119 (black-box, sesuai test-plan.md repo)
**Sumber test case:** 04-Test-Cases/test-cases.csv (IDB-BB-001 s.d. IDB-BB-018)

Retest pagi lewat cloud browser (login sebagai akun uji ramanitiak, tanpa checkout/pesanan/pembayaran). Situs normal — homepage, detail Wingko, /k/ojek, dan halaman OTP semua HTTP 200 (dicek via curl 08:42 WIB). Keranjang ditinggalkan kosong, sesi diakhiri logout. Kode OTP tidak ditulis di log ini.

## Ringkasan
- **0 Fixed hari ini — 8 bug Open tetap Open (001–006, 008, 009).** IDB-BUG-007 tetap Fixed (situs normal).
- **IDB-BUG-001, 002 masih reproduksi** — login ulang sebagai ramanitiak (08.43–08.48 WIB); tidak ada pemberitahuan pengiriman kode ke WA/email; keenam kotak kode OTP tetap terisi otomatis oleh halaman; verifikasi berhasil memakai kode yang tampil di halaman itu, login selesai ke /main.
- **IDB-BUG-003, 004 masih reproduksi** — tambah Wingko qty 1 → keranjang Qty. 10 x Rp 3.500, Total Rp 35.000 tanpa pemberitahuan; setelah hapus tanpa reload, nilai ringkasan basi (Subtotal Rp 35.000, Total 35.000, tombol "Lanjut ke Pembayaran") dan entri Wingko di mini-keranjang masih tersimpan di DOM, meski panel ringkasan tidak lagi tampak secara visual; mini-keranjang baru tampil kosong setelah ikon tas diklik ulang; setelah reload keranjang kosong.
- **IDB-BUG-005 masih reproduksi** — harga detail Wingko tetap "3,500" tanpa "Rp" ("Dilihat 98 kali" saat diuji browser; tangkapan Microlink menunjukkan 97 kali — kemungkinan cache).
- **IDB-BUG-006 masih reproduksi** — /k/ojek saat login tetap tanpa bagian "Daftar Produk".
- **IDB-BUG-009 masih reproduksi** — login akun belum terdaftar menampilkan lagi "Gagal! Akun tidak ditemukan didatabase!" (termasuk ejaan "didatabase"). Catatan: laporan tugas browser sempat memberi verdict "FIXED" untuk bug ini dengan alasan pesannya "jelas" — verdict itu DITOLAK karena pesan tersebut justru adalah defect-nya (hasil yang diharapkan: pesan netral/generik, ejaan benar, ada tautan daftar); perilaku yang teramati sama persis dengan Actual Result di laporan bug, jadi status tetap Open.
- **IDB-BUG-008 tetap Open, pending** — pemilih akun Google terbuka normal, tidak ada akun yang dipilih (butuh klik pengguna); callback belum teruji ulang hari ini.
- **Lupa Password: permintaan reset dikirim lagi** ("Permintaan terkirim!, Cek email anda"); tautan reset tidak diklik, password tidak diubah. **Kedatangan email reset di Gmail BELUM TERVERIFIKASI** — masuk Gmail terhalang kata sandi Google ramanitiak@gmail.com (tidak ada login tersimpan untuk google.com; tab halaman kata sandi dibiarkan terbuka sejak 2 Des, menunggu pengguna memasukkan kata sandi sendiri).
- **IDB-BB-008/009:** tetap BLOCKED (tidak ada pesanan uji di situs live).

## Hasil retest per bug

### IDB-BUG-001 Kode OTP tidak terkirim — masih reproduksi
- **Langkah:** Login ulang sebagai ramanitiak (email ramanitiak@gmail.com), 08.43–08.48 WIB.
- **Hasil aktual:** Tidak ada pemberitahuan pengiriman kode ke WA/email; halaman langsung menampilkan formulir Token ("Masukkan Token anda. Belum menerima kode token? Kirimkan Ulang"). Login hanya berhasil lewat kode yang tampil di halaman itu. Login berhasil ke /main.
- **Catatan proses:** Agen login sempat melaporkan tidak ada login tersimpan untuk idbotani.com dan terhenti; login dilanjutkan manual dengan email uji karena situs ini memakai OTP email (tanpa kata sandi) dan berhasil ke /main.

### IDB-BUG-002 Kode OTP ditampilkan di halaman verifikasi — masih reproduksi
- **Langkah:** Perhatikan halaman token OTP saat login ulang.
- **Hasil aktual:** Keenam kotak "Two Factor Code" sudah terisi otomatis oleh halaman; klik "Proses Token" → verifikasi berhasil, login selesai ke /main.
- **Catatan:** Halaman token OTP beralamat di https://idbotani.com/auth/login (bukan /members/otp seperti dicatat sebelumnya).

### IDB-BUG-003 Kuantitas otomatis naik ke minimal order — masih reproduksi
- **Langkah:** Tambah Wingko ke keranjang saat login dengan Quantity 1.
- **Hasil aktual:** Modal "Berhasil Ditambahkan"; badge keranjang menjadi 1; di keranjang jumlah menjadi "Qty. 10 x Rp 3.500", Subtotal Rp 35.000, Total 35.000 — tanpa pemberitahuan kenaikan jumlah.
- **Bukti:** tidak ada PNG (halaman keranjang butuh login; tugas browser tidak dapat menyimpan tangkapan layar sebagai file) — hasil dicatat di execution-notes IDB-BB-007.

### IDB-BUG-004 Mini-keranjang dan ringkasan tidak refresh — masih reproduksi
- **Langkah:** Hapus item keranjang (tombol ×) tanpa reload halaman.
- **Hasil aktual:** Baris item hilang dan lencana keranjang 0; panel ringkasan tidak lagi tampak secara visual, TETAPI nilai ringkasan lama (Subtotal Rp 35.000, Total 35.000, tombol "Lanjut ke Pembayaran") dan entri Wingko di mini-keranjang ("Qty.10 x3,500") masih tersimpan di DOM halaman; mini-keranjang baru tampil kosong setelah ikon tas diklik ulang. Setelah reload, keranjang terkonfirmasi KOSONG dan ditinggalkan kosong.
- **Catatan:** Tampilan hari ini sedikit berbeda dari 2–3 Des (panel ringkasan tidak lagi tampak visual), tetapi data basi tetap ada — defect tetap reproduksi.
- **Bukti:** tidak ada PNG (alasan sama seperti BUG-003) — hasil dicatat di execution-notes IDB-BB-007.

### IDB-BUG-005 Format harga detail tanpa "Rp" — masih reproduksi
- **Langkah:** Buka https://idbotani.com/produk/detail/wingko-171448.
- **Hasil aktual:** Harga utama Wingko masih "3,500" tanpa awalan "Rp" (di bawahnya "Minimal Order 10 Pc"); produk terkait di bawahnya justru sudah memakai "Rp 3.500". "Dilihat 98 kali" (di kartu beranda sebelumnya 97 kali; naik 1 setelah kunjungan ini).
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-005/step-03-retest-detail-wingko-2026-12-04.png (Microlink; tangkapan ini menunjukkan "Dilihat 97 kali" — kemungkinan cache Microlink, angka live 98 kali)

### IDB-BUG-006 Daftar Produk OJEK tidak tampil — masih reproduksi
- **Langkah:** Buka https://idbotani.com/k/ojek saat login sebagai ramanitiak.
- **Hasil aktual:** Hanya formulir kurir (Instant/Regular, Nama terisi "ramanitia khadifa", No. WhatsApp 085159972206, Alamat Jemput "Pakai Lokasi Saya", Alamat Tujuan "Tukar", Hitung Ongkir, Catatan, Pesan Sekarang) dan History "Belum ada history pemesanan." Tidak ada bagian "Daftar Produk" maupun kolom nama produk/jumlah. Formulir tidak diisi dan tidak dikirim.
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-015/step-02-tanpa-daftar-produk-2026-12-04.png (Microlink tampilan tamu; tampilan saat login diverifikasi langsung di browser)

### IDB-BUG-008 SSO Google gagal di callback — tetap Open, pending klik pengguna
- **Langkah:** Klik tombol "Google" di halaman login.
- **Hasil aktual:** Pemilih akun Google terbuka normal ("Sign in with Google — Choose an account to continue to idbotani.com", menampilkan akun ramanitia khadifa / ramanitiak@gmail.com "Signed out" dan "Use another account"); berhenti di situ, tidak ada akun yang dipilih. Callback belum teruji ulang hari ini.
- **Catatan:** Alur ini sudah pernah dituntaskan Fabian 1 Des ~18:00 WIB (pilih akun sendiri → spanduk "Maaf, Referral google_login Tidak ditemukan, Silahkan coba lagi!"); file laporan + notes-nya ada di repo dan di-mirror ke staging.

### IDB-BUG-009 Login akun belum terdaftar — masih reproduksi
- **Langkah:** Login dengan qa-tidak-terdaftar-2026@example.com (email yang jelas belum terdaftar).
- **Hasil aktual:** Notifikasi merah muda "Gagal! Akun tidak ditemukan didatabase!" (termasuk ejaan "didatabase") dan tidak ada proses lanjutan. Status tetap Open — pesan ini adalah defect-nya, bukan perbaikan.

### Lupa Password — permintaan dikirim, email reset belum terverifikasi
- **Langkah:** Dari halaman login, minta reset dengan email ramanitiak@gmail.com.
- **Hasil aktual:** Situs menampilkan "Permintaan terkirim!, Cek email anda." Tautan reset tidak diklik, password tidak diubah.
- **Pemeriksaan Gmail:** BELUM TERVERIFIKASI. Masuk Gmail terhalang kata sandi Google ramanitiak@gmail.com — agen login melaporkan tidak ada login tersimpan untuk google.com dan tidak ada yang bisa memasukkannya saat run terjadwal. Tab halaman kata sandi Google dibiarkan terbuka sejak 2 Des; pengguna dapat memasukkan kata sandi sendiri di sana lalu memeriksa Gmail (Inbox, Spam, All Mail, cari "idbotani").

## Cek repo
- **Tanggal cek:** 4 Des 2026, 08:42 WIB (GitHub API).
- **Hasil:** TIDAK ADA commit baru dari anggota kelompok sejak upload retest 3 Des. HEAD masih dd7e89b ("Add IDB-BB-015 step 02 evidence 3 Dec 2026 — RAMA NITTIA KHADIFA", 3 Des 2026 01:54 UTC, author ramavailable). Repo 195 commit.
- **Catatan:** IDB-BUG-010 + IDB-BB-019 (Data Bank, Fabian, 2 Des) masih belum di-retest — bukan bagian retest harian ini.

## Tidak dijalankan (sesuai CSV — BLOCKED)
- **IDB-BB-008 Order** — BLOCKED: pesanan sungguhan tidak boleh dibuat di situs live.
- **IDB-BB-009 Tracking** — BLOCKED: perlu ada pesanan uji (tergantung 008).

## Catatan bukti
- Screenshot halaman publik (detail Wingko, /k/ojek) diambil lewat Microlink screenshot API, 4 Des 2026, dan diverifikasi langsung isinya (harga "3,500" tanpa "Rp"; /k/ojek tanpa Daftar Produk).
- Screenshot keranjang (BUG-003/004) tidak tersedia hari ini: halaman butuh login (tidak bisa via Microlink) dan tugas browser tidak dapat menyimpan tangkapan layar sebagai file PNG ke workspace. Hasil dicatat di execution-notes IDB-BB-007; bila perlu PNG, ambil dari Chrome tester.

## Langkah selanjutnya
1. Verifikasi email reset Lupa Password di Gmail (pengguna memasukkan kata sandi Google di tab yang terbuka, atau cek pada run berikutnya bila login Gmail sudah tersedia).
2. Retest IDB-BUG-008 begitu pengguna memilih akun di pemilih akun Google (klik sadar pengguna).
3. Retest harian berikutnya (5 Des): cek 8 bug Open (001–006, 008, 009); bila ada yang Fixed, ubah status di bug report + evidence-index + log dan upload ke repo.
4. Perhatian: Fabian menambahkan IDB-BUG-010 + IDB-BB-019 (Data Bank) — bila diminta, retest mandiri untuk bug baru itu bisa dijadwalkan; bukan bagian retest harian ini.

# Test Execution Log — IdBotani Manual Testing (Retest Pagi)
**Tanggal:** Selasa, 8 Desember 2026, 08:43–08:47 WIB
**Tester:** RAMA NITTIA KHADIFA — 231011403642 — Functional QA Auth (Kelompok 5)
**Objek uji:** https://idbotani.com/ (Website Idbotani, Live Production, Non-Destructive)
**Repo:** https://github.com/MOLAdev20/qa-kelompok-5 (Kelompok 5, kelas V.714)
**Standar:** ISO/IEC/IEEE 29119 (black-box, sesuai test-plan.md repo)
**Sumber test case:** 04-Test-Cases/test-cases.csv (IDB-BB-001 s.d. IDB-BB-018)

Retest pagi lewat cloud browser (login sebagai akun uji ramanitiak, tanpa checkout/pesanan/pembayaran). Situs normal — homepage, detail Wingko, /k/ojek, dan halaman login semua HTTP 200 (dicek via curl 08:42 WIB). Keranjang ditinggalkan kosong, sesi diakhiri logout. Kode OTP tidak ditulis di log ini.

## Ringkasan
- **0 Fixed hari ini — 8 bug Open tetap Open (001–006, 008, 009).** IDB-BUG-007 tetap Fixed (situs normal).
- **IDB-BUG-001, 002 masih reproduksi** — login ulang sebagai ramanitiak (08:43 WIB); tidak ada banner/notifikasi pengiriman kode yang jelas, hanya teks kecil "Kode token yang kami kirimkan ke WA anda." di bawah judul halaman Token (tanpa menyebut email, tanpa status pengiriman); keenam kotak kode OTP tetap terisi otomatis oleh halaman; verifikasi berhasil memakai kode yang tampil di halaman itu, login selesai ke /main.
- **IDB-BUG-003 masih reproduksi** — tambah Wingko qty 1 → popup "Berhasil Ditambahkan" ("Qty : 1 Pcs") tanpa pemberitahuan, tetapi di keranjang Qty 10, Subtotal Rp 35.000, Total 35.000.
- **IDB-BUG-004 masih reproduksi (refresh tertunda)** — setelah hapus tanpa reload, baris item langsung hilang dan badge keranjang langsung 0, tetapi panel ringkasan (Subtotal Rp 35.000, Total 35.000, tombol "Lanjut ke Pembayaran") masih tampil; setelah menunggu ~15 detik panel ringkasan hilang sendiri dan area utama kosong. Jeda persis tidak terukur hari ini (lebih dari 0 detik, paling lambat 15 detik). Mini-keranjang dropdown menampilkan "Wah keranjang belanjaanmu kosong!" dengan benar. Setelah reload keranjang terkonfirmasi KOSONG. Refresh tertunda, bukan langsung — bukan Fixed.
- **IDB-BUG-005 masih reproduksi** — harga detail Wingko tetap "3,500" tanpa "Rp" ("Dilihat 122 kali" kunjungan pertama, 123 kali kunjungan kedua; tangkapan Microlink menunjukkan 121 kali — kemungkinan cache).
- **IDB-BUG-006 masih reproduksi** — /k/ojek saat login tetap tanpa bagian "Daftar Produk".
- **IDB-BUG-009 masih reproduksi** — login akun belum terdaftar (tidakadaakun12345@gmail.com) menampilkan lagi "Gagal! Akun tidak ditemukan didatabase!" lalu halaman beralih ke form Daftar.
- **IDB-BUG-008 tetap Open, pending** — pemilih akun Google terbuka normal (menampilkan ramanitiak@gmail.com dan okinguppy@gmail.com, keduanya "Signed out"), tidak ada akun yang dipilih (butuh klik pengguna); callback belum teruji ulang hari ini.
- **Lupa Password: permintaan reset dikirim lagi** ("Permintaan terkirim!, Cek email anda"); tautan reset tidak diklik, password tidak diubah. **Kedatangan email reset di Gmail BELUM TERVERIFIKASI** — masuk Gmail terhalang kata sandi Google ramanitiak@gmail.com (tidak ada login tersimpan untuk google.com; tab halaman kata sandi dibiarkan terbuka sejak 2 Des, menunggu pengguna memasukkan kata sandi sendiri).
- **IDB-BB-008/009:** tetap BLOCKED (tidak ada pesanan uji di situs live).
- **Observasi kecil:** gambar slider beranda sempat tampak abu-abu saat pertama dimuat, lalu tampil setelah halaman selesai dimuat. Bukan bug baru; hanya dicatat.

## Hasil retest per bug

### IDB-BUG-001 Kode OTP tidak terkirim — masih reproduksi
- **Langkah:** Login ulang sebagai ramanitiak (email ramanitiak@gmail.com), 08:43 WIB.
- **Hasil aktual:** Tidak ada banner/notifikasi terpisah bahwa kode telah dikirim. Yang ada hanya teks kecil di bawah judul halaman Token: "Kode token yang kami kirimkan ke WA anda." — tanpa menyebut email dan tanpa status pengiriman. Login hanya berhasil lewat kode yang tampil di halaman itu. Login berhasil ke /main (header berubah menjadi "Akun", nama "ramanitiak").

### IDB-BUG-002 Kode OTP ditampilkan di halaman verifikasi — masih reproduksi
- **Langkah:** Perhatikan halaman token OTP saat login ulang (diuji dua kali: login awal dan login ulang setelah tes BUG-009).
- **Hasil aktual:** Pada kedua kali login, keenam kotak "Two Factor Code" sudah terisi otomatis oleh halaman saat pertama tampil (sebelum ada interaksi); klik "Proses Token" → verifikasi berhasil memakai kode yang tampil di halaman itu, login selesai ke /main.
- **Catatan:** Perilaku yang diharapkan (kolom form kosong sampai pengguna memasukkan kode dari channel resmi) tidak terjadi — bukan Fixed. Status tetap Open.

### IDB-BUG-003 Kuantitas otomatis naik ke minimal order — masih reproduksi
- **Langkah:** Tambah Wingko ke keranjang saat login dengan Quantity 1.
- **Hasil aktual:** Pop-up "Berhasil Ditambahkan" (Wingko, "Harga : Rp 3.500", "Qty : 1 Pcs") tanpa pemberitahuan kenaikan jumlah; di keranjang jumlah menjadi "Qty 10", "x Rp 3.500", Subtotal Rp 35.000, Total "35.000".
- **Bukti:** tidak ada PNG (halaman keranjang butuh login; tugas browser tidak dapat menyimpan tangkapan layar sebagai file) — hasil dicatat di execution-notes IDB-BB-007.

### IDB-BUG-004 Mini-keranjang dan ringkasan tidak refresh — masih reproduksi
- **Langkah:** Hapus item keranjang (tombol ×) tanpa reload halaman; pengulangan kedua memberi hasil sama (pada pengulangan itu menu "Shop" sempat menutupi tombol × sehingga perlu memindahkan kursor sebelum klik berhasil).
- **Hasil aktual:** Tepat setelah klik ×, baris item Wingko langsung hilang dan lencana keranjang header langsung 0, tetapi panel ringkasan kanan (Status Order "Pending", Berat "0 Gram", Subtotal Rp 35.000, Total "35.000", tombol "Lanjut ke Pembayaran") MASIH tampil. Setelah menunggu ~15 detik tanpa reload, panel ringkasan hilang sendiri dan area utama berubah menjadi "Maaf, Keranjang belanja anda saat ini masih kosong,... Klik Disini Untuk mulai Belanja!"; dropdown mini-keranjang di header yang dibuka setelah hapus menampilkan "Wah keranjang belanjaanmu kosong!". Setelah reload, keranjang terkonfirmasi KOSONG dan ditinggalkan kosong.
- **Catatan:** Jeda hilangnya panel ringkasan hari ini tidak terukur sampai detik persis (lebih dari 0 detik, paling lambat 15 detik — lebih lama dari ~5 detik pada 6 Des dan ~8 detik pada 7 Des); pola tetap sama: refresh tertunda, bukan langsung — defect tetap reproduksi, bukan Fixed. Status panel samping (off-canvas) tidak dilaporkan hari ini.
- **Bukti:** tidak ada PNG (alasan sama seperti BUG-003) — hasil dicatat di execution-notes IDB-BB-007.

### IDB-BUG-005 Format harga detail tanpa "Rp" — masih reproduksi
- **Langkah:** Buka https://idbotani.com/produk/detail/wingko-171448.
- **Hasil aktual:** Harga utama Wingko masih "3,500" tanpa awalan "Rp" (teks persis: "3,500", di bawahnya "Minimal Order 10 Pc", "Stok 10 Pc"); harga coret tertulis "Rp 4.000" dan di keranjang "Rp 3.500"; produk terkait di bawahnya memakai "Rp 3.500". "Dilihat 122 kali" di halaman detail pada kunjungan pertama, naik menjadi "Dilihat 123 kali" pada kunjungan kedua. Data lain: "Sisa 10 produk lagi", Penjual Idbotani Center.
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-005/step-03-retest-detail-wingko-2026-12-08.png (Microlink; tangkapan ini menunjukkan "Dilihat 121 kali" — kemungkinan cache Microlink, angka live 122–123 kali)

### IDB-BUG-006 Daftar Produk OJEK tidak tampil — masih reproduksi
- **Langkah:** Buka https://idbotani.com/k/ojek saat login sebagai ramanitiak.
- **Hasil aktual:** Hanya formulir kurir (tombol Instant/Regular — belum ada yang dipilih, Nama terisi "ramanitiak", No. WhatsApp terisi "085159972206", Alamat Jemput "Klik untuk pilih titik jemput" + tombol "Pakai Lokasi Saya", Alamat Tujuan + tombol "Tukar", tombol "Hitung Ongkir", teks "Pilih kurir dan tujuan untuk menghitung ongkir.", Catatan opsional, tombol "Pesan Sekarang") dan History "Belum ada history pemesanan." Tidak ada bagian "Daftar Produk" maupun kolom nama produk/jumlah. Formulir tidak diisi dan tidak dikirim. Inspeksi HTML live /k/ojek (08:43 WIB): `<select id="kurirJenis">` tetap hanya berisi Instant (value 1) dan Regular (value 2) — jalur pemicu Daftar Produk tetap hilang.
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-015/step-02-tanpa-daftar-produk-2026-12-08.png (Microlink tampilan tamu; tampilan saat login diverifikasi langsung di browser)

### IDB-BUG-008 SSO Google gagal di callback — tetap Open, pending klik pengguna
- **Langkah:** Klik tombol "Google" di halaman login.
- **Hasil aktual:** Pemilih akun Google terbuka normal ("Sign in with Google", "Choose an account to continue to idbotani.com", menampilkan akun ramanitiak@gmail.com dan okinguppy@gmail.com, keduanya "Signed out", serta "Use another account"); berhenti di situ, tidak ada akun yang dipilih. Callback belum teruji ulang hari ini.
- **Catatan:** Alur ini sudah pernah dituntaskan Fabian 1 Des ~18:00 WIB (pilih akun sendiri → spanduk "Maaf, Referral google_login Tidak ditemukan, Silahkan coba lagi!"); file laporan + notes-nya ada di repo dan di-mirror ke staging.

### IDB-BUG-009 Login akun belum terdaftar — masih reproduksi
- **Langkah:** Setelah logout, login dengan tidakadaakun12345@gmail.com (email yang jelas belum terdaftar).
- **Hasil aktual:** Spanduk merah muda "Gagal! Akun tidak ditemukan didatabase!" (termasuk ejaan "didatabase") lalu halaman beralih ke formulir pendaftaran ("Ayo Gabung dan Daftar Sekarang juga!"). Status tetap Open — pesan ini adalah defect-nya, bukan perbaikan.

### Lupa Password — permintaan dikirim, email reset belum terverifikasi
- **Langkah:** Dari halaman login (tab Masuk), klik "Lupa Password?" lalu minta reset dengan email ramanitiak@gmail.com.
- **Hasil aktual:** Situs menampilkan banner hijau "Permintaan terkirim!, Cek email anda." dan halaman beralih ke tab Daftar. Tautan reset tidak diklik, password tidak diubah.
- **Pemeriksaan Gmail:** BELUM TERVERIFIKASI. Masuk Gmail terhalang kata sandi Google ramanitiak@gmail.com — agen login melaporkan tidak ada login tersimpan untuk google.com dan tidak ada yang bisa memasukkannya saat run terjadwal. Tab halaman kata sandi Google dibiarkan terbuka sejak 2 Des; pengguna dapat memasukkan kata sandi sendiri di sana lalu memeriksa Gmail (Inbox, Spam, All Mail, cari "idbotani").

## Cek repo
- **Tanggal cek:** 8 Des 2026, 08:42 WIB (GitHub API).
- **Hasil:** TIDAK ADA commit baru dari anggota kelompok sejak upload retest 7 Des. HEAD masih 7e4add2 ("Add IDB-BB-015 step 02 evidence 7 Dec 2026 — RAMA NITTIA KHADIFA", 7 Des 2026 02:24 UTC) — yaitu upload retest 7 Des sendiri.
- **Catatan:** IDB-BUG-010 + IDB-BB-019 (Data Bank, Fabian, 2 Des) masih belum di-retest — bukan bagian retest harian ini.

## Tidak dijalankan (sesuai CSV — BLOCKED)
- **IDB-BB-008 Order** — BLOCKED: pesanan sungguhan tidak boleh dibuat di situs live.
- **IDB-BB-009 Tracking** — BLOCKED: perlu ada pesanan uji (tergantung 008).

## Catatan bukti
- Screenshot halaman publik (detail Wingko, /k/ojek) diambil lewat Microlink screenshot API, 8 Des 2026, dan diverifikasi langsung isinya (harga "3,500" tanpa "Rp", "Dilihat 121 kali"; /k/ojek tanpa Daftar Produk).
- Screenshot keranjang (BUG-003/004) tidak tersedia hari ini: halaman butuh login (tidak bisa via Microlink) dan tugas browser tidak dapat menyimpan tangkapan layar sebagai file PNG ke workspace. Hasil dicatat di execution-notes IDB-BB-007; bila perlu PNG, ambil dari Chrome tester.

## Langkah selanjutnya
1. Verifikasi email reset Lupa Password di Gmail (pengguna memasukkan kata sandi Google di tab yang terbuka, atau cek pada run berikutnya bila login Gmail sudah tersedia).
2. Retest IDB-BUG-008 begitu pengguna memilih akun di pemilih akun Google (klik sadar pengguna).
3. Retest harian berikutnya (9 Des): cek 8 bug Open (001–006, 008, 009); bila ada yang Fixed, ubah status di bug report + evidence-index + log dan upload ke repo.
4. Perhatian: Fabian menambahkan IDB-BUG-010 + IDB-BB-019 (Data Bank) — bila diminta, retest mandiri untuk bug baru itu bisa dijadwalkan; bukan bagian retest harian ini.

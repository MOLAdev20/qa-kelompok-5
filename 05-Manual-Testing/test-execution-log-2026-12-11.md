# Test Execution Log — IdBotani Manual Testing (Retest Pagi)
**Tanggal:** Jumat, 11 Desember 2026, 08:42–08:52 WIB
**Tester:** RAMA NITTIA KHADIFA — 231011403642 — Functional QA Auth (Kelompok 5)
**Objek uji:** https://idbotani.com/ (Website Idbotani, Live Production, Non-Destructive)
**Repo:** https://github.com/MOLAdev20/qa-kelompok-5 (Kelompok 5, kelas V.714)
**Standar:** ISO/IEC/IEEE 29119 (black-box, sesuai test-plan.md repo)
**Sumber test case:** 04-Test-Cases/test-cases.csv (IDB-BB-001 s.d. IDB-BB-018)

Retest pagi lewat cloud browser (login sebagai akun uji ramanitiak, tanpa checkout/pesanan/pembayaran). Situs normal — homepage, detail Wingko, /k/ojek, dan halaman login semua HTTP 200 (dicek via curl 08:42 WIB; /login 307 redirect normal). Keranjang ditinggalkan kosong, sesi diakhiri logout. Kode OTP tidak ditulis di log ini.

## Ringkasan
- **0 Fixed hari ini — 8 bug Open tetap Open (001–006, 008, 009).** IDB-BUG-007 tetap Fixed (situs normal).
- **IDB-BUG-001, 002 masih reproduksi** — login ulang sebagai ramanitiak (08:45–08:46 WIB); halaman Token hanya menampilkan "Masukkan Token anda. Belum menerima kode token? Kirimkan Ulang" — tidak ada banner/notifikasi pengiriman kode ke WA/email; keenam kotak kode OTP tetap terisi otomatis oleh halaman; verifikasi berhasil memakai kode yang tampil di halaman itu, login selesai ke /main. Catatan: percobaan login pertama sempat tertahan karena tidak ada login tersimpan untuk idbotani.com; percobaan kedua berhasil dengan mengetik email di modal "Masuk ke Akun anda" lalu "Selanjutnya" — login situs ini berbasis OTP, tidak ada kolom kata sandi di modal.
- **IDB-BUG-003 masih reproduksi** — tambah Wingko qty 1 → popup "Berhasil / Produk telah masuk keranjang." (dari listing) dan "Berhasil Ditambahkan" (dari halaman detail, pengulangan kedua), tanpa pemberitahuan; mini-cart menampilkan "Wingko — Qty.10 x Rp 3.500"; di keranjang Qty 10, Subtotal Rp 35.000, Total Rp 35.000. Badge header menunjukkan angka 1 (jumlah jenis item, bukan qty).
- **IDB-BUG-004 masih reproduksi (refresh tertunda, diulang 2 kali)** — pengulangan 1: baris item langsung hilang dan badge keranjang langsung 0, tetapi panel ringkasan masih tampil dan hilang sendiri dalam ≤5 detik. Pengulangan 2: baris item DAN panel ringkasan masih tampil sesaat setelah klik ×, keduanya hilang sendiri dalam ≤3 detik. Setelah reload keranjang terkonfirmasi KOSONG pada kedua pengulangan. Jeda bervariasi antar hari (~5 detik pada 6 Des, ~8 detik pada 7 Des, ~15 detik pada 8 Des, ≤5 detik pada 9 Des, ±15 detik pada 10 Des, ≤5 detik dan ≤3 detik hari ini) — refresh tertunda, bukan langsung — bukan Fixed.
- **IDB-BUG-005 masih reproduksi** — harga detail Wingko tetap "3,500" tanpa "Rp" ("Dilihat 145 kali" pada tangkapan Microlink).
- **IDB-BUG-006 masih reproduksi** — /k/ojek saat login tetap tanpa bagian "Daftar Produk" (pencarian teks "Daftar Produk" di halaman 0 hasil); nama dan No. WhatsApp akun uji terisi otomatis di formulir.
- **IDB-BUG-009 masih reproduksi** — login akun belum terdaftar (tidakadaakun12345@gmail.com) menampilkan lagi "Gagal! Akun tidak ditemukan didatabase!" lalu halaman beralih ke form Daftar.
- **IDB-BUG-008 tetap Open, pending** — pemilih akun Google terbuka normal (menampilkan ramanitiak@gmail.com dan okinguppy@gmail.com, keduanya "Telah logout"), tidak ada akun yang dipilih (butuh klik pengguna); callback belum teruji ulang hari ini. Catatan: pemilih akun yang terbuka normal bukan berarti BUG-008 fixed — defect-nya ada di callback setelah akun dipilih (dikonfirmasi Fabian 1 Des), yang belum teruji ulang.
- **Lupa Password: permintaan reset dikirim lagi** ("Permintaan terkirim!, Cek email anda"); tautan reset tidak diklik, password tidak diubah. **Kedatangan email reset di Gmail AKHIRNYA TERVERIFIKASI — TIDAK SAMPAI dalam jendela pengecekan:** Gmail ramanitiak@gmail.com terbuka langsung (login tersimpan, tidak butuh kata sandi — blokir sejak 2 Des teratasi). Pencarian "idbotani" di Inbox/all mail hanya 1 hasil (undangan GitHub dari Fachriz_aiss, 21 Nov 2026, tentang repo qa-kelompok-5-idbotani — bukan email reset); Spam 0 hasil; pencarian in:anywhere "idbotani" 12 hasil, semuanya tidak terkait; pencarian "reset password" hasil terbaru 24 Sep 2026 (Soundcore). Dicek ulang setelah menunggu ±2 menit (08:52 WIB), email reset tetap tidak ada. Catatan: ini hasil dalam jendela ±2 menit setelah permintaan; kedatangan yang lebih lambat tidak tercakup. Temuan ini konsisten dengan IDB-BUG-001 (kode/pesan tidak terkirim).
- **IDB-BB-008/009:** tetap BLOCKED (tidak ada pesanan uji di situs live).

## Hasil retest per bug

### IDB-BUG-001 Kode OTP tidak terkirim — masih reproduksi
- **Langkah:** Login ulang sebagai ramanitiak (email ramanitiak@gmail.com), 08:45–08:46 WIB.
- **Hasil aktual:** Tidak ada banner/notifikasi terpisah bahwa kode telah dikirim. Halaman Token hanya menampilkan "Masukkan Token anda. Belum menerima kode token? Kirimkan Ulang" dan tombol "Kirimkan Ulang". Login hanya berhasil lewat kode yang tampil di halaman itu. Login berhasil ke /main (header berubah menjadi "Akun", nama "ramanitiak").

### IDB-BUG-002 Kode OTP ditampilkan di halaman verifikasi — masih reproduksi
- **Langkah:** Perhatikan halaman token OTP saat login ulang.
- **Hasil aktual:** Keenam kotak "Two Factor Code" sudah terisi otomatis oleh halaman saat pertama tampil (sebelum ada interaksi); klik "Proses Token" → verifikasi berhasil tanpa mengetik kode, login selesai ke /main.
- **Catatan:** Perilaku yang diharapkan (kolom form kosong sampai pengguna memasukkan kode dari channel resmi) tidak terjadi — bukan Fixed. Status tetap Open.

### IDB-BUG-003 Kuantitas otomatis naik ke minimal order — masih reproduksi
- **Langkah:** Tambah Wingko ke keranjang saat login dengan Quantity 1 (dari listing, lalu pengulangan kedua dari halaman detail).
- **Hasil aktual:** Pop-up SweetAlert "Berhasil" / "Produk telah masuk keranjang." (dari listing) dan "Berhasil Ditambahkan" (dari halaman detail) tanpa pemberitahuan kenaikan jumlah; mini-cart menampilkan "Wingko — Qty.10 x Rp 3.500"; di keranjang jumlah menjadi "Qty 10", "x Rp 3.500", Subtotal Rp 35.000, Total Rp 35.000, Status Order "Pending", Berat "0 Gram", penjual Gudeg Senthong Wetan, "Dikirim dari BOGOR", Pre-order "2 Hari". Badge header menunjukkan angka 1 (jumlah jenis item, bukan qty). Penyebab terkonfirmasi di halaman detail: tertulis "Minimal Order 10 Pc" dan "Harga 3,500 Minimal Order 10 Pc", padahal kolom Quantity default "1".
- **Bukti:** tidak ada PNG (halaman keranjang butuh login; tugas browser tidak dapat menyimpan tangkapan layar sebagai file) — hasil dicatat di execution-notes IDB-BB-007.

### IDB-BUG-004 Mini-keranjang dan ringkasan tidak refresh — masih reproduksi
- **Langkah:** Hapus item keranjang (tombol ×) tanpa reload halaman; pengulangan kedua memberi hasil sama.
- **Hasil aktual (pengulangan 1, 08:47 WIB):** Tepat setelah klik ×, baris item Wingko langsung hilang dan lencana keranjang header langsung 0, tetapi panel ringkasan kanan (Status Order "Pending", Berat "0 Gram", Subtotal Rp 35.000, Total Rp 35.000, tombol "Lanjut ke Pembayaran") MASIH tampil; panel hilang sendiri dalam jeda >0 detik dan ≤5 detik (masih ada pada tampilan 0 detik, sudah hilang pada tampilan +5 detik).
- **Hasil aktual (pengulangan 2, 08:48 WIB):** Tepat setelah klik ×, baris item DAN panel ringkasan masih tampil pada tampilan 0 detik; keduanya hilang sendiri dalam jeda >0 detik dan ≤3 detik (sudah hilang pada tampilan +3 detik).
- **Setelah hapus:** mini-cart yang dibuka menampilkan "Wah keranjang belanjaanmu kosong!" dengan badge 0. Setelah reload, keranjang terkonfirmasi KOSONG pada kedua pengulangan ("Maaf, Keranjang belanja anda saat ini masih kosong,...") dan ditinggalkan kosong.
- **Catatan:** Jeda hilangnya panel ringkasan bervariasi antar hari (~5 detik pada 6 Des, ~8 detik pada 7 Des, ~15 detik pada 8 Des, ≤5 detik pada 9 Des, ±15 detik pada 10 Des, ≤5 detik dan ≤3 detik hari ini); pola tetap sama: refresh tertunda, bukan langsung — defect tetap reproduksi, bukan Fixed.
- **Bukti:** tidak ada PNG (alasan sama seperti BUG-003) — hasil dicatat di execution-notes IDB-BB-007.

### IDB-BUG-005 Format harga detail tanpa "Rp" — masih reproduksi
- **Langkah:** Buka https://idbotani.com/produk/detail/wingko-171448.
- **Hasil aktual:** Harga utama Wingko masih "3,500" tanpa awalan "Rp" (teks persis: "3,500", di bawahnya "Minimal Order 10 Pc", "Stok 10 Pc"); produk terkait di bawahnya memakai "Rp 3.500". "Dilihat 145 kali" pada tangkapan Microlink.
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-005/step-03-retest-detail-wingko-2026-12-11.png (Microlink; tangkapan ini menunjukkan "Dilihat 145 kali")

### IDB-BUG-006 Daftar Produk OJEK tidak tampil — masih reproduksi
- **Langkah:** Buka https://idbotani.com/k/ojek saat login sebagai ramanitiak.
- **Hasil aktual:** Hanya "Pesan Layanan Kurir" (Instant/Regular, Nama lengkap "ramanitiak", No. WhatsApp terisi otomatis, Alamat Jemput/Tujuan, Hitung Ongkir, Catatan, "Pesan Sekarang") dan "History Pemesanan" ("Belum ada history pemesanan."); tidak ada bagian "Daftar Produk" (pencarian teks "Daftar Produk" di halaman 0 hasil). Formulir tidak diisi dan tidak dikirim.
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-015/step-02-tanpa-daftar-produk-2026-12-11.png (Microlink tampilan tamu; tampilan saat login diverifikasi langsung di browser)

### IDB-BUG-008 SSO Google gagal di callback — tetap Open, pending klik pengguna
- **Langkah:** Klik tombol "Google" di halaman login.
- **Hasil aktual:** Pemilih akun Google terbuka normal ("Sign in with Google", "Choose an account to continue to idbotani.com", menampilkan akun ramanitiak@gmail.com dan okinguppy@gmail.com, keduanya "Telah logout", serta "Gunakan akun lain"; redirect_uri https://idbotani.com/google_login); berhenti di situ, tidak ada akun yang dipilih. Callback belum teruji ulang hari ini.
- **Catatan:** Pemilih akun yang terbuka normal bukan berarti BUG-008 fixed — defect yang dilaporkan (spanduk "Maaf, Referral google_login Tidak ditemukan, Silahkan coba lagi!") terjadi di callback SETELAH akun dipilih, dan itu sudah pernah dituntaskan Fabian 1 Des ~18:00 WIB. File laporan + notes-nya ada di repo dan di-mirror ke staging.

### IDB-BUG-009 Login akun belum terdaftar — masih reproduksi
- **Langkah:** Setelah logout, login dengan tidakadaakun12345@gmail.com (email yang jelas belum terdaftar).
- **Hasil aktual:** Spanduk merah muda dengan teks merah persis "Gagal! Akun tidak ditemukan didatabase!" (termasuk ejaan "didatabase") lalu halaman beralih ke https://idbotani.com/auth/login yang menampilkan formulir pendaftaran ("Ayo Gabung dan Daftar Sekarang juga!"). Status tetap Open — pesan ini adalah defect-nya, bukan perbaikan.

### Lupa Password — permintaan dikirim, email reset TIDAK DITEMUKAN di Gmail (terverifikasi)
- **Langkah:** Dari halaman login (tab Masuk), klik "Lupa Password?" lalu minta reset dengan email ramanitiak@gmail.com (08:50 WIB).
- **Hasil aktual:** Situs menampilkan banner hijau "Permintaan terkirim!, Cek email anda." dan halaman beralih ke tab Daftar. Tautan reset tidak diklik, password tidak diubah.
- **Pemeriksaan Gmail (08:50–08:52 WIB):** Gmail ramanitiak@gmail.com terbuka langsung — login tersimpan, tidak butuh kata sandi (blokir sejak 2 Des teratasi). Pencarian "idbotani": Inbox/all mail hanya 1 hasil — undangan GitHub dari Fachriz_aiss tanggal 21 Nov 2026 tentang repositori qa-kelompok-5-idbotani, bukan email reset IdBotani. Spam: 0 hasil. Pencarian in:anywhere "idbotani": 12 hasil, semuanya tidak terkait (GitHub, Anthropic, wondr, Instagram, dll.), tanpa email reset IdBotani. Pencarian "reset password": hasil terbaru 24 Sep 2026 (Soundcore), tidak ada email IdBotani tanggal 11 Des 2026. Dicek ulang setelah menunggu ±2 menit (08:52 WIB) — email reset tetap tidak ada. Kesimpulan: email reset tidak sampai dalam jendela ±2 menit; kedatangan yang lebih lambat tidak tercakup. Temuan ini konsisten dengan IDB-BUG-001 (pesan/kode tidak terkirim ke email).

## Cek repo
- **Tanggal cek:** 11 Des 2026, 08:42 WIB (GitHub API).
- **Hasil:** TIDAK ADA commit baru dari anggota kelompok sejak upload retest 10 Des. HEAD masih 469ece7 ("Add IDB-BB-015 step 02 evidence 10 Dec 2026 — RAMA NITTIA KHADIFA", 10 Des 2026 01:59 UTC) — yaitu upload retest 10 Des sendiri.
- **Catatan:** IDB-BUG-010 + IDB-BB-019 (Data Bank, Fabian, 2 Des) masih belum di-retest — bukan bagian retest harian ini.

## Tidak dijalankan (sesuai CSV — BLOCKED)
- **IDB-BB-008 Order** — BLOCKED: pesanan sungguhan tidak boleh dibuat di situs live.
- **IDB-BB-009 Tracking** — BLOCKED: perlu ada pesanan uji (tergantung 008).

## Catatan bukti
- Screenshot halaman publik (detail Wingko, /k/ojek) diambil lewat Microlink screenshot API, 11 Des 2026, dan diverifikasi langsung isinya (harga "3,500" tanpa "Rp", "Dilihat 145 kali"; /k/ojek tanpa Daftar Produk).
- Screenshot keranjang (BUG-003/004) tidak tersedia hari ini: halaman butuh login (tidak bisa via Microlink) dan tugas browser tidak dapat menyimpan tangkapan layar sebagai file PNG ke workspace. Hasil dicatat di execution-notes IDB-BB-007; bila perlu PNG, ambil dari Chrome tester.

## Langkah selanjutnya
1. Email reset Lupa Password kini TERVERIFIKASI tidak sampai (jendela ±2 menit) — laporkan ke dev sebagai bukti pendukung IDB-BUG-001; bila ada permintaan reset berikutnya, ulangi cek Gmail dengan jendela tunggu yang sama.
2. Retest IDB-BUG-008 begitu pengguna memilih akun di pemilih akun Google (klik sadar pengguna).
3. Retest harian berikutnya (12 Des): cek 8 bug Open (001–006, 008, 009); bila ada yang Fixed, ubah status di bug report + evidence-index + log dan upload ke repo.
4. Perhatian: Fabian menambahkan IDB-BUG-010 + IDB-BB-019 (Data Bank) — bila diminta, retest mandiri untuk bug baru itu bisa dijadwalkan; bukan bagian retest harian ini.

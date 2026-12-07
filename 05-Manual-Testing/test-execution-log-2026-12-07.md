# Test Execution Log — IdBotani Manual Testing (Retest Pagi)
**Tanggal:** Senin, 7 Desember 2026, 08:43–08:52 WIB
**Tester:** RAMA NITTIA KHADIFA — 231011403642 — Functional QA Auth (Kelompok 5)
**Objek uji:** https://idbotani.com/ (Website Idbotani, Live Production, Non-Destructive)
**Repo:** https://github.com/MOLAdev20/qa-kelompok-5 (Kelompok 5, kelas V.714)
**Standar:** ISO/IEC/IEEE 29119 (black-box, sesuai test-plan.md repo)
**Sumber test case:** 04-Test-Cases/test-cases.csv (IDB-BB-001 s.d. IDB-BB-018)

Retest pagi lewat cloud browser (login sebagai akun uji ramanitiak, tanpa checkout/pesanan/pembayaran). Situs normal — homepage, detail Wingko, /k/ojek, dan halaman login semua HTTP 200 (dicek via curl 08:42 WIB). Keranjang ditinggalkan kosong, sesi diakhiri logout. Kode OTP tidak ditulis di log ini.

## Ringkasan
- **0 Fixed hari ini — 8 bug Open tetap Open (001–006, 008, 009).** IDB-BUG-007 tetap Fixed (situs normal).
- **IDB-BUG-001, 002 masih reproduksi** — login ulang sebagai ramanitiak (08:47 WIB); tidak ada pemberitahuan pengiriman kode ke WA/email; keenam kotak kode OTP tetap terisi otomatis oleh halaman; verifikasi berhasil memakai kode yang tampil di halaman itu, login selesai ke /main.
- **IDB-BUG-003 masih reproduksi** — tambah Wingko qty 1 → keranjang Qty. 10 x Rp 3.500, Total Rp 35.000 tanpa pemberitahuan.
- **IDB-BUG-004 masih reproduksi (nuansa sama seperti 6 Des)** — setelah hapus tanpa reload, baris item langsung hilang tetapi panel ringkasan (Subtotal Rp 35.000, Total 35.000, tombol "Lanjut ke Pembayaran") masih tampil; setelah jeda ~8 detik panel ringkasan hilang sendiri dan area utama kosong, TETAPI panel samping di halaman masih memuat Wingko "Qty.10 x3,500" sampai reload. Setelah reload keranjang terkonfirmasi KOSONG. Refresh tertunda, bukan langsung — bukan Fixed.
- **IDB-BUG-005 masih reproduksi** — harga detail Wingko tetap "3,500" tanpa "Rp" ("Dilihat 115 kali" live; tangkapan Microlink menunjukkan 111 kali — kemungkinan cache).
- **IDB-BUG-006 masih reproduksi** — /k/ojek saat login tetap tanpa bagian "Daftar Produk".
- **IDB-BUG-009 masih reproduksi** — login akun belum terdaftar menampilkan lagi "Gagal! Akun tidak ditemukan didatabase!" (termasuk ejaan "didatabase"); diuji dua kali, hasil identik.
- **IDB-BUG-008 tetap Open, pending** — pemilih akun Google terbuka normal (diuji dua kali), tidak ada akun yang dipilih (butuh klik pengguna); callback belum teruji ulang hari ini.
- **Lupa Password: permintaan reset dikirim lagi** ("Permintaan terkirim!, Cek email anda"); tautan reset tidak diklik, password tidak diubah. **Kedatangan email reset di Gmail BELUM TERVERIFIKASI** — masuk Gmail terhalang kata sandi Google ramanitiak@gmail.com (tidak ada login tersimpan untuk google.com; tab halaman kata sandi dibiarkan terbuka sejak 2 Des, menunggu pengguna memasukkan kata sandi sendiri).
- **IDB-BB-008/009:** tetap BLOCKED (tidak ada pesanan uji di situs live).
- **Observasi lencana keranjang TERKONFIRMASI:** saat keranjang berisi 10 Wingko, lencana keranjang header menampilkan "1" (lonceng "0", keranjang "1" — terverifikasi lewat perbesaran area header) — sama seperti 5 Des. Observasi 6 Des ("0" saat berisi) tidak terulang; kemungkinan pada 6 Des yang terbaca adalah lencana lonceng, bukan lencana keranjang. Bukan bug baru; observasi ditutup.

## Hasil retest per bug

### IDB-BUG-001 Kode OTP tidak terkirim — masih reproduksi
- **Langkah:** Login ulang sebagai ramanitiak (email ramanitiak@gmail.com), 08:47 WIB.
- **Hasil aktual:** Tidak ada pemberitahuan pengiriman kode ke WA/email; halaman Token hanya menampilkan "Masukkan Token anda. Belum menerima kode token? Kirimkan Ulang". Login hanya berhasil lewat kode yang tampil di halaman itu. Login berhasil ke /main.
- **Catatan proses:** Percobaan login pertama terblokir karena agen login tidak menemukan login tersimpan untuk idbotani.com; login diulang hanya dengan memasukkan email akun uji (alur situs ini setelah email langsung ke halaman Token/OTP, tanpa kolom kata sandi) dan berhasil ke /main. Tidak ada kata sandi yang dimasukkan.

### IDB-BUG-002 Kode OTP ditampilkan di halaman verifikasi — masih reproduksi
- **Langkah:** Perhatikan halaman token OTP saat login ulang.
- **Hasil aktual:** Keenam kotak "Two Factor Code" sudah terisi otomatis oleh halaman saat pertama tampil; klik "Proses Token" → verifikasi berhasil memakai kode yang tampil di halaman itu, login selesai ke /main.
- **Catatan:** Perilaku yang diharapkan (kolom form kosong sampai pengguna memasukkan kode dari channel resmi) tidak terjadi — bukan Fixed. Status tetap Open.

### IDB-BUG-003 Kuantitas otomatis naik ke minimal order — masih reproduksi
- **Langkah:** Tambah Wingko ke keranjang saat login dengan Quantity 1.
- **Hasil aktual:** Pop-up "Berhasil Ditambahkan" (Wingko, "Qty.10 x3,500") tanpa pemberitahuan kenaikan jumlah; di keranjang jumlah menjadi "Qty 10", "x Rp 3.500", Subtotal Rp 35.000, Total "35.000", Berat "1 Kg", Status Order "Pending".
- **Bukti:** tidak ada PNG (halaman keranjang butuh login; tugas browser tidak dapat menyimpan tangkapan layar sebagai file) — hasil dicatat di execution-notes IDB-BB-007.

### IDB-BUG-004 Mini-keranjang dan ringkasan tidak refresh — masih reproduksi
- **Langkah:** Hapus item keranjang (tombol ×) tanpa reload halaman.
- **Hasil aktual:** Tepat setelah klik ×, baris item Wingko langsung hilang, tetapi panel ringkasan kanan (Status Order "Pending", Berat "0 Gram", Subtotal Rp 35.000, Total "35.000", tombol "Lanjut ke Pembayaran") MASIH tampil. Setelah jeda ~8 detik tanpa reload, panel ringkasan hilang sendiri dan area utama berubah menjadi "Maaf, Keranjang belanja anda saat ini masih kosong,... Klik Disini Untuk mulai Belanja!"; dropdown mini-keranjang di header yang dibuka setelah hapus menampilkan "Wah keranjang belanjaanmu kosong!". TETAPI panel samping di halaman masih memuat Wingko "Qty.10 x3,500" sampai halaman dimuat ulang. Setelah reload, keranjang terkonfirmasi KOSONG dan ditinggalkan kosong.
- **Catatan:** Pola sama seperti 6 Des (ringkasan membersihkan diri setelah jeda, bukan langsung; data basi tetap ada sampai reload) — defect tetap reproduksi, bukan Fixed.
- **Bukti:** tidak ada PNG (alasan sama seperti BUG-003) — hasil dicatat di execution-notes IDB-BB-007.

### IDB-BUG-005 Format harga detail tanpa "Rp" — masih reproduksi
- **Langkah:** Buka https://idbotani.com/produk/detail/wingko-171448.
- **Hasil aktual:** Harga utama Wingko masih "3,500" tanpa awalan "Rp" (teks persis: "3,500 /Pc", di bawahnya "Minimal Order 10 Pc", "Stok 10 Pc"); produk terkait di bawahnya justru sudah memakai "Rp 3.500". "Dilihat 115 kali" di halaman detail saat login (sebelum login 113 kali — penghitung bertambah setiap kunjungan). Kartu Wingko di beranda menampilkan "Rp 3.500" lengkap dengan "Rp".
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-005/step-03-retest-detail-wingko-2026-12-07.png (Microlink; tangkapan ini menunjukkan "Dilihat 111 kali" — kemungkinan cache Microlink, angka live 115 kali)

### IDB-BUG-006 Daftar Produk OJEK tidak tampil — masih reproduksi
- **Langkah:** Buka https://idbotani.com/k/ojek saat login sebagai ramanitiak.
- **Hasil aktual:** Hanya formulir kurir (Instant/Regular, Nama lengkap terisi ramanitiak, No. WhatsApp terisi 085159972206, Alamat Jemput/Tujuan, Hitung Ongkir, Catatan, Pesan Sekarang) dan History "Belum ada history pemesanan." Tidak ada bagian "Daftar Produk" maupun kolom nama produk/jumlah. Formulir tidak diisi dan tidak dikirim. Tampilan yang sama juga terlihat saat belum login.
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-015/step-02-tanpa-daftar-produk-2026-12-07.png (Microlink tampilan tamu; tampilan saat login diverifikasi langsung di browser)

### IDB-BUG-008 SSO Google gagal di callback — tetap Open, pending klik pengguna
- **Langkah:** Klik tombol "Google" di halaman login (diuji dua kali).
- **Hasil aktual:** Pemilih akun Google terbuka normal ("Choose an account to continue to idbotani.com", menampilkan akun ramanitia khadifa "Signed out" dan "Use another account"); berhenti di situ, tidak ada akun yang dipilih. Callback belum teruji ulang hari ini.
- **Catatan:** Alur ini sudah pernah dituntaskan Fabian 1 Des ~18:00 WIB (pilih akun sendiri → spanduk "Maaf, Referral google_login Tidak ditemukan, Silahkan coba lagi!"); file laporan + notes-nya ada di repo dan di-mirror ke staging.

### IDB-BUG-009 Login akun belum terdaftar — masih reproduksi
- **Langkah:** Login dengan qa-tidak-terdaftar-2026@example.com (email yang jelas belum terdaftar), diuji dua kali (sebelum dan sesudah login ulang, hasil identik).
- **Hasil aktual:** URL tetap https://idbotani.com/auth/login; spanduk merah muda "Gagal! Akun tidak ditemukan didatabase!" (termasuk ejaan "didatabase") lalu halaman beralih ke formulir pendaftaran ("Ayo Gabung dan Daftar Sekarang juga!"). Status tetap Open — pesan ini adalah defect-nya, bukan perbaikan.

### Lupa Password — permintaan dikirim, email reset belum terverifikasi
- **Langkah:** Dari halaman login, minta reset dengan email ramanitiak@gmail.com.
- **Hasil aktual:** Situs menampilkan "Permintaan terkirim!, Cek email anda." Tautan reset tidak diklik, password tidak diubah.
- **Pemeriksaan Gmail:** BELUM TERVERIFIKASI. Masuk Gmail terhalang kata sandi Google ramanitiak@gmail.com — agen login melaporkan tidak ada login tersimpan untuk google.com dan tidak ada yang bisa memasukkannya saat run terjadwal. Tab halaman kata sandi Google dibiarkan terbuka sejak 2 Des; pengguna dapat memasukkan kata sandi sendiri di sana lalu memeriksa Gmail (Inbox, Spam, All Mail, cari "idbotani").

## Cek repo
- **Tanggal cek:** 7 Des 2026, 08:42 WIB (GitHub API).
- **Hasil:** TIDAK ADA commit baru dari anggota kelompok sejak upload retest 6 Des. HEAD masih 38503be ("Update bug report retest 6 Dec 2026 — RAMA NITTIA KHADIFA", 6 Des 2026 02:09 UTC) — yaitu upload retest 6 Des sendiri.
- **Catatan:** IDB-BUG-010 + IDB-BB-019 (Data Bank, Fabian, 2 Des) masih belum di-retest — bukan bagian retest harian ini.

## Tidak dijalankan (sesuai CSV — BLOCKED)
- **IDB-BB-008 Order** — BLOCKED: pesanan sungguhan tidak boleh dibuat di situs live.
- **IDB-BB-009 Tracking** — BLOCKED: perlu ada pesanan uji (tergantung 008).

## Catatan bukti
- Screenshot halaman publik (detail Wingko, /k/ojek) diambil lewat Microlink screenshot API, 7 Des 2026, dan diverifikasi langsung isinya (harga "3,500" tanpa "Rp", "Dilihat 111 kali"; /k/ojek tanpa Daftar Produk).
- Screenshot keranjang (BUG-003/004) tidak tersedia hari ini: halaman butuh login (tidak bisa via Microlink) dan tugas browser tidak dapat menyimpan tangkapan layar sebagai file PNG ke workspace. Hasil dicatat di execution-notes IDB-BB-007; bila perlu PNG, ambil dari Chrome tester.

## Langkah selanjutnya
1. Verifikasi email reset Lupa Password di Gmail (pengguna memasukkan kata sandi Google di tab yang terbuka, atau cek pada run berikutnya bila login Gmail sudah tersedia).
2. Retest IDB-BUG-008 begitu pengguna memilih akun di pemilih akun Google (klik sadar pengguna).
3. Retest harian berikutnya (8 Des): cek 8 bug Open (001–006, 008, 009); bila ada yang Fixed, ubah status di bug report + evidence-index + log dan upload ke repo.
4. Perhatian: Fabian menambahkan IDB-BUG-010 + IDB-BB-019 (Data Bank) — bila diminta, retest mandiri untuk bug baru itu bisa dijadwalkan; bukan bagian retest harian ini.

# Test Execution Log — IdBotani Manual Testing (Retest Pagi)
**Tanggal:** Selasa, 22 Desember 2026, 08:43–08:50 WIB
**Tester:** RAMA NITTIA KHADIFA — 231011403642 — Functional QA Auth (Kelompok 5)
**Objek uji:** https://idbotani.com/ (Website Idbotani, Live Production, Non-Destructive)
**Repo:** https://github.com/MOLAdev20/qa-kelompok-5 (Kelompok 5, kelas V.714)
**Standar:** ISO/IEC/IEEE 29119 (black-box, sesuai test-plan.md repo)
**Sumber test case:** 04-Test-Cases/test-cases.csv (IDB-BB-001 s.d. IDB-BB-018)

Retest pagi lewat cloud browser (login sebagai akun uji ramanitiak, tanpa checkout/pesanan/pembayaran). Situs normal — homepage tampil normal (judul tab "Idbotani : Belanja mudah produk UMKM", bukan 403; kartu Wingko "Rp 3.500", "Dilihat 202 kali"). Keranjang ditinggalkan kosong, sesi diakhiri logout (terverifikasi 08:49 WIB). Kode OTP tidak ditulis di log ini.

## Ringkasan
- **0 Fixed hari ini — 8 bug Open tetap Open (001–006, 008, 009).** IDB-BUG-007 tetap Fixed (situs normal).
- **IDB-BUG-001, 002 masih reproduksi** — halaman Token hanya "Masukkan Token anda. Belum menerima kode token? Kirimkan Ulang", tanpa banner pengiriman; keenam kotak OTP terisi otomatis dan kode tampil di halaman itu sendiri; login berhasil ke /main memakai kode yang tampil di halaman.
- **IDB-BUG-003 masih reproduksi** — qty 1 → popup "Berhasil Ditambahkan" / "Produk Wingko berhasil ditambahkan ke keranjang Anda!" tanpa pemberitahuan minimal order; mini-cart "Qty. 10 x 3,500", Subtotal "Rp. 35.000"; keranjang Qty 10, harga satuan "x Rp 3.500", Subtotal Rp 35.000, Total "35.000" (tanpa "Rp"), Status Order Pending, Berat 0 Gram; badge header 1.
- **IDB-BUG-004 masih reproduksi (refresh tertunda, diulang 2 kali)** — siklus 1: sesaat setelah klik × area utama sudah "Wah keranjang belanjaanmu kosong!" dan badge 0, tetapi panel ringkasan masih tampil; pada pemeriksaan +3 detik ringkasan sudah hilang dan tidak muncul lagi sampai pengamatan ±10 detik tanpa reload. Siklus 2: ringkasan masih tampil sesaat setelah klik, sudah hilang pada pemeriksaan +1 detik berikutnya (granularitas pengukuran ±1–3 detik), tidak muncul lagi sampai ±10 detik tanpa reload. Kedua siklus: drawer visual kosong, tetapi konten drawer/DOM masih memuat Wingko usang "Qty. 10 x 3,500", "Subtotal Rp. 35.000" sampai reload. Jeda bervariasi antar hari (~5 detik 6 Des, ~8 detik 7 Des, ~15 detik 8 Des, ≤5 detik 9 Des, ±15 detik 10 Des, ≤5/≤3 detik 11 Des, ±1 detik 12 Des, ±1–3 detik 13 Des, ±2 detik 14 Des, ±2,1 detik 15 Des, ≤20 detik 16 Des, ≤15 detik 17 Des, ≤20 detik 18 Des, mulai memudar ±0,5 detik 19 Des, stabil hilang ±1,23 detik 20 Des, berkedip lalu stabil hilang ±1,2 detik 21 Des, hilang dalam ±1–3 detik hari ini) — bukan Fixed. Setelah reload keranjang benar-benar kosong tanpa sisa panel ringkasan.
- **IDB-BUG-005 masih reproduksi** — harga detail Wingko tetap "3,500" tanpa "Rp" ("Dilihat 203 kali" tangkapan Microlink; live 204 kali, naik 205 kali pada reload, 206 kali pada kunjungan siklus kedua; kartu homepage 202 kali, "Rp 3.500"). Kartu produk di homepage dan "Produk Terkait" ("Rp 3.500") memakai "Rp" — perbedaan format detail vs kartu tetap ada.
- **IDB-BUG-006 masih reproduksi** — /k/ojek saat login tetap tanpa "Daftar Produk"; halaman menampilkan "Pesan Layanan Kurir" (Instant/Regular, nama dan No. WhatsApp terisi otomatis), "Alamat Jemput", "Alamat Tujuan", dan "History Pemesanan" ("Belum ada history pemesanan.").
- **IDB-BUG-008 tetap Open, pending** — pemilih akun Google terbuka normal ("Pilih akun", "Lanjutkan ke idbotani.com"; ramanitiak@gmail.com dan okinguppy@gmail.com "Telah logout", "Gunakan akun lain"), tidak ada akun dipilih; callback belum teruji ulang.
- **IDB-BUG-009 tetap Open** — banner tetap teks lama "Gagal! Akun tidak ditemukan didatabase!" (sama seperti 13–21 Des; teks membaik 12 Des tidak bertahan).
- **Lupa Password: email reset TETAP TIDAK SAMPAI** — permintaan dikirim lagi 08.45 WIB ("Permintaan terkirim!" / "Cek email anda."); Gmail dicek 08:49 WIB (±4 menit): pencarian "idbotani" 1 hasil (undangan GitHub Fachriz_aiss, 21 Nov 2026), from:idbotani 0 hasil, Spam 9 email tanpa IdBotani. Password tidak diubah.
- **IDB-BB-008/009:** tetap BLOCKED (tidak ada pesanan uji di situs live).

## Hasil retest per bug

### IDB-BUG-001 Kode OTP tidak terkirim — masih reproduksi
- **Langkah:** Login ulang sebagai ramanitiak (08:45–08:46 WIB).
- **Hasil aktual:** Tidak ada banner/notifikasi pengiriman kode ke WA/email; halaman Token hanya "Masukkan Token anda. Belum menerima kode token? Kirimkan Ulang". Login berhasil ke /main lewat kode yang tampil di halaman. Email reset Lupa Password juga tetap tidak sampai di Gmail (jendela ±4 menit).

### IDB-BUG-002 Kode OTP ditampilkan di halaman verifikasi — masih reproduksi
- **Hasil aktual:** Keenam kotak OTP sudah terisi otomatis saat halaman Token pertama tampil dan kode tampil di halaman itu sendiri; verifikasi berhasil tanpa mengetik kode. Status tetap Open.

### IDB-BUG-003 Kuantitas otomatis naik ke minimal order — masih reproduksi
- **Hasil aktual:** Tambah Wingko Quantity 1 → popup "Berhasil Ditambahkan" tanpa pemberitahuan; mini-cart "Qty. 10 x 3,500", Subtotal "Rp. 35.000"; keranjang Qty 10, harga satuan "x Rp 3.500", Subtotal Rp 35.000, Total "35.000", Status Order Pending, Berat 0 Gram. Badge header 1.
- **Bukti:** tidak ada PNG (halaman keranjang butuh login) — dicatat di execution-notes IDB-BB-007.

### IDB-BUG-004 Mini-keranjang dan ringkasan tidak refresh — masih reproduksi
- **Hasil aktual (diulang 2 kali, 08:47–08:48 WIB):** Siklus 1: sesaat setelah klik × area utama sudah "Wah keranjang belanjaanmu kosong!" dan badge 0, tetapi panel ringkasan (Pending, 0 Gram, Rp35.000, Total 35.000) masih tampil; pada pemeriksaan +3 detik ringkasan sudah hilang, tidak muncul lagi sampai ±10 detik tanpa reload. Siklus 2: ringkasan masih tampil sesaat setelah klik, sudah hilang pada pemeriksaan +1 detik berikutnya (granularitas ±1–3 detik), tidak muncul lagi sampai ±10 detik tanpa reload. Kedua siklus: drawer visual kosong, tetapi konten drawer/DOM masih memuat "Qty. 10 x 3,500", "Subtotal Rp. 35.000" sampai reload. Setelah reload (08:48 WIB) keranjang kosong dan ditinggalkan kosong tanpa sisa panel ringkasan.
- **Bukti:** tidak ada PNG (alasan sama) — dicatat di execution-notes IDB-BB-007.

### IDB-BUG-005 Format harga detail tanpa "Rp" — masih reproduksi
- **Hasil aktual:** Harga utama "3,500" tanpa "Rp"; "Minimal Order 10 Pc", "Stok 10 Pc", "Dilihat 203 kali" (Microlink), 204–206 kali live.
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-005/step-03-retest-detail-wingko-2026-12-22.png (Microlink)

### IDB-BUG-006 Daftar Produk OJEK tidak tampil — masih reproduksi
- **Hasil aktual:** /k/ojek saat login: "Pesan Layanan Kurir" (Instant/Regular, nama dan No. WhatsApp terisi otomatis), "Alamat Jemput", "Alamat Tujuan", "History Pemesanan" ("Belum ada history pemesanan."); tidak ada "Daftar Produk". Formulir tidak diisi/dikirim.
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-015/step-02-tanpa-daftar-produk-2026-12-22.png (Microlink tampilan tamu; tampilan saat login diverifikasi langsung di browser)

### IDB-BUG-008 SSO Google gagal di callback — tetap Open, pending klik pengguna
- **Hasil aktual:** Pemilih akun Google terbuka normal ("Pilih akun", "Lanjutkan ke idbotani.com"; ramanitiak@gmail.com dan okinguppy@gmail.com "Telah logout", "Gunakan akun lain"); tidak ada akun dipilih. Callback belum teruji ulang.

### IDB-BUG-009 Login akun belum terdaftar — tetap Open
- **Hasil aktual:** Login qa-tidak-terdaftar-20261222@example.com menampilkan banner "Gagal! Akun tidak ditemukan didatabase!" — sama seperti 13–21 Des; teks membaik 12 Des ("Email atau No. Handphone tidak terdaftar, silahkan daftar terlebih dahulu!") tidak tampil. Kebocoran status akun tetap ada.

### Lupa Password — email reset tetap tidak sampai (terverifikasi)
- **Hasil aktual:** Banner "Permintaan terkirim!" / "Cek email anda."; Gmail dicek 08:49 WIB: pencarian "idbotani" 1 hasil (undangan GitHub Fachriz_aiss, 21 Nov 2026), from:idbotani 0 hasil, Spam 9 email tanpa IdBotani — email reset tidak ada. Tautan reset tidak diklik, password tidak diubah.

## Cek repo
- **Tanggal cek:** 22 Des 2026, ±08:42 WIB (GitHub API, daftar commit master).
- **Hasil:** Tidak ada commit baru dari anggota kelompok sejak upload retest 21 Des — HEAD tetap 6858008 (upload retest 21 Des oleh RAMA NITTIA KHADIFA, 418 commit); commit teratas semuanya dari ramavailable bertanggal 21 Des 2026.
- **Catatan:** IDB-BUG-010 + IDB-BB-019 (Data Bank, Fabian) masih belum di-retest — bukan bagian retest harian ini.

## Tidak dijalankan (sesuai CSV — BLOCKED)
- **IDB-BB-008 Order** — BLOCKED: pesanan sungguhan tidak boleh dibuat di situs live.
- **IDB-BB-009 Tracking** — BLOCKED: perlu ada pesanan uji (tergantung 008).

## Catatan bukti
- Screenshot halaman publik detail Wingko dan /k/ojek via Microlink, diverifikasi langsung isinya (detail: "3,500" tanpa "Rp", "Dilihat 203 kali"; /k/ojek tampilan tamu tanpa "Daftar Produk" — tampilan saat login diverifikasi langsung di browser).
- Screenshot keranjang tidak tersedia (butuh login; browser tidak dapat menyimpan PNG) — dicatat di execution-notes IDB-BB-007; bila perlu PNG, ambil dari Chrome tester.

## Langkah selanjutnya
1. Retest IDB-BUG-008 begitu pengguna memilih akun di pemilih akun Google.
2. Pantau IDB-BUG-009: teks pesan berubah-ubah antar hari (membaik 12 Des, kembali lama 13–22 Des) — catat pola ini untuk laporan akhir.
3. Retest harian berikutnya (23 Des): cek 8 bug Open (001–006, 008, 009).

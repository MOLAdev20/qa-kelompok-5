# Test Execution Log — IdBotani Manual Testing (Retest Sore)
**Tanggal:** Selasa, 1 Desember 2026, 21:14–21:17 WIB
**Tester:** RAMA NITTIA KHADIFA — 231011403642 — Functional QA Auth (Kelompok 5)
**Objek uji:** https://idbotani.com/ (Website Idbotani, Live Production, Non-Destructive)
**Repo:** https://github.com/MOLAdev20/qa-kelompok-5 (Kelompok 5, kelas V.714)
**Standar:** ISO/IEC/IEEE 29119 (black-box, sesuai test-plan.md repo)
**Sumber test case:** 04-Test-Cases/test-cases.csv (IDB-BB-001 s.d. IDB-BB-018)

Retest sore sebagai tamu lewat cloud browser (tanpa login, tanpa OTP, tanpa Gmail). Situs pulih dari 403 — homepage, /k/ojek, dan detail Wingko semua HTTP 200. Tidak ada pesanan dibuat, tidak ada pembayaran, tidak ada data diubah; keranjang ditinggalkan kosong. Kode OTP tidak ditulis di log ini.

## Ringkasan
- **IDB-BUG-007 (Critical/P1) FIXED — homepage pulih.** Fabian sudah mengonfirmasi pulih 1 Des 17:57–18:03 WIB (Issue #1 ditutup kembali); terverifikasi ulang sebagai tamu 21:14 WIB — homepage tampil normal tanpa 403 (pencarian, tombol Login, Kategori Pilihan, Produk Baru Terpopuler, widget Layanan OJEK).
- **Retest tamu: IDB-BUG-003, 004, 005, 006 masih reproduksi — tetap Open, 0 Fixed sore ini.** Masing-masing terjadi pada 3 pengulangan pengujian.
- **IDB-BUG-001, 002, Lupa Password, Google Login TIDAK ter-retest sore ini** — butuh login; percobaan login (meminta email akun uji di kartu) berakhir tanpa login dimasukkan, tugas browser berhenti. Status ketiganya tetap Open / pending seperti pagi hari.
- **IDB-BUG-008 (Google SSO callback) dan IDB-BUG-009 (login akun belum terdaftar)** — dilaporkan Fabian sore ini (~18:00 WIB), sudah masuk bug report + evidence-index; tidak di-retest sore ini (butuh login).
- **IDB-BB-008/009:** tetap BLOCKED (tidak ada pesanan uji di situs live).

## Hasil retest per bug

### IDB-BUG-007 Homepage 403 Forbidden — FIXED (terverifikasi pulih)
- **Langkah:** Buka https://idbotani.com/ sebagai tamu.
- **Hasil aktual:** Homepage tampil normal tanpa 403: kolom pencarian "Cari di Idbotani..." dengan tombol "Cari", tombol "Login" di kanan atas, "Kategori Pilihan" (Makanan, Minuman, Keripik, Olahan Pangan, Sambal), "Produk Baru Terpopuler", widget "Layanan OJEK".
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BUG-007/step-03-homepage-pulih-2026-12-01.png

### IDB-BUG-003 Kuantitas otomatis naik ke minimal order — masih reproduksi
- **Langkah:** Tambah Wingko ke keranjang sebagai tamu dengan Quantity 1.
- **Hasil aktual:** Di keranjang jumlah menjadi "Qty. 10 x Rp 3.500", Subtotal/Total Rp 35.000. Modal hanya "Berhasil Ditambahkan" tanpa pemberitahuan kenaikan jumlah. Terjadi pada 3 pengulangan. Produk mencantumkan "Minimal Order 10 Pc" dan "Stok 10 Pc".
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-007/step-02-retest-keranjang-qty-2026-12-01.png

### IDB-BUG-004 Mini-keranjang dan ringkasan tidak refresh — masih reproduksi
- **Langkah:** Hapus item keranjang (tombol ×) tanpa reload halaman.
- **Hasil aktual:** Baris item hilang dan lencana keranjang menjadi 0, tetapi panel ringkasan kanan masih menampilkan "Subtotal Rp 35.000", "Total 35.000" beserta tombol "Lanjut ke Pembayaran" (terlihat di tangkapan langsung sesaat setelah hapus). Terjadi pada 3 pengulangan. Catatan: file PDF yang diekspor beberapa detik kemudian me-render ulang halaman sehingga menampilkan keranjang kosong — keadaan basi terdokumentasi di log/notes ini, bukan di file gambar. Dropdown mini-cart header sesudahnya sudah menampilkan "Wah keranjang belanjaanmu kosong!", tetapi panel ringkasan tidak ikut diperbarui.
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-007/step-03-retest-hapus-keranjang-2026-12-01.png

### IDB-BUG-005 Format harga detail tanpa "Rp" — masih reproduksi
- **Langkah:** Buka https://idbotani.com/produk/detail/wingko-171448 sebagai tamu.
- **Hasil aktual:** Harga utama Wingko masih "3,500" tanpa awalan "Rp" (di bawahnya "Minimal Order 10 Pc"); produk terkait di bawahnya justru sudah memakai "Rp 3.500".
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-005/step-03-retest-detail-wingko-2026-12-01.png

### IDB-BUG-006 Daftar Produk OJEK tidak tampil — masih reproduksi
- **Langkah:** Buka https://idbotani.com/k/ojek sebagai tamu.
- **Hasil aktual:** Hanya formulir kurir (Instant/Regular, Nama lengkap, No. WhatsApp, Alamat Jemput, Alamat Tujuan, "Hitung Ongkir", "Catatan (opsional)", "Pesan Sekarang") dan "History Pemesanan — Belum ada history pemesanan". Tidak ada bagian "Daftar Produk" maupun kolom nama produk/jumlah.
- **Bukti:** 05-Manual-Testing/testing-evidence/IDB-BB-015/step-02-tanpa-daftar-produk-2026-12-01.png

## Tidak ter-retest sore ini (butuh login)
- **IDB-BUG-001 / 002 (OTP):** percobaan login menunggu email akun uji di kartu; tugas berakhir tanpa login dimasukkan. Tidak ada putusan baru.
- **Lupa Password:** tidak ada permintaan reset baru sore ini; email reset tidak dicek ulang.
- **Google Login:** masih pending klik pengguna di pemilih akun Google.
- **IDB-BUG-008 / 009 (laporan Fabian):** tidak di-retest sore ini.

## Cek repo
- **Tanggal cek:** 1 Des 2026, 18:12 WIB (halaman commit GitHub).
- **Hasil:** Fabian (fabianjsn) menambah IDB-BUG-008 (Google SSO callback, 094cef5), IDB-BUG-009 (login akun belum terdaftar) beserta execution notes-nya (5ee7c74, eca0b23). File retest sore ini di-upload ke master sebagai lanjutan run harian.

## Tidak dijalankan (sesuai CSV — BLOCKED)
- **IDB-BB-008 Order** — BLOCKED: pesanan sungguhan tidak boleh dibuat di situs live.
- **IDB-BB-009 Tracking** — BLOCKED: perlu ada pesanan uji (tergantung 008).

## Catatan bukti
- Screenshot retest sore ini berupa tangkapan halaman dari cloud browser (disimpan sebagai PDF lalu dikonversi ke PNG).
- Untuk IDB-BUG-004, file gambar menampilkan keranjang kosong pasca re-render; keadaan ringkasan yang basi terdokumentasi di log ini dan di execution-notes IDB-BB-007.

## Langkah selanjutnya
1. Retest IDB-BUG-001, 002, Lupa Password, dan Google Login begitu login akun uji bisa dilakukan (butuh email akun uji dimasukkan / login langsung oleh tester).
2. Retest IDB-BUG-008 dan 009 (laporan Fabian) pada sesi login berikutnya.
3. Retest harian berikutnya (2 Des): cek 8 bug Open (001–006, 008, 009); bila ada yang Fixed, ubah status di bug report + evidence-index + log dan upload ke repo.

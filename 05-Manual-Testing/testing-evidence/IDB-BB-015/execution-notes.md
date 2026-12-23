# IDB-BB-015 — OJEK: Tambah produk ke Daftar Produk — FAIL

**Tanggal:** 26 November 2026
**Tester:** RAMA NITTIA KHADIFA — 231011403642
**URL:** https://idbotani.com/k/ojek (sebagai tamu, tanpa login)

## Hasil
TIDAK ADA bagian "Daftar Produk" maupun kolom nama produk dan qty di halaman /k/ojek.
Formulir hanya berisi: Nama, No. WhatsApp, Alamat Jemput, Alamat Tujuan, Hitung Ongkir,
Catatan, dan tombol "Pesan Sekarang". Pencarian teks "Produk" di seluruh halaman hanya
menemukan menu "Kategori Produk". Widget OJEK di beranda juga tidak memiliki Daftar Produk.

Defect tercatat: IDB-BUG-006 (Low/P3) — Daftar Produk OJEK tidak tampil untuk tamu.

Catatan: perlu dicek saat login — kemungkinan fitur hanya tersedia untuk pengguna login.
Kalau begitu, test case ini perlu diubah precondition-nya menjadi login.

## Bukti
`05-Manual-Testing/testing-evidence/IDB-BB-015/step-01-tanpa-daftar-produk.png` (tangkapan halaman dari Chrome tester, sesi kedua 26 Nov 2026, 18:44–18:51 WIB; peranti browser menyimpan halaman sebagai PDF lalu dikonversi ke PNG).

Retest sesi kedua 26 Nov 18:44–18:51 WIB: hasil sama (FAIL). Tetap tidak ada bagian Daftar Produk di halaman /k/ojek.

## Re-check saat login — 27 November 2026, 08.46 WIB

Login sebagai ramanitiak, buka https://idbotani.com/k/ojek. Halaman "Pesan Layanan Kurir" hanya berisi tombol Instant/Regular, field Nama lengkap (terisi otomatis ramanitiak), No. WhatsApp (terisi otomatis), Alamat Jemput/Tujuan (readonly), tombol "Hitung Ongkir", "Catatan (opsional)", tombol "Pesan Sekarang", dan "History Pemesanan — Belum ada history pemesanan."

TETAP TIDAK ADA bagian "Daftar Produk" maupun field nama produk/qty — meski sudah login. Jadi login BUKAN penyebab; fitur memang tidak ada di halaman. IDB-BUG-006 tetap Open; precondition test case ini perlu ditinjau (bukan soal login). Formulir tidak diisi dan tidak dikirim.

## Bukti
`05-Manual-Testing/testing-evidence/IDB-BB-015/step-02-ojek-login-2026-11-27.png` (tangkapan halaman /k/ojek saat login, 27 Nov 2026, 08.46 WIB; PDF browser dikonversi ke PNG).

## Re-check saat login — 28 November 2026, 08.47 WIB

Login sebagai ramanitiak, buka https://idbotani.com/k/ojek. Halaman "Pesan Layanan Kurir" hanya berisi tombol Instant/Regular, field Nama lengkap, No. WhatsApp, Alamat Jemput/Tujuan, tombol "Hitung Ongkir", "Catatan (opsional)", tombol "Pesan Sekarang", dan "History Pemesanan — Belum ada history pemesanan."

TETAP TIDAK ADA bagian "Daftar Produk" maupun field nama produk/qty — meski sudah login. IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim.

Catatan: halaman /k/ojek saat login tidak bisa di-capture jadi PNG lewat Microlink — bukti PNG re-check hari ini tidak ada; hasil dicatat di notes ini.

- **Re-check 29 Nov 2026, 08.43–08.45 WIB:** BLOCKED oleh IDB-BUG-007 — homepage masih `403 Forbidden` di browser Chrome tester; halaman /k/ojek tidak bisa dibuka, tidak ada putusan baru hari ini. IDB-BUG-006 tetap Open. Formulir tidak diisi/dikirim.
- **Re-check 30 Nov 2026, 08.42–08.50 WIB:** BLOCKED oleh IDB-BUG-007 — homepage masih `403 Forbidden` di browser Chrome tester (08.44 WIB); halaman /k/ojek tidak bisa dibuka, tidak ada putusan baru hari ini. IDB-BUG-006 tetap Open. Formulir tidak diisi/dikirim.
- **Re-check 1 Des 2026, 08.42–08.55 WIB:** BLOCKED oleh IDB-BUG-007 — homepage masih `403 Forbidden` di browser Chrome tester (08.43 WIB); halaman /k/ojek tidak bisa dibuka, tidak ada putusan baru hari ini. IDB-BUG-006 tetap Open. Formulir tidak diisi/dikirim.

## Retest sore 1 Des 2026, 21:14–21:17 WIB (sebagai tamu)

Halaman /k/ojek hanya menampilkan formulir kurir (Instant/Regular, Nama, No. WhatsApp, Alamat Jemput/Tujuan, Hitung Ongkir, Catatan, Pesan Sekarang) dan History kosong; tidak ada bagian "Daftar Produk" maupun kolom nama produk/jumlah. IDB-BUG-006 tetap Open.

Bukti: step-02-tanpa-daftar-produk-2026-12-01.png (tangkapan halaman dari cloud browser, dikonversi dari PDF).

## Re-check saat login — 2 Desember 2026, 08.48 WIB

Login sebagai ramanitiak, buka https://idbotani.com/k/ojek. Halaman "Pesan Layanan Kurir" hanya berisi tombol Instant/Regular, field Nama lengkap (terisi otomatis ramanitiak), No. WhatsApp, Alamat Jemput ("Pakai Lokasi Saya"), Alamat Tujuan ("Tukar"), tombol "Hitung Ongkir", "Catatan (opsional)", tombol "Pesan Sekarang", dan "History Pemesanan — Belum ada history pemesanan."

TETAP TIDAK ADA bagian "Daftar Produk" maupun field nama produk/qty — meski sudah login. IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim.

Bukti: step-02-tanpa-daftar-produk-2026-12-02.png (tangkapan Microlink tampilan tamu, 2 Des 2026 — tampilan saat login yang sama diverifikasi langsung di browser tanpa file PNG tersimpan).

## Re-check saat login — 3 Desember 2026, 08.44 WIB

Login sebagai ramanitiak, buka https://idbotani.com/k/ojek. Halaman "Pesan Layanan Kurir" hanya berisi tombol Instant/Regular, field Nama lengkap (terisi otomatis ramanitiak), No. WhatsApp 085159972206, Alamat Jemput ("Pakai Lokasi Saya"), Alamat Tujuan ("Tukar"), tombol "Hitung Ongkir", "Catatan (opsional)", tombol "Pesan Sekarang", dan "History Pemesanan — Belum ada history pemesanan."

TETAP TIDAK ADA bagian "Daftar Produk" maupun field nama produk/qty — meski sudah login. IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim.

Bukti: step-02-tanpa-daftar-produk-2026-12-03.png (tangkapan Microlink tampilan tamu, 3 Des 2026 — tampilan saat login yang sama diverifikasi langsung di browser tanpa file PNG tersimpan).

## Re-check saat login — 4 Desember 2026, 08.44–08.48 WIB

Login sebagai ramanitiak, buka https://idbotani.com/k/ojek. Halaman "Pesan Layanan Kurir" hanya berisi tombol Instant/Regular, field Nama lengkap (terisi otomatis "ramanitia khadifa"), No. WhatsApp 085159972206, Alamat Jemput ("Pakai Lokasi Saya"), Alamat Tujuan ("Tukar"), tombol "Hitung Ongkir", "Catatan (opsional)", tombol "Pesan Sekarang", dan "History Pemesanan — Belum ada history pemesanan."

TETAP TIDAK ADA bagian "Daftar Produk" maupun field nama produk/qty — meski sudah login. IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim.

Bukti: step-02-tanpa-daftar-produk-2026-12-04.png (tangkapan Microlink tampilan tamu, 4 Des 2026 — tampilan saat login yang sama diverifikasi langsung di browser tanpa file PNG tersimpan).

## Konfirmasi kode live — 4 Desember 2026, 11.06 WIB

Inspeksi HTML live `https://idbotani.com/k/ojek` (HTTP 200, 199.545 byte, curl dari VM) — konfirmasi ulang cek 3 Des 2026 ~11.08 WIB, situs kini stabil 200 (sebelumnya 404 pada 28–29 Nov, 403 pada pagi 3 Des):

- `<select id="kurirJenis">` hanya berisi `Pilih jenis kurir`, `Instant` (value 1), `Regular` (value 2). Tidak ada opsi Delivery/Belanja, baik sebagai option maupun tombol layanan (hanya `data-id='1'` Instant dan `data-id='2'` Regular).
- Opsi ditulis statis di HTML, bukan diisi via AJAX. Fungsi `isDeliveryBelanjaType()` memeriksa teks option terpilih mengandung 'delivery'/'belanja' — dengan hanya Instant/Regular, fungsi ini tidak pernah bisa true, jadi `#kurirProdukWrap` (Daftar Produk) tidak pernah bisa tampil.
- Kesimpulan: IDB-BB-015 tetap FAIL, IDB-BUG-006 tetap Open — kini terkonfirmasi sebagai defect nyata (jenis layanan pemicu Daftar Produk hilang dari formulir), bukan precondition test case yang kurang dan bukan soal login (Rama saat login 27–28 Nov dan 2–4 Des juga hanya melihat Instant/Regular). Test case tetap 15 PASS / 1 FAIL / 2 BLOCKED dari 18; bug: 9 Open (IDB-BUG-001–006, 008–010), 1 Fixed (IDB-BUG-007). Draf koreksi §5 di `workspace/idb-bb-015-retest-2026-12-03.md` (BUG-006 → Closed — Not a Bug, IDB-BB-015 → PASS) tetap DIBATALKAN.
- Screenshot Chrome Fachriz tidak lagi menjadi penentu — bukti kode statis ini sudah cukup; screenshot hanya koroborasi bila sempat diambil.

## Re-check 5 Des 2026, 08.45–08.52 WIB (saat login)

Login sebagai ramanitiak, buka https://idbotani.com/k/ojek. Halaman "Pesan Layanan Kurir" hanya berisi tombol Instant/Regular, field Nama lengkap (terisi otomatis "ramanitiak"), No. WhatsApp 085159972206, Alamat Jemput ("Pakai Lokasi Saya"), Alamat Tujuan ("Tukar"), tombol "Hitung Ongkir", "Catatan (opsional)", tombol "Pesan Sekarang", dan "History Pemesanan — Belum ada history pemesanan."

TETAP TIDAK ADA bagian "Daftar Produk" maupun field nama produk/qty — meski sudah login. IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim.

Bukti: step-02-tanpa-daftar-produk-2026-12-05.png (tangkapan Microlink tampilan tamu, 5 Des 2026 — tampilan saat login yang sama diverifikasi langsung di browser tanpa file PNG tersimpan).

## Re-check 6 Des 2026, 08.44 WIB (saat login)

Login sebagai ramanitiak, buka https://idbotani.com/k/ojek. Halaman "Pesan Layanan Kurir" hanya berisi tombol Instant/Regular, field Nama lengkap, No. WhatsApp, Alamat Jemput/Tujuan, tombol "Hitung Ongkir", "Catatan (opsional)", tombol "Pesan Sekarang", dan "History Pemesanan — Belum ada history pemesanan."

TETAP TIDAK ADA bagian "Daftar Produk" maupun field nama produk/qty — meski sudah login. IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim.

Bukti: step-02-tanpa-daftar-produk-2026-12-06.png (tangkapan Microlink tampilan tamu, 6 Des 2026 — tampilan saat login yang sama diverifikasi langsung di browser tanpa file PNG tersimpan).

## Re-check 7 Des 2026, 08.48 WIB (saat login)

Login sebagai ramanitiak, buka https://idbotani.com/k/ojek. Halaman "Pesan Layanan Kurir" hanya berisi tombol Instant/Regular, field Nama lengkap (terisi otomatis "ramanitiak"), No. WhatsApp 085159972206, Alamat Jemput ("Pakai Lokasi Saya"), Alamat Tujuan ("Tukar"), tombol "Hitung Ongkir", "Catatan (opsional)", tombol "Pesan Sekarang", dan "History Pemesanan — Belum ada history pemesanan."

TETAP TIDAK ADA bagian "Daftar Produk" maupun field nama produk/qty — meski sudah login. IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim. Tampilan yang sama juga terlihat saat belum login.

Bukti: step-02-tanpa-daftar-produk-2026-12-07.png (tangkapan Microlink tampilan tamu, 7 Des 2026 — tampilan saat login yang sama diverifikasi langsung di browser tanpa file PNG tersimpan).

## Re-check 8 Des 2026, 08.46 WIB (saat login)

Login sebagai ramanitiak, buka https://idbotani.com/k/ojek. Halaman "Pesan Layanan Kurir" hanya berisi tombol Instant/Regular (belum ada yang dipilih), field Nama lengkap (terisi otomatis "ramanitiak"), No. WhatsApp 085159972206, Alamat Jemput ("Klik untuk pilih titik jemput", tombol "Pakai Lokasi Saya"), Alamat Tujuan (tombol "Tukar"), tombol "Hitung Ongkir", teks "Pilih kurir dan tujuan untuk menghitung ongkir.", "Catatan (opsional)", tombol "Pesan Sekarang", dan "History Pemesanan — Belum ada history pemesanan."

TETAP TIDAK ADA bagian "Daftar Produk" maupun field nama produk/qty — meski sudah login. IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim. Inspeksi HTML live /k/ojek (08:43 WIB): `<select id="kurirJenis">` tetap hanya berisi Instant (value 1) dan Regular (value 2) — jalur pemicu Daftar Produk tetap hilang.

Bukti: step-02-tanpa-daftar-produk-2026-12-08.png (tangkapan Microlink tampilan tamu, 8 Des 2026 — tampilan saat login yang sama diverifikasi langsung di browser tanpa file PNG tersimpan).

## Re-check 9 Des 2026, 08.44 WIB (saat login)

Login sebagai ramanitiak, buka https://idbotani.com/k/ojek. Halaman "Pesan Layanan Kurir" hanya berisi "History Pemesanan — Belum ada history pemesanan." dan "Hubungi Kami 0878 7687 9501"; pencarian teks "Daftar Produk" di halaman tidak menemukan apa pun.

TETAP TIDAK ADA bagian "Daftar Produk" maupun field nama produk/qty — meski sudah login. IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim.

Bukti: step-02-tanpa-daftar-produk-2026-12-09.png (tangkapan Microlink tampilan tamu, 9 Des 2026 — tampilan saat login yang sama diverifikasi langsung di browser tanpa file PNG tersimpan).

Login sebagai ramanitiak, buka https://idbotani.com/k/ojek. Halaman "Pesan Layanan Kurir" hanya berisi formulir kurir (Instant/Regular, Nama lengkap, No. WhatsApp, Alamat Jemput/Tujuan, Hitung Ongkir, Catatan, "Pesan Sekarang") dan "History Pemesanan — Belum ada history pemesanan."; pencarian teks "Daftar Produk" di halaman tidak menemukan apa pun.

TETAP TIDAK ADA bagian "Daftar Produk" maupun field nama produk/qty — meski sudah login. IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim.

Bukti: step-02-tanpa-daftar-produk-2026-12-10.png (tangkapan Microlink tampilan tamu, 10 Des 2026 — tampilan saat login yang sama diverifikasi langsung di browser tanpa file PNG tersimpan).

## Retest 11 Des 2026, 08.48 WIB

Login sebagai ramanitiak, buka https://idbotani.com/k/ojek. Halaman "Pesan Layanan Kurir" hanya berisi formulir kurir (Instant/Regular, Nama lengkap "ramanitiak", No. WhatsApp terisi otomatis, Alamat Jemput/Tujuan, Hitung Ongkir, Catatan, "Pesan Sekarang") dan "History Pemesanan — Belum ada history pemesanan."; pencarian teks "Daftar Produk" di halaman 0 hasil.

TETAP TIDAK ADA bagian "Daftar Produk" maupun field nama produk/qty — meski sudah login. IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim.

Bukti: step-02-tanpa-daftar-produk-2026-12-11.png (tangkapan Microlink tampilan tamu, 11 Des 2026 — tampilan saat login yang sama diverifikasi langsung di browser tanpa file PNG tersimpan).

## Re-check 12 Des 2026, 08.44 WIB (saat login)

TETAP TIDAK ADA bagian "Daftar Produk" maupun field nama produk/qty di /k/ojek meski sudah login — halaman hanya "Selamat datang di Layanan OJEK", formulir kurir (nama terisi ramanitiak), dan "History Pemesanan Kurir" (tabel kosong, "Belum ada data pesanan"). Pencarian teks "Daftar Produk" 0 hasil. IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim.

Bukti: step-02-tanpa-daftar-produk-2026-12-12.png (tangkapan Microlink tampilan tamu, 12 Des 2026 — tampilan saat login diverifikasi langsung di browser tanpa file PNG tersimpan).

## Retest 13 Des 2026, 08.45 WIB (saat login)

TETAP TIDAK ADA bagian "Daftar Produk" di /k/ojek meski sudah login — halaman menampilkan "Pesan Layanan Kurir" (Instant/Regular, nama terisi ramanitiak, No. WhatsApp terisi otomatis) dan "History Pemesanan" ("Belum ada history pemesanan."). Pencarian teks "Daftar Produk" 0 hasil. IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim.

Bukti: step-02-tanpa-daftar-produk-2026-12-13.png (tangkapan Microlink tampilan tamu, 13 Des 2026 — tampilan saat login diverifikasi langsung di browser tanpa file PNG tersimpan).

## Retest 14 Des 2026, ±08.46 WIB (saat login)

TETAP TIDAK ADA bagian "Daftar Produk" di /k/ojek meski sudah login — halaman menampilkan "Pesan Layanan Kurir" (Instant/Regular, nama terisi ramanitiak, No. WhatsApp terisi otomatis) dan "History Pemesanan" ("Belum ada history pemesanan."). Pencarian teks "Daftar Produk" 0 hasil. IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim.

Bukti: step-02-tanpa-daftar-produk-2026-12-14.png (tangkapan Microlink tampilan tamu, 14 Des 2026 — tampilan saat login diverifikasi langsung di browser tanpa file PNG tersimpan).

## Retest 15 Des 2026, 08.45 WIB (saat login)

TETAP TIDAK ADA bagian "Daftar Produk" di /k/ojek meski sudah login — halaman menampilkan "Pesan Layanan Kurir" (Instant/Regular, nama terisi ramanitiak, No. WhatsApp terisi otomatis) dan "History Pemesanan" ("Belum ada history pemesanan."). Pencarian teks "Daftar Produk" 0 hasil. IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim.

Bukti: step-02-tanpa-daftar-produk-2026-12-15.png (tangkapan Microlink tampilan tamu, 15 Des 2026 — tampilan saat login diverifikasi langsung di browser tanpa file PNG tersimpan).

## Retest 16 Des 2026, 08.46 WIB (saat login)

TETAP TIDAK ADA bagian "Daftar Produk" di /k/ojek meski sudah login — halaman menampilkan "Pesan Layanan Kurir" (Instant/Regular, nama terisi ramanitiak, No. WhatsApp terisi otomatis) dan "History Pemesanan" ("Belum ada history pemesanan."). Pencarian teks "Daftar Produk" 0 hasil. IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim.

Bukti: step-02-tanpa-daftar-produk-2026-12-16.png (tangkapan Microlink tampilan tamu, 16 Des 2026 — tampilan saat login diverifikasi langsung di browser tanpa file PNG tersimpan).

## Retest 17 Des 2026, 08.46 WIB (saat login)

TETAP TIDAK ADA bagian "Daftar Produk" di /k/ojek meski sudah login — halaman menampilkan "Pesan Layanan Kurir" (Instant/Regular, nama terisi ramanitiak, No. WhatsApp terisi otomatis) dan "History Pemesanan" ("Belum ada history pemesanan."). Pencarian teks "Daftar Produk" 0 hasil. IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim.

Bukti: step-02-tanpa-daftar-produk-2026-12-17.png (tangkapan Microlink tampilan tamu, 17 Des 2026 — tampilan saat login diverifikasi langsung di browser tanpa file PNG tersimpan).

## Retest 18 Des 2026, 08.53 WIB (saat login)

TETAP TIDAK ADA bagian "Daftar Produk" di /k/ojek meski sudah login — halaman menampilkan "Pesan Layanan Kurir" (Instant/Regular, nama terisi ramanitiak, No. WhatsApp terisi otomatis) dan "History Pemesanan" ("Belum ada history pemesanan."). Pencarian teks "Daftar Produk" 0 hasil. IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim.

Bukti: step-02-tanpa-daftar-produk-2026-12-18.png (tangkapan Microlink tampilan tamu, 18 Des 2026 — tampilan saat login diverifikasi langsung di browser tanpa file PNG tersimpan).

## Retest 19 Des 2026, 08.47 WIB (saat login)

TETAP TIDAK ADA bagian "Daftar Produk" di /k/ojek meski sudah login — halaman menampilkan "Pesan Layanan Kurir" (Instant/Regular, nama terisi ramanitiak, No. WhatsApp terisi otomatis) dan "History Pemesanan" ("Belum ada history pemesanan."). Pencarian teks "Daftar Produk" 0 hasil. IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim.

Bukti: step-02-tanpa-daftar-produk-2026-12-19.png (tangkapan Microlink tampilan tamu, 19 Des 2026 — tampilan saat login diverifikasi langsung di browser tanpa file PNG tersimpan).

## Retest 20 Des 2026, 08.45 WIB (saat login)

TETAP TIDAK ADA bagian "Daftar Produk" di /k/ojek meski sudah login — halaman menampilkan "Pesan Layanan Kurir" (Instant/Regular, nama terisi ramanitiak, No. WhatsApp terisi otomatis), "Alamat Jemput", "Alamat Tujuan", dan "History Pemesanan" ("Belum ada history pemesanan."). Pencarian teks "Daftar Produk" 0 hasil. IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim.

Bukti: tidak ada PNG hari ini — Microlink mengembalikan HTTP 429 (rate limit) dan layanan screenshot alternatif terhalang halaman pemeriksaan Cloudflare IdBotani ("Checking your browser before accessing idbotani.com"); tampilan saat login diverifikasi langsung di browser tanpa file PNG tersimpan. Bila perlu PNG, ambil dari Chrome tester.

## Retest 21 Des 2026, 08.48 WIB (saat login)

TETAP TIDAK ADA bagian "Daftar Produk" di /k/ojek meski sudah login — halaman menampilkan "Pesan Layanan Kurir" (Instant/Regular, nama terisi ramanitiak, No. WhatsApp terisi otomatis), "Alamat Jemput", "Alamat Tujuan", dan "History Pemesanan" ("Belum ada history pemesanan."). Pencarian teks "Daftar Produk" 0 hasil. IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim.

Bukti: step-02-tanpa-daftar-produk-2026-12-21.png (tangkapan Microlink tampilan tamu, 21 Des 2026 — tampilan saat login diverifikasi langsung di browser tanpa file PNG tersimpan).

## Retest 22 Des 2026, 08.49 WIB (saat login)

TETAP TIDAK ADA bagian "Daftar Produk" di /k/ojek meski sudah login — halaman menampilkan "Pesan Layanan Kurir" (Instant/Regular, nama dan No. WhatsApp terisi otomatis), "Alamat Jemput", "Alamat Tujuan", dan "History Pemesanan" ("Belum ada history pemesanan."). IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim.

Bukti: step-02-tanpa-daftar-produk-2026-12-22.png (tangkapan Microlink tampilan tamu, 22 Des 2026 — tampilan saat login diverifikasi langsung di browser tanpa file PNG tersimpan).

## Retest 23 Des 2026, 08.47 WIB (saat login)

TETAP TIDAK ADA bagian "Daftar Produk" di /k/ojek meski sudah login — halaman menampilkan "Pesan Layanan Kurir" (Instant/Regular), "Alamat Jemput", "Alamat Tujuan", dan "History Pemesanan" ("Belum ada history pemesanan."). IDB-BUG-006 tetap Open; login bukan penyebab. Formulir tidak diisi dan tidak dikirim.

Bukti: PNG hari ini tidak tersedia — Microlink mencapai batas harian (hasil kosong/ERATE) dan layanan alternatif terhalang pemeriksaan Cloudflare; tampilan saat login diverifikasi langsung di browser tanpa file PNG tersimpan.

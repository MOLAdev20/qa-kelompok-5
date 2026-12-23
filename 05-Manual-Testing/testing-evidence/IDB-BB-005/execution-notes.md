# Execution Notes — IDB-BB-005 Product Detail

- **Test Case ID:** IDB-BB-005 (Black-box, Product)
- **Tanggal eksekusi:** Rabu, 25 November 2026, 18.41 WIB
- **Tester:** RAMA NITTIA KHADIFA — 231011403642 — Functional QA Auth (Kelompok 5)
- **Lingkungan:** https://idbotani.com/ (Live Production, Non-Destructive)
- **Browser/perangkat:** Cloud browser, desktop Chrome, viewport 1920x1080
- **Langkah:** Buka halaman detail produk Wingko (https://idbotani.com/produk/detail/wingko-171448)
- **Hasil aktual:** Nama "Wingko (Preorder: 2 Hari)", harga 3.500, "Minimal Order 10 Pc", "Stok 10 Pc", "Dilihat 54 kali", penjual Gudeg Senthong Wetan (Verified) dengan tombol Chat, deskripsi "Ada 4 varian rasa: Original, Oreo, Matcha dan Tiramizu", serta bagian Produk Terkait.
- **Status:** PASS
- **Bukti:** step-01-detail-wingko.png
- **Catatan minor:** Harga di halaman detail tertulis "3,500" tanpa awalan "Rp", sedangkan di daftar produk tertulis "Rp 3.500" — inkonsistensi format harga (kosmetik, severity Low).
- **Retest 26 Nov 2026, 08.43 WIB:** Harga detail Wingko TETAP "3,500" tanpa "Rp" (screenshot Microlink step-02-retest-detail-wingko-2026-11-26.png; "Dilihat 59 kali", sebelumnya 54). IDB-BUG-005 tetap Open.
- **Retest 27 Nov 2026, 08.43–08.44 WIB:** Harga detail Wingko TETAP "3,500" tanpa "Rp" (screenshot step-03-retest-detail-wingko-2026-11-27.png; "Dilihat 62 kali" saat pertama dibuka, 63 kali saat dibuka lagi — penghitung bertambah setiap kunjungan). IDB-BUG-005 tetap Open.
- **Retest 28 Nov 2026, 08.46 WIB:** Harga detail Wingko TETAP "3,500" tanpa "Rp" (screenshot Microlink step-04-retest-detail-wingko-2026-11-28.png; "Dilihat 65 kali" saat diuji browser, 67 kali pada tangkapan Microlink sesudahnya — penghitung bertambah setiap kunjungan). IDB-BUG-005 tetap Open.
- **Retest 29 Nov 2026, 08.43–08.45 WIB:** BLOCKED oleh IDB-BUG-007 — homepage masih `403 Forbidden` di browser Chrome tester, halaman detail Wingko tidak bisa dibuka, tidak ada putusan baru hari ini. IDB-BUG-005 tetap Open.
- **Retest 30 Nov 2026, 08.42–08.50 WIB:** BLOCKED oleh IDB-BUG-007 — homepage masih `403 Forbidden` di browser Chrome tester (08.44 WIB) dan via curl, halaman detail Wingko tidak bisa dibuka, tidak ada putusan baru hari ini. IDB-BUG-005 tetap Open.
- **Retest 1 Des 2026, 08.42–08.55 WIB:** BLOCKED oleh IDB-BUG-007 — homepage masih `403 Forbidden` di browser Chrome tester (08.43 WIB) dan via curl, halaman detail Wingko tidak bisa dibuka, tidak ada putusan baru hari ini. IDB-BUG-005 tetap Open.

## Retest sore 1 Des 2026, 21:14–21:17 WIB (sebagai tamu)

Harga utama Wingko masih "3,500" tanpa awalan "Rp" (di bawahnya "Minimal Order 10 Pc"); produk terkait di bawahnya justru sudah memakai "Rp 3.500". IDB-BUG-005 tetap Open.

Bukti: step-03-retest-detail-wingko-2026-12-01.png (tangkapan halaman dari cloud browser, dikonversi dari PDF).

## Retest 2 Des 2026, 08.47 WIB

Harga utama Wingko masih "3,500" tanpa awalan "Rp" (di bawahnya "Minimal Order 10 Pc"); produk terkait di bawahnya justru sudah memakai "Rp 3.500". IDB-BUG-005 tetap Open.

Bukti: step-03-retest-detail-wingko-2026-12-02.png (tangkapan Microlink; "Dilihat 85 kali").

## Retest 3 Des 2026, 08.44 WIB

Harga utama Wingko masih "3,500" tanpa awalan "Rp" (di bawahnya "Minimal Order 10 Pc"); produk terkait di bawahnya justru sudah memakai "Rp 3.500". "Dilihat 91 kali" saat diuji browser (di daftar beranda sebelumnya 90 kali; naik 1 setelah kunjungan ini). IDB-BUG-005 tetap Open.

Bukti: step-03-retest-detail-wingko-2026-12-03.png (tangkapan Microlink; tangkapan ini menunjukkan "Dilihat 85 kali" — kemungkinan cache Microlink, angka live 91 kali).

## Retest 4 Des 2026, 08.44–08.48 WIB

Harga utama Wingko masih "3,500" tanpa awalan "Rp" (di bawahnya "Minimal Order 10 Pc"); produk terkait di bawahnya justru sudah memakai "Rp 3.500". "Dilihat 98 kali" saat diuji browser (di kartu beranda sebelumnya 97 kali; naik 1 setelah kunjungan ini). IDB-BUG-005 tetap Open.

Bukti: step-03-retest-detail-wingko-2026-12-04.png (tangkapan Microlink; tangkapan ini menunjukkan "Dilihat 97 kali" — kemungkinan cache Microlink, angka live 98 kali).

## Retest 5 Des 2026, 08.45–08.52 WIB

Harga utama Wingko masih "3,500" tanpa awalan "Rp" (di bawahnya "Minimal Order 10 Pc"); produk terkait di bawahnya justru sudah memakai "Rp 3.500". "Dilihat 103 kali" di halaman detail saat diuji browser (kartu Wingko di beranda: 99 kali sebelum login 08:46, 102 kali setelah login 08:47, 103 kali setelah logout 08:49). IDB-BUG-005 tetap Open.

Bukti: step-03-retest-detail-wingko-2026-12-05.png (tangkapan Microlink; tangkapan ini menunjukkan "Dilihat 102 kali" — kemungkinan cache Microlink, angka live 103 kali).

## Retest 6 Des 2026, 08.43–08.44 WIB

Harga utama Wingko masih "3,500" tanpa awalan "Rp" (di bawahnya "Minimal Order 10 Pc"); produk terkait di bawahnya justru sudah memakai "Rp 3.500". "Dilihat 108 kali" di halaman detail saat diuji browser. IDB-BUG-005 tetap Open.

Bukti: step-03-retest-detail-wingko-2026-12-06.png (tangkapan Microlink; tangkapan ini menunjukkan "Dilihat 107 kali" — kemungkinan cache Microlink, angka live 108 kali).

## Retest 7 Des 2026, 08.47–08.48 WIB

Harga utama Wingko masih "3,500" tanpa awalan "Rp" (teks persis "3,500 /Pc", di bawahnya "Minimal Order 10 Pc", "Stok 10 Pc"); produk terkait di bawahnya justru sudah memakai "Rp 3.500"; kartu Wingko di beranda menampilkan "Rp 3.500". "Dilihat 115 kali" di halaman detail saat login (sebelum login 113 kali). IDB-BUG-005 tetap Open.

Bukti: step-03-retest-detail-wingko-2026-12-07.png (tangkapan Microlink; tangkapan ini menunjukkan "Dilihat 111 kali" — kemungkinan cache Microlink, angka live 115 kali).

## Retest 8 Des 2026, 08.44–08.46 WIB

Harga utama Wingko masih "3,500" tanpa awalan "Rp" (di bawahnya "Minimal Order 10 Pc", "Stok 10 Pc"); harga coret tertulis "Rp 4.000" dan di keranjang "Rp 3.500"; produk terkait di bawahnya justru sudah memakai "Rp 3.500". "Dilihat 122 kali" pada kunjungan pertama, naik menjadi "Dilihat 123 kali" pada kunjungan kedua. IDB-BUG-005 tetap Open.

Bukti: step-03-retest-detail-wingko-2026-12-08.png (tangkapan Microlink; tangkapan ini menunjukkan "Dilihat 121 kali" — kemungkinan cache Microlink, angka live 122–123 kali).

## Retest 9 Des 2026, 08.43–08.44 WIB

Harga utama Wingko masih "3,500" tanpa awalan "Rp" (di bawahnya "Minimal Order 10 Pc", "Stok 10 Pc"); harga coret tertulis "Rp 4.000" dan di keranjang "Rp 3.500"; produk terkait di bawahnya justru sudah memakai "Rp 3.500". "Dilihat 130 kali" pada tangkapan Microlink. IDB-BUG-005 tetap Open.

Bukti: step-03-retest-detail-wingko-2026-12-09.png (tangkapan Microlink; tangkapan ini menunjukkan "Dilihat 130 kali").

## Retest 10 Des 2026, 08.43–08.44 WIB

Harga utama Wingko masih "3,500" tanpa awalan "Rp" (di bawahnya "Minimal Order 10 Pc", "Stok 10 Pc"); produk terkait di bawahnya justru sudah memakai "Rp 3.500". "Dilihat 137 kali" pada tangkapan Microlink; saat diuji di browser, penghitung naik 138 → 139 → 140 kali tiap kunjungan. IDB-BUG-005 tetap Open.

Bukti: step-03-retest-detail-wingko-2026-12-10.png (tangkapan Microlink; tangkapan ini menunjukkan "Dilihat 137 kali").

## Retest 11 Des 2026, 08.43–08.44 WIB

Harga utama Wingko masih "3,500" tanpa awalan "Rp" (di bawahnya "Minimal Order 10 Pc", "Stok 10 Pc"); produk terkait di bawahnya justru sudah memakai "Rp 3.500". "Dilihat 145 kali" pada tangkapan Microlink. IDB-BUG-005 tetap Open.

Bukti: step-03-retest-detail-wingko-2026-12-11.png (tangkapan Microlink; tangkapan ini menunjukkan "Dilihat 145 kali").

## Retest 12 Des 2026, 08.43 WIB

Harga utama Wingko masih "3,500" tanpa awalan "Rp" ("Minimal Order : 10 Pc", "Stok : 10 Pc"). "Dilihat 150 kali" pada tangkapan Microlink; 151 kali saat kunjungan live, 152 kali pada kunjungan ulang. IDB-BUG-005 tetap Open.

Bukti: step-03-retest-detail-wingko-2026-12-12.png (tangkapan Microlink; menunjukkan "Dilihat 150 kali").

## Retest 13 Des 2026, 08.43 WIB

Harga utama Wingko masih "3,500" tanpa awalan "Rp" ("Minimal Order 10 Pc", "Stok 10 Pc"); kartu produk terkait di halaman yang sama justru "Rp 3.500". "Dilihat 154 kali" pada tangkapan Microlink; 155 kali saat kunjungan live, naik menjadi 156–157 kali pada kunjungan berikutnya. IDB-BUG-005 tetap Open.

Bukti: step-03-retest-detail-wingko-2026-12-13.png (tangkapan Microlink; menunjukkan "Dilihat 154 kali").

## Retest 14 Des 2026, 08.43 WIB

Harga utama Wingko masih "3,500" tanpa awalan "Rp" ("Minimal Order 10 Pc", "Stok 10 Pc"); kartu produk terkait di halaman yang sama justru "Rp 3.500". "Dilihat 162 kali" pada tangkapan Microlink; 158 kali saat kunjungan live, naik menjadi 159 kali pada kunjungan berikutnya. IDB-BUG-005 tetap Open.

Bukti: step-03-retest-detail-wingko-2026-12-14.png (tangkapan Microlink; menunjukkan "Dilihat 162 kali").

## Retest 15 Des 2026, 08.44 WIB

Harga utama Wingko masih "3,500" tanpa awalan "Rp" ("Minimal Order 10 Pc", "Stok 10 Pc"). "Dilihat 165 kali" pada tangkapan Microlink; 166 kali saat kunjungan live, naik menjadi 167 kali pada kunjungan berikutnya. IDB-BUG-005 tetap Open.

Bukti: step-03-retest-detail-wingko-2026-12-15.png (tangkapan Microlink; menunjukkan "Dilihat 165 kali").

## Retest 16 Des 2026, 08.44 WIB

Harga utama Wingko masih "3,500" tanpa awalan "Rp" ("Minimal Order 10 Pc", "Stok 10 Pc"). "Dilihat 169 kali" pada tangkapan Microlink; 170 kali saat kunjungan live, naik menjadi 171 kali pada kunjungan berikutnya. IDB-BUG-005 tetap Open.

Bukti: step-03-retest-detail-wingko-2026-12-16.png (tangkapan Microlink; menunjukkan "Dilihat 169 kali").

## Retest 17 Des 2026, 08.44 WIB

Harga utama Wingko masih "3,500" tanpa awalan "Rp" ("Minimal Order 10 Pc", "Stok 10 Pc"). "Dilihat 173 kali" pada tangkapan Microlink; 174 kali saat kunjungan live, naik menjadi 175–176 kali pada kunjungan berikutnya. IDB-BUG-005 tetap Open.

Bukti: step-03-retest-detail-wingko-2026-12-17.png (tangkapan Microlink; menunjukkan "Dilihat 173 kali").

## Retest 18 Des 2026, 08.43 WIB

Harga utama Wingko masih "3,500" tanpa awalan "Rp" ("Minimal Order 10 Pc", "Stok 10 Pc"). "Dilihat 178 kali" pada tangkapan Microlink; 179 kali saat kunjungan live, naik menjadi 180–181 kali pada kunjungan berikutnya. Kartu produk di homepage menampilkan "Rp 3.500" — perbedaan format detail vs kartu tetap ada. IDB-BUG-005 tetap Open.

Bukti: step-03-retest-detail-wingko-2026-12-18.png (tangkapan Microlink; menunjukkan "Dilihat 178 kali").

## Retest 19 Des 2026, 08.44–08.46 WIB

Harga utama Wingko masih "3,500" tanpa awalan "Rp" ("Minimal Order 10 Pc", "Stok 10 Pc"). "Dilihat 183 kali" pada tangkapan Microlink; 185 kali saat kunjungan live pertama, naik menjadi 186–188 kali pada kunjungan berikutnya (kartu homepage sebelum kunjungan detail menunjukkan 184 kali). Kartu produk di homepage menampilkan "Rp 3.500" — perbedaan format detail vs kartu tetap ada. IDB-BUG-005 tetap Open.

Bukti: step-03-retest-detail-wingko-2026-12-19.png (tangkapan Microlink; menunjukkan "Dilihat 183 kali").

## Retest 20 Des 2026, 08.44 WIB

Harga utama Wingko masih "3,500" tanpa awalan "Rp" ("Minimal Order 10 Pc", "Stok 10 Pc"). "Dilihat 183 kali" pada tangkapan Microlink — sama dengan tangkapan 19 Des, diduga cache Microlink; kunjungan live menunjukkan 192 kali, naik menjadi 193 kali pada kunjungan berikutnya (kartu homepage 191 kali). Kartu produk di homepage dan "Produk Terkait" menampilkan "Rp 3.500" — perbedaan format detail vs kartu tetap ada. IDB-BUG-005 tetap Open.

Bukti: step-03-retest-detail-wingko-2026-12-20.png (tangkapan Microlink; menunjukkan "Dilihat 183 kali").

## Retest 21 Des 2026, 08:46 WIB

Harga utama Wingko masih "3,500" tanpa awalan "Rp" (di bawahnya "Minimal Order 10 Pc", "Stok 10 Pc"); produk terkait di bawahnya justru sudah memakai "Rp 3.500", popup cepat "Rp. 3.500". "Dilihat 199 kali" saat diuji browser, naik 200 kali pada kunjungan berikutnya (kartu homepage 197 kali). IDB-BUG-005 tetap Open.

Bukti: step-03-retest-detail-wingko-2026-12-21.png (tangkapan Microlink; "Dilihat 198 kali").

## Retest 22 Des 2026, 08.46 WIB

Harga utama Wingko masih "3,500" tanpa awalan "Rp" ("Minimal Order 10 Pc", "Stok 10 Pc"); produk terkait di bawahnya justru sudah memakai "Rp 3.500". "Dilihat 204 kali" saat diuji browser, naik 205 kali pada reload dan 206 kali pada kunjungan siklus kedua (kartu homepage 202 kali, "Rp 3.500"). IDB-BUG-005 tetap Open.

Bukti: step-03-retest-detail-wingko-2026-12-22.png (tangkapan Microlink; "Dilihat 203 kali").

## Retest 23 Des 2026, 08.46 WIB

Harga utama Wingko masih "3,500" tanpa awalan "Rp" ("Minimal Order : 10 Pc", "Stok: 10 Pc"); produk terkait di bawahnya justru sudah memakai "Rp 3.500". "Dilihat 210 kali" saat diuji browser, naik 211 kali pada kunjungan berikutnya (kartu homepage 209 kali, "Rp 3.500"). IDB-BUG-005 tetap Open.

Bukti: PNG hari ini tidak tersedia — Microlink mencapai batas harian (hasil kosong/ERATE) dan layanan alternatif terhalang pemeriksaan Cloudflare; hasil diverifikasi langsung di browser.

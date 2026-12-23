# Execution Notes — IDB-BB-007 Cart

- **Test Case ID:** IDB-BB-007 (Black-box, Cart)
- **Tanggal eksekusi:** Rabu, 25 November 2026, 20.48–20.49 WIB
- **Tester:** RAMA NITTIA KHADIFA — 231011403642 — Functional QA Auth (Kelompok 5)
- **Lingkungan:** https://idbotani.com/ (Live Production, Non-Destructive)
- **Browser/perangkat:** Cloud browser, desktop Chrome, viewport 1920x1080
- **Akun uji:** ramanitiak (ID Konsumen 20261125-0950), dibuat 25 Nov 2026 untuk pengujian ini atas perintah tester; email ramanitiak@gmail.com, No. WA terdaftar
- **Langkah:**
  1. Buka halaman detail Wingko https://idbotani.com/produk/detail/wingko-171448 dalam keadaan login (menu "Akun" tampil lengkap: Profile, Sosmed, Data Bank, Keuangan, Wishlist, Pembelian, History Kurir, PPOB, Donasi, Jadi Kurir, Komplain, Logout). Badge keranjang 0 (kosong).
  2. Klik tombol "+ Keranjang" dengan kuantitas awal 1.
  3. Buka halaman keranjang https://idbotani.com/produk/keranjang dan periksa isinya.
  4. Hapus item lewat tombol X, lalu muat ulang halaman untuk verifikasi akhir.
- **Hasil aktual:** Popup "Berhasil Ditambahkan" untuk Wingko muncul; badge keranjang berubah 0 → 1. Di halaman keranjang Wingko ADA: penjual Gudeg Senthong Wetan, dikirim dari BOGOR, Pre-order 2 Hari, Berat 0 Gram, Status Order "Pending", harga Rp 3.500 per Pc. Kuantitas tercatat 10 (bukan 1) — situs otomatis menaikkan ke Minimal Order 10 Pc; Subtotal Rp 35.000, Total Rp 35.000 (10 × Rp 3.500). Setelah dihapus, area utama keranjang menampilkan "Maaf, Keranjang belanja anda saat ini masih kosong,..." dan badge kembali 0; setelah reload, keranjang TERKONFIRMASI KOSONG di semua tempat (panel samping "Wah keranjang belanjaanmu kosong!", tidak ada lagi tombol "Lanjut ke Pembayaran").
- **Status:** PASS — keranjang mencerminkan item dan kuantitas sesuai aturan minimal order; pembersihan berhasil.
- **Bukti:** step-01-keranjang-wingko.png
- **Temuan:**
  1. (Minor, UX) Kuantitas otomatis dinaikkan 1 → 10 ke minimal order tanpa pemberitahuan eksplisit saat menambah ke keranjang — pengguna yang mengira membeli 1 Pc akan terkejut dengan total Rp 35.000.
  2. (Minor, UI) Setelah item dihapus, panel mini-keranjang dan kotak ringkasan sempat masih menampilkan Wingko dan total Rp 35.000 (tampilan usang, tidak ikut ter-refresh) — baru benar setelah halaman dimuat ulang.
- **Catatan bukti:** Screenshot diambil langsung dari Chrome tester pada 25 Nov 2026, 20.54 WIB — halaman keranjang yang sama (Wingko, Qty. 10 x Rp 3.500, Total Rp 35.000). Halaman yang memerlukan login tidak bisa di-capture menjadi file PNG lewat metode screenshot yang dipakai untuk test 001–006/010, jadi bukti ini berasal dari screenshot tester. Tidak ada checkout, alamat, pembayaran, atau pesanan yang dibuat — pengujian non-destructive.
- **Retest 26 Nov 2026, 08.46–08.47 WIB:** Keranjang awal berisi sisa Wingko Qty 10 dari pengujian sebelumnya — dihapus dulu dan dipastikan kosong sebelum uji. Tambah Wingko qty 1 → keranjang tercatat Qty 10, Total Rp 35.000, tanpa pemberitahuan minimal order (IDB-BUG-003 tetap Open). Hapus item tanpa reload: baris utama hilang dan badge 0, tetapi ringkasan tetap Subtotal/Total Rp 35.000 + tombol "Lanjut ke Pembayaran", dan panel mini-keranjang masih menampilkan Wingko (IDB-BUG-004 tetap Open). Setelah reload, keranjang terkonfirmasi kosong. Tidak ada checkout/pesanan/pembayaran.
- **Retest 27 Nov 2026, 08.44–08.45 WIB:** Keranjang awal sudah kosong (dikonfirmasi setelah reload). Tambah Wingko qty 1 → popup "Berhasil Ditambahkan", mini-cart "Qty.10 x3,500"; keranjang tercatat Qty. 10 x Rp 3.500, Subtotal Rp 35.000, Total 35.000 — tanpa pemberitahuan minimal order (IDB-BUG-003 tetap Open; bukti step-02-retest-keranjang-2026-11-27.png). Hapus item tanpa reload: baris utama hilang dan badge 1 → 0, tetapi ringkasan MASIH menampilkan Subtotal/Total Rp 35.000 + tombol "Lanjut ke Pembayaran", dan daftar halaman masih memuat entri Wingko "Qty.10 x3,500" yang kedaluwarsa (IDB-BUG-004 tetap Open). Setelah reload, keranjang terkonfirmasi kosong. Tidak ada checkout/pesanan/pembayaran.
- **Retest 28 Nov 2026, 08.46–08.47 WIB:** Keranjang awal kosong. Tambah Wingko qty 1 → popup "Berhasil Ditambahkan" tanpa pemberitahuan minimal order; keranjang tercatat Qty. 10 x Rp 3.500, Subtotal Rp 35.000, Total Rp 35.000 (IDB-BUG-003 tetap Open). Hapus item tanpa reload: daftar keranjang, ringkasan (Subtotal/Total Rp 35.000 + tombol "Lanjut ke Pembayaran"), panel mini-keranjang "Wingko — Qty.10 x3.500", dan badge 1 MASIH menampilkan item; sesaat kemudian (masih tanpa reload) area utama keranjang sudah kosong dan badge 0, tetapi panel mini-keranjang MASIH menampilkan Wingko Qty.10 x3,500 (IDB-BUG-004 tetap Open). Setelah reload, keranjang terkonfirmasi kosong di semua tempat. Tidak ada checkout/pesanan/pembayaran. Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink — bukti PNG retest hari ini tidak ada; hasil dicatat di notes ini.
- **Retest 29 Nov 2026, 08.43–08.45 WIB:** BLOCKED oleh IDB-BUG-007 — homepage masih `403 Forbidden` di browser Chrome tester; halaman detail dan keranjang tidak bisa dibuka. Tidak ada item ditambahkan/dihapus, keranjang ditinggalkan kosong/tidak disentuh. IDB-BUG-003 dan IDB-BUG-004 tetap Open tanpa putusan baru hari ini. Tidak ada checkout/pesanan/pembayaran.
- **Retest 30 Nov 2026, 08.42–08.50 WIB:** BLOCKED oleh IDB-BUG-007 — homepage masih `403 Forbidden` di browser Chrome tester (08.44 WIB); halaman detail dan keranjang tidak bisa dibuka. Tidak ada item ditambahkan/dihapus, keranjang ditinggalkan kosong/tidak disentuh. IDB-BUG-003 dan IDB-BUG-004 tetap Open tanpa putusan baru hari ini. Tidak ada checkout/pesanan/pembayaran.
- **Retest 1 Des 2026, 08.42–08.55 WIB:** BLOCKED oleh IDB-BUG-007 — homepage masih `403 Forbidden` di browser Chrome tester (08.43 WIB); halaman detail dan keranjang tidak bisa dibuka. Tidak ada item ditambahkan/dihapus, keranjang ditinggalkan kosong/tidak disentuh. IDB-BUG-003 dan IDB-BUG-004 tetap Open tanpa putusan baru hari ini. Tidak ada checkout/pesanan/pembayaran.

## Retest sore 1 Des 2026, 21:14–21:17 WIB (sebagai tamu)

IDB-BUG-003 masih reproduksi: Wingko ditambah dengan Quantity 1, di keranjang menjadi "Qty. 10 x Rp 3.500", Subtotal/Total Rp 35.000; modal hanya "Berhasil Ditambahkan" tanpa pemberitahuan kenaikan jumlah. Terjadi pada 3 pengulangan. Produk mencantumkan "Minimal Order 10 Pc" dan "Stok 10 Pc". Bukti: step-02-retest-keranjang-qty-2026-12-01.png.

IDB-BUG-004 masih reproduksi: setelah item dihapus (tombol ×) tanpa reload, baris item hilang dan lencana keranjang 0, tetapi panel ringkasan kanan masih menampilkan "Subtotal Rp 35.000", "Total 35.000" beserta tombol "Lanjut ke Pembayaran" (terlihat di tangkapan langsung sesaat setelah hapus). Terjadi pada 3 pengulangan. Catatan: file PDF yang diekspor beberapa detik kemudian me-render ulang halaman sehingga menampilkan keranjang kosong — keadaan basi terdokumentasi di teks ini, bukan di file gambar. Bukti: step-03-retest-hapus-keranjang-2026-12-01.png. Keranjang dikembalikan kosong.

## Retest 2 Des 2026, 08.46–08.48 WIB (saat login)

IDB-BUG-003 masih reproduksi: Wingko ditambah dengan Quantity 1, di keranjang menjadi "Qty. 10 x Rp 3.500", Subtotal Rp 35.000, Total 35.000 — tanpa pemberitahuan kenaikan jumlah. IDB-BUG-004 masih reproduksi: setelah item dihapus (tombol ×) tanpa reload, baris item hilang dan lencana keranjang 0, tetapi panel ringkasan kanan masih menampilkan "Subtotal Rp 35.000", "Total 35.000" beserta tombol "Lanjut ke Pembayaran", dan mini-keranjang masih menampilkan Wingko Qty. 10 x 3,500. Setelah reload, keranjang terkonfirmasi KOSONG dan ditinggalkan kosong. Tidak ada checkout, pesanan, atau pembayaran.

Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink; tugas browser juga tidak dapat menyimpan tangkapan layar sebagai file — bukti PNG retest keranjang hari ini tidak ada; hasil dicatat di notes ini.

## Retest 3 Des 2026, 08.44 WIB (saat login)

IDB-BUG-003 masih reproduksi: Wingko ditambah dengan Quantity 1, di keranjang menjadi "Qty. 10 x Rp 3.500", Subtotal Rp 35.000, Total 35.000 (tanpa "Rp" pada angka Total) — tanpa pemberitahuan kenaikan jumlah. Modal hanya "Berhasil Ditambahkan"; mini-keranjang menampilkan "Qty.10 x3,500".

IDB-BUG-004 masih reproduksi: setelah item dihapus (tombol ×) tanpa reload, baris item hilang dan lencana keranjang 0, tetapi panel ringkasan kanan masih menampilkan "Subtotal Rp 35.000", "Total 35.000" beserta tombol "Lanjut ke Pembayaran", dan mini-keranjang masih menampilkan Wingko Qty. 10 x 3,500. Setelah reload, keranjang terkonfirmasi KOSONG dan ditinggalkan kosong. Tidak ada checkout, pesanan, atau pembayaran.

Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink; tugas browser juga tidak dapat menyimpan tangkapan layar sebagai file — bukti PNG retest keranjang hari ini tidak ada; hasil dicatat di notes ini.

## Retest 4 Des 2026, 08.44–08.48 WIB (saat login)

IDB-BUG-003 masih reproduksi: Wingko ditambah dengan Quantity 1, di keranjang menjadi "Qty. 10 x Rp 3.500", Subtotal Rp 35.000, Total 35.000 — tanpa pemberitahuan kenaikan jumlah. Modal hanya "Berhasil Ditambahkan"; badge keranjang menjadi 1.

IDB-BUG-004 masih reproduksi: setelah item dihapus (tombol ×) tanpa reload, baris item hilang dan lencana keranjang 0; panel ringkasan tidak lagi tampak secara visual, TETAPI nilai ringkasan lama (Subtotal Rp 35.000, Total 35.000, tombol "Lanjut ke Pembayaran") dan entri Wingko di mini-keranjang ("Qty.10 x3,500") masih tersimpan di DOM halaman; mini-keranjang baru tampil kosong setelah ikon tas diklik ulang. Setelah reload, keranjang terkonfirmasi KOSONG dan ditinggalkan kosong. Tidak ada checkout, pesanan, atau pembayaran.

Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink; tugas browser juga tidak dapat menyimpan tangkapan layar sebagai file — bukti PNG retest keranjang hari ini tidak ada; hasil dicatat di notes ini.

## Retest 5 Des 2026, 08.45–08.52 WIB (saat login)

IDB-BUG-003 masih reproduksi: Wingko ditambah dengan Quantity 1, di keranjang menjadi "Qty. 10 x Rp 3.500", Subtotal Rp 35.000, Total 35.000 — tanpa pemberitahuan kenaikan jumlah. Modal hanya "Berhasil Ditambahkan"; badge keranjang menjadi 1.

IDB-BUG-004 masih reproduksi: setelah item dihapus (tombol ×) tanpa reload, tepat setelah klik baris item, panel ringkasan kanan (Subtotal Rp 35.000, Total 35.000, tombol "Lanjut ke Pembayaran") dan lencana keranjang "1" masih tampil secara visual, dan nilai lama masih tersimpan di DOM halaman; beberapa detik kemudian tanpa reload, area utama berubah menjadi "Maaf, Keranjang belanja anda saat ini masih kosong,..." dan lencana menjadi 0, TETAPI mini-keranjang di panel kiri masih menampilkan Wingko "Qty.10 x3,500". Setelah reload, keranjang terkonfirmasi KOSONG dan mini-keranjang ikut bersih; keranjang ditinggalkan kosong. Tidak ada checkout, pesanan, atau pembayaran.

Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink; tugas browser juga tidak dapat menyimpan tangkapan layar sebagai file — bukti PNG retest keranjang hari ini tidak ada; hasil dicatat di notes ini.

## Retest 6 Des 2026, 08.43–08.44 WIB (saat login)

IDB-BUG-003 masih reproduksi: Wingko ditambah dengan Quantity 1, di keranjang menjadi "Qty. 10 x Rp 3.500", Subtotal Rp 35.000, Total "35.000" — tanpa pemberitahuan kenaikan jumlah. Modal hanya "Berhasil Ditambahkan" / "Produk telah ditambahkan ke keranjang".

IDB-BUG-004 masih reproduksi: setelah item dihapus (tombol ×) tanpa reload, baris item langsung hilang tetapi panel ringkasan kanan (Subtotal Rp 35.000, Total "35.000", tombol "Lanjut ke Pembayaran") MASIH tampil; setelah jeda ~5 detik tanpa reload, panel ringkasan hilang sendiri dan area utama berubah menjadi "Maaf, Keranjang belanja anda saat ini masih kosong,..."; mini-keranjang dropdown yang dibuka setelah itu menampilkan "Wah keranjang belanjaanmu kosong!". TETAPI panel samping tersembunyi (off-canvas) di DOM masih memuat Wingko "Qty. 10 x 3,500" sampai halaman dimuat ulang. Setelah reload, keranjang terkonfirmasi KOSONG dan ditinggalkan kosong. Refresh tertunda, bukan langsung — bukan Fixed. Tidak ada checkout, pesanan, atau pembayaran.

Observasi baru (perlu konfirmasi): lencana keranjang di header menampilkan "0" baik saat keranjang berisi 10 item maupun setelah item dihapus — berbeda dari retest 5 Des (lencana "1" saat berisi). Kemungkinan elemen lencana yang diamati berbeda; belum dijadikan bug baru.

Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink; tugas browser juga tidak dapat menyimpan tangkapan layar sebagai file — bukti PNG retest keranjang hari ini tidak ada; hasil dicatat di notes ini.

## Retest 7 Des 2026, 08.47–08.48 WIB (saat login)

IDB-BUG-003 masih reproduksi: Wingko ditambah dengan Quantity 1, di keranjang menjadi "Qty 10", "x Rp 3.500", Subtotal Rp 35.000, Total "35.000", Berat "1 Kg", Status Order "Pending" — tanpa pemberitahuan kenaikan jumlah. Modal hanya "Berhasil Ditambahkan" (Wingko, "Qty.10 x3,500").

IDB-BUG-004 masih reproduksi: setelah item dihapus (tombol ×) tanpa reload, baris item langsung hilang tetapi panel ringkasan kanan (Status Order "Pending", Berat "0 Gram", Subtotal Rp 35.000, Total "35.000", tombol "Lanjut ke Pembayaran") MASIH tampil; setelah jeda ~8 detik tanpa reload, panel ringkasan hilang sendiri dan area utama berubah menjadi "Maaf, Keranjang belanja anda saat ini masih kosong,... Klik Disini Untuk mulai Belanja!"; dropdown mini-keranjang di header yang dibuka setelah hapus menampilkan "Wah keranjang belanjaanmu kosong!". TETAPI panel samping di halaman masih memuat Wingko "Qty.10 x3,500" sampai halaman dimuat ulang. Setelah reload, keranjang terkonfirmasi KOSONG dan ditinggalkan kosong. Refresh tertunda, bukan langsung — bukan Fixed. Tidak ada checkout, pesanan, atau pembayaran.

Observasi lencana TERKONFIRMASI: saat keranjang berisi 10 Wingko, lencana keranjang di header menampilkan "1" (lonceng "0", keranjang "1" — terverifikasi lewat perbesaran area header) — sama seperti 5 Des. Setelah Wingko dihapus, lencana menampilkan "0"; setelah reload keranjang tetap kosong. Observasi 6 Des ("0" saat berisi) tidak terulang; kemungkinan pada 6 Des yang terbaca adalah lencana lonceng, bukan lencana keranjang. Bukan bug baru; observasi ditutup.

Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink; tugas browser juga tidak dapat menyimpan tangkapan layar sebagai file — bukti PNG retest keranjang hari ini tidak ada; hasil dicatat di notes ini.

## Retest 8 Des 2026, 08.44–08.45 WIB (saat login)

IDB-BUG-003 masih reproduksi: Wingko ditambah dengan Quantity 1, di keranjang menjadi "Qty 10", "x Rp 3.500", Subtotal Rp 35.000, Total "35.000" — tanpa pemberitahuan kenaikan jumlah. Modal hanya "Berhasil Ditambahkan" (Wingko, "Harga : Rp 3.500", "Qty : 1 Pcs").

IDB-BUG-004 masih reproduksi: setelah item dihapus (tombol ×) tanpa reload, baris item langsung hilang dan lencana keranjang langsung 0, tetapi panel ringkasan kanan (Status Order "Pending", Berat "0 Gram", Subtotal Rp 35.000, Total "35.000", tombol "Lanjut ke Pembayaran") MASIH tampil; setelah menunggu ~15 detik tanpa reload, panel ringkasan hilang sendiri dan area utama berubah menjadi "Maaf, Keranjang belanja anda saat ini masih kosong,... Klik Disini Untuk mulai Belanja!"; dropdown mini-keranjang di header yang dibuka setelah hapus menampilkan "Wah keranjang belanjaanmu kosong!" dengan benar. Pengulangan kedua memberi hasil sama (pada pengulangan itu menu "Shop" sempat menutupi tombol × sehingga perlu memindahkan kursor sebelum klik berhasil). Jeda persis tidak terukur hari ini (lebih dari 0 detik, paling lambat 15 detik). Setelah reload, keranjang terkonfirmasi KOSONG dan ditinggalkan kosong. Refresh tertunda, bukan langsung — bukan Fixed. Status panel samping (off-canvas) tidak dilaporkan hari ini. Tidak ada checkout, pesanan, atau pembayaran.

Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink; tugas browser juga tidak dapat menyimpan tangkapan layar sebagai file — bukti PNG retest keranjang hari ini tidak ada; hasil dicatat di notes ini.

## Retest 9 Des 2026, 08.43–08.44 WIB (saat login)

IDB-BUG-003 masih reproduksi: Wingko ditambah dengan Quantity 1, di keranjang menjadi "Qty 10", "x Rp 3.500", Subtotal Rp 35.000, Total "35.000" — tanpa pemberitahuan kenaikan jumlah. Modal hanya "Berhasil Ditambahkan" (Wingko, "Harga : Rp 3.500", "Qty : 1 Pcs"); mini-cart menampilkan "Qty.10 x3,500".

IDB-BUG-004 masih reproduksi (diulang 2 kali): setelah item dihapus (tombol ×) tanpa reload, baris item langsung hilang dan lencana keranjang langsung 0, tetapi panel ringkasan kanan (Status Order "Pending", Subtotal Rp 35.000, Total "35.000", tombol "Lanjut ke Pembayaran") MASIH tampil; setelah menunggu 5 detik tanpa reload, halaman sudah menampilkan "Maaf, Keranjang belanja anda saat ini masih kosong,... Klik Disini Untuk mulai Belanja!" — panel ringkasan hilang sendiri dalam ≤5 detik. Panel mini-cart kiri tetap menampilkan Wingko "Qty.10 x3,500" yang sudah usang sampai halaman di-reload. Setelah reload, keranjang terkonfirmasi KOSONG dan ditinggalkan kosong. Jeda bervariasi antar hari (~5 detik 6 Des, ~8 detik 7 Des, ~15 detik 8 Des, ≤5 detik hari ini). Refresh tertunda, bukan langsung — bukan Fixed. Tidak ada checkout, pesanan, atau pembayaran.

Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink; tugas browser juga tidak dapat menyimpan tangkapan layar sebagai file — bukti PNG retest keranjang hari ini tidak ada; hasil dicatat di notes ini.

IDB-BUG-003 masih reproduksi: Wingko ditambah dengan Quantity 1, di keranjang menjadi "Qty 10", "x Rp 3.500", Subtotal Rp 35.000, Total "35.000" — tanpa pemberitahuan kenaikan jumlah. Modal hanya "Berhasil Ditambahkan" (Wingko, "Qty : 1 Pcs"); mini-cart menampilkan "Qty.10 x3,500".

IDB-BUG-004 masih reproduksi (diulang 2 kali): setelah item dihapus (tombol ×) tanpa reload, baris item langsung hilang dan lencana keranjang langsung 0, tetapi panel ringkasan kanan (Status Order "Pending", Berat "0 Gram", Subtotal Rp 35.000, Total "35.000", tombol "Lanjut ke Pembayaran") MASIH tampil dan mini-keranjang masih menampilkan Wingko "Qty.10 x3,500"; setelah menunggu ±15 detik tanpa reload, panel ringkasan hilang sendiri dan halaman menampilkan "Maaf, Keranjang belanja anda saat ini masih kosong,...". Setelah reload, keranjang terkonfirmasi KOSONG dan ditinggalkan kosong. Jeda bervariasi antar hari (~5 detik 6 Des, ~8 detik 7 Des, ~15 detik 8 Des, ≤5 detik 9 Des, ±15 detik hari ini). Refresh tertunda, bukan langsung — bukan Fixed. Tidak ada checkout, pesanan, atau pembayaran.

Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink; tugas browser juga tidak dapat menyimpan tangkapan layar sebagai file — bukti PNG retest keranjang hari ini tidak ada; hasil dicatat di notes ini.

IDB-BUG-003 masih reproduksi: Wingko ditambah dengan Quantity 1 (dari listing, lalu pengulangan kedua dari halaman detail), di keranjang menjadi "Qty 10", "x Rp 3.500", Subtotal Rp 35.000, Total Rp 35.000 — tanpa pemberitahuan kenaikan jumlah. Popup "Berhasil / Produk telah masuk keranjang." (dari listing) dan "Berhasil Ditambahkan" (dari halaman detail); mini-cart menampilkan "Wingko — Qty.10 x Rp 3.500". Badge header menunjukkan angka 1 (jumlah jenis item, bukan qty).

IDB-BUG-004 masih reproduksi (diulang 2 kali): pengulangan 1 (08:47 WIB) — setelah item dihapus (tombol ×) tanpa reload, baris item langsung hilang dan lencana keranjang langsung 0, tetapi panel ringkasan kanan (Status Order "Pending", Berat "0 Gram", Subtotal Rp 35.000, Total Rp 35.000, tombol "Lanjut ke Pembayaran") MASIH tampil dan hilang sendiri dalam ≤5 detik; pengulangan 2 (08:48 WIB) — baris item DAN panel ringkasan masih tampil sesaat setelah klik ×, keduanya hilang sendiri dalam ≤3 detik; mini-cart setelah hapus menampilkan "Wah keranjang belanjaanmu kosong!" dengan badge 0. Setelah reload, keranjang terkonfirmasi KOSONG pada kedua pengulangan dan ditinggalkan kosong. Jeda bervariasi antar hari (~5 detik 6 Des, ~8 detik 7 Des, ~15 detik 8 Des, ≤5 detik 9 Des, ±15 detik 10 Des, ≤5 detik dan ≤3 detik hari ini). Refresh tertunda, bukan langsung — bukan Fixed. Tidak ada checkout, pesanan, atau pembayaran.

Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink; tugas browser juga tidak dapat menyimpan tangkapan layar sebagai file — bukti PNG retest keranjang hari ini tidak ada; hasil dicatat di notes ini.

## Retest 12 Des 2026, 08.44 WIB (saat login)

IDB-BUG-003 masih reproduksi: tambah Wingko qty 1 → popup "Berhasil Ditambahkan" tanpa pemberitahuan kenaikan jumlah; mini-cart "Wingko — Qty.10 x 3,500", "Total Rp 35.000"; keranjang Qty 10, Subtotal Rp 35.000, Total 35.000; badge header 1.

IDB-BUG-004 masih reproduksi (diulang 2 kali): baris item hilang hampir seketika (<0,2 detik pada pengulangan kedua), panel ringkasan (Total 35.000, "Lanjut ke Pembayaran") masih tampil sesaat dan hilang sendiri sekitar ±1 detik setelah klik ×; panel mini-cart tersembunyi di DOM sesaat masih memuat sisa "Qty.10 x 3,500" meski badge 0. Setelah reload keranjang kosong ("Wah, Keranjang Belanjamu Kosong") dan ditinggalkan kosong. Jeda bervariasi antar hari (~5 detik 6 Des, ~8 detik 7 Des, ~15 detik 8 Des, ≤5 detik 9 Des, ±15 detik 10 Des, ≤5/≤3 detik 11 Des, ±1 detik hari ini) — refresh tertunda, bukan Fixed. Tidak ada checkout, pesanan, atau pembayaran.

Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink; tugas browser juga tidak dapat menyimpan tangkapan layar sebagai file — bukti PNG retest keranjang hari ini tidak ada; hasil dicatat di notes ini.

## Retest 13 Des 2026, 08.44 WIB

IDB-BUG-003 masih reproduksi: tambah Wingko qty 1 → popup "Berhasil Ditambahkan" tanpa pemberitahuan; mini-cart "Qty.10 x3,500"; keranjang Qty 10, harga satuan Rp 3.500, Subtotal Rp 35.000, Total "35.000", Status Order Pending, Berat 0 Gram; badge header 1.

IDB-BUG-004 masih reproduksi (diulang 2 kali): baris item hilang seketika dan badge langsung 0, panel ringkasan (Subtotal Rp 35.000, Total "35.000", "Lanjut ke Pembayaran") masih tampil sesaat dan hilang sendiri dalam ±1–3 detik; mini-cart tersembunyi di DOM masih memuat Wingko usang "Qty.10 x3,500" sampai reload. Setelah reload keranjang kosong ("Maaf, Keranjang belanja anda saat ini masih kosong,...") dan ditinggalkan kosong.

Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink; tugas browser juga tidak dapat menyimpan tangkapan layar sebagai file — bukti PNG retest keranjang hari ini tidak ada; hasil dicatat di notes ini.

## Retest 14 Des 2026, ±08.45 WIB

IDB-BUG-003 masih reproduksi: tambah Wingko qty 1 → popup "Berhasil Ditambahkan" tanpa pemberitahuan; mini-cart "Qty.10 x3,500"; keranjang Qty 10, harga satuan Rp 3.500, Subtotal Rp 35.000, Total "35.000", Status Order Pending, Berat 0 Gram; badge header 1.

IDB-BUG-004 masih reproduksi (diulang 2 kali): baris item hilang seketika dan badge langsung 0, panel ringkasan (Subtotal Rp 35.000, Total "35.000", "Lanjut ke Pembayaran") masih tampil sesaat dan hilang sendiri dalam ±2 detik (siklus 2; siklus 1 <15 detik); mini-cart tersembunyi di DOM masih memuat Wingko usang "Qty.10 x3,500" sampai reload. Setelah reload keranjang kosong ("Maaf, Keranjang belanja anda saat ini masih kosong,...") dan ditinggalkan kosong.

Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink; tugas browser juga tidak dapat menyimpan tangkapan layar sebagai file — bukti PNG retest keranjang hari ini tidak ada; hasil dicatat di notes ini.

## Retest 15 Des 2026, 08.44–08.45 WIB

IDB-BUG-003 masih reproduksi: tambah Wingko qty 1 → popup "Berhasil Ditambahkan" tanpa pemberitahuan; mini-cart "Qty.10 x3,500"; keranjang Qty 10, harga satuan Rp 3.500, Subtotal Rp 35.000, Total "35.000", Status Order Pending, Berat 0 Gram; badge header 1.

IDB-BUG-004 masih reproduksi (diulang 2 kali): siklus 1 baris item hilang ±1,4 detik setelah klik × dan panel ringkasan (Subtotal Rp 35.000, Total "35.000", "Lanjut ke Pembayaran") hilang sendiri ±2,1 detik setelah klik; siklus 2 baris hilang dan badge langsung 0 tetapi panel ringkasan masih tampil, lalu hilang sendiri beberapa detik kemudian (jeda tidak terukur presisi); mini-cart masih memuat Wingko usang "Qty.10 x3,500" sampai reload. Setelah reload keranjang kosong ("Maaf, Keranjang belanja anda saat ini masih kosong,...") dan ditinggalkan kosong.

Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink; tugas browser juga tidak dapat menyimpan tangkapan layar sebagai file — bukti PNG retest keranjang hari ini tidak ada; hasil dicatat di notes ini.

## Retest 16 Des 2026, 08.44–08.46 WIB

IDB-BUG-003 masih reproduksi: tambah Wingko qty 1 → popup "Berhasil Ditambahkan" tanpa pemberitahuan; mini-cart "Qty.10 x3.500"; keranjang Qty 10, harga satuan Rp 3.500, Subtotal Rp 35.000, Total "35.000", Status Order Pending, Berat 0 Gram; badge header 1 (siklus 2).

IDB-BUG-004 masih reproduksi (diulang 2 kali): baris item hilang ≤1 detik di kedua siklus; panel ringkasan masih tampil pada tampilan pertama pasca-klik lalu hilang sendiri tanpa reload dalam jendela tunggu maks. 20 detik (detik persis tidak terisolasi); mini-cart visual menampilkan "Wah keranjang belanjaanmu kosong!" tetapi konten drawer masih memuat Wingko usang "Qty.10 x3.500" sampai reload. Setelah reload keranjang kosong ("Maaf, Keranjang belanja anda saat ini masih kosong,...") dan ditinggalkan kosong.

Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink; tugas browser juga tidak dapat menyimpan tangkapan layar sebagai file — bukti PNG retest keranjang hari ini tidak ada; hasil dicatat di notes ini.

## Retest 17 Des 2026, 08.44–08.46 WIB

IDB-BUG-003 masih reproduksi: tambah Wingko qty 1 → popup "Berhasil Ditambahkan" tanpa pemberitahuan; mini-cart "Qty.10 x3,500"; keranjang Qty 10, harga satuan Rp 3.500, Subtotal Rp 35.000, Total "35.000", Status Order Pending, Berat 0 Gram; badge header 1.

IDB-BUG-004 masih reproduksi (diulang 2 kali): baris item hilang seketika pada tampilan pertama pasca-klik × di kedua siklus, tetapi panel ringkasan (Subtotal Rp 35.000, Total "35.000", "Lanjut ke Pembayaran") masih tampil lalu hilang sendiri tanpa reload dalam jendela tunggu maks. 15 detik (jeda persis tidak terukur di bawah resolusi itu, tetapi jelas tidak seketika); drawer visual menampilkan "Wah keranjang belanjaanmu kosong!" dan badge 0, tetapi konten drawer/DOM masih memuat Wingko usang "Qty.10 x3,500" sampai reload. Setelah reload keranjang kosong ("Maaf, Keranjang belanja anda saat ini masih kosong,...") dan ditinggalkan kosong.

Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink; tugas browser juga tidak dapat menyimpan tangkapan layar sebagai file — bukti PNG retest keranjang hari ini tidak ada; hasil dicatat di notes ini.

## Retest 18 Des 2026, 08.44–08.47 WIB (saat login)

IDB-BUG-003 masih reproduksi: tambah Wingko qty 1 → popup "Berhasil Ditambahkan" tanpa pemberitahuan; mini-cart "Qty.10 x3,500"; keranjang Qty 10, harga satuan Rp 3.500, Subtotal Rp 35.000, Total "35.000", Status Order Pending, Berat 1000 Gram; badge header 1.

IDB-BUG-004 masih reproduksi (diulang 2 kali): baris item hilang seketika pada tampilan pertama pasca-klik × di kedua siklus, tetapi panel ringkasan usang (Subtotal Rp 35.000, Total "35.000", "Lanjut ke Pembayaran", Status Order Pending, Berat 0 Gram / "Berat Gram" tanpa angka) masih tampil lalu hilang sendiri tanpa reload dalam jendela pengamatan 20 detik (detik presisi tidak diukur); mini-cart dropdown menampilkan "Wah keranjang belanjaanmu kosong!" dan badge 0, tetapi konten drawer/DOM masih memuat Wingko usang "Qty.10 x3,500" sampai reload. Setelah reload drawer kosong dan keranjang ditinggalkan kosong. Catatan tambahan: pada kunjungan akhir ke keranjang kosong, panel kanan masih menampilkan sisa "Lanjut ke Pembayaran", "Status Order Pending", dan "Berat Gram" tanpa angka.

Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink; tugas browser juga tidak dapat menyimpan tangkapan layar sebagai file — bukti PNG retest keranjang hari ini tidak ada; hasil dicatat di notes ini.

## Retest 19 Des 2026, 08.45–08.46 WIB (saat login)

IDB-BUG-003 masih reproduksi (diulang 2 kali): tambah Wingko qty 1 → popup "Berhasil Ditambahkan" tanpa pemberitahuan; mini-cart "Qty.10 x3,500"; keranjang Qty 10, harga satuan Rp 3.500, Subtotal Rp 35.000, Total "35.000", Status Order Pending, Berat 0 Gram; badge header 1.

IDB-BUG-004 masih reproduksi (diulang 2 kali): baris item hilang seketika pada tampilan pertama pasca-klik × di kedua siklus, tetapi panel ringkasan usang (Subtotal Rp 35.000, Total "35.000", "Lanjut ke Pembayaran", Status Order Pending, Berat 0 Gram) masih tampil sesaat lalu hilang sendiri tanpa reload — siklus 1: panel sudah memudar pada tampilan pertama pasca-klik dan hilang dalam menit yang sama (detik persis tidak terisolasi); siklus 2: pemudaran panel mulai ±0,44–0,54 detik setelah klik (pengukuran bingkai) dan panel hilang sepenuhnya dalam menit yang sama. Mini-cart dropdown menampilkan "Wah keranjang belanjaanmu kosong!" dan badge 0, tetapi konten drawer/DOM masih memuat Wingko usang "Qty.10 x3,500" sampai reload. Setelah reload keranjang kosong ("Maaf, Keranjang belanja anda saat ini masih kosong, Yuk mulai belanja!") dan ditinggalkan kosong. Catatan tambahan: kunjungan akhir ke keranjang kosong tidak lagi menampilkan sisa panel ringkasan di panel kanan (berbeda dari 18 Des).

Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink; tugas browser juga tidak dapat menyimpan tangkapan layar sebagai file — bukti PNG retest keranjang hari ini tidak ada; hasil dicatat di notes ini.

## Retest 20 Des 2026, 08.44–08.45 WIB (saat login)

IDB-BUG-003 masih reproduksi: tambah Wingko qty 1 → popup "Berhasil Ditambahkan" tanpa pemberitahuan; mini-cart "Qty. 10 x 3,500"; keranjang "Qty. 10 xRp 3.500", Subtotal Rp 35.000, Total "35.000", Status Order Pending, Berat 0 Gram; badge header 1.

IDB-BUG-004 masih reproduksi (diulang 2 kali): siklus 1 tampilan segera setelah klik × masih memuat baris item, panel ringkasan, dan badge 1; tampilan berikutnya beberapa detik kemudian baris hilang, badge 0, ringkasan hilang, tampil "Maaf, Keranjang belanja anda saat ini masih kosong,...". Siklus 2: pengukuran piksel menunjukkan perubahan panel ringkasan mulai ±0,43 detik setelah klik, keadaan antara/fade pada ±0,78 detik, stabil hilang mulai ±1,23 detik dan tetap hilang sampai jendela pengamatan 10,2 detik tanpa reload. Kedua siklus: mini-cart dropdown menampilkan "Wah keranjang belanjaanmu kosong!", tetapi konten drawer/DOM masih memuat Wingko usang "Qty.10 x3,500" sampai reload. Setelah reload keranjang kosong dan ditinggalkan kosong; kunjungan akhir (08.51 WIB) tidak menampilkan sisa panel ringkasan.

Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink; tugas browser juga tidak dapat menyimpan tangkapan layar sebagai file — bukti PNG retest keranjang hari ini tidak ada; hasil dicatat di notes ini.

## Retest 21 Des 2026, 08.46–08.47 WIB (saat login)

IDB-BUG-003 masih reproduksi: tambah Wingko qty 1 → popup "Berhasil Ditambahkan" tanpa pemberitahuan; mini-cart "Qty.10" "x3.500"; keranjang Qty 10, harga satuan "x Rp 3.500", Subtotal Rp 35.000, Total "35.000", Status Order Pending, Berat 0 Gram; badge header 1.

IDB-BUG-004 masih reproduksi (diulang 2 kali): siklus 1 pada ±1,1 detik setelah klik × halaman sudah menampilkan "Maaf, Keranjang belanja anda saat ini masih kosong,...", ringkasan hilang, badge 0; siklus 2 (pengukuran piksel) ringkasan masih tampil ±0,12 detik setelah klik, hilang ±0,53 detik, muncul lagi ±0,94 detik, hilang lagi ±1,34 detik dan stabil hilang sampai jendela pengamatan ±10,2 detik tanpa reload. Mini-cart dropdown menampilkan "Wah keranjang belanjaanmu kosong!" dan badge 0, tetapi konten drawer/DOM masih memuat Wingko usang "Qty.10" "x3,500" sampai reload. Setelah reload keranjang kosong ("Maaf, Keranjang belanja anda saat ini masih kosong,...") dan ditinggalkan kosong tanpa sisa panel ringkasan.

Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink; tugas browser juga tidak dapat menyimpan tangkapan layar sebagai file — bukti PNG retest keranjang hari ini tidak ada; hasil dicatat di notes ini.

## Retest 22 Des 2026, 08.47–08.48 WIB (saat login)

IDB-BUG-003 masih reproduksi: tambah Wingko qty 1 → popup "Berhasil Ditambahkan" / "Produk Wingko berhasil ditambahkan ke keranjang Anda!" tanpa pemberitahuan; mini-cart "Qty. 10 x 3,500", Subtotal "Rp. 35.000"; keranjang Qty 10, harga satuan "x Rp 3.500", Subtotal Rp 35.000, Total "35.000", Status Order Pending, Berat 0 Gram; badge header 1.

IDB-BUG-004 masih reproduksi (diulang 2 kali): siklus 1 sesaat setelah klik × area utama sudah "Wah keranjang belanjaanmu kosong!" dan badge 0, tetapi panel ringkasan masih tampil; pada pemeriksaan +3 detik ringkasan sudah hilang dan tidak muncul lagi sampai pengamatan ±10 detik tanpa reload. Siklus 2: ringkasan masih tampil sesaat setelah klik, sudah hilang pada pemeriksaan +1 detik berikutnya (granularitas pengukuran ±1–3 detik), tidak muncul lagi sampai ±10 detik tanpa reload. Drawer visual kosong, tetapi konten drawer/DOM masih memuat Wingko usang "Qty. 10 x 3,500", "Subtotal Rp. 35.000" sampai reload. Setelah reload keranjang kosong dan ditinggalkan kosong tanpa sisa panel ringkasan.

Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink; tugas browser juga tidak dapat menyimpan tangkapan layar sebagai file — bukti PNG retest keranjang hari ini tidak ada; hasil dicatat di notes ini.

## Retest 23 Des 2026, 08.46–08.47 WIB (saat login)

IDB-BUG-003 masih reproduksi: tambah Wingko qty 1 → popup "Berhasil Ditambahkan" / "Wingko" tanpa pemberitahuan; mini-cart "Qty. 10 x 3,500"; keranjang Qty 10, harga satuan "x Rp 3.500", Subtotal Rp 35.000, Total "35.000", Status Pending, Berat 0 Gram; badge header 1.

IDB-BUG-004 masih reproduksi (diulang 2 kali, kedua siklus identik): sesaat setelah klik × area utama sudah "Wah keranjang belanjaanmu kosong!" dan badge 0, tetapi panel ringkasan masih tampil; pada pemeriksaan +1 detik ringkasan sudah hilang, tetap hilang pada +3 dan +10 detik tanpa reload dan tidak muncul lagi. Drawer visual kosong, tetapi konten drawer/DOM masih memuat Wingko usang "Qty. 10 x 3,500" sampai reload. Setelah reload keranjang kosong dan ditinggalkan kosong tanpa sisa panel ringkasan.

Catatan: halaman keranjang butuh login sehingga tidak bisa di-capture jadi PNG lewat Microlink; tugas browser juga tidak dapat menyimpan tangkapan layar sebagai file — bukti PNG retest keranjang hari ini tidak ada; hasil dicatat di notes ini.

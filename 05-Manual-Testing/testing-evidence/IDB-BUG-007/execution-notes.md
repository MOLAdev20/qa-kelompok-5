# Execution Notes — IDB-BUG-007

- **Bug ID:** IDB-BUG-007
- **Tanggal / waktu:** Sabtu, 28 November 2026, 10:14–10:15 WIB (03:14–03:15 UTC)
- **URL:** https://idbotani.com/
- **Pelapor:** raouy

## Langkah

1. Tab browser sudah menampilkan halaman `403 Forbidden` untuk https://idbotani.com/ sejak awal pengecekan pukul 10:14 WIB.
2. Verifikasi ulang lewat browser (Chrome Extension, Windows, Chrome 158.0.0.0): halaman tetap `403 Forbidden`, judul "403 Forbidden", teks "403", "Forbidden", "Access to this resource on the server is denied!".
3. Verifikasi independen dengan curl (tanpa browser), 03:15:48 UTC: `HTTP/1.1 403 Forbidden`, `Content-Type: text/html`, `Content-Length: 787`, `Server: hcdn`, `platform: hostinger`, `x-hcdn-request-id: 091ef569e446d1bcb8ee14799edc1ff0-bos-edge14`. Body HTML 787 byte berisi judul dan teks error yang sama.
4. Tidak dilakukan login, pengisian form, atau pembelian.

## Hasil

- **Expected:** Homepage Idbotani tampil normal.
- **Actual:** 403 Forbidden di browser dan di curl — seluruh situs tidak bisa diakses dari homepage.
- **Severity / Priority:** Critical / P1.
- **Konteks:** Retest pagi yang sama (08:43–08:48 WIB) situs masih bisa diakses; insiden terjadi antara 08:48 dan 10:14 WIB.

## Evidence

- `step-01-homepage-403-forbidden-2026-11-28.png` — tangkapan halaman 403 (dikonversi dari PDF bukti browser, 28 Nov 2026 10:15 WIB)

- **Retest 29 Nov 2026, 08.43–08.45 WIB (RAMA NITTIA KHADIFA):** Homepage MASIH `403 Forbidden` di browser Chrome tester (judul tab "403 Forbidden", teks "Access to this resource on the server is denied!"); curl dari VM juga masih 403 di homepage (dan 404 di /produk/detail/wingko-171448 dan /k/ojek). Tidak ada katalog, pencarian, menu, maupun tombol login — seluruh fitur situs tetap tidak bisa diakses. Retest IDB-BUG-001 s.d. 006 hari ini BLOCKED oleh bug ini. Bukti: step-02-homepage-403-2026-11-29.png (Microlink). Status tetap Open.
- **Retest 30 Nov 2026, 08.42–08.50 WIB (RAMA NITTIA KHADIFA):** Homepage MASIH `403 Forbidden` di browser Chrome tester (08.44 WIB, judul tab "403 Forbidden", teks "Access to this resource on the server is denied!"); curl dari VM juga masih 403 di homepage (dan 404 di /produk/detail/wingko-171448 dan /k/ojek). Tidak ada katalog, pencarian, menu, maupun tombol login — seluruh fitur situs tetap tidak bisa diakses. Retest IDB-BUG-001 s.d. 006 hari ini BLOCKED oleh bug ini. Bukti: step-02-homepage-403-2026-11-30.png (Microlink). Status tetap Open.
- **Retest 1 Des 2026, 08.42–08.55 WIB (RAMA NITTIA KHADIFA):** Homepage MASIH `403 Forbidden` di browser Chrome tester (08.43 WIB, judul tab "403 Forbidden", teks "Access to this resource on the server is denied!"); curl dari VM juga masih 403 di homepage (dan 404 di /produk/detail/wingko-171448 dan /k/ojek). Tidak ada katalog, pencarian, menu, maupun tombol login — seluruh fitur situs tetap tidak bisa diakses. Retest IDB-BUG-001 s.d. 006 hari ini BLOCKED oleh bug ini. Bukti: step-02-homepage-403-2026-12-01.png (Microlink). Status tetap Open.

## Retest sore 1 Des 2026, 21:14–21:17 WIB (sebagai tamu)

Homepage terverifikasi pulih: tampil normal tanpa 403 — kolom pencarian "Cari di Idbotani...", tombol "Login", "Kategori Pilihan", "Produk Baru Terpopuler", widget "Layanan OJEK". IDB-BUG-007 tetap Fixed.

Bukti: step-03-homepage-pulih-2026-12-01.png (tangkapan halaman dari cloud browser, dikonversi dari PDF).

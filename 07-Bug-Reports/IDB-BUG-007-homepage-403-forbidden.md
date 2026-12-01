# IDB-BUG-007 — Homepage mengembalikan 403 Forbidden, situs tidak bisa diakses

- **Bug ID:** IDB-BUG-007
- **Title:** Homepage mengembalikan 403 Forbidden, situs tidak bisa diakses
- **Related Test Case ID:** Smoke test akses homepage (tidak ada IDB-BB khusus untuk homepage di repo ini)
- **Environment / browser / device:** https://idbotani.com/ (live, production), Chrome Extension di Windows, Chrome 158.0.0.0, viewport tangkapan 1534x847; pengecekan independen dengan curl (tanpa browser)
- **Precondition:** Tidak ada — akses sebagai tamu, tanpa login
- **Steps to reproduce:**
  1. Buka https://idbotani.com/ di browser.
  2. Perhatikan halaman yang tampil.
- **Expected result:** Homepage Idbotani tampil normal (katalog, pencarian, menu, login/daftar), seperti saat retest pagi 28 Nov 2026 pukul 08:43–08:48 WIB.
- **Actual result:** Halaman menampilkan error `403 Forbidden` dengan teks "Access to this resource on the server is denied!". Tidak ada konten homepage sama sekali, sehingga seluruh fitur situs tidak bisa diakses dari homepage. Server merespons (bukan timeout / DNS gagal): HTTP 403, body 787 byte, header `Server: hcdn`, `platform: hostinger`.
- **Severity:** Critical — fungsi inti / seluruh sistem tidak dapat digunakan
- **Priority:** P1 — perlu ditangani segera
- **Evidence path:** `05-Manual-Testing/testing-evidence/IDB-BUG-007/step-01-homepage-403-forbidden-2026-11-28.png`, `05-Manual-Testing/testing-evidence/IDB-BUG-007/step-02-homepage-403-2026-11-29.png`, `05-Manual-Testing/testing-evidence/IDB-BUG-007/step-02-homepage-403-2026-11-30.png`, `05-Manual-Testing/testing-evidence/IDB-BUG-007/execution-notes.md`, `05-Manual-Testing/testing-evidence/IDB-BUG-007/step-03-homepage-pulih-2026-12-01.png`
- **Reporter / date:** raouy / Sabtu, 28 Nov 2026, 10:14–10:15 WIB (03:14–03:15 UTC)
- **Status:** Fixed
- **Retest result:** 29 Nov 2026, 08.43–08.45 WIB — homepage MASIH `403 Forbidden` di browser Chrome tester (judul tab "403 Forbidden", teks "Access to this resource on the server is denied!"); curl dari VM juga masih 403 di homepage (dan 404 di /produk/detail/wingko-171448 dan /k/ojek). Tidak ada katalog, pencarian, menu, maupun tombol login — seluruh fitur situs tetap tidak bisa diakses. Retest bug IDB-BUG-001 s.d. 006 hari ini BLOCKED oleh bug ini. Bukti: step-02-homepage-403-2026-11-29.png (Microlink). Status tetap Open.
- **Retest result:** 30 Nov 2026, 08.42–08.50 WIB — homepage MASIH `403 Forbidden` di browser Chrome tester (08.44 WIB, judul tab "403 Forbidden", teks "Access to this resource on the server is denied!"); curl dari VM juga masih 403 di homepage (dan 404 di /produk/detail/wingko-171448 dan /k/ojek). Tidak ada katalog, pencarian, menu, maupun tombol login — seluruh fitur situs tetap tidak bisa diakses. Retest bug IDB-BUG-001 s.d. 006 hari ini BLOCKED oleh bug ini. Bukti: step-02-homepage-403-2026-11-30.png (Microlink). Status tetap Open.
- **Retest result:** 1 Des 2026, 08.42–08.55 WIB — homepage MASIH `403 Forbidden` di browser Chrome tester (08.43 WIB, judul tab "403 Forbidden", teks "Access to this resource on the server is denied!"); curl dari VM juga masih 403 di homepage (dan 404 di /produk/detail/wingko-171448 dan /k/ojek). Tidak ada katalog, pencarian, menu, maupun tombol login — seluruh fitur situs tetap tidak bisa diakses. Retest bug IDB-BUG-001 s.d. 006 hari ini BLOCKED oleh bug ini. Bukti: step-02-homepage-403-2026-12-01.png (Microlink). Status tetap Open.
- **Retest result:** 1 Des 2026, 17.57–17.58 WIB — homepage PULIH: HTTP 200 via curl (269.132 byte, judul "Idbotani : Belanja mudah produk UMKM"), terkonfirmasi 2x; /produk/detail/wingko-171448 dan /k/ojek juga HTTP 200 (sebelumnya 404 selama outage). Situs pulih antara 08.55 dan 17.57 WIB hari ini (~3,5 hari setelah pertama ditemukan 28 Nov 10:14 WIB). Terkonfirmasi di browser pukul ~18.00–18.03 WIB bahwa beranda tampil normal (header hijau, kolom pencarian, menu, produk lengkap dengan harga). Bukti: komentar retest di Issue #1 (https://github.com/MOLAdev20/qa-kelompok-5/issues/1#issuecomment-7309423635); screenshot beranda pulih (step-03-homepage-recovered-2026-12-01.png) menyusul. Status diubah ke Fixed; Issue #1 ditutup kembali dengan komentar retest ini.
- **Retest result:** 1 Des 2026, 21:14–21:17 WIB — terverifikasi pulih sebagai tamu (cloud browser): homepage tampil normal tanpa 403 — kolom pencarian "Cari di Idbotani...", tombol "Login", "Kategori Pilihan", "Produk Baru Terpopuler", widget "Layanan OJEK". Bukti: step-03-homepage-pulih-2026-12-01.png. Status tetap Fixed.

## Bukti verifikasi

- **Browser (Chrome Extension, Windows):** 28 Nov 2026, 10:14–10:15 WIB — tab sudah menampilkan `403 Forbidden` sejak awal pengecekan; judul halaman "403 Forbidden", teks "403", "Forbidden", "Access to this resource on the server is denied!".
- **curl independen (tanpa browser):** 28 Nov 2026, 03:15:48 UTC — `HTTP/1.1 403 Forbidden`, `Content-Type: text/html`, `Content-Length: 787`, `Server: hcdn`, `platform: hostinger`, `x-hcdn-request-id: 091ef569e446d1bcb8ee14799edc1ff0-bos-edge14`.
- **Konteks waktu:** Pada retest pagi yang sama, 28 Nov 2026 pukul 08:43–08:48 WIB, situs masih bisa diakses dan keenam bug sebelumnya (IDB-BUG-001 s.d. IDB-BUG-006) masih ter-reproduksi. Jadi insiden 403 ini terjadi antara pukul 08:48 dan 10:14 WIB.
- **Catatan:** 403 berarti server menolak akses ke resource, bukan server mati total. Penyebab pastinya (konfigurasi hosting / WAF / permission) ada di sisi server dan belum bisa dipastikan dari sisi QA. Tidak dilakukan login, pengisian form, atau pembelian apa pun selama pengujian ini.

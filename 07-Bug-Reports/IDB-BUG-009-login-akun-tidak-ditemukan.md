# IDB-BUG-009 — Login dengan akun belum terdaftar: notifikasi "Gagal! Akun tidak ditemukan didatabase!"

- **Bug ID:** IDB-BUG-009

- **Title:** Login dengan akun belum terdaftar: notifikasi "Gagal! Akun tidak ditemukan didatabase!"

- **Related Test Case ID:** IDB-BB-006 (Authentication — Open login page)

- **Environment / browser / device:** https://idbotani.com/ (live, production), Chrome Extension di Windows (device browser), 1 Des 2026 ~18:00–18:03 WIB

- **Precondition:** Tidak ada — akses sebagai tamu, tanpa login

- **Steps to reproduce:**

  1. Buka https://idbotani.com/auth/login (tab Masuk).
  2. Isi field "Email / No. Handphone" dengan alamat email yang jelas belum terdaftar: qa-unregistered-test@example.com.
  3. Klik tombol "Masuk".

- **Expected result:** Pesan error yang netral/generik — tidak mengungkapkan apakah email/nomor tersebut terdaftar atau tidak — dengan penulisan yang benar dan arahan yang jelas (mis. tautan langsung ke pendaftaran). Contoh: "Email/nomor atau kode OTP salah. Silakan coba lagi atau daftar akun baru."

- **Actual result:** Notifikasi muncul seketika bersamaan dengan muat ulang halaman dan bersifat persisten (masih terlihat setelah 10+ detik, bukan toast yang hilang sendiri). Teks persisnya: "Gagal! Akun tidak ditemukan didatabase!" — halaman otomatis beralih ke tab Daftar (formulir "Ayo Gabung dan Daftar Sekarang juga!"), tetapi tidak ada tautan atau ajakan eksplisit di dalam notifikasi itu sendiri.

- **Severity:** Medium — fungsi login sendiri bekerja (akun yang belum terdaftar memang ditolak), tetapi isi pesannya bermasalah: (a) mengungkapkan keberadaan akun (user enumeration — penyerang dapat mengecek apakah suatu email terdaftar), (b) penulisan kurang rapi ("didatabase" tanpa spasi) dan nada "Gagal!" yang kasar serta tidak informatif, (c) tidak ada arahan eksplisit di dalam pesan

- **Priority:** P3 — dapat dijadwalkan (aspek user enumeration dapat ditinjau ulang ke prioritas lebih tinggi oleh tim/pemilik produk atau peninjau keamanan)

- **Evidence path:** `05-Manual-Testing/testing-evidence/IDB-BUG-009/execution-notes.md`

- **Reporter / date:** raouy / Selasa, 1 Des 2026, ~18:00–18:03 WIB (11:00–11:03 UTC)

- **Status:** Open

- **Retest result:** 1 Des 2026, ~18:13–18:17 WIB — direproduksi ulang di browser: login dengan qa-unregistered-test@example.com menampilkan lagi notifikasi "Gagal! Akun tidak ditemukan didatabase!" (persisten, halaman beralih ke tab Daftar). Status tetap Open.

- **Retest result:** 2 Des 2026, 08.48 WIB — login dengan qa-tidak-terdaftar-2026@example.com menampilkan lagi notifikasi merah "Gagal! Akun tidak ditemukan didatabase!" dan tidak ada proses lanjutan. Status tetap Open.

## Catatan

- Hanya dipakai satu alamat email dummy yang jelas belum terdaftar; tidak ada akun nyata yang diuji dan tidak ada data pengguna yang diubah.
- Saran perbaikan: ganti dengan pesan generik yang sama untuk semua kegagalan login (akun tidak ada, OTP salah, dan sebagainya), perbaiki ejaan/spasi, dan tambahkan tautan langsung ke pendaftaran di dalam pesan.

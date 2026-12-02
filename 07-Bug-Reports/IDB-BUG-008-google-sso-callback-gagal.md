# IDB-BUG-008 — Daftar/masuk via SSO Google gagal di callback ("Referral google_login Tidak ditemukan")

- **Bug ID:** IDB-BUG-008

- **Title:** Daftar/masuk via SSO Google gagal di callback ("Referral google_login Tidak ditemukan")

- **Related Test Case ID:** IDB-BB-006 (Authentication — Open login page)

- **Environment / browser / device:** https://idbotani.com/ (live, production), Chrome Extension di Windows (device browser), 1 Des 2026 ~18:00–18:03 WIB

- **Precondition:** Tidak ada — akses sebagai tamu, tanpa login; akun Google yang dipakai dipilih sendiri oleh pengguna (Fabian Jsn, fabianjsn@gmail.com)

- **Steps to reproduce:**

  1. Buka https://idbotani.com/auth/login.
  2. Pada tab Masuk, klik tombol "Google" (merah, di bawah pemisah "metode lainnya").
  3. Di pemilih akun Google (accounts.google.com, "Pilih akun — Lanjutkan ke idbotani.com"), pilih akun Fabian Jsn (fabianjsn@gmail.com).
  4. Di layar persetujuan Google "Login ke idbotani.com" (berbagi nama, foto profil, dan alamat email), klik "Lanjutkan".

- **Expected result:** Pengguna berhasil masuk (atau terdaftar, bila akun belum ada) dan diarahkan ke halaman utama sebagai pengguna yang sudah login — sesuai fungsi tombol Google yang ditampilkan di halaman login dan di tab Daftar.

- **Actual result:** Situs kembali ke https://idbotani.com/auth/login dan menampilkan spanduk error merah muda: "Maaf, Referral google_login Tidak ditemukan, Silahkan coba lagi!" — formulir Daftar tampil dan pengguna tetap belum login (header masih menampilkan Login/Register). Alur SSO berfungsi sampai tahap persetujuan Google, lalu gagal di langkah callback/redirect ke idbotani.com. Kemungkinan penyebab: konfigurasi callback/referral "google_login" di sisi server — perlu diverifikasi pengembang, bukan dari sisi QA.

- **Severity:** High — fungsi penting gagal (metode login/daftar yang ditampilkan di halaman login) dan berdampak besar pada alur pengguna; ada workaround lewat login OTP via form (namun jalur OTP sendiri masih bermasalah, lihat IDB-BUG-001/002)

- **Priority:** P2 — siklus perbaikan terdekat (penetapan final oleh tim/pemilik produk)

- **Evidence path:** `05-Manual-Testing/testing-evidence/IDB-BUG-008/execution-notes.md`

- **Reporter / date:** raouy / Selasa, 1 Des 2026, ~18:00–18:03 WIB (11:00–11:03 UTC)

- **Status:** Open

- **Retest result:** 1 Des 2026, ~18:13–18:17 WIB — direproduksi ulang di browser: setelah pilih akun Fabian Jsn dan klik "Lanjutkan" di layar persetujuan Google, spanduk error tampil lagi dengan teks lengkap "Maaf, Referral google_login Tidak ditemukan, Silahkan coba lagi!". Status tetap Open.

- **Retest result:** 2 Des 2026, 08.48 WIB — tombol Google diklik lagi; pemilih akun Google terbuka ("Choose an account to continue to idbotani.com", redirect_uri https://idbotani.com/google_login); berhenti di pemilih akun, tidak ada akun yang dipilih — callback belum teruji ulang hari ini. Status tetap Open (pending klik pengguna).

## Catatan

- Pengujian ini menuntaskan status Google Login yang sebelumnya PENDING sejak 25–28 Nov 2026 (menunggu klik sadar pengguna di pemilih akun Google). Klik tersebut kini sudah dilakukan oleh pengguna sendiri, dan hasilnya gagal seperti di atas.
- Tidak dilakukan pembuatan akun, pesanan, atau pembayaran apa pun selama pengujian ini.

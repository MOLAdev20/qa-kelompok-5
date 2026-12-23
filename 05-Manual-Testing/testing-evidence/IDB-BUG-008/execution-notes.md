# Execution Notes — IDB-BUG-008 (SSO Google)

**Tanggal:** Selasa, 1 Des 2026, ~18:00–18:03 WIB (11:00–11:03 UTC)

**Tester:** raouy (pengujian lewat Chrome Extension di Windows; akun Google dipilih sendiri oleh pengguna)

**Terkait:** IDB-BB-006 (Authentication), `03-QA-Planning/metode-pengetesan.md` (black-box), FLOW-04 di `04-Test-Cases/test-flows.md`

## Konteks

Google Login berstatus PENDING sejak 25–28 Nov 2026 karena memerlukan klik sadar pengguna
di pemilih akun Google. Pengujian ini menuntaskan status tersebut: pemilih akun sudah diklik
oleh pengguna sendiri (akun Fabian Jsn, fabianjsn@gmail.com) dan alur SSO gagal di callback.

## Langkah yang dijalankan

1. Beranda https://idbotani.com/ dibuka dulu dan tampil normal (konfirmasi browser bahwa
   IDB-BUG-007 pulih): header hijau, kolom pencarian "Cari di Idbotani...", tautan
   Login/Register, kartu saldo "Rp 0 / Cashback Rp 0", menu bawah, produk lengkap dengan
   harga (Wingko Rp 3.500, Sambal Pecel Rp 25.000, Dodol Rp 8.000, Milk Cheese Rp 10.000,
   Ikan Hias Platy Coral Rp 990, Ikan Hias Manfish Platinum Rp 4.500).
2. Buka https://idbotani.com/auth/login — tab Masuk tampil: field "Email / No. Handphone",
   tombol "Masuk", "Lupa Password?", link Daftar, pemisah "metode lainnya", tombol "Google".
3. Klik tombol "Google" → diarahkan ke pemilih akun Google (accounts.google.com),
   "Pilih akun — Lanjutkan ke idbotani.com", tanpa error.
4. Pilih akun Fabian Jsn (fabianjsn@gmail.com) → layar persetujuan Google
   "Login ke idbotani.com" (berbagi nama, foto profil, alamat email) → klik "Lanjutkan".
5. Situs kembali ke https://idbotani.com/auth/login dengan spanduk error merah muda:
   "Maaf, Referral google_login Tidak ditemukan..." — formulir Daftar tampil, header masih
   menampilkan Login/Register, pengguna tetap belum login.

## Hasil

- **FAIL** — daftar/masuk via SSO Google tidak dapat dilanjutkan. Gagal di langkah
  callback/redirect ke idbotani.com; kemungkinan konfigurasi callback/referral
  "google_login" di sisi server (perlu diverifikasi pengembang).
- Tidak ada pesanan, pembayaran, atau perubahan data akun selama pengujian.

## Retest 2 Des 2026, 08.48 WIB

Tombol Google diklik lagi dari halaman login; pemilih akun Google terbuka ("Choose an account to continue to idbotani.com", redirect_uri https://idbotani.com/google_login). Berhenti di pemilih akun — tidak ada akun yang dipilih, sesuai batasan (butuh klik pengguna). Callback SSO belum teruji ulang hari ini. IDB-BUG-008 tetap Open.

## Screenshot

- Belum tersedia pada run ini — bukti berupa catatan eksekusi ini dan teks error persis
  di atas. Screenshot spanduk error dapat ditambahkan pada retest berikutnya.

## Retest 3 Des 2026, 08.45 WIB

Tombol Google diklik lagi dari halaman login; pemilih akun Google terbuka normal ("Sign in with Google — Choose an account to continue to idbotani.com", menampilkan akun ramanitia khadifa / ramanitiak@gmail.com "Signed out" dan "Use another account"). Berhenti di pemilih akun — tidak ada akun yang dipilih, sesuai batasan (butuh klik pengguna). Callback SSO belum teruji ulang hari ini. IDB-BUG-008 tetap Open.

## Retest 4 Des 2026, 08.45–08.48 WIB

Tombol Google diklik lagi dari halaman login; pemilih akun Google terbuka normal ("Sign in with Google — Choose an account to continue to idbotani.com", menampilkan akun ramanitia khadifa / ramanitiak@gmail.com "Signed out" dan "Use another account"). Berhenti di pemilih akun — tidak ada akun yang dipilih, sesuai batasan (butuh klik pengguna). Callback SSO belum teruji ulang hari ini. IDB-BUG-008 tetap Open.

## Retest 5 Des 2026, 08.45–08.52 WIB

Tombol Google diklik lagi dari halaman login; pemilih akun Google terbuka normal ("Sign in with Google — Choose an account to continue to idbotani.com", menampilkan akun ramanitia khadifa / ramanitiak@gmail.com "Signed out" dan "Use another account"). Berhenti di pemilih akun — tidak ada akun yang dipilih, sesuai batasan (butuh klik pengguna). Callback SSO belum teruji ulang hari ini. IDB-BUG-008 tetap Open.

## Retest 6 Des 2026, 08.46 WIB

Tombol Google diklik lagi dari halaman login; pemilih akun Google terbuka normal ("Choose an account to continue to idbotani.com", menampilkan akun ramanitia khadifa dan akun Google lain, plus "Use another account"). Berhenti di pemilih akun — tidak ada akun yang dipilih, sesuai batasan (butuh klik pengguna). Callback SSO belum teruji ulang hari ini. IDB-BUG-008 tetap Open.

## Retest 7 Des 2026, 08.50 WIB

Tombol Google diklik lagi dari halaman login (diuji dua kali); pemilih akun Google terbuka normal ("Choose an account to continue to idbotani.com", menampilkan akun ramanitia khadifa "Signed out" dan "Use another account"). Berhenti di pemilih akun — tidak ada akun yang dipilih, sesuai batasan (butuh klik pengguna). Callback SSO belum teruji ulang hari ini. IDB-BUG-008 tetap Open.

## Retest 8 Des 2026, 08.46 WIB

Tombol Google diklik lagi dari halaman login; pemilih akun Google terbuka normal ("Sign in with Google", "Choose an account to continue to idbotani.com", menampilkan akun ramanitiak@gmail.com dan okinguppy@gmail.com, keduanya "Signed out", serta "Use another account"). Berhenti di pemilih akun — tidak ada akun yang dipilih, sesuai batasan (butuh klik pengguna). Callback SSO belum teruji ulang hari ini. IDB-BUG-008 tetap Open.

## Retest 9 Des 2026, 08.45 WIB

Tombol Google diklik lagi dari halaman login; pemilih akun Google terbuka normal ("Sign in with Google", "Choose an account to continue to idbotani.com", menampilkan akun ramanitiak@gmail.com dan okinguppy@gmail.com, keduanya "Signed out", serta "Use another account"). Berhenti di pemilih akun — tidak ada akun yang dipilih, sesuai batasan (butuh klik pengguna). Callback SSO belum teruji ulang hari ini. IDB-BUG-008 tetap Open.

## Retest 11 Des 2026, 08.49 WIB

Tombol Google diklik lagi dari halaman login; pemilih akun Google terbuka normal ("Sign in with Google", "Choose an account to continue to idbotani.com", menampilkan akun ramanitiak@gmail.com dan okinguppy@gmail.com, keduanya "Telah logout", serta "Gunakan akun lain"; redirect_uri https://idbotani.com/google_login). Berhenti di pemilih akun — tidak ada akun yang dipilih, sesuai batasan (butuh klik pengguna). Callback SSO belum teruji ulang hari ini. IDB-BUG-008 tetap Open.

## Retest 12 Des 2026, 08.45 WIB

Tombol Google diklik lagi dari halaman login; pemilih akun Google terbuka normal ("Pilih akun", "untuk melanjutkan ke idbotani.com", menampilkan ramanitiak@gmail.com tanpa label logout dan okinguppy@gmail.com "Telah logout", serta "Gunakan akun lain"). Berhenti di pemilih akun — tidak ada akun yang dipilih, sesuai batasan (butuh klik pengguna). Callback SSO belum teruji ulang hari ini. IDB-BUG-008 tetap Open.

## Retest 13 Des 2026, 08.48 WIB

Tombol Google diklik lagi dari halaman login; pemilih akun Google terbuka normal ("Pilih akun", "Lanjutkan ke idbotani.com", menampilkan ramanitiak@gmail.com tanpa label logout dan okinguppy@gmail.com "Telah logout", serta "Gunakan akun lain"). Berhenti di pemilih akun — tidak ada akun yang dipilih, sesuai batasan (butuh klik pengguna). Callback SSO belum teruji ulang hari ini. IDB-BUG-008 tetap Open.

## Retest 14 Des 2026, ±08.50 WIB

Tombol Google diklik lagi dari halaman login; pemilih akun Google terbuka normal ("Pilih akun", "Lanjutkan ke idbotani.com", menampilkan ramanitiak@gmail.com tanpa label logout dan okinguppy@gmail.com "Telah logout", serta "Gunakan akun lain"). Berhenti di pemilih akun — tidak ada akun yang dipilih, sesuai batasan (butuh klik pengguna). Callback SSO belum teruji ulang hari ini. IDB-BUG-008 tetap Open.

## Retest 15 Des 2026, 08.49 WIB

Tombol Google diklik lagi dari halaman login; pemilih akun Google terbuka normal ("Pilih akun", "Lanjutkan ke idbotani.com", menampilkan ramanitiak@gmail.com tanpa label logout dan okinguppy@gmail.com "Telah logout", serta "Gunakan akun lain"). Berhenti di pemilih akun — tidak ada akun yang dipilih, sesuai batasan (butuh klik pengguna). Callback SSO belum teruji ulang hari ini. IDB-BUG-008 tetap Open.

## Retest 16 Des 2026, 08.46 WIB

Tombol Google diklik lagi dari halaman login; pemilih akun Google terbuka normal ("Pilih akun", "Lanjutkan ke idbotani.com", menampilkan ramanitiak@gmail.com tanpa label logout dan okinguppy@gmail.com "Telah logout", serta "Gunakan akun lain"). Berhenti di pemilih akun — tidak ada akun yang dipilih, sesuai batasan (butuh klik pengguna). Callback SSO belum teruji ulang hari ini. IDB-BUG-008 tetap Open.

## Retest 17 Des 2026, 08.49 WIB

Tombol Google diklik lagi dari halaman login; pemilih akun Google terbuka normal ("Pilih akun", "Lanjutkan ke idbotani.com", menampilkan ramanitiak@gmail.com tanpa label logout dan okinguppy@gmail.com "Telah logout", serta "Gunakan akun lain"). Berhenti di pemilih akun — tidak ada akun yang dipilih, sesuai batasan (butuh klik pengguna). Callback SSO belum teruji ulang hari ini. IDB-BUG-008 tetap Open.

## Retest 18 Des 2026, 08.50 WIB

Tombol Google diklik lagi dari halaman login; pemilih akun Google terbuka normal ("Pilih akun", "Lanjutkan ke idbotani.com", menampilkan ramanitiak@gmail.com tanpa label logout dan okinguppy@gmail.com "Telah logout", serta "Gunakan akun lain"). Berhenti di pemilih akun — tidak ada akun yang dipilih, sesuai batasan (butuh klik pengguna). Callback SSO belum teruji ulang hari ini. IDB-BUG-008 tetap Open.

## Retest 19 Des 2026, 08.47 WIB

Tombol Google diklik lagi dari halaman login; pemilih akun Google terbuka normal ("Login dengan Google", "Pilih akun", "Lanjutkan ke idbotani.com", menampilkan ramanitiak@gmail.com tanpa label logout dan okinguppy@gmail.com "Telah logout", serta "Gunakan akun lain"). Berhenti di pemilih akun — tidak ada akun yang dipilih, sesuai batasan (butuh klik pengguna). Callback SSO belum teruji ulang hari ini. IDB-BUG-008 tetap Open.

## Retest 20 Des 2026, 08.46 WIB

Tombol Google diklik lagi dari halaman login; pemilih akun Google terbuka normal ("Login dengan Google", "Pilih akun", "Lanjutkan ke idbotani.com", menampilkan ramanitiak@gmail.com tanpa label logout dan okinguppy@gmail.com "Telah logout", serta "Gunakan akun lain"). Berhenti di pemilih akun — tidak ada akun yang dipilih, sesuai batasan (butuh klik pengguna). Callback SSO belum teruji ulang hari ini. IDB-BUG-008 tetap Open.

## Retest 21 Des 2026, 08.53 WIB

Tombol Google diklik lagi dari halaman login; pemilih akun Google terbuka normal ("Login dengan Google", "Pilih akun", "Lanjutkan ke idbotani.com", menampilkan ramanitiak@gmail.com tanpa label logout dan okinguppy@gmail.com "Telah logout", serta "Gunakan akun lain"). Berhenti di pemilih akun — tidak ada akun yang dipilih, sesuai batasan (butuh klik pengguna). Callback SSO belum teruji ulang hari ini. IDB-BUG-008 tetap Open.

## Retest 22 Des 2026, 08.44 WIB

Tombol Google diklik lagi dari halaman login; pemilih akun Google terbuka normal ("Pilih akun", "Lanjutkan ke idbotani.com", menampilkan ramanitiak@gmail.com dan okinguppy@gmail.com "Telah logout", serta "Gunakan akun lain"). Berhenti di pemilih akun — tidak ada akun yang dipilih, sesuai batasan (butuh klik pengguna). Callback SSO belum teruji ulang hari ini. IDB-BUG-008 tetap Open.

## Retest 23 Des 2026, 08.44 WIB

Tombol Google diklik lagi dari halaman login; pemilih akun Google terbuka normal ("Pilih akun", "untuk melanjutkan ke idbotani.com", serta "Gunakan akun lain"). Berhenti di pemilih akun — tidak ada akun yang dipilih, sesuai batasan (butuh klik pengguna). Callback SSO belum teruji ulang hari ini. IDB-BUG-008 tetap Open.

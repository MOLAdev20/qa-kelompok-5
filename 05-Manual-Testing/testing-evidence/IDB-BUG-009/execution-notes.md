# Execution Notes — IDB-BUG-009 (Notifikasi login akun belum terdaftar)

**Tanggal:** Selasa, 1 Des 2026, ~18:00–18:03 WIB (11:00–11:03 UTC)

**Tester:** raouy (pengujian lewat Chrome Extension di Windows)

**Terkait:** IDB-BB-006 (Authentication), `03-QA-Planning/metode-pengetesan.md` (black-box), FLOW-04 di `04-Test-Cases/test-flows.md`

## Langkah yang dijalankan

1. Buka https://idbotani.com/auth/login (tab Masuk).
2. Isi field "Email / No. Handphone" dengan qa-unregistered-test@example.com
   (alamat email dummy yang jelas belum terdaftar).
3. Klik tombol "Masuk".

## Hasil

- Notifikasi muncul seketika bersamaan dengan muat ulang halaman dan bersifat persisten
  (masih terlihat setelah 10+ detik, bukan toast yang hilang sendiri).
- Teks persisnya: **"Gagal! Akun tidak ditemukan didatabase!"**
- Halaman otomatis beralih ke tab Daftar (formulir "Ayo Gabung dan Daftar Sekarang juga!"),
  tetapi tidak ada tautan atau ajakan eksplisit di dalam notifikasi itu sendiri.

## Penilaian QA (sisi user)

1. **User enumeration** — pesan mengungkapkan bahwa email tersebut tidak terdaftar, sehingga
   penyerang dapat mengecek apakah suatu email punya akun di situs ini. Sebaiknya gunakan
   pesan generik yang sama untuk semua kegagalan login.
2. **Penulisan** — "didatabase" tanpa spasi; "Gagal!" bernada kasar dan tidak informatif.
3. **Arahan** — tidak ada tautan "Daftar di sini" atau arahan eksplisit di dalam pesan;
   pengguna hanya diarahkan secara implisit lewat perpindahan tab.

## Saran perbaikan

Ganti dengan pesan netral, mis. "Email/nomor atau kode OTP salah. Silakan coba lagi atau
daftar akun baru." beserta tautan langsung ke pendaftaran, dan perbaiki ejaan/spasi.

## Retest 2 Des 2026, 08.48 WIB

Login dengan qa-tidak-terdaftar-2026@example.com menampilkan lagi notifikasi merah "Gagal! Akun tidak ditemukan didatabase!" dan tidak ada proses lanjutan. IDB-BUG-009 tetap Open.

## Screenshot

- Belum tersedia pada run ini — bukti berupa catatan eksekusi ini dan teks notifikasi
  persis di atas. Screenshot notifikasi dapat ditambahkan pada retest berikutnya.

## Retest 3 Des 2026, 08.44–08.45 WIB

Login dengan qa-tidak-terdaftar-2026@example.com menampilkan lagi notifikasi merah muda "Gagal! Akun tidak ditemukan didatabase!" (termasuk ejaan "didatabase") dan tidak ada proses lanjutan. IDB-BUG-009 tetap Open.

## Retest 4 Des 2026, 08.45–08.48 WIB

Login dengan qa-tidak-terdaftar-2026@example.com menampilkan lagi notifikasi merah muda "Gagal! Akun tidak ditemukan didatabase!" (termasuk ejaan "didatabase") dan tidak ada proses lanjutan. IDB-BUG-009 tetap Open. Catatan: laporan tugas browser sempat memberi verdict "FIXED" untuk bug ini — DITOLAK, karena pesan tersebut justru adalah defect-nya (yang diharapkan: pesan netral/generik, ejaan benar, ada tautan daftar).

## Retest 5 Des 2026, 08.45–08.52 WIB

Login dengan qa-tidak-terdaftar-2026@example.com menampilkan lagi notifikasi merah muda "Gagal! Akun tidak ditemukan didatabase!" (termasuk ejaan "didatabase") lalu halaman beralih ke formulir pendaftaran ("Ayo Gabung dan Daftar Sekarang juga!"); tidak ada proses lanjutan. IDB-BUG-009 tetap Open.

## Retest 6 Des 2026, 08.45–08.46 WIB

Login dengan qa-tidak-terdaftar-2026@example.com tidak berpindah ke halaman Token (URL tetap https://idbotani.com/auth/login); notifikasi merah muda "Gagal! Akun tidak ditemukan didatabase!" (termasuk ejaan "didatabase") lalu halaman beralih ke formulir pendaftaran ("Ayo Gabung dan Daftar Sekarang juga!"); tidak ada proses lanjutan. IDB-BUG-009 tetap Open.

## Retest 7 Des 2026, 08.49–08.51 WIB

Login dengan qa-tidak-terdaftar-2026@example.com diuji dua kali (sebelum dan sesudah login ulang, hasil identik): URL tetap https://idbotani.com/auth/login; notifikasi merah muda "Gagal! Akun tidak ditemukan didatabase!" (termasuk ejaan "didatabase") lalu halaman beralih ke formulir pendaftaran ("Ayo Gabung dan Daftar Sekarang juga!"); tidak ada proses lanjutan. IDB-BUG-009 tetap Open.

## Retest 8 Des 2026, 08.45 WIB

Login dengan tidakadaakun12345@gmail.com menampilkan lagi notifikasi merah muda "Gagal! Akun tidak ditemukan didatabase!" (termasuk ejaan "didatabase") lalu halaman beralih ke formulir pendaftaran ("Ayo Gabung dan Daftar Sekarang juga!"); tidak ada proses lanjutan. IDB-BUG-009 tetap Open.

## Retest 9 Des 2026, 08.45 WIB

Login dengan tidakadaakun12345@gmail.com menampilkan lagi notifikasi merah "Gagal! Akun tidak ditemukan didatabase!" (termasuk ejaan "didatabase") lalu halaman beralih ke formulir pendaftaran ("Ayo Gabung dan Daftar Sekarang juga!"); tidak ada proses lanjutan. Catatan: laporan tugas browser sempat memberi verdict "SUDAH DIPERBAIKI" — DITOLAK, karena bukti yang dilaporkan sendiri (banner merah + typo "didatabase" + beralih ke form Daftar) justru adalah defect-nya, identik dengan retest 2–8 Des. IDB-BUG-009 tetap Open.

## Retest 11 Des 2026, 08.49 WIB

Login dengan tidakadaakun12345@gmail.com menampilkan lagi notifikasi merah muda "Gagal! Akun tidak ditemukan didatabase!" (termasuk ejaan "didatabase") lalu halaman beralih ke formulir pendaftaran ("Ayo Gabung dan Daftar Sekarang juga!"); tidak ada proses lanjutan. IDB-BUG-009 tetap Open.

## Retest 12 Des 2026, 08.45 WIB — PESAN BERUBAH

Login dengan tidakadaakun12345@gmail.com kini menampilkan banner merah "Email atau No. Handphone tidak terdaftar, silahkan daftar terlebih dahulu!" (sebelumnya "Gagal! Akun tidak ditemukan didatabase!") lalu halaman beralih ke formulir pendaftaran ("Ayo Gabung dan Daftar Sekarang juga!"). Redaksi membaik, tetapi sistem tetap secara eksplisit membocorkan bahwa akun tidak terdaftar — perilaku inti defect belum hilang. IDB-BUG-009 tetap Open, belum Fixed; perlu keputusan tester/dev apakah pesan baru ini diterima sebagai perbaikan.

## Retest 13 Des 2026, 08.45 WIB — PESAN KEMBALI KE TEKS LAMA

Login dengan tidakadaakun12345@gmail.com menampilkan lagi banner "Gagal! Akun tidak ditemukan didatabase!" lalu halaman beralih ke formulir pendaftaran ("Ayo Gabung dan Daftar Sekarang juga!"). Teks membaik yang teramati 12 Des ("Email atau No. Handphone tidak terdaftar, silahkan daftar terlebih dahulu!") tidak tampil hari ini — perbaikan redaksi tidak bertahan, dan perilaku inti defect (membocorkan status akun tidak terdaftar) tetap ada. Status tetap Open.

## Retest 14 Des 2026, ±08.51 WIB — TEKS LAMA BERTAHAN

Login dengan tidakadaakun12345@gmail.com menampilkan banner "Gagal! Akun tidak ditemukan didatabase!" lalu halaman beralih ke formulir pendaftaran ("Ayo Gabung dan Daftar Sekarang juga!") — sama seperti 13 Des. Teks membaik yang teramati 12 Des ("Email atau No. Handphone tidak terdaftar, silahkan daftar terlebih dahulu!") tidak tampil; perbaikan redaksi tidak bertahan dan perilaku inti defect (membocorkan status akun tidak terdaftar) tetap ada. Status tetap Open.

## Retest 15 Des 2026, 08.46 WIB — TEKS LAMA BERTAHAN

Login dengan tidakadaakun12345@gmail.com menampilkan banner "Gagal! Akun tidak ditemukan didatabase!" lalu halaman beralih ke formulir pendaftaran ("Ayo Gabung dan Daftar Sekarang juga!") — sama seperti 13–14 Des. Teks membaik yang teramati 12 Des ("Email atau No. Handphone tidak terdaftar, silahkan daftar terlebih dahulu!") tidak tampil; perbaikan redaksi tidak bertahan dan perilaku inti defect (membocorkan status akun tidak terdaftar) tetap ada. Status tetap Open.

## Retest 16 Des 2026, 08.46 WIB — TEKS LAMA BERTAHAN

Login dengan tidakadaakun12345@gmail.com menampilkan banner "Gagal! Akun tidak ditemukan didatabase!" lalu halaman beralih ke formulir pendaftaran ("Ayo Gabung dan Daftar Sekarang juga!") — sama seperti 13–15 Des. Teks membaik yang teramati 12 Des ("Email atau No. Handphone tidak terdaftar, silahkan daftar terlebih dahulu!") tidak tampil; perbaikan redaksi tidak bertahan dan perilaku inti defect (membocorkan status akun tidak terdaftar) tetap ada. Status tetap Open.

## Retest 17 Des 2026, 08.50 WIB — TEKS LAMA BERTAHAN

Login dengan tidakadaakun12345@gmail.com menampilkan banner "Gagal! Akun tidak ditemukan didatabase!" lalu halaman beralih ke formulir pendaftaran ("Ayo Gabung dan Daftar Sekarang juga!") — sama seperti 13–16 Des. Teks membaik yang teramati 12 Des ("Email atau No. Handphone tidak terdaftar, silahkan daftar terlebih dahulu!") tidak tampil; perbaikan redaksi tidak bertahan dan perilaku inti defect (membocorkan status akun tidak terdaftar) tetap ada. Status tetap Open.

## Retest 18 Des 2026, 08.50 WIB — TEKS LAMA BERTAHAN

Login dengan qa-tidak-ada-xyz@example.com menampilkan banner "Gagal! Akun tidak ditemukan didatabase!" di halaman Token — sama seperti 13–17 Des. Teks membaik yang teramati 12 Des ("Email atau No. Handphone tidak terdaftar, silahkan daftar terlebih dahulu!") tidak tampil; perbaikan redaksi tidak bertahan dan perilaku inti defect (membocorkan status akun tidak terdaftar) tetap ada. Status tetap Open.

## Retest 19 Des 2026, 08.47 WIB — TEKS LAMA BERTAHAN

Login dengan qa-tidak-ada-xyz@example.com menampilkan banner "Gagal! Akun tidak ditemukan didatabase!" lalu halaman beralih ke formulir pendaftaran ("Ayo Gabung dan Daftar Sekarang juga!") — sama seperti 13–18 Des. Teks membaik yang teramati 12 Des ("Email atau No. Handphone tidak terdaftar, silahkan daftar terlebih dahulu!") tidak tampil; perbaikan redaksi tidak bertahan dan perilaku inti defect (membocorkan status akun tidak terdaftar) tetap ada. Status tetap Open.

## Retest 20 Des 2026, 08.46 WIB — TEKS LAMA BERTAHAN

Login dengan qa-tidak-ada-xyz@example.com menampilkan banner "Gagal! Akun tidak ditemukan didatabase!" lalu halaman beralih ke formulir pendaftaran ("Ayo Gabung dan Daftar Sekarang juga!") — sama seperti 13–19 Des. Teks membaik yang teramati 12 Des ("Email atau No. Handphone tidak terdaftar, silahkan daftar terlebih dahulu!") tidak tampil; perbaikan redaksi tidak bertahan dan perilaku inti defect (membocorkan status akun tidak terdaftar) tetap ada. Status tetap Open.

## Retest 21 Des 2026, 08.43 WIB — TEKS LAMA BERTAHAN

Login dengan qa-tidak-terdaftar-20261221@example.com menampilkan banner "Gagal! Akun tidak ditemukan didatabase!" — sama seperti 13–20 Des. Teks membaik yang teramati 12 Des ("Email atau No. Handphone tidak terdaftar, silahkan daftar terlebih dahulu!") tidak tampil; perbaikan redaksi tidak bertahan dan perilaku inti defect (membocorkan status akun tidak terdaftar) tetap ada. Status tetap Open.

## Retest 22 Des 2026, 08.43 WIB — TEKS LAMA BERTAHAN

Login dengan qa-tidak-terdaftar-20261222@example.com menampilkan banner "Gagal! Akun tidak ditemukan didatabase!" — sama seperti 13–21 Des. Teks membaik yang teramati 12 Des ("Email atau No. Handphone tidak terdaftar, silahkan daftar terlebih dahulu!") tidak tampil; perbaikan redaksi tidak bertahan dan perilaku inti defect (membocorkan status akun tidak terdaftar) tetap ada. Status tetap Open.

## Retest 23 Des 2026, 08.44 WIB — TEKS LAMA BERTAHAN

Login dengan qa-tidak-terdaftar-20261223@example.com menampilkan banner "Gagal! Akun tidak ditemukan didatabase!" — sama seperti 13–22 Des. Teks membaik yang teramati 12 Des ("Email atau No. Handphone tidak terdaftar, silahkan daftar terlebih dahulu!") tidak tampil; perbaikan redaksi tidak bertahan dan perilaku inti defect (membocorkan status akun tidak terdaftar) tetap ada. Status tetap Open.

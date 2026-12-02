# Execution Notes — IDB-BUG-010 (Data Bank tanpa validasi field wajib)

- **Tanggal/waktu:** Rabu, 2 Des 2026, ~23:47–23:48 WIB (16:47–16:49 UTC)
- **Tester:** raouy (akun fabianjsn, ID Konsumen 20261202-0951)
- **Lingkungan:** https://idbotani.com/ (live, production), Chrome Extension di Windows (device browser)
- **Standar acuan:** ISO/IEC/IEEE 29119 (black-box, validasi formulir) dan ISO/IEC 25010:2023 (functional suitability + interaction capability)
- **Test case terkait:** IDB-BB-019 (baru, 2 Des 2026)

## Struktur formulir (halaman edit & tambah, sama)

- "Nama Bank" — dropdown berisi daftar bank (mis. "Allo Bank Indonesia (formerly Bank Harda Internasional)", "Bank Mandiri", "Bank Rakyat Indonesia (BRI)", "Bank Central Asia (BCA)", "Bank Negara Indonesia (BNI)", "Bank Syariah Indonesia (BSI)", dan lain-lain). Tidak ada opsi kosong.
- "No Rekening" — textbox, nilai awal kosong.
- "Atas Nama" — textbox, nilai awal kosong.
- Tidak ada tanda wajib (*) pada label mana pun; pemeriksaan elemen menunjukkan ketiga field tanpa atribut required (hanya kolom "Cari di Idbotani" di header yang punya required).
- Tombol: "Simpan Perubahan" (edit), "Simpan Rekening" (tambah), "Tambahkan Rekening" (daftar).

## Langkah 1 — reproduksi utama (edit record 41, ~23:47 WIB)

- Input: Nama Bank = "Bank Mandiri" (sudah terpilih), No Rekening = (kosong), Atas Nama = (kosong). Klik "Simpan Perubahan".
- Hasil: TIDAK ada pesan error/validasi dan TIDAK ada pesan sukses. Redirect ke https://idbotani.com/members/rekening_bank; record tampil "Nama Bank: Bank Mandiri", "No Rekening: -", "Atas Nama: -".
- Catatan: sebelum pengujian ini, daftar sudah menampilkan record 41 yang sama dalam keadaan "-" / "-"; penyimpanan ulang mengonfirmasi ulang perilaku tersebut.

## Langkah 2 — verifikasi setelah reload

- Halaman Data Bank dimuat ulang; record Bank Mandiri "-" / "-" tetap tampil. Data tidak lengkap benar-benar tersimpan di server.

## Langkah 3 — variasi tambah record baru (~23:48 WIB)

- Halaman Tambah: bank dibiarkan pada default pertama "Allo Bank Indonesia (formerly Bank Harda Internasional)", No Rekening kosong, Atas Nama kosong, klik "Simpan Rekening".
- Hasil: tersimpan tanpa pesan; record baru (ID 42) tampil dengan "-" / "-".

## Langkah 4 — variasi isi No Rekening saja (edit record 42)

- Input: No Rekening = "1234567890" (angka uji), Atas Nama tetap kosong, klik "Simpan Perubahan".
- Hasil: tersimpan; daftar menampilkan "No Rekening: 1234567890", "Atas Nama: -". Atas Nama kosong tetap lolos walau No Rekening terisi.

## Kesimpulan

Bug terkonfirmasi pada ketiga percobaan: tidak ada validasi client-side maupun server-side yang terlihat untuk No Rekening dan Atas Nama kosong, dan tidak ada umpan balik sukses/gagal setelah simpan (hanya redirect).

## Keadaan akhir & pembersihan

- Record 41: Bank Mandiri / "-" / "-". Record 42: Allo Bank Indonesia / "1234567890" (angka uji) / "-".
- Setiap record punya tautan "Edit" dan "Delete" (merah). Tautan Delete TIDAK diklik saat pengujian, jadi ada tidaknya dialog konfirmasi dan hasil penghapusannya belum terverifikasi. Keputusan melengkapi/menghapus diserahkan ke pemilik akun.
- Tidak ada pembayaran/pesanan atau perubahan profil lain; hanya menu Data Bank yang diubah.

## Evidence

- `step-01-data-bank-tanpa-validasi-2026-12-02.png` — halaman daftar Rekening Bank setelah pengujian (kedua record tidak lengkap terlihat). Dikonversi dari PDF tangkapan halaman browser (browser tidak menyimpan screenshot sebagai file PNG; teks tiap langkah dicatat kata-per-kata di atas).

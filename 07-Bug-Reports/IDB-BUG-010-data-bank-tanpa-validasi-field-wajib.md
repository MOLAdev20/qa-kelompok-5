# IDB-BUG-010 — Data Bank bisa disimpan tanpa nomor rekening dan atas nama (tidak ada validasi field wajib)

- **Bug ID:** IDB-BUG-010

- **Title:** Data Bank bisa disimpan tanpa nomor rekening dan atas nama (tidak ada validasi field wajib)

- **Related Test Case ID:** IDB-BB-019 (Member Profile — simpan rekening bank dengan field wajib kosong; test case baru, ditambahkan 2 Des 2026 karena area Data Bank belum tercakup IDB-BB-001 s.d. 018)

- **Environment / browser / device:** https://idbotani.com/ (live, production), Chrome Extension di Windows (device browser), 2 Des 2026 ~23:47–23:48 WIB

- **Precondition:** Login sebagai member fabianjsn (ID Konsumen 20261202-0951); buka menu Data Bank di https://idbotani.com/members/rekening_bank

- **Steps to reproduce:**

  1. Buka https://idbotani.com/members/edit_rekening_bank/41 (record Bank Mandiri yang sudah ada).
  2. Pastikan "Nama Bank" terpilih "Bank Mandiri"; biarkan "No Rekening" dan "Atas Nama" KOSONG.
  3. Klik tombol "Simpan Perubahan".
  4. Muat ulang halaman https://idbotani.com/members/rekening_bank dan periksa record yang tampil.

- **Expected result:** Formulir ditolak saat "No Rekening" dan "Atas Nama" kosong — minimal pesan validasi inline pada field yang kosong, dan data tidak tersimpan. Setelah simpan (berhasil atau gagal) ada umpan balik yang jelas (pesan sukses/gagal).

- **Actual result:** Tidak ada pesan error/validasi apa pun dan tidak ada pesan sukses yang terlihat. Halaman langsung redirect ke https://idbotani.com/members/rekening_bank dan menampilkan record "Nama Bank: Bank Mandiri", "No Rekening: -", "Atas Nama: -". Setelah reload, record yang tidak lengkap itu tetap tampil — jadi benar-benar tersimpan di server, bukan hanya tampilan sementara. Pemeriksaan elemen: tidak ada tanda wajib (*) pada label mana pun dan tidak ada atribut required pada ketiga field (Nama Bank, No Rekening, Atas Nama).

- **Variasi yang diuji (2 Des 2026 ~23:48 WIB):**
  - Tambah record baru di https://idbotani.com/members/tambah_rekening_bank: bank dibiarkan pada nilai default pertama "Allo Bank Indonesia (formerly Bank Harda Internasional)", No Rekening kosong, Atas Nama kosong, klik "Simpan Rekening" — tersimpan tanpa pesan apa pun sebagai record baru (ID 42) dengan "No Rekening: -" / "Atas Nama: -". (Dropdown Nama Bank tidak punya opsi kosong, jadi "semua field kosong" tidak bisa diuji secara harfiah lewat UI.)
  - Edit record 42: isi No Rekening = "1234567890" (angka uji), Atas Nama tetap kosong, klik "Simpan Perubahan" — tersimpan; daftar menampilkan "No Rekening: 1234567890", "Atas Nama: -". Membuktikan Atas Nama kosong tetap lolos walau No Rekening terisi.

- **Standar acuan:** ISO/IEC/IEEE 29119 (black-box — desain uji validasi formulir, kelas ekuivalen input kosong vs terisi; proses pengujian 29119-2:2021) dan ISO/IEC 25010:2023 — functional suitability (fungsi simpan rekening tidak menolak input tidak lengkap) dan interaction capability (tidak ada umpan balik sukses/gagal setelah simpan, hanya redirect).

- **Severity:** High — data rekening adalah data keuangan untuk pencairan/pembayaran; record tidak lengkap tersimpan diam-diam tanpa validasi dan tanpa umpan balik, sehingga bisa gagal saat dipakai dan pengguna tidak tahu simpanannya bermasalah. Penentuan akhir severity/priority ada di tim/pemilik produk.

- **Priority:** P2 — siklus perbaikan berikutnya.

- **Evidence path:** `05-Manual-Testing/testing-evidence/IDB-BUG-010/step-01-data-bank-tanpa-validasi-2026-12-02.png`, `05-Manual-Testing/testing-evidence/IDB-BUG-010/execution-notes.md`

- **Reporter / date:** raouy / Rabu, 2 Des 2026, ~23:47–23:48 WIB (16:47–16:49 UTC)

- **Status:** Open

- **Retest result:** —

- **Catatan:** Record 41 (Bank Mandiri, "-" / "-") sudah tampil tidak lengkap sebelum sesi pengujian ini; penyimpanan ulang di atas mengonfirmasi ulang perilakunya. Record 42 (Allo Bank Indonesia, No Rekening "1234567890", Atas Nama "-") adalah data uji yang dibuat selama sesi ini di akun user sendiri. Setiap record punya tautan "Edit" dan "Delete" (merah) di daftar; dialog konfirmasi Delete belum terverifikasi karena tidak diklik saat pengujian. Keputusan melengkapi/menghapus record diserahkan ke pemilik akun.

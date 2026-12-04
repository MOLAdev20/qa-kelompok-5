# Laporan Akhir QA — Website Idbotani

**DRAF — diperbarui 4 Des 2026.** Status draf karena wawancara belum dilakukan dan
automation belum dieksekusi (lihat §7). Semua angka di bawah ini berasal dari
data aktual repo, bukan asumsi. Retest harian sudah berjalan sampai 4 Des 2026
(log 29 Nov–4 Des, Rama): 9 bug masih Open, 1 Fixed (IDB-BUG-007, homepage 403,
situs pulih 1 Des 2026). Email reset password yang diminta 27 Nov 08.47 WIB
tidak ditemukan di Gmail setelah ~24 jam — keterlambatan tersingkir, mendukung
BUG-001. Login via Google kini tercatat sebagai IDB-BUG-008 (gagal di callback
SSO, 1 Des 2026). IDB-BUG-006 terkonfirmasi sebagai defect nyata pada 4 Des
2026 (lihat §5).

**Kelompok:** Kelompok 5, Kelas V.714, Teknik Informatika, Universitas Pamulang
**Mata kuliah:** Testing & QA Perangkat Lunak — Dosen: Asep Erlan Maulana, S.Kom., M.Kom.
**Objek:** https://idbotani.com/ (live, non-destructive)
**Acuan materi:** Pertemuan 1–16 (Pengantar s.d. Dokumentasi & Tren QA);
khususnya P10 Automation, P11 Regression, P15 Manajemen Bug, P16 Dokumentasi
(Test Plan, Test Case, Test Report).

## 1. Pendahuluan dan Profil Objek

Idbotani adalah marketplace web untuk produk petani dan UMKM Indonesia:
autentikasi (email/WA OTP, Google, lupa password), katalog dan pencarian,
keranjang, layanan Ojek/pengiriman (Instant/Regular, peta, ongkir), konfirmasi
dan pelacakan pesanan, Idbotani Mall, afiliasi, blog/forum, dan multi-bahasa
(ID/EN/ZH). Detail profil ada di `01-Project-Overview/` dan README utama.

Tujuan pengujian (dari README dan test plan): memastikan fungsionalitas utama
berjalan sesuai ekspektasi, mengidentifikasi bug dan masalah UI/UX, dan
memberikan laporan terstruktur beserta rekomendasi.

## 2. Standar dan Kajian Literatur

- ISO/IEC/IEEE 29119 (proses pengujian) dan ISO/IEC 25010 (model kualitas) —
  lihat `02-Standards-References/`.
- Metode: Black-box (Equivalence Partitioning, Boundary Value Analysis —
  P4), didukung Usability/UI Testing dan Compatibility Testing.
- Dokumentasi mengikuti P16: Test Plan (`03-QA-Planning/test-plan.md`),
  Test Case (`04-Test-Cases/test-cases.csv`), dan Test Report (dokumen ini).

## 3. Metodologi

- **Black-box:** 18 test case IDB-BB-001 s.d. 018, dieksekusi manual
  25–27 Nov 2026, retest harian 25 Nov–4 Des 2026 untuk bug terbuka.
- **Grey-box / White-box:** tidak ada akses source code maupun dokumentasi
  internal resmi — folder `05-Manual-Testing/grey-box-testing/` dan
  `white-box-testing/` hanya berisi README. Tidak ada klaim hasil di sini.
- **Automation:** skrip Playwright read-only dibuat 28 Nov 2026
  (`06-Automation-Testing/`), mencakup AT-01 s.d. AT-08. **Belum dieksekusi**
  saat draf ini ditulis — hasilnya tidak diklaim.
- **Regression:** selective regression (P11) — retest kasus terkait bug +
  smoke suite kasus PASS stabil. Rencana lengkap di
  `06-Automation-Testing/regression-plan.md`.
- **Batasan etis:** non-destructive; tidak ada pesanan, pembayaran, atau data
  yang dibuat/diubah di production. IDB-BB-008/009 BLOCKED karena alasan ini.

## 4. Hasil Pengujian Manual

Sumber: `04-Test-Cases/test-cases.csv`, log eksekusi 25–27 Nov 2026,
`05-Manual-Testing/test-metrics-summary-2026-11-26.md`.

**Total: 18 test case — 15 PASS (83%), 1 FAIL (6%), 2 BLOCKED (11%).**

| Area (dari CSV) | Total | PASS | FAIL | BLOCKED |
|---|---|---|---|---|
| Homepage (001) | 1 | 1 | 0 | 0 |
| Navigation (002) | 1 | 1 | 0 | 0 |
| Search (003–004) | 2 | 2 | 0 | 0 |
| Product (005) | 1 | 1 | 0 | 0 |
| Authentication (006) | 1 | 1 | 0 | 0 |
| Cart (007) | 1 | 1 | 0 | 0 |
| Order (008) | 1 | 0 | 0 | 1 |
| Tracking (009) | 1 | 0 | 0 | 1 |
| Responsive (010) | 1 | 1 | 0 | 0 |
| OJEK (011–017) | 7 | 6 | 1 | 0 |
| UI/UX (018) | 1 | 1 | 0 | 0 |
| **Total** | **18** | **15** | **1** | **2** |

Catatan penting atas angka PASS:
- IDB-BB-005, 006, dan 007 berstatus PASS untuk skenario utamanya, tetapi
  masing-masing melahirkan bug (BUG-005, BUG-001/002, BUG-003/004). PASS di
  sini tidak berarti "tanpa temuan".
- IDB-BB-014 (ongkir) PASS dengan catatan: ongkir Rp 0 untuk Instant maupun
  Regular pada jarak 0,09 km — perlu verifikasi apakah tarif benar atau
  kesalahan perhitungan.
- IDB-BB-018 (ganti bahasa) PASS dengan catatan: bekerja via widget Google
  Translate, bukan terjemahan native; sebagian teks tetap Indonesia.

## 5. Defect — Ringkasan

Sumber: `07-Bug-Reports/Bug_Report_Idbotani.md`. Per 4 Des 2026: **9 Open,
1 Fixed** (IDB-BUG-007, homepage 403 — situs pulih 1 Des 2026). Siklus hidup bug
mengikuti P15: New → Open → Fixed → Retest → Closed/Reopen.

| Bug ID | Judul | Severity | Priority | Test Case |
|---|---|---|---|---|
| IDB-BUG-001 | Kode OTP tidak terkirim ke WhatsApp maupun email | High | P1 | IDB-BB-006 |
| IDB-BUG-002 | Kode OTP ditampilkan langsung di halaman verifikasi | High | P1 | IDB-BB-006 |
| IDB-BUG-003 | Kuantitas otomatis naik ke minimal order tanpa pemberitahuan | Low | P3 | IDB-BB-007 |
| IDB-BUG-004 | Mini-keranjang dan ringkasan tidak refresh setelah item dihapus | Low | P3 | IDB-BB-007 |
| IDB-BUG-005 | Format harga di detail produk tanpa awalan "Rp" | Low | P4 | IDB-BB-005 |
| IDB-BUG-006 | Daftar Produk OJEK tidak tampil untuk tamu | Low | P3 | IDB-BB-015 |
| IDB-BUG-007 | Homepage mengembalikan 403 Forbidden, situs tidak bisa diakses | Critical | P1 | Smoke test |
| IDB-BUG-008 | Daftar/masuk via SSO Google gagal di callback | High | P2 | IDB-BB-006 |
| IDB-BUG-009 | Login dengan akun belum terdaftar: notifikasi akun tidak ditemukan | Medium | P3 | IDB-BB-006 |
| IDB-BUG-010 | Data Bank bisa disimpan tanpa nomor rekening dan atas nama | High | P2 | IDB-BB-019 |

**IDB-BUG-006 — terkonfirmasi sebagai defect (4 Des 2026):** pemeriksaan
HTML live `/k/ojek` pada 3 Des 11.08 WIB dan 4 Des 11.06 WIB membuktikan
opsi Delivery/Belanja TIDAK ADA di formulir — dropdown `#kurirJenis` hanya
berisi `Pilih jenis kurir`, Instant, Regular, dan tombol layanan hanya
Instant/Regular; opsi ditulis statis di HTML, bukan via AJAX. Karena itu
`isDeliveryBelanjaType()` tidak pernah bisa true dan `#kurirProdukWrap`
(Daftar Produk) tidak pernah bisa tampil, untuk tamu maupun saat login
(Rama, 27–28 Nov dan 2–4 Des, juga hanya melihat Instant/Regular).
Jadi ini bukan precondition test case yang kurang, melainkan defect nyata:
jenis layanan pemicu Daftar Produk hilang dari formulir. IDB-BB-015 tetap
FAIL, IDB-BUG-006 tetap Open. Detail di
`05-Manual-Testing/testing-evidence/IDB-BB-015/execution-notes.md` dan
`07-Bug-Reports/Bug_Report_Idbotani.md`.
Pemeriksaan HTML yang sama mengonfirmasi BUG-005 masih reproduksi
(harga detail masih `3.500`).

## 6. Hasil Automation

**Belum ada hasil yang valid.** Skrip AT-01 s.d. AT-08 dibuat 28 Nov 2026
dan sudah dicoba sekali di VM: 8 gagal karena
`ERR_TUNNEL_CONNECTION_FAILED` (masalah jaringan VM, bukan FAIL situs —
lihat `06-Automation-Testing/automation-run-2026-11-28.md`). Setelah
dijalankan ulang dari jaringan yang bisa mencapai situs, isi
`06-Automation-Testing/test-results/` dengan versi tool, browser, waktu,
dan PASS/FAIL per ID — jangan isi dokumen ini sebelum itu.

## 7. Yang Belum Selesai (Gap)

- **Wawancara QA (Fase IV.4, `08-Interview/`):** 12 pertanyaan sudah ada,
  wawancara belum dilakukan — bagian ini kosong dan tidak boleh diisi
  dengan jawaban karangan.
- **Automation:** skrip ada, eksekusi belum ada (lihat §6).
- **API Testing (P12), Performance Testing (P13), Security Testing (P14):**
  tidak diuji. Tidak ada dokumentasi API/akses resmi; pengujian beban dan
  keamanan invasif dilarang di production oleh test plan dan disclaimer repo.
- **Grey-box / White-box (P3):** tidak ada akses; hanya black-box yang
  dilaporkan.
- **Cross-browser:** baru Chrome. Firefox/Edge direncanakan lewat
  Playwright (AT-01 s.d. AT-07), belum dieksekusi.
- **Konfirmasi pesanan:** tidak ada test case selain 008/009 yang BLOCKED.
- **Retest harian:** sudah dilakukan Rama 29 Nov–4 Des 2026 (log harian di
  `05-Manual-Testing/`); hasilnya sudah masuk §5. Retest berikutnya:
  ulangi 9 bug terbuka.

## 8. Analisis Kualitas

- Fungsionalitas inti yang bisa diuji sebagai tamu sebagian besar berjalan:
  beranda, kategori, pencarian (cocok dan tidak cocok), detail produk,
  halaman Ojek, validasi form kosong, dan responsivitas mobile.
- Empat temuan High masih Open: dua P1 di autentikasi OTP (BUG-001/002) —
  pengguna tidak bisa menyelesaikan verifikasi lewat jalur normal (kode tidak
  sampai), sementara kode tampil di halaman sehingga meniadakan fungsi
  verifikasi dua faktor; satu P2 di SSO Google (BUG-008, gagal di callback);
  satu P2 di validasi Data Bank (BUG-010, rekening tersimpan tanpa nomor
  rekening dan atas nama). Temuan OTP tetap yang terpenting dan perlu
  ditindaklanjuti pemilik sistem, diikuti validasi Data Bank karena menyangkut
  data keuangan.
- Temuan Low lainnya konsisten dan sudah diretest harian sampai 4 Des 2026
  tanpa perubahan — menunjukkan defect yang stabil, bukan gangguan sesaat.
- Satu-satunya FAIL (IDB-BB-015) kini terkonfirmasi sebagai defect nyata
  (lihat §5): jenis layanan pemicu Daftar Produk hilang dari formulir —
  contoh bahwa akar penyebab harus dibuktikan dari kode dan perilaku situs,
  bukan hanya dari dugaan precondition.

## 9. Kesimpulan

Situs Idbotani layak digunakan untuk alur tamu yang diuji, dengan catatan
dua defect High di autentikasi OTP harus diperbaiki sebelum alur login
diandalkan. Sembilan bug masih Open per 4 Des 2026; satu bug (IDB-BUG-007)
dinyatakan Fixed 1 Des 2026 setelah situs pulih, dengan bukti retest.

## 10. Rekomendasi

1. **P1 — Perbaiki pengiriman OTP (BUG-001)** dan **hentikan penayangan kode
   OTP di halaman verifikasi (BUG-002)**; verifikasi ulang end-to-end
   setelah perbaikan, termasuk email reset password.
2. **P2 — Perbaiki callback SSO Google (BUG-008)** dan **tambahkan validasi
   field wajib di Data Bank (BUG-010):** nomor rekening dan atas nama tidak
   boleh tersimpan kosong; tampilkan pesan validasi inline dan umpan balik
   sukses/gagal setelah simpan.
3. **P3 — Beri pemberitahuan minimal order (BUG-003)** dan **refresh
   mini-cart/ringkasan setelah hapus item (BUG-004)** tanpa perlu reload.
4. **P3 — Kembalikan opsi Delivery/Belanja di formulir OJEK (BUG-006):**
   opsi pemicu Daftar Produk hilang dari formulir, jadi Daftar Produk tidak
   pernah bisa tampil. Bila layanan Delivery/Belanja masih ada, kembalikan
   opsinya; bila layanan itu sudah dihentikan, hapus teks bantuan
   "Khusus layanan Delivery/Belanja" dan logika kondisionalnya agar tidak
   menyesatkan. Perbarui precondition IDB-BB-015 setelah opsi kembali ada.
5. **P4 — Samakan format harga (BUG-005):** tampilkan `Rp 3.500` di detail
   seperti di daftar produk.
6. **Verifikasi ongkir Rp 0 (IDB-BB-014)** dengan tarif resmi sebelum
   disimpulkan benar/salah.
7. Selesaikan wawancara dan eksekusi ulang automation, lalu perbarui
   laporan ini dari DRAF menjadi Final — tanpa mengubah angka yang sudah
   terverifikasi di §4–§5.

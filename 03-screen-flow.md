# 3. Screen Flow

## 3.1 Prinsip Navigasi

Aplikasi mobile menggunakan navigasi berdasarkan status autentikasi. Pengguna tanpa sesi valid hanya dapat mengakses halaman onboarding dan login. Pengguna yang sudah login diarahkan ke dashboard. Dashboard dan response eligibility dari backend menentukan apakah pengguna dapat memulai pengajuan baru atau harus melihat pengajuan/pinjaman yang sudah ada.

Lihat `../../diagrams/02-alur-layar.png`.

## 3.2 Daftar Screen

| ID | Screen | Tujuan |
|---|---|---|
| SCR-01 | Splash / Welcome | Inisialisasi aplikasi dan menentukan halaman tujuan |
| SCR-02 | Login | Autentikasi dengan password atau biometrik perangkat |
| SCR-03 | Registration | Mengambil data dasar pengguna |
| SCR-04 | Identity Upload | Mengambil/mengunggah foto profil dan KTP |
| SCR-05 | Verification | Verifikasi telepon/email dan status KYC |
| SCR-06 | Dashboard | Menampilkan eligibility, ringkasan pinjaman, dan tagihan |
| SCR-07 | Loan Calculator | Mengisi nominal dan tenor; menampilkan estimasi indikatif |
| SCR-08 | Loan Application | Mengambil tujuan dan detail pengajuan |
| SCR-09 | Review & Consent | Meninjau data dan menyetujui disclosure |
| SCR-10 | Submission Result | Mengonfirmasi pengajuan telah diterima |
| SCR-11 | Application Status | Menampilkan status dan timeline review |
| SCR-12 | Loan Detail | Menampilkan pinjaman aktif dan outstanding |
| SCR-13 | Installment Detail | Menampilkan jadwal cicilan bulanan |
| SCR-14 | Notification Center | Menampilkan notifikasi aplikasi |
| SCR-15 | Profile & Settings | Mengelola profil, keamanan, dan logout |

## 3.3 Aturan Navigasi

1. Pengguna belum login diarahkan ke Welcome/Login.
2. Pengguna baru menyelesaikan registrasi, upload dokumen, dan verifikasi yang diwajibkan.
3. Pengguna yang sudah login masuk ke Dashboard.
4. Jika ada pengajuan `SUBMITTED` atau `UNDER_REVIEW`, tampilkan status pengajuan dan jangan tampilkan aksi pengajuan baru.
5. Jika pinjaman aktif belum lunas, tampilkan saldo pinjaman dan detail cicilan; aksi pengajuan baru tidak tersedia.
6. Jika tidak ada pengajuan proses dan pinjaman belum lunas, tampilkan tombol Apply hanya ketika backend mengembalikan `eligible = true`.
7. Backend tetap memvalidasi seluruh target navigasi dan aksi terproteksi; deep link tidak boleh melewati otorisasi.

## 3.4 Cabang Utama

### Pengguna eligible
Dashboard → Loan Calculator → Loan Application → Review & Consent → Submission Result → Application Status.

### Pengajuan sedang diproses
Dashboard → Application Status. Pengguna dapat melihat status, tetapi tidak dapat membuat pengajuan baru.

### Pinjaman sebelumnya belum lunas
Dashboard → Loan Detail → Installment Detail. Tombol Apply tidak tersedia sampai backend memastikan kewajiban sebelumnya sudah diselesaikan.

### Pengajuan disetujui
Application Status → Approval Detail / Loan Detail. Aplikasi harus membedakan status persetujuan dan pencairan dana. Dana tidak boleh ditampilkan tersedia sebelum ada konfirmasi pencairan.

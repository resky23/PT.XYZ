# 6. Spesifikasi Screen Behavior

## 6.1 Aturan UX Global

- Setiap halaman yang menggunakan API memiliki state loading, success, empty, dan error.
- Cegah tap berulang saat proses mutasi sedang berjalan.
- Pertahankan input form yang tidak sensitif setelah error yang dapat diperbaiki.
- Tampilkan validasi per field dan pesan yang dapat ditindaklanjuti.
- Response server menjadi sumber kebenaran untuk eligibility dan status pengajuan.
- Format mata uang sebagai Rupiah (contoh `Rp5.000.000`).
- Jangan menampilkan stack trace, risk score internal, catatan reviewer internal, atau identitas sensitif.
- Jika sesi kedaluwarsa, lakukan refresh bila sesuai; jika gagal, arahkan kembali ke login dengan aman.

## 6.2 Diagram Perilaku Beranda dan Pengajuan

Lihat `../../diagrams/07-perilaku-layar.png` untuk keputusan tampilan beranda berdasarkan status pengajuan dan pinjaman, termasuk kondisi tombol pengajuan aktif atau nonaktif.

## 6.3 Matriks Perilaku Layar

| Screen | Elemen UI | Aksi pengguna | Perilaku sistem / validasi | Hasil |
|---|---|---|---|---|
| SCR-01 Splash / Welcome | Logo, loader, tombol login/register | Membuka aplikasi | Memvalidasi sesi dan konfigurasi aplikasi | Dashboard atau Welcome |
| SCR-02 Login | Email/telepon, password, show/hide, opsi biometrik | Login | Field wajib, rate limit, pesan kredensial salah yang aman, cek status akun | Dashboard |
| SCR-03 Registration | Nama, email, telepon, password, konfirmasi | Submit | Field wajib, keunikan email/telepon, kebijakan password | Identity Upload |
| SCR-04 Identity Upload | Foto profil, capture KTP, preview, retake | Ambil/upload | Validasi tipe/ukuran/signature, progress, retry, storage privat | Verification |
| SCR-05 Verification | OTP, timer resend, status email, status KYC | Isi OTP / verifikasi | Expiry, sekali pakai, batas percobaan, throttling resend | Onboarding selesai atau retry |
| SCR-06 Dashboard | Sapaan, eligibility, outstanding, tagihan berikutnya, action card | Melihat / memilih aksi | Ambil dashboard; tampilkan state sesuai backend | Calculator, status, atau detail pinjaman |
| SCR-07 Loan Calculator | Nominal, tenor, estimasi cicilan | Mengubah input | Nominal > 0 dan <= Rp12 juta; tenor 1–12; estimasi hanya jika kebijakan harga tersedia | Application form |
| SCR-08 Loan Application | Tujuan, nominal, tenor, deklarasi | Melanjutkan | Refresh eligibility; validasi field wajib | Review & Consent |
| SCR-09 Review & Consent | Ringkasan, syarat, checkbox persetujuan | Konfirmasi | Persetujuan eksplisit; validasi server final; idempotency key | Submission Result |
| SCR-10 Submission Result | Nomor referensi, waktu submit, pesan pending | Melanjutkan | Konfirmasi diterima, bukan berarti disetujui | Application Status |
| SCR-11 Application Status | Label status, timeline, nominal, tenor, waktu update | Refresh/lihat | Ambil status server; hindari polling berlebihan | Detail keputusan |
| SCR-12 Loan Detail | Pokok, outstanding, status, tanggal | Melihat | Cek kepemilikan; saldo berasal dari backend | Installment Detail |
| SCR-13 Installment Detail | Jadwal, jatuh tempo, nominal, status | Melihat | Urutkan tanggal; tampilkan paid/unpaid/overdue | Loan Detail |
| SCR-14 Notifications | Daftar, status unread | Membuka/membaca | Pagination; tandai dibaca; deep link harus terotorisasi | Halaman terkait |
| SCR-15 Profile & Settings | Profil, verifikasi, preferensi biometrik, logout | Update/logout | Validasi field yang diizinkan; gunakan prompt biometrik OS; cabut sesi | Profile/Login |

## 6.3 Perilaku State Dashboard

### State A — Tidak ada pengajuan aktif dan tidak ada pinjaman belum lunas
- Outstanding menampilkan `Rp0`.
- Tagihan berikutnya menampilkan empty state.
- Tombol Apply hanya tampil jika backend mengembalikan `eligible = true`.
- Jika KYC belum lengkap, arahkan pengguna ke langkah onboarding yang dibutuhkan.

### State B — Pengajuan sedang diproses
- Tampilkan status `Sedang diproses`.
- Tampilkan nomor referensi, nominal, dan tenor pengajuan.
- Sembunyikan/nonaktifkan aksi pengajuan baru.
- Jelaskan bahwa pengajuan baru belum dapat dibuat selama proses sebelumnya berlangsung.

### State C — Pinjaman sebelumnya belum lunas
- Tampilkan outstanding dan cicilan berikutnya.
- Sediakan akses ke detail pinjaman dan jadwal cicilan.
- Sembunyikan/nonaktifkan aksi pengajuan baru.
- Jelaskan bahwa kewajiban pinjaman sebelumnya harus diselesaikan terlebih dahulu.

## 6.4 Perilaku Halaman Keputusan

### Disetujui
- Tampilkan status disetujui dan ketentuan yang dikembalikan backend.
- Jelaskan langkah selanjutnya hanya jika proses pencairan sudah didefinisikan.
- Trigger notifikasi email dan telepon secara asynchronous.
- Jangan menyatakan dana sudah tersedia sebelum ada konfirmasi pencairan.

### Ditolak
- Tampilkan status ditolak.
- Tampilkan penjelasan untuk pengguna yang telah disetujui bisnis, jika tersedia.
- Jangan membuka risk scoring internal atau catatan reviewer.
- Ketersediaan pengajuan ulang harus berasal dari kebijakan backend; jangan mengasumsikan dapat langsung mengajukan kembali.

## 6.5 Contoh Pesan Validasi

| Kondisi | Pesan untuk pengguna |
|---|---|
| Email tidak valid | Format email belum sesuai. Silakan periksa kembali. |
| Nomor telepon duplikat | Nomor telepon sudah terdaftar. Silakan login. |
| Nominal melebihi batas | Maksimal pengajuan pinjaman adalah Rp12.000.000. |
| Tenor melebihi batas | Maksimal tenor pinjaman adalah 12 bulan. |
| Ada pengajuan aktif | Pengajuan sebelumnya masih dalam proses. |
| Pinjaman belum lunas | Anda masih memiliki pinjaman yang belum lunas. Selesaikan kewajiban sebelumnya sebelum mengajukan kembali. |
| Sesi berakhir | Sesi Anda telah berakhir. Silakan login kembali. |
| Upload gagal | Dokumen belum berhasil diunggah. Periksa koneksi dan coba kembali. |

## 6.6 Accessibility

- Gunakan label yang mudah dibaca dan ukuran area sentuh yang memadai.
- Jangan mengandalkan warna saja untuk menyampaikan status.
- Dukung screen reader dan pengaturan ukuran teks.
- Jelaskan alasan suatu aksi tidak tersedia.
- Wajibkan konfirmasi yang jelas sebelum pengajuan final.

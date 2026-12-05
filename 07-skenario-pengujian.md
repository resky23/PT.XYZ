# 7. Skenario Pengujian dan Acceptance Test

## 7.1 Pendekatan Pengujian

Pengujian mencakup fungsi, penerapan business rule, keamanan, integrasi, dan pemulihan dari kegagalan. Skenario berikut berasal dari kebutuhan pada soal dan kontrol desain yang diusulkan.

## 7.2 Skenario Pengujian Fungsional

| ID | Skenario | Data / kondisi awal | Hasil yang diharapkan |
|---|---|---|---|
| TC-01 | Registrasi dengan data valid | Nama/email/telepon unik, password valid | Akun dibuat dengan status menunggu verifikasi |
| TC-02 | Registrasi dengan email duplikat | Email sudah terdaftar | Registrasi ditolak dengan konflik field |
| TC-03 | Registrasi dengan telepon duplikat | Telepon sudah terdaftar | Registrasi ditolak dengan konflik field |
| TC-04 | Upload KTP valid | JPEG/PNG dalam batas ukuran | Upload diterima dan metadata disimpan |
| TC-05 | Upload file tidak didukung | Executable atau MIME tidak didukung | Upload ditolak |
| TC-06 | Login password valid | Akun aktif dan password benar | Sesi diterbitkan |
| TC-07 | Login password salah | Password tidak benar | Pesan aman; rate limit berlaku |
| TC-08 | Biometric unlock | Perangkat mendukung biometrik dan kredensial aman tersedia | Prompt OS membuka kredensial tersimpan; backend memvalidasi sesi |
| TC-09 | Dashboard tanpa pinjaman | Tidak ada loan account | Outstanding = 0 dan tidak ada cicilan berikutnya |
| TC-10 | Dashboard dengan pinjaman aktif | Akun aktif dan ada cicilan belum dibayar | Outstanding dan tagihan berikutnya tampil |
| TC-11 | Submit nominal batas atas | Nominal = Rp12.000.000 | Diterima jika aturan eligibility lain terpenuhi |
| TC-12 | Submit nominal di atas batas | Nominal = Rp12.000.001 | Ditolak dengan validation error |
| TC-13 | Submit tenor batas atas | Tenor = 12 bulan | Diterima jika syarat lain terpenuhi |
| TC-14 | Submit tenor di atas batas | Tenor = 13 bulan | Ditolak dengan validation error |
| TC-15 | Submit nominal nol/negatif | Nominal <= 0 | Ditolak |
| TC-16 | Submit saat pengajuan pending | Sudah ada `SUBMITTED` | Ditolak dengan HTTP 409 |
| TC-17 | Submit saat under review | Sudah ada `UNDER_REVIEW` | Ditolak dengan HTTP 409 |
| TC-18 | Submit saat pinjaman belum lunas | Outstanding pinjaman aktif > 0 | Ditolak dengan HTTP 409 |
| TC-19 | Melihat pengajuan sendiri | Pengajuan milik pengguna login | Detail pengajuan dikembalikan |
| TC-20 | Melihat pengajuan pengguna lain | Pengajuan milik orang lain | Response not found/forbidden; tidak ada kebocoran data |
| TC-21 | Keputusan disetujui | Reviewer berwenang menyetujui | Status tercatat dan loan account dibuat satu kali |
| TC-22 | Keputusan ditolak | Reviewer berwenang menolak | Status tercatat; loan account tidak dibuat |
| TC-23 | Notifikasi persetujuan | Event approval sudah commit | Job pengiriman email dan telepon dibuat |
| TC-24 | Provider notifikasi tidak tersedia | Provider mengembalikan transient failure | Retry berjalan; status pengajuan tetap approved |

## 7.3 Pengujian Concurrency dan Idempotency

| ID | Skenario | Hasil yang diharapkan |
|---|---|---|
| TC-25 | Dua pengajuan simultan dari pengguna yang sama | Maksimal satu pengajuan dibuat; request lain diblokir |
| TC-26 | Retry request sama dengan idempotency key dan payload sama | Response/pengajuan awal dikembalikan |
| TC-27 | Key yang sama digunakan dengan payload berbeda | HTTP 409 idempotency conflict |
| TC-28 | Publisher event approval restart | Event outbox akhirnya terkirim tanpa efek bisnis ganda |
| TC-29 | Callback/event approval duplikat | Loan account tidak dibuat lebih dari satu kali |

## 7.4 Pengujian Keamanan

- Pastikan access token diwajibkan pada seluruh endpoint terproteksi.
- Pastikan pengguna tidak dapat mengakses dokumen, loan account, cicilan, atau pengajuan milik pengguna lain.
- Pastikan refresh token rotation dan pencabutan sesi saat logout.
- Pastikan OTP memiliki expiry, penggunaan satu kali, batas percobaan, dan throttling resend.
- Pastikan upload menolak file signature tidak valid dan ukuran berlebih.
- Pastikan data sensitif tidak masuk ke log.
- Pastikan endpoint reviewer hanya dapat diakses role yang sesuai.
- Pastikan rate limit dan proteksi brute force berjalan.

## 7.5 Definition of Done

- Semua kebutuhan Must memiliki bukti pengujian lulus.
- Business rule ditegakkan melalui backend test, bukan hanya UI.
- Kontrak API dan error code terdokumentasi.
- Akses data sensitif diperiksa melalui otorisasi.
- Pengajuan pinjaman aman terhadap concurrency dan idempotent.
- Kegagalan notifikasi dapat dipantau dan di-retry.
- Keputusan bisnis yang masih terbuka terdokumentasi dan memiliki pihak penanggung jawab untuk konfirmasi.

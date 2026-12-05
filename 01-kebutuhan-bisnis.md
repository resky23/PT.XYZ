# 1. Kebutuhan Bisnis dan Ruang Lingkup

## 1.1 Latar Belakang

Dalam soal technical assessment, PT XYZ digambarkan sebagai perusahaan fintech yang ingin memperluas jangkauan pengguna melalui aplikasi mobile untuk layanan pinjaman online. Aplikasi yang diusulkan memungkinkan pengguna melakukan registrasi, login, pengajuan pinjaman, serta memantau sisa kewajiban dan tagihan.

Dokumen ini menerjemahkan high-level user story pada soal menjadi kebutuhan fungsional, aturan bisnis, asumsi, dan kriteria penerimaan.

## 1.2 Tujuan

- Menyediakan proses onboarding dan autentikasi yang mudah digunakan.
- Memungkinkan pengguna yang memenuhi syarat mengajukan pinjaman sesuai batas produk.
- Menampilkan status pengajuan dan kewajiban pembayaran secara jelas.
- Mencegah pengajuan pinjaman yang tumpang tindih sesuai aturan pada soal.
- Memberikan notifikasi ketika pengajuan disetujui.

## 1.3 Pemangku Kepentingan

| Stakeholder | Kepentingan / tanggung jawab |
|---|---|
| Pengguna | Registrasi, login, pengajuan, status, informasi tagihan |
| Product Owner | Kebijakan produk, limit, perjalanan pengguna, prioritas |
| Operations / Reviewer | Pemeriksaan dan pencatatan keputusan pengajuan |
| Risk / Credit | Kebijakan kelayakan dan keputusan kredit |
| Compliance / Legal | KYC, privasi, perlindungan konsumen, regulasi |
| Customer Support | Pertanyaan dan penanganan kendala pengguna |
| Engineering / QA | Pengembangan, integrasi, pengujian, operasional |

## 1.4 Kebutuhan Fungsional

| ID | Kebutuhan | Prioritas | Kriteria penerimaan |
|---|---|---|---|
| FR-01 | Registrasi dengan nama lengkap, email, nomor telepon, foto profil, dan KTP | Must | Data valid diterima; email/telepon duplikat ditolak; status dokumen terlihat |
| FR-02 | Login menggunakan password | Must | Kredensial valid menghasilkan sesi; kredensial salah menghasilkan pesan aman |
| FR-03 | Login biometrik jika perangkat mendukung | Should | Pengguna yang pernah login dapat membuka kredensial tersimpan melalui prompt biometrik OS |
| FR-04 | Melihat sisa hutang dan tagihan bulanan | Must | Dashboard menampilkan outstanding dan informasi cicilan jika memiliki pinjaman |
| FR-05 | Mengajukan pinjaman | Must | Nominal tidak melebihi Rp12.000.000 dan tenor tidak melebihi 12 bulan |
| FR-06 | Menerima keputusan diterima atau ditolak | Must | Status pengajuan dapat dilihat dan perubahan status tercatat |
| FR-07 | Menerima notifikasi email dan nomor telepon ketika disetujui | Must | Event approval membuat proses pengiriman ke email dan kanal telepon terdaftar |
| FR-08 | Memblokir pengajuan baru ketika pengajuan lain masih diproses | Must | Backend menolak pengajuan saat status `SUBMITTED` atau `UNDER_REVIEW` |
| FR-09 | Memblokir pengajuan baru selama pinjaman sebelumnya belum lunas | Must | Backend menolak pengajuan jika masih ada pinjaman aktif dengan kewajiban belum lunas |
| FR-10 | Melihat status/riwayat pengajuan | Recommended | Pengguna dapat melihat pengajuan terakhir dan status terkini |

## 1.5 Aturan Bisnis

| ID | Aturan |
|---|---|
| BR-01 | Maksimal pokok pinjaman yang diajukan adalah Rp12.000.000. |
| BR-02 | Maksimal tenor adalah 12 bulan. |
| BR-03 | Nominal pengajuan harus lebih besar dari nol. |
| BR-04 | Tenor berupa bilangan bulat antara 1 sampai 12 bulan. |
| BR-05 | Pengguna tidak boleh memiliki lebih dari satu pengajuan dalam status proses. |
| BR-06 | Pengguna tidak dapat mengajukan pinjaman baru selama pinjaman sebelumnya belum lunas. |
| BR-07 | Keputusan diterima/ditolak hanya dapat dilakukan oleh reviewer atau proses keputusan yang berwenang. |
| BR-08 | Notifikasi persetujuan dikirim ke email dan kanal telepon terdaftar. |
| BR-09 | Status pengiriman notifikasi terpisah dari status pengajuan. Kegagalan notifikasi tidak membatalkan keputusan persetujuan. |
| BR-10 | Backend menjadi sumber kebenaran untuk status kelayakan dan pengajuan. |

**Definisi usulan BR-05:** status yang dianggap sedang diproses adalah `SUBMITTED` dan `UNDER_REVIEW`.  
**Definisi usulan BR-06:** pinjaman dianggap belum lunas jika akun pinjaman aktif masih memiliki outstanding atau minimal satu cicilan belum dibayar. Definisi akuntansi final perlu dikonfirmasi dengan Finance/Risk.

## 1.6 Kebutuhan Non-Fungsional

| Area | Kebutuhan yang diusulkan |
|---|---|
| Security | TLS saat transmisi, enkripsi data tersimpan, hashing password, least privilege |
| Privacy | Dokumen KTP dan foto bersifat privat dan hanya dapat diakses melalui alur terotorisasi |
| Availability | Health check, monitoring, backup, dan prosedur restore |
| Reliability | Retry notifikasi dan idempotency pada pengajuan pinjaman |
| Auditability | Mencatat perubahan akun, KYC, keputusan, dan status pinjaman |
| Performance | Pagination dan index pada kolom pencarian/filter utama |
| Maintainability | Batas modul yang jelas, dokumentasi API, automated test |
| Accessibility | Label jelas, kontras terbaca, dukungan screen reader, pesan error yang membantu |

## 1.7 Asumsi dan Pertanyaan Terbuka

| ID | Topik | Asumsi / pertanyaan yang diusulkan |
|---|---|---|
| OQ-01 | Persyaratan “foto” | Diartikan sebagai foto profil dan gambar KTP. Perlu konfirmasi apakah selfie/liveness dan foto belakang KTP diperlukan. |
| OQ-02 | Verifikasi | OTP telepon dan verifikasi email direkomendasikan; perlu konfirmasi apakah wajib sebelum pengajuan. |
| OQ-03 | Pemeriksaan KYC | Untuk tahap awal diasumsikan ada pemeriksaan manual oleh operations; vendor e-KYC belum ditentukan. |
| OQ-04 | Pengambil keputusan | Persetujuan/penolakan dilakukan reviewer berwenang atau decision engine di masa depan. |
| OQ-05 | Harga pinjaman | Bunga, biaya, denda, pembulatan, dan rumus cicilan belum tersedia di soal. |
| OQ-06 | Minimal pinjaman | Belum disebutkan; sebaiknya menjadi parameter konfigurasi produk. |
| OQ-07 | Pencairan | Belum disebutkan; perlu ditentukan apakah approval dan pencairan merupakan proses/status berbeda. |
| OQ-08 | Pembayaran | Payment gateway, kanal pembayaran, rekonsiliasi, dan aturan posting belum disebutkan. |
| OQ-09 | Notifikasi telepon | Perlu konfirmasi apakah menggunakan SMS, WhatsApp Business, atau provider lain. |
| OQ-10 | Pengajuan ulang setelah ditolak | Perlu ditetapkan masa tunggu dan aturan kelayakan pengajuan ulang. |

## 1.8 Ringkasan Kriteria Penerimaan

Solusi dinilai sesuai dengan soal apabila pengguna dapat melakukan registrasi dan login, melihat kewajiban pinjaman, mengajukan pinjaman sesuai limit, melihat keputusan, dan menerima notifikasi persetujuan. Sistem wajib mencegah pengajuan yang tumpang tindih serta pengajuan baru ketika pinjaman sebelumnya belum lunas.

# 2. Arsitektur Solusi

## 2.1 Pendekatan Arsitektur

Arsitektur yang direkomendasikan untuk rilis pertama adalah **modular monolith** yang diakses melalui API gateway. Kapabilitas bisnis dipisahkan menjadi modul Identity, Customer/KYC, Loan Application, Loan Account/Billing, dan Notification. Pada tahap awal modul dapat dijalankan dalam satu aplikasi backend, tetapi batas tanggung jawabnya tetap jelas agar dapat dipisahkan menjadi service tersendiri apabila kebutuhan skala, organisasi, atau deployment mengharuskannya.

Pendekatan ini lebih pragmatis untuk produk awal: transaksi lebih sederhana, lebih sedikit risiko kegagalan antar-service, dan beban operasional lebih rendah dibanding langsung membangun banyak microservices.

## 2.2 Komponen Logis

Lihat `../../diagrams/01-arsitektur-solusi.png`.

| Komponen | Tanggung jawab |
|---|---|
| Mobile application | Registrasi, login, pengambilan dokumen, pengajuan, dashboard, tagihan |
| WAF / load balancer | Filter trafik di sisi edge, routing TLS, distribusi trafik |
| API gateway | Routing request, rate limit, validasi access token, correlation ID |
| Identity module | Registrasi, login password, OTP, pengelolaan sesi |
| Customer & KYC module | Profil pengguna, status KYC, metadata dokumen |
| Loan application module | Pemeriksaan kelayakan, pembuatan pengajuan, keputusan reviewer, riwayat status |
| Loan account & billing module | Akun pinjaman, sisa kewajiban, jadwal cicilan |
| Notification module | Record notifikasi, template, publikasi ke queue |
| PostgreSQL | Sumber data transaksional utama |
| Private object storage | File KTP dan foto profil |
| Message queue dan worker | Pengiriman notifikasi asynchronous dan retry |
| Operations console | Antarmuka terbatas untuk reviewer berwenang |
| Observability platform | Log, metrics, tracing, alert |

## 2.3 Opsi Teknologi

Pemilihan teknologi berikut merupakan usulan dan perlu disesuaikan dengan standar tim engineering.

| Layer | Opsi | Alasan |
|---|---|---|
| Mobile | Flutter atau native Android/iOS | Satu codebase lintas platform atau kemampuan spesifik platform |
| Backend | Java Spring Boot atau ASP.NET Core | Mendukung REST API, validasi, security, dan transaksi |
| API | REST/JSON + OpenAPI | Kontrak integrasi jelas |
| Database | PostgreSQL | ACID transaction, constraint, model relasional |
| Object storage | Private bucket S3-compatible | Penyimpanan dokumen identitas yang aman |
| Queue | RabbitMQ atau managed message queue | Memisahkan proses notifikasi dari request utama |
| Cache | Redis (opsional) | Rate limit atau cache sementara; bukan sumber data utama |
| Deployment | Container | Deployment konsisten antar-environment |
| Monitoring | Centralized log, metrics, distributed tracing | Troubleshooting dan visibilitas operasional |

## 2.4 Alur Proses Utama

### Registrasi dan dokumen identitas

1. Aplikasi mengirim data registrasi.
2. Identity module memvalidasi field dan keunikan data.
3. Backend membuat data customer dengan status verifikasi awal.
4. Pengguna mengunggah foto profil/KTP melalui URL upload sementara atau endpoint upload terautentikasi.
5. Backend memvalidasi tipe file, signature, ukuran, dan hasil malware scan.
6. Metadata dokumen disimpan di PostgreSQL; file disimpan di private object storage.
7. Proses verifikasi/KYC memperbarui status.
8. Akses pengajuan pinjaman dibuka setelah pemeriksaan yang diwajibkan selesai, sesuai kebijakan bisnis yang dikonfirmasi.

### Pengajuan pinjaman

1. Aplikasi meminta status eligibility.
2. Backend memeriksa prasyarat akun/KYC, pengajuan yang sedang diproses, dan pinjaman yang belum lunas.
3. Pengguna mengirim nominal dan tenor.
4. Backend memvalidasi batas produk dan mengulangi pemeriksaan eligibility di dalam transaksi.
5. Backend membuat pengajuan dengan status `SUBMITTED`.
6. Reviewer berwenang atau decision process mencatat keputusan.
7. Jika disetujui, sistem membuat loan account dan jadwal cicilan.
8. Event approval disimpan ke outbox dan dikirim secara asynchronous ke queue/worker.
9. Worker mengirim email dan notifikasi telepon serta mencatat status delivery provider.

### Dashboard dan tagihan

1. Aplikasi meminta data dashboard.
2. Backend mengambil loan account pengguna, outstanding, dan cicilan belum dibayar berikutnya.
3. Jika belum ada pinjaman, `loanSummary` dan `nextInstallment` dikembalikan sebagai `null`.
4. Status eligibility dikirim terpisah agar aplikasi menampilkan tindakan yang sesuai.

## 2.5 Arsitektur Keamanan

- Semua trafik API menggunakan HTTPS/TLS.
- Password disimpan sebagai salted adaptive hash (misalnya Argon2id atau bcrypt), bukan enkripsi yang dapat dibalik.
- Access token berumur pendek; refresh token dirotasi dan dapat dicabut.
- Kredensial refresh di perangkat disimpan menggunakan secure storage platform (Android Keystore / iOS Keychain).
- Pemeriksaan biometrik dilakukan oleh sistem operasi di perangkat. Backend tidak menerima template biometrik.
- File KTP/foto bersifat privat, terenkripsi, dan diakses melalui pemeriksaan otorisasi serta signed URL berumur pendek jika sesuai.
- Fungsi review internal menggunakan role-based access control dan autentikasi kuat.
- Rate limit dan proteksi abuse diterapkan pada login, OTP, upload dokumen, dan pengajuan pinjaman.
- Password, OTP, token, dan nomor KTP lengkap tidak boleh masuk ke application log.
- Aktivitas sensitif dicatat dalam audit trail.

## 2.6 Keandalan dan Konsistensi Data

### Kontrol eligibility transaksional

Response GET eligibility dapat menjadi kedaluwarsa. Karena itu endpoint POST pengajuan wajib memeriksa ulang eligibility dalam transaksi yang sama dengan pembuatan pengajuan.

Implementasi yang direkomendasikan:
- Lock baris customer yang stabil (atau gunakan strategi isolation/constraint setara).
- Periksa pengajuan berstatus proses dan pinjaman belum lunas.
- Validasi nominal dan tenor.
- Insert pengajuan dan record idempotency.
- Commit secara atomik.

### Pengiriman notifikasi

Jangan memanggil provider email/SMS sebagai bagian dari transaksi database approval. Simpan keputusan approval dan event outbox secara atomik. Worker mengirim event, melakukan retry dengan backoff untuk kegagalan sementara, dan mencatat status delivery. Dengan demikian gangguan provider tidak membatalkan keputusan bisnis.

## 2.7 Gambaran Deployment

Deployment umum dapat terdiri dari:
- Public edge / WAF
- API gateway
- Backend application container minimal dua instance
- Managed PostgreSQL dengan backup dan akses jaringan terbatas
- Private object storage
- Message queue dan worker
- Operations console di belakang VPN/SSO atau kontrol akses yang disetujui
- Centralized log, metrics, tracing, dan alerting

Topologi aktual, region, RTO/RPO, ambang scaling, dan cloud vendor merupakan keputusan implementasi yang belum disebutkan dalam soal.

## 2.8 Trade-off Arsitektur

| Keputusan | Manfaat | Trade-off |
|---|---|---|
| Modular monolith di awal | Transaksi dan operasional lebih sederhana | Batas modul harus dijaga secara disiplin |
| PostgreSQL sebagai source of truth | Konsistensi kuat dan constraint relasional | Perlu pengelolaan schema dan index |
| Queue untuk notifikasi | Resilien dan tidak memblokir request utama | Perlu monitoring retry dan dead-letter |
| Private object storage | File besar terpisah dari data transaksi | Perlu alur upload/download yang aman |
| REST API | Mudah dipahami dan diintegrasikan | Perlu versioning dan tata kelola kontrak |

# 4. Desain Database dan ERD

## 4.1 Prinsip Desain Data

- PostgreSQL diusulkan sebagai sumber data transaksional utama.
- Gunakan UUID sebagai primary key untuk entitas yang direferensikan dari luar.
- Simpan nominal uang sebagai integer rupiah atau decimal presisi tetap; jangan gunakan floating point.
- Simpan file dokumen identitas di private object storage; database hanya menyimpan metadata dan object key.
- Gunakan riwayat status eksplisit untuk kebutuhan audit.
- Terapkan unique constraint dan pemeriksaan eligibility transaksional untuk mencegah pengajuan ganda.

Lihat `../../diagrams/03-model-data-erd.png`.

## 4.2 Daftar Entitas

| Entitas | Tujuan |
|---|---|
| `users` | Akun pengguna, kontak, status akun dan KYC |
| `user_documents` | Metadata foto profil/KTP dan status review |
| `auth_sessions` | Hash refresh token, device, expiry/revocation |
| `loan_applications` | Nominal pokok, tenor, tujuan, status pengajuan |
| `application_status_history` | Riwayat perubahan status pengajuan |
| `loan_accounts` | Pinjaman disetujui/aktif dan outstanding |
| `installments` | Nominal cicilan, jatuh tempo, status pembayaran |
| `notifications` | Kanal, template, status pengiriman, timestamp |
| `audit_logs` | Jejak aktivitas sensitif |

## 4.3 Atribut Utama

### users
- `id` UUID PK
- `full_name` VARCHAR
- `email` VARCHAR UNIQUE
- `phone` VARCHAR UNIQUE
- `password_hash` VARCHAR
- `account_status` VARCHAR
- `kyc_status` VARCHAR
- `created_at`, `updated_at` TIMESTAMP

### user_documents
- `id` UUID PK
- `user_id` UUID FK → users.id
- `document_type` VARCHAR (`PROFILE_PHOTO`, `KTP_FRONT`, dan lainnya)
- `object_key` VARCHAR
- `mime_type` VARCHAR
- `review_status` VARCHAR
- `uploaded_at` TIMESTAMP

### loan_applications
- `id` UUID PK
- `user_id` UUID FK → users.id
- `requested_amount_idr` BIGINT
- `tenor_months` SMALLINT
- `purpose` VARCHAR
- `status` VARCHAR
- `idempotency_key` VARCHAR
- `submitted_at`, `decided_at` TIMESTAMP

### loan_accounts
- `id` UUID PK
- `user_id` UUID FK → users.id
- `application_id` UUID UNIQUE FK → loan_applications.id
- `principal_idr` BIGINT
- `outstanding_idr` BIGINT
- `tenor_months` SMALLINT
- `status` VARCHAR
- `disbursement_date`, `maturity_date` DATE

### installments
- `id` UUID PK
- `loan_account_id` UUID FK → loan_accounts.id
- `installment_no` SMALLINT
- `due_date` DATE
- `amount_due_idr`, `amount_paid_idr` BIGINT
- `status` VARCHAR
- `paid_at` TIMESTAMP

## 4.4 Ringkasan Relasi

- Satu user dapat memiliki banyak dokumen dan sesi.
- Satu user dapat mengirim banyak pengajuan sepanjang waktu.
- Satu pengajuan memiliki banyak record riwayat status.
- Satu pengajuan yang disetujui maksimal membuat satu loan account.
- Satu loan account memiliki banyak installment.
- Satu user dapat menerima banyak notifikasi dan menghasilkan banyak audit record.

## 4.5 Constraint dan Index

| Objek | Constraint / index |
|---|---|
| `users.email` | Unique; normalisasi huruf sebelum disimpan |
| `users.phone` | Unique; normalisasi ke E.164 |
| `loan_applications` | Check amount > 0 dan <= 12.000.000 |
| `loan_applications` | Check tenor antara 1 dan 12 |
| `loan_applications.idempotency_key` | Unique dalam scope user/API |
| `loan_accounts.application_id` | Unique agar satu aplikasi tidak membuat loan account ganda |
| `installments` | Unique `(loan_account_id, installment_no)` |
| `loan_applications` | Index `(user_id, status)` |
| `loan_accounts` | Index `(user_id, status)` |
| `installments` | Index `(loan_account_id, due_date, status)` |
| `notifications` | Index `(user_id, created_at)` |

## 4.6 Konsep Query Eligibility

Pengguna dapat mengajukan pinjaman hanya jika:
- akun aktif dan pemeriksaan onboarding/KYC yang diwajibkan sudah lolos (gate rekomendasi; perlu konfirmasi kebijakan);
- tidak ada pengajuan dengan status `SUBMITTED` atau `UNDER_REVIEW`;
- tidak ada pinjaman aktif dengan outstanding atau cicilan yang belum dibayar.

Query eligibility saja tidak cukup. Pengajuan final harus mengulangi pemeriksaan dalam transaksi dengan strategi concurrency control.

## 4.7 Definisi Status

| Entitas | Status | Arti |
|---|---|---|
| Application | `SUBMITTED` | Pengajuan diterima dan menunggu pemeriksaan |
| Application | `UNDER_REVIEW` | Pemeriksaan sedang berlangsung |
| Application | `APPROVED` | Pengajuan disetujui |
| Application | `REJECTED` | Pengajuan ditolak |
| Loan account | `ACTIVE` | Kewajiban pinjaman masih berjalan |
| Loan account | `PAID_OFF` | Seluruh kewajiban sudah diselesaikan |
| Installment | `UNPAID` | Belum ada pembayaran yang diposting |
| Installment | `PARTIALLY_PAID` | Pembayaran kurang dari nominal tagihan |
| Installment | `PAID` | Tagihan sudah diselesaikan |
| Installment | `OVERDUE` | Jatuh tempo terlewati dan masih ada kewajiban |

Transisi akuntansi final perlu divalidasi dengan Finance dan Risk.

# 5. Spesifikasi API

## 5.1 Konvensi API

- Base URL: `/api/v1`
- Protokol: HTTPS
- Payload: JSON (`application/json`)
- Autentikasi: `Authorization: Bearer <access_token>`
- Format waktu: timestamp ISO 8601 UTC; tanggal menggunakan `YYYY-MM-DD`.
- Nominal uang: integer rupiah.
- Endpoint list menggunakan cursor atau page-based pagination.
- Setiap request sebaiknya memiliki correlation/request ID.
- Endpoint yang mengubah data mendukung idempotency apabila retry dapat membuat data ganda.

## 5.2 Diagram Alur Pemeriksaan Kelayakan API

Lihat `../../diagrams/06-alur-api-kelayakan.png` untuk alur validasi token, batas nominal dan tenor, pemeriksaan pengajuan/pinjaman yang masih aktif, pencegahan pengajuan bersamaan, serta respons HTTP.

## 5.3 Daftar Endpoint

| Method | Endpoint | Auth | Tujuan |
|---|---|---|---|
| POST | `/auth/register` | Public | Registrasi pengguna |
| POST | `/auth/verify-otp` | Public | Verifikasi OTP telepon |
| POST | `/auth/login` | Public | Login password |
| POST | `/auth/refresh` | Refresh token | Rotasi token sesi |
| POST | `/auth/logout` | User | Cabut sesi |
| GET | `/users/me` | User | Ambil profil pengguna |
| PATCH | `/users/me` | User | Update field profil yang diizinkan |
| POST | `/users/me/documents` | User | Memulai upload dokumen |
| POST | `/users/me/documents/{documentId}/complete` | User | Konfirmasi upload selesai |
| GET | `/users/me/documents` | User | Melihat status dokumen |
| GET | `/loans/eligibility` | User | Cek kelayakan |
| POST | `/loan-applications` | User | Mengirim pengajuan |
| GET | `/loan-applications/current` | User | Ambil pengajuan proses/terakhir |
| GET | `/loan-applications/{id}` | User | Detail pengajuan |
| GET | `/dashboard` | User | Ringkasan dan tagihan berikutnya |
| GET | `/loan-accounts` | User | Daftar pinjaman milik sendiri |
| GET | `/loan-accounts/{id}` | User | Detail pinjaman |
| GET | `/loan-accounts/{id}/installments` | User | Jadwal cicilan |
| GET | `/notifications` | User | Daftar notifikasi |
| PATCH | `/notifications/{id}/read` | User | Tandai notifikasi sudah dibaca |

## 5.3 Format Response Standar

Response sukses:
```json
{
  "success": true,
  "data": {},
  "meta": { "requestId": "req-123" }
}
```

Response error:
```json
{
  "success": false,
  "error": {
    "code": "LOAN_APPLICATION_BLOCKED",
    "message": "Pengajuan sebelumnya masih diproses atau pinjaman masih belum lunas."
  },
  "meta": { "requestId": "req-123" }
}
```

## 5.4 Detail API

### A. Registrasi

`POST /api/v1/auth/register`

Request:
```json
{
  "fullName": "Contoh Pengguna",
  "email": "customer@example.com",
  "phone": "+6281234567890",
  "password": "ExamplePassword#123"
}
```

Response `201 Created`:
```json
{
  "success": true,
  "data": {
    "userId": "b2c1a3d0-1111-4111-8111-111111111111",
    "accountStatus": "PENDING_VERIFICATION",
    "nextStep": "VERIFY_PHONE"
  },
  "meta": { "requestId": "req-001" }
}
```

Validasi:
- Nama lengkap wajib diisi.
- Format email harus valid dan unik.
- Nomor telepon dinormalisasi dan harus unik.
- Password mengikuti kebijakan keamanan yang ditentukan.
- Password di-hash sebelum disimpan.

### B. Verifikasi OTP

`POST /api/v1/auth/verify-otp`

Request:
```json
{
  "phone": "+6281234567890",
  "challengeId": "challenge-001",
  "otp": "123456"
}
```

Response `200 OK`:
```json
{
  "success": true,
  "data": {
    "verified": true,
    "accountStatus": "ACTIVE"
  },
  "meta": { "requestId": "req-002" }
}
```

OTP harus memiliki masa berlaku singkat, hanya dapat digunakan sekali, memiliki batas percobaan, dan rate limit. Nilai OTP tidak boleh dicatat di log.

### C. Login

`POST /api/v1/auth/login`

Request:
```json
{
  "identifier": "customer@example.com",
  "password": "ExamplePassword#123",
  "deviceId": "device-abc"
}
```

Response `200 OK`:
```json
{
  "success": true,
  "data": {
    "accessToken": "<short-lived-access-token>",
    "refreshToken": "<rotating-refresh-token>",
    "expiresIn": 900,
    "user": {
      "id": "b2c1a3d0-1111-4111-8111-111111111111",
      "fullName": "Contoh Pengguna"
    }
  },
  "meta": { "requestId": "req-003" }
}
```

Biometrik merupakan kemudahan di sisi aplikasi. Setelah login kredensial berhasil, aplikasi dapat menyimpan refresh credential di secure storage perangkat dan meminta prompt biometrik OS untuk membukanya. Backend tetap memvalidasi token. Template biometrik tidak dikirim ke backend.

### D. Memulai Upload Dokumen

`POST /api/v1/users/me/documents`

Request:
```json
{
  "documentType": "KTP_FRONT",
  "fileName": "ktp-front.jpg",
  "mimeType": "image/jpeg",
  "fileSize": 2450000
}
```

Response `201 Created`:
```json
{
  "success": true,
  "data": {
    "documentId": "doc-001",
    "uploadUrl": "<short-lived-private-upload-url>",
    "objectKey": "private/customer-id/kyc/doc-001"
  },
  "meta": { "requestId": "req-004" }
}
```

Aplikasi mengunggah file ke URL sementara, lalu memanggil:
`POST /api/v1/users/me/documents/doc-001/complete`

Backend memeriksa keberadaan object, file signature, MIME type, ukuran, dan hasil malware scan sebelum status dokumen dinyatakan siap direview.

### E. Cek Kelayakan Pinjaman

`GET /api/v1/loans/eligibility`

Response eligible:
```json
{
  "success": true,
  "data": {
    "eligible": true,
    "reasons": [],
    "maxAmountIdr": 12000000,
    "maxTenorMonths": 12
  },
  "meta": { "requestId": "req-005" }
}
```

Response tidak eligible:
```json
{
  "success": true,
  "data": {
    "eligible": false,
    "reasons": [
      {
        "code": "ACTIVE_APPLICATION",
        "message": "Pengajuan sebelumnya masih dalam proses."
      }
    ],
    "maxAmountIdr": 12000000,
    "maxTenorMonths": 12
  },
  "meta": { "requestId": "req-006" }
}
```

### F. Mengirim Pengajuan Pinjaman

`POST /api/v1/loan-applications`

Headers:
```http
Authorization: Bearer <access-token>
Idempotency-Key: 6f2d7b8e-unique-request-key
```

Request:
```json
{
  "amountIdr": 5000000,
  "tenorMonths": 6,
  "purpose": "Modal usaha"
}
```

Response `201 Created`:
```json
{
  "success": true,
  "data": {
    "applicationId": "app-001",
    "status": "SUBMITTED",
    "amountIdr": 5000000,
    "tenorMonths": 6,
    "submittedAt": "2026-12-04T02:30:00Z"
  },
  "meta": { "requestId": "req-007" }
}
```

Kemungkinan error:
- `400 VALIDATION_ERROR`: nominal atau tenor tidak valid.
- `401 UNAUTHORIZED`: token tidak ada/tidak valid/kedaluwarsa.
- `409 LOAN_APPLICATION_BLOCKED`: terdapat pengajuan proses atau pinjaman belum lunas.
- `409 IDEMPOTENCY_CONFLICT`: key yang sama digunakan dengan payload berbeda.

### G. Melihat Detail Pengajuan

`GET /api/v1/loan-applications/{applicationId}`

Response:
```json
{
  "success": true,
  "data": {
    "applicationId": "app-001",
    "status": "UNDER_REVIEW",
    "amountIdr": 5000000,
    "tenorMonths": 6,
    "submittedAt": "2026-12-04T02:30:00Z",
    "decidedAt": null,
    "decisionMessage": null
  },
  "meta": { "requestId": "req-008" }
}
```

Backend wajib memastikan pengajuan tersebut milik pengguna yang sedang login.

### H. Dashboard

`GET /api/v1/dashboard`

Response dengan pinjaman aktif:
```json
{
  "success": true,
  "data": {
    "eligibility": {
      "eligible": false,
      "blockingReason": "UNPAID_LOAN"
    },
    "loanSummary": {
      "loanAccountId": "loan-001",
      "principalIdr": 5000000,
      "outstandingIdr": 3500000,
      "status": "ACTIVE"
    },
    "nextInstallment": {
      "dueDate": "2027-01-04",
      "amountDueIdr": 900000,
      "status": "UNPAID"
    }
  },
  "meta": { "requestId": "req-009" }
}
```

Jika belum memiliki pinjaman, `loanSummary` dan `nextInstallment` bernilai `null`.

### I. Daftar Cicilan

`GET /api/v1/loan-accounts/{loanAccountId}/installments`

Response:
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "installmentNo": 1,
        "dueDate": "2027-01-04",
        "amountDueIdr": 900000,
        "amountPaidIdr": 0,
        "status": "UNPAID"
      }
    ]
  },
  "meta": { "requestId": "req-010" }
}
```

## 5.5 HTTP Status dan Katalog Error

| HTTP | Error code | Arti |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Field atau input bisnis tidak valid |
| 401 | `UNAUTHORIZED` | Autentikasi tidak ada/tidak valid |
| 403 | `FORBIDDEN` | Pengguna tidak memiliki izin |
| 404 | `RESOURCE_NOT_FOUND` | Data tidak ada atau tidak dapat diakses pemanggil |
| 409 | `LOAN_APPLICATION_BLOCKED` | Ada pengajuan proses atau pinjaman belum lunas |
| 409 | `IDEMPOTENCY_CONFLICT` | Key yang sama digunakan untuk request berbeda |
| 413 | `FILE_TOO_LARGE` | Dokumen melebihi batas ukuran |
| 415 | `UNSUPPORTED_MEDIA_TYPE` | Tipe file tidak diizinkan |
| 429 | `RATE_LIMITED` | Request terlalu banyak |
| 500 | `INTERNAL_ERROR` | Kesalahan server yang tidak terduga |

## 5.6 Sequence Pengajuan Pinjaman

Lihat `../../diagrams/04-loan-sequence.png`.

Poin terpenting: eligibility diperiksa dua kali. Pemeriksaan pertama untuk pengalaman pengguna, pemeriksaan kedua pada transaksi final untuk mencegah dua request bersamaan lolos berdasarkan hasil eligibility yang sudah kedaluwarsa.

## 5.7 Idempotency dan Concurrency

- Client membuat idempotency key unik untuk setiap percobaan pengajuan.
- Server menyimpan key, user, request hash, dan application ID hasilnya.
- Key sama + payload sama mengembalikan hasil awal.
- Key sama + payload berbeda menghasilkan `409 IDEMPOTENCY_CONFLICT`.
- Pemeriksaan eligibility final dan insert pengajuan dilakukan secara atomik.
- Lock baris customer yang stabil atau gunakan strategi isolasi/constraint database setara.
- Database mencegah pembuatan loan account lebih dari satu untuk aplikasi yang sama.

## 5.8 Pola Notifikasi Persetujuan

Gunakan transactional outbox:
1. Simpan keputusan approval, loan account, dan jadwal cicilan dalam transaksi database.
2. Simpan event outbox dalam transaksi yang sama.
3. Publisher meneruskan event ke queue.
4. Worker mengirim email dan notifikasi telepon.
5. Catat hasil delivery masing-masing kanal dan lakukan retry untuk kegagalan sementara.

Keputusan pengajuan tidak boleh dibatalkan hanya karena provider email/SMS sedang bermasalah.

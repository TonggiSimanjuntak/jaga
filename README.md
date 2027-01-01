# JAGA

Platform web untuk membantu masyarakat **mengecek**, **melaporkan**, dan **mendapat bantuan** terkait pinjaman online ilegal dan judi online di Indonesia. Dibuat untuk hackathon dengan tema **"NextGen Secure: Building the Future of Trusted Web Ecosystems"**.

Repositori ini berisi dua bagian:

| Folder | Isi |
|---|---|
| `jaga-backend/` | REST API (Go + Fiber + GORM + PostgreSQL) |
| `jaga-web/` | Aplikasi web (React + Vite) |

## Fitur Utama

| Fitur | Keterangan |
|---|---|
| **Cek aplikasi** | Pengguna mengetik nama aplikasi atau situs. Backend mencari kemiripan nama (fuzzy search dengan `pg_trgm`) ke data entitas legal dan data entitas berbahaya, lalu mengembalikan status `aman`, `mirip_waspada`, atau `terkonfirmasi_bahaya` |
| **Lapor** | Formulir laporan bertahap (data, bukti, review, kirim). Pelapor boleh anonim. File bukti dienkripsi sebelum disimpan |
| **Lacak laporan** | Pelapor mengecek status laporan dengan ID laporan, tanpa perlu akun |
| **Panel verifikator** | Login dua tahap (password + OTP email). Verifikator melihat daftar laporan, membuka bukti, lalu menerima atau menolak laporan. Laporan yang diterima memperbarui data entitas berbahaya |
| **Chatbot JAGA** | Asisten percakapan berbasis Gemini yang bisa mengecek nama, memandu kuis risiko, membantu menyusun laporan, dan mengecek status laporan (lihat bagian berikut) |
| **Edukasi dan bantuan korban** | Halaman materi edukasi dan panduan darurat bagi korban |

## Chatbot JAGA

Chatbot memakai **Gemini API dengan function calling**. Gemini tidak menjawab status sebuah nama dari ingatannya sendiri; ia meminta backend menjalankan fungsi Go yang membaca database, lalu menyusun jawaban dari hasil fungsi tersebut.

```
Pesan user → backend → Gemini
                         │ minta panggil fungsi, misalnya cari_entitas("DanaCepat")
                         ▼
               backend menjalankan fungsi Go → hasil dari database
                         │
                         ▼
               Gemini menyusun jawaban dari hasil itu → user
```

| Fungsi yang bisa dipanggil | Kegunaan |
|---|---|
| `cari_entitas` | Mengecek status sebuah nama aplikasi, situs, rekening, atau nomor WA |
| `ambil_pertanyaan_kuis` | Mengambil pertanyaan kuis risiko (skenario pencegahan atau penanganan) |
| `submit_jawaban_kuis` | Menghitung skor dan level risiko dari jawaban kuis |
| `submit_laporan` | Mengirim laporan, **setelah** draf ditunjukkan dan disetujui user |
| `cek_status_laporan` | Mengecek status laporan berdasarkan ID |

Pengaman yang diterapkan:

- *System prompt* mewajibkan chatbot memanggil fungsi sebelum menyimpulkan status sebuah nama, melarang mengarang angka, dan mengarahkan kasus serius ke kanal resmi (OJK, Satgas PASTI, kepolisian).
- Riwayat percakapan disimpan per sesi (berdasarkan *fingerprint* pengguna) dan dikirim ulang ke Gemini sebagai konteks.
- Batas 10 pesan per sesi, rate limit 15 pesan per menit, dan maksimal 5 putaran *function call* per pesan.

Kode utama: `jaga-backend/internal/service/chat_service.go` dan `jaga-backend/internal/utils/gemini_*.go`. Tampilan chat: `jaga-web/src/components/chat/ChatWidget.jsx`.

## Teknologi

| Bagian | Teknologi |
|---|---|
| Backend | Go, Fiber, GORM, PostgreSQL (ekstensi `pg_trgm`) |
| Autentikasi | JWT (berlaku 8 jam) + OTP lewat email (SMTP Gmail), password di-hash |
| AI | Gemini API (`gemini-3.5-flash-lite`) dengan function calling |
| Frontend | React 19, Vite, React Router, lucide-react |

## Arsitektur

Backend memakai alur berlapis: **routes → handler → service → repository → model**, dengan interface di lapisan repository dan service.

```
jaga-backend/
├── cmd/
│   ├── api/main.go          # menjalankan server
│   ├── seed/main.go         # mengisi data awal
│   └── testgemini/main.go   # uji coba koneksi Gemini
└── internal/
    ├── config/              # membaca .env
    ├── database/            # koneksi PostgreSQL, AutoMigrate, pg_trgm
    ├── models/              # struct tabel
    ├── repository/          # akses data
    ├── service/             # logika bisnis (termasuk chatbot)
    ├── handler/             # menerima request HTTP
    ├── routes/              # daftar endpoint dan rate limiter
    ├── middleware/          # cek token dan hak akses
    └── utils/               # JWT, OTP, hash, enkripsi, email, Gemini

jaga-web/src/
├── pages/                   # halaman publik, lapor, lacak, admin
├── components/              # navigasi, chat, animasi, form, feedback
├── layouts/                 # layout publik dan admin
└── context/                 # state alur laporan
```

## Keamanan

- Login verifikator dua tahap: password, lalu kode OTP yang dikirim ke email.
- Hak akses per peran (misalnya `can_manage_users`, `can_approve_report`) diperiksa di middleware.
- Rate limiter pada endpoint login, OTP, cek, lapor, testimoni, dan chat.
- File bukti dienkripsi **AES-256** sebelum disimpan, nama file diacak, dan tipe file dicek dari isi file, bukan dari ekstensi.
- Data kontak pelapor disimpan terpisah dari laporan, dan hanya ada bila pelapor tidak memilih anonim.
- Setiap perubahan status laporan dicatat di tabel log (audit trail).
- *Fingerprint* pengirim (hash IP + User-Agent) dipakai untuk membatasi laporan berulang dari sumber yang sama.

## Cara Menjalankan

### Backend

Yang perlu disiapkan: Go dan PostgreSQL.

```bash
cd jaga-backend
copy .env.example .env      # di Git Bash / macOS / Linux: cp .env.example .env
```

Isi `.env`:

| Variabel | Keterangan |
|---|---|
| `APP_PORT` | Port backend, contoh `8080` |
| `DATABASE_URL` | Koneksi PostgreSQL ke database `jaga_db` |
| `JWT_SECRET` | Teks acak yang panjang |
| `SMTP_*` | Email Gmail dan App Password untuk mengirim OTP |
| `EVIDENCE_ENCRYPTION_KEY` | Kunci AES, **harus 32 karakter** |
| `GEMINI_API_KEY` | API key Gemini untuk chatbot |

Buat database, lalu jalankan:

```bash
psql -U postgres -c "CREATE DATABASE jaga_db;"
go mod tidy
go run ./cmd/api
```

Tabel dan ekstensi `pg_trgm` dibuat otomatis (AutoMigrate) saat server pertama kali berjalan.

Untuk mengisi data awal (akun admin, entitas legal, entitas berbahaya, pertanyaan kuis, dan level risiko), **ubah dulu email dan password admin di `cmd/seed/main.go`**, lalu jalankan:

```bash
go run ./cmd/seed
```

### Frontend

Yang perlu disiapkan: Node.js.

```bash
cd jaga-web
npm install
```

Buat file `jaga-web/.env`:

```
VITE_API_URL=http://localhost:8080
```

Lalu jalankan:

```bash
npm run dev
```

Buka `http://localhost:5173`. Backend mengizinkan permintaan dari `http://localhost:5173` dan `http://localhost:3000`.

## Ringkasan API

Format response: `{ "success": true, "message": "...", "data": ... }`. Endpoint bertanda ✅ membutuhkan header `Authorization: Bearer <token>`.

| Method | Endpoint | Token | Keterangan |
|---|---|---|---|
| POST | `/auth/login` | | Tahap 1: email + password, lalu OTP dikirim ke email |
| POST | `/auth/verify-otp` | | Tahap 2: email + OTP, mengembalikan token |
| GET | `/auth/me` | ✅ | Data akun yang sedang login |
| POST | `/auth/users` | ✅ | Admin mendaftarkan verifikator baru |
| GET | `/check/search?q=...` | | Cek nama aplikasi atau situs |
| GET | `/check/quiz/questions` | | Pertanyaan kuis risiko |
| POST | `/check/quiz/submit` | | Kirim jawaban kuis, mendapat skor dan level risiko |
| GET | `/check/threats` | | Daftar entitas berbahaya |
| POST | `/report/submit` | | Kirim laporan (multipart/form-data, dengan bukti) |
| GET | `/report/:id/status` | | Status laporan tanpa login |
| GET | `/report/` | ✅ | Daftar laporan (verifikator) |
| GET | `/report/:id` | ✅ | Detail laporan |
| GET | `/report/evidence/:evidenceId` | ✅ | File bukti yang sudah didekripsi |
| GET | `/report/:id/draft` | ✅ | Draf teks laporan untuk diteruskan ke lembaga resmi |
| POST | `/report/:id/verify` | ✅ | Terima atau tolak laporan |
| GET | `/testimonials` | | Testimoni yang sudah dipublikasikan |
| POST | `/testimonials/submit` | | Kirim testimoni |
| POST | `/testimonials/:id/upvote` | | Dukung sebuah testimoni |
| GET | `/testimonials/pending` | ✅ | Testimoni yang menunggu tinjauan |
| POST | `/testimonials/:id/review` | ✅ | Setujui atau tolak testimoni |
| POST | `/chat` | | Kirim pesan ke chatbot JAGA |

Contoh request yang lebih rinci ada di `jaga-backend/README.md`.

## Keterbatasan

- Fitur kuis dan testimoni sudah tersedia di backend, tetapi belum memiliki halaman di frontend. Kuis saat ini hanya bisa diakses lewat chatbot.
- Chatbot membutuhkan API key Gemini, dan kualitas jawabannya bergantung pada model tersebut.
- Pengiriman OTP bergantung pada akun Gmail dan App Password.
- Alamat frontend yang diizinkan (CORS) masih ditulis langsung di kode untuk lingkungan lokal.
- Belum ada pengujian otomatis (unit test).

## Pembuat

**Tonggi Simanjuntak**

- GitHub: [TonggiSimanjuntak](https://github.com/TonggiSimanjuntak)
- LinkedIn: [Tonggi Simanjuntak](https://www.linkedin.com/in/tonggi-simanjuntak-371a0b398)

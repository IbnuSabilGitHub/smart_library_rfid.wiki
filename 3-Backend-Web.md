# Backend Web
File sumber relevan

File-file berikut digunakan sebagai konteks untuk pembuatan halaman wiki ini:

- [web/lib/db.ts](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/lib/db.ts)
- [web/lib/library-service.ts](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/lib/library-service.ts)
- [web/lib/telegram.ts](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/lib/telegram.ts)
- [web/lib/types.ts](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/lib/types.ts)

Backend web berfungsi sebagai arsitektur sisi server untuk proyek Smart Library RFID, yang dibangun sepenuhnya menggunakan Next.js App Router dan Node.js native `node:sqlite`. Ini bertindak sebagai jembatan orkestrasi antara terminal fisik ESP32, UI dashboard manajemen, dan integrasi eksternal seperti Bot Telegram.

Untuk rincian teknis yang komprehensif, lihat halaman turunan berikut:

- [[Model Domain & Layanan Perpustakaan|3.1-Model-Domain-&-Layanan-Perpustakaan]]
- [[Lapisan Database|3.2-Lapisan-Database]]
- [[Rute API HTTP|3.3-Rute-API-HTTP]]
- [[Integrasi Bot Telegram|3.4-Integrasi-Bot-Telegram]]

---

## 3.1. Model Domain & Layanan Perpustakaan

Model domain menetapkan antarmuka TypeScript yang bertipe kuat (strongly typed) dan union untuk mode perangkat (`DeviceMode`), aksi pemindaian (`ScanAction`), entitas sirkulasi (`MemberRecord`, `BookRecord`, `LoanRecord`), dan agregasi dashboard (`DashboardSnapshot`). Definisi-definisi ini dideklarasikan dalam `web/lib/types.ts:1-165`.

Logika bisnis dienkapsulasi di dalam `web/lib/library-service.ts:1-240`, yang mengoordinasikan validasi UID, autentikasi API key (`verifyDeviceApiKey` pada `web/lib/library-service.ts:131-145`), dan operasi database atomik.

[Flowchart Diagram]

*Gambar 1: Alur verifikasi permintaan Layanan Domain.*

Sources: `web/lib/types.ts:1-165`, `web/lib/library-service.ts:1-240`

---

## 3.2. Lapisan Database

Persistensi data mengandalkan SQLite melalui Node.js native `DatabaseSync` (`web/lib/db.ts:3-3`). Konfigurasi database menerapkan mode journaling `WAL`, pengetikan ketat (`STRICT`), dan batasan foreign key (`web/lib/db.ts:31-44`).

Migrasi skema dan inisialisasi menangani pembuatan tabel otomatis untuk `members`, `books`, `loans`, `telemetry`, dan `device_state` (`web/lib/db.ts:31-110`), bersama dengan pembantu connection pooling seperti `withImmediateTransaction` (`web/lib/db.ts:185-190`). Untuk desain skema terperinci, lihat [[Lapisan Database|3.2-Lapisan-Database]].

Loading diagram…

*Gambar 2: Pemetaan skema inisialisasi database SQLite.*

Sources: `web/lib/db.ts:1-190`

---

## 3.3. Rute API HTTP

Backend mengekspos endpoint RESTful yang dikelompokkan ke dalam dua domain utama di bawah `app/api/`:

1. **API Perangkat (`/api/device/*`)**: Dikonsumsi langsung oleh firmware ESP32 untuk penyerapan telemetri, sinkronisasi status, dan pemrosesan pemindaian RFID. Memerlukan verifikasi header `x-api-key`.
2. **API Manajemen (`/api/members`, `/api/books`, `/api/loans`, `/api/dashboard`, dll.)**: Dikonsumsi oleh UI dashboard Next.js untuk operasi CRUD administratif dan alur kerja sirkulasi.

Untuk detail tentang jalur endpoint, payload permintaan, dan kontrak respons, lihat [[Rute API HTTP|3.3-Rute-API-HTTP]].

Sources: `web/lib/library-service.ts:127-145`, `web/lib/types.ts:143-164`

---

## 3.4. Integrasi Bot Telegram

Peringatan real-time dan penanganan perintah jarak jauh didukung oleh modul long polling dan webhook Bot Telegram yang terletak di `web/lib/telegram.ts:1-216`.

Layanan ini mengevaluasi telemetri sensor terhadap batas ambang (threshold) untuk memicu notifikasi (`notifyEnvironmentAlert` pada `web/lib/telegram.ts:91-122`) dan memproses perintah chat administratif seperti `/status`, `/mute`, `/unmute`, dan `/test` dengan penegakan otorisasi chat (`web/lib/telegram.ts:161-172`). Untuk informasi lebih lanjut, lihat [[Integrasi Bot Telegram|3.4-Integrasi-Bot-Telegram]].

Sources: `web/lib/telegram.ts:1-216`
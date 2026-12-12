# Tooling, Pengujian & Operasional
Berkas sumber relevan

Berkas-berkas berikut digunakan sebagai konteks untuk pembuatan halaman wiki ini:

- [web/AGENTS.md](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/AGENTS.md?plain=1)
- [web/package.json](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/package.json)
- [web/scripts/e2e-sim.mjs](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/scripts/e2e-sim.mjs)
- [web/scripts/inject-data.mjs](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/scripts/inject-data.mjs)
- [web/scripts/seed-demo.mjs](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/scripts/seed-demo.mjs)

## Tujuan & Ruang Lingkup

Halaman ini memberikan gambaran tingkat tinggi tentang tooling operasional, alur kerja pengujian, skrip pemeliharaan database, dan konvensi repositori yang digunakan di seluruh basis kode Smart Library RFID. Alat-alat ini memastikan penyediaan lingkungan yang kokoh, injeksi data non-destruktif, simulasi end-to-end otomatis dari kontrak firmware-API ESP32, dan standar kualitas kode yang ketat [web/package.json#1-41](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/package.json#L1-L41)[web/scripts/seed-demo.mjs#1-20](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/scripts/seed-demo.mjs#L1-L20)[web/scripts/e2e-sim.mjs#1-20](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/scripts/e2e-sim.mjs#L1-L20)

Sebagai halaman induk, bagian ini menguraikan titik masuk operasional inti. Untuk informasi terperinci, silakan merujuk ke halaman anak:

- Pembuatan database, inisialisasi skema, dan seeding demo: [[Skrip Database & Seeding|5.1-Skrip-Database-&-Seeding]]
- Harness simulasi terisolasi dan pengujian kontrak device-API: [[Harness Simulasi E2E|5.2-Harness-Simulasi-E2E]]
- Konfigurasi build, aturan pemformatan, dan konvensi repo: [[Konvensi Repositori & Konfigurasi Build|5.3-Konvensi-Repositori-&-Konfigurasi-Build]]

---

## 5.1. Skrip Database & Seeding

Backend mengandalkan integrasi SQLite bawaan Node.js (`node:sqlite`) dengan `DatabaseSync` untuk mengelola status [web/scripts/seed-demo.mjs#1-15](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/scripts/seed-demo.mjs#L1-L15) Dua skrip pemeliharaan utama disediakan di bawah `web/scripts/` untuk menangani pembuatan skema, konfigurasi mode WAL, penegakan tabel STRICT, dan pengisian data:

- `seed-demo.mjs`: Menginisialisasi database SQLite secara destruktif, menetapkan tabel (`members`, `books`, `loans`, `telemetry`, `device_state`), dan mengisi dataset demo yang kaya yang mewakili peminjaman aktif, item yang terlambat, dan status operasional [web/scripts/seed-demo.mjs#17-186](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/scripts/seed-demo.mjs#L17-L186)
- `inject-data.mjs`: Utilitas idempoten non-destruktif yang memungkinkan injeksi batch atau catatan tunggal untuk anggota e-KTP atau buku RFID tanpa menghapus riwayat sirkulasi yang ada [web/scripts/inject-data.mjs#34-51](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/scripts/inject-data.mjs#L34-L51)

Untuk instruksi terperinci, argumen baris perintah, dan batasan skema, lihat [[Skrip Database & Seeding|5.1-Skrip-Database-&-Seeding]].

Sources: `web/scripts/seed-demo.mjs:1-96`, `web/scripts/inject-data.mjs:1-51`

---

## 5.2. Harness Simulasi E2E

Untuk memverifikasi komunikasi firmware-ke-backend tanpa perangkat keras fisik ESP32, repositori ini menyediakan harness simulasi end-to-end (`e2e-sim.mjs`) [web/scripts/e2e-sim.mjs#1-20](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/scripts/e2e-sim.mjs#L1-L20) Skrip ini menyalin basis kode aplikasi web ke dalam direktori terisolasi sementara, menjalankan server pengembangan Next.js pada instansi database terisolasi, dan mengeksekusi runner perangkat virtual (`VirtualEsp32`) terhadap endpoint API perangkat (`/api/device/scan`, `/api/device/sync`, `/api/device/telemetry`) [web/scripts/e2e-sim.mjs#62-176](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/scripts/e2e-sim.mjs#L62-L176)

Untuk detail tentang skenario pengujian, penanganan sesi, dan perilaku timeout, lihat [[Harness Simulasi E2E|5.2-Harness-Simulasi-E2E]].

Sources: `web/scripts/e2e-sim.mjs:1-176`

---

## 5.3. Konvensi Repositori & Konfigurasi Build

Kualitas kode dan reproduktifitas build diatur oleh berkas konfigurasi repositori dan panduan ruang kerja [web/package.json#6-40](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/package.json#L6-L40) Elemen kunci meliputi:

- Aturan ruang kerja dan panduan agen yang didefinisikan dalam `AGENTS.md` [web/AGENTS.md:1-10].
- Pintasan skrip untuk linting, pemformatan, dan pemeriksaan tipe (`npm run lint`, `npm run format`, `npm run typecheck`) [web/package.json:6-12].
- Konfigurasi toolchain untuk Next.js, TypeScript, PostCSS, dan Tailwind CSS [web/package.json#29-40](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/package.json#L29-L40)

Untuk detail tentang aturan ruang kerja, konfigurasi linting, dan manajemen dependensi, lihat [[Konvensi Repositori & Konfigurasi Build|5.3-Konvensi-Repositori-&-Konfigurasi-Build]].

Sources: `web/package.json:6-40`, `web/AGENTS.md:1-10`
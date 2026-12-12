# Ikhtisar Proyek
Berkas sumber terkait

Berkas-berkas berikut digunakan sebagai konteks untuk menghasilkan halaman wiki ini:

- [README.md](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/README.md?plain=1)
- [docs/images/Rakit_fisik.jpg](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/docs/images/Rakit_fisik.jpg)
- [docs/images/wiring-diagram-easyeda.png](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/docs/images/wiring-diagram-easyeda.png)
- [firmware/smart_library_esp32/README.md](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/README.md?plain=1)
- [firmware/smart_library_esp32/app_types.cpp](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/app_types.cpp)
- [web/lib/library-service.ts](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/lib/library-service.ts)
- [web/lib/telegram.ts](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/lib/telegram.ts)
- [web/lib/types.ts](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/lib/types.ts)

Proyek **Smart Library RFID** adalah sistem sirkulasi perpustakaan otomatis dan pemantauan lingkungan berbasis IoT yang dikembangkan untuk Perpustakaan UMKT (`README.md:1-5()`). Sistem ini menjembatani token identifikasi fisik—seperti kartu e-KTP UID statis (13,56 MHz) dan stiker RFID buku—dengan konsol web modern (`README.md:9-12()`). Sistem ini dirancang dengan dua komponen utama: mikrokontroler ESP32 yang menjalankan firmware C++ modular non-blocking (`firmware/smart_library_esp32/README.md:1-4()`), dan aplikasi web Next.js yang menggunakan database SQLite (`README.md:19-20()`).

---

## Arsitektur Sistem & Desain Tingkat Tinggi

Arsitektur ini terbagi menjadi lapisan perangkat edge (periferal perangkat keras ESP32) dan lapisan kontrol sisi server (Next.js App Router dan `node:sqlite`). Firmware ESP32 melakukan polling pada tag RFID, membaca suhu dan kelembapan melalui DHT11, dan menampilkan umpan balik pada layar OLED SSD1306 (`firmware/smart_library_esp32/README.md:18-20()`). Komunikasi dengan backend dilakukan melalui HTTP REST menggunakan payload JSON yang diautentikasi melalui header `X-API-Key` (`web/lib/library-service.ts:131-145()`, `firmware/smart_library_esp32/README.md:20()`).

Judul: Pemetaan Arsitektur Komponen Sistem

[Flowchart Diagram]

Sources: `README.md:13-22()`, `firmware/smart_library_esp32/README.md:7-21()`, `web/lib/library-service.ts:1-150()`

---

## Perangkat Keras Inti & Subsistem Periferal

Stasiun fisik mengintegrasikan beberapa periferal digital dan analog yang terhubung ke ESP32 DevKit (`README.md:13-18()`). Operasi perangkat keras bersifat non-blocking secara ketat, memastikan pemeliharaan Wi-Fi dan transmisi telemetri yang berkelanjutan (`firmware/smart_library_esp32/README.md:3-4()`).

- **RFID-RC522 (SPI):** Beroperasi pada bus SPI (`GPIO 23`, `GPIO 19`, `GPIO 18`, `GPIO 5`, `GPIO 4`) untuk memindai UID 4-byte dan 7-byte dengan gain adaptif (`firmware/smart_library_esp32/README.md:18()`, `README.md:35-37()`).
- **Sensor DHT11 (`GPIO 33`):** Mengukur suhu ruangan sekitar dan kelembapan relatif setiap 5 detik, memicu evaluasi histeresis lokal dan peringatan jarak jauh (`README.md:16()`).
- **OLED SSD1306 (`0x3C`):** Terhubung melalui Fast Mode I2C (`GPIO 27`/`GPIO 14`, `400 kHz`), merender layar status, sesi hitung mundur, dan umpan balik berbasis emoji (`README.md:18()`, `firmware/smart_library_esp32/README.md:19()`).
- **Aktuator & Indikator:** Buzzer Aktif (`GPIO 32`) dan LED dua warna (`GPIO 25` Merah, `GPIO 26` Hijau) yang diatur oleh sequencer pola (`README.md:17-18()`, `firmware/smart_library_esp32/README.md:17()`).

Judul: Pemetaan Periferal ke Modul Firmware

[Flowchart Diagram]

Sources: `README.md:13-18()`, `firmware/smart_library_esp32/README.md:7-21()`

---

## Navigasi Wiki & Halaman Turunan

Wiki ini disusun secara hierarkis. Untuk detail implementasi spesifik, silakan merujuk ke halaman turunan berikut:

- **[[Panduan Memulai & Konfigurasi|1.1-Panduan-Memulai-&-Konfigurasi]]** — Prosedur pengaturan untuk konsol web (`npm install`, database seeding/injection, server dev) dan kompilasi/flashing firmware di Arduino IDE; variabel lingkungan (`.env`), `secrets.h`, dan berkas konfigurasi.
- **[[Perangkat Keras & Pengabelan|1.2-Perangkat-Keras-&-Pengabelan]]** — Spesifikasi perakitan fisik untuk RC522, OLED SSD1306, DHT11, buzzer, dan LED; pemetaan pin lengkap, kecepatan bus, persyaratan catu daya, dan panduan pengabelan.
- **[[Alur Proses End-to-End|1.3-Alur-Proses-End-to-End]]** — Penjelasan mendalam tentang identifikasi peminjam, sirkulasi buku (pinjam/kembali/perpanjang), mode registrasi anggota/buku, dan alur peringatan telemetri lingkungan.

Sources: `README.md:25-72()`, `firmware/smart_library_esp32/README.md:24-107()`
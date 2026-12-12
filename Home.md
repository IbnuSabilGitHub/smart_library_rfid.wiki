# Smart Library RFID — Dokumentasi Wiki

Dokumentasi arsitektur dan implementasi sistem **Smart Library RFID** (ESP32 + Next.js + SQLite + Telegram Bot) untuk Perpustakaan UMKT.

- [[Catatan Repositori (Repo Note)|Repo-Note]]

## Daftar Isi

### 1. Ikhtisar Proyek
- [[1. Ikhtisar Proyek|1-Ikhtisar-Proyek]]
  - [[1.1 Panduan Memulai & Konfigurasi|1.1-Panduan-Memulai-&-Konfigurasi]]
  - [[1.2 Perangkat Keras & Pengabelan|1.2-Perangkat-Keras-&-Pengabelan]]
  - [[1.3 Alur Proses End-to-End|1.3-Alur-Proses-End-to-End]]

### 2. Firmware ESP32
- [[2. Firmware ESP32|2-Firmware-ESP32]]
  - [[2.1 Main Loop & Status Sistem|2.1-Main-Loop-&-Status-Sistem]]
  - [[2.2 Periferal Sensor & Aktuator|2.2-Periferal-Sensor-&-Aktuator]]
  - [[2.3 Subsistem Layar OLED|2.3-Subsistem-Layar-OLED]]
  - [[2.4 Klien Jaringan (Wi-Fi & HTTP)|2.4-Klien-Jaringan-(Wi-Fi-&-HTTP)]]

### 3. Backend Web
- [[3. Backend Web|3-Backend-Web]]
  - [[3.1 Model Domain & Layanan Perpustakaan|3.1-Model-Domain-&-Layanan-Perpustakaan]]
  - [[3.2 Lapisan Database|3.2-Lapisan-Database]]
  - [[3.3 Rute API HTTP|3.3-Rute-API-HTTP]]
  - [[3.4 Integrasi Bot Telegram|3.4-Integrasi-Bot-Telegram]]

### 4. Frontend Dashboard
- [[4. Frontend Dashboard|4-Frontend-Dashboard]]
  - [[4.1 Routing, Tata Letak & Shell|4.1-Routing,-Tata-Letak-&-Shell]]
  - [[4.2 Tampilan Fitur|4.2-Tampilan-Fitur]]
  - [[4.3 Widget Antarmuka Perangkat|4.3-Widget-Antarmuka-Perangkat]]

### 5. Tooling, Pengujian & Operasional
- [[5. Tooling, Pengujian & Operasional|5-Tooling,-Pengujian-&-Operasional]]
  - [[5.1 Skrip Database & Seeding|5.1-Skrip-Database-&-Seeding]]
  - [[5.2 Harness Simulasi E2E|5.2-Harness-Simulasi-E2E]]
  - [[5.3 Konvensi Repositori & Konfigurasi Build|5.3-Konvensi-Repositori-&-Konfigurasi-Build]]

### 6. Referensi
- [[6. Glosarium|6-Glosarium]]
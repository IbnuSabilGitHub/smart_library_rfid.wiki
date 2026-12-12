# Firmware ESP32
File sumber yang relevan

File-file berikut digunakan sebagai konteks untuk pembuatan halaman wiki ini:

- [firmware/smart_library_esp32/README.md](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/README.md?plain=1)
- [firmware/smart_library_esp32/app_types.cpp](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/app_types.cpp)
- [firmware/smart_library_esp32/display_oled.h](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/display_oled.h)
- [firmware/smart_library_esp32/smart_library_esp32.ino](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/smart_library_esp32.ino)

Firmware ESP32 berfungsi sebagai lapisan kecerdasan edge untuk sistem RFID Smart Library, yang dideploy pada ESP32 DevKit. Dikembangkan sebagai aplikasi modular non-blocking menggunakan loop timing `millis()` alih-alih delay yang memblokir, firmware ini menangani pemindaian RFID lokal, pemantauan sensor (DHT11), umpan balik visual dan akustik (OLED dan buzzer/LED), serta sinkronisasi REST berkelanjutan dengan backend Next.js.

Untuk detail teknis mendalam, lihat halaman turunan yang ditautkan di bawah ini.

## Arsitektur Modul Firmware

Firmware ini terstruktur ke dalam modul-modul terfokus dengan tanggung jawab tunggal yang dipetakan langsung ke unit kompilasi Arduino dan file sumber. Titik masuk `smart_library_esp32.ino` mengoordinasikan status global dan loop kejadian, mengatur sinkronisasi jaringan, polling periferal, dan manajemen transaksi.

[Flowchart Diagram]

Sources: [firmware/smart_library_esp32/smart_library_esp32.ino#1-26](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/smart_library_esp32.ino#L1-L26)[firmware/smart_library_esp32/README.md#7-21](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/README.md?plain=1#L7-L21)

---

## 2.1 Main Loop & Status Sistem

Alur eksekusi inti bergantung pada `setup()` dan `loop()` di `smart_library_esp32.ino`, memelihara struktur `SystemState` global (`gState`) yang mencatat status koneksi, mode operasi (`TRANSAKSI` vs `REGISTRASI`), sesi peminjaman aktif, dan flag peringatan lingkungan. Ini menangani interval sinkronisasi asinkron, timeout sesi, transisi status operasional, dan periode percobaan ulang exponential backoff ketika konektivitas jaringan terputus.

Untuk detailnya, lihat [[Main Loop & Status Sistem|2.1-Main-Loop-&-Status-Sistem]].

Sources: [firmware/smart_library_esp32/smart_library_esp32.ino#27-168](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/smart_library_esp32.ino#L27-L168)

---

## 2.2 Periferal: Sensor & Aktuator

Subsistem periferal mengelola perangkat input dan output fisik tanpa memblokir thread eksekusi utama. Modul RFID (`sensors.h`) menangani komunikasi SPI dengan pembaca MFRC522, menerapkan logika debounce, kontrol penguatan antena adaptif, dan ekstraksi UID untuk tag 4-hingga-7 byte dan kartu e-KTP. Pemantau lingkungan melakukan polling pada sensor DHT11 dan mengevaluasi ambang batas suhu dan kelembapan lokal terhadap batas histeresis. Secara bersamaan, modul aktuator (`actuators.h`) mengurutkan frekuensi buzzer aktif dan pola kedipan LED multi-warna menggunakan state machine non-blocking.

Untuk detailnya, lihat [[Periferal: Sensor & Aktuator|2.2-Periferal-Sensor-&-Aktuator]].

Sources: [firmware/smart_library_esp32/README.md#17-18](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/README.md?plain=1#L17-L18)

---

## 2.3 Subsistem Layar OLED

Perenderan umpan balik pengguna, progres booting, dan status sistem langsung dikelola oleh namespace `DisplayOled`. Beroperasi melalui bus I2C 400 kHz yang terhubung ke layar SSD1306 128x64, subsistem ini memiliki mode perenderan ganda: layar idle yang menampilkan kondisi lingkungan dan telemetri koneksi, serta layar transaksi aktif yang menampilkan animasi `FaceMood` berbasis emoji, teks berjalan (marquee), dan penghitung waktu mundur 15 detik untuk sesi peminjaman aktif.

Untuk detailnya, lihat [[Subsistem Layar OLED|2.3-Subsistem-Layar-OLED]].

Sources: [firmware/smart_library_esp32/display_oled.h#1-39](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/display_oled.h#L1-L39)

---

## 2.4 Klien Jaringan (Wi-Fi & HTTP)

Modul `ApiClient` mengenkapsulasi manajemen siklus hidup Wi-Fi, penyambungan kembali latar belakang otomatis, dan komunikasi HTTP REST dengan server backend. Menggunakan `ArduinoJson` dan buffered streams, modul ini mengeksekusi polling `/sync` berkala, mengirimkan paket `/telemetry`, dan mengirimkan pemindaian kartu RFID melalui permintaan `/scan` yang diamankan dengan header `X-API-Key`. Modul ini juga menangani timeout jaringan, kunci API yang tidak valid, dan rentetan kesalahan HTTP dengan baik.

Untuk detailnya, lihat [[Klien Jaringan (Wi-Fi & HTTP)|2.4-Klien-Jaringan-(Wi-Fi-&-HTTP)]].

Sources: [firmware/smart_library_esp32/README.md#20](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/README.md?plain=1#L20-L20)

---

## 2.5 Konfigurasi & Tipe Data Firmware

Konstanta konfigurasi terpusat—termasuk pemetaan pin GPIO, kecepatan bus I2C, interval waktu, dan ambang batas lingkungan default—didefinisikan dalam `config.h`. Sementara itu, `app_types.h` dan `app_types.cpp` mendefinisikan tipe data inti, enum operasional (`DeviceMode`, `ScanAction`, `BuzzerPattern`, `LedPattern`), dan fungsi parsing yang dirancang untuk mencerminkan kontrak data yang digunakan oleh backend web Next.js.

[Flowchart Diagram]

Sources: [firmware/smart_library_esp32/app_types.cpp#1-45](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/app_types.cpp#L1-L45)[firmware/smart_library_esp32/README.md#14-16](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/README.md?plain=1#L14-L16)

---

## Navigasi Halaman Turunan

- [[Main Loop & Status Sistem|2.1-Main-Loop-&-Status-Sistem]]
- [[Periferal: Sensor & Aktuator|2.2-Periferal-Sensor-&-Aktuator]]
- [[Subsistem Layar OLED|2.3-Subsistem-Layar-OLED]]
- [[Klien Jaringan (Wi-Fi & HTTP)|2.4-Klien-Jaringan-(Wi-Fi-&-HTTP)]]
- [[Konfigurasi & Tipe Data Firmware|2-Firmware-ESP32]]
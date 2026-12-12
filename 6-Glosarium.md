# Glosarium
Berkas sumber terkait

Berkas-berkas berikut digunakan sebagai konteks untuk menghasilkan halaman wiki ini:

- [README.md](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/README.md?plain=1)
- [docs/images/Rakit_fisik.jpg](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/docs/images/Rakit_fisik.jpg)
- [docs/images/wiring-diagram-easyeda.png](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/docs/images/wiring-diagram-easyeda.png)
- [firmware/smart_library_esp32/app_types.h](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/app_types.h)
- [firmware/smart_library_esp32/config.h](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/config.h)
- [web/lib/library-service.ts](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/lib/library-service.ts)
- [web/lib/telegram.ts](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/lib/telegram.ts)
- [web/lib/types.ts](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/lib/types.ts)

## Tujuan dan Ruang Lingkup

Halaman ini mendefinisikan terminologi spesifik domain, standar perangkat keras, payload protokol, dan simbol basis kode yang digunakan di seluruh proyek Smart Library RFID. Halaman ini menjembatani deskripsi bahasa alami (yang digunakan dalam alur kerja pengguna dan dokumentasi) dengan entitas kode TypeScript dan C++ yang tepat di backend Next.js dan firmware ESP32.

---

## 1. Istilah Domain & Operasional

### TRANSAKSI

Mode operasional utama sistem di mana perangkat memproses peminjaman buku, pengembalian, dan verifikasi identitas setelah pemindaian e-KTP yang diikuti oleh tag RFID buku. Dalam kode, ini direpresentasikan sebagai literal status dan varian enum (`"TRANSAKSI"` / `DeviceMode::TRANSAKSI`) [web/lib/types.ts#1](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/lib/types.ts#L1-L1)[firmware/smart_library_esp32/app_types.h#11-14](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/app_types.h#L11-L14)

### REGISTRASI

Mode administratif di mana tag RFID yang dipindai (baik e-KTP anggota atau stiker buku) ditangkap dan didaftarkan ke dalam database dengan peran target tertentu (`MEMBER` atau `BOOK`). Mode ini akan habis waktu (timeout) secara otomatis setelah 60 detik. Direpresentasikan oleh `"REGISTRASI"` / `DeviceMode::REGISTRASI`[web/lib/types.ts#1-2](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/lib/types.ts#L1-L2)[firmware/smart_library_esp32/app_types.h#11-14](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/app_types.h#L11-L14)

### e-KTP

Kartu Tanda Penduduk elektronik nasional Indonesia yang beroperasi pada frekuensi 13.56 MHz (ISO/IEC 14443-3). Firmware ESP32 mengidentifikasi e-KTP melalui UID 7-byte dan nilai bit Select Acknowledge (SAK) (`0x20`) [README.md#15](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/README.md?plain=1#L15-L15) Diklasifikasikan sebagai `EKTP` dalam enum tipe tag [web/lib/types.ts#22](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/lib/types.ts#L22-L22)[firmware/smart_library_esp32/app_types.h#58-64](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/app_types.h#L58-L64)

### SAK (Select Acknowledge)

Satu byte respons yang dikirimkan oleh tag RFID selama fase antikolisi dan seleksi pada bus SPI. Dalam proyek ini, `0x20` mengidentifikasi e-KTP, sedangkan `0x00` mengidentifikasi stiker RFID buku berperekat (`STICKER`) [README.md#15](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/README.md?plain=1#L15-L15)[firmware/smart_library_esp32/app_types.h#58-64](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/app_types.h#L58-L64)

### UID (Unique Identifier)

Nomor seri perangkat keras dari tag RFID (4 hingga 10 byte / 8 hingga 20 karakter heksadesimal). Di backend, string UID mentah dinormalisasi dan divalidasi melalui `normalizeUid()`[web/lib/library-service.ts#147-157](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/lib/library-service.ts#L147-L157)

### peminjaman / sirkulasi

Domain sirkulasi yang mencakup peminjaman buku, pengembalian, perhitungan tanggal jatuh tempo, dan pelacakan keterlambatan. Dikelola melalui lapisan layanan sirkulasi dan ditampilkan pada rute dashboard `/peminjaman`[README.md#19-20](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/README.md?plain=1#L19-L20)[web/lib/types.ts#44-60](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/lib/types.ts#L44-L60)

### anggota

Anggota perpustakaan yang terdaftar (`MemberRecord`) yang dipetakan dari UID e-KTP ke nama siswa dan NIM, dikelola melalui tampilan `/anggota`[README.md#20](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/README.md?plain=1#L20-L20)[web/lib/types.ts#24-31](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/lib/types.ts#L24-L31)

### teknis

Tampilan diagnostik dan operasional perangkat keras (`/teknis`) yang digunakan untuk menguji buzzer, melihat emulator OLED, memeriksa grafik telemetri, dan mensimulasikan pinjaman yang terlambat [README.md#20](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/README.md?plain=1#L20-L20)

Sources:

- `README.md:1-83`
- `web/lib/types.ts:1-164`
- `web/lib/library-service.ts:127-157`
- `firmware/smart_library_esp32/app_types.h:1-76`

---

## 2. Tipe Basis Kode Firmware & Backend

### ScanAction

Sebuah enumerasi yang mewakili hasil atau arahan langkah selanjutnya yang dihasilkan dari peristiwa pemindaian RFID (`POST /api/device/scan`). Nilainya meliputi `REGISTERED_UID`, `WAIT_BOOK`, `SUCCESS`, `RETURN_LATE`, `DENIED`, dan `SESSION_CANCELLED`[web/lib/types.ts#14-20](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/lib/types.ts#L14-L20)[firmware/smart_library_esp32/app_types.h#39-47](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/app_types.h#L39-L47)

### BuzzerPattern

Mendefinisikan urutan umpan balik akustik yang dimainkan oleh buzzer 2-pin. Nilainya meliputi `NONE`, `SHORT_1` (tap valid), `SHORT_2` (peminjaman/pengembalian berhasil), `LONG_1` (pengembalian terlambat), `FAST_3` (ditolak/error), dan `TEST_REMOTE`[web/lib/types.ts#6](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/lib/types.ts#L6-L6)[firmware/smart_library_esp32/app_types.h#22-30](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/app_types.h#L22-L30)

### LedPattern

Mendefinisikan status visual dari indikator LED dua warna (`LED_GREEN` pada GPIO 26, `LED_RED` pada GPIO 25). Nilainya meliputi `OFF`, `GREEN_BLINK`, `GREEN_SOLID`, `RED_BLINK`, dan `RED_SOLID`[web/lib/types.ts#7-12](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/lib/types.ts#L7-L12)[firmware/smart_library_esp32/app_types.h#31-37](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/app_types.h#L31-L37)

### FaceMood / OledIcon

Ikonografi layar OLED dan status animasi yang digunakan untuk merender umpan balik pada layar SSD1306 (`0x3C`). Direpresentasikan oleh enum `OledIcon` (`INFO`, `WAIT`, `SUCCESS`, `WARNING`, `ERROR`) [firmware/smart_library_esp32/app_types.h#49-56](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/app_types.h#L49-L56)

### SyncPayload

Respons JSON terstruktur yang dikembalikan oleh `GET /api/device/sync`, berisi mode perangkat, target registrasi, status senyap alarm, flag pengujian buzzer, dan ambang batas sensor lingkungan [web/lib/types.ts#156-164](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/lib/types.ts#L156-L164)[firmware/smart_library_esp32/app_types.h#66-76](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/app_types.h#L66-L76)

### DEVICE_API_KEY

Kunci API yang dibagikan sebelumnya (pre-shared) yang digunakan untuk mengautentikasi permintaan HTTP antara firmware ESP32 dan backend Next.js melalui header `X-API-Key`, diverifikasi menggunakan perbandingan waktu-konstan (`crypto.timingSafeEqual`) [web/lib/library-service.ts#127-145](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/lib/library-service.ts#L127-L145)

Sources:

- `web/lib/types.ts:1-164`
- `web/lib/library-service.ts:127-145`
- `firmware/smart_library_esp32/app_types.h:22-76`

---

## 3. Istilah Kontrol Lingkungan & Penalaan

### hysteresis

Margin keamanan yang diterapkan pada ambang batas sensor lingkungan (DHT11) untuk mencegah alarm berfluktuasi (fluttering) ketika suhu atau kelembapan berada di dekat batas kritis. Sebagai contoh, kelembapan memicu peringatan pada `>= 70% RH` tetapi hanya berhenti ketika turun di bawah `68% RH` (70% dikurangi histeresis 2%) [firmware/smart_library_esp32/config.h#75-80](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/firmware/smart_library_esp32/config.h#L75-L80)

Sources:

- `firmware/smart_library_esp32/config.h:75-80`

---

## 4. Diagram Pemetaan Arsitektur

### Diagram: Ruang Bahasa Alami ke Ruang Entitas Kode

Diagram ini memetakan terminologi domain tingkat tinggi ke entitas kode TypeScript dan C++ yang mengimplementasikannya.

Sources:

- `README.md:15-20`
- `web/lib/types.ts:1-22`
- `firmware/smart_library_esp32/config.h:75-80`
- `firmware/smart_library_esp32/app_types.h:11-21`

### Diagram: Entitas Protokol & Payload Status

Diagram ini mengilustrasikan hubungan antara kontrak komunikasi perangkat-ke-backend dan struct status lokal.

Sources:

- `web/lib/types.ts:70-164`
- `firmware/smart_library_esp32/app_types.h:66-144`
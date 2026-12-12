# Frontend Dashboard
File sumber terkait

File-file berikut digunakan sebagai konteks untuk pembuatan halaman wiki ini:

- [web/app/(dashboard)/anggota/page.tsx](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/anggota/page.tsx)/anggota/page.tsx)
- [web/app/(dashboard)/page.tsx](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/page.tsx)/page.tsx)
- [web/app/(dashboard)/pengaturan/page.tsx](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/pengaturan/page.tsx)/pengaturan/page.tsx)
- [web/app/(dashboard)/perangkat/page.tsx](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/perangkat/page.tsx)/perangkat/page.tsx)
- [web/app/(dashboard)/teknis/page.tsx](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/teknis/page.tsx)/teknis/page.tsx)
- [web/app/layout.tsx](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/layout.tsx)

Frontend dashboard menyediakan antarmuka operator berbasis web untuk sistem Smart Library RFID, yang dibangun menggunakan Next.js App Router, React, Tailwind CSS, dan komponen shadcn/ui. Antarmuka ini memungkinkan staf perpustakaan untuk memantau aktivitas sirkulasi, mengelola koleksi buku dan registrasi anggota, mengonfigurasi perangkat keras, serta memeriksa telemetri dan diagnostik perangkat secara real-time.

Sebagai halaman induk, bagian ini memperkenalkan arsitektur tingkat tinggi dari UI dashboard dan menautkan ke halaman-halaman anak yang lebih detail.

## Ikhtisar Halaman Anak & Arsitektur

Frontend dashboard diatur ke dalam beberapa domain utama, yang masing-masing dibahas secara rinci oleh halaman anak:

- **Routing, Tata Letak & Shell**: Membahas grup rute `(dashboard)`, entrypoint halaman [web/app/(dashboard)/page.tsx#1-9](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/page.tsx#L1-L9) pengalihan (redirects) [web/app/(dashboard)/perangkat/page.tsx#1-5](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/perangkat/page.tsx#L1-L5) tata letak akar (root layout) [web/app/layout.tsx#30-54](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/layout.tsx#L30-L54) gaya global, dan shell navigasi.
- **Tampilan Fitur**: Mendetailkan tampilan inti operator termasuk ringkasan (overview) [web/app/(dashboard)/page.tsx#1-9](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/page.tsx#L1-L9) manajemen anggota [web/app/(dashboard)/anggota/page.tsx#1-9](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/anggota/page.tsx#L1-L9) pengaturan [web/app/(dashboard)/pengaturan/page.tsx#1-9](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/pengaturan/page.tsx#L1-L9) serta tampilan diagnostik/teknis [web/app/(dashboard)/teknis/page.tsx#1-9](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/teknis/page.tsx#L1-L9)
- **Widget Antarmuka Perangkat**: Menjelajahi widget interaktif seperti bar penangkapan UID untuk mode registrasi perangkat keras, grafik telemetri langsung, dan emulator pratinjau OLED.
- **Pustaka Komponen UI**: Mendokumentasikan primitif `shadcn/ui` yang mendasarinya, komponen tata letak, dan hook utilitas (`use-mobile`).

Hubungan antara shell tata letak Next.js, entrypoint fitur, dan tampilan khusus diilustrasikan di bawah ini.

[Flowchart Diagram]

Sources: [web/app/layout.tsx#1-54](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/layout.tsx#L1-L54)[web/app/(dashboard)/page.tsx#1-9](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/page.tsx#L1-L9)[web/app/(dashboard)/anggota/page.tsx#1-9](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/anggota/page.tsx#L1-L9)[web/app/(dashboard)/pengaturan/page.tsx#1-9](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/pengaturan/page.tsx#L1-L9)[web/app/(dashboard)/teknis/page.tsx#1-9](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/teknis/page.tsx#L1-L9)[web/app/(dashboard)/perangkat/page.tsx#1-5](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/perangkat/page.tsx#L1-L5)

## Navigasi dan Entrypoint Halaman

Struktur Next.js App Router menggunakan grup rute `(dashboard)` untuk berbagi shell aplikasi yang sama di semua tampilan konsol utama tanpa mengubah jalur URL.

- **Ringkasan / Beranda**: Berfungsi sebagai tampilan dashboard utama (`/`), merender metrik sistem dan log sirkulasi terbaru melalui `OverviewView`[web/app/(dashboard)/page.tsx#1-9](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/page.tsx#L1-L9)
- **Anggota**: Mengelola pengunjung perpustakaan, pengikatan kartu ID, dan status registrasi melalui `MembersView`[web/app/(dashboard)/anggota/page.tsx#1-9](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/anggota/page.tsx#L1-L9)
- **Pengaturan**: Menampung parameter sistem dan opsi perangkat melalui `SettingsView`[web/app/(dashboard)/pengaturan/page.tsx#1-9](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/pengaturan/page.tsx#L1-L9) Rute lama `/perangkat` dialihkan secara otomatis ke `/pengaturan`[web/app/(dashboard)/perangkat/page.tsx#1-5](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/perangkat/page.tsx#L1-L5)
- **Diagnostik & Teknis**: Menyediakan pengujian perangkat keras, umpan balik sensor langsung, dan pratinjau emulator melalui `DiagnosticsView`[web/app/(dashboard)/teknis/page.tsx#1-9](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/teknis/page.tsx#L1-L9)

Untuk mekanisme perutean yang mendalam, komposisi tata letak, dan pengalihan tema, lihat [[Routing, Tata Letak & Shell|4.1-Routing,-Tata-Letak-&-Shell]].

Sources: [web/app/(dashboard)/page.tsx#1-9](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/page.tsx#L1-L9)[web/app/(dashboard)/anggota/page.tsx#1-9](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/anggota/page.tsx#L1-L9)[web/app/(dashboard)/pengaturan/page.tsx#1-9](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/pengaturan/page.tsx#L1-L9)[web/app/(dashboard)/teknis/page.tsx#1-9](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/teknis/page.tsx#L1-L9)[web/app/(dashboard)/perangkat/page.tsx#1-5](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/(dashboard)/perangkat/page.tsx#L1-L5)

## Ringkasan Sub-Topik

| Sub-Topik | Tautan Halaman Anak | Fokus Utama |
| --- | --- | --- |
| **Routing & Shell** | [[Routing, Tata Letak & Shell|4.1-Routing,-Tata-Letak-&-Shell]] | Hierarki tata letak App Router, gaya Tailwind, dan pembungkus navigasi. |
| **Tampilan Fitur** | [[Tampilan Fitur|4.2-Tampilan-Fitur]] | Tampilan ringkasan, sirkulasi, katalog buku, catatan anggota, dan pengaturan. |
| **Widget & Emulator** | [[Widget Antarmuka Perangkat|4.3-Widget-Antarmuka-Perangkat]] | Pemindai UID, grafik telemetri, dan tampilan layar OLED virtual. |
| **UI Kit & Primitif** | [[Pustaka Komponen UI|4-Frontend-Dashboard]] | Komponen `shadcn/ui`, kontrol formulir, tabel, dan hook notifikasi toast. |

Sources: [web/app/layout.tsx#1-54](https://github.com/IbnuSabilGitHub/smart_library_rfid/blob/7c23d9f5/web/app/layout.tsx#L1-L54)
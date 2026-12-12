## Purpose

Automated IoT library book borrowing and environmental monitoring platform for Universitas Muhammadiyah Kalimantan Timur (UMKT), integrating physical ESP32 hardware with a Next.js management console.

## Key Technologies

C++, Arduino, ESP32, Next.js, TypeScript, SQLite, better-sqlite3, ArduinoJson, MFRC522, SSD1306, Tailwind CSS

## Top-Level Structure

- `firmware/`: ESP32 embedded C++ source code
- `web/`: Next.js administrative dashboard application
- `web/app/`: App Router page segments and REST APIs
- `web/components/`: Reusable dashboard UI components
- `web/lib/`: Backend business logic and SQLite services
- `web/scripts/`: Database initialization and E2E simulators
- `docs/`: Hardware wiring diagrams and physical photos
- `README.md`: Setup instructions and system documentation

## Key Concepts

- `TRANSAKSI`: Default operational mode for circulation and member scanning
- `REGISTRASI`: Operational mode for registering new e-KTP cards or book tags
- `UID`: Unique physical identifier read from 13.56MHz RFID tags
- `SAK`: Select Acknowledge byte used for RFID tag classification
- `e-KTP`: Indonesian citizen identity card used for membership
- `DHT11`: Digital temperature and relative humidity sensor
- `SSD1306`: 0.96-inch I2C monochrome OLED display interface
- `MFRC522`: SPI-based 13.56MHz RFID reader hardware module
- `Borrow Session`: 15-second window to scan book tags after member auth
- `Telemetry`: Environmental data monitoring with hysteresis limits
- `Telegram Bot`: Long-polling interface for remote alerts
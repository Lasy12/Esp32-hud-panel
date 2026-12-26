# ESP32 HUD Panel & Scanner

Firmware ESP32 berbasis C++/Arduino dengan antarmuka web HUD untuk scanning WiFi (AP & client), repeater, config via web, dan indikator PWM.

> **Disclaimer:** Untuk edukasi dan pengujian jaringan milik sendiri. Penulis tidak bertanggung jawab atas penyalahgunaan.

## Fitur
- WiFi Scanner (statis): scan Access Point & Client Station, tampil di web.
- Web UI HUD: HTML, CSS, Vanilla JS.
- Config via Web: SSID, password, channel, TX power, CPU, driver.
- Repeater: normal, bypass, masking (eksperimental).
- Indikator PWM di pin 18.
- LittleFS: simpan `Conf.txt` dan halaman web.
- Live Scan via Serial OTG/WebSerial.

## Kebutuhan
- ESP32 DevKit / WROOM
- Kabel USB data
- Arduino IDE atau VS Code + PlatformIO
- Library: `ESPAsyncWebServer`, `AsyncTCP`, `NimBLE-Arduino`
- OTG + browser pendukung untuk Live Scan


## Cara Install & Upload

### Arduino IDE
1. Install Arduino IDE + ESP32 Board Package.
2. Install library: ESPAsyncWebServer, AsyncTCP, NimBLE-Arduino.
3. Buka file utama proyek.
4. Pilih board: ESP32 Dev Module.
5. Klik Upload.
6. Install plugin ESP32 LittleFS Data Upload.
7. Pastikan folder `data/` ada di folder proyek.
8. Klik Tools → ESP32 LittleFS Data Upload.
9. Restart ESP32.

### VS Code + PlatformIO
1. Install VS Code + PlatformIO.
2. Buka folder proyek.
3. Upload firmware: `pio run --target upload`
4. Upload LittleFS: `pio run --target uploadfs`
5. Serial Monitor: `pio device monitor -b 115200`

## Cara Pakai
1. Nyalakan ESP32.
2. Sambungkan HP/PC ke WiFi ESP32 (cek SSID di Serial Monitor).
3. Buka browser → `http://192.168.4.1`
4. Pilih mode di panel HUD:
   - STATIS → scan WiFi
   - REAPTER → isi parameter lalu ON
   - CONFIGURE → ubah SSID/pass/channel/TX/CPU lalu simpan
   - POWER OFF → deep sleep
5. Edit manual: ubah `data/Conf.txt` lalu upload LittleFS.

## PWM
- Indikator PWM ada di **pin 18**.
- Kecepatan ramp diatur lewat nilai `UL` pada variabel timing (`SCAN_MS`, `REAPTER_MS`).

## Live Scan
- Gunakan OTG dan kabel USB stabil.
- Gunakan browser yang mendukung WebSerial (mis. Chrome/Edge versi terbaru).
- Jika tidak didukung, gunakan aplikasi serial terminal di HP/PC.

## Catatan
- Gunakan kabel USB stabil; ESP32 rentan brownout saat WiFi aktif.
- Jika restart/upload gagal, gunakan suplai 5V eksternal min. 1A.
- Repeater/masking eksperimental.

## Lisensi
Educational use only. Gunakan hanya pada jaringan dan perangkat milik sendiri atau yang memiliki izin.

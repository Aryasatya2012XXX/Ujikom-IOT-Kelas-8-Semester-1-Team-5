# Transporter Controller

Antarmuka kendali robot transporter berbasis web (**Web Bluetooth / BLE UART**) dengan desain bergaya konsol genggam (*handheld console*). Proyek ini dirancang untuk mengendalikan robot transporter berbasis **BBC micro:bit** (atau mikrokontroler BLE UART lainnya seperti ESP32 / modul HM-10) secara langsung dari browser.

---

## Struktur Proyek

- `index.html` — Struktur halaman konsol, 6 tampilan layar (*screen views*), logika Web Bluetooth, kontrol D-Pad, tombol aksi PlayStation, keyboard, dan dukungan gamepad fisik.
- `style.css` — Styling tema obsidian-emas (*dark gold console*), tata letak konsol genggam responsif (desktop, tablet, dan mobile), serta animasi indikator status.
- `README.md` — Dokumentasi proyek ini.

---

## Alur Layar & Fitur Utama

1. **Secure Access Portal (Layar Login)**
   - Muncul pertama kali saat aplikasi dibuka dan saat menekan tombol **LOGOUT**.
   - Dilengkapi input `Operator ID` (format `OP-XXXX`, default `OP-9482`) dan `Password` (default `transporter123`).
   - Fitur **Reset Credentials** untuk mengembalikan kredensial bawaan dan **Remember Terminal** untuk menyimpan `Operator ID` di `localStorage`.

2. **Welcome Screen**
   - Tampil setelah login berhasil atau saat sistem dinyalakan kembali dari mode *offline*.
   - Tekan tombol **Cross (`✕`)**, tombol `Enter`, atau klik **Continue to Controller** untuk masuk ke dashboard utama.

3. **Transporter Controller (Dashboard Utama)**
   - **Koneksi Bluetooth (BLE UART)**: Tombol **Connect Bluetooth / Disconnect Bluetooth** beserta indikator status koneksi (*Disconnected* / *Connected*).
   - **Telemetry Cards**:
     - **Motor Speed**: Menampilkan estimasi kecepatan (`km/h`), level `PWM %`, progress bar animasi, dan arah aktif.
     - **Battery Power**: Menampilkan persentase baterai dan status (`Optimal`, `Good`, atau `Recharge`).
   - **Kontrol Gripper**: Tombol **GRIP** dan **RELEASE GRIP** untuk menggerakkan servo penjepit.
   - **System Activity Log**: Log aktivitas real-time dengan timestamp `[MM:SS]` dan badge status (`OK`, `STANDBY`, `ACTIVE`, `WARN`, `ALERT`).
   - **Tombol Logout**: Mengirim perintah `STOP`, memutus koneksi Bluetooth, dan kembali ke layar login.

4. **Emergency Stop Overlay (`□` Square)**
   - Menekan dan **menahan** tombol **Square (`□`)** (atau tombol `Space`) langsung mengirim perintah `STOP`, mereset kecepatan ke `0.0 km/h`, mencatat log `EMERGENCY STOP ACTIVATED!`, dan menampilkan layar **EMERGENCY BUTTON IS PRESSED!**.
   - **Melepas** tombol **Square** (atau `Space`) akan otomatis menonaktifkan status darurat dan kembali ke dashboard Controller.

5. **Shutting Down & System Offline (`○` Circle)**
   - Menekan tombol **Circle (`○`)** (atau `Backspace`) mengirim perintah `STOP`, menampilkan layar animasi **SHUTTING DOWN TRANSPORTER CONTROLLER..**, memutus koneksi Bluetooth, lalu masuk ke layar **SYSTEM OFFLINE**.
   - Dari kondisi *offline*, tekan tombol **Cross (`✕`)** (atau ikon daya di tengah layar) untuk menyalakan sistem kembali melalui layar *Welcome*.

---

## Pemetaan Kontrol

### 1. D-Pad & Gripper
| Kontrol UI | Keyboard | Gamepad | Perintah BLE (`\n`) | Fungsi |
| :--- | :--- | :--- | :--- | :--- |
| D-Pad Atas (`↑`) | `W` / `ArrowUp` | D-Pad Up | `DOWN` | Gerak maju (*Forward*) sesuai konfigurasi motor micro:bit |
| D-Pad Bawah (`↓`) | `S` / `ArrowDown` | D-Pad Down | `UP` | Gerak mundur (*Backward / Reverse*) sesuai konfigurasi motor micro:bit |
| D-Pad Kiri (`←`) | `A` / `ArrowLeft` | D-Pad Left | `LEFT` | Belok kiri |
| D-Pad Kanan (`→`) | `D` / `ArrowRight` | D-Pad Right | `RIGHT` | Belok kanan |
| Tombol **GRIP** | `G` | — | `GRIP` | Menutup / menjepit gripper |
| Tombol **RELEASE GRIP** | `R` / `O` | — | `Release` | Membuka / melepas gripper |

### 2. Tombol Aksi PlayStation (Sayap Kanan)
| Tombol | Keyboard | Gamepad | Fungsi |
| :--- | :--- | :--- | :--- |
| **Square (`□`)** | `Space` (tahan/lepas), `X` (`STOP`) | Button `2` | **Emergency Stop** — tahan untuk menghentikan darurat (`STOP`), lepas untuk kembali ke Controller |
| **Circle (`○`)** | `Backspace` | Button `1` | **Shut Down** — hentikan motor, putus Bluetooth, masuk ke `System Offline` |
| **Cross (`✕`)** | `Enter` | Button `0` | **Continue / Power On / Soft Stop** — lanjut dari *Welcome*, nyalakan dari *Offline*, atau kirim `STOP` di Controller |
| **Triangle (`△`)** | `T` | Button `3` | **Drive Mode** — ubah profil kecepatan tampilan (`LOW 40%`, `NORMAL 75%`, `TURBO 100%`) |

---

## Konfigurasi Web Bluetooth & Micro:bit

Aplikasi berkomunikasi melalui **BLE UART** dengan akhiran baris baru (`\n`, sesuai `serial.delimiters(Delimiters.NEW_LINE)` pada MakeCode micro:bit):

- **Nordic / BBC micro:bit UART Service**:
  - Service UUID: `6e400001-b5a3-f393-e0a9-e50e24dcca9e`
  - Characteristic pencarian otomatis untuk properti `write` / `writeWithoutResponse` (fallback: `6e400002-b5a3-f393-e0a9-e50e24dcca9e`)
- **Alternatif HM-10 / CC2541**:
  - Service UUID: `0000ffe0-0000-1000-8000-00805f9b34fb`
  - Characteristic UUID: `0000ffe1-0000-1000-8000-00805f9b34fb`

### Contoh Kode BBC micro:bit (MakeCode Python)
```python
RecivedString = " "
bluetooth.start_uart_service()
basic.show_icon(IconNames.SQUARE)

def on_bluetooth_connected2():
    basic.show_icon(IconNames.HAPPY)
bluetooth.on_bluetooth_connected(on_bluetooth_connected2)

def on_bluetooth_disconnected():
    basic.show_icon(IconNames.SAD)
bluetooth.on_bluetooth_disconnected(on_bluetooth_disconnected)

def on_uart_data_received2():
    global RecivedString
    RecivedString = bluetooth.uart_read_until(serial.delimiters(Delimiters.NEW_LINE))
    if RecivedString == "UP":
        pins.analog_write_pin(AnalogPin.P1, 0)
        pins.analog_write_pin(AnalogPin.P9, 200)
        pins.analog_write_pin(AnalogPin.P14, 0)
        pins.analog_write_pin(AnalogPin.P12, 200)
    if RecivedString == "DOWN":
        pins.analog_write_pin(AnalogPin.P1, 200)
        pins.analog_write_pin(AnalogPin.P9, 0)
        pins.analog_write_pin(AnalogPin.P14, 200)
        pins.analog_write_pin(AnalogPin.P12, 0)
    if RecivedString == "RIGHT":
        pins.analog_write_pin(AnalogPin.P1, 0)
        pins.analog_write_pin(AnalogPin.P9, 200)
        pins.analog_write_pin(AnalogPin.P14, 200)
        pins.analog_write_pin(AnalogPin.P12, 0)
    if RecivedString == "LEFT":
        pins.analog_write_pin(AnalogPin.P1, 200)
        pins.analog_write_pin(AnalogPin.P9, 0)
        pins.analog_write_pin(AnalogPin.P14, 0)
        pins.analog_write_pin(AnalogPin.P12, 200)
    if RecivedString == "STOP":
        pins.analog_write_pin(AnalogPin.P1, 0)
        pins.analog_write_pin(AnalogPin.P9, 0)
        pins.analog_write_pin(AnalogPin.P14, 0)
        pins.analog_write_pin(AnalogPin.P12, 0)
    if RecivedString == "GRIP":
        pins.servo_write_pin(AnalogPin.P8, 60)
    if RecivedString == "Release":
        pins.servo_write_pin(AnalogPin.P8, 0)
bluetooth.on_uart_data_received(serial.delimiters(Delimiters.NEW_LINE),
    on_uart_data_received2)
```

---

## Cara Menjalankan

1. Pastikan perangkat menggunakan browser yang mendukung **Web Bluetooth API** (**Google Chrome**, **Microsoft Edge**, atau **Opera**).
2. Buka `index.html` melalui **`localhost`** atau **`HTTPS`** (Web Bluetooth dibatasi pada konteks aman).
3. Pada MakeCode micro:bit, pastikan pengaturan proyek Bluetooth mengaktifkan opsi tanpa PIN (*No Pairing Required*) agar proses pairing dari browser berjalan lancar.
4. Masuk melalui **Secure Access Portal**, tekan **Cross (`✕`)** pada layar **Welcome**, lalu klik **Connect Bluetooth** untuk menghubungkan ke perangkat `BBC micro:bit`.

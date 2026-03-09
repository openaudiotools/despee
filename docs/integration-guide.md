# DESPEE: Host Integration Guide

*See also: [Protocol](protocol.md) · [Hardware](hardware.md) · [Design Rationale](design-rationale.md)*

------

## Overview

This guide covers everything a host MCU needs to communicate with DESPEE: physical wiring, protocol implementation, boot sequence, and code examples. The examples use Arduino-style C++ but the protocol is platform-agnostic.

------

## Wiring

### 6-Pin JST-PH Connection

| Header Pin | Signal | Connect to Host |
|------------|--------|-----------------|
| 1 | 5V | 5V power rail |
| 2 | GND | Ground |
| 3 | UART TX | Host UART TX pin |
| 4 | UART RX | Host UART RX pin |
| 5 | ESP32_EN | Any GPIO (for reset control) |
| 6 | GPIO0 | Any GPIO (for boot mode control) |

**Logic levels:** DESPEE uses 3.3V logic. If your host runs at 5V, use a level shifter on TX/RX. Most modern MCUs (Teensy, STM32, RP2040, ESP32) are 3.3V native.

**Power:** Supply 5V at 350 mA minimum. DESPEE regulates 3.3V on-board.

------

## Protocol Implementation

### COBS Encoding

All frames are COBS-encoded with `0x00` as the delimiter. COBS guarantees no `0x00` bytes appear in the encoded payload, enabling unambiguous frame detection.

A minimal COBS encoder:

```cpp
// Encode src[0..len-1] into dst, returns encoded length
size_t cobs_encode(const uint8_t* src, size_t len, uint8_t* dst) {
    size_t write_idx = 1;
    size_t code_idx = 0;
    uint8_t code = 1;

    for (size_t i = 0; i < len; i++) {
        if (src[i] == 0x00) {
            dst[code_idx] = code;
            code_idx = write_idx++;
            code = 1;
        } else {
            dst[write_idx++] = src[i];
            code++;
            if (code == 0xFF) {
                dst[code_idx] = code;
                code_idx = write_idx++;
                code = 1;
            }
        }
    }
    dst[code_idx] = code;
    return write_idx;
}
```

### CRC-CCITT

CRC16-CCITT (polynomial 0x1021, init 0xFFFF) over CMD+SEQ+LEN+DATA:

```cpp
uint16_t crc16_ccitt(const uint8_t* data, size_t len) {
    uint16_t crc = 0xFFFF;
    for (size_t i = 0; i < len; i++) {
        crc ^= (uint16_t)data[i] << 8;
        for (int j = 0; j < 8; j++) {
            crc = (crc & 0x8000) ? (crc << 1) ^ 0x1021 : crc << 1;
        }
    }
    return crc;
}
```

### Sending a Command

```cpp
void send_command(HardwareSerial& serial, uint8_t cmd, uint8_t seq,
                  const uint8_t* data, uint16_t data_len) {
    // Build raw payload: CMD + SEQ + LEN + DATA + CRC16
    uint8_t raw[512];
    raw[0] = cmd;
    raw[1] = seq;
    raw[2] = data_len & 0xFF;
    raw[3] = (data_len >> 8) & 0xFF;
    memcpy(&raw[4], data, data_len);

    uint16_t crc = crc16_ccitt(raw, 4 + data_len);
    raw[4 + data_len] = crc & 0xFF;
    raw[5 + data_len] = (crc >> 8) & 0xFF;

    size_t raw_len = 6 + data_len;

    // COBS encode
    uint8_t encoded[600];
    size_t enc_len = cobs_encode(raw, raw_len, encoded);

    // Send with frame delimiters
    uint8_t delim = 0x00;
    serial.write(&delim, 1);
    serial.write(encoded, enc_len);
    serial.write(&delim, 1);
}
```

------

## Boot Sequence

The full startup handshake between host and DESPEE:

```
Host                           DESPEE
  │                              │
  │  (power on, DESPEE boots)    │
  │                              │ ← LCD init, splash screen
  │                              │
  │──── HANDSHAKE [ver=1] ──────►│
  │                              │
  │◄──── READY [800,480,16,1] ──│
  │                              │
  │──── CREATE_PAGE [0,"main"] ─►│
  │◄──── ACK ───────────────────│
  │                              │
  │──── CREATE_WIDGET [...] ────►│  (repeat for each widget)
  │◄──── ACK ───────────────────│
  │                              │
  │──── SET_PROPERTY [...] ─────►│  (configure colors, fonts, ranges)
  │◄──── ACK ───────────────────│
  │                              │
  │──── BOOT_COMPLETE ──────────►│
  │◄──── ACK ───────────────────│
  │                              │
  │  ════ NORMAL OPERATION ══════│
  │                              │
  │──── METER_BATCH (30 Hz) ────►│  (fire-and-forget)
  │──── SET_VALUE / SET_TEXT ────►│  (fire-and-forget)
  │◄──── TOUCH_DOWN [x,y] ──────│  (fire-and-forget)
  │◄───► HEARTBEAT (2s) ────────│  (bidirectional)
```

### Startup Timing

1. **DESPEE boot time:** ~500–800 ms (ESP32 boot + LCD init)
2. **Host should retry HANDSHAKE** every 200 ms until READY is received (max 10 retries)
3. **Widget creation:** ~2–5 ms per widget (ACK wait). A full 50-widget UI takes ~250 ms.
4. **Total boot-to-display:** typically under 2 seconds

------

## Examples

### Hello World — Display a Label

```cpp
#include <Arduino.h>

#define DISPLAY_SERIAL Serial1
#define PIN_ESP_EN     9
#define PIN_ESP_GPIO0  10

uint8_t seq = 0;

void setup() {
    DISPLAY_SERIAL.begin(921600);
    pinMode(PIN_ESP_EN, OUTPUT);
    pinMode(PIN_ESP_GPIO0, OUTPUT);

    // Normal boot (not bootloader)
    digitalWrite(PIN_ESP_GPIO0, HIGH);

    // Reset ESP32
    digitalWrite(PIN_ESP_EN, LOW);
    delay(50);
    digitalWrite(PIN_ESP_EN, HIGH);
    delay(1000);  // Wait for ESP32 boot

    // Send HANDSHAKE
    uint8_t ver[] = {0x01, 0x00};  // protocol version 1
    send_command(DISPLAY_SERIAL, 0x01, seq++, ver, 2);
    wait_for_ack();

    // Create page
    uint8_t page[] = {0x00, 0x00, 4, 'm', 'a', 'i', 'n'};
    send_command(DISPLAY_SERIAL, 0x14, seq++, page, sizeof(page));
    wait_for_ack();

    // Create label widget (id=1, parent=0, type=Label, x=200, y=200, w=400, h=80)
    uint8_t widget[] = {
        0x01, 0x00,  // id=1
        0x00, 0x00,  // parent_id=0 (page)
        0x02,        // type=Label
        0xC8, 0x00,  // x=200
        0xC8, 0x00,  // y=200
        0x90, 0x01,  // w=400
        0x50, 0x00   // h=80
    };
    send_command(DISPLAY_SERIAL, 0x10, seq++, widget, sizeof(widget));
    wait_for_ack();

    // Set label text
    uint8_t text_cmd[] = {
        0x01, 0x00,  // id=1
        12,          // text length
        'H','e','l','l','o',' ','W','o','r','l','d','!'
    };
    send_command(DISPLAY_SERIAL, 0x22, seq++, text_cmd, sizeof(text_cmd));

    // Set font size
    uint8_t font[] = {0x01, 0x00, 0x06, 32};  // id=1, FONT_SIZE, 32px
    send_command(DISPLAY_SERIAL, 0x12, seq++, font, sizeof(font));
    wait_for_ack();

    // Boot complete
    send_command(DISPLAY_SERIAL, 0x04, seq++, nullptr, 0);
    wait_for_ack();
}

void loop() {
    // Send heartbeat every 2 seconds
    static uint32_t last_hb = 0;
    if (millis() - last_hb > 2000) {
        uint32_t uptime = millis();
        send_command(DISPLAY_SERIAL, 0x05, seq++,
                     (uint8_t*)&uptime, 4);
        last_hb = millis();
    }
}
```

### Meter Display — 4 Channels at 30 Hz

```cpp
void send_meters(uint16_t* peaks, uint16_t* rms_vals, uint8_t count) {
    uint8_t data[1 + 24 * 6];  // max 24 meters
    data[0] = count;

    for (int i = 0; i < count; i++) {
        uint16_t wid = 100 + i;  // meter widget IDs start at 100
        data[1 + i*6 + 0] = wid & 0xFF;
        data[1 + i*6 + 1] = (wid >> 8) & 0xFF;
        data[1 + i*6 + 2] = peaks[i] & 0xFF;
        data[1 + i*6 + 3] = (peaks[i] >> 8) & 0xFF;
        data[1 + i*6 + 4] = rms_vals[i] & 0xFF;
        data[1 + i*6 + 5] = (rms_vals[i] >> 8) & 0xFF;
    }

    send_command(DISPLAY_SERIAL, 0x20, seq++, data, 1 + count * 6);
    // No ACK expected — fire-and-forget for throughput
}

// In loop(), call at 30 Hz:
void loop() {
    static uint32_t last_meter = 0;
    if (millis() - last_meter >= 33) {  // ~30 Hz
        uint16_t peaks[4], rms[4];
        read_audio_levels(peaks, rms);  // your audio processing
        send_meters(peaks, rms, 4);
        last_meter = millis();
    }
}
```

### Handling Touch Events

```cpp
void process_display_rx() {
    // COBS decode incoming frames from DISPLAY_SERIAL
    // After decoding and CRC validation:

    uint8_t cmd = frame[0];
    switch (cmd) {
        case 0x30: {  // TOUCH_DOWN
            uint16_t x = frame[4] | (frame[5] << 8);
            uint16_t y = frame[6] | (frame[7] << 8);
            handle_touch(x, y);
            break;
        }
        case 0x31: {  // TOUCH_UP
            uint16_t x = frame[4] | (frame[5] << 8);
            uint16_t y = frame[6] | (frame[7] << 8);
            handle_touch_release(x, y);
            break;
        }
        case 0x32: {  // TOUCH_DRAG
            uint16_t x = frame[4] | (frame[5] << 8);
            uint16_t y = frame[6] | (frame[7] << 8);
            handle_touch_move(x, y);
            break;
        }
    }
}
```

------

## ESP32 Reflash from Host

The host MCU can reflash DESPEE's firmware over the existing UART link using the ESP32's ROM UART bootloader. This is the same protocol that `esptool.py` uses.

### Boot Sequence for Reflash

1. Pull GPIO0 **LOW** (selects UART bootloader mode)
2. Pulse EN **LOW** for 50 ms, then release **HIGH** (reset ESP32)
3. Wait 100 ms for bootloader to initialize
4. Communicate using the ESP32 serial bootloader protocol (SLIP framing)
5. Use `esp-serial-flasher` library for the actual flash writing
6. After flashing: pull GPIO0 **HIGH**, pulse EN to reset into normal mode

```cpp
void enter_esp32_bootloader() {
    digitalWrite(PIN_ESP_GPIO0, LOW);   // Boot mode = UART bootloader
    delay(10);
    digitalWrite(PIN_ESP_EN, LOW);      // Reset
    delay(50);
    digitalWrite(PIN_ESP_EN, HIGH);     // Release reset
    delay(100);                          // Wait for bootloader
    // Now communicate via ESP32 serial bootloader protocol
}

void exit_esp32_bootloader() {
    digitalWrite(PIN_ESP_GPIO0, HIGH);  // Boot mode = normal
    delay(10);
    digitalWrite(PIN_ESP_EN, LOW);      // Reset
    delay(50);
    digitalWrite(PIN_ESP_EN, HIGH);     // Release reset — boots normally
    delay(800);                          // Wait for ESP32 application boot
}
```

### Library Support

- **Arduino/Teensy:** Use [esp-serial-flasher](https://github.com/espressif/esp-serial-flasher) — Espressif's official library for flashing ESP32 from another MCU
- **STM32:** Same library (supports STM32 HAL)
- **RP2040:** Same library (supports generic POSIX/Arduino)

------

## Platform Notes

### Teensy 4.1 (Arduino / Teensyduino)

- Use `Serial1` (pins 0/1) for DESPEE communication
- EN → pin 9, GPIO0 → pin 10 (or any available GPIO)
- 921600 baud works reliably on Teensy hardware UART

### STM32 (STM32Cube / Arduino)

- Use any USART peripheral configured for 921600 baud
- Enable DMA on UART RX for non-blocking frame reception
- EN/GPIO0 on any GPIO pins configured as push-pull output

### RP2040 (Arduino / Pico SDK)

- Use UART0 or UART1 at 921600 baud
- RP2040 UART supports DMA for efficient COBS frame reception
- EN/GPIO0 on any GPIO pins

### General Requirements

- **UART:** Hardware UART (not software serial) at 921600 baud
- **GPIO × 2:** For EN and GPIO0 boot control
- **5V output:** 350 mA minimum for DESPEE power
- **Processing:** COBS encode/decode and CRC16 are lightweight — any 32-bit MCU can handle them

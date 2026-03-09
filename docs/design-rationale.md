# DESPEE: Design Rationale

*See also: [Protocol](protocol.md) · [Hardware](hardware.md) · [Integration Guide](integration-guide.md)*

------

## Why a Dedicated Display Controller?

Real-time audio MCUs (Teensy, STM32 with audio DMA, etc.) run block-based DSP with hard deadlines — typically every 2–3 ms. Display rendering is one of the few subsystems that can routinely exceed this budget:

- **Bus contention.** A 480×272 16-bit framebuffer is ~261 KB. Even at 60 MHz SPI, a full refresh takes ~35 ms. Meanwhile the audio MCU needs SPI/SDIO bandwidth for recording or playback.
- **Unpredictable render time.** LVGL's `lv_timer_handler()` performs layout recalculation, animation stepping, and dirty-region rendering in a single call. Duration varies from microseconds (idle) to several milliseconds (page transition, multiple widget updates).
- **Memory pressure.** LVGL needs 50–80 KB of heap. Adding a graphics heap to an audio MCU introduces fragmentation risk in a system that must never fail an allocation during audio processing.
- **Interrupt conflicts.** SPI DMA completion interrupts, touch controller I2C reads, and LVGL tick callbacks all compete with the audio timer interrupt.

Offloading rendering to a dedicated ESP32-S3 eliminates all of these:

| Problem | Solution with DESPEE |
|---------|---------------------|
| Bus contention | LCD bus is entirely on DESPEE — zero shared bandwidth with host |
| Unpredictable render time | LVGL runs on ESP32's own cores — render duration is invisible to host |
| Memory fragmentation | LVGL heap lives in ESP32 PSRAM — host RAM is 100% application use |
| Interrupt conflicts | Touch interrupts handled by ESP32 — host never sees them |
| CPU jitter | Host communicates via UART (DMA, <1 µs per byte) — no multi-ms blocking |

The host-to-DESPEE link is a thin UART stream: ~4.8 KB/s for 30 Hz meter data, plus occasional parameter updates. This is fully non-blocking (hardware UART with DMA).

### Why not just use DMA and careful scheduling?

You can drive a display from a real-time audio MCU — commercial products do it. But it requires dedicated DMA channels, custom display drivers that break rendering into sub-millisecond chunks, extensive worst-case timing analysis, and giving up features (animations, smooth scrolling, anti-aliased fonts) that exceed the time budget. The separate controller approach eliminates the entire class of problems and lets the UI evolve freely.

------

## Why Custom PCB Over Integrated Module?

Off-the-shelf ESP32-S3 display modules (Waveshare, Elecrow, etc.) exist but have significant drawbacks for embedded integration:

| Concern | Integrated module | Custom DESPEE PCB |
|---------|------------------|-------------------|
| EN / GPIO0 access | May or may not be broken out; varies by revision | Guaranteed — routed to 6-pin header |
| Board outline / mounting | Fixed by vendor; may not fit enclosure | Designed to target enclosure dimensions |
| Backlight control | Usually always-on or vendor-controlled | PWM-dimmable via ESP32 GPIO |
| BOM cost (volume) | ~$20–25 per module | ~$15–20 (WROOM-1 + bare panel + passives) |
| Supply risk | Single vendor, may EOL | Standard WROOM module + generic LCD panel |
| Host reflash | Requires specific pin access per revision | Guaranteed boot control via standardized header |

------

## Why ESP32-S3?

### The showstopper for alternatives: UART reflash

For devices that update firmware via SD card or host-controlled mechanisms, the display controller must be reflashable from the host MCU over the existing serial link. The ESP32-S3 has a **UART bootloader in ROM** — the same one `esptool.py` uses. The host can enter it by toggling EN/GPIO0 and stream firmware over the existing UART connection.

Many alternative MCUs (including the Teensy 4.1 with its USB-only HalfKay bootloader) lack this capability.

### Comparison with alternatives

| Factor | ESP32-S3 (WROOM-1-N16R8) | Teensy 4.1 | STM32 (generic) | RP2040 |
|--------|--------------------------|------------|------------------|--------|
| UART reflash from host | Yes (ROM bootloader) | No (HalfKay USB-only) | Yes (system bootloader) | Yes (UF2/SWD) |
| LVGL + RGB LCD support | Native (ESP-IDF) | No RGB peripheral | Some have LTDC | No RGB peripheral |
| PSRAM for framebuffer | 8 MB on-module | Requires soldering | External | External |
| Cost (module) | ~$3–4 | ~$30 | $2–8 | $1–4 |
| Display ecosystem | Mature (esp_lcd, LVGL ESP port) | Minimal | Good (LTDC + LVGL) | Minimal |
| Wi-Fi/BLE (future) | Built-in | No | No (unless STM32W) | Via Pico W |

The ESP32-S3 is purpose-built for this role: native RGB LCD peripheral, ample PSRAM for framebuffers, ROM UART bootloader, mature LVGL integration, and very low cost.

------

## Reusability Vision

Because the DESPEE display engine is device-agnostic (it only knows widgets, not application concepts), the same firmware and hardware run on any Open Audio Tools device:

- **MIXTEE** — 16-input digital mixer
- **SYNTEE** — synthesizer (planned)
- **Future devices** — any device that needs a 4.3" touch display

Each device ships its own UI layout — the display engine is identical. This means:

- One display firmware to maintain, test, and optimize
- One PCB design to manufacture and stock
- New devices get a working display by defining a widget layout, not by porting graphics code
- Community contributors can redesign the UI without touching firmware on either side

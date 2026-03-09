# DESPEE

**Open-source ESP32-S3 display board for embedded audio devices.**

DESPEE is a reusable display module — a custom PCB built around the ESP32-S3-WROOM-1-N16R8 and a bare 4.3" 800×480 capacitive touch LCD. It connects to any host MCU via a 6-pin JST-PH header and runs a device-agnostic LVGL rendering engine. The host sends binary widget commands over UART; DESPEE renders them. No device-specific knowledge lives on the display board.

DESPEE is a standalone Open Audio Tools project. [MIXTEE](https://github.com/openaudiotools/mixtee), SYNTEE, and future devices consume DESPEE as a component.

## Features

- **Device-agnostic rendering** — the display engine knows widgets, not mixer concepts
- **Binary widget protocol** — COBS-framed, CRC16-checked commands over UART at 921600 baud
- **10 widget types** — Container, Label, Meter, Knob, Slider, Bar, Button, Icon, Rect, Page
- **30 Hz meter updates** — batch meter protocol optimized for real-time audio (4.8 KB/s)
- **Touch forwarding** — coordinate-based touch events sent to host for interpretation
- **Host-controlled reflash** — EN/GPIO0 boot control pins enable UART firmware updates from the host MCU
- **Custom PCB** — direct FPC to bare LCD panel, PWM backlight, clean power, designed-to-fit

## Architecture

```
┌─────────────────────┐    6-pin JST-PH     ┌──────────────────────────────┐
│     Host MCU        │◄──── UART TX/RX ────►│     DESPEE Display Board     │
│  (Teensy, STM32,    │     ESP32_EN         │  ESP32-S3-WROOM-1-N16R8     │
│   RP2040, etc.)     │     GPIO0            │  4.3" 800×480 RGB LCD       │
│                     │     5V + GND         │  GT911 capacitive touch     │
│  Sends: widget      │                      │  LVGL rendering engine      │
│  commands, meter    │                      │                              │
│  data, page control │                      │  Receives: binary commands   │
│                     │                      │  Sends: touch coordinates    │
│  Reads: touch       │                      │                              │
│  events             │                      │                              │
└─────────────────────┘                      └──────────────────────────────┘
```

## Repository Structure

```
despee/
├── README.md              ← you are here
├── LICENSE                ← MIT (firmware) + CERN-OHL-P v2 (hardware) + CC BY 4.0 (docs)
├── docs/
│   ├── protocol.md        ← canonical widget protocol specification
│   ├── hardware.md        ← board-level hardware spec, GPIO map, power, BOM
│   ├── design-rationale.md ← why this board exists, architecture decisions
│   └── integration-guide.md ← host-side wiring, boot sequence, examples
├── hardware/
│   ├── bom.csv            ← preliminary bill of materials
│   ├── designs/           ← KiCad project (placeholder)
│   └── gerbers/           ← Gerber export (placeholder)
├── firmware/              ← ESP-IDF / Arduino project (placeholder)
└── journal/               ← development journal entries
```

## Status

**Pre-prototype / Design phase.** Hardware specifications are being finalized. The display protocol is stable and proven in the MIXTEE design process. PCB layout and firmware implementation are next.

## License

DESPEE is fully open source. Hardware is licensed under CERN-OHL-P v2 (permissive), firmware under MIT, and documentation under CC BY 4.0. See [LICENSE](LICENSE) for details.

**Author:** Juliusz Fedyk — [openaudiotools.com](https://openaudiotools.com)

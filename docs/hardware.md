# DESPEE: Hardware Specification

*See also: [Protocol](protocol.md) · [Design Rationale](design-rationale.md) · [Integration Guide](integration-guide.md)*

------

## Overview

DESPEE is a custom PCB built around the ESP32-S3-WROOM-1-N16R8 module and a bare 4.3" 800×480 capacitive touch LCD panel. It connects to a host MCU via a 6-pin JST-PH header carrying UART, boot control, and power.

------

## Block Diagram

```
                     6-pin JST-PH
                    ┌─────────────┐
  Host MCU ────────►│ 5V  GND     │
                    │ TX  RX      │
                    │ EN  GPIO0   │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │      DESPEE PCB         │
              │                         │
              │  ┌───────────────────┐  │
              │  │  AMS1117-3.3      │  │
              │  │  5V → 3.3V        │  │
              │  └────────┬──────────┘  │
              │           │             │
              │  ┌────────┴──────────┐  │
              │  │  ESP32-S3         │  │
              │  │  WROOM-1-N16R8    │  │
              │  │                   │  │
              │  │  UART ◄──► Header │  │
              │  │  RGB  ───► FPC    │  │
              │  │  I2C  ───► Touch  │  │
              │  │  PWM  ───► BL     │  │
              │  └────────┬──────────┘  │
              │           │             │
              │  ┌────────┴──────────┐  │
              │  │  40-pin FPC       │  │
              │  │  4.3" 800×480 LCD │  │
              │  │  GT911 touch      │  │
              │  └───────────────────┘  │
              └─────────────────────────┘
```

------

## 6-Pin Host Connector

JST-PH 6-pin header (2.0mm pitch). Same pinout used by MIXTEE and all future Open Audio Tools devices.

| Pin | Signal | Direction | Purpose |
|-----|--------|-----------|---------|
| 1 | 5V | In | Power input (from host 5V rail) |
| 2 | GND | — | Ground |
| 3 | UART TX | In | Host TX → ESP32 RX (3.3V logic) |
| 4 | UART RX | Out | ESP32 TX → Host RX (3.3V logic) |
| 5 | ESP32_EN | In | Reset control (10kΩ pull-up on board; host pulls low to reset) |
| 6 | GPIO0 | In | Boot mode (10kΩ pull-up on board; host pulls low for UART bootloader) |

------

## ESP32-S3 GPIO Map

### RGB LCD Interface (40-pin FPC)

| GPIO | Function | Notes |
|------|----------|-------|
| GPIO1 | LCD_D0 | Red bit 0 |
| GPIO2 | LCD_D1 | Red bit 1 |
| GPIO3 | LCD_D2 | Red bit 2 |
| GPIO4 | LCD_D3 | Red bit 3 |
| GPIO5 | LCD_D4 | Red bit 4 |
| GPIO6 | LCD_D5 | Green bit 0 |
| GPIO7 | LCD_D6 | Green bit 1 |
| GPIO8 | LCD_D7 | Green bit 2 |
| GPIO9 | LCD_D8 | Green bit 3 |
| GPIO10 | LCD_D9 | Green bit 4 |
| GPIO11 | LCD_D10 | Green bit 5 |
| GPIO12 | LCD_D11 | Blue bit 0 |
| GPIO13 | LCD_D12 | Blue bit 1 |
| GPIO14 | LCD_D13 | Blue bit 2 |
| GPIO15 | LCD_D14 | Blue bit 3 |
| GPIO16 | LCD_D15 | Blue bit 4 |
| GPIO40 | LCD_PCLK | Pixel clock |
| GPIO41 | LCD_HSYNC | Horizontal sync |
| GPIO42 | LCD_VSYNC | Vertical sync |
| GPIO39 | LCD_DE | Data enable |

### Touch Controller (GT911 / CST340)

| GPIO | Function | Notes |
|------|----------|-------|
| GPIO17 | TOUCH_SDA | I2C data |
| GPIO18 | TOUCH_SCL | I2C clock |
| GPIO38 | TOUCH_INT | Interrupt (active low) |
| GPIO21 | TOUCH_RST | Reset (active low) |

### UART (Host Communication)

| GPIO | Function | Notes |
|------|----------|-------|
| GPIO43 | UART0_TX | ESP32 TX → Host RX (via 6-pin header pin 4) |
| GPIO44 | UART0_RX | Host TX → ESP32 RX (via 6-pin header pin 3) |

### Backlight

| GPIO | Function | Notes |
|------|----------|-------|
| GPIO45 | BL_PWM | Backlight PWM control via N-MOSFET |

### Boot Control (directly on 6-pin header)

| Signal | Notes |
|--------|-------|
| EN | Module enable; 10kΩ pull-up + 1µF decoupling on board |
| GPIO0 | Boot mode; 10kΩ pull-up + 1µF decoupling on board |

------

## Power

### Input

- **5V** via 6-pin JST-PH header (pin 1), supplied by host MCU's 5V rail
- Typical current draw: 200–350 mA (ESP32 + LCD + backlight)

### On-Board Regulation

- **AMS1117-3.3** (or equivalent LDO): 5V → 3.3V for ESP32 and touch controller
- Ferrite bead between 5V input and backlight supply to isolate switching noise
- Separate 3.3V and backlight power paths

### Decoupling

- Standard ESP32-S3 decoupling per Espressif hardware design guidelines
- 22µF + 0.1µF on each VDD pin group
- 10µF bulk capacitor at 5V input

### Power Budget

| Rail | Consumer | Typical | Peak |
|------|----------|---------|------|
| 3.3V | ESP32-S3 (active, Wi-Fi off) | 80 mA | 150 mA |
| 3.3V | Touch controller | 5 mA | 10 mA |
| 5V | LCD backlight | 40–60 mA | 80 mA |
| 5V | Total (including LDO losses) | ~200 mA | ~350 mA |

------

## PCB Design Notes

### FPC Connector

- 40-pin 0.5mm pitch FPC connector for RGB interface to LCD panel
- Route RGB data lines as a group with matched lengths (±2mm tolerance is fine at RGB pixel clock speeds)

### Backlight Driver

- ESP32 GPIO → N-channel MOSFET → LED anode string
- PWM dimming at ~25 kHz avoids audible whine
- Backlight current set by series resistor (panel datasheet specifies typical 40–60 mA)

### Boot Control

- EN and GPIO0 directly routed to 6-pin header
- 10kΩ pull-up on EN, 10kΩ pull-up on GPIO0 (both with 1µF decoupling for clean reset)
- Host MCU can override both to enter UART bootloader for reflash

### Board Outline

- Designed to match the host device's enclosure mounting pattern
- Mounting holes at corners for M2 or M2.5 standoffs

------

## Preliminary BOM

| Qty | Part | Package | Description | Est. Unit Cost |
|-----|------|---------|-------------|----------------|
| 1 | ESP32-S3-WROOM-1-N16R8 | Module | 16 MB flash, 8 MB PSRAM | $3.50 |
| 1 | 4.3" 800×480 RGB LCD panel | 40-pin FPC | Bare panel (no controller board) | $8–12 |
| 1 | GT911 touch controller | Integrated in LCD FPC | Capacitive touch (5-point) | — |
| 1 | AMS1117-3.3 | SOT-223 | 3.3V 1A LDO regulator | $0.20 |
| 1 | 40-pin FPC connector | 0.5mm pitch SMD | LCD panel connection | $0.30 |
| 1 | JST-PH 6-pin header | Through-hole | Host MCU connection | $0.25 |
| 1 | N-channel MOSFET (2N7002) | SOT-23 | Backlight PWM switching | $0.05 |
| 2 | 10kΩ resistor | 0603 | Pull-ups for EN + GPIO0 | $0.01 |
| 2 | 1µF ceramic capacitor | 0603 | Decoupling for EN + GPIO0 | $0.02 |
| 4 | 22µF ceramic capacitor | 0805 | ESP32 VDD decoupling | $0.10 |
| 10 | 100nF ceramic capacitor | 0402 | Local decoupling | $0.01 |
| 1 | 10µF ceramic capacitor | 0805 | 5V input bulk | $0.05 |
| 1 | Ferrite bead | 0805 | Backlight power filtering | $0.10 |
| 1 | Backlight current resistor | 0805 | Sets LED current per panel datasheet | $0.01 |
| — | **Total (PCB + components)** | | | **~$15–20** |

See also `hardware/bom.csv` for the machine-readable version.

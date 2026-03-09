# 2026-03-10 — Project Scaffold

## What happened

Created the DESPEE repository as a standalone Open Audio Tools project. DESPEE is a reusable ESP32-S3 display board — custom PCB with WROOM-1-N16R8 + bare 4.3" 800×480 cap-touch LCD, connecting to any host MCU via a 6-pin JST-PH header.

## Why DESPEE exists as a separate project

The display board was originally designed as part of MIXTEE (16-input digital mixer). During that design process, it became clear that:

1. The display engine is fully device-agnostic — it knows widgets, not mixer concepts
2. The same hardware + firmware can serve MIXTEE, SYNTEE, and future devices
3. Having a separate repo makes the reusable intent explicit and lets each device project depend on DESPEE rather than copying display code

## What was inherited from MIXTEE

- **Protocol spec** (`docs/protocol.md`) — adapted from MIXTEE's `docs/display/protocol.md`. All command tables, frame format, widget types, and property keys carried over exactly. "Teensy" references replaced with "host MCU" for generality. Added canonical-source note.
- **Design rationale** (`docs/design-rationale.md`) — adapted from MIXTEE's `docs/display/rationale.md`. Core arguments (why dedicated controller, why ESP32-S3, why custom PCB, why not Teensy) preserved. MIXTEE-specific update flow content left in MIXTEE.
- **Hardware spec** (`docs/hardware.md`) — new document combining PCB design notes from MIXTEE's rationale with new content: GPIO map, power budget, preliminary BOM.
- **Integration guide** (`docs/integration-guide.md`) — new document with host-side wiring, COBS/CRC implementation, boot sequence, code examples, reflash protocol, platform notes.
- **GitHub workflows** — copied verbatim (org-generic Claude Code + Claude Code Review).

## Decisions made

- **Protocol is canonical here.** MIXTEE's copy gets a pointer back to this repo. Protocol changes should be made in DESPEE first.
- **6-pin JST-PH pinout is standardized.** Same pinout across all Open Audio Tools devices: 5V, GND, TX, RX, EN, GPIO0.
- **GPIO map is preliminary.** Based on common ESP32-S3 RGB LCD assignments (Espressif reference designs). Will be finalized during PCB layout.
- **BOM is preliminary.** Component selection confirmed for ESP32-S3-WROOM-1-N16R8 and AMS1117-3.3. LCD panel and touch controller are generic specs — exact parts TBD during sourcing.

## Next steps

1. Create KiCad project in `hardware/designs/`
2. Schematic: ESP32-S3 + FPC connector + JST-PH header + power regulation + backlight driver
3. PCB layout: optimize for 2-layer, match target enclosure dimensions
4. Firmware scaffold: ESP-IDF or Arduino project with LVGL, UART COBS decoder, widget table
5. Add MIXTEE cross-reference pointing to this repo as canonical protocol source

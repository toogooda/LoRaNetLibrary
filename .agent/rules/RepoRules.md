---
trigger: always_on
---

# Repo Rules: LoRaNetLibrary (Tier 3)

Profile: shared_library
Default Branch: main

## Scope & Consumers
- **Purpose:** Unified LoRa transceiver driver (`SX126x` / `Ra01S`), transmission/reception state machine (`LoRaHelper`), and binary frame protocol (`LoraMsg`: serialization, encryption, CRC).
- **Consumer Platforms (ALL 3 MUST remain compatible):**
  - **ESP32-WROVER:** `Gateway/LoRaNetGateway`
  - **ATmega644PA:** All AVR `Nodes/LoraNode*` repos
  - **STM32U073C8T6:** `Nodes/STM32LoRaNode` (and future STM32 node repos)

## Reliability Invariants
- **No Unbounded `while(1)` Traps:** Radio SPI/TX/RX/BUSY helpers must use bounded timeouts and return error status so callers can always power off the radio rail (`loraOff()`) and recover cleanly.
- **Wire Protocol Stability:** Preserve the `MI`..`CS` binary frame layout, encryption, and CRC behavior unless explicitly changed by an approved spec.

## Self-Test
- Verify compilation (`pio run`) in affected consumer repos across impacted platforms (ESP32, AVR, STM32) before pausing for Andrew's manual verification.

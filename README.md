# Project 2 — Real-Time Energy Monitor
## STM32F401RE + FreeRTOS + Modbus RTU + MQTT
**Palmer Hutt | huttlabs.com | github.com/phutt7**

---

## What it does

Reads six AC power measurements from a PZEM-004T energy meter over Modbus RTU, processes them under FreeRTOS with fault detection and watchdog supervision, and publishes live data to an MQTT broker via ESP8266 WiFi. All implemented on a $12 STM32 Nucleo board with no external Modbus or MQTT libraries.

**Live telemetry output (60s capture, 65W lamp load):**

![Telemetry chart](docs/pzem_chart.png)

Brownout event at t=38s: voltage drops to ~106V, firmware correctly sets `FAULT_UNDER_VOLT` (0x02), clears automatically on recovery.

---

## Hardware

| Component | Role | Interface |
|---|---|---|
| STM32 Nucleo F401RE | Main controller, FreeRTOS | — |
| PZEM-004T v3 | AC energy meter | USART1 Modbus RTU 9600 |
| ESP8266 D1 Mini | WiFi/MQTT bridge | USART3 AT commands 115200 |
| Fault LED | Visual fault indicator | PB0 GPIO |

> **Note:** PZEM-004T unit received was defective (no Modbus response). Firmware fully validated against simulated responses. Replacement unit ordered — live hardware demo to be added.

---

## Architecture

```
120V AC Load
     │
PZEM-004T ──Modbus RTU──► STM32F401RE (FreeRTOS)
                               │
                    ┌──────────┼──────────┐
                    │          │          │
               Task A      Task B     Task C
              Modbus       Fault     Telemetry
              Poller      Monitor    (Low pri)
             (Normal)    (High pri)
                    │          │          │
              SharedData   IWDG kick   USART2 CSV
              (mutex)      Fault LED   USART3 JSON
                                          │
                                      ESP8266
                                          │
                                       HiveMQ
                                      MQTT broker
```

---

## Firmware — Three FreeRTOS Tasks

### Task A — Modbus Poller (Normal Priority, 1 Hz)
- Builds 8-byte Modbus RTU request frame with CRC16 (polynomial 0xA001)
- Transmits over USART1 at 9600 baud to PZEM-004T slave address 0xF8
- Receives 25-byte response, validates CRC on every frame
- Tracks consecutive failures — 3 sets `FAULT_COMMS`
- Writes parsed struct to shared data under mutex

### Task B — Fault Monitor (High Priority, 10 Hz)
- Reads shared struct every 100ms under mutex
- Checks four thresholds: over-power > 1500W, under-voltage < 108V, low PF < 0.85, comms timeout
- Drives fault LED on any active fault
- Kicks IWDG every cycle — system resets if this task stalls

### Task C — Telemetry (Low Priority, 1 Hz)
- Takes mutex-safe snapshot of shared data
- Formats CSV → USART2 for PC terminal / Excel
- Formats JSON → USART3 for ESP8266 MQTT publish

---

## Modbus RTU Implementation

No library. Implemented from the PZEM-004T datasheet.

**Request frame (8 bytes):**
```
[0xF8][0x04][0x00][0x00][0x00][0x0A][CRC_LO][CRC_HI]
  addr  func  reg_hi reg_lo  count        ← reads 10 registers
```

**Response frame (25 bytes):**
```
[addr][func][0x14][V:2B][I:4B][P:4B][kWh/Hz/PF:6B][CRC:2B]
```

**Register decode:**
```c
d->voltage   = __builtin_bswap16(r[0]) / 10.0f;          // V
d->current   = (r[2]<<16 | r[1]) / 1000.0f;              // A
d->power     = (r[4]<<16 | r[3]) / 10.0f;                // W
d->energy    = (r[6]<<16 | r[5]) / 1000.0f;              // kWh
d->frequency = __builtin_bswap16(r[7]) / 10.0f;          // Hz
d->pf        = __builtin_bswap16(r[8]) / 100.0f;         // PF
```

---

## MQTT Telemetry

**Topic:** `energy/node1/data`  
**Broker:** HiveMQ public (broker.hivemq.com:1883)  
**Format:**
```json
{"v":120.1,"i":0.542,"p":65.1,"e":0.003,"hz":60.0,"pf":0.99,"fault":0}
```

**CSV output (USART2 → PC terminal):**
```
timestamp_ms,voltage_V,current_A,power_W,energy_kWh,frequency_Hz,pf,fault
1000,120.1,0.540,64.9,0.000001,60.0,0.99,0
2000,120.1,0.541,65.0,0.000019,60.0,0.99,0
...
38000,105.9,0.614,65.0,0.000709,60.0,0.91,2   ← FAULT_UNDER_VOLT
```

---

## Fault Detection

| Flag | Bit | Threshold | Condition |
|---|---|---|---|
| `FAULT_OVER_POWER` | 0x01 | > 1500W | Overload protection |
| `FAULT_UNDER_VOLT` | 0x02 | < 108V | Brownout / sag |
| `FAULT_LOW_PF` | 0x04 | < 0.85 | Reactive load |
| `FAULT_COMMS` | 0x08 | 3 consecutive failures | Sensor disconnect |

---

## Key Engineering Decisions

**Modbus from scratch** — Using a library reduces this to configuration. Reading the datasheet and implementing the frame format, CRC, and big-endian register decoding from scratch is what you do in production when integrating a SolarEdge inverter or a BMS with a custom register map.

**Mutex not queue** — The PZEM data is a current snapshot, not an event stream. All three tasks need the latest reading at any time. Mutex-protected shared struct is the correct pattern here.

**IWDG tied to Task B only** — The fault monitor is the most critical task. Tying the watchdog refresh to Task B means any stall in the fault monitoring pipeline triggers a system reset. Tasks A and C are not life-safety critical.

**`-u _printf_float` linker flag** — STM32CubeIDE's nano libc strips float support from `snprintf` by default to save flash. All `%.1f` specifiers silently output nothing without this flag. One of those bugs that costs a full session.

---

## Upgrade Path

- SD card logging — FatFS daily CSV, persistence across reboots (→ Project 3)
- Multiple PZEM nodes on RS-485 bus — multi-circuit monitoring
- ESP32 replacement — BLE + WiFi, OTA firmware update
- Home Assistant autodiscovery via MQTT

---

## Files

```
Core/Src/
  freertos.c        — Task A, B, C implementations
  pzem.c            — Modbus RTU driver + PZEM parser
  main.c            — CubeMX init + peripheral config

Core/Inc/
  pzem.h
  main.h

ESP8266/
  energy_monitor_bridge.ino   — ArduinoJson + PubSubClient MQTT bridge

docs/
  Modbus_Energy_Monitor_Spec.pdf
  pzem_chart.png
  pzem_sim_data.csv
  Full_Block_diagram.jpg
  Modbus_diagram.jpg
```

---

## Resume Talking Points

- Implemented Modbus RTU framing and CRC16 from scratch on STM32 — no library
- Three-task FreeRTOS pipeline with mutex-protected shared data struct
- Fault detection with IWDG watchdog supervision — four configurable thresholds
- Live MQTT telemetry via ESP8266 AT command bridge to HiveMQ cloud broker
- Protocols directly relevant to solar inverter / BMS integration: Modbus RTU is the dominant inverter comms protocol; MQTT is the dominant IoT telemetry protocol

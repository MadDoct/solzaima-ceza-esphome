# Modbus RTU Compendium — Solzaima / Red Pod First 8 kW Pellet Stove (Ceza Ph2 Board)

[Português](protocolo-modbus-ceza-ph2.md) · **English**

Reference documentation obtained by reverse engineering, analysis of the technical manual (*Mod.674-G*) and practical validation on the **Ceza Ph2** board for integration into Home Assistant via **ESPHome**.

---

## 1. Protocol and Communication

| Parameter | Value |
| :--- | :--- |
| **Equipment** | Solzaima / Red Pod **First 8 kW** (3–8 kW, 15 kg hopper) |
| **Electronic Board** | Ceza Ph2 |
| **Protocol** | Modbus RTU |
| **Slave ID** | `1` (`0x01`) |
| **Serial Configuration** | `19200` baud, `8N1` (8 data bits, no parity, 1 stop bit) |
| **Hardware Interface** | Wemos D1 Mini (`d1_mini` / ESP8266) via **Software UART**: `TX = GPIO12 (D6)`, `RX = GPIO14 (D5)`, `rx_buffer_size: 256` |
| **USB Port / Logger** | UART0 free for `logger:` (does not conflict with the Modbus bus) |
| **Status LED** | On-board LED on `GPIO2 (D4)` with `inverted: true` (`status_led`) |

---

## 2. Supported Modbus Functions

Validated via a passive/non-destructive *probe* (the board validates the *Function Code* first, before validating the address and the data):

| Code | Function | Status | Notes |
| :---: | :--- | :---: | :--- |
| `0x01` | Read Coils | **Supported** | Only 4 coils (`0..3`); requesting `qty > 4` from `0` returns exception `0x02` |
| `0x02` | Read Discrete Inputs | Not supported | Exception `0x01` |
| `0x03` | Read Holding Registers | **Supported** | 9 active pages across the 65,536 addresses (full mapping completed) |
| `0x04` | Read Input Registers | **Supported** | Contiguous block `0..115` |
| `0x05` | Write Single Coil | **Supported** | `0xFF00` = ON, `0x0000` = OFF |
| `0x06` | Write Single Register | **Not supported** | Exception `0x01` — **must use `0x10`** |
| `0x07` | Read Exception Status | Not supported | Exception `0x01` |
| `0x0F` | Write Multiple Coils | **Supported** | Operates on the same coil table (`0..3`) |
| `0x10` | Write Multiple Registers | **Supported** | Use to write to `MB03` (`use_write_multiple: true` in ESPHome) |
| `0x11` | Report Server ID | Not supported | Exception `0x01` |
| `0x17` | Read/Write Multiple Regs | Not supported | Exception `0x01` |

---

## 3. Complete Memory Block Map

A full page scan of `MB03` (`0x0000..0xFF00`, step `0x0100`) confirmed exactly **9 active pages** across the whole address space:

| Table | Addresses (Dec) | Addresses (Hex) | Size | Contents / Notes |
| :--- | :--- | :--- | :---: | :--- |
| **Coils (`0x01`/`0x05`)** | `0 .. 3` | `0x0000 .. 0x0003` | 4 bits | ON/OFF (`0`), unmapped (`1`), Auto/Manual (`2`), ECO (`3`) |
| **Input Regs (`MB04`)** | `0 .. 115` | `0x0000 .. 0x0073` | 116 regs | Real-time telemetry (states, temperatures, actuators, counters) |
| **Holding Regs (`MB03`)** | `0 .. 328` | `0x0000 .. 0x0148` | 329 regs | Pages `0x0000` and `0x0100`. Includes **Setpoint (`8`)** and **Flags/tErA (`305`)** |
| **Holding Regs (`MB03`)** | `1024 .. 1091` | `0x0400 .. 0x0443` | 68 regs | Combustion recipes (`1024..1071`) + **user controls (`1072..1075`)** + limits (`1089 = 230 °C`) |
| **Holding Regs (`MB03`)** | `1536 .. 1651` | `0x0600 .. 0x0673` | 116 regs | **Direct mirror of `MB04 0..115`** (`MB03[0x0600 + N] == MB04[N]`) |
| **Holding Regs (`MB03`)** | `8192 .. 8260+` | `0x2000 ..` | $\ge 69$ regs | Read all `0` up to `8260` (likely time scheduling / alarm history) |
| **Holding Regs (`MB03`)** | `12288 .. 12350+` | `0x3000 ..` | $\ge 63$ regs | System metadata/IDs (`0x3000..0x3007` with data; the rest `0`) |
| **Holding Regs (`MB03`)** | `12544 .. 12580+` | `0x3100 ..` | $\ge 37$ regs | Reserved/empty system area (read all `0`) |
| **Holding Regs (`MB03`)** | `12800 .. 12840+` | `0x3200 ..` | $\ge 41$ regs | Reserved/empty system area (read all `0`) |
| **Holding Regs (`MB03`)** | `13056 .. 13120+` | `0x3300 ..` | $\ge 65$ regs | **Model name table in ASCII** (`0x3300..0x3327`, the rest `0`) |

### Decoding Page `0x3300` (ASCII Strings, Big-Endian)

| Addresses (Hex) | Decoded Text | Notes |
| :--- | :--- |
| `0x3300 .. 0x3307` | `"     REDPOD     "` | Header / range |
| `0x3308 .. 0x330B` | `" FIRST  "` | Model 1 (**First 8 kW**) |
| `0x330C .. 0x330F` | `" REGGAE "` | Model 2 |
| `0x3310 .. 0x3313` | `" DISCO  "` | Model 3 |
| `0x3314 .. 0x3317` | `" FOLK 8 "` | Model 4 |
| `0x3318 .. 0x331B` | `"FIRST 10"` | Model 5 |
| `0x331C .. 0x331F` | `" INS 9  "` | Model 6 |
| `0x3320 .. 0x3323` | `" SLIM 8 "` | Model 7 |
| `0x3324 .. 0x3327` | `" Teste  "` | Test profile |

---

## 4. Mapped and Validated Controls (Read / Write)

| Function | Table | Address (Dec / Hex) | Read / Write FC | Values / Behaviour | Status |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **ON / OFF** | Coil | `0` (`0x0000`) | `0x01` / `0x05` | `0` (`0x0000`) = OFF, `1` (`0xFF00`) = ON | **Validated** |
| **Auxiliary coil** | Coil | `1` (`0x0001`) | `0x01` / `0x05` | Read as `0`. Ruled out *Crono* (`Cro`); likely alarm reset (`Lib`), `CAPE`/`limp` or a reserved/Hydro bit | To be mapped |
| **Auto / Manual Mode** | Coil | `2` (`0x0002`) | `0x01` / `0x05` | `0` = Manual (`Manu`), `1` = Automatic (`Auto`) | **Mapped** |
| **ECO Mode** | Coil | `3` (`0x0003`) | `0x01` / `0x05` | `0` = OFF, `1` = ON *(only acts with `Coil 2 = 1`)* | **Mapped** |
| **Temperature Setpoint** | `MB03` | `8` (`0x0008`) | `0x03` / `0x10` | `5`..`40` (scale `1 °C`/unit) | **Mapped** |
| **External Thermostat (`tErA`)** | `MB03` | `305` (`0x0131`) | `0x03` / `0x10` | **Bitfield (bit 2 = `0x0004`)**: `0x5020` (`20512`) = OFF, `0x5024` (`20516`) = ON. **Use `bitmask: 0x0004`** to preserve the remaining bits | **Mapped** |
| **Power (PL)** | `MB03` | `1072` (`0x0430`) | `0x03` / `0x10` | `1`..`5` (`PL1`..`PL5`). Stepwise transition ($\sim 30$ s) | **Validated** |
| **Main Fan** | `MB03` | `1073` (`0x0431`) | `0x03` / `0x10` | `1`..`5` (manual), `6` = **Auto** | **Validated** |
| **Fans 2 / 3** | `MB03` | `1074`, `1075` (`0x0432`, `0x0433`) | `0x03` / `0x10` | Read as `6`. No effect on the *First 8 kW* (ducting exclusive to the *Indie 9 kW*) | Observed |

---

## 5. Mapped Telemetry (`MB04` — Input Registers, FC `0x04`)

*(All of these registers can also be read mirrored via `MB03` at address `0x0600 + Reg`.)*

| Reg (Dec) | Hex | Type | Scale / Formula | Meaning | Observations / Confirmed values |
| :---: | :---: | :---: | :---: | :--- | :--- |
| `15` | `0x000F` | `U_WORD` | `val * 1` °C | **Flue Gas Temperature** | E.g. `89`–`100` °C at PL1; alarm `A04` $> 230$ °C |
| `16` | `0x0010` | `U_WORD` | `val * 0.5` °C | **Room Temperature (PTC Probe)** | `39` = 19.5 °C; `114` = 57.0 °C; `19` = 9.5 °C (ice / likely internal minimum) |
| `17` | `0x0011` | `S_WORD` | — | **Auxiliary probe not installed** | Read as `0xFFE2` (`-30` in `int16`), not used on the *First 8 kW* |
| `18` | `0x0012` | `U_WORD` | Enum | **Sub-state** | `0` = Idle, `9` = Shutdown, `16` = PL1, `17` = PL2, `18` = PL3, `19` = PL4, `20` = PL5 *(PL3–PL5 by progression from confirmed PL1/PL2; redundant with the active power in Reg 46)* |
| `19` | `0x0013` | `U_WORD` | Enum | **Main State** | `1` = Standby, `2` = Ignition, `3` = Working, `4` = Shutdown |
| `23` | `0x0017` | `U_WORD` | Bitfield | **Flags / Active Icons** | **Bit 2 (`0x0004`) = `tErA` active** (thermometer icon); also reflects a level-change request (`0x0011 -> 0x0211`) |
| `26` | `0x001A` | `U_WORD` | `val * 0.1` s | **Auger ON** | `0` during shutdown; `14` (1.4 s) at PL1; `19` (1.9 s) at PL2 |
| `27` | `0x001B` | `U_WORD` | `val * 0.1` s | **Auger OFF** | `66` (6.6 s) at PL1; `61` (6.1 s) at PL2 (ON+OFF period = `8.0 s`) |
| `28` | `0x001C` | `U_WORD` | `U_WORD` | **Combustion parameter** | `120` at PL1 $\to$ `125` at PL2 |
| `29`, `30` | `0x001D`, `0x001E` | `U_WORD` | `val * 1` RPM | **Flue Gas Extractor (Target)** | `1200` RPM at PL1; `1275` RPM at PL2 |
| `33` | `0x0021` | `U_WORD` | `U_WORD` | **Air Fan (Output)** | Observed range `600`..`1000` (`600` at PL1, `700` at PL2) |
| `35`, `36` | `0x0023`, `0x0024` | `U_WORD` | `U_WORD` | **Auxiliary ventilation outputs** | `600` at PL1 $\to$ `650` at PL2 |
| `38` | `0x0026` | `U_WORD` | `val * 1` RPM | **Flue Gas Extractor (Actual)** | `0` in Standby; $\sim 1200$ at PL1; $\sim 1288$ at PL2 |
| `43` | `0x002B` | `U_WORD` | `val * 1` s | **Time counter** | Increments 1/s while running |
| `46`, `48` | `0x002E`, `0x0030` | `U_WORD` | `1..5` | **Active Power** | Follows the effective level (`1` at PL1, `2` at PL2) |
| `55` | `0x0037` | `S_WORD` | — | **Auxiliary probe not installed** | Read as `0xFFE2` (`-30` in `int16`) |
| `112` | `0x0070` | `U_WORD` | `0..59` | **Seconds counter** | Rolls over every 60 s |
| `113` | `0x0071` | `U_WORD` | `val * 1` min | **Minutes counter** | Increments on `Reg 112` rollover |
| `114` | `0x0072` | `U_WORD` | `val * 1` s | **Accumulated seconds counter** | Increments 1/s in parallel with `Reg 43` |

---

## 6. Operating Logic, Hardware and Alarms (First 8 kW Manual)

### Operating Modes
* **Manual Mode (`Coil 2 = 0`):** runs at the chosen fixed power (`PL1` to `PL5`, `MB03 Reg 1072`).
* **Automatic Mode (`Coil 2 = 1`, `Coil 3 = 0`):** runs at maximum power until the room probe reaches **Setpoint + 1 °C**, then drops to minimum power (`PL1`, $\sim 3$ kW / $0.68$ kg/h) without extinguishing the flame.
* **ECO Mode (`Coil 2 = 1`, `Coil 3 = 1`):** only acts in Automatic mode. On reaching **Setpoint + 1 °C**, it drops to `PL1` for a timed interval and then **turns the stove off**; after the minimum stop time, it re-ignites at maximum power when the temperature falls. *(Note: many cycles per day accelerate wear on the ignition element — factory warranty limited to 1000 ignitions.)*
* **External Thermostat `tErA` (`MB03 Reg 305`, bit 2):** enables the **dry-contact** input (centre pair of connector `J32`). **Keep it `OFF` (`0x5020`)** when there is no physical thermostat connected to `J32`, otherwise the open circuit makes the board permanently assume the temperature has been reached.

### Start-up, Shutdown and Maintenance Cycles
* **Ignition (`ENC`):** peripheral check (10 s) $\to$ Pre-start 1 (120 s) $\to$ Pre-start 2 (60 s) $\to$ Start until flue gas $> 35$ °C $\to$ *Fire ON* (200 s) $\to$ `PL3` (30 s) $\to$ selected level. Total time limit: `900 s`.
* **Shutdown (`APA`):** when `0` is written to `Coil 0`, the coil goes to `0` immediately, but the extractor stays active for **`480 s`** or until the flue gas drops to **`64 °C`** (`MB04 Reg 19 = 4`, `Reg 18 = 9`). Shutdown complete when `Reg 19 == 1` and `Reg 38 == 0`.
* **Maintenance Warning:** the spanner/wrench icon lights up at **`2100 hours`** of service (warning only; does not prevent operation).

### Alarm List (Manual Section 13)
*(All alarms cause shutdown. Physical reset: ON/OFF button for 10 s until a beep and `Lib` is shown.)*

| Code | Description | Limit / Condition |
| :---: | :--- | :--- |
| `A01` | Ignition failure | Maximum time `900 s` |
| `A02` | Flame out / out of pellets | Flue gas temperature $< 40$–$45$ °C |
| `A03` | Excess temperature in the pellet hopper | $110$ °C |
| `A04` | Excess flue gas temperature | $> 230$ °C (`MB03 Reg 1089 = 230`) |
| `A05` | Pressure switch alarm | Lack of draught / door open / extractor fault for `120 s` |
| `A07` | Door open | Open for `120 s` |
| `A08` | Flue gas extractor error | Connection / encoder fault |
| `A09` | Flue gas sensor error | Connection fault |
| `A10` | Ignition element error | Connection fault |
| `A11` | Auger motor error | Connection fault |
| `A15` | Pellet level alarm | Sensor not applicable on the *First 8 kW* |

---

## 7. Technical Notes and Modbus Safety Rules

* **Do not write to the combustion recipe (`MB03 1024..1071`):** registers `1054..1063` contain the auger ON time pairs for `PL1..PL5` (`14, 19, 24, 29, 34` in tenths of a second) and `1068..1069` contain the total period (`80` = `8.0 s`).
* **Mandatory in ESPHome:**
  * Set `use_write_multiple: true` on every `select`, `number` and `switch` on `holding` that writes to `MB03` (the board rejects `FC 0x06` with exception `0x01`).
  * Keep `command_throttle: 100ms` (or higher) on the `modbus_controller`.
  * Never write plain integer values to `MB03 Reg 305` without preserving the existing bits (`0x5020`).
* **Open points (optional, for the future):**
  * Confirm the exact function of `Coil 1` (e.g. test whether it clears an active alarm if one occurs).
  * Map the address of the active alarm code (probably in `MB04` or `0x2000`) if a fault occurs.

---

## 8. Final ESPHome Architecture (`solzaima-salamandra-v5.yaml`)

The final configuration, using the **native API** on a **Wemos D1 Mini**, includes:

* **Communication & Hardware:** Software UART (`GPIO12` TX / `GPIO14` RX, `19200 8N1`), `logger:` free on the USB port and `status_led` on `GPIO2` (`inverted: true`).
* **3-Mode Operating Selector (`Modo de Operação` + `Alternar Modo` button):**
  1. **`Manual`:** disables both thermostats (without turning the stove off) and gives free control over `Ligar / Desligar`, `Potência (PL1–PL5)` and `Ventoinha (1–5 / Auto)`.
  2. **`Salamandra (Auto)`:** enables the **`Termostato Salamandra (Auto)`** (`climate: platform: template`), using the PTC probe (`MB04 Reg 16`), the native setpoint (`MB03 Reg 8`, `5–40 °C`), `Coil 2` (`Auto`) and **`Comfort`** / **`Eco`** presets (`Coil 3`).
  3. **`Sensor HA`:** enables the **`Termostato Casa (Sensor HA)`** (`climate: platform: thermostat`), reading an external Home Assistant thermometer (`sensor.temperatura_sala`), with configurable power (`PL2–PL5`), $\pm 0.5$ °C hysteresis, minimum-cycle protections (`15 min` ON / `15 min` OFF) and **`Comfort`** preset (drops to `PL1` on reaching the target) and **`Eco`** preset (turns off via `Coil 0` on reaching the target).
* **Telemetry and Diagnostics:** Flue Gas Temperature, Room Temperature (PTC), State and Sub-state as text, Active Power, Actual and Target Extractor, Air Fan (Output), Auger ON/OFF and **Auger Rate (%)**, Combustion Parameter, Board Flags (`Reg 23`) and `tErA` state, time counters, `Em Funcionamento` / `Em Arrefecimento` binary sensors, Wi-Fi Signal, Uptime, IP, Connectivity and Restart ESP.

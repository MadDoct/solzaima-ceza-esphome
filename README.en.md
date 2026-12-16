# Solzaima / Ceza Ph2 Pellet Stove — ESPHome via Modbus RTU

[Português](README.md) · **English**

Local integration of a **Solzaima / Red Pod First 8 kW** pellet stove
(**Ceza Ph2** electronic board) into Home Assistant, through a custom
**ESP8266** board connected to the stove's rear **DB9** port and running
**ESPHome**.

> **Status:** protocol and configuration validated on a First 8 kW with a
> Ceza Ph2 board. The DB9 pinout is documented but still to be confirmed
> with a multimeter — see [`hardware/`](hardware/README.en.md).
> The port is **5 V TTL** (not RS-232, despite the DB9 connector): pins
> 2/3/5 as on a classic serial DB9 and **18 V on pin 9** — confirm with a
> multimeter before connecting.

## What's here

| Folder / file | Contents |
|---|---|
| [`docs/modbus-protocol-ceza-ph2.en.md`](docs/modbus-protocol-ceza-ph2.en.md) | Protocol compendium: supported Modbus functions, complete coil/register map, controls, telemetry, operating modes, alarms and safety rules |
| [`esphome/solzaima-salamandra.yaml`](esphome/solzaima-salamandra.yaml) | Complete ESPHome configuration (ESP8266 / Wemos D1 Mini) |
| [`esphome/secrets.example.yaml`](esphome/secrets.example.yaml) | Template for the required secrets (copy to `secrets.yaml`, never publish the real one) |
| [`hardware/README.en.md`](hardware/README.en.md) | Custom board, DB9 pinout, wiring diagram and photos |

## Protocol summary

- **Modbus RTU**, slave ID `1`, **19200 baud, 8N1**
- Supported functions: `0x01`, `0x03`, `0x04`, `0x05`, `0x0F`, `0x10`
- **The board rejects `0x06` (Write Single Register)** — always write with
  `0x10`, i.e. `use_write_multiple: true` in ESPHome
- Coils: `0` = ON/OFF, `2` = Auto/Manual, `3` = ECO (`1` not yet mapped)
- Setpoint: holding register `8` (5–40 °C); power PL1–PL5: `1072`;
  fan: `1073` (1–5, `6` = Auto)
- Telemetry in input registers `0..115` (temperatures, state, extractor,
  auger, counters…)

Details, scales and validated values in the
[protocol compendium](docs/modbus-protocol-ceza-ph2.en.md).

## ESPHome features

- Three selectable operating modes, with **two distinct `climate` entities**
  plus manual mode:

  | Mode | `climate` entity | Temperature sensor | Who decides |
  |---|---|---|---|
  | **Manual** | — (no thermostat) | — | The user: on/off, PL1–PL5 power and fan directly |
  | **Salamandra (Auto)** | `Termostato Salamandra (Auto)` (template) | The stove's own PTC probe | The Ceza board (native Auto/ECO mode, stove setpoint, Comfort/ECO presets) |
  | **Sensor HA** | `Termostato Casa (Sensor HA)` (thermostat) | External thermometer provided by Home Assistant | ESPHome, running the stove in Manual: ±0.5 °C hysteresis, Comfort preset drops to PL1 at target, Eco preset turns off (with a 15 min re-ignition lockout) |
- Telemetry: flue gas and room temperature, state/sub-state as text,
  active power, extractor (target and actual), fan, auger times and rate,
  board flags and counters
- Diagnostics: Wi-Fi signal, uptime, IP, status LED, restart button

## Installation

1. Copy `esphome/secrets.example.yaml` to `esphome/secrets.yaml` and fill in
   your values (Wi-Fi, API key, fallback AP password).
2. In `solzaima-salamandra.yaml`, replace the `entity_id` of the
   `temp_externa_ha` sensor with your Home Assistant temperature sensor
   (only used in **Sensor HA** mode).
3. Check the UART pins for your board: the configuration uses a software UART
   on **GPIO12 (TX, D6)** and **GPIO14 (RX, D5)**, leaving UART0 free for logs.
4. Compile and install with ESPHome (Home Assistant dashboard or CLI:
   `esphome run esphome/solzaima-salamandra.yaml`).
5. Add the device in Home Assistant through the ESPHome integration.

## Safety warnings

- **Do not write to the combustion recipe** (holding registers `1024..1071`):
  it contains the auger times and the feed period.
- Register `305` (external thermostat `tErA`) is a bitfield: always write
  with `bitmask: 0x0004` to preserve the remaining bits, and keep it off
  if there is no physical thermostat connected to J32.
- ECO mode turns the stove off and re-ignites it in cycles; many ignitions
  per day accelerate wear on the ignition element.
- This is an unofficial integration, obtained by reverse engineering. Use at
  your own risk; the board and the stove keep their own protections and
  alarms, which must not be bypassed.

## To do

- [ ] Confirm the DB9 pinout with a multimeter (9 = 18 V, 5 = GND, 3 → D5, 2 → D6)
- [ ] Confirm the function of coil `1`
- [ ] Map the active alarm code register

## Licence

[MIT](LICENSE)

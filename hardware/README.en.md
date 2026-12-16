# Hardware — custom ESP8266 board + DB9 port

[Português](README.md) · **English**

The connection to the stove is made through a custom board with an **ESP8266**
(Wemos D1 Mini, `board: d1_mini` in the ESPHome configuration), connected to
the **DB9 port on the back** of the stove (Ceza Ph2 board).

## The stove's DB9 port

- The connector is physically a **DB9**. The signal pins **2 (RX), 3 (TX)
  and 5 (GND) match the classic serial pins** of a DB9; the manufacturer
  repurposed **pin 9** (normally Ring Indicator) to supply **18 V**.
  What is not RS-232 is the levels: 5 V TTL (see below).
  **Confirm the pinout with a multimeter before connecting** (see the
  warning in the table).
- The signals are **5 V TTL** — **not RS-232**, so an RS-232 level converter
  such as a MAX3232 is not needed (and must not be used).
- **There is no 5 V ↔ 3.3 V level adaptation**: the connection is direct,
  because the ESP8266 pins tolerate the stove's 5 V TTL (validated in
  continuous operation in this installation).

### Pinout (male DB9 plug on the custom board)

| DB9 pin | Signal | Connects to |
|---:|---|---|
| **9** | **18 V** (power) | DC-DC converter input (→ 5 V) |
| **5** | GND | Common GND |
| **3** | Stove TX (5 V TTL) | **D5 / GPIO14** (ESP RX) |
| **2** | Stove RX (5 V TTL) | **D6 / GPIO12** (ESP TX) |

> ⚠️ Pinout **almost certainly correct, but still to be confirmed with a
> multimeter**. Before replicating, confirm in particular the **18 V on
> pin 9** relative to GND (pin 5): connecting 18 V to a signal pin can
> damage the ESP8266 and/or the stove board.

![Male DB9 plug — pinout](images/db9-male-pinout.en.png)

![Wiring diagram](images/wiring-diagram.en.png)

## Why Modbus uses a software UART (D5/D6)

On the Wemos D1 Mini, the hardware UART0 TX is connected to the **CH340**
USB-to-serial converter, which prevented communication with the stove over
that port. The solution was to use a **software UART** on other pins,
leaving UART0 free for the `logger:` (USB):

| Signal | ESP8266 pin | Notes |
|---|---|---|
| TX (ESP → stove) | GPIO12 (D6) | 19200 baud, 8N1 |
| RX (stove → ESP) | GPIO14 (D5) | `rx_buffer_size: 256` |
| Status LED | GPIO2 (D4) | On-board LED, `inverted: true` |
| Logger / USB | UART0 | Free, no conflict with Modbus |

## The custom board

Built on perfboard: DB9 connector at one end, Wemos D1 Mini plugged into
female headers and a small DC-DC converter module next to the DB9. The
TX/RX connections are made with wire on the back of the board.

**Power:** the DB9 itself supplies **18 V**, which the DC-DC converter
module steps down to **5 V** to power the Wemos D1 Mini — the board needs
no external power supply and no USB to operate.

| Assembled | Front (without Wemos) | Back (wiring) |
|---|---|---|
| ![Assembled board](images/placa-montada.jpg) | ![Front of the board](images/placa-frente.jpg) | ![Back of the board](images/placa-verso.jpg) |

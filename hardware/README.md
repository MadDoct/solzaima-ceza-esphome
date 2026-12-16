# Hardware — placa personalizada ESP8266 + porta DB9

A ligação à salamandra é feita por uma placa personalizada com um **ESP8266**
(Wemos D1 Mini, `board: d1_mini` na configuração ESPHome), ligada à porta
**DB9 na parte de trás** da salamandra (placa Ceza Ph2).

## A porta DB9 da salamandra

- O conector é fisicamente uma **DB9**, mas é apenas o formato que deu jeito
  ao fabricante: **o pinout não é standard** (não segue a norma RS-232).
- Os sinais são **TTL de 5 V** — **não é RS-232**, por isso não é preciso
  (nem se deve usar) um conversor de nível RS-232 tipo MAX3232.
- Como o ESP8266 trabalha a 3,3 V, a adaptação de nível entre os 5 V da
  salamandra e os 3,3 V do ESP faz parte da placa personalizada.
  *(Detalhe da adaptação — divisor resistivo, level shifter, etc. — por
  documentar a partir da placa real.)*

## Porque é que o Modbus usa software UART (D5/D6)

No Wemos D1 Mini, o TX da UART0 por hardware está ligado ao conversor
USB-série **CH340**, o que impedia a comunicação com a salamandra por essa
porta. A solução foi usar uma **software UART** noutros pinos, deixando a
UART0 livre para o `logger:` (USB):

| Sinal | Pino ESP8266 | Notas |
|---|---|---|
| TX (ESP → salamandra) | GPIO12 (D6) | 19200 baud, 8N1 |
| RX (salamandra → ESP) | GPIO14 (D5) | `rx_buffer_size: 256` |
| LED de estado | GPIO2 (D4) | LED integrado, `inverted: true` |
| Logger / USB | UART0 | Livre, sem conflito com o Modbus |

## Por documentar

Ainda falta registar aqui, a partir da placa real:

- [ ] Pinout da DB9 da salamandra (quais os pinos de TX, RX e GND, e se há
      algum pino de alimentação)
- [ ] Esquema da placa personalizada (adaptação de nível 5 V ↔ 3,3 V,
      alimentação, regulador, proteções)
- [ ] Como a placa é alimentada (fonte externa, USB, ou a partir da salamandra)
- [ ] Fotos da placa e da ligação à DB9
- [ ] Ficheiros da PCB (KiCad/Gerber), se forem para publicar

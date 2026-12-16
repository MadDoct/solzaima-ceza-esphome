# Hardware — placa personalizada ESP8266 + porta DB9

A ligação à salamandra é feita por uma placa personalizada com um **ESP8266**
(Wemos D1 Mini, `board: d1_mini` na configuração ESPHome), ligada à porta
**DB9 na parte de trás** da salamandra (placa Ceza Ph2).

## A porta DB9 da salamandra

- O conector é fisicamente uma **DB9**, mas é apenas o formato que deu jeito
  ao fabricante: **o pinout não é standard** (não segue a norma RS-232).
- Os sinais são **TTL de 5 V** — **não é RS-232**, por isso não é preciso
  (nem se deve usar) um conversor de nível RS-232 tipo MAX3232.
- **Não há adaptação de nível 5 V ↔ 3,3 V**: a ligação é direta, porque os
  pinos do ESP8266 toleram os 5 V TTL da salamandra (validado em
  funcionamento contínuo nesta instalação).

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

## A placa personalizada

Montada em placa perfurada (*perfboard*): conector DB9 numa extremidade,
Wemos D1 Mini encaixado em headers fêmea e um pequeno módulo conversor
DC-DC junto à DB9. As ligações TX/RX são feitas com fio no verso da placa.

**Alimentação:** a própria DB9 fornece **18 V**, que o módulo conversor
DC-DC reduz para **5 V** para alimentar o Wemos D1 Mini — a placa não precisa de fonte
externa nem de USB para funcionar.

| Montada | Frente (sem Wemos) | Verso (ligações) |
|---|---|---|
| ![Placa montada](images/placa-montada.jpg) | ![Frente da placa](images/placa-frente.jpg) | ![Verso da placa](images/placa-verso.jpg) |

## Por documentar

Ainda falta registar aqui, a partir da placa real:

- [ ] Pinout da DB9 da salamandra (quais os pinos de TX, RX, GND e dos 18 V)
- [ ] Esquema da placa personalizada (ligações do conversor DC-DC e proteções)
- [ ] Ficheiros da PCB (KiCad/Gerber), se forem para publicar

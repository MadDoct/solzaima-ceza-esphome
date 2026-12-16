# Hardware — placa personalizada ESP8266 + porta DB9

A ligação à salamandra é feita por uma placa personalizada com um **ESP8266**
(Wemos D1 Mini, `board: d1_mini` na configuração ESPHome), ligada à porta
**DB9 na parte de trás** da salamandra (placa Ceza Ph2).

## A porta DB9 da salamandra

- O conector é fisicamente uma **DB9**. Os pinos de sinal **2 (RX), 3 (TX)
  e 5 (GND) coincidem com os pinos série clássicos** de uma DB9; o fabricante
  reaproveitou o **pino 9** (normalmente Ring Indicator) para fornecer
  **18 V**. O que não é RS-232 são os níveis: TTL de 5 V (ver abaixo).
  **Confirma o pinout com multímetro antes de ligar** (ver aviso na tabela).
- Os sinais são **TTL de 5 V** — **não é RS-232**, por isso não é preciso
  (nem se deve usar) um conversor de nível RS-232 tipo MAX3232.
- **Não há adaptação de nível 5 V ↔ 3,3 V**: a ligação é direta, porque os
  pinos do ESP8266 toleram os 5 V TTL da salamandra (validado em
  funcionamento contínuo nesta instalação).

### Pinout (ficha DB9 macho na placa personalizada)

| Pino DB9 | Sinal | Liga a |
|---:|---|---|
| **9** | **18 V** (alimentação) | Entrada do conversor DC-DC (→ 5 V) |
| **5** | GND | GND comum |
| **3** | TX da salamandra (TTL 5 V) | **D5 / GPIO14** (RX do ESP) |
| **2** | RX da salamandra (TTL 5 V) | **D6 / GPIO12** (TX do ESP) |

> ⚠️ Pinout **quase certo, mas ainda por confirmar com multímetro**.
> Antes de replicar, confirma sobretudo os **18 V no pino 9** em relação
> ao GND (pino 5): ligar 18 V a um pino de sinal pode danificar o ESP8266
> e/ou a placa da salamandra.

![Ficha DB9 macho — pinout](images/db9-macho-pinout.png)

![Esquema de ligação](images/esquema-ligacao.png)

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

- [ ] Confirmar o pinout da DB9 com multímetro (9 = 18 V, 5 = GND, 3 → D5, 2 → D6)
- [ ] Esquema da placa personalizada (ligações do conversor DC-DC e proteções)
- [ ] Ficheiros da PCB (KiCad/Gerber), se forem para publicar

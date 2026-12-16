# Hardware — placa personalizada ESP8266 + porta DB9

A ligação à salamandra é feita por uma placa personalizada com um **ESP8266**,
ligada à porta **DB9 na parte de trás** da salamandra (placa Ceza Ph2).
A configuração ESPHome incluída foi desenvolvida num **Wemos D1 Mini**
(`board: d1_mini`), com Modbus RTU em software UART:

| Sinal | Pino ESP8266 | Notas |
|---|---|---|
| TX (ESP → salamandra) | GPIO12 (D6) | 19200 baud, 8N1 |
| RX (salamandra → ESP) | GPIO14 (D5) | `rx_buffer_size: 256` |
| LED de estado | GPIO2 (D4) | LED integrado, `inverted: true` |
| Logger / USB | UART0 | Livre, sem conflito com o Modbus |

## Por documentar

Ainda falta registar aqui, a partir da placa real:

- [ ] Pinout da DB9 da salamandra (TX, RX, GND e eventuais pinos de alimentação)
- [ ] Níveis elétricos da porta: TTL 3,3 V / 5 V ou RS-232?
      (se for RS-232, é obrigatório um conversor de nível tipo MAX3232 —
      ligar diretamente destrói o ESP8266)
- [ ] Esquema da placa personalizada (conversor de nível, alimentação,
      regulador, proteções, isolamento se existir)
- [ ] Como a placa é alimentada (fonte externa, USB, ou a partir da salamandra)
- [ ] Fotos da placa e da ligação à DB9
- [ ] Ficheiros da PCB (KiCad/Gerber), se forem para publicar

> Até o pinout e os níveis estarem confirmados e escritos aqui, ninguém deve
> replicar a ligação só a partir deste repositório.

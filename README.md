# Salamandra Solzaima / Ceza Ph2 — ESPHome via Modbus RTU

Integração local de uma salamandra a pellets **Solzaima / Red Pod First 8 kW**
(placa eletrónica **Ceza Ph2**) no Home Assistant, através de uma placa
personalizada com **ESP8266** ligada à porta **DB9** traseira da salamandra
e a correr **ESPHome**.

> **Estado:** protocolo e configuração validados numa First 8 kW com placa
> Ceza Ph2. A documentação do hardware (pinout da DB9 e esquema da placa
> personalizada) ainda está por completar — ver [`hardware/`](hardware/README.md).
> Não ligues um ESP8266 diretamente a uma porta série sem confirmares primeiro
> os níveis de tensão e o pinout: uma porta RS-232 usa tensões que podem
> danificar o ESP8266.

## O que está aqui

| Pasta / ficheiro | Conteúdo |
|---|---|
| [`docs/protocolo-modbus-ceza-ph2.md`](docs/protocolo-modbus-ceza-ph2.md) | Compêndio do protocolo: funções Modbus suportadas, mapa completo de coils/registos, controlos, telemetria, modos de funcionamento, alarmes e regras de segurança |
| [`esphome/solzaima-salamandra.yaml`](esphome/solzaima-salamandra.yaml) | Configuração ESPHome completa (ESP8266 / Wemos D1 Mini) |
| [`esphome/secrets.example.yaml`](esphome/secrets.example.yaml) | Modelo dos segredos necessários (copiar para `secrets.yaml`, nunca publicar o real) |
| [`hardware/README.md`](hardware/README.md) | Placa personalizada e ligação DB9 — por documentar |

## Resumo do protocolo

- **Modbus RTU**, slave ID `1`, **19200 baud, 8N1**
- Funções suportadas: `0x01`, `0x03`, `0x04`, `0x05`, `0x0F`, `0x10`
- **A placa rejeita `0x06` (Write Single Register)** — escrever sempre com
  `0x10`, ou seja, `use_write_multiple: true` no ESPHome
- Coils: `0` = ON/OFF, `2` = Auto/Manual, `3` = ECO (`1` por mapear)
- Setpoint: holding register `8` (5–40 °C); potência PL1–PL5: `1072`;
  ventoinha: `1073` (1–5, `6` = Auto)
- Telemetria em input registers `0..115` (temperaturas, estado, extrator,
  sem-fim, contadores…)

Detalhes, escalas e valores validados no
[compêndio do protocolo](docs/protocolo-modbus-ceza-ph2.md).

## Funcionalidades ESPHome

- Três modos de operação selecionáveis:
  1. **Manual** — controlo direto de ligar/desligar, potência (PL1–PL5) e ventoinha
  2. **Salamandra (Auto)** — termostato nativo da placa (sonda PTC, setpoint
     da salamandra, presets Comfort/ECO)
  3. **Sensor HA** — termostato baseado num sensor de temperatura do Home
     Assistant, com histerese de ±0,5 °C, presets Comfort (reduz para PL1)
     e Eco (desliga, com bloqueio de reacendimento de 15 min)
- Telemetria: temperatura de fumos e ambiente, estado/sub-estado em texto,
  potência ativa, extrator (alvo e real), ventoinha, tempos e taxa do sem-fim,
  flags da placa e contadores
- Diagnóstico: sinal Wi-Fi, uptime, IP, LED de estado, botão de reinício

## Instalação

1. Copia `esphome/secrets.example.yaml` para `esphome/secrets.yaml` e preenche
   os teus valores (Wi-Fi, chave da API, password do AP de fallback).
2. Em `solzaima-salamandra.yaml`, troca o `entity_id` do sensor
   `temp_externa_ha` pelo teu sensor de temperatura do Home Assistant
   (só é usado no modo **Sensor HA**).
3. Confirma os pinos UART para a tua placa: a configuração usa software UART
   em **GPIO12 (TX, D6)** e **GPIO14 (RX, D5)**, deixando a UART0 livre para logs.
4. Compila e instala com o ESPHome (dashboard do Home Assistant ou CLI:
   `esphome run esphome/solzaima-salamandra.yaml`).
5. Adiciona o dispositivo no Home Assistant através da integração ESPHome.

## Avisos de segurança

- **Não escrevas na receita de combustão** (holding registers `1024..1071`):
  contém os tempos do sem-fim e o período de alimentação.
- O registo `305` (termostato externo `tErA`) é um bitfield: escreve sempre
  com `bitmask: 0x0004` para preservar os restantes bits, e mantém-no desligado
  se não houver termostato físico ligado em J32.
- O modo ECO apaga e reacende a salamandra em ciclos; muitos acendimentos
  diários aceleram o desgaste da resistência de ignição.
- Esta é uma integração não oficial, obtida por engenharia reversa. Usar por
  conta e risco; a placa e a salamandra mantêm as suas proteções e alarmes
  próprios, que não devem ser contornados.

## Por fazer

- [ ] Pinout confirmado da porta DB9 e esquema/fotos da placa personalizada
- [ ] Confirmar a função do coil `1`
- [ ] Mapear o registo do código de alarme ativo
- [ ] Registos de sub-estado adicionais (PL3–PL5, acendimento…)

## Licença

[MIT](LICENSE)

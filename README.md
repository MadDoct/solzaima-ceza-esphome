# Salamandra Solzaima / Ceza Ph2 — ESPHome via Modbus RTU

**Português** · [English](README.en.md)

Integração local de uma salamandra a pellets **Solzaima / Red Pod First 8 kW**
(placa eletrónica **Ceza Ph2**) no Home Assistant, através de uma placa
personalizada com **ESP8266** ligada à porta **DB9** traseira da salamandra
e a correr **ESPHome**.

> **Estado:** protocolo e configuração validados numa First 8 kW com placa
> Ceza Ph2. O pinout da DB9 está documentado mas ainda por confirmar com
> multímetro — ver [`hardware/`](hardware/README.md).
> A porta é **TTL de 5 V** (não é RS-232, apesar do conector DB9): pinos
> 2/3/5 como numa DB9 série clássica e **18 V no pino 9** — confirmar com
> multímetro antes de ligar.

## O que está aqui

| Pasta / ficheiro | Conteúdo |
|---|---|
| [`docs/protocolo-modbus-ceza-ph2.md`](docs/protocolo-modbus-ceza-ph2.md) | Compêndio do protocolo: funções Modbus suportadas, mapa completo de coils/registos, controlos, telemetria, modos de funcionamento, alarmes e regras de segurança |
| [`esphome/solzaima-salamandra.yaml`](esphome/solzaima-salamandra.yaml) | Configuração ESPHome completa (ESP8266 / Wemos D1 Mini) |
| [`esphome/secrets.example.yaml`](esphome/secrets.example.yaml) | Modelo dos segredos necessários (copiar para `secrets.yaml`, nunca publicar o real) |
| [`hardware/README.md`](hardware/README.md) | Placa personalizada, pinout DB9, esquema e fotografias |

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

- Três modos de operação selecionáveis, com **duas entidades `climate`**
  distintas mais o modo manual:

  | Modo | Entidade `climate` | Sensor de temperatura | Quem decide |
  |---|---|---|---|
  | **Manual** | — (sem termostato) | — | Utilizador: ligar/desligar, potência PL1–PL5 e ventoinha diretamente |
  | **Salamandra (Auto)** | `Termostato Salamandra (Auto)` (template) | Sonda PTC da própria salamandra | A placa Ceza (modo Auto/ECO nativo, setpoint da salamandra, presets Comfort/ECO) |
  | **Sensor HA** | `Termostato Casa (Sensor HA)` (thermostat) | Termómetro externo fornecido pelo Home Assistant | O ESPHome, operando a salamandra em Manual: histerese de ±0,5 °C, preset Comfort reduz para PL1 ao atingir o alvo, preset Eco desliga (com bloqueio de reacendimento de 15 min) |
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

- [ ] Confirmar o pinout da DB9 com multímetro (9 = 18 V, 5 = GND, 3 → D5, 2 → D6)
- [ ] Confirmar a função do coil `1`
- [ ] Mapear o registo do código de alarme ativo

## Licença

[MIT](LICENSE)

# Compêndio Modbus RTU — Salamandra Solzaima / Red Pod First 8 kW (Placa Ceza Ph2)

**Português** · [English](modbus-protocol-ceza-ph2.en.md)

Documentação de referência obtida por engenharia reversa, análise do manual técnico (*Mod.674-G*) e validação prática na placa **Ceza Ph2** para integração em Home Assistant via **ESPHome**.

---

## 1. Protocolo e Comunicação

| Parâmetro | Valor |
| :--- | :--- |
| **Equipamento** | Solzaima / Red Pod **First 8 kW** (3–8 kW, depósito 15 kg) |
| **Placa Eletrónica** | Ceza Ph2 |
| **Protocolo** | Modbus RTU |
| **Slave ID** | `1` (`0x01`) |
| **Configuração Série** | `19200` baud, `8N1` (8 data bits, sem paridade, 1 stop bit) |
| **Interface Hardware** | Wemos D1 Mini (`d1_mini` / ESP8266) via **Software UART**: `TX = GPIO12 (D6)`, `RX = GPIO14 (D5)`, `rx_buffer_size: 256` |
| **Porta USB / Logger** | UART0 livre para `logger:` (não conflituosa com o barramento Modbus) |
| **LED de Estado** | LED integrado em `GPIO2 (D4)` com `inverted: true` (`status_led`) |

---

## 2. Funções Modbus Suportadas

Validado via *probe* passivo/não-destrutivo (a placa valida primeiro o *Function Code* antes de validar o endereço e os dados):

| Código | Função | Estado | Notas |
| :---: | :--- | :---: | :--- |
| `0x01` | Read Coils | **Suportada** | Apenas 4 coils (`0..3`); pedir `qty > 4` a partir de `0` devolve exceção `0x02` |
| `0x02` | Read Discrete Inputs | Não suportada | Exceção `0x01` |
| `0x03` | Read Holding Registers | **Suportada** | 9 páginas ativas nos 65 536 endereços (mapeamento completo concluído) |
| `0x04` | Read Input Registers | **Suportada** | Bloco contíguo `0..115` |
| `0x05` | Write Single Coil | **Suportada** | `0xFF00` = ON, `0x0000` = OFF |
| `0x06` | Write Single Register | **Não suportada** | Exceção `0x01` — **obrigatório usar `0x10`** |
| `0x07` | Read Exception Status | Não suportada | Exceção `0x01` |
| `0x0F` | Write Multiple Coils | **Suportada** | Opera sobre a mesma tabela de coils (`0..3`) |
| `0x10` | Write Multiple Registers | **Suportada** | Usar para escrever em `MB03` (`use_write_multiple: true` no ESPHome) |
| `0x11` | Report Server ID | Não suportada | Exceção `0x01` |
| `0x17` | Read/Write Multiple Regs | Não suportada | Exceção `0x01` |

---

## 3. Mapa Completo de Blocos de Memória

O varrimento integral de páginas em `MB03` (`0x0000..0xFF00`, passo `0x0100`) confirmou exatamente **9 páginas ativas** em todo o espaço de endereçamento:

| Tabela | Endereços (Dec) | Endereços (Hex) | Tamanho | Conteúdo / Notas |
| :--- | :--- | :--- | :---: | :--- |
| **Coils (`0x01`/`0x05`)** | `0 .. 3` | `0x0000 .. 0x0003` | 4 bits | ON/OFF (`0`), não mapeado (`1`), Auto/Manual (`2`), ECO (`3`) |
| **Input Regs (`MB04`)** | `0 .. 115` | `0x0000 .. 0x0073` | 116 regs | Telemetria em tempo real (estados, temperaturas, atuadores, contadores) |
| **Holding Regs (`MB03`)** | `0 .. 328` | `0x0000 .. 0x0148` | 329 regs | Páginas `0x0000` e `0x0100`. Inclui **Setpoint (`8`)** e **Flags/tErA (`305`)** |
| **Holding Regs (`MB03`)** | `1024 .. 1091` | `0x0400 .. 0x0443` | 68 regs | Receitas de combustão (`1024..1071`) + **controlos de utilizador (`1072..1075`)** + limites (`1089 = 230 °C`) |
| **Holding Regs (`MB03`)** | `1536 .. 1651` | `0x0600 .. 0x0673` | 116 regs | **Espelho direto de `MB04 0..115`** (`MB03[0x0600 + N] == MB04[N]`) |
| **Holding Regs (`MB03`)** | `8192 .. 8260+` | `0x2000 ..` | $\ge 69$ regs | Lidos todos a `0` até `8260` (provável programação horária / histórico de alarmes) |
| **Holding Regs (`MB03`)** | `12288 .. 12350+` | `0x3000 ..` | $\ge 63$ regs | Metadados/IDs de sistema (`0x3000..0x3007` com dados; resto a `0`) |
| **Holding Regs (`MB03`)** | `12544 .. 12580+` | `0x3100 ..` | $\ge 37$ regs | Zona de sistema reservada/vazia (lidos todos a `0`) |
| **Holding Regs (`MB03`)** | `12800 .. 12840+` | `0x3200 ..` | $\ge 41$ regs | Zona de sistema reservada/vazia (lidos todos a `0`) |
| **Holding Regs (`MB03`)** | `13056 .. 13120+` | `0x3300 ..` | $\ge 65$ regs | **Tabela de nomes de modelos em ASCII** (`0x3300..0x3327`, resto a `0`) |

### Descodificação da Página `0x3300` (Strings ASCII, Big-Endian)

| Endereços (Hex) | Texto Descodificado | Notas |
| :--- | :--- | :--- |
| `0x3300 .. 0x3307` | `"     REDPOD     "` | Cabeçalho / gama |
| `0x3308 .. 0x330B` | `" FIRST  "` | Modelo 1 (**First 8 kW**) |
| `0x330C .. 0x330F` | `" REGGAE "` | Modelo 2 |
| `0x3310 .. 0x3313` | `" DISCO  "` | Modelo 3 |
| `0x3314 .. 0x3317` | `" FOLK 8 "` | Modelo 4 |
| `0x3318 .. 0x331B` | `"FIRST 10"` | Modelo 5 |
| `0x331C .. 0x331F` | `" INS 9  "` | Modelo 6 |
| `0x3320 .. 0x3323` | `" SLIM 8 "` | Modelo 7 |
| `0x3324 .. 0x3327` | `" Teste  "` | Perfil de teste |

---

## 4. Controlos Mapeados e Validados (Leitura / Escrita)

| Função | Tabela | Endereço (Dec / Hex) | FC Leitura / Escrita | Valores / Comportamento | Estado |
| :--- | :---: | :---: | :---: | :--- | :---: |
| **ON / OFF** | Coil | `0` (`0x0000`) | `0x01` / `0x05` | `0` (`0x0000`) = OFF, `1` (`0xFF00`) = ON | **Validado** |
| **Coil auxiliar** | Coil | `1` (`0x0001`) | `0x01` / `0x05` | Lido a `0`. Descartado *Crono* (`Cro`); provável reset de alarme (`Lib`), `CAPE`/`limp` ou bit reservado/Hidro | Por mapear |
| **Modo Auto / Manual** | Coil | `2` (`0x0002`) | `0x01` / `0x05` | `0` = Manual (`Manu`), `1` = Automático (`Auto`) | **Mapeado** |
| **Modo ECO** | Coil | `3` (`0x0003`) | `0x01` / `0x05` | `0` = OFF, `1` = ON *(só atua com `Coil 2 = 1`)* | **Mapeado** |
| **Setpoint Temperatura** | `MB03` | `8` (`0x0008`) | `0x03` / `0x10` | `5`..`40` (escala `1 °C`/unidade) | **Mapeado** |
| **Termostato Externo (`tErA`)** | `MB03` | `305` (`0x0131`) | `0x03` / `0x10` | **Bitfield (bit 2 = `0x0004`)**: `0x5020` (`20512`) = OFF, `0x5024` (`20516`) = ON. **Usar `bitmask: 0x0004`** para preservar os restantes bits | **Mapeado** |
| **Potência (PL)** | `MB03` | `1072` (`0x0430`) | `0x03` / `0x10` | `1`..`5` (`PL1`..`PL5`). Transição por degraus ($\sim 30$ s) | **Validado** |
| **Ventoinha Principal** | `MB03` | `1073` (`0x0431`) | `0x03` / `0x10` | `1`..`5` (manual), `6` = **Auto** | **Validado** |
| **Ventoinhas 2 / 3** | `MB03` | `1074`, `1075` (`0x0432`, `0x0433`) | `0x03` / `0x10` | Lidos a `6`. Sem efeito na *First 8 kW* (canalização exclusiva da *Indie 9 kW*) | Observado |

---

## 5. Telemetria Mapeada (`MB04` — Input Registers, FC `0x04`)

*(Todos estes registos são também legíveis em espelho via `MB03` no endereço `0x0600 + Reg`.)*

| Reg (Dec) | Hex | Tipo | Escala / Fórmula | Significado | Observações / Valores confirmados |
| :---: | :---: | :---: | :---: | :--- | :--- |
| `15` | `0x000F` | `U_WORD` | `val * 1` °C | **Temperatura de Fumos** | Ex.: `89`–`100` °C em PL1; alarme `A04` $> 230$ °C |
| `16` | `0x0010` | `U_WORD` | `val * 0.5` °C | **Temperatura Ambiente (Sonda PTC)** | `39` = 19,5 °C; `114` = 57,0 °C; `19` = 9,5 °C (gelo / provável mínimo interno) |
| `17` | `0x0011` | `S_WORD` | — | **Sonda auxiliar não instalada** | Lido a `0xFFE2` (`-30` em `int16`), não usada na *First 8 kW* |
| `18` | `0x0012` | `U_WORD` | Enum | **Sub-estado** | `0` = Repouso, `9` = Extinção, `16` = PL1, `17` = PL2, `18` = PL3, `19` = PL4, `20` = PL5 *(PL3–PL5 por progressão a partir de PL1/PL2 confirmados; redundante com a potência ativa no Reg 46)* |
| `19` | `0x0013` | `U_WORD` | Enum | **Estado Principal** | `1` = Standby, `2` = Acendimento, `3` = Trabalho, `4` = Extinção |
| `23` | `0x0017` | `U_WORD` | Bitfield | **Flags / Ícones Ativos** | **Bit 2 (`0x0004`) = `tErA` ativo** (ícone termómetro); também reflete pedido de mudança de patamar (`0x0011 -> 0x0211`) |
| `26` | `0x001A` | `U_WORD` | `val * 0.1` s | **Sem-fim ON** | `0` em extinção; `14` (1,4 s) em PL1; `19` (1,9 s) em PL2 |
| `27` | `0x001B` | `U_WORD` | `val * 0.1` s | **Sem-fim OFF** | `66` (6,6 s) em PL1; `61` (6,1 s) em PL2 (período ON+OFF = `8,0 s`) |
| `28` | `0x001C` | `U_WORD` | `U_WORD` | **Parâmetro de combustão** | `120` em PL1 $\to$ `125` em PL2 |
| `29`, `30` | `0x001D`, `0x001E` | `U_WORD` | `val * 1` RPM | **Extrator de Fumos (Alvo)** | `1200` RPM em PL1; `1275` RPM em PL2 |
| `33` | `0x0021` | `U_WORD` | `U_WORD` | **Ventoinha de Ar (Saída)** | Gama observada `600`..`1000` (`600` em PL1, `700` em PL2) |
| `35`, `36` | `0x0023`, `0x0024` | `U_WORD` | `U_WORD` | **Saídas auxiliares de ventilação** | `600` em PL1 $\to$ `650` em PL2 |
| `38` | `0x0026` | `U_WORD` | `val * 1` RPM | **Extrator de Fumos (Real)** | `0` em Standby; $\sim 1200$ em PL1; $\sim 1288$ em PL2 |
| `43` | `0x002B` | `U_WORD` | `val * 1` s | **Contador de tempo** | Incrementa 1/s em funcionamento |
| `46`, `48` | `0x002E`, `0x0030` | `U_WORD` | `1..5` | **Potência Ativa** | Acompanha o degrau efetivo (`1` em PL1, `2` em PL2) |
| `55` | `0x0037` | `S_WORD` | — | **Sonda auxiliar não instalada** | Lido a `0xFFE2` (`-30` em `int16`) |
| `112` | `0x0070` | `U_WORD` | `0..59` | **Contador de segundos** | Faz *rollover* a cada 60 s |
| `113` | `0x0071` | `U_WORD` | `val * 1` min | **Contador de minutos** | Incrementa no *rollover* do `Reg 112` |
| `114` | `0x0072` | `U_WORD` | `val * 1` s | **Contador acumulado de segundos** | Incrementa 1/s em paralelo com `Reg 43` |

---

## 6. Lógica Operacional, Hardware e Alarmes (Manual First 8 kW)

### Modos de Funcionamento
* **Modo Manual (`Coil 2 = 0`):** funciona na potência fixa escolhida (`PL1` a `PL5`, `MB03 Reg 1072`).
* **Modo Automático (`Coil 2 = 1`, `Coil 3 = 0`):** trabalha na potência máxima até a sonda ambiente atingir **Setpoint + 1 °C**, reduzindo depois para a potência mínima (`PL1`, $\sim 3$ kW / $0{,}68$ kg/h) sem apagar a chama.
* **Modo ECO (`Coil 2 = 1`, `Coil 3 = 1`):** só atua em modo Automático. Ao atingir **Setpoint + 1 °C**, baixa para `PL1` durante um intervalo temporizado e depois **desliga a salamandra**; após o tempo mínimo de paragem, volta a acender em potência máxima quando a temperatura baixar. *(Nota: muitos ciclos diários aceleram o desgaste da resistência de ignição — garantia de fábrica limitada a 1000 acendimentos.)*
* **Termostato Externo `tErA` (`MB03 Reg 305`, bit 2):** ativa a entrada de **contacto seco** (par central do conector `J32`). **Manter `OFF` (`0x5020`)** quando não existir termostato físico ligado em `J32`, caso contrário o circuito aberto faz a placa assumir permanentemente temperatura atingida.

### Ciclos de Arranque, Paragem e Manutenção
* **Acendimento (`ENC`):** verificação periféricos (10 s) $\to$ Pré-arranque 1 (120 s) $\to$ Pré-arranque 2 (60 s) $\to$ Arranque até fumos $> 35$ °C $\to$ *Fire ON* (200 s) $\to$ `PL3` (30 s) $\to$ patamar selecionado. Tempo limite total: `900 s`.
* **Paragem (`APA`):** ao escrever `0` em `Coil 0`, o coil passa imediatamente a `0`, mas o extrator permanece ativo durante **`480 s`** ou até os fumos baixarem para **`64 °C`** (`MB04 Reg 19 = 4`, `Reg 18 = 9`). Paragem concluída quando `Reg 19 == 1` e `Reg 38 == 0`.
* **Aviso de Manutenção:** o ícone de chave inglesa acende às **`2100 horas`** de serviço (apenas aviso; não impede o funcionamento).

### Lista de Alarmes (Manual Secção 13)
*(Todos os alarmes originam shutdown. Reset físico: botão ON/OFF durante 10 s até sinal sonoro e indicação `Lib`.)*

| Código | Descrição | Limite / Condição |
| :---: | :--- | :--- |
| `A01` | Falha na ignição | Tempo máximo `900 s` |
| `A02` | Chama apagada / falta de pellets | Temperatura fumos $< 40$–$45$ °C |
| `A03` | Excesso de temperatura na cuba de pellets | $110$ °C |
| `A04` | Excesso de temperatura de fumos | $> 230$ °C (`MB03 Reg 1089 = 230`) |
| `A05` | Alarme pressostato | Falta de depressão / porta aberta / avaria extrator durante `120 s` |
| `A07` | Porta aberta | Aberta durante `120 s` |
| `A08` | Erro no extrator de fumos | Falha na ligação / encoder |
| `A09` | Erro no sensor de fumos | Falha na ligação |
| `A10` | Erro na resistência de ignição | Falha na ligação |
| `A11` | Erro motor do sem-fim | Falha na ligação |
| `A15` | Alarme nível de pellets | Sensor não aplicável na *First 8 kW* |

---

## 7. Notas Técnicas e Regras de Segurança Modbus

* **Não escrever na receita de combustão (`MB03 1024..1071`):** os registos `1054..1063` contêm os pares de tempo ON do sem-fim para `PL1..PL5` (`14, 19, 24, 29, 34` em décimas de segundo) e `1068..1069` contêm o período total (`80` = `8,0 s`).
* **Obrigatório no ESPHome:**
  * Definir `use_write_multiple: true` em todos os `select`, `number` e `switch` em `holding` que escrevam em `MB03` (a placa rejeita `FC 0x06` com exceção `0x01`).
  * Manter `command_throttle: 100ms` (ou superior) no `modbus_controller`.
  * Nunca escrever valores inteiros diretos em `MB03 Reg 305` sem preservar os bits existentes (`0x5020`).
* **Pontos em aberto (opcionais para futuro):**
  * Confirmar função exata do `Coil 1` (ex.: testar se limpa alarme ativo caso ocorra um).
  * Mapear o endereço do código de alarme ativo (provavelmente em `MB04` ou `0x2000`) caso surja alguma falha.

---

## 8. Arquitetura ESPHome Final (`solzaima-salamandra-v5.yaml`)

A configuração final em **API nativa** para **Wemos D1 Mini** integra:

* **Comunicação & Hardware:** Software UART (`GPIO12` TX / `GPIO14` RX, `19200 8N1`), `logger:` livre na porta USB e `status_led` em `GPIO2` (`inverted: true`).
* **Seletor de 3 Modos de Operação (`Modo de Operação` + botão `Alternar Modo`):**
  1. **`Manual`:** desativa ambos os termóstatos (sem desligar a salamandra) e dá controlo livre sobre `Ligar / Desligar`, `Potência (PL1–PL5)` e `Ventoinha (1–5 / Auto)`.
  2. **`Salamandra (Auto)`:** ativa o **`Termostato Salamandra (Auto)`** (`climate: platform: template`), usando a sonda PTC (`MB04 Reg 16`), o setpoint nativo (`MB03 Reg 8`, `5–40 °C`), `Coil 2` (`Auto`) e presets **`Comfort`** / **`Eco`** (`Coil 3`).
  3. **`Sensor HA`:** ativa o **`Termostato Casa (Sensor HA)`** (`climate: platform: thermostat`), lendo um termómetro externo do Home Assistant (`sensor.temperatura_sala`), com potência configurável (`PL2–PL5`), histerese de $\pm 0{,}5$ °C, proteções de ciclo mínimo (`15 min` ON / `15 min` OFF) e presets **`Comfort`** (reduz para `PL1` ao atingir o alvo) e **`Eco`** (desliga via `Coil 0` ao atingir o alvo).
* **Telemetria e Diagnóstico:** Temperatura de Fumos, Temperatura Ambiente (PTC), Estado e Sub-estado em texto, Potência Ativa, Extrator Real e Alvo, Ventoinha Ar (Saída), Sem-fim ON/OFF e **Taxa Sem-fim (%)**, Parâmetro de Combustão, Flags Placa (`Reg 23`) e estado de `tErA`, Contadores de tempo, binários `Em Funcionamento` / `Em Arrefecimento`, Sinal Wi-Fi, Uptime, IP, Conectividade e Reiniciar ESP.
# Portfolio Tecnico

Este portfolio foi preparado como uma camada publica e sanitizada. Os projetos aqui descritos nao sao copias brutas de ambientes de trabalho. Eles sao cases tecnicos com dados ficticios, nomes genericos e documentacao voltada para recrutadores e revisores tecnicos.

Este material nao contem dados reais de clientes, credenciais, endpoints privados, logs operacionais, placas, seriais, chips ou arquivos de producao. Exemplos, saidas, metricas e identificadores foram removidos, substituidos ou generalizados.

## Linha profissional

Meu diferencial e conectar hardware, firmware, dados, sistemas e suporte tecnico. Os cases priorizam diagnostico, integracao, validacao e automacao, sem exagerar senioridade e sem expor dados reais.

## Cases publicos preparados

### 1. Python / Automacao / Telemetria

[`python-telemetry-support-automation`](https://github.com/guilherme-lacerda-tech/python-telemetry-support-automation)

Mostra:

- Pipeline Python com dados ficticios.
- Organizacao de eventos sinteticos de telemetria.
- Exemplo de triagem tecnica para suporte N2/N3.
- Estrutura para APIs, JSON, CSV, SQLite e relatorios.

### 2. Dados / SQL / Power BI

[`iot-operations-data-dashboard`](https://github.com/guilherme-lacerda-tech/iot-operations-data-dashboard)

Mostra:

- Modelo de dados ficticio para operacao IoT.
- Consultas SQL para indicadores e fila de atencao.
- Planejamento de dashboard Power BI sem arquivo PBIX real.
- Dados sinteticos documentados em `data/sample/`.

### 3. Firmware / CAN / J1939

[`can-reader-j1939-bench-firmware`](https://github.com/guilherme-lacerda-tech/can-reader-j1939-bench-firmware)

Mostra:

- Simulacao de rede J1939/FMS em bancada.
- Leitura CAN com MCP2515.
- Saida RS232 em formato legado de 8 campos.
- Comandos de teste, status e diagnostico.
- Compilacao validada com `arduino-cli`.
- Validacao fisica de bancada ainda pendente.

### 4. ESP32 / IoT / Bancada

[`esp32-can-rfid-sim7070-lab`](https://github.com/guilherme-lacerda-tech/esp32-can-rfid-sim7070-lab)

Mostra:

- Validacao modular de CAN via MCP2515.
- Leitura RFID RDM6300.
- Teste integrado CAN + RFID.
- Comunicacao AT com SIM7070G.
- Scanner I2C para perifericos de bancada.
- Compilacao validada com `arduino-cli`.
- Validacao fisica de bancada ainda pendente.

### 5. KiCad / Prototipagem

[`kicad-can-id-devkit-prototype`](https://github.com/guilherme-lacerda-tech/kicad-can-id-devkit-prototype)

Mostra:

- Arquitetura generica de devkit CAN + identificacao.
- BOM generica para estudo.
- Checklist de bancada.
- Notas de DRC/ERC como processo de validacao.
- Case documental, nao liberado para fabricacao.
- Validacao fisica ainda pendente.

## Regras de publicacao

- Nao publicar repositorios originais.
- Nao publicar historico Git antigo.
- Nao publicar dados reais, logs, bancos, planilhas, endpoints, tokens, seriais, placas ou chips.
- Usar placeholders quando for necessario representar informacao sensivel.
- Validar cada repositorio com auditoria antes de commit ou push.

# Portfolio Tecnico

Este portfolio foi preparado como uma camada publica e sanitizada. Os projetos aqui descritos nao sao copias brutas de ambientes de trabalho. Eles sao cases tecnicos com dados ficticios, nomes genericos e documentacao voltada para recrutadores e revisores tecnicos.

Este material nao contem dados reais de clientes, credenciais, endpoints privados, logs operacionais, placas, seriais, chips ou arquivos de producao. Exemplos, saidas, metricas e identificadores foram removidos, substituidos ou mantidos como placeholders.

## Linha profissional

Meu diferencial e conectar hardware, firmware, dados, sistemas e suporte tecnico. Os cases priorizam diagnostico, integracao, validacao e automacao, sem exagerar senioridade e sem expor dados reais.

## Cases preparados nesta etapa

### 1. `can-reader-j1939-bench-firmware`

Firmware e documentacao de bancada para CAN/J1939/RS232.

Mostra:

- Simulacao de rede J1939/FMS em bancada.
- Leitura CAN com MCP2515.
- Saida RS232 em formato legado de 8 campos.
- Comandos de teste, status e diagnostico.
- Documentacao tecnica de validacao.

### 2. `esp32-can-rfid-sim7070-lab`

Testes modulares com ESP32 para hardware de IoT e telemetria.

Mostra:

- Validacao de CAN via MCP2515.
- Leitura RFID RDM6300.
- Teste integrado CAN + RFID.
- Comunicacao AT com SIM7070G.
- Scanner I2C para perifericos de bancada.

## Cases planejados

### `python-telemetry-support-automation`

Automacoes em Python para suporte tecnico, telemetria, APIs, relatorios e analise operacional. Deve ser preparado com sanitizacao pesada.

### `iot-operations-data-dashboard`

Modelo de dados e dashboards com SQL/Power BI usando somente dados sinteticos.

### `kicad-can-id-devkit-prototype`

Case de prototipagem KiCad, BOM, DRC/ERC e documentacao tecnica. Deve ser apresentado como estudo tecnico, nao como projeto liberado para fabricacao.

## Regras de publicacao

- Nao publicar repositorios originais.
- Nao publicar historico Git antigo.
- Nao publicar dados reais, logs, bancos, planilhas, endpoints, tokens, seriais, placas ou chips.
- Usar placeholders quando for necessario representar informacao sensivel.
- Validar cada repositorio com auditoria antes de commit ou push.

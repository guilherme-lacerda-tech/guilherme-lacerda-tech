# Catálogo Técnico do Portfólio

Este documento resume os 15 projetos autorais principais. O objetivo é ajudar recrutadores e tech leads a navegar além dos pins, sem duplicar todo o README.

## Projetos

| Name | Category | What it demonstrates | Main stack | Status | CI | Hardware validation | Link |
| --- | --- | --- | --- | --- | --- | --- | --- |
| support-operations-intelligence-platform | Backend & Automation | Plataforma de operações com regras, filas, incidentes, jobs e auditoria | Python, FastAPI, SQLAlchemy, SQLite/PostgreSQL | Flagship | CI + CodeQL | Not applicable | [repo](https://github.com/guilherme-lacerda-tech/support-operations-intelligence-platform) |
| operations-automation-platform | Backend & Automation | Backend em camadas com automação, RBAC, auditoria, concorrência, migrações e persistência relacional | Python, FastAPI, PostgreSQL, SQLAlchemy, Alembic | Flagship | CI + CodeQL | Not applicable | [repo](https://github.com/guilherme-lacerda-tech/operations-automation-platform) |
| resumable-api-batch-extractor | Integration & Data | Extração resiliente de API paginada com checkpoints e saída idempotente | Python, httpx, SQLite, NDJSON | Flagship | CI + CodeQL | Not applicable | [repo](https://github.com/guilherme-lacerda-tech/resumable-api-batch-extractor) |
| linux-python-service-operations-lab | Infrastructure / Linux / DevOps | Operação de serviço Python em Linux com systemd, usuário dedicado, logs, health checks e Bash seguro | Python, FastAPI, Bash, systemd, ShellCheck | Strong | CI + ShellCheck + CodeQL | Not applicable | [repo](https://github.com/guilherme-lacerda-tech/linux-python-service-operations-lab) |
| usb-serial-driver-diagnostics-lab | Diagnostics & Tooling | Diagnóstico Windows USB/serial com VID/PID, COM, timeout e relatórios | Python, pyserial, Windows/PnP, JSON/HTML | Flagship | CI + CodeQL | Ready; physical validation pending | [repo](https://github.com/guilherme-lacerda-tech/usb-serial-driver-diagnostics-lab) |
| cellular-gnss-tracker-lab | IoT & Embedded | Rastreador celular/GNSS com state machine, resiliência e logs sintéticos | ESP32 concepts, AT commands, GNSS, Python | Flagship | CI + Firmware + CodeQL | Ready; physical validation pending | [repo](https://github.com/guilherme-lacerda-tech/cellular-gnss-tracker-lab) |
| can-j1939-firmware-sniffer-lab | IoT & Embedded | Sniffer CAN/J1939 com firmware skeleton, parser, filtros e export | ESP32, MCP2515, CAN/J1939, Python | Flagship | CI + Firmware + CodeQL | Ready; physical validation pending | [repo](https://github.com/guilherme-lacerda-tech/can-j1939-firmware-sniffer-lab) |
| flask-operations-dashboard-lab | Backend & Automation | Dashboard operacional com SLA, filas e endpoints JSON | Python, Flask, SQLite, JavaScript | Strong | CI + CodeQL | Not applicable | [repo](https://github.com/guilherme-lacerda-tech/flask-operations-dashboard-lab) |
| api-integration-playground | Integration & Data | Cliente/API mock com auth refresh, retry, timeout e paginação | Python, REST, mock API, PyTest | Strong | CI + CodeQL | Not applicable | [repo](https://github.com/guilherme-lacerda-tech/api-integration-playground) |
| data-etl-automation-lab | Integration & Data | ETL sintético com validação, deduplicação, manifest e persistência | Python, SQLAlchemy, CSV/JSON, SQLite/PostgreSQL | Strong | CI + CodeQL | Not applicable | [repo](https://github.com/guilherme-lacerda-tech/data-etl-automation-lab) |
| iot-serial-diagnostics-tool | Diagnostics & Tooling | Diagnóstico serial genérico com inventário, health checks e evidência | Python, pyserial optional, JSON | Supporting | CI + CodeQL | Software/simulation only | [repo](https://github.com/guilherme-lacerda-tech/iot-serial-diagnostics-tool) |
| j1939-can-bench-reader | IoT & Embedded | Parser compacto de CAN ID/J1939, PDU1/PDU2 e PGN | Python, CAN/J1939, Arduino demo | Supporting | CI + CodeQL | Software/simulation only | [repo](https://github.com/guilherme-lacerda-tech/j1939-can-bench-reader) |
| esp32-iot-integration-lab | IoT & Embedded | Fundação genérica ESP32 para módulos, logs sintéticos e docs de bancada | ESP32, Arduino, Python | Supporting | CI + CodeQL | Software/simulation only | [repo](https://github.com/guilherme-lacerda-tech/esp32-iot-integration-lab) |
| ai-log-triage-lab | Applied AI | Baseline determinístico para triagem de logs sintéticos, sem LLM por enquanto | Python, classificação, métricas | Supporting | CI + CodeQL | Not applicable | [repo](https://github.com/guilherme-lacerda-tech/ai-log-triage-lab) |
| python-support-automation-simulator | Backend & Automation | Simulador de fila de suporte com regras, SQLite e histórico | Python, SQLAlchemy, SQLite | Supporting | CI + CodeQL | Not applicable | [repo](https://github.com/guilherme-lacerda-tech/python-support-automation-simulator) |

## Matriz de Competências

Escala: `Strong`, `Medium`, `Not focus`.

| Projeto | Python | Backend | Automation | API | Data | Desktop | Windows | Linux/DevOps | IoT | Firmware | CAN/J1939 | GNSS/Cellular | R&D | AI |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| support-operations-intelligence-platform | Strong | Strong | Strong | Strong | Medium | Not focus | Not focus | Medium | Not focus | Not focus | Not focus | Not focus | Medium | Not focus |
| operations-automation-platform | Strong | Strong | Strong | Strong | Medium | Not focus | Not focus | Medium | Not focus | Not focus | Not focus | Not focus | Medium | Not focus |
| resumable-api-batch-extractor | Strong | Medium | Strong | Strong | Strong | Not focus | Not focus | Medium | Not focus | Not focus | Not focus | Not focus | Medium | Not focus |
| linux-python-service-operations-lab | Strong | Medium | Strong | Medium | Not focus | Not focus | Not focus | Strong | Not focus | Not focus | Not focus | Not focus | Medium | Not focus |
| usb-serial-driver-diagnostics-lab | Strong | Not focus | Medium | Not focus | Medium | Not focus | Strong | Medium | Medium | Not focus | Not focus | Not focus | Strong | Not focus |
| cellular-gnss-tracker-lab | Strong | Not focus | Medium | Not focus | Medium | Not focus | Not focus | Medium | Strong | Strong | Not focus | Strong | Strong | Not focus |
| can-j1939-firmware-sniffer-lab | Strong | Not focus | Medium | Not focus | Medium | Not focus | Not focus | Medium | Strong | Strong | Strong | Not focus | Strong | Not focus |
| flask-operations-dashboard-lab | Strong | Medium | Medium | Medium | Medium | Not focus | Not focus | Medium | Not focus | Not focus | Not focus | Not focus | Medium | Not focus |
| api-integration-playground | Strong | Medium | Medium | Strong | Medium | Not focus | Not focus | Medium | Not focus | Not focus | Not focus | Not focus | Medium | Not focus |
| data-etl-automation-lab | Strong | Medium | Strong | Not focus | Strong | Not focus | Not focus | Medium | Not focus | Not focus | Not focus | Not focus | Medium | Not focus |
| iot-serial-diagnostics-tool | Strong | Not focus | Medium | Not focus | Medium | Not focus | Medium | Medium | Medium | Not focus | Not focus | Not focus | Medium | Not focus |
| j1939-can-bench-reader | Medium | Not focus | Not focus | Not focus | Medium | Not focus | Not focus | Not focus | Medium | Medium | Strong | Not focus | Medium | Not focus |
| esp32-iot-integration-lab | Medium | Not focus | Not focus | Not focus | Medium | Not focus | Not focus | Not focus | Strong | Medium | Medium | Medium | Medium | Not focus |
| ai-log-triage-lab | Strong | Not focus | Medium | Not focus | Medium | Not focus | Not focus | Not focus | Not focus | Not focus | Not focus | Not focus | Medium | Medium |
| python-support-automation-simulator | Strong | Medium | Strong | Not focus | Medium | Not focus | Not focus | Not focus | Not focus | Not focus | Not focus | Not focus | Medium | Not focus |

## Leitura Rápida

- Identidade principal: Python, automation, backend, systems integration e operação Linux.
- Diferenciais: Windows diagnostics, IoT, embedded, cellular/GNSS, CAN/J1939 e R&D.
- PostgreSQL 16.15, Docker Compose, Alembic, RBAC, audit trail, readiness/metrics e concorrência validados no `operations-automation-platform`.
- Regra de segurança do portfólio: todos os dados públicos são sintéticos; não há código corporativo, endpoints internos, identificadores reais, logs privados ou documentação interna.


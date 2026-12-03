<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="arni@plant-floor:~$ whoami. Industrial engineer | IT/OT integration | project manager. Path: PLC, SCADA, MES, ERP, cloud.">
</picture>

### `$ cat about.txt`

```text
10+ years in chemical, GMP pharma and automated intralogistics plants,
mostly as project manager and integrator of control systems with MES/WCS/WMS.
Now doing a Master's in Computer Engineering and building my own software:
a restaurant ERP on the Microsoft Store and a batch plant simulated end to end.
```

### `$ ls ~/projects`

<!-- projects:start -->
| Project | What it does | Stack |
|---|---|---|
| **NyuERP** *(private)* | Modular management app for restaurants and food workshops, on the Microsoft Store. First module: receipts and invoices read with on-device OCR and AI, review, archiving, dashboards and VAT. | Python · FastAPI · SQLite · llama.cpp · React · TypeScript |
| **NyuPlant** *(private)* | Simulated small batch chemical plant with every layer of a real one, from distributed control to ERP, on free software only. Each layer is a separate process behind OPC UA, MQTT, BatchML and B2MML. | Python |
| [**PanelDiario**](https://github.com/arni91/PanelDiario) | Windows desktop widget: weather and alerts, calendar, local events, markets, electricity and fuel prices, air quality, sports (incl. F1 and MotoGP) and news from 66 sources in one panel. | Python · pywebview · HTML · CSS · JavaScript |
| **SimTimeInd** *(private)* | 2D simulator of a conveyor line fed by operator stations, with timeline scrubbing and production KPIs | Python · Tkinter |
<!-- projects:end -->

Some projects are private: code available on request where possible.

Tests, type checking and CI on every project built in my standard workflow.

### `$ cat stack.yml`

```yaml
ot:
  - control system architecture and design (PLC, SCADA, DCS)
  - integration with MES, WCS and WMS
  - GMP validation (URS, FAT/SAT, IQ/OQ)
  - ISA-88 / ISA-95, OPC UA, Modbus TCP, MQTT
it_and_management:
  - industrial project management (electrical & control, HVAC, process utilities)
  - 10+ years in chemical, pharma and automated intralogistics plants
dev:
  - Python (FastAPI, pytest, mypy, ruff)
  - SQL (SQLite, PostgreSQL)
  - React + TypeScript
  - Git, GitHub Actions, spec-driven development with AI agents
learning:
  - AWS, Docker, Linux, Kubernetes basics
```

### `$ ./plant-map --isa95`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/purdue-dark.svg">
  <img src="assets/purdue-light.svg" width="100%" alt="Purdue / ISA-95 levels. L0 physical process: 10+ years in chemical, pharma and automated intralogistics plants. L1 basic control: PLC and DCS architecture and design. L2 supervisory control: SCADA architecture and design. L3 manufacturing operations: integration with MES, WCS and WMS; ISA-88. L4 business planning and logistics: Python, SQL, React + TypeScript. Links: Modbus TCP, OPC UA and MQTT, ISA-95. Across levels: industrial project management and GMP validation.">
</picture>

### `$ ./contact.sh`

- LinkedIn: [linkedin.com/in/arnaumari](https://www.linkedin.com/in/arnaumari/)
- Courses and exercises (Ironhack web development bootcamp, AI-assisted development with Spec-Driven Development): [arni91-curso-dev](https://github.com/arni91-curso-dev)

# SANJAYA

**Divya-drishti for India's grid** — Team RAMTEK, Central India Hackathon 4.0 (CIH 2026-27).

SANJAYA is an edge-AI system that watches both the network traffic and the physical behaviour of a power or water plant's control system (OT network). It flags cyber-physical attacks, explains each alert in Hindi, Marathi or English, and drafts the CERT-In incident report. The operator always makes the final decision: SANJAYA is passive and never sends anything to the plant.

## Layers

| Layer | Module | What it does |
|---|---|---|
| Field | PLC, sensors, HMI | The plant (demo: OpenPLC + pump + tank rig) |
| Edge | DRISHTI (Raspberry Pi 5) | Read-only mirror tap, Modbus/DNP3 parsing, features and process tags |
| Detection | NETRA, PRANA, Rule sentinel | Network anomaly model, physics forecaster, write allow-list |
| Fusion | DHARMA | One 0–100 cyber-physical score |
| Explain | VANI + ATT&CK-ICS mapper | Top factors, MITRE ATT&CK for ICS tag, multilingual alert text (offline LLM) |
| Front end | KURUKSHETRA | Plant map, alert queue, alert detail, evaluation panel, CERT-In draft |
| Ops | Monitoring & security | Prometheus/Grafana, hash-chained audit log, edge heartbeat |

## Docs

- `docs/architecture/index.html` — playable architecture diagram (open in a browser; Normal / Attack / Training / Monitoring scenarios, plus Eraser drawing guide).
- `docs/SANJAYA_Whats_New_vs_IntelliGuard.pdf` — verdict, gap analysis, what changed from IntelliGuard AI, impact, budget and roadmap.

## Datasets (planned)

- HAI (HIL-based Augmented ICS) — https://github.com/icsdataset/hai
- Edge-IIoTset — IEEE DataPort / Kaggle
- Captures from the team's own demo rig

## Status

Design stage. All detection metrics must be measured on held-out data before they are reported.

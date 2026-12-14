<img src="assets/brand/gandiv-logo.png" alt="Team GANDIV logo" width="120" align="right">

# SANJAYA: divya-drishti for India's grid

> An edge-AI watchman for power and water control networks. It watches the network **and** the physics, explains every alert in Hindi, Marathi or English, and drafts the CERT-In report. A human always decides.

Team **GANDIV** · Central India Hackathon 4.0 (CIH 2026-27) · AI & Cognitive Systems track

**[▶ Open the live architecture](https://harshpersonalagarwal-hackathon.github.io/SANJAYA/)** · [Layered overview](https://harshpersonalagarwal-hackathon.github.io/SANJAYA/overview.html) · [Handbook (PDF)](docs/handbook.pdf) · [CIH deck (PDF)](docs/cih-deck.pdf) · [Gap analysis (PDF)](docs/gap-analysis.pdf)

---

## The problem

Power stations, substations and water plants are run by controllers (PLCs) that talk Modbus, a protocol with no login. Anyone on that network can send "pump ON" or fake a sensor reading, and the operator's screen still looks normal.

- CERT-In handled **29.44 lakh** cyber incidents in 2025 (20.41 lakh in 2024).
- Around **2 lakh** attack attempts hit India's power sector in 8 to 10 days during Operation Sindoor (May 2025).
- The CEA Cyber Security in Power Sector Regulations, 2026 require continuous monitoring; CERT-In requires incident reports within 6 hours.
- Imported OT-security suites start above **₹1 crore**, out of reach for state DISCOMs and small water plants.

## What SANJAYA does

1. **DRISHTI (edge node):** a Raspberry Pi 5 on a switch mirror port receives a read-only copy of plant traffic, decodes Modbus and builds 1-second features plus process tags.
2. **Three detectors:** a rule sentinel (write allow-list), **NETRA** (Isolation Forest + autoencoder on traffic) and **PRANA** (LSTM that predicts sensor values; a big gap means the process is lying).
3. **DHARMA fusion:** one cyber-physical score from 0 to 100.
4. **VANI explainer:** SHAP / tag deviation, MITRE ATT&CK for ICS mapping, and a small offline LLM that writes a two-line alert. It only words the alert; it never decides.
5. **KURUKSHETRA dashboard:** plant map, alert queue, evaluation panel and a one-click CERT-In report draft for the CISO.

## Design principles

- Passive by design: SANJAYA never sends anything to the plant.
- Detectors decide; the LLM only explains.
- Data stays on site, including the language model.
- Only measured numbers are shown. Lab results are labelled as lab results.

## Planned tech stack

Raspberry Pi 5 · OpenPLC · Scapy / pyshark · scikit-learn · PyTorch · ONNX Runtime · SHAP · Ollama · Redis Streams · TimescaleDB · PostgreSQL · FastAPI + WebSocket · Streamlit / React · Prometheus + Grafana

Datasets: [HAI](https://github.com/icsdataset/hai) (power-generation testbed), Edge-IIoTset (IIoT traffic incl. Modbus), and captures from our own demo rig.

## Business model

Per-site edge kit (about ₹25,000 to ₹40,000) plus an annual subscription (planning assumption ₹3 to 5 lakh per site), enterprise licences for state utilities, and a compliance add-on. Funding path: STBIF incubation, Startup India Seed Fund, C3iHub (IIT Kanpur), iDEX.

## Repository layout

| Path | What it is |
|---|---|
| `index.html` | Live architecture (GitHub Pages home page). Press Play to watch data, an attack, training or monitoring flow through the system |
| `overview.html` | Layered overview with the Eraser drawing guide |
| `docs/handbook.pdf` | Beginner-to-tech project handbook |
| `docs/cih-deck.pdf` | CIH 4.0 submission deck |
| `docs/gap-analysis.pdf` | What changed from the earlier IntelliGuard idea, and why |
| `docs/eraser-diagram.txt` | Diagram-as-code to paste into Eraser |

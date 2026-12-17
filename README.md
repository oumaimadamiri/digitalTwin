<div align="center">

# ⚙️ Industrial Digital Twin — Steam Turbine-Alternator Unit

**Real-time monitoring and control platform combining a thermodynamic physics model with AI-based anomaly detection**

![Python](https://img.shields.io/badge/Python-0D1117?style=for-the-badge&logo=python&logoColor=00F0FF)
![FastAPI](https://img.shields.io/badge/FastAPI-0D1117?style=for-the-badge&logo=fastapi&logoColor=00F0FF)
![WebSocket](https://img.shields.io/badge/WebSocket-0D1117?style=for-the-badge&logo=socketdotio&logoColor=00F0FF)
![Redis](https://img.shields.io/badge/Redis-0D1117?style=for-the-badge&logo=redis&logoColor=00F0FF)
![SQLite](https://img.shields.io/badge/SQLite-0D1117?style=for-the-badge&logo=sqlite&logoColor=00F0FF)
![Dash](https://img.shields.io/badge/Dash-0D1117?style=for-the-badge&logo=plotly&logoColor=00F0FF)
![Docker](https://img.shields.io/badge/Docker_Compose-0D1117?style=for-the-badge&logo=docker&logoColor=00F0FF)

</div>

> [!NOTE]
> Built during my MSc research internship at **OCP Group — Research Center ManufacturiX** (Feb – Jun 2026).
> **The source code is confidential.** This repository documents the architecture, my contributions and the results. **All values shown are simulated**, and no site or process details are disclosed.

---

## 🎬 Demo

<p align="center">
  <img src="./docs/demo.gif" alt="Demo: live synoptic, load-loss scenario with emergency trip, AI module" width="95%" />
</p>

<p align="center">
  <sub><b>1.</b> Live process synoptic · <b>2.</b> “Sudden load loss” scenario → emergency trip · <b>3.</b> AI module (anomaly score, forecast, RUL)</sub>
</p>

---

## 🎯 The problem

A steam turbine-alternator unit supplies power to downstream processes. Its performance drifts slowly (efficiency loss, abnormal operating points), and these drifts are hard to spot from raw sensor values alone.

**Goal:** build a digital twin that runs alongside the unit, compares measured behaviour with physics-based expected behaviour, flags degradation early, and lets operators test abnormal situations safely.

---

## ✨ Features

| Module | What it does |
|:--|:--|
| **Dashboard** | Live animated synoptic of the steam path, turbine (HP / LP stages), gearbox, alternator and grid, with system-state KPIs |
| **Simulation** | Sandbox mode to drive valves, excitation and lubrication, and to trigger perturbation scenarios (step and ramp) without touching the live view |
| **Control** | AUTO / MANUAL operation, step-by-step start-up sequence, PID regulators, AVR (voltage / cos φ), interlocks and 20+ automatic protections, emergency stop |
| **Analysis** | Period KPIs, time-series trends, descriptive statistics, detailed data log, CSV export |
| **AI module** | Autoencoder anomaly score, LSTM short-horizon forecast, remaining-useful-life (RUL) estimate |
| **Journal** | Time-stamped operator and automation audit trail (ISA-95 traceability), CSV export |
| **Settings** | Configurable alarm thresholds, operator identification, audit-log export |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A[Operating data<br/><i>simulated stream</i>] --> B[FastAPI backend]
    B --> C[Physics model<br/>IAPWS-IF97]
    B --> D[AI modules<br/>Autoencoder · LSTM · RUL]
    C --> E[(Redis cache)]
    D --> E
    B --> F[(SQLite history)]
    E -- WebSocket --> G[Dash UI<br/>+ SVG synoptic]
```

| Layer | Role |
|:--|:--|
| **FastAPI + WebSocket** | Ingests data and pushes live updates to the UI |
| **Physics model** | Thermodynamic model based on the IAPWS-IF97 steam tables, with hybrid calibration (Ridge regression, public UCI CCPP dataset) |
| **AI modules** | Autoencoder for anomaly detection · LSTM for short-horizon forecasting · RUL model for degradation <!-- TODO: confirm which model (XGBoost?) computes the RUL --> |
| **Redis / SQLite** | Low-latency cache for live values / persistent history |
| **Dash** | Real-time UI and process synoptic (ISA-101 display guidelines) |
| **Docker Compose** | Whole stack starts with a single command |

---

## 🖥️ Screenshots

<p align="center">
  <a href="./docs/synoptic.png"><img src="./docs/synoptic.png" alt="Live process synoptic" width="95%" /></a><br/>
  <sub><b>Live process synoptic</b> — steam path, turbine, gearbox, alternator and grid (ISA-101 style)</sub>
</p>

<table>
<tr>
<td align="center" width="50%">
<a href="./docs/ai-module.png"><img src="./docs/ai-module.png" alt="AI module" /></a><br/>
<sub><b>AI module</b> — anomaly score, LSTM forecast, remaining useful life</sub>
</td>
<td align="center" width="50%">
<a href="./docs/control.png"><img src="./docs/control.png" alt="Control and start-up sequence" /></a><br/>
<sub><b>Control</b> — start-up sequence, PID regulators, AVR, protections</sub>
</td>
</tr>
<tr>
<td align="center" width="50%">
<a href="./docs/analysis.png"><img src="./docs/analysis.png" alt="Analysis view" /></a><br/>
<sub><b>Analysis</b> — trends, descriptive statistics, data log</sub>
</td>
<td align="center" width="50%">
<a href="./docs/journal.png"><img src="./docs/journal.png" alt="Operator journal" /></a><br/>
<sub><b>Journal</b> — time-stamped audit trail (ISA-95 traceability)</sub>
</td>
</tr>
</table>

<p align="center"><sub>Click any image to see it full size.</sub></p>

---

## 👩‍💻 My contributions

- Built the **FastAPI backend** with **WebSocket** streaming and **Redis** caching for real-time updates
- Implemented and **debugged the physics model**: traced a false `DEGRADED` alarm to a mismatch between thermodynamic and isentropic efficiency, and recalibrated the high-pressure stage parameters
- Integrated the **AI modules** (autoencoder, LSTM, RUL model) into the processing pipeline
- Designed the **SVG process synoptic** following ISA-101 guidelines (fixed viewBox alignment and CSS-animation / SVG-transform conflicts)
- Built the **control layer**: start-up sequence, regulators, protections and perturbation scenarios
- Packaged the full stack with **Docker Compose** for one-command launch
- Wrote the technical documentation and presented the results to the supervising team

---

## 📌 Key results

- ✅ Working **end-to-end prototype**: data → physics model + AI → live UI
- ✅ Eliminated a **false degradation alarm** caused by an efficiency-model mismatch
- ✅ **Live UI** updated in real time over WebSocket
- ✅ **One-command deployment** of the whole platform (Docker Compose)

---

## 🚧 Limitations & next steps

This is a **prototype** developed during a fixed-length internship.

- The physics model and AI modules run on reference machine parameters and simulated operating data. **Their outputs demonstrate the pipeline; they are not validated plant performance figures.**
- **Next step:** calibrate the physics model on measured parameters from the unit, retrain the AI modules on real operating data, and validate them against real operating periods.
- The architecture itself (real-time pipeline, physics + AI coupling, control and journal layers) does not depend on the dataset and can be reused as is.

---

## 🧰 Tech stack

`Python` · `FastAPI` · `WebSocket` · `Redis` · `SQLite` · `Dash / Plotly` · `scikit-learn` · `XGBoost` · `TensorFlow/Keras` <!-- TODO: keep only the libraries you actually used --> · `Docker Compose` · `IAPWS-IF97`

---

<div align="center">

**Want to know more?** I'm happy to walk through the architecture and design choices in an interview.

<a href="https://www.linkedin.com/in/oumaima-damiri"><img src="https://img.shields.io/badge/LinkedIn-0D1117?style=for-the-badge&logo=linkedin&logoColor=0A66C2" /></a>
<a href="https://github.com/oumaimadamiri"><img src="https://img.shields.io/badge/GitHub-0D1117?style=for-the-badge&logo=github&logoColor=00F0FF" /></a>

<sub>Oumaima Damiri · MSc Intelligent Systems Engineering (Software Engineering)</sub>

</div>

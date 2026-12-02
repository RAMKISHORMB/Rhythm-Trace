<div align="center">

<img src="docs/assets/trace-banner.png" alt="RHYTHM TRACE smartwatch ECG concept banner" width="100%">

# RHYTHM — TRACE

### Trust-Routed Artefact-Classified ECG

**MOTION-AWARE SIGNAL ANALYSIS · BEAT-LEVEL TRUST · EVIDENCE TRACEABILITY**

[![Python](https://img.shields.io/badge/Python-Backend-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-Frontend-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-UI-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Research Prototype](https://img.shields.io/badge/Status-Research%20Prototype-orange?style=flat-square)](#research-status-and-limitations)

*A research-oriented ECG analysis prototype exploring how signal artefacts, signal trust, conservative processing decisions, and reviewable event evidence can be brought together in one workflow.*

</div>

---

## Overview

TRACE explores a trust-routed approach to ECG analysis. Instead of treating every waveform segment as equally reliable, the prototype classifies experimental artefact scenarios, assigns a transparent signal-trust state, and routes event candidates with supporting evidence for review.

The project currently has **two distinct data paths**:

1. **Recorded ECG replay** — prerecorded MIT-BIH Arrhythmia Database Record 100 is streamed through a WebSocket at 250 Hz. Beat markers are reference dataset annotations, not model-generated predictions. Motion/IMU measurements are unavailable for this recording.
2. **Experimental motion/artefact analysis** — four-second ECG windows are analysed with corresponding simulated IMU windows. A LightGBM artefact classifier and experimental signal-processing/trust policies are used to explore scenario behaviour.

These paths are intentionally distinguished: the recorded replay is not a live wearable feed, and the simulated IMU path is not a physical smartwatch sensor connection.

## What TRACE explores

- **ECG replay:** frame-based streaming of prerecorded MIT-BIH Record 100 data.
- **Artefact classification:** experimental LightGBM classification using ECG and simulated IMU-derived features.
- **Signal-trust policy:** transparent `HIGH`, `REVIEW`, and `UNRELIABLE` states with human-readable reasons.
- **Conservative processing:** preserve original ECG when trust is high; treat cleaning as an experimental candidate requiring review; abstain from reconstruction for unreliable windows.
- **Event evidence routing:** route transient event candidates according to artefact labels, quality flags, motion/compensation evidence, and missing-evidence conditions.
- **Review traceability:** structured audit entries and SQLite-backed event-review history, with JSON/CSV evidence export.
- **Interactive frontend:** waveform visualisation, artefact/scenario review, trust explanations, and event evidence.

## System architecture

<p align="center">
  <img src="docs/assets/trace-architecture.svg" alt="TRACE system architecture" width="100%">
</p>

### Two data paths, one review-oriented workflow

| Path | Input | Processing | Important boundary |
|---|---|---|---|
| Recorded replay | MIT-BIH Record 100 ECG + reference annotations | FastAPI WebSocket frames | No IMU is available; not live monitoring |
| Experimental scenario analysis | Four-second ECG + simulated IMU window | Feature extraction, LightGBM classification, trust and processing policies | Simulated motion inputs; experimental, not clinically validated |

## Trust and decision policy

The trust engine is a transparent heuristic policy, **not a calibrated signal-quality index** and not a probability of medical safety.

| Trust state | Prototype interpretation | Audit-policy behaviour |
|---|---|---|
| `HIGH` | No injected artefact is predicted and the policy does not detect a strong flatline condition | Preserve original recorded ECG |
| `REVIEW` | Signal requires additional review | Preserve original, abstain, or create a baseline-wander cleaning candidate for review |
| `UNRELIABLE` | Severe artefact/dropout evidence or strong flatline indication | Abstain; no reconstructed waveform is authorised |

Implementation details:
- The classifier probability threshold is used as an uncertainty flag; low probability cannot upgrade trust.
- A high fraction of nearly identical adjacent samples can force the state to `UNRELIABLE`.
- The policy score is categorical (`1.0`, `0.5`, `0.0`) and descriptive only.
- The event router treats missing evidence conservatively and marks routed outputs as unconfirmed candidates requiring review.
- The current collection-level `route_events()` function applies the same supplied evidence to each event in that call; it is not independent per-event evidence routing.

<p align="center">
  <img src="docs/assets/trace-workflow.svg" alt="TRACE analysis and review workflow" width="100%">
</p>

## Technology

| Layer | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite |
| Visualisation | uPlot and project-specific ECG/event components |
| Backend API | Python, FastAPI, WebSocket |
| Classification | LightGBM, scikit-learn-compatible model interface, joblib |
| Signal analysis | NumPy and project-specific ECG feature, quality, artefact and motion-analysis modules |
| Data and audit | PhysioNet MIT-BIH data, simulated IMU scenarios, SQLite |
| Evidence output | JSON and CSV export |

## Repository layout

```text
RHYTHM---TRACE/
├── backend/
│   ├── app/              # FastAPI routes and analysis engines
│   ├── data/             # Local research data and audit storage
│   ├── models/           # Experimental artefact classifier bundle
│   └── scripts/          # Training, preparation, diagnostics and evaluation
├── frontend/
│   ├── src/
│   │   ├── components/   # ECG, artefact and event-review UI
│   │   └── services/     # Backend API clients
│   └── public/
├── docs/
│   └── assets/           # README banner and architecture diagrams
└── README.md
```

> Local datasets and trained model files may not be present in a fresh clone. Use the project’s setup/data preparation instructions and verify the `/health` endpoint before running workflows that depend on those assets.

## Running locally

The exact environment and data requirements depend on the local project setup. A typical development workflow is:

### Backend

```cmd
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

The API root is `http://127.0.0.1:8000`; interactive API documentation is available at `http://127.0.0.1:8000/docs`.

### Frontend

Open a second Command Prompt:

```cmd
cd frontend
npm install
npm run dev
```

Use the local URL printed by Vite. The frontend expects the backend to be available according to the API service configuration.

**Note:** These are standard development commands, not a guarantee that all optional datasets/model assets are included. Check the repository's requirements files and local configuration if a command differs in your checkout.

## Research status and limitations

TRACE is an engineering/research prototype. It is **not a clinically validated medical device** and must not be used for diagnosis, treatment, patient monitoring, or emergency decisions.

- The recorded ECG replay uses prerecorded MIT-BIH data, not a live patient or wearable stream.
- MIT-BIH Record 100 in this replay has no corresponding physical IMU measurements.
- Motion inputs used in experimental scenario analysis are simulated.
- The artefact classifier, thresholds, trust policy, and compensation/cleaning experiments are research-stage components and require broader independent validation.
- The trust score is a categorical policy score, not a calibrated confidence or safety probability.
- Event outputs are unconfirmed review candidates, not diagnoses.
- The smartwatch in the banner is a **concept illustration**. The current implementation does not establish a physical smartwatch integration or live wrist-based ECG acquisition.

## Design principle

**When signal quality is uncertain, preserve evidence, explain the uncertainty, and abstain rather than silently presenting a reconstructed waveform as ground truth.**

---

<div align="center">

**RHYTHM — TRACE**  
*Research prototype for trust-aware ECG signal analysis and review.*

</div>

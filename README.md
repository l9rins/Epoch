# 🏀 Epoch Engine

![Epoch Engine Banner](https://capsule-render.vercel.app/api?type=waving&color=0:0B0F17,100:F97316&height=300&section=header&text=Epoch%20Engine&fontSize=70&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Experimental%20NBA%20Predictive%20Analytics%20%C2%B7%20Causal%20ML%20%C2%B7%20Live%20Signals&descAlignY=53&descSize=19)

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB.svg?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-WebSockets-009688.svg?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![XGBoost](https://img.shields.io/badge/scikit--learn_+_XGBoost-ensemble-F7931E.svg?logo=scikitlearn&logoColor=white)](https://xgboost.ai/)
[![React](https://img.shields.io/badge/React-18_+_Vite-61DAFB.svg?logo=react&logoColor=black)](https://vitejs.dev/)
[![Status](https://img.shields.io/badge/Status-Experimental-F97316.svg)](#-project-status)

**[Report Bug](https://github.com/l9rins/Epoch/issues) • [Roadmap](docs/ROADMAP.md) • [Retired Systems](graveyard.md)**

</div>

---

## 🚀 Overview

**Epoch Engine** is an experimental, event-driven analytics system for NBA basketball. It ingests league data, models fatigue, momentum and referee effects with a causal ML pipeline, and streams win-probability and player-prop signals to a live dashboard over WebSockets.

It also includes a from-scratch **reader/writer for NBA 2K14's binary `.ROS` roster format**, reverse-engineered down to its nibble-shifted records and CRC.

> "Retire what you can't prove." The original 2K14 simulation engine was cut because its signal was never validated (see [graveyard.md](graveyard.md)).

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 📡 **Data Pipeline** | NBA API ingestion with a Basketball Reference fallback, health monitoring and latency tracking |
| 🧠 **Causal Intelligence** | Causal DAGs (networkx), fatigue, momentum, referee and injury models |
| 📈 **Ensemble ML** | scikit-learn + XGBoost ensemble with calibration reports (AUC, Brier score) |
| 🎯 **Player Props** | Prop-line modelling and spread/total forecasting |
| ⚡ **Live Signals** | WebSocket feeds (`/ws/game/{id}`, `/ws/signals`) with tiered, rate-limited alerts |
| 💾 **`.ROS` Binary I/O** | Read and write 2K14 roster files: offsets, nibble-shifted ODD records, CRC32 |
| 🔐 **Accounts & Billing** | JWT auth with bcrypt, Stripe subscriptions with verified webhooks |

---

## 🧪 Project Status

Epoch is a **research project, not a validated predictor.**

- The win-probability model currently trains on **synthetic** games (`data/synthetic/`). Moving training onto the **5,995 real games from 2020–2024** in `data/real/` is the next milestone.
- Signals have **not** been back-tested against real outcomes, so treat every probability as experimental.
- The graph-neural-network (`src/graph/`) and computer-vision (`src/vision/`) modules are prototypes. They need PyTorch and OpenCV, which are **not** in `requirements.txt`.

---

## 🚀 Quick Start

### Prerequisites
- Python 3.10+
- Node.js 18+

### Build & Run

```bash
# Clone the repository
git clone https://github.com/l9rins/Epoch.git
cd Epoch

# Backend
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env               # set JWT_SECRET_KEY at minimum
uvicorn src.api.main:app --reload  # http://localhost:8000

# Frontend (new terminal)
cd src/frontend
npm install
npm run dev                        # http://localhost:5173

# Tests
pytest tests/
```

---

## 📖 API Surface

| Router / Endpoint | Purpose |
|---------|-------------|
| `intelligence` | Win probability, causal and contextual model outputs |
| `props` | Player-prop projections |
| `auth` | Register, login, JWT issuance |
| `stripe` | Checkout and the signature-verified webhook |
| `public` | Unauthenticated health and summary data |
| `/ws/game/{game_id}` | Live per-game signal stream |
| `/ws/signals` | League-wide alert stream |
| `/api/pipeline/health` | Pipeline health check (used by Railway) |

---

## 🏗️ Architecture

```text
┌──────────────────────────────────────────────────────────────┐
│                         Epoch Engine                         │
├──────────────────────────────────────────────────────────────┤
│  ┌──────────────┐   ┌────────────────┐   ┌────────────────┐  │
│  │   Pipeline   │──▶│  Intelligence  │──▶│   ML Ensemble  │  │
│  │ NBA API +    │   │ causal DAGs ·  │   │ sklearn +      │  │
│  │ BBRef        │   │ fatigue ·      │   │ XGBoost ·      │  │
│  │ fallback     │   │ momentum · refs│   │ calibration    │  │
│  └──────────────┘   └────────────────┘   └───────┬────────┘  │
│                                                  ▼           │
│  ┌──────────────┐   ┌────────────────┐   ┌────────────────┐  │
│  │ Binary I/O   │   │  FastAPI + WS  │◀──│ Signal alerts  │  │
│  │ .ROS reader/ │   │ auth · Stripe ·│   │ tiered, rate-  │  │
│  │ writer · CRC │   │ props · public │   │ limited        │  │
│  └──────────────┘   └───────┬────────┘   └────────────────┘  │
│                             ▼                                │
│                  ┌─────────────────────┐                     │
│                  │ React + Vite        │                     │
│                  │ live dashboard      │                     │
│                  └─────────────────────┘                     │
└──────────────────────────────────────────────────────────────┘
```

### Key Components

| Component | Responsibility |
|-----------|----------------|
| `src/pipeline/` | Ingestion, schedules, odds, referee and fatigue seeding, health and latency monitors |
| `src/intelligence/` | Causal learner, win probability, prop model, player embeddings |
| `src/ml/` | Ensemble model, calibration (AUC and Brier score), real-data pipeline |
| `src/binary/` | `.ROS` reader/writer, offsets and CRC in `constants.py` |
| `src/api/` | FastAPI routers, WebSockets, auth, Stripe, betting journal |
| `src/frontend/` | React + Vite dashboard |

---

## 🔬 Reverse Engineering `.ROS`

NBA 2K14 stores rosters in an undocumented binary format. `src/binary/` reads and writes it directly:

- **Paired records:** each record holds two players. EVEN players use the standard layout; ODD players are **nibble-shifted** (data starts at `+0x1C7`).
- **Integrity:** the file starts with a big-endian CRC32, computed as `zlib.crc32(data[4:])`, which must be recomputed after every write or the game rejects the file.
- **Research notes:** every offset discovery and known breakage is recorded in [`docs/vault/binary.md`](docs/vault/binary.md).

---

## 🔒 Security

| Control | Where |
|---|---|
| Passwords hashed with **bcrypt** (per-user salt) | `src/api/auth.py` |
| JWTs signed HS256, decoded with a **pinned algorithm list** (blocks algorithm-confusion attacks) | `src/api/auth.py` |
| Stripe webhooks **signature-verified** before any account change | `src/api/stripe_endpoints.py` |
| Secrets loaded from environment variables; `.env` is git-ignored | `.env.example` |

---

## 🔧 Configuration

| Variable | Purpose |
|--------|---------|
| `JWT_SECRET_KEY` | Signs auth tokens (**required** in production) |
| `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_PRICE_*` | Billing |
| `GROQ_API_KEY` | LLM-generated analysis text |
| `TWITTER_BEARER_TOKEN` | Social/news signal ingestion |
| `VITE_API_URL`, `VITE_STRIPE_PUBLISHABLE_KEY` | Frontend |

---

## 🪦 Retired Systems

Good engineering includes knowing what to cut. [graveyard.md](graveyard.md) documents each retired system: what it did, why it was retired, and what replaced it. The headline case is the **headless 2K14 simulation runner** (WinAPI memory reading plus Monte Carlo batches). It was removed because it locked the project to Windows and its predictions were never validated against real games.

---

## 🎓 Learning Highlights

This project demonstrates:

- **Binary format reverse engineering**: offsets, bit-level layouts and checksums in an undocumented file format
- **Causal modelling**: DAG-based features instead of pure correlation
- **Calibration over accuracy**: Brier score and reliability, not just win/loss hit rate
- **Real-time systems**: WebSocket fan-out with tiered, rate-limited alerting
- **Secure SaaS plumbing**: bcrypt, pinned-algorithm JWTs and verified payment webhooks
- **Engineering judgment**: retiring an impressive but unproven subsystem, and writing down why

---

## ⚠️ Responsible Use

Epoch is a research and portfolio project. Its outputs are **experimental and unvalidated**. They are not financial or betting advice. Sports betting may be restricted or illegal where you live.

---

<div align="center">

**Built with Python · FastAPI · XGBoost · React**

**By [l9rins](https://github.com/l9rins)**

© 2026 Mark Lorenz Barangan

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:0B0F17,100:F97316&height=120&section=footer)

</div>

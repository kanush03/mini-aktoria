# Mini Aktoria

Remote robot fleet operation with human-in-the-loop takeover, hardware abstraction, network simulation, and autonomous recovery via behavioral cloning.

**Demo video:** https://www.youtube.com/watch?v=AjvG5D1OjlI

## Overview

Mini Aktoria is a full-stack simulation of a remote robotics operations console. A single human operator monitors a mixed fleet of autonomous robots (`wheeled` and `diff-drive`). When robots get stuck on obstacles, they enter a priority **Help queue** for remote teleoperation.

Every manual takeover is logged to SQLite (`takeovers.db`) and used to train a lightweight k-Nearest Neighbors (k-NN) behavioral cloning policy. Once enabled, stuck robots try to recover using what the operator taught them—calling for a human only if the learned policy fails.

## Key Features

- **Mixed-Fleet Hardware Abstraction (`backend/adapters/`):** A single operator interface controls both `wheeled` (`{"v", "w"}`) and `diff-drive` (`{"left", "right"}`) robots. Generic drive commands are translated into each robot's native format through a unified adapter layer.
- **Simulated Network Realism & Safety Watchdog:** Toggle between `Good`, `Slow (200 ms)`, `Bad (500 ms, 10% packet loss)`, and `Down` networks. Latency and packet loss are injected server-side on both inbound commands and outbound telemetry. A `0.5 s` safety timeout automatically stops any robot if operator commands stop arriving.
- **Human-in-the-Loop Learning (`backend/learning.py`):** Logs operator steering decisions during takeovers and trains a k-NN policy directly from real demonstrations (or reproducible scripted episodes).
  - **Vertical Symmetry Normalization:** Trajectories above and below the obstacle (`y = 0`) are mirrored cleanly into a canonical frame so both sides share one policy.
  - **Clean Training Filtering:** Reverse/backup recovery steps (`v < 0`) and incomplete handbacks that never crossed past the obstacle (`wall_x`) are automatically filtered out.
- **Safe Autonomy Fallback (`12 s` Timeout):** If the learned policy does not clear the wall (`wall_x + 0.6`) within `12 s`, it drops back to `stuck` and alerts a human operator instead of stalling silently.
- **Wait-Time Help Queue & Fleet KPIs:** Stuck robots queue by longest wait time, with live tracking for takeovers, learned recoveries, interventions per robot-hour, autonomous %, operator busy %, and average wait in queue (plus `assist_failures` tracked in backend stats).
- **Structured Takeover Logging (`backend/db.py`):** Saves state-action steps, wall dimensions, robot kind, and post-handback outcomes (`success`, `failed_stuck_again`, `handed_back`, `reset`) into SQLite (`takeovers.db`).
- **Live Operator Console (`frontend/index.html`):** Real-time 20 Hz WebSocket dashboard with per-robot canvas visualizations, native command readouts, latency metrics (`avg` / `p95`), activity feed, and a learning-curve chart served from `/api/learning`.
- **Reproducible Training & Evaluation:** Includes a CLI trainer (`train.py` with `--from-db` or `--scripted`), a scripted demonstration generator (`scripted_operator.py`), and `evaluate.py` to generate offline benchmark results.

## Project Structure

```text
mini-aktoria/
├── backend/
│   ├── adapters/
│   │   ├── base.py              # Shared RobotAdapter interface
│   │   ├── wheeled.py           # Wheeled robot adapter (v, w)
│   │   └── diffdrive.py         # Differential-drive adapter (left, right)
│   ├── tests/
│   │   └── test_core.py         # Automated pytest suite
│   ├── conftest.py              # pytest configuration
│   ├── db.py                    # SQLite logging for takeover episodes
│   ├── evaluate.py              # Offline learning-curve evaluation
│   ├── export_data.py           # Export logged takeover episodes
│   ├── learning.py              # k-NN behavioral cloning policy
│   ├── model.json               # Default pre-trained policy (scripted demos)
│   ├── policy.py                # Baseline autopilot & stuck detector
│   ├── requirements.txt         # Runtime dependencies
│   ├── requirements-dev.txt     # Test / evaluation dependencies
│   ├── scripted_operator.py     # Reproducible demo generator
│   ├── server.py                # FastAPI + WebSocket simulation server
│   ├── sim.py                   # Headless simulation helpers
│   ├── sim_test.py              # Minimal headless simulation script
│   └── train.py                 # CLI training script
├── docs/
│   └── learning_results.json    # Benchmark curve data for /api/learning
├── frontend/
│   └── index.html               # Single-file live operator console
└── README.md
```

## Quick Start

**Requirements:** Python 3.11+

1. Clone the repository and enter `backend/`:
   ```bash
   git clone [https://github.com/kanush03/mini-aktoria.git](https://github.com/kanush03/mini-aktoria.git)
   cd mini-aktoria/backend
   ```

2. Create a virtual environment and install dependencies:

   **Windows (PowerShell):**
   ```powershell
   python -m venv venv
   .\venv\Scripts\activate
   pip install -r requirements.txt
   ```

   **macOS / Linux:**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```

3. Start the server:
   ```bash
   python -m uvicorn server:app
   ```

4. Open `http://localhost:8000` in your browser.
   *(If port `8000` is busy, run `python -m uvicorn server:app --port 8001` and open `http://localhost:8001`.)*

## Training & Testing

Train the default policy saved to `backend/model.json`[cite: 5]:

```bash
# Train on 30 scripted demonstrations (default)
python train.py

# Train on a custom number of scripted demonstrations
python train.py --scripted 50

# Train on your own logged takeovers from takeovers.db
python train.py --from-db
```

Run tests (after installing dev dependencies):

```bash
pip install -r requirements-dev.txt
python -m pytest
```

## API Endpoints

| Endpoint | Purpose |
| :--- | :--- |
| `GET /` | Serves the live operator console (`frontend/index.html`) |
| `GET /api/learning` | Returns offline evaluation curve data from `docs/learning_results.json` |
| `WS /ws` | 20 Hz state snapshots, operator commands, network settings, and latency pings |

## Limitations & Scope

- Runs as a 2D single-machine simulation rather than on physical robots or ROS 2.
- Models one operator controlling three robots with single-wall obstacles.
- Uses k-NN behavioral cloning intentionally for fast, data-efficient recovery from 3+ demonstrations without requiring GPU training.


Linkedin profile - www.linkedin.com/in/kanush-sachdeva-5b63a9274
Github profile - https://github.com/kanush03

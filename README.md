# Locked Vision MPI

Locked Vision MPI connects a camera to a Manufacturing Process Instruction (MPI), the step-by-step work instruction an operator follows on the factory floor. A fixed camera watches the workstation, and the backend compares what it sees with the step the Manufacturing Execution System (MES) expects. The operator's Next button stays locked until the physical work is actually correct, and every check, pass or fail, is saved as evidence.

In most factories today, step compliance is trust-based: the operator clicks Next and the system believes them. The record proves a button was pressed, not that the work was done. This prototype closes that gap:

- a step cannot advance until the camera confirms the right part is in the right place
- a wrong part or a wrong order is blocked at the station, before it moves downstream
- a work order cannot close until the station is reset (the final 6S check)
- every pass and every failure is written to an audit log with the evidence behind it
- the whole flow runs on simulated vision, so you can try it with no camera

Built at the UC Berkeley AI Hackathon 2026. It is a prototype, not a validated or production MES.

**▶ [Watch the video on YouTube](https://www.youtube.com/shorts/rM6oZcoZ-B0)**

![Locked Vision MPI: the MES is the source of truth, vision is evidence, the state machine is the judge, and the operator UI obeys. A camera view shows a green block detected in the assembly zone, which unlocks the Next Step button, while moving the blue block first is blocked and logged](docs/assets/overview.png)

## The core idea

> **MES is the source of truth. Vision is the evidence. The state machine is the judge. The frontend obeys the backend.**

| Part | Its only job |
|---|---|
| **MES** | Owns the work order and the ordered MPI steps. |
| **Vision** | Reports what it sees and in which zone. It never decides anything. |
| **State machine + validation engine** | Compares expected with observed and sets `can_advance`. This is the only place that value is ever set to true. |
| **Frontend** | Shows the step and obeys `can_advance`. It cannot override it. |

The part of the system that sees is never the part that decides, and the part the operator touches cannot overrule either one. The backend also re-validates on every advance, so even a direct API call cannot skip a step.

## How it works

```
┌─────────────┐   defines    ┌──────────────┐
│  Fake MES   │ ───────────► │  MPI steps   │
│ (truth)     │              │  + zones     │
└─────────────┘              └──────┬───────┘
                                    │ expected step
                                    ▼
┌─────────────┐  evidence   ┌──────────────────┐  can_advance?  ┌───────────┐
│   Vision    │ ──────────► │  State machine   │ ─────────────► │ Frontend  │
│ mock/OpenCV │             │  + Validation    │                │ (obeys it)│
└─────────────┘             └────────┬─────────┘                └───────────┘
                                     │ every pass/fail
                                     ▼
                              ┌──────────────┐
                              │  Audit log   │
                              └──────────────┘
```

- A **fixed camera** watches the station from a locked, calibrated "golden view".
- **Vision** uses OpenCV color detection to find the colored blocks (stand-ins for parts) and maps each one to a zone.
- The **fake MES** stores the work order and its ordered steps.
- The **validation engine** checks the current step against the observed zones and returns `can_advance: true` or `false` with a plain-language reason.
- The **audit log** is append-only and records every decision.

The vision data has the same shape whether it comes from the real camera or the simulator, so the backend behaves identically in both modes. Full design: [ARCHITECTURE.md](ARCHITECTURE.md).

## The demo work order

`WO-1001` assembles four colored blocks in a fixed order, then clears the station.

| Step | Instruction | Passes when the camera sees |
|---|---|---|
| 1 | Move the green block to the assembly zone | green in assembly |
| 2 | Move the blue block to the assembly zone | green and blue in assembly |
| 3 | Move the red block to the assembly zone | green, blue, and red in assembly |
| 4 | Move the yellow block to the assembly zone | all four in assembly |
| 5 | Move all four blocks to the complete zone | all four in complete |
| Final 6S | Reset the station | the assembly zone is clear |

Checks are cumulative. If an earlier block is moved back out, the current step is blocked.

Four moments to watch:

1. **Station ready.** All blocks are home and the readiness panel turns green.
2. **A correct step passes.** Green goes to assembly, you press Verify, and Next unlocks.
3. **A wrong move is blocked.** Blue goes first, you press Verify, a red banner explains why, Next stays locked, and the failure appears in the audit log.
4. **The final 6S check gates the close.** The work order will not close while a block is still in the assembly zone.

## Run it

No camera is needed. The dashboard has simulator buttons that post the same evidence a camera would.

**1. Backend** (Python 3.11 or 3.12)

```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000     # API docs at http://localhost:8000/docs
```

**2. Frontend**

```bash
cd frontend
npm install
npm run dev                                    # http://localhost:5173
```

**Or both with Docker**

```bash
docker compose up
```

**Check the backend end to end**

```bash
cd backend && python smoke_test.py             # walks the full WO-1001 flow and prints PASS/FAIL
```

### With a real camera

The browser never opens the webcam. A Python bridge reads the camera with OpenCV, serves the annotated feed to the dashboard, and posts evidence to the backend.

```bash
cd vision
pip install -r requirements.txt
python zone_calibrator.py --camera-index 0      # draw the zones on your own table, once
python run_vision.py --show --serve-ui --post http://localhost:8000 --wo WO-1001 --camera-index 0 --auto-post-interval 1
```

Then start `WO-1001` in the dashboard, move a green object into the assembly zone, and press **Verify Step**. Calibration, test targets, and troubleshooting are covered in [vision/README.md](vision/README.md).

## Safety-glasses gate (optional)

Before a work order opens, the operator can be required to show they are wearing safety glasses. A snapshot goes to a hosted PPE detection model on Roboflow, and the backend decides. The model's answer is evidence, like everything else.

```bash
# .env (see .env.example)
ROBOFLOW_API_KEY=...
ROBOFLOW_PPE_MODEL_ID=ppe-detection/3
PPE_MIN_CONFIDENCE=0.72              # backend threshold
PPE_CHECK_EXPIRATION_SECONDS=20      # a check is only valid this long
PPE_REQUIRED=false                   # true = block the work order until verified
```

Without an API key the check runs in a clearly labeled demo mode: verification is skipped, never faked. Every check is written to the audit log. Details: [docs/ROBOFLOW_WORKFLOW_INTEGRATION.md](docs/ROBOFLOW_WORKFLOW_INTEGRATION.md).

## Why this matters in regulated manufacturing

In medical-device and other FDA-regulated manufacturing, the evidence that a product was built correctly is half the deliverable. This prototype explores what that looks like when the evidence comes from a camera:

- **Step-by-step compliance.** A step cannot advance until evidence confirms it.
- **Objective evidence.** The record reflects what the camera saw, not only what the operator claimed. This is the spirit of ALCOA+ data integrity.
- **Traceable history.** Every pass and failure is logged with a timestamp, the seed of an electronic device history record.
- **Station reset.** The 6S gate reduces mix-ups between jobs.

> **This is a prototype.** It is not a validated quality system, not certified medical-device software, and not an FDA-compliant MES. It is designed around regulated-manufacturing ideas (21 CFR Part 11 electronic records, ALCOA+, MES traceability). Real regulated use would need formal validation (IQ/OQ/PQ), a security review, and quality-system integration.

## Where it goes next

The same evidence that gates a step today is training data tomorrow. Every validation already produces a snapshot, the detected objects and zones, the expected step, and the outcome, which is a labeled example of a step done right or wrong.

| # | Stage | What it means | Status |
|---|---|---|---|
| 1 | Observe | A locked, calibrated camera sees the real workstation | Prototype |
| 2 | Verify | Each step is validated before it can advance | Prototype |
| 3 | Build datasets | Snapshots and pass/fail events accumulate as labeled evidence | Foundation |
| 4 | Learn | Models learn normal sequences, common deviations, and rework | Future |
| 5 | Recommend and assist | The system guides the operator when reality drifts | Future |
| 6 | Automate | Autonomous or semi-autonomous cells | Future |

## Repository layout

```
backend/     FastAPI fake MES, state machine, validation engine, audit log, PPE gate
vision/      Camera capture, OpenCV color detection, zone mapping, zone calibrator, mock vision
frontend/    Vite + React operator dashboard with the gated Next button
docs/        Backend, frontend, setup, and testing guides
```

Stack: FastAPI · OpenCV · React + Vite · Roboflow

## Limitations

- **Prototype only.** Not production-ready.
- **The MES is simulated.** It is not connected to a real production system, and the only work order is a dummy one.
- **Vision detects colored blocks,** not real parts. Tools are not detected yet.
- **State is in memory.** Restarting the backend resets the work order.
- **The camera is for workstation objects,** not for tracking or identifying people.
- **API keys live in `.env`** and are never committed.

## License

MIT.

# 🛡️ Smart Security & Motion Alert System (IoT Simulation)

A **100% software-based** IoT project that simulates a multi-zone home
security system — PIR motion sensors and door/window contact sensors —
entirely in Python. No camera, no GPIO, no physical hardware of any kind.

A background thread generates randomized sensor events across five virtual
zones (Front Door, Back Door, Living Room, Garage, Backyard). Each event is
scored with a simulated confidence value; events above the sensitivity
threshold become alerts, are rate-limited with a cooldown filter (just like
a real PIR alarm controller), and trigger a simulated push/email-style
notification. Everything is visible live on a web dashboard.

## Features

- Background IoT sensor simulator across 5 configurable zones
- Two simulated sensor types per zone: PIR Motion & Door/Window Contact
- Configurable sensitivity (Low / Medium / High) that changes the alert threshold
- Cooldown logic to prevent notification flooding (mirrors real alarm firmware)
- Simulated notification payloads (title/body/timestamp — the same shape a
  real Telegram/Email webhook would send)
- Arm / Disarm toggle and live zone status grid
- REST API (`/api/events`, `/api/stats`, `/api/system`, `/api/reset`)
- Live-updating dashboard (auto-refresh every 2s) with a full event log
- SQLite persistence — event history survives app restarts

## Project Structure

```
smart-security-alert-system/
├── app.py                  # Flask app + sensor simulation + REST API
├── requirements.txt        # Python dependencies
├── README.md
├── templates/
│   └── index.html          # Live dashboard UI
├── static/
│   └── style.css           # Dashboard styling
└── security_events.db      # SQLite DB (auto-created on first run)
```

## How the "IoT sensors" are simulated

Instead of a physical PIR sensor and door contacts wired to a
microcontroller, `simulate_event()` in `app.py`:

1. Picks a random zone and sensor type (PIR Motion / Door Contact / Window
   Contact) — mirroring a multi-sensor alarm installation.
2. Generates a random confidence score (0.0–1.0) for that "detection".
3. Compares it against the sensitivity threshold (Low = 0.75, Medium = 0.55,
   High = 0.35 — higher sensitivity means a lower bar to trigger).
4. If the event clears the threshold **and** the cooldown window
   (`COOLDOWN_SECONDS`) has elapsed since the last alert, it's promoted to
   an alert and a simulated notification payload is generated and logged.
5. Every event (alert or not) is stored in SQLite with a human-readable
   status message, so the full sensor history is auditable.

This runs on a background thread with a randomized 3–12 second gap between
events while the system is armed.

## Requirements

- Python 3.9+
- pip

## Installation

```bash
# 1. Clone the repository
git clone <YOUR_REPO_URL>
cd smart-security-alert-system

# 2. (Recommended) create a virtual environment
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt
```

## How to Run

```bash
python app.py
```

Then open **http://127.0.0.1:5001** in your browser.

The system starts **armed** by default — simulated sensor events begin
appearing within seconds.

## API Reference

| Endpoint        | Method | Description                                         |
|------------------|--------|------------------------------------------------------|
| `/api/events`    | GET    | Recent sensor events (`?limit=N`, default 50)         |
| `/api/stats`     | GET    | Aggregate stats: total events, alerts, notifications  |
| `/api/system`    | GET    | Current armed state and sensitivity                   |
| `/api/system`    | POST   | Update `armed` (bool) and/or `sensitivity` (low/medium/high) |
| `/api/reset`     | POST   | Clear all stored events                                |

## Expected Output

- The zone map shows all 5 zones; the most recently triggered zone flashes
  and shows its latest state ("motion" or "ALERT").
- The event log table fills in with new rows every few seconds, colour-coded
  red for alerts and neutral for below-threshold logged events.
- The stats cards (Total Events, Alerts Raised, Notifications Sent) update
  live.
- Raising sensitivity to **High** produces alerts more often; **Low**
  produces fewer, higher-confidence-only alerts.
- Toggling **Disarm System** immediately stops new simulated events from
  being generated until re-armed.
- Data persists in `security_events.db` between restarts; use **Clear Log**
  in the UI (or `POST /api/reset`) to start fresh.

## Notes

- This is an educational software simulation. All sensor events,
  confidence scores and notifications are generated in code — no camera,
  no GPIO, no serial communication, and no real Telegram/email service is
  contacted anywhere in this project.
- `COOLDOWN_SECONDS`, zone list, and event timing can all be adjusted at
  the top of `app.py`.

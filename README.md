# Appointment-Agent

A Python project scaffold for an **AI-powered appointment assistant** with scripts to **create/update an assistant** and (optionally) run a **phone-call workflow**.

This repository includes these entry points:
- `main.py`
- `create_assistant.py`
- `upgrade_tools.py`
- `build_phone_call.py`
- `call_me.py`
- `pyproject.toml`, `uv.lock`, `template.sh`

---

## What it does

At a high level, the agent is designed to help with:
- **Booking** an appointment (collect intent + time preferences + contact info)
- **Rescheduling** an appointment
- **Canceling** an appointment
- (Optional) triggering a **phone-call flow** if your environment is configured for it

> Note: Exact behavior depends on how you configured your assistant/tools in the scripts.

---

## Repository structure

| Path | Description |
|------|-------------|
| `main.py` | Runs the agent locally (interactive/dev runner). |
| `create_assistant.py` | Creates/registers the assistant (first-time setup). |
| `upgrade_tools.py` | Updates the assistant’s tools/instructions after changes. |
| `build_phone_call.py` | Builds the payload/config for a phone call workflow. |
| `call_me.py` | Triggers a test call (if configured). |
| `pyproject.toml` / `uv.lock` | Python dependencies + lockfile (uv workflow). |
| `template.sh` | Convenience script (often used for env vars / shortcuts). |

---

## How it works (conceptual architecture)

**Typical flow:**
1. User asks to book/reschedule/cancel an appointment.
2. Agent asks clarifying questions (date, time window, duration, purpose, phone/email).
3. Agent validates constraints (hours, holidays, conflicts, timezones).
4. Agent confirms final slot.
5. Agent writes the appointment to your backend (calendar/CRM/db).
6. (Optional) Agent triggers a phone call confirmation / reminder workflow.


```md
```mermaid
flowchart LR
  U[User] --> A[Appointment Agent]
  A --> Q[Clarify details]
  Q --> V{Validate constraints}
  V -->|OK| B[Create/Update Appointment]
  V -->|Need more info| Q
  B --> C[Confirm to user]
  B --> P[Optional: Phone call workflow]
```



# Run it locally (copy-paste)

### Prerequisites
- Python 3.10+  
- macOS / Linux / WSL (Windows PowerShell users can still follow, but easiest is WSL)

### 1) Clone + install dependencies (uv recommended)

```bash
git clone https://github.com/muhammadharis9/Appointment-Agent.git
cd Appointment-Agent

# Install uv (fast python package manager)
python -m pip install --upgrade pip
pip install uv

# Create virtual env + install dependencies from lockfile
uv venv
uv sync

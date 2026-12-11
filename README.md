# Meet2MoM: AI-Powered Meeting Intelligence

Meet2MoM turns meetings into transcript-grounded Minutes of Meeting, with evidence verification, human review, and a commitment ledger that follows action items across meetings.

## The problem

Meeting outcomes end up scattered across notes, chats, memory and email. Automated summaries can present a possible task as a firm commitment, invent a deadline, or lose the context behind an action. Teams then have to work out later whether it was done, postponed or forgotten.

## Why Meet2MoM

The language model is not the final authority. Extracted decisions and action items are checked against the transcript, uncertain claims are held for review, and a person approves the result. After approval, action items become commitments. A later meeting can *propose* **Done**, **Delayed** or **No update**, but only a reviewer changes the status.

## Who it is for

| Role | What they do |
|---|---|
| Host | Creates or schedules meetings, invites people, controls recording |
| Participant | Joins, gives recording consent, receives permitted outputs |
| Reviewer | Corrects transcripts and claims, checks evidence, approves minutes |
| Project lead or owner | Tracks open commitments and confirms status updates |

## Features

- **Live meetings:** LiveKit audio/video rooms, with recording gated by participant consent.
- **Transcription:** faster-whisper, with speaker attribution from participant tracks (live) or pyannote diarization (uploads).
- **Extraction:** decisions, action items, owners, deadlines and a cited summary using Gemini, with a clearly labelled local fallback. The summary is cited but not independently verified.
- **Verification:** text matching plus retrieval/NLI checks. Correcting a transcript requires re-verification before approval.
- **Minutes:** versioned approved snapshots, exportable as PDF or JSON.
- **Accounts and scheduling:** sign-in, membership checks and per-invitee expiring links.
- **Email:** invitations and approved minutes through Brevo.
- **Commitment ledger:** cross-meeting follow-up with cited evidence and status history.

## How it works

```mermaid
flowchart LR
    A[Live recording or upload] --> B[Transcription and speaker attribution]
    B --> C[LLM or fallback extraction]
    C --> D[Evidence verification]
    D --> E[Human review and approval]
    E --> F[PDF, JSON, email]
    E --> G[Commitment ledger]
    G --> H[Follow-up proposal]
    H --> I[Reviewer confirmation]
```

### Step by step

1. **Create or schedule** a meeting with title, agenda, time, timezone and invitees.
2. **Join** through a meeting-scoped link. A room code alone does not grant access.
3. **Consent and record.** Recording starts only after the required consent and the host's action.
4. **Transcribe** into timestamped, speaker-labelled utterances.
5. **Extract** candidate decisions, action items, owners and deadlines.
6. **Verify** each claim against transcript evidence.
7. **Review** and correct. Original transcription is kept and corrections are audited.
8. **Approve** and export or email the versioned minutes.
9. **Follow up** on commitments in later meetings.

### Evidence and review

Each citation records the meeting ID, utterance ID, timestamp, speaker and quote. Claims can be verified, verified with warning, held for review, rejected or excluded. Unclear deadlines stay unresolved or carry a warning.

### What the minutes contain

Executive summary, key discussion points, confirmed decisions, action items, items held for review, follow-ups and an evidence appendix.

## Commitment ledger

Suppose Meeting 1 approves: *"Complete frontend validation and submit the bug report by Friday."*

| Said in Meeting 2 | Proposed status |
|---|---|
| "I have submitted the frontend validation report." | Done |
| "The report is postponed until next week." | Delayed |
| "I will submit the report by Friday." | No update (a repeated promise is not progress) |
| Nothing relevant | No update |

The reviewer inspects the evidence, then confirms or corrects the proposal. The history keeps the AI proposal, the reviewer's decision, the previous status and the time.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite |
| Backend | Python, FastAPI |
| Database | SQLite |
| Real-time media | LiveKit Cloud |
| Speech | faster-whisper, pyannote |
| Extraction | Gemini (configurable) |
| Verification | sentence-transformers, NLI |
| Email | Brevo |

## Project structure

```text
app/
  api/          FastAPI routes
  core/         config, database, auth, jobs
  schemas/      data models
  services/     transcription, extraction, verification, ledger, email, live
frontend/       React + Vite app
scripts/        worker, seeding and diagnostic scripts
evaluation/     evaluation code and annotations
demo/           synthetic demo meetings
docs/           phase-by-phase notes
```

## Getting started

### Prerequisites

- Python 3.11
- Node.js 22
- `ffmpeg` on your `PATH`

### Install (Windows PowerShell)

```powershell
git clone https://github.com/Asmee27/Meet2MoM.git
cd Meet2MoM
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
cd frontend; npm install; cd ..
Copy-Item .env.example .env
```

### Configure

Edit `.env` (never commit it). `.env.example` documents every setting.

| Variable | Purpose |
|---|---|
| `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET` | Live meetings |
| `HF_TOKEN` | Diarization of uploads (accept the model conditions on Hugging Face first) |
| `LLM_PROVIDER=gemini`, `LLM_MODEL`, `GEMINI_API_KEY` | LLM extraction. The example file defaults to `stub`, which uses the local fallback. Set `LLM_MODEL` empty for the default Gemini model |
| `WHISPER_LANGUAGE` | For example `en`, to skip language detection |
| `EMAIL_PROVIDER` | `console` (default, sends nothing) or `brevo` |
| `BREVO_API_KEY`, `EMAIL_SENDER_ADDRESS` | Required for Brevo |
| `AUTH_REQUIRED` | `true` by default; `false` for a local single-user demo |

### Run

Start the API:

```powershell
.\.venv\Scripts\uvicorn.exe app.api.main:app --host 127.0.0.1 --port 8000
```

Start the frontend in a second terminal:

```powershell
cd frontend
npm run dev
```

Open `http://localhost:5173`. The database is created under `storage/` on first start.

**Optional background worker:** set `JOB_RUNNER=worker` in `.env`, restart the API, and run:

```powershell
.\.venv\Scripts\python.exe scripts\worker.py
```

### Demo data

After registering an account:

```powershell
.\.venv\Scripts\python.exe scripts\seed_demo_meetings.py --owner-email you@example.com
```

## Testing

```powershell
.\.venv\Scripts\python.exe -m pytest -m "not slow" -q
cd frontend; npm test
```

A reported main-branch audit passed 567 backend tests (slow tests excluded) and 107 frontend tests.

## Performance

Reported benchmark on one laptop, using a 21.1-second, two-track recording (speech stage only):

| Setup | Time |
|---|---|
| Subprocess, automatic language detection | 89.2 s |
| Warm worker, automatic language detection | 59.0 s |
| Warm worker, `WHISPER_LANGUAGE=en` | 30.6 s |

The sample is small, with about ±15% variation between runs. It is not end-to-end latency: a separate cold-start run took 392.3 s for a 66-second recording.

## Security and privacy

- The backend enforces authentication, membership and host roles.
- Passwords are stored as salted scrypt hashes, and sessions use HttpOnly cookies.
- Invitation links are meeting-scoped, expiring and revocable.
- Recording needs in-app consent, not just browser microphone permission.
- Never commit `.env`, API keys, recordings or `storage/`.

An earlier report listed email verification, password reset, sign-in rate limiting and account deletion as not yet included. Check the current code before relying on them.

## Troubleshooting

- **LiveKit "invalid token":** synchronise your computer clock. `GET /api/live/config` reports `clock_warning`.
- **Recording cut off:** do not run the API with `--reload` while recording.
- **Check LLM setup:** run `.\.venv\Scripts\python.exe scripts\check_llm.py`.

## Documentation

Phase-by-phase notes are in [`docs/`](docs/).

# Video Clipper

A browser-based video clipping tool built around FFmpeg and designed for a small server
(1 vCPU / 1 GB RAM). Upload a video, pick a segment on a thumbnail timeline, cut it
losslessly or frame-accurately, optionally generate and translate subtitles, and let AI
suggest highlight clips.

## Features

- **Upload and inspect** — streamed uploads with size limits, FFmpeg/ffprobe validation,
  file metadata, and a generated thumbnail strip.
- **Manual trimming** — in/out points on a thumbnail timeline, with lossless copy cuts or a
  frame-accurate re-encode. Lossless cuts are snapped to keyframes and warn the user.
- **AI highlight suggestions** — transcribes the source with Groq Whisper, asks DeepSeek for
  candidate clips, then batch-renders the selected ones. Supports original or vertical 9:16
  output.
- **Subtitles and transcripts** — generates SRT subtitles for clips or full transcripts,
  with optional translation to English or Indonesian.
- **Background jobs** — a single-worker asyncio queue keeps CPU and memory use predictable;
  progress is delivered over Server-Sent Events (SSE), and jobs can be cancelled.
- **Resources** — completed clips are listed in Resources with downloads, SRT downloads,
  and TTL cleanup (24 hours by default).

## Tech stack

| Layer | Tools |
| --- | --- |
| Backend | Python 3.10+, FastAPI, Uvicorn, asyncio, Pydantic |
| Media | FFmpeg, ffprobe, stream-copy and re-encode pipelines, keyframe-aware cuts |
| Frontend | React 18, TypeScript, Vite, pnpm 8 |
| AI features | Groq Whisper (`whisper-large-v3-turbo`), DeepSeek (`deepseek-flash`) |
| Deployment | Nginx, systemd, Debian/Ubuntu, optional Cloudflare Tunnel |
| Tests | pytest, pytest-asyncio, httpx/FastAPI TestClient |

## How it works

```text
Browser (React + Vite)
        │  uploads, trim requests, SSE progress
        ▼
FastAPI (/api)
        │
        ▼
Single-worker asyncio job queue
        │
        ├── FFmpeg / ffprobe ──► clips, thumbnails, metadata
        └── Groq / DeepSeek ───► transcription, translation, highlights
```

Media data is stored under `data/` by default (`uploads/`, `outputs/`, `thumbs/`, `tmp/`) and
is never committed. The API is in charge of validation and queueing; the media layer builds
and runs FFmpeg argument lists without `shell=True`.

See [`docs/TECHNICAL_GUIDE.md`](docs/TECHNICAL_GUIDE.md) for the media model and design
decisions, and [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md) for the production runbook.

## Run locally

### Prerequisites

- Python 3.10+
- FFmpeg and ffprobe available on `PATH` (for example `sudo apt install ffmpeg`)
- Node.js 18+ and **pnpm 8.x** — the committed `pnpm-lock.yaml` uses lockfile v6.
  `npx pnpm@8` is a quick way to run the right version without changing your global install.

### Backend

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### Frontend

In a second terminal:

```bash
cd frontend
pnpm install --frozen-lockfile
pnpm dev
```

Open <http://localhost:5173>. Vite proxies `/api` requests to the backend on port 8000.

### Single-origin mode

FastAPI serves the built frontend when `frontend/dist/` exists:

```bash
cd frontend && pnpm build
cd ../backend && uvicorn app.main:app --port 8000
```

Open <http://localhost:8000>.

## AI features (optional)

Manual clipping works without any API keys. Subtitle, transcript, translation, and AI
highlight features require the relevant keys:

```bash
export GROQ_API_KEY="..."       # speech-to-text via Groq Whisper
export DEEPSEEK_API_KEY="..."   # translation and highlight analysis
```

Without keys those endpoints return `503` and the rest of the app remains usable. Useful
configuration variables are defined in [`backend/app/config.py`](backend/app/config.py):

| Variable | Default | Purpose |
| --- | --- | --- |
| `VC_DATA_DIR` | `data` | runtime media directory |
| `VC_MAX_UPLOAD_BYTES` | `524288000` (500 MB) | hard upload cap |
| `VC_MAX_DURATION` | `7200` | maximum source duration in seconds |
| `VC_RETENTION_HOURS` | `24` | TTL for generated resources |
| `VC_MIN_FREE_BYTES` | `1073741824` (1 GB) | refuse uploads when free disk is below this |
| `VC_MAX_QUEUE_SIZE` | `20` | maximum pending jobs |
| `VC_ANALYZE_MAX_SOURCE` | `1800` | maximum source length for AI/transcript features |
| `VC_SUBTITLE_TARGETS` | `en,id` | allowed translation targets |

Never commit real keys. For deployment, put them in an untracked environment file or
systemd `EnvironmentFile`, as described in the deployment guide.

## Tests

```bash
cd backend
pip install -r requirements-dev.txt
pytest
```

The test suite covers probing, FFmpeg argument construction, subtitle handling, analysis,
queue behavior, and API routes. The frontend build also runs TypeScript type-checking:

```bash
cd frontend
pnpm build
```

## Project layout

```text
backend/
  app/
    api/routes.py          HTTP endpoints and SSE progress
    core/queue.py          single-worker job queue
    media/                 ffprobe, FFmpeg runners, keyframes, STT, translation, analysis
    maintenance/cleanup.py TTL cleanup and disk guard
  tests/
frontend/                  React + TypeScript UI
docs/                      technical guide and deployment runbook
deploy/                    nginx, systemd, Cloudflare quick tunnel, installer
```

## Deployment

The app is built for a low-resource Debian/Ubuntu VPS with Nginx and systemd. See
[`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md) for the full runbook, including the one-script
installer (`deploy/install.sh`), HTTPS, Cloudflare Tunnel, and a troubleshooting table.

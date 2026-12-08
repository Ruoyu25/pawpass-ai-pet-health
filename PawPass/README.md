---
title: PawPass
emoji: 🐾
colorFrom: green
colorTo: blue
sdk: docker
app_port: 7860
pinned: false
short_description: Pet vaccination cards and due-date reminders
---

# PawPass

PawPass is a pet vaccination tracker with per-pet records and reminders. The React and TypeScript dashboard is built with Vite. FastAPI serves the dashboard and API, and SQLite supplies the demo records.

## Public demo

Open Milo, Luna, or Cooper's vaccination card and try the upcoming and overdue filters. These pets and their records are fictional. The Space is public and read-only. It rejects data changes and booklet uploads, and it runs without a Gemini key. A fresh sample database is created each time the app starts, with reminder dates relative to startup.

**Live Gemini extraction has not been verified.** The automated tests exercise extraction with a mock. Manual entry is available when running the original app locally in editable mode.

## Local checks

From the Space directory, use Python 3.11 and Node.js 20.19+ or 22 LTS.

```sh
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r backend/requirements.txt
npm --prefix frontend ci
PYTHONDONTWRITEBYTECODE=1 python -m unittest discover -s backend -v
npm --prefix frontend test
npm --prefix frontend run build
PAWPASS_PUBLIC_DEMO=1 python -m uvicorn app:app --app-dir backend --host 127.0.0.1 --port 7860
```

Open [the local demo](http://127.0.0.1:7860/). To try manual entry locally, start another instance without `PAWPASS_PUBLIC_DEMO` and point `PAWPASS_DB` to a fresh local test database.

### Docker smoke test

```sh
docker build -t pawpass-space .
docker run --rm -p 127.0.0.1:7860:7860 pawpass-space
```

In a second terminal, check `curl -fsS http://127.0.0.1:7860/api/health`. The public demo reports `status: ok`, `public_demo: true`, and `extraction_enabled: false`.

## Publish this Space

Upload the contents of this directory to the root of the existing Docker Space. The root `README.md` and `Dockerfile` must be alongside `backend/` and `frontend/`. The Docker image starts Uvicorn on `0.0.0.0:7860`. The Space needs no API keys or configuration files. [Docker Spaces documentation](https://huggingface.co/docs/hub/spaces-sdks-docker)

For the `yuuu25/PawPass` Space, use the Hugging Face CLI from this directory with an account that has write access:

```sh
hf auth login
hf upload yuuu25/PawPass . . --repo-type space --commit-message "Deploy PawPass Docker demo"
```

Use the login prompt for the token. Upload the clean source bundle before running local builds, which create dependency and build directories. Once the Space is running, open the App tab and verify the public dashboard and `/api/health`. [Hugging Face CLI documentation](https://huggingface.co/docs/huggingface_hub/en/guides/cli)

## Assets

The dashboard includes AI-generated fictional pet portraits. DM Sans and Fraunces are bundled under the SIL Open Font License. Their license texts are included in [the frontend assets](frontend/public/assets/).

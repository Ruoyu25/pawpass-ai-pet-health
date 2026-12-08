# PawPass

PawPass organizes pet vaccination history into a card for each pet. The dashboard groups overdue doses and vaccinations due in the next 30 days so owners can see what needs attention.

[Try the live dashboard](https://yuuu25-pawpass.hf.space/) · [Hugging Face Space](https://huggingface.co/spaces/yuuu25/PawPass)

![Live PawPass dashboard showing three fictional pets and vaccination reminders](pawpass-dashboard.jpg)

## Features

- Keep separate vaccination cards for multiple pets, with records for dose dates, due dates, clinics, and batch numbers.
- Filter vaccination records by pet and reminder status.
- In an editable local workspace, add and edit records manually. Inline validation keeps form inputs intact when a record needs correction.
- Optionally scan a booklet with Gemini from a local workspace. Readable values become editable drafts, with ambiguous fields left for review. Saving requires an explicit user action.

The **public demo is read-only and contains fictional records**. Its API blocks uploads and database writes. It runs without a Gemini API key and does not provide live extraction. **Live Gemini extraction has not been verified.** The extraction tests use a mocked provider.

[View the deployed vaccination-card screenshot](pawpass-vaccination-card.jpg)

## Stack and architecture

| Layer | Implementation |
| --- | --- |
| Frontend | React, TypeScript, Vite |
| API and validation | FastAPI, Pydantic |
| Storage | SQLite |
| Optional local extraction | Gemini with editable review drafts |
| Public deployment | Multi-stage Docker image on Hugging Face Spaces |

The Docker build compiles the frontend with Vite and copies the result into the FastAPI image. FastAPI serves the SPA, static assets, and same-origin `/api` routes. In editable local mode it reads and writes a local SQLite database. The Space serves a fresh temporary database of sample pets at each startup, with due dates relative to that startup.

- [Frontend source](PawPass/frontend/src/)
- [Backend and API tests](PawPass/backend/)
- [Dockerfile](PawPass/Dockerfile) and [Space configuration](PawPass/README.md)
- [Repository guide](AGENTS.md) and [verification skill](.agents/skills/verify-pawpass/SKILL.md)

## Run locally

Requires Python 3.11+, Node.js 20.19+ or 22 LTS, and npm. From the repository root:

```sh
python3.11 -m venv PawPass/.venv
source PawPass/.venv/bin/activate
python -m pip install -r PawPass/backend/requirements.txt
npm --prefix PawPass/frontend ci
npm --prefix PawPass/frontend run build
python -m uvicorn app:app --app-dir PawPass/backend --host 127.0.0.1 --port 8000
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/). The local workspace supports manual entry without a key and stores records in `PawPass/data/pawpass.sqlite3` by default. Set `PAWPASS_DB` to an absolute path to choose a different database. For optional booklet scans, set `GEMINI_API_KEY` in your local environment before starting the API. Keep it out of commits and deploys.

To run the public demo configuration locally, set `PAWPASS_PUBLIC_DEMO=1` before starting FastAPI, or use Docker from the repository root:

```sh
docker build -t pawpass-space ./PawPass
docker run --rm -p 127.0.0.1:7860:7860 pawpass-space
```

The container listens on port 7860. For a Space upload, place the tracked contents of `PawPass/` at the Space repository root so its README metadata and Dockerfile are recognized. The hosted demo uses the [Hugging Face revision efc47ee](https://huggingface.co/spaces/yuuu25/PawPass/commit/efc47ee6697aea925874cd0344468a049faa2f25).

## Tests

From the repository root with the Python environment activated and npm dependencies installed:

```sh
PYTHONDONTWRITEBYTECODE=1 python -m unittest discover -s PawPass/backend -v
npm --prefix PawPass/frontend test
npm --prefix PawPass/frontend run build
```

The backend suite covers per-pet record isolation, validation, draft extraction, the SPA fallback, and the public demo's read-only API. The frontend tests cover reminder dates and filtering boundaries.

## Assets

The dashboard uses AI-generated fictional pet portraits. DM Sans and Fraunces are bundled under the SIL Open Font License. See the [font licenses](PawPass/frontend/public/assets/). Both screenshots were captured from the deployed Space.

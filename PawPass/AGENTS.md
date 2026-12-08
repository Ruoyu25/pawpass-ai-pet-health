# PawPass repository guide

- `frontend/` contains the React, TypeScript and Vite app. `backend/` contains the FastAPI routes, SQLite persistence and Gemini transcription client.
- Follow [README.md](README.md) for installation, startup and test commands.
- Keep each vaccination scoped to its pet. Local personal and fictional workspaces use separate SQLite files. The Space serves a fresh, read-only fictional workspace with Gemini disabled. Keep date-only fields in ISO format across the API and compute reminders from saved due dates.
- Treat Gemini output as draft transcription. Leave missing or ambiguous values blank, preserve manual entry and save only after user review. Keep validation errors attached to their fields and preserve the user's input on failure.
- The Space requires no secrets. Include the dependency manifests and lockfile in uploads. Exclude environment files, credentials, SQLite databases, installed dependencies, build outputs and test caches.

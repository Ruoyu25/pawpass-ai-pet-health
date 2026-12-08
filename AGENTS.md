# PawPass repository guide

The application and Hugging Face Docker Space files live in [PawPass/](PawPass/). Follow the [root README](README.md) for repository-root installation, startup, and test commands. Use the [verify-pawpass skill](.agents/skills/verify-pawpass/SKILL.md) for release and smoke checks.

Keep the public Space fictional and read-only. It seeds an isolated SQLite database at startup and disables writes and Gemini extraction. Keep credentials, SQLite files, installed dependencies, and generated output out of commits and uploads.

---
name: verify-pawpass
description: Verify this PawPass repository when the user asks for a smoke test, deployment verification, or release readiness check.
---

# Verify PawPass

Run these commands from the repository root after the dependency setup in [README.md](../../../README.md).

```sh
PYTHONDONTWRITEBYTECODE=1 python -m unittest discover -s PawPass/backend -v
npm --prefix PawPass/frontend test
npm --prefix PawPass/frontend run build
```

Start the built app with the README command. For a local write check, set `PAWPASS_DB` to a fresh temporary SQLite path and leave the Gemini key unset. Use fictional records. Create two pets, submit an incomplete vaccination form, and check that the inline error preserves the other inputs. Save a corrected record and reload. Confirm it appears on the selected pet's card only. Check that the scan dialog offers manual entry.

For a public demo check, start a second process with `PAWPASS_PUBLIC_DEMO=1` or open the supplied deployment URL. Open the dashboard, review the public read-only notice, navigate to a fictional pet's vaccination card, and use the upcoming and overdue filters. Confirm that the workspace switch, save actions, and scan uploads are unavailable. Check `/api/health` for `public_demo: true` and `extraction_enabled: false`. Confirm that a frontend deep link serves the app, a missing asset returns 404, and an unknown `/api/` path returns a JSON 404.

If Docker is available, use the README's Docker smoke commands. Confirm that the container responds on port 7860 and reseeds the sample pets after restart. Report PASS, FAIL, or NOT RUN for each check. Report a deployment as live only after checking its actual public URL.

The automated suite mocks Gemini. Report **live Gemini extraction has not been verified** unless the real provider returned a draft and that draft was checked against a synthetic source image. Keep credentials and real pet information out of fixtures and reports.

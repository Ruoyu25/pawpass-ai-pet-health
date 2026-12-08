FROM node:22-bookworm-slim AS frontend
WORKDIR /build
COPY frontend/package.json frontend/package-lock.json ./
RUN npm ci
COPY frontend/ ./
RUN npm run build

FROM python:3.11-slim-bookworm
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 PAWPASS_PUBLIC_DEMO=1
RUN useradd --uid 1000 --user-group --create-home pawpass
WORKDIR /home/pawpass/app
COPY backend/requirements.txt ./backend/requirements.txt
RUN python -m pip install --no-cache-dir -r backend/requirements.txt
COPY --chown=1000:1000 backend/app.py backend/extraction.py ./backend/
COPY --from=frontend --chown=1000:1000 /build/dist ./frontend/dist
USER 1000:1000
EXPOSE 7860
CMD ["python", "-m", "uvicorn", "app:app", "--app-dir", "backend", "--host", "0.0.0.0", "--port", "7860"]

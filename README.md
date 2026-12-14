# MindPal

A wellness companion for reflection and emotional support, with text chat,
full-duplex live voice, and memory that adapts to each person. MindPal is not a
crisis line or a clinical service; crisis resources are always one step away.

[Open the demo](https://mindpal-demo.vercel.app/) · [Read the technical docs](docs/README.md)

## What you can try

- Start a text check-in or try a live voice conversation. Live voice requires an account.
- See how MindPal carries context between conversations. The [memory docs](docs/memory.md) explain what gets remembered and the available privacy controls.
- If you're testing the app, use a made-up journal entry instead of sharing anything personal.

```mermaid
flowchart LR
    B[React app] -- "/api/*" --> A[FastAPI on Vercel]
    B -- "live audio, ephemeral token" --> G[Gemini Live]
    A --> S[(Supabase)]
    A --> F[Firebase Auth]
    A --> L[Gemini / OpenRouter / Groq]
```

## Quick start

Python 3.12, Node.js 24.

```bash
python -m venv .venv && .venv/Scripts/python -m pip install -r requirements-dev.lock
npm ci && npm run build
ENVIRONMENT=development MINDPAL_STORAGE_PROVIDER=memory ENABLE_FIREBASE=false \
  .venv/Scripts/python -m uvicorn backend.main:app --port 8765 --reload
```

Tests: `.venv/Scripts/python -m pytest` and `npm test`.

## Documentation

Start at [docs/README.md](docs/README.md): architecture, memory and learning,
live voice, safety, operations, development, and decision records.

## University use

An academic advisor at Pharos University in Alexandria uses MindPal and recommends it to students. This is an individual recommendation, not an official university endorsement.

## Reporting an issue

If you find a bug, [open a GitHub issue](https://github.com/M1rw/MindPal/issues/new) with your browser or OS, the steps to reproduce it, and what you expected. Use sample text and leave out journal entries, voice recordings, account details, and API keys. For changes to voice, memory, or safety behavior, start with the relevant docs above and include a regression test when possible.

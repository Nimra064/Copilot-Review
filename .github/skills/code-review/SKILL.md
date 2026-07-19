---
name: repo-structure-check
description: Verify changed/added files live in the expected folder for this repo, and flag structural drift.
---

# Repo structure check

This repo is a small FastAPI + Gradio demo. Expected layout:

```
chatbot/
├── backend/
│   └── main.py              # FastAPI app: routes + Pydantic models.
│                             #   OK as one file while it stays < ~300 lines.
│                             #   Past that, split into:
│                             #     backend/routes/    - route handlers only
│                             #     backend/services/   - external calls (Gemini, etc.)
│                             #     backend/models/     - Pydantic request/response models
├── frontend/
│   └── app.py                # Gradio UI + the function(s) wired to gr.ChatInterface.
├── .github/
│   ├── copilot-instructions.md   # repo-wide review policy
│   ├── instructions/*.instructions.md   # path-specific review policy
│   ├── skills/                    # this file
│   └── workflows/lint.yml         # CI: ruff / mypy / bandit gate
├── requirements.txt           # runtime deps only
├── pyproject.toml             # ruff/mypy/bandit config (dev tooling, not runtime)
├── .env.example
└── README.md
```

## What to flag

- A new top-level directory that isn't `backend/`, `frontend/`, `.github/`,
  or a config file at repo root — ask whether it belongs in one of the
  existing folders first.
- Business logic (API calls, data transforms) added directly inside a
  route handler in `backend/main.py` once the file is large enough that a
  `services/` split would help readability — don't require the split on a
  tiny demo file, but flag it once the file is doing more than
  request-in/response-out.
- Runtime dependencies added to `pyproject.toml` instead of
  `requirements.txt`, or dev tooling (ruff/mypy/bandit/pytest) added to
  `requirements.txt` instead of installed inline in the CI workflow —
  keep the two separated.
- Duplicated logic between `backend/main.py` and `frontend/app.py` (e.g.
  two different history-normalization helpers) — if a change to one
  clearly should apply to the other, say so.

---
applyTo:
  - "frontend/**/*.py"
---

# Frontend (Gradio) review rules

- `chat_fn` (or any handler passed to `gr.ChatInterface`/`gr.Interface`)
  must accept both the "messages" (list-of-dicts) and legacy tuple history
  formats — don't assume one shape.
- Every name used in a type annotation must be imported. With
  `from __future__ import annotations` this won't raise at plain runtime
  (annotations become unevaluated strings), but it still breaks
  `typing.get_type_hints()`, mypy, and any Gradio API-schema introspection
  — treat an undefined annotation name the same as any other `NameError`.
- Never call `demo.launch(share=True)` in committed code.
- Network calls to the backend must set a `timeout=` and handle
  `requests.exceptions.ConnectionError` separately from other exceptions
  so the user gets an actionable message ("start the backend with ...")
  instead of a raw stack trace.
- Any hint text shown to the user about enabling a feature (e.g. which env
  var unlocks smarter replies) must name the exact env var the backend
  actually reads — verify against `backend/main.py` / `.env.example`
  before approving.

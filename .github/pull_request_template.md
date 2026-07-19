## What changed
<!-- One or two sentences describing the change. -->

## Why
<!-- Motivation / linked issue. -->

## Checklist
- [ ] No secrets or API keys committed
- [ ] Backend still starts: `uvicorn backend.main:app --reload --port 8000`
- [ ] Frontend still starts: `python frontend/app.py`
- [ ] Manual smoke test: sent a message via Gradio and got a Gemini reply

---
> - `lint.yml` runs ruff/mypy/bandit first — fix that before anything else.
> - Copilot will auto-review this PR against `.github/copilot-instructions.md`
>   and the path-specific rules in `.github/instructions/`.

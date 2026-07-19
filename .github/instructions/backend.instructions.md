---
applyTo:
  - "backend/**/*.py"
---

# Backend (FastAPI) review rules

- Every request/response body must be a Pydantic model — never a raw `dict`
  or untyped `**kwargs`. `ChatRequest`/`ChatResponse` in `backend/main.py`
  are the pattern to follow.
- Every route must declare `response_model=...` (see `@app.post("/chat", response_model=ChatResponse)`).
- Functions that call an external API (Gemini, or any future provider) must
  catch exceptions at the call site and either raise `HTTPException` with a
  proper status code or fall back to a documented default — never let a
  caught exception's message become the value returned to the end user as
  if it were a normal reply.
- Env var names referenced in log/user-facing strings must match the env
  var actually read by `os.getenv(...)` in the same module — a mismatch
  (e.g. telling the user to set a variable that is never read) is a bug,
  not a style nit.
- `CORSMiddleware` must not combine `allow_origins=["*"]` with
  `allow_credentials=True` — Starlette reflects the request's `Origin`
  header back verbatim in that combination, which defeats the purpose of
  a wildcard. If credentials are ever needed, list explicit origins.
- Timestamps must be UTC (`datetime.utcnow()` / `datetime.now(timezone.utc)`)
  consistently within a single response — don't mix local and UTC time in
  the same payload.
- Once `backend/main.py` exceeds ~300 lines, split into
  `backend/routes/`, `backend/services/`, `backend/models/` rather than
  growing one file further (matches the repo-wide instructions).

# AutoAnalyst Agent - Render Free Deployment Guide (Groq)

Deploy this FastAPI app on Render Free using Groq as the LLM provider.

## 1. Prerequisites

- GitHub repository with this project
- Render account
- One valid Groq API key

## 2. Required Environment Variables

The app reads these variables:

- `GROQ_API_KEY` (required)
- `GROQ_MODEL` (optional, default: `llama-3.3-70b-versatile`)
- `LLM_TIMEOUT_SECONDS` (optional, default: `240`)

`PORT` is injected by Render automatically.

Note:
- If you already have a local `.env` file with `GROQ_API_KEY`, that is only for local development.
- Render will not read your local `.env` unless you manually paste the values into Render Environment Variables.

## 3. Deploy on Render (Free Web Service)

1. Open Render dashboard.
2. Click `New` -> `Web Service`.
3. Connect your GitHub repository.
4. Use these settings:
   - Runtime: `Python 3`
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `uvicorn app:app --host 0.0.0.0 --port $PORT`
5. Choose `Free` instance type.
6. Add environment variables in Render:
   - `GROQ_API_KEY=...`
   - Optional: `GROQ_MODEL=...`
   - Optional: `LLM_TIMEOUT_SECONDS=240`
7. Create Web Service and wait for first deploy.

## 4. Verify Deployment

After deploy completes:

- Open service URL and confirm UI loads (`GET /`).
- Check basic info endpoint (`GET /api`).
- Run one analysis request (`POST /api`) with sample files.

## 5. Local Smoke Test (Before Push)

```bash
# Windows PowerShell
.venv\Scripts\activate
python -m py_compile app.py
python -c "import app; print('import_ok')"
```

## 6. Free Tier Notes (Render)

- Free web service sleeps after idle and cold-starts on next request.
- Local filesystem is ephemeral on restart/redeploy.
- Keep secrets in Render Environment Variables, never in repo.

## 7. Troubleshooting

- `No GROQ_API_KEY found`:
  - Add `GROQ_API_KEY` in Render service Environment settings.
- Build fails:
  - Confirm `requirements.txt` installs successfully.
- App not reachable:
  - Ensure start command uses `$PORT` and host `0.0.0.0`.

## 8. Useful Links

- Render free instances: https://render.com/docs/free
- Render FastAPI deploy: https://render.com/docs/deploy-fastapi
- Groq docs: https://console.groq.com/docs

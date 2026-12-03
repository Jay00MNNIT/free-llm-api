# Free LLM API

A free, rate-limited API gateway for student and hobby projects.
One key, several AI models: if one provider fails, the next one answers automatically.

**Live demo:** https://free-llm-api-hra9.onrender.com
![Landing page](docs/landing.png)
(Free hosting: the first request after a pause can take up to a minute.)

## Features
- Free API keys: 1 key per email, 3 signups per IP per day
- Limits: 20 requests per minute, 200 per day key, 1,000 per day in total
- Providers: Gemini and Groq, with automatic fallback
- Usage endpoint to check how many requests are left 
- Simple dark landing page and interactive docs at `/docs`

## Quick start
1. Open the live demo and create a key.
2. Send a request:

```python
import requests

r = requests.post(
    "https://free-llm-api-hra9.onrender.com/v1/chat",
    headers={"Authorization": "Bearer YOUR_KEY"},
    json={"provider": "gemini",
          "messages": [{"role": "user", "content": "Hello"}]},
)
print(r.json()["choices"][0]["message"]["content"])
```

The response includes `served_by`, which shows which provider answered.

## Endpoints
| Method | Path | Description |
|---|---|---|
| POST |`/signup` | Create a key (body: `{"email": "..."}`) |
| POST | `/v1/chat` | Chat request (Bearer key) |
| GET | `/v1/usage` | Requests used today (Bearer key) |

## Tech stack 
FastAPI, httpx, Postgres (Neon), SQLite for local development, Render for hosting.

## Run locally
```bash
git clone https://github.com/Jay00MNNIT/free-llm-api.git
cd free-llm-api
python -m venv venv
source venv/Scripts/activate    # Windows with bash; use venv\Scripts\activate in PowerShell
python -m pip install -r requirements.txt
```

Create a `.env` file:
```
GEMINI_API_KEY=your_key
GROQ_API_KEY=your_key
```
Start the server:
```bash
python -m uvicorn app.main:app --reload
```

## Privacy
Emails are used only to give one key per person. IP addresses are used only to limit signups.

## Limitations
This is a hobby project on free hosting and free provider tiers. It has no uptime gurantee, and limits can change.
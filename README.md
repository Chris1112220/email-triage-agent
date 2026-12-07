# Email Triage Agent

![tests](https://github.com/Chris1112220/email-triage-agent/actions/workflows/ci.yml/badge.svg)

An LLM agent that reads my Gmail, classifies each email, picks a label, and drafts a reply when one is needed. It **never sends anything**: a human approval gate sits at the end of every run.

Built with **LangGraph**, **Gemini** (`google-genai`), the **Gmail API**, **FastAPI**, **pytest**, and **GitHub Actions**.

![Labeled flow diagram of the email triage agent](docs/flow.png)

## How it works

```mermaid
flowchart LR
    A[Gmail API<br/>newest emails] --> B[Batch of 5]
    B --> C{classify}
    C -->|Gemini flash-lite| L[label]
    C -.->|429 / 503| C2[next model in chain]
    C2 -.->|all fail| K[keyword rules]
    C2 --> L
    K --> L
    L --> D[draft]
    D --> E[approve<br/>always False]
    E --> F[report / API response]
```

| Node | What it does |
|---|---|
| `classify` | One of `client`, `needs_reply`, `bill`, `receipt`, `alert`, `account`, `job`, `promo`, `spam`, `other` |
| `label` | Maps the category to a Gmail label name |
| `draft` | Writes a reply only for `client`, `job`, and `needs_reply` from a real person |
| `approve` | Always returns `False`, so nothing is sent without a human |

## Reliability and guardrails

- **Model fallback chain:** `gemini-3.1-flash-lite`, then `gemini-3.8-flash`, then `gemini-3.7-flash`, then keyword rules. A quota error (429) or overload (503) moves to the next model; the agent never crashes.
- **Batching:** 5 emails per LLM call with JSON-mode output and length validation. That's 5x more emails per free-tier quota, and about 2 seconds per batch.
- **Temperature 0** for consistent classifications.
- **Safe defaults:** an unknown model answer becomes `other`.
- **No drafts to automated senders** (`noreply`, `mailer-daemon`, and similar).
- **Logging:** every call prints the model used, latency, and the reason for any fallback.
- **Secrets** live in `.env` (gitignored). Real emails used for evals are gitignored too.

## Tracing

LangSmith `@traceable` wraps the classify step only: `classify` and `classify_batch` in `app/nodes.py`. Draft, label, and approve are not traced. Tracing runs when LangSmith is configured in the environment; the commit does not add a live Cloud Run URL.

## Evals

`app/save_eval_set.py` freezes a snapshot of real emails, and I labeled each one with the correct answer (ground truth). `app/run_eval.py` scores the classifier against it using the same code path as a real run. The eval set itself is gitignored.

| Run | Change | Score |
|---|---|---|
| Baseline | Category names only (10-email set) | 6/10 (60%) |
| v2 | Added category definitions (10-email set) | 10/10 (100%) |
| v3 | 10 business-inbox categories, relabeled 15-email set | 14/15 (93%) |

The v3 miss, per the Nov 22, 2026 tracing commit message, was an org admin-access email expected as `account` and classified as `alert`. The 14/15 figure is taken from commit messages; the eval file is not in the repo, so this score was not re-run here.

## API

```bash
uvicorn app.api:app --port 8000
```

- `GET /health` returns `{"status": "ok"}`
- `POST /triage` takes `{"sender": "...", "subject": "...", "body": "..."}` and returns the category, label, draft, and `approved: false`. A missing field returns 422.

Interactive docs at `http://localhost:8000/docs`.

## Run it

```bash
python -m venv .venv
.venv\Scripts\activate            # Windows
pip install -r requirements.txt
# add GEMINI_API_KEY=... to .env, and Gmail OAuth credentials.json
python -m app.run_real            # triage the 10 newest emails
python -m app.run_eval            # score against the eval set
pytest -q                         # 19 tests, no API key needed
```

Runs daily at 8 AM via Windows Task Scheduler, logging to `logs/`.

## Docker and Cloud Run

The API runs in a Docker container and is deployed to Google Cloud Run.

```bash
docker build -t email-triage .
docker run -p 8080:8080 --env-file .env email-triage
```

`.dockerignore` keeps `.env`, `token.json`, `credentials.json`, and real emails out of the image. The key is passed in at runtime.

```bash
gcloud run deploy email-triage --source . --region us-east1 \
  --set-secrets GEMINI_API_KEY=gemini-api-key:latest \
  --max-instances 1 --min-instances 0
```

- Cloud Build builds the image from the Dockerfile and stores it in Artifact Registry.
- The Gemini key lives in Secret Manager and is injected when the container starts.
- Scales to zero when idle and is capped at one instance, with a billing budget alert, so it costs about nothing.
## Tests and CI

19 pytest tests cover the approval gate, phishing, recruiter emails, automated senders, the model fallback chain (429 and 503 errors, junk answers), and the API (health, guardrail, 422 validation). GitHub Actions runs them on every push. With no API key in CI, the keyword fallback keeps the tests free and deterministic.

## Roadmap

- ~~Containerize and deploy to Cloud Run~~ (done)
- ~~Apply labels in Gmail~~ (done: add-only via `addLabelIds`, dry run by default, `--apply` to write)
- Only process new emails since the last run
- Human approval UI for drafts
- Larger held-out eval set

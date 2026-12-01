# KodGoroda2026: internship monitoring dashboard

An HR dashboard for the MGTS "Kod goroda" case championship, track "AI and business process automation".

The MGTS internship lasts six months. Once a month HR collects a survey from the intern and a survey from the mentor. The task from the brief: pull new answers from the survey service automatically, and show HR the state of the whole program, the dynamics over six checkpoints, the gaps between intern and mentor, and the significant signals.

## Features

- Traffic light "intern x month" with three states from the brief: positive rating, attention zone, critical signal. A "Main" column gives the reason for each status.
- Intern card: short summary and next step, current and all-time signals with quotes and numbers, ratings per question over six months, intern vs. mentor comparison on paired questions, comments with topics, meeting outcome marked by HR (problem confirmed or no problem).
- Program view: table "intern x month", survey completion status with personal links, average rating per month, comment topics, questions per month.
- Surveys: creates two Google Forms and checks the connection.
- "How we count" page: formulas with the actual thresholds, reasons, limits, sources and the results of the AI check.
- Own survey form `/form` with a QR code at `/form/qr`.
- Live updates: the dashboard refreshes without a reload through `/api/events`.

The list of all situations with filters is at `/signals`. It is not in the menu.

| Requirement from the brief | Where in the product |
|---|---|
| Survey completion status | "Program", block "Survey completion status" |
| Traffic light: positive rating, attention zone, critical signal | "Conversations", table "intern x month" |
| Dynamics of intern and mentor ratings over six checkpoints | intern card, chart and ratings per question |
| Gaps between intern and mentor | intern card, comparison of paired questions, "gap" signals |
| Analysis of text comments | intern card, comments with topics, "What they write about" in "Program" |
| Significant signals and reasons for the status | "Main" column, signals with quotes, "How we count" |
| Loading historical data | automatic on start, import from `data/mgts` |
| New answers from the survey service | Google Forms API, `/form`, `POST /api/ingest` |
| MGTS corporate style | design system in `frontend/src/ds` |

## How the traffic light is computed

Rules and thresholds are in `survey/signals.json`. Thresholds are fractions of the scale and change without code edits. On a 1-5 scale a fraction of 0.25 equals one point. HR can change the five main thresholds in the dashboard ("How we count" -> "Signal thresholds", an HR key is required). Changes are stored in the database on top of the file. The texts on the "How we count" screen are built by `backend/app/method.py`. The calculation contract is in `docs/contract.md`.

Signals from ratings:

- low rating on a question: 2 or lower, even if the average is good;
- drop: the average fell by 1 point in a month, or fell for two months in a row and lost 0.5;
- gap: the intern and mentor averages differ by 1 point or more. From 1.6 points the importance is high.

Signals from text:

- a complaint from one side with a high rating (3.6 and above) is only a note. It is visible in the card and does not color the cell;
- if both sides complain in the same month, it is a medium-importance signal and one finding;
- missing: no survey, or the comment became much shorter. Months are counted from the pair's first survey, not from the calendar.

Month cell color:

- critical signal: one high-importance signal, or two and more signals;
- attention zone: one signal;
- an average rating below 3.5 counts as one more confirmation: alone it gives the attention zone, together with another signal it gives critical.

The pair status "Time to talk" is set if a high-importance situation lasts two months, or there are two or more active medium-importance situations. One situation gives "Take a look".

## Survey service integration

Main path: Google Forms through the Forms API.

1. In the "Surveys" section HR creates two forms for the whole cohort: the intern pulse survey and the mentor survey.
2. Each intern and mentor gets a personal link with an invitation code. The platform stores ID, role and month, so the form does not ask for them.
3. The server polls the Forms API (every 15 seconds by default) and picks up new answers. No public address or tunnel is needed.

Chain from the brief: the survey is filled, the answer reaches the system, is linked to the intern and month, history and signals are recalculated, the dashboard updates without a reload.

Google access setup (OAuth, `GOOGLE_FORMS_*` variables) is described in `docs/integrations.md`.

Fallback paths:

- own form `/form`: the page is built from `survey/survey.json` and sends `POST /api/ingest`;
- `POST /api/ingest` accepts an answer from any service, the request body is described in `docs/integrations.md`;
- webhook for Yandex Forms `POST /api/ingest/yandex`, setup in `docs/ankety-yandex-formy.md`;
- import of published Google Sheets, described in `docs/integrations.md`.

The demo scenario from filling in a survey to the dashboard update: `docs/skrinkast.md`.

## Where AI, where formulas

- Ratings are computed by formulas. The model reads only the comment text.
- Every model output comes with a verbatim quote from the answer. `verify_quote` in `backend/app/analyzer/quotes.py` checks it.
- A signal suggests a conversation. HR decides and records the outcome.

By default comments are read by a dictionary (`LLM_PROVIDER=rules`), no network needed. Text analysis quality was checked on 56 real public reviews from interns and mentors (`data/holdout.json`). The `qwen3:8b` model found 26 of 31 problems, the dictionary found 7 of 31. Neither produced false alarms. Details and the list of errors are in `docs/quality.md`. Repeat the check with `make eval`. Quality was not measured on the MGTS surveys.

## Tech stack

- Backend: Python 3.13, FastAPI, SQLite, openpyxl, httpx, uv.
- Frontend: React 19, TypeScript, Vite, TanStack Query, recharts, pnpm.
- AI: Ollama with `qwen3:8b` through an OpenAI-compatible API. The dictionary is the default.
- Run: Docker Compose, nginx serves the frontend and proxies the API.
- The MGTS design system is in `frontend/src/ds`, short token names in `frontend/src/styles/tokens.css`. Style description: `docs/design/v2.md`.

## Getting started

Requires Docker and Make.

```sh
make up       # dashboard http://localhost:8080, form http://localhost:8080/form
make down     # stop
make test     # backend tests, type check and frontend tests (needs uv, Node and pnpm)
make reset API=http://localhost:8080   # return the database to the initial state
```

On first start the database is empty, so it loads the MGTS history from `data/mgts`: 5 pairs, 6 months, 60 surveys. A test pair ST-006 and N-006 without surveys is added too, to demonstrate receiving a new answer. `make reset` restores exactly this state.

Local development without Docker: `make dev` starts the backend (http://localhost:8000) and the frontend (http://localhost:5173). Other targets: `make data` rebuilds the test datasets (see `data/README.md`), `make eval` repeats the AI quality check.

### AI for comments

To use a model, run Ollama with `qwen3:8b` on the same machine:

```sh
ollama pull qwen3:8b
ollama serve
```

Put three lines in `.env` (template `.env.example`). The Docker address comes from `docker-compose.yml`, the container reaches the host through `host.docker.internal`:

```dotenv
LLM_PROVIDER=openai
LLM_BASE_URL=http://host.docker.internal:11434/v1
LLM_MODEL=qwen3:8b
```

Then run `docker compose up -d --force-recreate api`. Without the model the confirmation "intern and mentor both write about overload" does not fire, because the dictionary does not see overload in the mentor's text.

## Project structure

```
backend/   FastAPI: survey intake, signals, text analysis (analyzer), method (method.py)
frontend/  React: screens in src/pages, design system in src/ds
survey/    survey, column mapping, thresholds, names, AI check results
data/      MGTS historical data (mgts), test datasets, held-out review set
docs/      contract, integrations, AI quality, demo scenario, task statement
```

Data and API contract: `docs/contract.md`. Task statement: `docs/case/postanovka-zadachi.txt`.

## CI

Pipeline: `.github/workflows/ci.yml`. It runs on every PR and on `main`:

- backend tests;
- types, tests and build of the frontend;
- secret scan of the git history (gitleaks);
- build of two Docker images and a vulnerability scan (Trivy, fails on critical and high issues that have a fix).

Third-party actions are pinned to a commit SHA. Dependabot proposes new versions weekly.

## Limitations

- Thresholds were tuned on five pairs and six months and are not calibrated.
- Intern and mentor questions differ. Only two question pairs are directly comparable. The size of the gap is conventional, its growth matters.
- The survey is not anonymous, so some problems are not written about. No signals does not mean everything is fine.
- There is no login and no roles: one HR user sees the whole program.
- The data is synthetic and has no link between signals and outcome (stayed or left).
- The AI can miss irony and a complaint next to praise. The quote protects from invention, HR checks the meaning.

## What was done in advance and what at the final

In advance: backend and frontend skeleton, Excel and CSV import, own form, signal calculation, screens, text analysis check on reviews.

At the final on 26.11: MGTS data and survey connected, traffic light rules tuned on this data, MGTS design system applied, Google Forms connected.

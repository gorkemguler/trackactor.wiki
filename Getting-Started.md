# Getting Started

## Docker (recommended)

```bash
git clone https://github.com/gorkemguler/trackactor.git
cd trackactor
docker compose up -d --build
```

- App: <http://localhost:8080>
- API docs: <http://localhost:8080/api/docs>

`web` (nginx) serves the built frontend and proxies `/api` to the `backend`
container; the SQLite database lives in the `trackactor-data` volume.

Load the example data (4 actors, 9 contacts, 5 cases, 6 messages, a demo user):

```bash
docker compose exec backend python -m app.seed
```

## Local (two terminals)

**Backend**

```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m app.seed            # optional example data
uvicorn app.main:app --reload --port 8000
```

**Frontend**

```bash
cd frontend
npm install
npm run dev                   # http://localhost:5173, proxies /api to :8000
```

> The frontend needs Node 20.19+ / 22+. If `npm install` warns that esbuild's
> install script was skipped (npm 11+), run `npm install-scripts approve esbuild`
> once — it's already recorded in `package.json`.

## First run

The app is open by default — no login. To lock it down, see [[Configuration]].

If you seeded the example data there is a demo account: **`analyst` / `analyst`**
(admin). It only exists after `python -m app.seed`; change or remove it before
you expose the instance (`python -m app.users passwd analyst`).

## The tour

| Screen | What it does |
| --- | --- |
| **Dashboard** | open cases by status, the replies that just came in |
| **Lookup** | paste a handle / link / alias / case id → the case(s) it belongs to |
| **Cases** | every engagement, keyed by your external `case_id` |
| **Case detail** | linked actors & channels, the message log, evidence, history |
| **Actors** | threat actors, aliases, channels, a merged conversation timeline |
| **Import** | pull a case in from MISP / TheHive / STIX |
| **Messages** | search the whole log across every case |
| **Audit** | every change, who made it, before/after |
| **Settings** | API keys and outbound webhooks |

## Create the first real user

```bash
cd backend
python -m app.users add alice --admin      # prompts for a password
python -m app.users list
```

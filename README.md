# # CAMP-RISK — Local setup on a new PC

Step-by-step guide to install dependencies and run the web app on your machine. You need **two processes**: Django (API) and Vite (React UI).

| Part | Folder | Port | URL |
|------|--------|------|-----|
| Backend (Django) | `backend/` | 8000 | http://127.0.0.1:8000 |
| Frontend (Vite) | repo root | 5173 | http://localhost:5173 |

Open the app in the browser at **http://localhost:5173**. Vite proxies `/api` and `/media` to the backend automatically.

---

## 1. Prerequisites

Install these before cloning the repo:

| Tool | Version | Download |
|------|---------|----------|
| **Git** | Any recent | https://git-scm.com/downloads |
| **Node.js** | 18 or newer (LTS recommended) | https://nodejs.org/ |
| **Python** | 3.10–3.12 recommended (3.13 often works) | https://www.python.org/downloads/ |

**Windows (Python):** During install, check **“Add python.exe to PATH”**.

Verify in a terminal:

```bash
git --version
node --version
npm --version
python --version
```

---

## 2. Get the project

```bash
git clone https://github.com/jesmundlibar/camp-risk.git
cd camp-risk
```

(Use your team’s fork URL if different.)

---

## 3. Backend (Django API)

### 3.1 Create a virtual environment

**Windows (PowerShell):**

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If activation is blocked by policy, run once (as Administrator):

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

**macOS / Linux:**

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
```

Your prompt should show `(.venv)`.

### 3.2 Install Python packages

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 3.3 Database and admin user

```bash
python manage.py migrate
```

Optional: seed demo users (if your repo includes the command):

```bash
python manage.py seed_demo_users
```

### 3.4 Optional — local environment file

Copy the example and edit if needed (Google Sheets backup, etc.):

```bash
# Windows
copy .env.example .env

# macOS / Linux
cp .env.example .env
```

For basic local use you can skip `.env`; the API uses SQLite by default. See [Optional: Google Sheets backup](#optional-google-sheets-backup) below.

### 3.5 Start the API server

Keep this terminal open:

```bash
python manage.py runserver
```

You should see: `Starting development server at http://127.0.0.1:8000/`

Quick check: open http://127.0.0.1:8000/api/health/ — expect JSON like `{"status":"ok"}`.

---

## 4. Frontend (React + Vite)

Open a **second** terminal at the **repo root** (not inside `backend/`).

### 4.1 Install Node packages

```bash
cd camp-risk
npm install
```

### 4.2 Start the dev server

```bash
npm run dev
```

You should see Vite ready at **http://localhost:5173/**.

### 4.3 Open the app

In your browser go to:

**http://localhost:5173**

Use the same host for the whole session (`localhost` or `127.0.0.1`, not both mixed) so login cookies work reliably.

---

## 5. Sign in (default accounts)

| Role | Username | Password | Sign-in option on login page |
|------|----------|----------|------------------------------|
| SSIO / Admin | `Admin` | `Admin@123` | SSIO Officer / Administrator |
| Guard | (created by admin) | (set when added) | Security Guard |

Guards are created in the admin UI: **Manage Personnel**. They cannot self-register.

---

## 6. Daily workflow (two terminals)

**Terminal 1 — API:**

```powershell
cd path\to\camp-risk\backend
.\.venv\Scripts\Activate.ps1
python manage.py runserver
```

**Terminal 2 — UI:**

```powershell
cd path\to\camp-risk
npm run dev
```

Stop either server with **Ctrl+C** in that terminal.

---

## 7. Production-style frontend build (optional)

Not required for normal development:

```bash
npm run build:app
```

Output is in `dist/`. Local dev uses `npm run dev` instead.

---

## Optional: Google Sheets backup

Only needed if you want incidents/assessments appended to a Google Sheet and the **View backup spreadsheet** button enabled.

1. Enable **Google Sheets API** in Google Cloud and create a **service account** with a **JSON key**.
2. Share your spreadsheet with the service account email (**Editor**).
3. In `backend/.env` set at least:

   ```env
   GOOGLE_SHEETS_BACKUP_ENABLED=1
   GOOGLE_SHEETS_SPREADSHEET_ID=your-spreadsheet-id-from-url
   GOOGLE_SERVICE_ACCOUNT_FILE=C:\full\path\to\key.json
   ```

4. Restart Django. One-time backfill of existing assessments:

   ```bash
   python manage.py backfill_google_sheets_assessed
   ```

See `backend/.env.example` for more variables.

---

## Optional: point SPA at a remote API

For local dev, **do not** set `VITE_API_URL` in a root `.env` unless you intentionally want the UI to call a deployed API instead of the local proxy.

If the UI must talk to a remote backend (e.g. Render), create a root `.env`:

```env
VITE_API_URL=https://your-api-service.onrender.com
```

Then restart `npm run dev`.

---

## Troubleshooting

| Problem | What to try |
|---------|-------------|
| `python` not found | Reinstall Python with **Add to PATH**, or use `py -3` on Windows. |
| `npm` not found | Reinstall Node.js LTS and reopen the terminal. |
| Login works but reports fail / “Failed to fetch” | Start Django on port **8000**; keep using **http://localhost:5173** for the UI. |
| “Authentication required” after deploy or long idle | Log out and sign in again; avoid mixing `localhost` and `127.0.0.1`. |
| Port already in use | Stop the old process or use `python manage.py runserver 8001` and update Vite proxy in `vite.config.ts` (advanced). |
| `ModuleNotFoundError` (Python) | Activate `.venv` and run `pip install -r requirements.txt` again. |
| Blank styles | Run `npm run build:css` once, or use `npm run dev` (runs CSS as part of the toolchain). |
| View backup spreadsheet disabled | Set `GOOGLE_SHEETS_SPREADSHEET_ID` in `backend/.env` and/or `VITE_GOOGLE_SHEETS_SPREADSHEET_ID` in root `.env`; restart both servers. |

---

## Project layout (quick reference)

```
camp-risk/
├── backend/          # Django API, SQLite DB, manage.py
│   ├── .env          # Local secrets (create from .env.example; gitignored)
│   └── requirements.txt
├── src/              # React app source
├── package.json      # Frontend npm scripts
└── LOCAL-SETUP.md    # This file
```

Ignore the old `frontend/` folder for day-to-day work; use `src/` and Vite.

---

## More information

- Deploy / Render: [README.md](README.md)
- Version tags: [VERSIONING.md](VERSIONING.md)

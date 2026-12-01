# ApplyOnce

Fill job applications from a profile you control. ApplyOnce automates the repetitive fields and leaves anything that needs thought to you, with AI only drafting.

- **Live demo and portfolio:** https://applyonce-amber.vercel.app
- **GitHub:** https://github.com/abhinandan1706/applyonce

## The problem

Every job application asks for the same things: name, email, phone, college, course, year of study, LinkedIn, city. You type them again on every careers page. Open questions like "Tell us about your skills" take longer still.

Autofill tools either fill too little (browser autofill misses most fields) or take over completely, guessing answers and sometimes submitting for you. ApplyOnce takes the middle path:

- **Repetitive fields are automated.** You review the proposed values, tick the ones you want, and ApplyOnce fills them.
- **Open questions stay with you.** AI drafts an answer from your profile; you edit it and decide whether to insert it.
- **Nothing is submitted, and nothing you typed is overwritten.**

**Result:** in a timed test, a form with basic details and one open question took 4-5 minutes by hand and about 1 minute with ApplyOnce.

## How it works

1. **Sign in** with Google on the web app.
2. **Upload your résumé (PDF).** Gemini extracts your profile: education, experience, projects, skills, achievements, certifications, plus contact details. Review it, edit it, and save.
3. **Open a job application** and click the ApplyOnce extension:
   - **Review & fill** reads every field on the page, including embedded frames, shadow roots and custom dropdowns. Exact label matches fill from your profile; Gemini maps the rest. You tick what to fill.
   - **Draft answers** suggests answers to open questions. Answers you insert are saved and reused later. Answers about a specific company are only reused on that company's site.
4. **My profile** in the extension shows your application history and lets you edit your profile, re-upload your résumé, sign out, reset your data or delete your account.

## Tools and technologies

| Part | Stack |
|---|---|
| Web app | React, TypeScript, Vite, Tailwind CSS; hosted on Vercel |
| Backend | Python, FastAPI, SQLAlchemy 2, psycopg, pypdf, Pydantic; hosted on Render |
| Database, auth, storage | Supabase: Postgres with row-level security, Google OAuth, private Storage bucket for résumés |
| AI | Google Gemini (`gemini-3.5-flash-lite`, falling back to `gemini-3.1-flash-lite` when overloaded) via the `google-genai` SDK, with strict JSON schemas |
| Browser extension | Chrome Manifest V3, plain JavaScript, `chrome.identity` sign-in, `chrome.scripting` for filling forms across frames |
| Operations | Per-user and global AI usage caps, user blocking, an admin activity view in the Supabase Table Editor |

## Project structure

```text
applyonce/
├── frontend/   Web app: sign-in, résumé import, profile editor
├── backend/    FastAPI API: profile, AI form mapping, answer drafts, history, usage caps
├── extension/  Chrome extension: Review & fill, Draft answers, My profile
└── docs/       Architecture, database, extension, deploy and roadmap notes
```

## Run locally

Prerequisites: Node.js 20+, Python 3.11+, a Supabase project with Google sign-in enabled and a private Storage bucket named `resumes`, and a Gemini API key from Google AI Studio.

**Backend**

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env   # fill in DATABASE_URL (postgresql+psycopg://...), Supabase keys, GEMINI_API_KEY, FRONTEND_URL
uvicorn app.main:app --reload
```

Tests: `.\.venv\Scripts\python.exe -m unittest discover -s tests -t .`

**Frontend**

```powershell
cd frontend
npm install
Copy-Item .env.example .env   # VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY, VITE_API_URL
npm run dev
```

Add `http://localhost:5173/**` to the Supabase Auth redirect URLs.

**Extension**

Copy `extension/config.example.js` to `extension/config.js` and point it at your backend and web app. Then open `chrome://extensions`, turn on Developer mode, click **Load unpacked** and select `extension/`.

The API runs at `http://localhost:8000` (`GET /health` returns `{"status": "ok"}`), and the web app at `http://localhost:5173`.

## Docs

[Architecture](docs/ARCHITECTURE.md) · [Database](docs/DATABASE.md) · [Extension](docs/EXTENSION.md) · [Deploy](docs/DEPLOY.md) · [Roadmap](docs/ROADMAP.md) · [Product requirements](docs/PRD.md)

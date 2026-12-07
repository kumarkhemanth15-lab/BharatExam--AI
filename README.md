# BharatExam AI — Indian Government Exams & Application Calendar

A local web application for discovering **Indian Government Competitive Exams**, checking **application start/end dates & exam schedules**, filtering by **qualification/category/status**, and querying a local **Ollama** AI assistant for smart search, eligibility checks, and study plans.

## Features
- **30+ Major Indian Government Exams** across UPSC, SSC, Banking & Finance (IBPS, SBI, RBI, SEBI, NABARD, LIC), Railways (RRB), Defence (NDA, CDS, AFCAT, Agniveer), Teaching & Research (CTET, UGC NET, CSIR NET), Engineering & PSU (GATE, UPSC ESE, ISRO, CLAT), and State PSCs (UPPSC, BPSC, TNPSC).
- **Instant Search Bar + Quick Filters**: Filter in real time by exam name, acronym, conducting body, qualification (`10th Pass`, `12th Pass`, `Graduate`, `Postgraduate / Engg`), application status, or date window.
- **Cards & Dates Table Views**: Switch between detailed exam cards and a scannable application calendar table.
- **Local Ollama AI Integration**:
  - **AI Smart Search**: Natural-language exam discovery powered by your local Ollama model (e.g., `gemma3:1b`).
  - **AI Exam Mentor**: 1-click eligibility checklist, 4-week study plan, and syllabus breakdown inside any exam's detail modal.
  - **Ollama AI Advisor Drawer**: Ask open-ended questions or compare Indian government exams.

## Prerequisites
1. **Node.js** (v18+ recommended; uses built-in modules with zero external npm dependencies).
2. **Ollama** installed and running locally with at least one model pulled, e.g.:
   ```powershell
   ollama pull gemma3:1b
   ollama serve
   ```

## Run the Website Locally
- **Option 1 (One-Click on Windows):** Double-click `Start-Website.bat` in this folder. It starts `node server.js` and opens `http://127.0.0.1:3000` in your browser.
- **Option 2 (Terminal):**
  ```powershell
  node server.js
  ```
  Then open `http://127.0.0.1:3000` in your browser.
- **Option 3 (Direct File Open):** Double-click `index.html` directly from this folder to browse and search all exams and application dates (start `server.js` or `Start-Website.bat` as well to enable Ollama AI Search).

## Deploy on GitHub Pages
Because `index.html`, `styles.css`, `app.js`, and `exams-data.js` are in the repository root (with `.nojekyll`):
1. Push all files in this folder to your GitHub repository.
2. Open **Settings → Pages** in your GitHub repository.
3. Under **Build and deployment**, choose **Deploy from a branch**, select your branch (`main`) and **`/ (root)`** folder, then click **Save**.
4. Note: GitHub Pages is static hosting—the exam directory, application dates, filters, and instant search bar all work live on `github.io`, while local **Ollama AI** features require running `node server.js` / `Start-Website.bat` on your computer.

Optional environment variables:
- `PORT` (default: `3000`)
- `OLLAMA_URL` (default: `http://127.0.0.1:11434`)

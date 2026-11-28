# Meghna's DE Interview Prep

A personal study app for data engineering interviews: a study plan that adapts to your schedule, beginner-friendly lessons (SQL → Python → big data → system design), cheat sheets and notes, 163 graded SQL (PostgreSQL) and Python problems, spaced-repetition reviews, mock interviews, and an AI tutor.

There's no build step. It's plain HTML, CSS and JavaScript modules. PostgreSQL (PGlite) and Python (Pyodide) run in the browser.

---

## Deploy to Netlify (about 20 minutes)

You'll set up three free things: **GitHub** (stores the code), **Firebase** (Google sign-in + saves your progress across devices), and **Netlify** (hosts the site + runs the AI tutor).

### Step 1: Put the code on GitHub
1. Create a free account at https://github.com if you don't have one.
2. Click **New repository** → name it `de-interview-prep` → **Private** → **Create repository**.
3. On the new repo page, click **uploading an existing file**. Drag in **everything inside** the `deprep` folder (not the folder itself) → **Commit changes**.
   (If you use git: `git init && git add . && git commit -m "init" && git remote add origin <repo-url> && git push -u origin main`.)

### Step 2: Create the Firebase project
1. Go to https://console.firebase.google.com → **Create a project** → name it `meghna-de-prep` → you can turn Google Analytics off → **Create**.
2. **Sign-in:** left menu **Build → Authentication → Get started → Sign-in method → Google → Enable** → choose your support email → **Save**.
3. **Database:** **Build → Firestore Database → Create database** → pick a location near you → **Start in production mode** → **Create**.
4. **Lock it to you:** in Firestore open the **Rules** tab, paste the contents of `firestore.rules`, replace `YOUR_EMAIL@gmail.com` with your Gmail address → **Publish**.
5. **Get the web config:** click the ⚙️ gear → **Project settings** → under "Your apps" click the **`</>`** (Web) icon → nickname `web` → **Register app**. Copy the values shown in `firebaseConfig`.
6. On GitHub, open `js/config.js` → click the ✏️ pencil → fill in:
   ```js
   export const FIREBASE = {
     apiKey: 'AIza…',
     authDomain: 'meghna-de-prep.firebaseapp.com',
     projectId: 'meghna-de-prep',
     appId: '1:…:web:…',
   };
   export const ALLOWED_EMAIL = 'your.email@gmail.com';
   ```
   → **Commit changes**. (These Firebase values are safe to be public; your rules and the allowed email protect the data.)

### Step 3: Deploy on Netlify
1. Sign up at https://app.netlify.com (use "Sign up with GitHub", the easiest option).
2. **Add new site → Import an existing project → GitHub** → pick `de-interview-prep`.
3. Build settings: leave **Build command empty**, **Publish directory** = `.` (already set in `netlify.toml`). → **Deploy**.
4. Add your secrets: **Site configuration → Environment variables → Add a variable**:
   | Key | Value |
   |---|---|
   | `ANTHROPIC_API_KEY` | your Claude API key (from https://console.anthropic.com) |
   | `FIREBASE_PROJECT_ID` | e.g. `meghna-de-prep` |
   | `ALLOWED_EMAIL` | your Gmail address |
5. **Deploys → Trigger deploy → Deploy site** (so the function picks up the variables).
6. Optional: **Site configuration → Change site name** → e.g. `meghna-de-prep` → your URL becomes `https://meghna-de-prep.netlify.app`.

### Step 4: Allow your Netlify URL in Firebase
Firebase → **Authentication → Settings → Authorized domains → Add domain** → paste `meghna-de-prep.netlify.app` (your Netlify domain, without `https://`).

### Step 5: Safety net for the API key
In https://console.anthropic.com → **Settings → Limits**, set a monthly spend limit (e.g. $20). Normal daily use costs a few dollars a month.

### Step 6: Open it
Visit your Netlify URL → **Sign in with Google** → you're in. Check the two dots at the bottom-left of the sidebar: **Postgres** and **Python** should turn green after the first run (the first load downloads the engines, ~10 seconds).

**Updating later:** edit files on GitHub (or push), and Netlify redeploys automatically within a minute.

---

## Troubleshooting
- **"Sign in required" from the tutor:** check `FIREBASE_PROJECT_ID` in Netlify matches your Firebase project id, then redeploy.
- **Google sign-in popup closes with an error:** the Netlify domain is missing from Firebase → Authorized domains (Step 4).
- **"This app is locked to …":** you signed in with a different Google account than `ALLOWED_EMAIL`.
- **Engine dot is red:** click it to retry. If it keeps failing, check your network or ad-blocker (the engines download from cdn.jsdelivr.net).
- **Progress didn't sync:** make sure the Firestore rules use the exact same email you sign in with.

## Try it locally (no deploy)
`cd deprep && python3 -m http.server 8000`, then open http://localhost:8000. Everything works except the AI tutor, and progress stays in that browser.

## Files
- `content/`: all study material. Add problems to `sql-questions.js` / `py-questions.js`; expected answers are computed from the reference solution automatically.
- `content/chapters-bigdata.js`: the beginner big-data chapter and rewritten pipeline/Spark lessons.
- `content/playbook.js`: the problem-solving playbook and per-pattern tips.
- `js/pg-worker.js` (PostgreSQL), `js/py-worker.js` + `py/harness.py` (Python grading; run `python3 tools/build_harness.py` after editing the harness).
- `netlify/functions/tutor.mjs`: the Claude API proxy (checks your Firebase sign-in; the API key never reaches the browser).
- `tools/validate.py`, `tools/validate_pg.py`: check every reference solution (the second needs a local Postgres).

# EngLab Grade 8 — English Learning & Quiz

A static web app for **Grade 8 Odd Semester 2026/2027 English exam preparation**. All content runs client-side (no backend) and learning progress is automatically saved in the browser's `localStorage`.

## Features

- **Dashboard** — summary of 3 main units, map of 15 topics, and progress toward the ≥ 90% target.
- **Interactive Material** — 15 illustrated topic cards with summaries and quick tips, plus unit filters and search.
- **Practice Lab** — grammar booster (Simple Past, Present Continuous, Should/Shouldn't), activity duration calculator, and grams → kilograms converter.
- **Exam Quiz** — 50 questions with explanations divided into Unit 1 (questions 1–17), Unit 2 (18–34), and Unit 3 (35–50); available per unit, 15 random questions, or all questions.
- **Dark/light mode** and responsive layout (mobile-first).
- **No build step** — a single `index.html` file, ready for static hosting.

## Running Locally

No Node.js or build process needed. Run a static server from this folder:

```bash
cd persiapan-eng
python3 -m http.server 8080
```

Open <http://localhost:8080/>.

> Opening `index.html` directly via `file://` also works, but a local server more closely matches hosting conditions and avoids certain browser restrictions.

## Deploy to GitHub Pages

1. Push this folder to the `main` branch.
2. Open **Settings → Pages**, select **Deploy from a branch**.
3. Choose branch `main` and folder `/ (root)`, then **Save**.
4. The site is available at `https://<username>.github.io/persiapan-eng/`.

A `.nojekyll` file is included so GitHub Pages does not process the site with Jekyll.

### First push (example)

```bash
cd persiapan-eng
git init -b main
git add .
git commit -m "Deploy EngLab Grade 8"
git remote add origin https://github.com/<username>/persiapan-eng.git
git push -u origin main
```

### Note: automatic deployment via GitHub Actions

Alternatively, GitHub Pages can publish the site via Actions on every push to `main`. However, the Personal Access Token used to push must have the `workflow` scope, because GitHub rejects pushes to files in `.github/workflows/` without it. For simplicity, this project uses branch deployment.

## Project Structure

```
persiapan-eng/
├── .nojekyll                      # disable Jekyll processing
├── .gitignore
├── LICENSE
├── README.md
└── index.html                     # entire app (HTML + CSS + JS)
```

## Technical Notes

- Tailwind CSS is loaded from a CDN (`cdn.tailwindcss.com`) and fonts from Google Fonts, so the page needs an internet connection on first load.
- All material data and the 50 questions are embedded in `index.html`; there is no API or database.
- Progress is stored in `localStorage` under `englab_grade8_2026_state_v1`. Clearing site data in the browser resets progress.
- All core assets are relative/inline, so it is safe to host on a subpath like `/<repo-name>/`.

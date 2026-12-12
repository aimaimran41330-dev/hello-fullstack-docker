# Lab 13 — Full-Stack Angular + Flask + Docker + CI — RUNBOOK

Target folder on your PC: **E:\github\hello**
All files in this zip are ready. You only run the commands below.

> Terminal rule: keep servers running in their own terminals. Open NEW terminals with the `+` icon for other commands.

---

## 0. Install Docker Desktop (one time)
- Download: https://www.docker.com/products/docker-desktop/  → install → **restart PC** → open Docker Desktop and wait until it says "Engine running".
- Verify in PowerShell: `docker --version` and `docker compose version`

## 1. Create the project + Angular app
```powershell
mkdir E:\github\hello
cd E:\github\hello
ng new frontend --routing --style=css
```
- When asked **"Share pseudonymous usage data?"** → `N`
- When asked about **SSR/SSG (server-side rendering)** → `Y` (Yes)
- When asked about **AI tools** → choose **None**

## 2. Drop in the project files
- Extract this zip's `hello/` contents **into E:\github\hello** and **merge/overwrite** when Windows asks.
- This adds: `backend/`, `compose.yaml`, `.gitignore`, `.github/workflows/docker-build.yml`, `frontend/Dockerfile`, `frontend/.dockerignore`, and replaces `frontend/src/app/app.ts`, `app.html`, `app.css`, `app.config.ts`.

> If `app.config.ts` looks different from your generated one (e.g. it had `provideZonelessChangeDetection`), that's fine — just make sure the file **imports `provideHttpClient`** and has **`provideHttpClient()`** in the providers array. The version in this zip is the manual's standard one.

## 3. Test locally WITHOUT Docker first (optional but recommended)
Terminal 1 — Flask:
```powershell
cd E:\github\hello\backend
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```
Open http://localhost:5000/api/hello → should show the hello JSON.

Terminal 2 — Angular:
```powershell
cd E:\github\hello\frontend
ng serve
```
Open http://localhost:4200 → click **Connect to Flask Backend** → you should see "Hello from Flask Backend!".
Stop both with Ctrl+C when done.

## 4. Run the full stack with Docker Compose
```powershell
cd E:\github\hello
docker compose up --build
```
- Wait for both images to build and `hello-backend` + `hello-frontend` to show **Up**.
- Open http://localhost:4200 and click the button again (works the same, now in containers).
- Stop with Ctrl+C, then:
```powershell
docker compose down
```

## 5. Git + GitHub
```powershell
cd E:\github\hello
git init -b main
git add .
git status
git commit -m "Initial full-stack Angular Flask Docker application"
```
Create an **empty** repo on GitHub (no README/.gitignore/license), e.g. `hello-fullstack-docker`, then:
```powershell
git remote add origin https://github.com/YOUR_USERNAME/hello-fullstack-docker.git
git push -u origin main
```

## 6. CI — GitHub Actions Docker build
The workflow `.github/workflows/docker-build.yml` is already in the zip, so your first push runs it automatically.
- Go to your repo → **Actions** tab → **Full Stack Docker Build** → wait for the green check.
- It checks out the repo on a Linux runner and runs `docker compose build` (builds both images). Green = Section 9 done.

If you add the workflow later instead:
```powershell
git add .github/workflows/docker-build.yml
git commit -m "Add GitHub Actions Docker build workflow"
git push
```

---

## Done = all 9 sections
1 workspace · 2 Angular · 3 Flask · 4 REST connection · 5 Dockerfiles · 6 Compose · 7 Git · 8 GitHub · 9 Actions CI (green).

### Common fixes
- **Angular can't reach Flask:** Flask must be running; URL is `http://localhost:5000/api/hello`; CORS allows `http://localhost:4200` (already set in app.py).
- **Port already in use:** `docker compose ps`, stop the conflicting container/process.
- **`git cannot spawn less`:** use `git --no-pager log -1 --oneline`.
- **`LF will be replaced by CRLF`:** harmless warning.

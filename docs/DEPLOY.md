# Deploy CardioScreen AI (free public URL on Render)

1. Merge the `sandbox-setup` branch into `main` (or pick that branch in step 3).
2. Sign in at https://render.com with your GitHub account.
3. **New -> Blueprint** -> select `Gethubsathvik/CardioScreen_AI` -> **Apply**.
   (Or **New -> Web Service**, runtime **Docker**, instance type **Free**, health check path `/health`.)
4. Wait for the build (about 3-6 minutes: it installs packages and trains the model).
5. Open the `https://cardioscreen-ai-xxxx.onrender.com` URL Render shows.

Notes
- Free instances sleep after ~15 min idle; the first request afterwards takes about 30-60 s.
- The model is trained during the Docker build, so the live site starts with it already loaded.
- Health check: `GET /health`. API docs: `/docs`.
- Local test of the same image: `docker build -t cardioscreen . && docker run -p 8000:8000 cardioscreen`

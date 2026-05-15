# Meta Unified Tool — Render Deploy

Datawrkz internal tool for fetching Meta ad campaign data and exporting reports.

## Deploy to Render (Free)

### 1. Push to GitHub

```bash
git init
git add .
git commit -m "initial commit"
git remote add origin https://github.com/YOUR_USERNAME/meta-unified-tool.git
git branch -M main
git push -u origin main
```

### 2. Create Render Web Service

1. Go to [render.com](https://render.com) → sign up free
2. Click **New → Web Service** → connect your GitHub repo
3. Render auto-detects `render.yaml`. If not, set manually:
   - **Build Command:** `npm run render-build`
   - **Start Command:** `npm start`
   - **Plan:** Free

### 3. Set Environment Variables

In Render dashboard → your service → **Environment** → add:

| Key            | Value                      |
|----------------|----------------------------|
| `ACCESS_TOKEN` | Your Meta API access token |
| `NODE_ENV`     | `production`               |
| `PORT`         | `10000`                    |

### 4. Done

Your app will be live at `https://your-app-name.onrender.com`

> Free tier spins down after 15 min of inactivity. First request after sleep takes ~30s.

---

## Run Locally

```bash
npm install
cd client && npm install && cd ..
cp .env.example .env   # edit .env → add your ACCESS_TOKEN
cd client && npm run build && cd ..
npm start
```

Open http://localhost:3000

---

## Notes

- **Report Exporter** works fully on Render (cloud)
- **Creative Downloader** is local-only (needs Python + local filesystem)

# C&D Waste Management — Website Deployment Guide

This package contains:
- `logo.svg` — High‑resolution gradient project logo
- `route.svg` — High‑resolution route optimization illustration
- `index.html` — Your main website file (from ChatGPT canvas)
- This `README.md`

## 🚀 Deployment Options

### 1. **GitHub Pages (Free + Easiest)**
1. Create a GitHub repo.
2. Upload `index.html` and the `assets/` folder.
3. Go to **Settings → Pages**.
4. Select the `main` branch → `/root`.
5. Your site goes live instantly.

### 2. **Netlify (One‑click Deploy)**
1. Drag and drop your project folder into https://app.netlify.com/drop
2. Netlify auto‑deploys and gives you a link.
3. For updates, just drag again.

### 3. **Vercel**
1. Install Vercel CLI or connect to GitHub.
2. Deploy with:
   ```
   vercel deploy
   ```
3. Works well for HTML/CSS/JS static sites.

---

## 📁 Recommended Project Structure

```
project/
│── index.html
│── assets/
│     ├── logo.svg
│     └── route.svg
│── README.md
```

---

## 🧪 Local Testing
You can test locally by opening `index.html` directly OR running a local server:

```
python3 -m http.server 8000
```

Then open:
```
http://localhost:8000
```

---

## 📞 Support
If you want:
- Interactive dashboards  
- Real VRP route‑optimization backend  
- API integration  
- Progressive Web App (PWA) version  

Just ask ChatGPT to add it.

Enjoy building your capstone project! 🌍♻️

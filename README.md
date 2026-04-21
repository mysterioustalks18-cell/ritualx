# 🔥 RitualX PWA
> Build Rituals. Break Limits.

A **real installable Progressive Web App** — works offline, installs to home screen on iOS & Android, sends habit reminders. No App Store. No backend. Deploy in 30 seconds.

---

## 📦 Files
```
ritualx-pwa/
├── index.html      ← Full React app (CDN, no build needed)
├── sw.js           ← Service Worker (offline + notifications)
├── manifest.json   ← PWA manifest (installable)
├── vercel.json     ← Vercel config (correct SW headers)
├── netlify.toml    ← Netlify config (correct SW headers)
└── _redirects      ← Netlify SPA fallback
```

---

## 🚀 Deploy (pick one)

### Option 1 — Vercel (Recommended, Free)
1. Go to [vercel.com](https://vercel.com) → Sign up free
2. Click **"Add New Project"** → **"Upload"** tab
3. Drag the `ritualx-pwa` folder
4. Click **Deploy**
5. ✅ Live at `https://yourproject.vercel.app`

### Option 2 — Netlify (Free)
1. Go to [netlify.com/drop](https://app.netlify.com/drop)
2. Drag the `ritualx-pwa` folder onto the page
3. ✅ Done — instant live URL

### Option 3 — GitHub Pages (Free)
1. Create a new GitHub repo
2. Upload all files to the root
3. Settings → Pages → Deploy from `main` branch → `/root`
4. ✅ Live at `https://username.github.io/ritualx`

> ⚠️ GitHub Pages note: The service worker may need HTTPS (which GitHub Pages provides automatically).

---

## 📱 Install on Phone (after deploying)

### Android (Chrome)
- Open the deployed URL in Chrome
- After 3 seconds, a banner appears: **"Install RitualX"**
- Tap **Install** → added to home screen

### iPhone / iPad (Safari)
- Open the deployed URL in Safari
- After 4 seconds, a banner shows the instructions
- Tap **Share** ⬆️ → **"Add to Home Screen"** → **Add**

---

## ✅ PWA Features
| Feature | Status |
|---|---|
| Works offline | ✅ Full offline support via service worker |
| Installable | ✅ iOS Safari + Android Chrome |
| Home screen icon | ✅ Custom 🔥 icon |
| App shortcuts | ✅ Today / Fast / Train |
| Habit reminders | ✅ At each habit's set time |
| Daily summary | ✅ 9 PM if habits not all done |
| Offline badge | ✅ Shows when network lost |
| Auto-update | ✅ Toast when new version available |
| Secure headers | ✅ XSS, frame protection |

## 🔔 Notification Setup (in-app)
1. Open RitualX → tap 🔕 button (top right)
2. Allow notifications when browser prompts
3. Each habit fires a reminder at its set time
4. A summary fires at 9 PM if habits aren't done

---

## 🔋 What's in the App
- 📋 **Today** — Habits, edit, categories, 7-day streak dots
- ⏱️ **Fast** — Fasting timer (12:12 → OMAD) + meal logger
- 💪 **Train** — Daily workout plan + exercise checklist
- 📊 **Stats** — 30-day heatmap, calendar, per-habit bars
- 🏅 **Badges** — 12 achievements to unlock
- 🌙☀️ Dark/light theme
- 📤 CSV data export
- 💾 All data in localStorage (persistent)

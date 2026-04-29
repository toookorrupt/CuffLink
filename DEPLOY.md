# CuffLink PWA — Deploy to Netlify in 5 Steps

## What's in this folder
```
cufflink-pwa/
├── index.html      ← The entire app (React + all code)
├── manifest.json   ← Makes it installable as a phone app
├── sw.js           ← Service worker (offline support)
└── icons/          ← App icons for home screen
    ├── icon-72.png
    ├── icon-96.png
    ├── icon-128.png
    ├── icon-192.png
    └── icon-512.png
```

---

## How to deploy (phone-friendly steps)

### Step 1 — Create a free Netlify account
Go to **netlify.com** and sign up (free, no credit card).

### Step 2 — Deploy by drag & drop
1. After logging in, you'll see a box that says:
   **"Want to deploy a new site without connecting to Git? Drag and drop your site folder here."**
2. On your phone or computer, **drag the entire `cufflink-pwa` folder** into that box.
3. Netlify will upload and deploy in ~30 seconds.
4. You'll get a free URL like: `https://amazing-name-123.netlify.app`

### Step 3 — Open on your Android phone
Open Chrome on your Android phone and go to your Netlify URL.

### Step 4 — Add to Home Screen
In Chrome:
1. Tap the **three dots menu** (top right)
2. Tap **"Add to Home screen"**
3. Tap **"Add"**

CuffLink will now appear on your home screen like a real app! 🎉

### Step 5 — Open the app
Tap the CuffLink icon on your home screen. It opens fullscreen with no browser bar — just like a native app.

---

## Optional: Custom domain name
In Netlify → Site settings → Domain management, you can add a custom domain like `cufflink.yourdomain.com` for free.

---

## Notes
- Works **offline** once loaded (service worker caches the app)
- All data is stored in memory per session (no backend yet)
- For real login (Google/Facebook/Apple/Phone), a Firebase backend would be needed
- For a real APK, use the Capacitor guide Claude provided separately

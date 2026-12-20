# Phone-First Game Dev Storage & Hosting Setup

When you are building games and prototypes mostly from your phone, **where** you save files matters—especially because mobile browsers block features like **GPS (`geolocation`)** and **PWA Home Screen installs** when opening raw local `file://` HTML files.

Here is the cleanest, zero-cost setup to organize everything from your phone.

---

## 1. The 3-Tier Storage Stack

| Layer | Best Tool | What Goes Here | Why It Works on Mobile |
| :--- | :--- | :--- | :--- |
| **Code & Live Playable Builds** | **GitHub** (Free Private/Public Repo + **GitHub Pages**) | `index.html`, `.js`, `.css`, `.json` theme packs, `.md` docs | Gives you version history *and* a free live `https://` link so GPS and PWA install work on your phone. |
| **Heavy Assets & Backups** | **Google Drive** | Sprites, audio/SFX, Godot `.pck`/`.apk` exports, zip backups | Keeps large media files out of code repos and lets you preview docs/art anywhere. |
| **Active Phone Workspace** | **Local `Dev/` Folder** | Current work-in-progress files you are actively editing | Instant offline access without waiting on uploads. |

---

## 2. Recommended Folder Structure

Keep the exact same folder names across your phone, Google Drive, and GitHub so you never have to hunt for files:

```text
Dev/
├── Pocket-Syndicate/
│   ├── index.html
│   ├── README.md
│   ├── REBUILD_PROMPT.md
│   ├── ARCHITECTURE.md
│   ├── THEMES_SPEC.md
│   └── themes/
│       ├── public.json
│       └── founders.json
├── Godot-Projects/
│   ├── Lanternfall/
│   └── Dustline-Rally/
└── _Assets-Vault/          # Keep this on Google Drive, not GitHub
    ├── Sprites/
    ├── Audio/
    └── Builds-APK-HTML/
```

---

## 3. Why GitHub Pages (or Netlify Drop) is a Must for Mobile Games
If you open `index.html` straight from your phone's Downloads folder:
- **GPS (`Locate GPS`)** is often blocked by Android/iOS security rules on local files.
- **PWA "Add to Home Screen"** won't run as a standalone full-screen app.

**The 2-Minute Fix:**
1. Create a free repository on **GitHub** (e.g., `pocket-syndicate`) and upload `index.html` + your `.md` files right from your mobile browser (**Add file → Upload files**).
2. Go to **Repo Settings → Pages → Source: `main` branch** and hit Save.
3. Within 60 seconds, you get a live HTTPS URL (`https://yourusername.github.io/pocket-syndicate/`) that you can open on your phone, test real GPS on, and tap **Add to Home Screen** so it feels like a native app.

*(Alternative: **Netlify Drop** lets you drag-and-drop a folder from your phone browser for an instant `https://` link without even setting up Git.)*

---

## 4. Best Lightweight Mobile Tools
- **Android:**
  - **Spck Editor** or **Acode**: Clean mobile code editors with built-in live preview and GitHub push/pull support.
  - **Termux** *(optional power-user move)*: Lets you run real `git` commands and a local server (`python -m http.server 8080`) right on your phone.
- **iPhone / iPad:**
  - **Runestone** or **Koder** for fast HTML/JSON/Markdown editing in the Files app.
  - **Working Copy** if you want full Git sync on iOS.

---

## 5. Simple Daily Save Habit
1. **End of a session:** Copy your JSON save inside **Pocket Syndicate → ⚙️ Settings → Copy Save JSON** and paste it into a pinned note or backup file if you're about to wipe browser cache.
2. **Whenever a build works:** Upload the updated `index.html` to GitHub (so you have a rollback point) and drop a copy into your `Google Drive/Dev/Pocket-Syndicate/` folder.
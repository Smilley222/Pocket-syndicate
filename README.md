# Pocket Syndicate V2

A mobile-first, dark-mode **Tamagotchi × Saints Row** habit-tracker RPG with a built-in financial Vault, 4-block Turf War raids, and a live dark-mode GPS loot map.

## Folder Contents (Suggested Google Drive Structure)
```text
Pocket-Syndicate/
├── index.html          # Self-contained runnable V2 app
├── README.md           # Project overview & quick start
├── REBUILD_PROMPT.md   # Portable master prompt to rebuild anywhere
├── ARCHITECTURE.md     # State schema, systems, & roadmap
└── THEMES_SPEC.md      # Complete public.json & founders.json definitions
```

## Quick Start
1. Save `index.html` locally (or open it from your phone/desktop).
2. Double-click `index.html` in any modern browser — no server or build step needed.
3. Use the top bar to switch between **Public** and **Founder** editions, or tap **⚙️** to customize stats, bills, habits, and backups.

## Core Loop
1. **Daily Habits** → earn Cash, Ammo, Cred, and XP (also bails your pet out of Pocket Jail).
2. **The Vault** → track mandatory monthly bills and directly edit savings bucket numbers.
3. **Live Map** → locate yourself with GPS (or simulate walking `+50m`) to crack supply drops.
4. **Turf Raids** → spend your daily momentum in 30-second tap raids to flip all 4 blocks purple.

## Privacy & Persistence
- All data is stored locally in the browser (`localStorage` under `pocket_syndicate_v2`).
- Use **Settings → Backup & Restore Save** to copy/paste JSON backups anytime.
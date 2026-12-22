# Pocket Syndicate V2

A mobile-first, dark-mode **Tamagotchi × Saints Row** habit-tracker RPG. Your daily habits prep a weekly heist, your real bills set the heat, and every Sunday the crew hits a job aimed at one of your real savings goals.

Play it: https://smilley222.github.io/Pocket-syndicate/

This repo also hosts **Geo Arcade**, the hub that links all the games: https://smilley222.github.io/Pocket-syndicate/arcade.html

## Folder Contents
```text
Pocket-Syndicate/
├── index.html          # Self-contained runnable V2 app
├── arcade.html         # Geo Arcade hub; add a game to the GAMES list inside it
├── GAME_DESIGN.md      # Concept, core loop, tuning numbers, open questions
├── README.md           # Project overview & quick start
├── REBUILD_PROMPT.md   # Portable master prompt to rebuild anywhere
├── ARCHITECTURE.md     # State schema, systems, & roadmap
├── THEMES_SPEC.md      # Public & Founder's theme definitions
└── STORAGE_GUIDE.md    # Phone-first storage & hosting setup
```

## Quick Start
1. Open the live link above, or open `index.html` in any modern browser. No server or build step needed.
2. Use the top bar to switch between **Public** and **Founder** editions, or tap **⚙️** to customize stats, bills, habits, and backups.

## Core Loop
1. **Pick the job** on the Heist tab: one of your savings goals. Bigger goals mean bigger jobs.
2. **Daily habits** add prep to their pillar, plus cash, cred and XP.
3. **The Vault**: unpaid bills raise heat, which lowers your heist odds. Pay them to cool off.
4. **Sunday heist**: 3 stages, one per pillar. Prep, gear and heat set the odds. Payout goes on your heist record.

See [GAME_DESIGN.md](GAME_DESIGN.md) for the full design.

## Privacy & Persistence
- All data is stored locally in the browser (`localStorage` under `pocket_syndicate_v2`). No location data is used.
- Use **Settings → Backup & Restore** to copy/paste JSON backups anytime.

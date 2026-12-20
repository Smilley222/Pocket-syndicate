# Pocket Syndicate V2 — Master Rebuild Prompt

Copy and paste the prompt below into any AI coding assistant (Gemini, Claude, ChatGPT, Cursor, Windsurf, etc.) to rebuild **Pocket Syndicate V2** from scratch as a self-contained single-file HTML5 app.

---

## Prompt

Build a complete, self-contained, single-file `index.html` prototype for **Pocket Syndicate V2** — a mobile-first, dark-mode, **Tamagotchi × Saints Row** habit-tracker RPG with a built-in financial Vault, a 4-block Turf War raid mini-game, and a live dark-mode Leaflet.js GPS map.

### 1. Core Technical Constraints
- **Single-file delivery:** One `index.html` containing all HTML, CSS, and vanilla ES6 JavaScript. No build step, no frameworks, no backend.
- **External dependency:** Load only Leaflet.js `1.9.4` CSS and JS from `unpkg.com` for the interactive map. Handle gracefully if offline.
- **Persistence:** Store all state in `localStorage` under key `pocket_syndicate_v2`.
- **Responsive shell:** Centered mobile container (`max-width: 440px`, `min-height: 100vh`) with sticky top header and fixed 4-tab bottom navigation (`Crib`, `Habits`, `Vault`, `Turf`).
- **Styling:** Dark theme with CSS custom properties:
  - `--bg: #0b0b12`
  - `--surface: #161622`
  - `--surface-2: #1f1f30`
  - `--accent: #9333ea` (neon purple)
  - `--green: #22c55e`, `--red: #ef4444`, `--yellow: #facc15`, `--blue: #38bdf8`
- **No native `alert()` / `confirm()` popups:** Use an inline toast notification system and a double-tap `"Sure?"` confirmation on the header Reset (`↺`) button.

### 2. Dual Theme Engine (Hot-Swappable)
Bake two themes into a `THEMES` object with a 1-click switcher (`Public` / `Founder`) in the top bar:
1. **`public` (Public Edition):**
   - Pet: `🦝 Alley Raccoon`
   - Crib tiers: `Leaky Basement` → `Neon Loft` → `Cyber Penthouse`
   - Stash tiers: `Taped Shoebox` → `Purple Safe` → `Gold Vault Door`
   - Blocks: `Downtown`, `The Park`, `Waterfront`, `Suburbs`
   - Pillars: `The Grind (Cash)`, `The Muscle (Stamina)`, `The Recharge (Shield)`
   - Rivals: `Doomscroll Mafia (#38bdf8)`, `Burnout Brigade (#ef4444)`, `Slump Syndicate (#94a3b8)`
   - Loot labels: `Street Drop`, `Park Stash`, `Trail Vault`
2. **`founders` (Founder's Edition):**
   - Pet: `👾 GN Crewneck Gremlin`
   - Crib tiers: `T420 on a Milk Crate` → `Nitro 5 Dual-Monitor Rig` → `Garage Numérique Penthouse`
   - Stash tiers: `Taped Ventoy Case` → `Matte Black Safe` → `VaultSec Gold Door`
   - Blocks: `The Atelier`, `The Lab`, `Riverwalk`, `Server Strip`
   - Pillars: `The Lab (Compute)`, `The Hustle (Cash)`, `The Fuel (Stamina)`
   - Default habits: `Godot commit / GEO CORE`, `Garage Numérique / repair task`, `Push/Pull/Legs calisthenics`
   - Rivals: `Scope Creep Syndicate (#facc15)`, `Burnout Brigade (#ef4444)`, `Corporate Cartel (#94a3b8)`
   - Loot labels: `Street Dead-Drop`, `Park Cache`, `Trail Boss Vault`

When switching themes, preserve player progress (`cash`, `ammo`, `cred`, `xp`, `level`, `turf`, `distanceWalked`, `nextChestAt`, `userCoords`) while swapping theme labels, pillars, bills, and defaults.

### 3. Five Screens (4 Bottom Tabs + Settings Gear in Header)

#### Top Header Bar
- Brand title: `POCKET SYNDICATE` with `V2` badge.
- Controls: `Public` pill button, `Founder` pill button, `⚙️` Settings button, `↺` Reset button (double-tap confirmation).

#### Tab 1: Crib (Home)
- Floating animated pet emoji (tappable for random dialogue + `+2 XP`).
- Displays active theme name, `Lv.{level}`, custom `petName`, current Crib tier badge (based on `cred`: `0` / `35` / `80`), XP progress bar (`0–100`), and pet speech bubble.
- Contextual alert banners:
  - **Pocket Jail:** Shown when `state.jailed === true` with quick jump to `Habits`.
  - **Unpaid Bills:** Shown when any bill in `Vault` is unpaid with quick jump to `Vault`.
- 3-column stat grid: `Cash ($)`, `Ammo`, `Cred`.
- Today's Momentum card showing `{doneToday}/{totalHabits} habits · {blocksHeld}/4 blocks` with a progress bar and a `Test Jail` / `Skip Bail` toggle button.

#### Tab 2: Habits
- List of daily habits tied to the active theme's 3 pillars.
- Checking a habit awards `+$25 Cash`, `+2 Ammo`, `+5 Cred`, and `+25 XP` (and automatically posts bail if in Pocket Jail). Unchecking reverses cash/ammo safely.
- Inline `+ Add Habit` form with title input, pillar selector dropdown, and Enter-key support.

#### Tab 3: Vault (Bills + Editable Savings)
- Segmented toggle at top: `Mandatory Bills` | `Savings Stash`.
- **Mandatory Bills:** Progress bar showing `$paid / $total`. Clicking a bill toggles `PAID`/`DUE` (`+$40 Cash`, `+15 Cred`, `+30 XP` when marked paid).
- **Savings Stash (Simplified & Directly Editable):**
  - Displays total saved across all buckets and the current Stash Tier badge (`0` / `600` / `1500`).
  - Each bucket renders directly editable `Saved $` and `Goal $` number inputs that immediately recalculate percentages, progress bars, and total saved on change.

#### Tab 4: Turf (Live Map + 4-Block Grid + Raid)
- **Live Leaflet.js Map:** Dark-mode filtered OpenStreetMap tile layer (`invert(100%) hue-rotate(190deg) brightness(85%) contrast(95%) saturate(110%)`), default center `[45.5017, -73.5673]`.
  - Purple player dot marker + 3 supply cache markers offset around current coordinates.
  - `Locate GPS` button using `navigator.geolocation.getCurrentPosition()`.
  - `Walk +50m` simulator button that nudges the marker and triggers loot chest drops every `100m` (`common`, `rare`, `epic`).
- **4-Block Turf Control Grid:** 2×2 grid showing each block as `HELD` (purple) or `CONTESTED` (red with a direct `Raid` button).
- **30-Second Raid Mini-Game:**
  - Triggered on a specific contested block or randomly.
  - Displays rival emoji/name/color, countdown timer, HP bar (`100 + (level-1)*15`), and combo counter.
  - `SMACK 'EM` tap button triggers shake animation and deals `6 + min(ammo, 10) + floor(combo/5)` damage.
  - Winning flips the block purple and awards `+$75 Cash`, `+20 Cred`, and `+45 XP`.

#### Screen 5: Settings (`⚙️`)
- **Pet & Stats Override:** Editable `petName`, `cash`, `ammo`, and `cred` numeric inputs.
- **Edit Mandatory Bills:** Inline editable bill amounts, delete (`×`) button, and `+ Add Bill` form (`name` + `$ amount`).
- **Manage Habits:** List with delete (`×`) button.
- **Backup & Restore Save:** `Copy Save JSON` button (clipboard copy) and text input + `Load` button to restore any pasted save JSON.

### 4. Leveling System
- `gainXP(amount)` increments `state.xp`. Every `100 XP` levels up the player (`state.level++`), awards `+$50 Cash`, and fires a toast notification.
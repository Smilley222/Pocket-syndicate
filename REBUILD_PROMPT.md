# Pocket Syndicate V2 — Master Rebuild Prompt

Copy and paste the prompt below into any AI coding assistant (Gemini, Claude, ChatGPT, Cursor, Windsurf, etc.) to rebuild **Pocket Syndicate V2** from scratch as a self-contained single-file HTML5 app.

---

## Prompt

Build a complete, self-contained, single-file `index.html` prototype for **Pocket Syndicate V2** — a mobile-first, dark-mode, **Tamagotchi × Saints Row** habit-tracker RPG where daily habits prep a weekly heist aimed at one of your real savings goals, and unpaid bills in a built-in financial Vault raise heat. See `GAME_DESIGN.md` for the full loop and tuning.

### 1. Core Technical Constraints
- **Single-file delivery:** One `index.html` containing all HTML, CSS, and vanilla ES6 JavaScript. No build step, no frameworks, no backend.
- **No external dependencies:** No CDN scripts, no maps, no geolocation.
- **Persistence:** Store all state in `localStorage` under key `pocket_syndicate_v2`.
- **Responsive shell:** Centered mobile container (`max-width: 440px`, `min-height: 100vh`) with sticky top header and fixed 4-tab bottom navigation (`Crib`, `Habits`, `Vault`, `Heist`).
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
   - Prep names: `Intel`, `Muscle`, `Nerve`. Stages: `Case the joint`, `Haul the loot`, `Keep cool at the checkpoint`
   - Pillars: `The Grind (Cash)`, `The Muscle (Stamina)`, `The Recharge (Shield)`
   - Rivals: `Doomscroll Mafia (#38bdf8)`, `Burnout Brigade (#ef4444)`, `Slump Syndicate (#94a3b8)`
2. **`founders` (Founder's Edition):**
   - Pet: `👾 GN Crewneck Gremlin`
   - Crib tiers: `T420 on a Milk Crate` → `Nitro 5 Dual-Monitor Rig` → `Garage Numérique Penthouse`
   - Stash tiers: `Taped Ventoy Case` → `Matte Black Safe` → `VaultSec Gold Door`
   - Prep names: `Intel`, `Funding`, `Muscle`. Stages: `Crack the security`, `Bribe the guards`, `Make the getaway`
   - Pillars: `The Lab (Compute)`, `The Hustle (Cash)`, `The Fuel (Stamina)`
   - Default habits: `Godot commit / GEO CORE`, `Garage Numérique / repair task`, `Push/Pull/Legs calisthenics`
   - Rivals: `Scope Creep Syndicate (#facc15)`, `Burnout Brigade (#ef4444)`, `Corporate Cartel (#94a3b8)`

When switching themes, preserve player progress (`cash`, `cred`, `xp`, `level`, `heist`, `gear`, `record`) while swapping theme labels, pillars, bills, and defaults.

### 3. Five Screens (4 Bottom Tabs + Settings Gear in Header)

#### Top Header Bar
- Brand title: `POCKET SYNDICATE` with `V2` badge.
- Controls: `Public` pill button, `Founder` pill button, `⚙️` Settings button, `↺` Reset button (double-tap confirmation).

#### Tab 1: Crib (Home)
- Floating animated pet emoji with an evolution accessory (`🧢` Lv.1, `🕶️` Lv.3, `👑` Lv.6; bigger and glowier each stage) and a mood face badge. Tapping gives a heart and a line, plus `+2 XP` for the first 5 taps of the day.
- Mood (priority order): heist result (CLEAN = Celebrating, BOTCHED = Sulking), heat `>= 20` = Sweating, else morale `>= 75` Hyped, `>= 50` Happy, `>= 20` Chill, else Sleepy. Slow float when Sleepy, fast when Hyped or Celebrating.
- Morale `= 60 × habitsDone/habits + 10 × treats + 2 × pats` (resets daily), shown as a bar. It adds `round(morale/100 × 6)` % to every heist stage.
- `🍔 Treat` button: `$10`, up to 3 a day, `+5 XP`. `✏️ Customize` jumps to Settings.
- Species name and evolution name shown under the pet name; shows what the next form is and at what level. Evolution fires a toast.
- Displays active theme name, `Lv.{level}`, custom `petName`, current Crib tier badge (based on `cred`: `0` / `35` / `80`), XP progress bar (`0–100`), and pet speech bubble.
- Contextual banners: **Pick this week's job** (no target set), **It's heist day** (Sunday and not yet run), **Unpaid bills** (shows current heat).
- 3-column stat grid: `Cash ($)`, `Cred`, `Prep %`.
- This Week's Job card: target, countdown (`Heist in N days` / `Heist day` / `Done this week`), prep bar, heat, and a link to the Heist tab.

#### Tab 2: Habits
- List of daily habits tied to the active theme's 3 pillars. Each row shows its pillar and prep name.
- Checking a habit awards `+1 prep` to its pillar (until the week's heist has run), `+$15 Cash`, `+3 Cred`, `+20 XP`. Unchecking reverses it.
- Habits reset daily. Inline `+ Add Habit` form with title, pillar selector, and Enter-key support.

#### Tab 3: Vault (Bills + Editable Savings)
- Segmented toggle at top: `Mandatory Bills` | `Savings Stash`.
- **Mandatory Bills:** Progress bar showing `$paid / $total`. Clicking a bill toggles `PAID`/`DUE` (`+$40 Cash`, `+15 Cred`, `+30 XP` when marked paid). Unpaid bills create heat: `round(30 × unpaid / total)`.
- **Savings Stash:** total saved, Stash Tier badge (`0` / `600` / `1500`), and directly editable `Saved $` / `Goal $` inputs per bucket.

#### Tab 4: Heist (weekly payoff)
- Week runs Monday to Sunday (local time). On a new week, prep resets; an unrun heist with prep is logged as `MISSED` (no penalty).
- **Pick the Job:** every savings bucket is a job. Goal `< $500` = `Smash & Grab` (need 3 prep/pillar, base $150, 0 cred); `< $1,500` = `Inside Job` (4, $300, 35 cred); else `The Big Score` (5, $500, 80 cred). Can switch until the heist runs.
- **Prep & Odds:** per pillar, `prep/need` bar and odds `clamp(10 + 80×min(1, prep/need) + 8×gear + moraleBonus − heat, 5, 95)`. Shows a crew morale line under the bars.
- **Heat card** with a link to pay bills.
- **Pull the Heist** button, enabled only on Sunday (or with the Settings test unlock). Rolls 3 stages, saves the result immediately, then reveals stages one by one (~0.9s each).
- Payout by stages cleared: 0 `BOTCHED` (15% base, +0 cred, +15 XP), 1 `SCRAPED BY` (40%, +5, +25), 2 `GOT AWAY` (100%, +15, +50), 3 `CLEAN` (150%, +30, +80). On 2+ stages, nudge the player to put real money into that savings goal.
- **Crew Gear:** 3 tracks (one per pillar), 3 levels each at `$150 / $300 / $450`, each level `+8%` odds.
- **Heist Record:** last 6 heists with week, grade and cash.

#### Screen 5: Settings (`⚙️`)
- **Pet & Stats Override:** Editable `petName`, `cash`, and `cred` numeric inputs, plus a 6-button species picker per theme (looks only, saved per theme).
- **Edit Mandatory Bills:** Inline editable bill amounts, delete (`×`) button, and `+ Add Bill` form (`name` + `$ amount`).
- **Manage Habits:** List with delete (`×`) button.
- **Heist Testing:** `Unlock heist today` toggle and `Replay this week` (undoes the last payout and clears the result).
- **Backup & Restore Save:** `Copy Save JSON` button (clipboard copy) and text input + `Load` button to restore any pasted save JSON.

### 4. Leveling System
- `gainXP(amount)` increments `state.xp`. Every `100 XP` levels up the player (`state.level++`), awards `+$50 Cash`, and fires a toast notification.
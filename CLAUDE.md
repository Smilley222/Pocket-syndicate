# CLAUDE.md: Pocket Syndicate

Phone-first habit RPG. Daily quests prep a weekly heist, real bills add heat, Sunday is heist day.
Personal project for GEO, not a product. Don't pitch monetization.

Live: https://smilley222.github.io/Pocket-syndicate/ (GitHub Pages, served from `main`)

## How to work with GEO

- Short and action-first. Do the thing, then say what changed in a few lines.
- One change at a time. Park extra ideas in a list, don't build them.
- Push back on weak ideas and say why.
- A small sketch beats a paragraph.

## Hard rules

1. **One file.** All HTML, CSS and JS live in `index.html`. Vanilla JS, no framework, no build step.
2. **No network.** No CDNs, APIs or trackers. Fonts and sprites are embedded as base64.
3. **Never break a save.** Read "Save data" before touching state.
4. **`main` is live.** Work on a branch and open a PR. GEO merges.
5. **The repo is public.** No real bills, savings, names, save files or keys in code, docs or commits.
6. **Never punish a missed day.** It costs prep and nothing else.

## Map of index.html

```
<style>   tokens in :root, then components
<script>  helpers → heist tuning → pet tuning → STATS / STARTERS / SPRITES
          → THEMES → state (fresh, normalize, load, save) → game logic
          → heist math → renderers → render() → actions → listeners → boot
```

- Find sections with `grep -n '/\* ------' index.html`.
- The `@font-face` and `SPRITES` lines are 10,000+ characters of base64. Read with `cut -c1-300 index.html` and never print or retype them.

## How the code fits together

```
tap [data-act="x"] → actions.x(el) → change state → save() → render()
```

- New button: add `data-act="name"` and a matching function in `actions`. No inline handlers.
- Renderers build HTML strings. Wrap anything the user typed in `esc()`.
- Savings inputs use `patchSavings()` instead of a full render, so typing doesn't lose focus.
- Messages go through `toast()`. No `alert()` or `confirm()`. Wiping the save needs a second tap.
- Balance numbers stay in the constants at the top (`JOBS`, `PAYOUT`, `GEAR_COST`, `HABIT_REWARD`, `XP_CURVE`). No magic numbers in logic.
- Four stats, always in this order: `0 STR, 1 VIT, 2 MIND, 3 SPIRIT`. Prep, gear, odds and heist stages all use that index. In code a stat is still called `pillar`.
- Two themes, `public` and `founders`. They change names and flavor only. Add any new text to both.
- `setDone()` gives and takes back quest rewards. Anything added to one side must be reversed on the other.
- `runHeist()` saves the result before the reveal, so a refresh can't re-roll. Keep it that way.

## Save data

Stored in `localStorage` under `pocket_syndicate_v2`. Don't rename the key.

- **New field:** add it to `fresh()` and `normalize()`. `normalize()` drops anything it doesn't know, so a field added in one place vanishes on reload.
- **New field on a quest, bill or savings goal:** add it to `themeData()` and to `cleanData()` inside `normalize()`.
- **New per-theme field:** also add it to `switchTheme()`.
- **Don't just bump `v`.** `normalize()` treats every `v` except 3 as the old 3-pillar save, so `v: 4` shuffles gear and adds the starter quests twice. Change that check first.
- Heist grade names are cut to 12 characters on load.
- Use `today()`, `isoDay()` and `weekOf()` for dates. They use local time. `toISOString()` is UTC and flips the day in the evening.

## Look

- Lockdown Legend palette: the 16 warm retro colors in Lockdown's `palette.json`, the same ones the hero sprites are drawn in. Use the `:root` tokens, not raw hex.
- Stat colors `--str --vit --mind --spirit` are for frames, icons and bars. Small text uses the lifted versions `--red --green --blue --yellow` (in JS, `STATS[i].hi`), so it stays readable.
- Mockup look: square 2px frames, a small colored caps label over each card, the hero in a dark inset box. Pixel font for headings and numbers.
- Phone first: 390px wide, one thumb, tap targets 44px or bigger, no sideways scroll.
- Hero stages by day: Shut-in 1, Rookie 3, Trained 30, Veteran 75, Legend 105. Class locks on day 30.

## Run and check

```bash
python3 -m http.server 8080     # open http://localhost:8080

# syntax check for the inline script
sed -n '/^<script>$/,/^<\/script>$/p' index.html | sed '1d;$d' | node --check -
```

`window.__ps.state` and `window.__ps.ui` are readable in the console. Settings has "Unlock heist today" for testing on any day.

Before calling it done, at 390x844 with touch:

- [ ] All 4 tabs and Settings open with no console errors
- [ ] Finish a quest, undo it: cash, cred, XP, level and prep are back where they started
- [ ] Reload: nothing lost
- [ ] An older save still loads
- [ ] Both themes work
- [ ] Heist runs, and a refresh mid-reveal keeps the result

Say what you didn't test. A headless browser is not an iPhone.

## Docs

If docs and code disagree, **`index.html` wins**.

- `GAME_DESIGN.md`: the why. Its "Update: hero and quests" section replaces the older parts above it. Update it when a design decision changes.
- `README.md`, `ARCHITECTURE.md`, `THEMES_SPEC.md`, `REBUILD_PROMPT.md`: still describe the old 3-pillar game. Don't build from them until they're updated.

## Already decided, don't bring back

- GPS map, walk-for-loot, Leaflet
- Pocket Jail, losing turf, ammo, tap raids
- AI coach (GitHub Pages has no server)

## Next up

Energy, history, mood and notes, offline install.

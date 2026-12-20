# Pocket Syndicate V2 — Architecture & Roadmap

## State Schema (`localStorage["pocket_syndicate_v2"]`)

```json
{
  "theme": "founders",
  "petName": "Gizmo",
  "cash": 120,
  "cred": 15,
  "xp": 0,
  "level": 1,
  "lastDay": "2026-12-20",
  "heist": {
    "week": "2026-12-14",
    "targetId": "k3j2h1a",
    "prep": [3, 2, 4],
    "ran": false,
    "result": null
  },
  "gear": [1, 0, 0],
  "record": [{ "week": "2026-12-07", "name": "Repair Starter Kit", "grade": "GOT AWAY", "cash": 300 }],
  "habits": [{ "id": "a1", "title": "Godot commit / GEO CORE", "pillar": 0, "done": false }],
  "bills": [{ "id": "b1", "name": "Rent", "amount": 850, "paid": false }],
  "buckets": [{ "id": "k3j2h1a", "name": "Repair Starter Kit", "saved": 120, "goal": 600 }],
  "stash": { "public": { "petName": "...", "habits": [], "bills": [], "buckets": [], "day": "..." } }
}
```

- `heist.week` is the Monday of the current week (local time). When it changes, prep resets and an unrun heist with prep is logged as `MISSED`.
- `heist.result` is written before the stage reveal so a refresh can't re-roll.
- `stash` holds the inactive theme's habits, bills and buckets. Cash, cred, XP, heist, gear and record are shared across themes.
- Older saves (with `ammo`, `turf`, `jailed`, `userCoords`, etc.) load fine; those fields are dropped.

## Progression Thresholds
| System | Tier 1 | Tier 2 | Tier 3 |
| :--- | :--- | :--- | :--- |
| **Crib Tier** (by `cred`) | `< 35` | `>= 35` | `>= 80` |
| **Job Tier** (by bucket goal, unlocked by `cred`) | `< $500`, 0 cred | `< $1,500`, 35 cred | `>= $1,500`, 80 cred |
| **Stash Tier** (by total saved) | `< $600` | `>= $600` | `>= $1,500` |
| **Gear** (per pillar) | $150 | $300 | $450 |
| **Player Level** (by `xp`) | `+1` level every `100 XP` (`+$50` bonus) | — | — |

## Heist Formulas
$$\text{odds}_i = \text{clamp}\left(10 + 80 \cdot \min\left(1, \frac{\text{prep}_i}{\text{need}}\right) + 8 \cdot \text{gear}_i - \text{heat},\ 5,\ 95\right)$$

$$\text{heat} = \text{round}\left(30 \cdot \frac{\text{unpaid bill total}}{\text{all bill total}}\right)$$

Tuning constants live at the top of the script: `JOBS`, `PAYOUT`, `GEAR_COST`, `GEAR_BONUS`, `HEAT_MAX`, `HABIT_REWARD`.

## Roadmap (Next Upgrades)
1. **PWA Installability:** `manifest.json` + a small service worker for home-screen install and offline use.
2. **Monthly bill reset:** Mark bills due again at the start of each month so heat comes back.
3. **Heist reactions:** Pet mood and lines that react to the last heist result for a few days.
4. **External Theme Importer:** Load `themes/*.json` from Settings.
5. **Procedural Audio:** Small Web Audio clicks and a heist reveal sting.
6. **GEO Arcade link:** Shared cred or unlocks across GEO Arcade games.

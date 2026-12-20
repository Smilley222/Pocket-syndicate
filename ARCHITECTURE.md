# Pocket Syndicate V2 — Architecture & Roadmap

## State Schema (`localStorage["pocket_syndicate_v2"]`)

```json
{
  "themeId": "founders",
  "petName": "GN Crewneck Gremlin",
  "cash": 120,
  "ammo": 4,
  "cred": 15,
  "xp": 0,
  "level": 1,
  "jailed": false,
  "turf": [true, true, false, false],
  "distanceWalked": 0,
  "nextChestAt": 100,
  "userCoords": [45.5017, -73.5673],
  "petMsg": "Pick one lane before I spin up another repo.",
  "habits": [{ "id": "f1", "title": "Godot commit / GEO CORE", "pillar": "lab", "done": false }],
  "bills": [{ "id": "rent", "name": "Rent", "gameLabel": "HQ Safe House", "amount": 950, "paid": false }],
  "stash": [{ "id": "bunker", "name": "Emergency Bunker", "saved": 400, "target": 2000, "color": "#22c55e" }]
}
```

## Progression Thresholds
| System | Tier 1 | Tier 2 | Tier 3 |
| :--- | :--- | :--- | :--- |
| **Crib Tier** (by `cred`) | `< 35` | `>= 35` | `>= 80` |
| **Stash Tier** (by total saved) | `< $600` | `>= $600` | `>= $1,500` |
| **Player Level** (by `xp`) | `+1` level every `100 XP` (`+$50` bonus) | — | — |

## Raid Damage Formula
$$\text{damagePerTap} = 6 + \min(\text{ammo}, 10) + \left\lfloor \frac{\text{combo}}{5} \right\rfloor$$

Boss HP scales with player level:
$$\text{maxHP} = 100 + (\text{level} - 1) \times 15$$

## V3 Roadmap (Next Upgrades)
1. **External Theme Importer:** Load standalone `themes/public.json` and `themes/founders.json` files via `<input type="file" accept=".json">` inside Settings.
2. **Real-World Chest Geofencing:** Calculate Haversine distance to Overpass API park/trail caches (`leisure=park`, `sport=*`) cached per neighborhood in `localStorage`, unlocking a **Breach Cache** button within `100m`.
3. **PWA Installability:** Add `manifest.json` + lightweight Service Worker (`sw.js`) for app-shell offline caching and home-screen install.
4. **Daily Auto-Reset:** Compare `lastResetDate` against today's ISO date on load to reset daily habits cleanly while keeping monthly bills intact.
5. **Procedural Audio:** Add lightweight click/win/hit synth feedback with Tone.js or Web Audio API.
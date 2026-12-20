# Pocket Syndicate — Theme Packs Specification

Both themes use the exact same structure and can be split into standalone `themes/public.json` and `themes/founders.json` files when moving from single-file prototype to PWA.

---

## `themes/public.json`

```json
{
  "id": "public",
  "name": "Public Edition",
  "petEmoji": "🦝",
  "petName": "Alley Raccoon",
  "cribTiers": ["Leaky Basement", "Neon Loft", "Cyber Penthouse"],
  "stashTiers": ["Taped Shoebox", "Purple Safe", "Gold Vault Door"],
  "blocks": ["Downtown", "The Park", "Waterfront", "Suburbs"],
  "pillars": [
    { "id": "grind", "label": "The Grind", "currency": "Cash", "color": "#a855f7" },
    { "id": "muscle", "label": "The Muscle", "currency": "Stamina", "color": "#22c55e" },
    { "id": "recharge", "label": "The Recharge", "currency": "Shield", "color": "#38bdf8" }
  ],
  "defaultHabits": [
    { "id": "h1", "title": "Deep work session", "pillar": "grind", "done": false },
    { "id": "h2", "title": "Workout / 20m walk", "pillar": "muscle", "done": false },
    { "id": "h3", "title": "No doomscroll before bed", "pillar": "recharge", "done": false }
  ],
  "bills": [
    { "id": "rent", "name": "Rent", "gameLabel": "HQ Safe House", "amount": 950, "paid": false },
    { "id": "food", "name": "Food", "gameLabel": "Crew Rations", "amount": 300, "paid": false },
    { "id": "phone", "name": "Phone", "gameLabel": "Comms & Burner", "amount": 60, "paid": false },
    { "id": "util", "name": "Utilities", "gameLabel": "Grid & Power", "amount": 90, "paid": false }
  ],
  "stash": [
    { "id": "bunker", "name": "Emergency Bunker", "saved": 250, "target": 1000, "color": "#22c55e" },
    { "id": "heist", "name": "Heist Target", "saved": 100, "target": 500, "color": "#a855f7" },
    { "id": "slush", "name": "Slush Fund", "saved": 40, "target": 200, "color": "#38bdf8" }
  ],
  "rivals": [
    { "id": "doom", "name": "Doomscroll Mafia", "color": "#38bdf8", "emoji": "📱" },
    { "id": "burn", "name": "Burnout Brigade", "color": "#ef4444", "emoji": "⚡" },
    { "id": "slump", "name": "Slump Syndicate", "color": "#94a3b8", "emoji": "🛋️" }
  ],
  "lootLabels": { "common": "Street Drop", "rare": "Park Stash", "epic": "Trail Vault" },
  "dialogs": {
    "tap": ["Yo boss, what's the play?", "Stay off the phone, we're taking the block.", "Ready to raid whenever you are."],
    "jail": "Boss, I got locked up for vibing too hard. Check off 1 habit to post bail.",
    "raidWin": "Block flipped purple. Crew is eating good tonight."
  }
}
```

---

## `themes/founders.json`

```json
{
  "id": "founders",
  "name": "Founder's Edition",
  "petEmoji": "👾",
  "petName": "GN Crewneck Gremlin",
  "cribTiers": ["T420 on a Milk Crate", "Nitro 5 Dual-Monitor Rig", "Garage Numérique Penthouse"],
  "stashTiers": ["Taped Ventoy Case", "Matte Black Safe", "VaultSec Gold Door"],
  "blocks": ["The Atelier", "The Lab", "Riverwalk", "Server Strip"],
  "pillars": [
    { "id": "lab", "label": "The Lab", "currency": "Compute", "color": "#a855f7" },
    { "id": "hustle", "label": "The Hustle", "currency": "Cash", "color": "#22c55e" },
    { "id": "fuel", "label": "The Fuel", "currency": "Stamina", "color": "#38bdf8" }
  ],
  "defaultHabits": [
    { "id": "f1", "title": "Godot commit / GEO CORE", "pillar": "lab", "done": false },
    { "id": "f2", "title": "Garage Numérique / repair task", "pillar": "hustle", "done": false },
    { "id": "f3", "title": "Push/Pull/Legs calisthenics", "pillar": "fuel", "done": false }
  ],
  "bills": [
    { "id": "rent", "name": "Rent", "gameLabel": "HQ Safe House", "amount": 950, "paid": false },
    { "id": "food", "name": "Food", "gameLabel": "Crew Rations", "amount": 300, "paid": false },
    { "id": "phone", "name": "Phone / Internet", "gameLabel": "Comms & VMedia Line", "amount": 85, "paid": false },
    { "id": "util", "name": "Utilities", "gameLabel": "Grid & Rig Power", "amount": 90, "paid": false }
  ],
  "stash": [
    { "id": "bunker", "name": "Emergency Bunker", "saved": 400, "target": 2000, "color": "#22c55e" },
    { "id": "heist", "name": "Sim Rig & Gear", "saved": 150, "target": 800, "color": "#a855f7" },
    { "id": "slush", "name": "GN Merch & Slush", "saved": 60, "target": 300, "color": "#38bdf8" }
  ],
  "rivals": [
    { "id": "scope", "name": "Scope Creep Syndicate", "color": "#facc15", "emoji": "📋" },
    { "id": "burn", "name": "Burnout Brigade", "color": "#ef4444", "emoji": "🥤" },
    { "id": "corp", "name": "Corporate Cartel", "color": "#94a3b8", "emoji": "💼" }
  ],
  "lootLabels": { "common": "Street Dead-Drop", "rare": "Park Cache", "epic": "Trail Boss Vault" },
  "dialogs": {
    "tap": ["Pick one lane before I spin up another repo.", "Nitro 5 fans are humming. Let's ship.", "Purple turf stays locked down today."],
    "jail": "Boss, I got locked up for spinning up another side project. Ship 1 habit to post bail.",
    "raidWin": "Block flipped Garage Numérique purple. Crew is eating good tonight."
  }
}
```
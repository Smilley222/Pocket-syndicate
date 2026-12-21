# Pocket Syndicate — Theme Packs Specification

Themes only change names and flavor; the heist loop is identical. `prep` and `stages` are indexed by pillar (0-2). `evo` names the three pet forms (Lv.1, 3, 6). `petChoices` is the species picker; the first entry is the default. `rivals` are the heist marks, indexed by job tier. Both themes use the exact same structure and can be split into standalone `themes/public.json` and `themes/founders.json` files when moving from single-file prototype to PWA.

---

## `themes/public.json`

```json
{
  "id": "public",
  "name": "Public Edition",
  "petEmoji": "🦝",
  "petName": "Alley Raccoon",
  "evo": ["Alley Rookie", "Block Enforcer", "Street Boss"],
  "petChoices": ["🦝 Alley Raccoon", "🐀 Sewer Rat", "🐈‍⬛ Alley Cat", "🦊 Rooftop Fox", "🐺 Lone Wolf", "🦇 Night Bat"],
  "cribTiers": ["Leaky Basement", "Neon Loft", "Cyber Penthouse"],
  "stashTiers": ["Taped Shoebox", "Purple Safe", "Gold Vault Door"],
  "prep": ["Intel", "Muscle", "Nerve"],
  "stages": ["Case the joint", "Haul the loot", "Keep cool at the checkpoint"],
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
  "dialogs": {
    "tap": ["Yo boss, what's the play?", "Every habit is prep. Sunday we cash in.", "Stay off the phone, we've got a job to plan."]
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
  "evo": ["Side-Project Gremlin", "Shipping Enforcer", "Syndicate Founder"],
  "petChoices": ["👾 GN Crewneck Gremlin", "🤖 Rig Bot", "🦾 Cyber Paw", "🐙 Scope Octopus", "👻 Ghost in the Machine", "🦖 Legacy Code Rex"],
  "cribTiers": ["T420 on a Milk Crate", "Nitro 5 Dual-Monitor Rig", "Garage Numérique Penthouse"],
  "stashTiers": ["Taped Ventoy Case", "Matte Black Safe", "VaultSec Gold Door"],
  "prep": ["Intel", "Funding", "Muscle"],
  "stages": ["Crack the security", "Bribe the guards", "Make the getaway"],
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
  "dialogs": {
    "tap": ["Pick one lane before I spin up another repo.", "Nitro 5 fans are humming. Let's ship.", "Scope creep is sniffing around our plans, boss."]
  }
}
```
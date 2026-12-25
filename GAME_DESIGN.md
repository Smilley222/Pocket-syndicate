# Pocket Syndicate: Game Design

Living design doc for the concept and core loop. Update it whenever a design decision changes.

## Pitch

A pocket crime crew that runs on your real life. Your daily habits are prep work, your bills set how much heat is on you, and every Sunday the crew pulls a heist aimed at one of your real savings goals.

Tamagotchi × Saints Row, built around a weekly rhythm instead of a daily guilt trip.

## Design pillars

1. **Every habit is prep.** Checking a habit should feel like it moves something visible toward a payoff, not like it just adds to a counter.
2. **The week is the unit.** One bad day costs a bit of prep, not your progress. The game never punishes you for missing a day.
3. **Real money stays real.** The Vault holds your actual bills and savings goals. The game reacts to them (heat, heist targets) but never pretends game cash is real cash.
4. **Light enough for a phone.** One-thumb, single file, nothing to install, works offline.

## Core loop

```
Mon ─ pick the job (a savings goal)
 │
Mon–Sun ─ check habits ──► +1 prep in that pillar, plus cash/cred/XP
 │         pay bills ─────► heat goes down
 │         spend cash ────► gear (permanent odds bonus)
 │
Sun ─ pull the heist ─► 3 stages, one per pillar ─► payout + record
 │
Mon ─ prep resets, new week
```

### Daily (about 30 seconds)
- Check off habits. Each habit belongs to one of the theme's 3 pillars and adds **+1 prep** to that pillar for the week.
- Habit reward: **+$15 cash, +3 cred, +20 XP**. Unchecking reverses it.
- Tap the pet (the crew planner). Half the time it comments on your weakest pillar.

### Weekly (the payoff)
- **Pick the job.** Each savings bucket in the Vault is a possible job. Its goal size sets the job tier:

  | Tier | Savings goal | Prep needed per pillar | Base payout | Cred to unlock |
  | :--- | :--- | :--- | :--- | :--- |
  | 🥉 Smash & Grab | under $500 | 3 | $150 | 0 |
  | 🥈 Inside Job | $500 to $1,499 | 4 | $300 | 35 |
  | 🥇 The Big Score | $1,500 and up | 5 | $500 | 80 |

  You can switch jobs any time before the heist runs. Prep is kept per pillar, so switching doesn't throw anything away.
- **Heist day is Sunday.** The run button is locked on other days (Settings has a test unlock).
- **Three stages, one per pillar.** Stage odds:

  `odds = clamp(10 + 80 × prepFill + 8 × gearLevel + moraleBonus − heat, 5, 95)`

  where `prepFill = min(1, prep / prepNeeded)`.
- **Payout by stages cleared:**

  | Cleared | Grade | Cash | Cred | XP |
  | :--- | :--- | :--- | :--- | :--- |
  | 0 | BOTCHED | 15% of base | 0 | 15 |
  | 1 | SCRAPED BY | 40% of base | 5 | 25 |
  | 2 | GOT AWAY | 100% of base | 15 | 50 |
  | 3 | CLEAN | 150% of base | 30 | 80 |

  Even a botched heist pays something. On 2+ stages the game nudges you to put real money into that savings goal.
- The roll is locked in before the reveal, so refreshing can't re-roll. One heist per week.
- If the week ends without a heist and you had prep, it's logged as **MISSED** with no penalty.

### Heat (how the Vault feeds the game)
- `heat = round(unpaidBillAmount / totalBillAmount × 30)`, so 0 to 30.
- Heat comes straight off every stage's odds. Paying bills is the way to cool off.
- Paying a bill also gives +$40, +15 cred and +30 XP.

### The pet (crew planner)
The pet is the face of the crew. It never dies, starves or runs away. Looking after it helps, and ignoring it costs nothing.

- **Evolution by level.** The look changes at Lv.1, Lv.3 and Lv.6 with a new accessory (🧢, 🕶️, 👑), a bigger size and a stronger glow. Names are themed, for example Alley Rookie → Block Enforcer → Street Boss. An evolution toast fires when you cross a threshold.
- **Mood.** Shown as a face on the pet and a label. It's worked out from the game, not a timer. Priority order:
  1. This week's heist result: CLEAN = Celebrating, BOTCHED = Sulking (until Monday).
  2. Heat 20 or more = Sweating.
  3. Otherwise today's morale: 75+ Hyped, 50+ Happy, 20+ Chill, below that Sleepy.
- **Morale (0 to 100, resets daily).** `morale = 60 × (habits done today / habits) + 10 × treats + 2 × pats`.
  Morale gives up to **+6% on every heist stage**: `moraleBonus = round(morale / 100 × 6)`.
- **Care.**
  - **Pats:** tap the pet. The first 5 each day give +2 XP and add morale. After that it just reacts.
  - **Treat:** $10, up to 3 a day, +5 XP and +10 morale each. This is a small cash sink.
- **Customize.** In Settings you can rename the pet and pick a species (6 per theme). Species is looks only. The choice is saved per theme.

### Sinks and progression
- **Cash** buys **treats** and **crew gear**: 3 tracks (one per pillar), 3 levels each, costing $150 / $300 / $450. Each level is +8% on that stage, forever.
- **Cred** unlocks bigger jobs and raises the Crib tier (0 / 35 / 80).
- **XP** levels the player (+$50 per level).
- **Heist record** shows the last heists with grade and payout.

## Themes

Themes only change names and flavor. The loop is the same.

| | Public | Founder's |
| :--- | :--- | :--- |
| Pillars | The Grind / The Muscle / The Recharge | The Lab / The Hustle / The Fuel |
| Prep names | Intel / Muscle / Nerve | Intel / Funding / Muscle |
| Stages | Case the joint / Haul the loot / Keep cool at the checkpoint | Crack the security / Bribe the guards / Make the getaway |
| Marks (by job tier) | Doomscroll Mafia / Burnout Brigade / Slump Syndicate | Scope Creep Syndicate / Burnout Brigade / Corporate Cartel |

## Removed (and why)

- **GPS map, walk-for-loot, Leaflet.** Too much complexity for what it added. Don't bring it back.
- **Pocket Jail and losing turf.** Punishing a missed day makes people quit habit apps. A missed day now just means less prep.
- **Ammo and the tap raid.** Ammo never got spent, and mash-to-win raids didn't connect to habits.

## Open questions

- Should bills reset monthly on their own (so heat comes back each month)?
- Should the pet have more care actions (play, train), or stay light?
- Should pet species ever unlock by level or cred instead of being free to pick?
- Is Sunday-only too strict? An option is "any day once all prep bars are full".
- Should a CLEAN streak across weeks give a bonus?
- How does Pocket Syndicate connect to GEO Arcade (shared cred, cross-game unlocks)?

## Update: hero and quests (from Lockdown Legend, step 1)

This replaces the habit and 3-pillar details above.

- Habits are now **quests**: checkbox or daily rep total (+5 / +10 / -5).
- Four stats (STR, VIT, MIND, SPIRIT) replace the 3 pillars. The heist has 4 stages and 5 grades.
- A finished quest: +1 prep, +$5, +1 cred, +15 XP (checkbox) or +20 XP (reps). Undo takes it all back.
- A pixel hero sits on the Quests tab. Stages by day: Shut-in 1, Rookie 3, Trained 30, Veteran 75, Legend 105.
- Class is locked on day 30 from the share of quests finished per stat (within 10% = Wanderer).
- XP per level follows Lockdown's curve: 100, +50 each level, capped at 1050.
- Visual style: Lockdown palette, Pixelify Sans, square icon quest cards.
- Old saves are converted on load (same save key). Nine starter quests are added.

**Look, step 2:** the whole game now uses Lockdown Legend's own palette (warm brown, amber, and red / green / blue / gold for the four stats), so the UI matches the hero sprites. Cards follow Lockdown's mockups: square 2px frames in the stat color with a small caps label. The hero sits in a dark inset box with "Current form / Next milestone / Final form" cards under it. Lockdown's app icon is the page icon.

Still to port: energy, history, mood/notes, offline install.

**Backup:** Settings can download the save as a file and restore from it. Crib shows a reminder after 7 days without a backup file.

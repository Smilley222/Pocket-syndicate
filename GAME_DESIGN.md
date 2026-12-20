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

  `odds = clamp(10 + 80 × prepFill + 8 × gearLevel − heat, 5, 95)`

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

### Sinks and progression
- **Cash** buys **crew gear**: 3 tracks (one per pillar), 3 levels each, costing $150 / $300 / $450. Each level is +8% on that stage, forever.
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
- Should the pet react to the heist result (celebrate or sulk for a few days)?
- Is Sunday-only too strict? An option is "any day once all prep bars are full".
- Should a CLEAN streak across weeks give a bonus?
- How does Pocket Syndicate connect to GEO Arcade (shared cred, cross-game unlocks)?

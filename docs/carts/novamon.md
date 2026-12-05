# Novamon Gym Challenge

**Cart id:** `novamon` · **Title:** Novamon Gym Challenge · **Shelf:** Arcade · **Orientation:** portrait ·
**Status:** spec, draft 2 (November 29, 2026). It replaces the gym-manager draft 1, which is in git history.

Novamon Gym Challenge is a short roguelite auto-battler for NOVA Mobile. You're a new trainer who sets out to beat 8
gyms in a row, ending with the Champion. Before each gym you **draft**: pick 1 of 3 cards (a new mon, training, a held
item or a new move). The battles play themselves. Your skill is in what you draft, which items you give to which mons,
and the order your team fights in. The next gym's type is always shown in advance, so the core skill is drafting
counters. Losing a gym ends the run, and your score is the number of badges you won.

- **A run takes 10 to 15 minutes.**
- **The Daily Challenge** gives everyone the same run each day, using a seed made from the date. Family and friends
  can compare badges with a share card in the style of Wordle. No server is needed.

This document is written for the implementer. Every number in it is a starting value, and all of them live in one
`CONFIG` object (section 12).

---

## Contents

1. Platform fit and architecture
2. A run, step by step
3. Types
4. Mons and species
5. Moves
6. Held items
7. The battle engine
8. Gyms and the Champion
9. Drafting
10. Daily Challenge, free runs and unlocks
11. Screens and controls
12. Configuration constants
13. Save data
14. Art and audio
15. Build phases
16. Tests and balance checks

---

## 1. Platform fit and architecture

The cart follows the pattern of `italian-tutor` and `music-tutor`: the rules are a pure, deterministic JavaScript
module, and the interface is a DOM page.

```
carts/novamon/
  game.json            manifest (SPEC 9.2): "shelf": "Arcade", "orientations": ["portrait"]
  code.js              the rules: pure exported functions, no DOM, no Math.random, no Date
  assets/data.mjs      static data: CONFIG, type chart, species, moves, items, names
  assets/...           pictures and sounds (section 14)
play/novamon/
  index.html           the link page (SPEC 9.6) and the app shell
  novamon.css
  novamon.mjs          the interface: screens, input, save and load, animation
  audio.mjs            Web Audio synth music and effects, like the other carts
tests/novamon.test.mjs node:test tests (section 16)
docs/carts/novamon.md  this spec
```

Rules for `code.js`:

- **Pure functions over a plain JSON run state.** For example:
  - `newRun({ seed, mode })` returns a run
  - `pickStarter(run, i)` and `draft(run, choice)` return a new run
  - `fightGym(run)` returns `{ run, battle }`
  - `simulateBattle(teamA, teamB, seed)` returns `{ winner, events }`
- **All randomness comes from a seeded generator kept in the run** (`run.rng`, a 32-bit sfc32 or mulberry32 state).
  There are no `Math.random`, `Date`, `fetch` or other network APIs (SPEC 13.2).
- **Each battle has its own seed:** `hash(run.seed, gymIndex)`. The battle viewer replays a fight by running the
  simulation again from that seed and the two team snapshots. Battle logs are never saved.
- **The Daily Challenge's date is the only use of the clock.** The interface reads the local date and passes it in as
  a string (section 10).

The interface (`novamon.mjs`) holds no rules. It calls `code.js`, renders and animates the result, and saves.

---

## 2. A run, step by step

```
Starter pick → Route 1 (2 drafts) → Gym 1 → Route 2 (2 drafts) → Gym 2 → … → Route 8 (2 drafts) → Champion
```

1. **Starter pick.** Choose 1 of 3 starter mons of different types, all level 3. The run then adds a second mon for
   free: a level 2 Normal type, picked at random.
2. **A route** is 2 **draft** steps. At each one you pick 1 of 3 cards (section 9). Before every route, the **next
   gym's** type, leader, number of mons and level are shown.
3. **The team screen** is open at any time on a route. Reorder the team (the battle order), give and move held items,
   and look at your mons.
4. **The gym battle** is automatic (section 7). If you win, you get the badge, the whole team gains a level (section
   4.3) and is fully healed, and the next route begins. If you lose, the run is over.
5. **Gym 8 is the Champion.** Beating them wins the run with 8/8 badges.

- **Team size:** up to `CONFIG.maxTeam` = 6 mons. Every mon on the team fights, in team order.
- **Health:** mons are fully healed after every gym. There's no health to manage between fights.

---

## 3. Types

There are 15 types: Normal, Fire, Water, Electric, Grass, Ice, Fighting, Poison, Ground, Flying, Psychic, Bug, Rock,
Ghost, Dragon.

The multiplier is looked up by **attacking move type** against **defending mon type**. Anything not listed is 1×.
"Immune" matchups are 0.25× rather than 0, so no battle can stall.

| Attacking type | 2× against | 0.5× against | 0.25× against |
|---|---|---|---|
| Normal | none | Rock | Ghost |
| Fire | Grass, Ice, Bug | Fire, Water, Rock, Dragon | none |
| Water | Fire, Ground, Rock | Water, Grass, Dragon | none |
| Electric | Water, Flying | Electric, Grass, Dragon | Ground |
| Grass | Water, Ground, Rock | Fire, Grass, Poison, Flying, Bug, Dragon | none |
| Ice | Grass, Ground, Flying, Dragon | Fire, Water, Ice | none |
| Fighting | Normal, Ice, Rock | Poison, Flying, Psychic, Bug | Ghost |
| Poison | Grass | Poison, Ground, Rock, Ghost | none |
| Ground | Fire, Electric, Poison, Rock | Grass, Bug | Flying |
| Flying | Grass, Fighting, Bug | Electric, Rock | none |
| Psychic | Fighting, Poison | Psychic | none |
| Bug | Grass, Psychic | Fire, Fighting, Poison, Flying, Ghost | none |
| Rock | Fire, Ice, Flying, Bug | Fighting, Ground | none |
| Ghost | Psychic, Ghost | none | Normal |
| Dragon | Dragon | none | none |

Store the chart as `TYPE_CHART[attacker][defender]` in `data.mjs`.

**Type colors**, for badges, cards, gym themes and move banners:

| Type | Color | Type | Color | Type | Color |
|---|---|---|---|---|---|
| Normal | `#A8A77A` | Ice | `#96D9D6` | Psychic | `#F95587` |
| Fire | `#EE8130` | Fighting | `#C22E28` | Bug | `#A6B91A` |
| Water | `#6390F0` | Poison | `#A33EA1` | Rock | `#B6A136` |
| Electric | `#F7D02C` | Ground | `#E2BF65` | Ghost | `#735797` |
| Grass | `#7AC74C` | Flying | `#A98FF3` | Dragon | `#6F35FC` |

---

## 4. Mons and species

### 4.1 Stats

A mon has **4 stats**:

- **HP** is its health.
- **Power** sets the damage it deals.
- **Guard** reduces the damage it takes.
- **Speed** decides who attacks first.

### 4.2 Species

- **What a species is:** a name, one type, base stats, two moves (section 5) and a picture. A **mon** is a species at a
  level, with a nickname and an optional held item.
- **How many:** 3 species per type, so **45** in all (the phase 1 minimum is 30, 2 per type). Each type's three
  follow the same rough roles:

| Role | HP | Power | Guard | Speed | Total |
|---|---|---|---|---|---|
| Bruiser | 34 | 13 | 9 | 8 | 64 |
| Tank | 42 | 9 | 13 | 6 | 70 |
| Striker | 26 | 14 | 7 | 14 | 61 |

- **Vary each species by ±2 per stat** so no two feel the same, and keep each species' total within ±3 of its role's
  total. The stat lines go in `data.mjs`.
- **Names:** the implementer names the species and draws them, for example a Fire Bruiser "Embercub", a Fire Striker
  "Pyrrot" and a Fire Tank "Cindrake".
- **Starters** are the Striker or Bruiser of Fire, Water and Grass. The trio is the same in every run until unlocks
  (section 10.3).

### 4.3 Levels

- **Stat at level L** = `round(base × (L + 4) / 5)`. Level 1 is the base, and level 6 is twice the base.
- **Levels** run from 1 to `CONFIG.maxLevel` = 30.
- **Level gains:**
  - **+1 level** for every mon on the team after each gym win, whether it fought or not
  - the **Training** draft card (section 9)
  - the **Coach's Whistle** item (section 6)
- **Mons offered in drafts** are at the run's **par level**, which goes up through the run (section 8).

---

## 5. Moves

- **Each mon has exactly 2 moves:** usually one of its own type and a second one of Normal or another type. Its
  species sets them, and a **Move Tutor** card can replace one (section 9).
- **A move has:** a name, a type, a power, and up to one **effect tag**.

| Tag | Effect |
|---|---|
| (none) | Plain damage |
| `first` | Always acts before moves without `first`, whatever the speeds. Power is lower to make up for it |
| `drain` | Heals the user by 50% of the damage dealt |
| `double` | Hits twice. Each hit is worked out on its own, and a hit can crit |
| `recoil` | High power, but the user takes 25% of the damage dealt |
| `guard` | After hitting, the user's Guard goes up 25% for the rest of the battle, up to 3 times |
| `stun` | 25% chance that the target skips its next move |

**Moves to start with.** The implementer can add more:

| Type | Move 1 (power, tag) | Move 2 (power, tag) |
|---|---|---|
| Normal | Tackle (40) | Quick Jab (30, first) |
| Fire | Ember Fang (45) | Blaze Rush (65, recoil) |
| Water | Tide Pulse (45) | Aqua Shield (35, guard) |
| Electric | Spark (40, stun) | Volt Dash (35, first) |
| Grass | Vine Lash (45) | Leech Bloom (40, drain) |
| Ice | Frost Bite (45) | Ice Shards (25, double) |
| Fighting | Brawl Punch (50) | Combo Kick (28, double) |
| Poison | Venom Sting (40, drain) | Sludge Toss (50) |
| Ground | Mud Slam (50) | Quake (65, recoil) |
| Flying | Gust (40) | Dive Strike (35, first) |
| Psychic | Psi Beam (50) | Mind Daze (35, stun) |
| Bug | Pincer (25, double) | Silk Guard (35, guard) |
| Rock | Rock Throw (50) | Boulder Crash (65, recoil) |
| Ghost | Shade Claw (45) | Haunt (35, stun) |
| Dragon | Drake Claw (50) | Wyrm Roar (40, guard) |

**Species move sets** are usually move 1 of the species' type plus one move suited to its role:

- **Strikers** get a `first` or `double` move.
- **Tanks** get a `guard` or `drain` move.
- **Bruisers** get a `recoil` move or a move of a second type for coverage, for example a Water Bruiser with Ice
  Shards.

---

## 6. Held items

Each mon can hold **one item**. Items come from draft cards and can be moved between mons on the team screen for free
while on a route.

| Item | Effect |
|---|---|
| **{Type} Charm** (one for each type) | +30% damage with moves of that type |
| Power Band | +20% Power |
| Iron Shell | +20% Guard |
| Swift Feather | +20% Speed |
| Hearty Snack | +20% HP |
| Quick Bell | This mon's first move of each battle acts as if it had `first` |
| Second Wind | Once per battle, a hit that would knock it out leaves it on 1 HP instead |
| Berry | Once per battle, heals 35% of max HP when its health drops below 50% |
| Lucky Clover | Chance of a critical hit ×3 |
| Spiky Coat | An attacker takes 15% of the damage it deals to this mon |
| Coach's Whistle | +1 extra level after each gym win |

---

## 7. The battle engine

A gym battle is **your team against the leader's team**. In each, the first conscious mon fights, and when a mon
faints the next in order comes in. The side that runs out of conscious mons loses. Health carries over within the
battle.

### 7.1 Each turn

1. **Both mons choose a move** (section 7.3).
2. **Order:**
   1. a move with `first` (or a mon with Quick Bell on its first move) goes before one without
   2. otherwise, the higher Speed goes first
   3. a tie is a coin flip from the battle's generator
3. **Each move hits.** There are no misses, apart from `stun` making a mon skip its move.
4. **If the target faints,** its move that turn is skipped, and the next mon comes in at the start of the next turn.

### 7.2 Damage

```
ratio  = (Power + 5) / (Guard + 5)        // effective stats, items and guard boosts included
base   = movePower × ratio × (level + 5) / 40
damage = base × STAB × typeMult × itemMult × variance × crit
STAB   = 1.25 if the move's type is the user's type
variance = 0.9 .. 1.0 (uniform)
crit   = 1.5 with chance 1/16 (×3 with Lucky Clover)
damage = max(1, round(damage))
```

Two equal mons with neutral types need about **5 hits** to finish each other at any level. A 2× move needs about 2.
That makes **type matchups the main lever**, which is the point of the game.

- **Turn cap:** `CONFIG.turnCap` = 30 turns for each pairing of two mons. When it's reached, the mon with the lower
  health fraction faints. If the fractions are equal, the slower one faints. The minimum of 1 damage and the cap mean
  every battle ends.

### 7.3 How a mon chooses its move

Each turn, a mon uses the move with the highest **expected value** against the current opponent:

- `damage estimate × typeMult × STAB × itemMult`
- A `double` move counts twice at its own power.
- A `drain` move adds 25% to its value while the user is below 60% health.
- A `guard` move adds 20% while the user is above 60% health.
- A `stun` move adds 15%.
- A `recoil` move takes off 30% when the user is below 30% health.
- **A move that will certainly knock the opponent out always wins.** Among several, the one that goes first is chosen.

Both sides use the same logic. The leader's team isn't any smarter.

### 7.4 Battle log

`simulateBattle` returns a compact list of events for the viewer:

```js
[ { t, side, mon, move, damage, crit, typeMult, hits, hpAfter, effect? }, { faint: side, mon }, { enter: side, mon },
  ..., { winner: side } ]
```

---

## 8. Gyms and the Champion

- **Gym types:** at the start of a run, 7 gym types are drawn from the 15 without repeats, using the run's generator.
- **Gym 8 is the Champion**, whose team has 6 mons of different types.
- **Each gym leader** has a name drawn from the fighter name lists (200 first names and 101 last names, from FeneMon
  `FeneMonLib/JsonData`), a gym type, and a team built by the rules below.

| Gym | Mons | Leader level | Par level (drafted mons) | Leader items |
|---|---|---|---|---|
| 1 | 2 | 3 | 3 | 0 |
| 2 | 3 | 5 | 4 | 0 |
| 3 | 3 | 7 | 6 | 0 |
| 4 | 4 | 9 | 8 | 1 |
| 5 | 4 | 11 | 10 | 1 |
| 6 | 5 | 13 | 12 | 2 |
| 7 | 5 | 15 | 14 | 2 |
| Champion | 6 | 17 | 16 | 3 |

- **Team makeup:** about 70% of a gym's mons are its type (the first and last mons always are). The rest are a
  **cover** type: a type that is strong against the types that beat the gym's type. For example, Fire is weak to
  Water, Ground and Rock, so a Fire gym might add a Grass mon, which is strong against all three. This stops a single
  counter type from winning everything.
- **Leader items** are drawn from the item list and given to the strongest mons. A gym-type Charm is likely.
- **The gym preview** shows the type, the leader, the number of mons and their levels. From gym 4 on, it also shows
  the leader's **ace** (their last mon) with its type. The other mons and the items are revealed in battle.
- **Visual theme:** the gym's type color and arena background (section 14).

---

## 9. Drafting

### 9.1 Draft cards

Each draft step deals **3 cards**. Pick one of them, or **Skip**.

| Card | Weight | Effect |
|---|---|---|
| **New mon** | 45% | A species at the par level, which can't be one already on the team. If the team is full, picking it means releasing a mon |
| **Training** | 25% | +2 levels to one mon of your choice |
| **Held item** | 20% | A random item (section 6). A Charm is 40% likely to be the next gym's counter type |
| **Move Tutor** | 10% | Offers 2 moves, and one of them replaces one of a mon's moves. At least one offered move is strong against the next gym's type |

### 9.2 Dealing rules

- **While the team has fewer than 3 mons,** at least one card is a New mon.
- **On the first draft of each route,** at least one card has a mon or a move that is strong against the next gym's
  type.
- **No two identical cards** in one deal.
- **Reroll:** `CONFIG.rerollsPerRun` = 3. A reroll replaces all 3 cards, and the counter is shown on the draft screen.

### 9.3 Showing what a card does

Each card says what it would change, in plain words:

- **For a mon:** its type badge, its stats against the team average (▲ or ▼), its moves with their type chips, and
  how good it is against the next gym: "Strong vs Fire gym", "Weak vs Fire gym" or "Neutral".
- **For training:** a level that goes up by 2 and a preview of the new stats.

---

## 10. Daily Challenge, free runs and unlocks

### 10.1 Daily Challenge

- **The seed** comes from the local date: `hashString("novamon-daily-" + "YYYY-MM-DD")`. Everyone who plays on the same
  date gets the same starters, gyms and card deals, and draft results stay the same for the same choices.
- **Only the first attempt each day counts.** After it ends, the Daily button shows the result and a countdown to the
  next one. Replaying the same daily seed is allowed, marked "Practice".
- **Unlocks never change a Daily run.** It always uses the base starters and every species, so everyone plays on equal
  terms.
- **The share card** is text for the system share sheet (`navigator.share`) or the clipboard:

  ```
  Novamon Daily 2026-11-30  5/8
  🔥💧⚡🌿🪨⬛⬛⬛
  Team: Pyrrot · Tidal · Voltkit
  ```

  It has one emoji for each gym, the gym's type emoji when won and ⬛ when lost or not reached, and ends with 🏆 if the
  Champion was beaten.

### 10.2 Free run

A random seed, with unlocks applied. There's an **Easy mode** toggle for young players: the player's mons get +2
levels, and the leaders' items are removed.

### 10.3 Unlocks and records (between runs)

- **The Novadex** shows every species, greyed out until it has been on the player's team in any run. Tapping one
  shows its stats, moves and the best gym reached with it.
- **Starter unlocks:**
  - Beating gym 4 for the first time adds a 4th starter choice (Electric).
  - Beating the Champion with a team that includes a type adds that type's Striker to the starter pool. The starter
    screen then shows 3 starters picked at random from the pool, and one of them is always from the base trio.
- **Records:** best badges, Champion wins, the Daily streak (days in a row with a Daily played), and the best Daily
  result.

---

## 11. Screens and controls

The layout is portrait and one-thumbed. Main actions go at the bottom, where the thumb reaches. Every touch target is
at least 44 × 44 CSS pixels (SPEC 4.1), and text is at least 15 CSS pixels. Content stays inside the safe area.

1. **Title:**
   - the logo and a starter mon animation
   - buttons for **Daily Challenge** (with today's status), **Free Run**, **Continue** (when a run is in progress),
     **Novadex** and **How to play**
   - a gear button for settings
2. **Starter pick:** 3 large mon cards that can be swiped through, then **Choose**.
3. **Route map:**
   - **The path:** a vertical path of 8 gym badges, each with 2 draft dots before it. You're at the current dot.
   - **The next gym's preview card** is at the top.
   - **The team bar** at the bottom shows the mon icons in order. Tap it to open Team.
   - **The big button** says **Draft**, or **Challenge Gym** after both drafts.
4. **Draft:** 3 cards in a row (or stacked on narrow screens, with each card at least 200 points tall). Tap a card to
   expand it, then **Take**. Below the cards are **Reroll (2 left)** and **Skip**. Picking a mon with a full team opens
   a "Release who?" sheet.
5. **Team:**
   - **The list:** 6 slots in battle order. Drag to reorder, or tap ▲ ▼.
   - **Each slot** shows the portrait, name, level, type, held item and a "vs next gym" arrow.
   - **Mon detail:** stats, moves (type, power, tag in plain words), item, and buttons to **Move item** and **Rename**.
6. **Gym intro:**
   - **The leader** slides in with a portrait and a line ("Can your team take the heat?").
   - **The team counts:** your team vs their number of mons.
   - **Fight!**
7. **Battle viewer:**
   - **Layout:** the two mons face each other on the gym's arena background. Each has a name, level, type badge and an
     animated health bar. Small team rows above and below show who's left.
   - **Each turn** shows:
     - the move banner, colored by type
     - a hit flash and the damage number
     - "Super effective!", "Not very effective…" and "Critical!" callouts
     - effect pops (drain healing, a ⛨ guard up, ✦ stun)
     - an item trigger ("Berry restored 15 HP!")
   - **A faint:** the mon drops and fades out, and the next one slides in.
   - **Controls:** speed ×1, ×2 or ×4 (about 0.7 s a turn at ×1), and **Skip** to the result.
8. **Victory:**
   - the badge flies into the badge row, with confetti
   - "+1 level" ticks up on each mon, and the stat gains are shown
   - **Continue**
9. **Run over** (a defeat or the Champion beaten):
   - the badges earned, the team, the MVP (most knockouts) and the gym that ended the run
   - **Share** (a Daily only), **Watch final battle**, **New run** and **Title**
10. **Novadex**, **How to play** (5 short illustrated cards: draft, types, order, items, daily) and **Settings** (music
    and effects volume, haptics, battle speed, Easy mode for free runs, Reset progress with a confirm).

**Feel:**
- **Motion:** cards flip in, health bars ease down with a trailing "ghost" bar, the screen shakes slightly on
  super-effective hits, and there's confetti on badges.
- **Haptics:** a tick on hits, a thud on faints and success on a badge.
- **Reduced motion:** respect the system setting by turning off shake and confetti.

---

## 12. Configuration constants

All of these go in one `CONFIG` object in `assets/data.mjs`, and the rules code reads them only from there. The
species, moves, items and gym table also go in `data.mjs` as data.

```js
export const CONFIG = {
  maxTeam: 6, maxLevel: 30, starterLevel: 3, freeMonLevel: 2,
  draftsPerRoute: 2, cardsPerDraft: 3, rerollsPerRun: 3, trainingLevels: 2,
  cardWeights: { mon: 0.45, training: 0.25, item: 0.20, tutor: 0.10 },
  stab: 1.25, critChance: 1 / 16, critMult: 1.5, varianceMin: 0.9, turnCap: 30,
  levelFactor: L => (L + 5) / 40, statAt: (base, L) => Math.round(base * (L + 4) / 5),
  drain: 0.5, recoil: 0.25, guardStep: 0.25, guardMax: 3, stunChance: 0.25,
  easyLevels: 2,
};
```

---

## 13. Save data

- **Where:** `localStorage` key `nova-mobile.novamon.save`, as JSON. Wrap reads and writes in try/catch. If storage is
  refused, the game still runs and shows a "Progress isn't being saved in this browser" notice.
- **Shape:**
  ```js
  { format: 1,
    run: null | { seed, mode: 'daily' | 'free' | 'practice', date?, rng, step, gyms: [...], team: [...],
                  items: [...], rerolls, deal: [...] | null, badges, log: [{ gym, won, seed, teams }] },
    daily: { date, done, badges, share },
    records: { bestBadges, championWins, dailyStreak, lastDailyDate, bestDaily },
    novadex: { [speciesId]: { seen: true, bestGym } },
    unlocks: { starters: [...] },
    settings: { music, sfx, haptics, speed, easy } }
  ```
- **When:** after every step (a pick, a draft, a reorder, a battle result). Closing the app at any point resumes at the
  same step.
- **No cheating the daily by reloading:** a battle's result is saved **before** the viewer shows it. A deal is fixed in
  `run.deal` until a card is picked or rerolled.
- **Size:** a run is a few KB, and the whole save is well under the 1 MB budget.
- **Migration:** `readSave` checks `format` and fills in missing fields with defaults.

---

## 14. Art and audio

The implementer makes the art and sound.

### 14.1 Art direction

- **The look:** bright Saturday-morning monster cartoon. Bold outlines, soft shading, big eyes, chunky shapes that read
  at the size of a thumb.
- **The interface:** clean, rounded cards on soft gradients in each gym's type color.
- The game's style is its own. The NOVA brand colors are for the website only (nova-mobile `AGENTS.md`).
- **Format:** pictures are PNG or WebP with transparent backgrounds, drawn at 2× the size they're shown at.

### 14.2 Asset list

| Asset | Count | Size | Notes |
|---|---|---|---|
| Mon portraits | 45 (phase 1: 30) | 512 × 512 | Facing right, and the viewer mirrors your side. The 3 roles of each type should look clearly different |
| Mon icons | Same as portraits | 128 × 128 | Can be scaled-down portraits if they still read clearly |
| Type badges | 15 | 128 × 128 | Also used in the share card's legend |
| Gym leader portraits | 16 | 384 × 384 | One per type plus the Champion. Each type's leader is used whenever that gym comes up |
| Arena backgrounds | 15 + Champion (phase 1: 4 generic) | 720 × 900 | Behind the battle |
| Gym badges | 15 | 128 × 128 | The badge row and the route map |
| Item icons | 11 + 1 Charm template tinted by type | 128 × 128 | |
| Card frames | 4 (mon, training, item, tutor) | 400 × 560 | |
| Logo | 1 | about 600 × 300 | "NOVAMON GYM CHALLENGE" |
| Poster | 1 | **1200 × 630** | Required by the manifest (SPEC 9.2) |
| App icon | 1 | **512 × 512** | Required by the manifest |

The shared NOVA Mobile assets (`docs/SHARED_ASSETS.md`) can supply stars, trophies, hearts, sparkles and navigation
icons. Copy them into `carts/novamon/assets/` and list them in `game.json`. List the authors and the licenses of
anything not made for the cart in `credits`.

### 14.3 Audio

Synthesize audio in the browser with Web Audio, as `marketbound` and `maestro` do, or use short sample files.

- **Music loops:** title, route (adventurous), gym battle, Champion battle, a badge fanfare, a run-over sting.
- **Effects:**
  - a tap and a card flip
  - a hit, a super-effective hit and a crit
  - a faint
  - a level up
  - an item trigger
  - a heal
  - a stun
  - a reroll
- **Audio starts after the first touch** (SPEC 7). Music and effects have separate volume settings.

---

## 15. Build phases

| Phase | Contents | Done when |
|---|---|---|
| **1: Core run** | Sections 2 to 9, a free run, the route, draft, team, gym intro, battle viewer and run-over screens, saves, 30 species, 4 arenas | A run can be played from the starter to the Champion, and the tests in section 16 pass |
| **2: Daily and progress** | Section 10: the Daily Challenge, share card, Novadex, unlocks, records, Easy mode | Two phones on the same date get identical runs |
| **3: Polish** | All 45 species, 16 leaders, 16 arenas, full audio, How to play | — |

The first pull request in nova-mobile is this spec alone (SPEC 13.1). The cart's pull requests then follow the
phases.

---

## 16. Tests and balance checks

### 16.1 Rule tests (`tests/novamon.test.mjs`, node:test, run by `tools/verify.js`)

- **Type chart:**
  - all 225 entries are in {0.25, 0.5, 1, 2}
  - the spot checks Fire→Grass = 2, Water→Fire = 2, Electric→Ground = 0.25, Ghost→Normal = 0.25 and
    Dragon→Dragon = 2 hold
  - it agrees with the table in section 3
- **Data:**
  - every species has 2 moves that exist and a valid type
  - each species' stat total is within ±3 of its role's total
  - every type has at least 2 species
- **Damage:** a fixed seed and fixed inputs give a fixed result (a golden value), and the minimum damage is 1.
- **Order:** a `first` move beats a faster mon, and Quick Bell works only on the first move.
- **Items:** Second Wind triggers once, Berry triggers once below 50%, and Spiky Coat damages the attacker.
- **Termination:** 10,000 random team-vs-team battles (random levels and items) all end within the turn caps.
- **Determinism:**
  - the same seed and the same choices give the same run, the same state hash and the same battle events
  - two `newRun({ mode: 'daily', date: '2026-11-30' })` calls are identical
- **Dealing rules:** a team with fewer than 3 mons always gets a mon card, the first draft of each route has a counter
  option, and a deal has no duplicates.
- **Saves:**
  - a save round-trips through JSON
  - an old save with fields missing loads with defaults
  - reloading during the viewer keeps the saved battle result

### 16.2 Balance bot (a node script in `carts/novamon/tests/`, not run in CI)

There are three bot drafters:
- **Random** picks a random card each time.
- **Greedy** always takes the highest-level or highest-stat option.
- **Counter** prefers cards that are strong against the next gym, and orders its team by matchup.

Run each one for 1,000 seeded runs. These are the starting targets for tuning `CONFIG` and the gym table:

| Drafter | Average badges | Beats the Champion |
|---|---|---|
| Random | 2 to 3 | under 2% |
| Greedy | 3 to 5 | 3% to 8% |
| Counter | 5 to 6.5 | 15% to 30% |

- **Matchups:** a 2× type advantage between equal mons wins 80% to 95% of fights.
- **Length:** the median mon-vs-mon pairing lasts 3 to 6 turns, and a full gym battle is 10 to 40 turns. A turn-cap
  finish happens in fewer than 0.5% of pairings.
- **Variety:** no single species shows up in more than 25% of the Counter bot's Champion-winning teams.

The bot prints a summary table, and tuned results are noted in this spec's Status line.

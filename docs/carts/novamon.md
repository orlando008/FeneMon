# Novamon Gym Manager

**Cart id:** `novamon` · **Shelf:** Build · **Orientation:** portrait · **Status:** spec, draft 1 (November 29, 2026)

Novamon Gym Manager is a single-player monster-league management sim for NOVA Mobile. The player is the Boss of one
of 15 gyms in the National Novamon League (NNL). They don't control battles. They recruit fighters, set lineups and
daily assignments, manage money and fans, and make the swap decisions in the weekly gym-vs-gym match. A season is 20
weeks plus a 3-week playoff, and the winner of the final is the champion.

The design comes from the FeneMon wiki (`orlando008/FeneMon`, wiki pages Home, NFML, Gym, Fighter, FeneMon, Move,
Personality, Mon-Stats, Types, Exhibition Match, Sanctioned Match, Fans, Amenities, Battle Amenities, Money, Free
Agency). Where this spec differs from the wiki, it says so under **Deviation**.

This document is written for the implementer. Every number in it is a starting value and lives in one `CONFIG`
object (section 15) so that balancing never touches the rules code.

---

## Contents

1. Platform fit and architecture
2. The world
3. Types
4. Mons
5. Moves
6. Fighters and personalities
7. The battle engine (1 vs 1)
8. Fighter battle AI
9. The calendar and the league
10. Exhibition days (days 1 to 6)
11. The sanctioned match (day 7)
12. Economy: money, fans, amenities
13. People: happiness, salaries, free agency, friendship, wild mons
14. AI gyms
15. Configuration constants
16. Save data
17. Screens and controls
18. Art and audio
19. Build phases
20. Tests and balance checks

---

## 1. Platform fit and architecture

The cart follows the pattern of `italian-tutor` and `music-tutor`: the rules are a pure, deterministic JavaScript
module, and the interface is a DOM page. A manager game is mostly text, lists and numbers, and the DOM handles those
better than the draw list does.

```
carts/novamon/
  game.json                  manifest (SPEC 9.2), "shelf": "Build", "orientations": ["portrait"]
  code.js                    the rules: pure exported functions, no DOM, no Math.random, no Date
  assets/data.mjs            static data: type chart, names, move words, amenities, CONFIG
  assets/...                 pictures and sounds (section 18)
play/novamon/
  index.html                 the link page (SPEC 9.6) and the app shell
  novamon.css
  novamon.mjs                the interface: screens, input, save/load, animation
  audio.mjs                  Web Audio synth music and effects, like the other carts
tests/novamon.test.mjs       node:test tests (section 20)
docs/carts/novamon.md        this spec
```

Rules for `code.js`:

- **Pure functions over a plain JSON state.** For example, `newGame(options, seed)` returns a state,
  `playDay(state, plan)` returns `{ state, report }`, and `matchRound(match, swaps)` returns a new match. The state is
  plain objects, arrays, numbers and strings, so it can be saved as JSON directly.
- **All randomness comes from a seeded generator kept in the state** (`state.rng`, a 32-bit sfc32 or mulberry32
  state). There are no `Math.random`, `Date`, `fetch` or other network APIs (SPEC 13.2).
- **Each battle gets its own derived seed:** `battleSeed = hash(state.seed, season, day, battleIndex)`. A report stores
  only the seed and the starting snapshot of the two sides, and the battle viewer re-runs the simulation to replay it.
  No battle logs go into the save (section 16).
- The wall clock is not used for gameplay. Time advances only when the player taps **Play Day**.
- **Performance:** simulating one whole day for all 15 gyms must take under 150 ms on the reference phone (a 2021
  mid-range phone). Section 14 lists the shortcuts to use if it doesn't.

The interface (`novamon.mjs`) holds no rules. It calls `code.js`, renders the result, animates it and saves.

---

## 2. The world

- **15 gyms, one per type** (section 3). Each gym has:
  - `type`: one of the 15 types; it sets the gym's color and theme
  - `specialty`: a stat (section 4.1), from the table below. Every mon owned by the gym's fighters gets **+10%** to that
    stat in every battle.
  - `boss`: a fighter (section 6) who leads the gym. The player's gym boss is the player.
  - `zones`: 15 zones, of which `CONFIG.startZones` = **3** are unlocked at the start (zone 1 belongs to the boss).
    Each unlocked zone can hold one fighter in a sanctioned match.
  - `roster`: fighters employed, up to `CONFIG.maxRoster` = 20. Only as many fighters as there are unlocked zones can
    play in a sanctioned match.
  - money, fans, amenities, boosters (section 12)
- **The player's Boss** also has a specialty, chosen at the start. Mons owned by the Boss get a further **+15%** to
  that stat. The Boss is a fighter with no salary who never leaves.
- **Home-type bonus:** a mon whose type matches its gym's type gets **+5% to every stat** when fighting at its own gym.

| Gym type | Specialty |
|---|---|
| Normal, Grass | HP |
| Fighting, Dragon | ATK |
| Ground, Rock, Poison | DEF |
| Fire, Psychic | SPATK |
| Water, Ice, Ghost | SPDEF |
| Electric, Flying, Bug | SPD |

**Deviation:** the wiki starts each gym with 1 zone unlocked. Three makes the first sanctioned matches worth playing.
AI gyms also start with 3.

**Gym name:** "The {Type} Gym", with the boss's name in the league table, for example "The Fire Gym (Rosa Gray)".

---

## 3. Types

There are 15 types: Normal, Fire, Water, Electric, Grass, Ice, Fighting, Poison, Ground, Flying, Psychic, Bug, Rock,
Ghost, Dragon.

The type multiplier is looked up by **attacking move type** against **defending mon type**. Anything not listed is
1×.

| Attacking type | 2× against | 0.5× against | 0.25× against ("immune") |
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

**Deviation:** immunities are 0.25×, not 0. A battle where neither mon can hurt the other would stall, and a quarter
of the damage still lets a bad matchup finish.

Store the chart in `data.mjs` as `TYPE_CHART[attacker][defender]` and test it (section 20).

The **type colors** are used for badges, gym colors, zone tiles and move chips:

| Type | Color | Type | Color | Type | Color |
|---|---|---|---|---|---|
| Normal | `#A8A77A` | Ice | `#96D9D6` | Psychic | `#F95587` |
| Fire | `#EE8130` | Fighting | `#C22E28` | Bug | `#A6B91A` |
| Water | `#6390F0` | Poison | `#A33EA1` | Rock | `#B6A136` |
| Electric | `#F7D02C` | Ground | `#E2BF65` | Ghost | `#735797` |
| Grass | `#7AC74C` | Flying | `#A98FF3` | Dragon | `#6F35FC` |

---

## 4. Mons

### 4.1 Stats

There are six stats: **HP**, **ATK**, **DEF**, **SPATK**, **SPDEF** and **SPD**.

- **Max health** = `10 × HP` (the wiki's 5 × (2 × HP)). **Deviation:** the wiki says the minimum at level 1 is 7, but
  the formula gives 10. The formula wins.
- ATK and DEF are used by physical moves. SPATK and SPDEF are used by special moves.
- SPD decides who acts first within a priority tier (section 7.2).

### 4.2 A mon's record

```js
{ id, name, species, type, level, xp, stats: {hp, atk, def, spatk, spdef, spd},
  moves: [moveId x4], ownerId, friendship: { [fighterId]: 0..100 }, caughtSeason, wins, kos }
```

### 4.3 Generation

- **A level 1 mon has 12 stat points.** Each stat gets 1 point, and the other 6 are given out one at a time to random
  stats, chosen uniformly.
- **A mon generated at level L > 1** (wild mons, free agents, AI gyms) starts as a level 1 mon and then levels up L − 1
  times using the owner's personality (section 6.2). With no owner, points go to random stats.
- **Type:** uniform over the 15 types, except that a fresh gym's starting mons are 50% the gym's type.
- **Species and name:** each type has 3 species (art, section 18). The name is the species name, for example "Embercub".
  The player can rename a mon (up to 12 characters).
- **Moves:** 4 moves, generated as in section 5.2.

### 4.4 Experience and levels

- XP needed to go from level L to L+1 is `5 + 3 × L`. The maximum level is `CONFIG.maxLevel` = 50.
- **On each level up**, the mon gets `CONFIG.pointsPerLevel` = 2 stat points, given out by its current owner's
  personality (section 6.2).
- **Every 10 levels**, the mon may learn a new move: generate one move (section 5.2) a tier stronger. The AI replaces
  its weakest move. For the player's mons the player is asked, and can decline.
- **XP sources** (section 11.5 lists sanctioned-match XP):

| Event | XP |
|---|---|
| Fought in a 1 vs 1 battle | +1 |
| Won that battle (the other mon fainted first) | +1 |
| Knocked out the opponent's last mon (the killing blow) | +2 |
| Away exhibition | all exhibition XP ×1.5 |
| Experience booster level 1/2/3 (section 12.4) | ×1.25 / 1.5 / 1.75 |
| Difficulty (AI gyms only, section 14) | ×0.75 / 1 / 1.25 |

Round XP down after the multipliers, with a minimum of 1 for having fought.

### 4.5 Health between events

Every mon is restored to full health at the start of each day. Within one exhibition or one sanctioned match, health
carries over from battle to battle.

---

## 5. Moves

### 5.1 A move's record

```js
{ id, name, type, kind: 'physical' | 'special' | 'booster', power, accuracy, priority: 1 | 2, cost: 0..3,
  boost?: { stat, stages: 1 | 2 } }
```

- **power** is 10 to 100 for physical and special moves (more with compensation, see 5.2).
- **accuracy** is 0.50 to 1.00.
- **priority** is 1 or 2. Priority 1 always acts before priority 2 (section 7.2).
- **cost** is endurance (section 7.3). It replaces PP.
- **booster** moves raise one of the user's stats by 1 or 2 stages for the rest of that battle. Each stage is +25%,
  up to +3 stages (+75%). Boosters have accuracy 1.0, priority 2 and cost 1.

### 5.2 Generation (from the wiki's Move page)

1. **Kind:** 45% physical, 45% special, 10% booster. A mon has at most one booster.
2. **Type:** the first two moves are the mon's own type. The others are 50% the mon's type, 25% Normal and 25% random.
3. **Base power:** uniform 10 to 100, in steps of 5. A move learned at level 10, 20, 30 or 40 adds +10 per tier,
   capped at 100.
4. **Priority:** 20% of moves are priority 1. A priority 1 move has its power multiplied by 0.7.
5. **Accuracy:** 60% of moves are 1.00. The rest are uniform 0.50 to 0.95 in steps of 0.05. Compensate with
   `power = round(power × (1 + (1 − accuracy)))`, so a 50% move does 1.5× power.
6. **Endurance cost** from the base power, before the compensations:

| Base power | Cost (90%) | Cost (10%) |
|---|---|---|
| 10 to 30 | 1 | 0 |
| 31 to 80 | 2 | 1 |
| 81 to 100 | 3 | 2 |

7. **Name:** pick a word from the type's word list plus a kind word, for example "Ember Jab" (physical) or
   "Ember Wave" (special), or a booster name such as "Focus", "Harden", "Bulk Up", "Quicken", "Calm Mind" or
   "Iron Skin" by the boosted stat. Put the word lists in `data.mjs`. These are starting words, and more can be added:

| Type | Words |
|---|---|
| Normal | Tackle, Slam, Swift, Crush |
| Fire | Ember, Blaze, Cinder, Flare |
| Water | Tide, Surge, Splash, Torrent |
| Electric | Spark, Volt, Static, Thunder |
| Grass | Vine, Leaf, Bloom, Thorn |
| Ice | Frost, Sleet, Glacier, Rime |
| Fighting | Brawl, Karate, Rumble, Haymaker |
| Poison | Venom, Toxic, Sludge, Blight |
| Ground | Quake, Mud, Dune, Fissure |
| Flying | Gust, Wing, Talon, Cyclone |
| Psychic | Mind, Psi, Dream, Trance |
| Bug | Sting, Swarm, Buzz, Pincer |
| Rock | Boulder, Shard, Rubble, Granite |
| Ghost | Shade, Haunt, Wisp, Phantom |
| Dragon | Wyrm, Drake, Scale, Roar |

Kind words: physical is Jab, Strike, Bash or Fang. Special is Wave, Beam, Burst or Pulse.

---

## 6. Fighters and personalities

### 6.1 A fighter's record

```js
{ id, first, last, gender, personality, gymId | null, zone | null, mons: [monId ...], happiness, salary,
  strategy: 'aggressive' | 'smart' | 'steady', portrait, wins, losses, seasonsAtGym }
```

- **Names** come from 200 first names (with gender) and 101 last names, copied from FeneMon
  `FeneMonLib/JsonData/FighterFirstNames.json` and `FighterLastNames.json` into `data.mjs`. Pick uniformly over the
  whole list. **Deviation:** the old code could never pick the last name in each list.
- **Mons per fighter:** 1 to `CONFIG.maxMonsPerFighter` = 4. The order of `mons` is the battle order.
- **Rating** = the sum of the fighter's mons' stat totals. It is shown as the fighter's "power".

### 6.2 Personalities (from the wiki's Personality page)

| Personality | Plus | Minus | Kind |
|---|---|---|---|
| Persistent | +HP | none | mild |
| Stubborn | ++HP | −DEF | strong |
| Smart | +SPD | none | mild |
| Arrogant | ++SPD | −SPDEF | strong |
| Strong | +ATK | none | mild |
| Cocky | ++ATK | −SPD | strong |
| Wise | +SPATK | none | mild |
| Aloof | ++SPATK | −HP | strong |
| Considerate | +DEF | none | mild |
| Meek | ++DEF | −ATK | strong |
| Intuitive | +SPDEF | none | mild |
| Moody | ++SPDEF | −SPATK | strong |

Effects:
- **In battle,** the fighter's mons get **+10%** to a + stat, **+20%** to a ++ stat and **−10%** to a − stat.
- **On level up,** each stat point goes to the plus stat with 75% chance. Otherwise it goes to a random other stat,
  never the minus stat.
- **Obedience** (section 8): mild personalities follow the set strategy 90% of the time and strong ones 75% of the
  time.
- **Taste:** Smart and Wise fighters lean toward the "smart" strategy, Cocky and Strong toward "aggressive", and
  Considerate and Persistent toward "steady". A fighter using a strategy they lean toward obeys at 100%. The
  interface shows this as a small star on that strategy.

---

## 7. The battle engine (1 vs 1)

A **battle** is one mon against one mon until one faints. Exhibitions and sanctioned matches are both made of
battles.

### 7.1 Effective stats

For each stat at the start of a battle:

```
effective = stat × (1 + gymSpecialty + bossSpecialty + homeType + personality + booster + matchModifiers)
          × stageMultiplier
```

- The bonuses in the first bracket add together. They are listed in sections 2, 6.2, 11.3 and 12.4.
- `stageMultiplier` = 1 + 0.25 × stages, from booster moves during the battle.
- Effective max health uses the effective HP. Current health keeps its fraction when max health changes between
  battles.

### 7.2 Turn order

Each turn, both sides choose a move (section 8). The moves are then resolved in this order:

1. Priority 1 before priority 2.
2. Higher effective SPD first.
3. On a tie, a coin flip from the battle's generator.

If the first move makes the target faint, the second move is skipped.

### 7.3 Endurance

- **The pool** is `CONFIG.endurancePool` = 5, plus 1 for every 10 levels. It starts full every battle.
- **Using a move spends its cost.** A move costing more than the current endurance can't be chosen.
- **At the end of each turn**, both mons regain `CONFIG.enduranceRegen` = 1, up to the pool.
- **Every mon also knows "Struggle"**: Normal, physical, power 15, accuracy 1.0, priority 2, cost 0. It exists so there
  is always a move available. It does **not** count as one of the 4 moves, and it gets no same-type bonus (STAB).

This settles the wiki's open question ("Endurance pool and regen rate determined by HP stat?").

### 7.4 Hit and damage

```
hit      = rng() < accuracy × (1 + friendship / 1000)
ratio    = (A + 5) / (D + 5)                         // A, D = effective ATK/DEF or SPATK/SPDEF
base     = power × ratio × (attackerLevel + 5) / 75
damage   = base × STAB × typeMult × friendMult × variance × crit
STAB     = 1.5 if move type = user's type, else 1
friendMult = 0.9 + friendship / 500                  // 0.9 at 0, 1.1 at 100 (section 13.4)
variance = 0.85 .. 1.00 (uniform)
crit     = 1.5 with chance 1/16, else 1
damage   = max(1, round(damage))
```

With these numbers, two average mons of the same level need about **4 to 6 hits** to finish one another, at level 1
and at level 40 alike. The +5 in `ratio` keeps low-level stats (1 to 3) from making wild swings.

A booster move doesn't do damage. It raises its stat by its stages, capped at +3.

### 7.5 Ending a battle

- When a mon's health reaches 0, it faints and the battle ends.
- **Turn cap:** `CONFIG.turnCap` = 40 turns. When the cap is reached, the mon with the lower health fraction faints
  ("exhausted"). If the fractions are equal, the slower mon faints. This rule and the minimum of 1 damage mean every
  battle ends.

### 7.6 Battle log

The simulation returns a compact event list for the viewer, which is not saved:

```js
[ { t: turn, who: 0 | 1, move, hit, damage, crit, typeMult, hpAfter, endAfter, boost? }, ..., { faint: 0 | 1, reason } ]
```

---

## 8. Fighter battle AI

Each turn, the fighter chooses a move for their mon by the fighter's strategy.

- **Obedience:** with a chance of `1 − obedience` (section 6.2), the fighter picks a random usable move instead
  ("Cocky Rex ignores the plan!", shown in the log).
- **Expected damage** of a move = `power × accuracy × STAB × typeMult × ratio`, using the effective stats.

| Strategy | Choice each turn |
|---|---|
| **Aggressive** | The usable move with the highest expected damage. Never uses a booster. |
| **Smart** | On the first turn, if it has a booster and its health is above 70%, use the booster. Otherwise use the move with the highest expected damage. A move that would knock out the opponent this turn always wins, and among those it picks the higher priority. |
| **Steady** | The move with the highest expected damage per (cost + 1), as long as enough endurance is left for the strongest move next turn. Above all, a move that would knock the opponent out. |

**Next mon after a faint:**
- **Smart** sends out the conscious mon with the best type matchup against the opponent's current mon (the attacker's
  best multiplier minus the defender's best multiplier).
- **Aggressive** and **Steady** send the next conscious mon in order.

---

## 9. The calendar and the league

### 9.1 Days and weeks

- **A week is 7 days.** Days 1 to 6 (Monday to Saturday) are **exhibition days**. Day 7 (Sunday) is **match day**.
- **A season:** weeks 1 to 20 are the regular season and weeks 21 to 23 are the playoffs. Week 24 is the **offseason**
  (section 9.4), which has exhibitions only.
- **The date shows as** "Season 2 · Week 7 · Thu". Seasons are numbered from 1.

### 9.2 The schedule (from the wiki's NFML page)

- **Weeks 1 to 15:** a round robin by the circle method over 16 slots (15 gyms + 1 "bye"). Shuffle the gym order with
  the season's generator first. Each gym plays every other gym once and has one bye.
- **Weeks 16 to 20:** repeat 5 rounds chosen at random from weeks 1 to 15, with home and away swapped.
- Within a round, home and away alternate, so each gym gets about half home matches.
- Every week, 7 matches are played and 1 gym rests.

### 9.3 Standings and playoffs

- **Sort order:** wins, then the head-to-head record among tied gyms, then **point difference** (points are
  eliminations in sanctioned matches, section 11.4), then points scored, then a seeded coin flip.
- **The top 8** go to the playoffs. Week 21 is 1 v 8, 2 v 7, 3 v 6 and 4 v 5. Week 22 is the semifinals and week 23
  the final. The higher seed is at home. There's no reseeding.
- **Prize money** goes to each gym on elimination or as champion: 1,000 for the quarterfinals, 2,500 for the
  semifinals, 5,000 for the runner-up and 10,000 for the champion.
- Gyms out of the playoffs keep playing exhibitions during weeks 21 to 23.

### 9.4 Offseason and the new season

At the end of week 23, these steps happen in order:
1. **The season summary:** the champion, the player's record and awards. The awards are Fighter of the Year (most
   eliminations) and Mon of the Year (most KOs).
2. **Contracts:** every fighter's salary is set again by the formula in section 13.2. A fighter who would now ask for
   more than they're paid is unhappy, with −15 happiness, until the raise is accepted on the Roster screen.
3. **AI gyms** release their weakest fighter if they have more than their zones + 2, and spend money (section 14).
4. Week 24 is the offseason week, with exhibitions and a free agency list (section 13.3). Then a new schedule is made
   and the next season starts at week 1.

The game keeps going for as long as the player likes. A **Hall of Champions** lists each season's champion and the
player's best finish.

---

## 10. Exhibition days (days 1 to 6)

From the wiki's Exhibition Match page.

### 10.1 Assignments

Each morning, the player gives every fighter on the roster one assignment. The Boss is a fighter too.

| Assignment | Effect |
|---|---|
| **Home** | The fighter hosts at their zone (one fighter per zone, so as many as there are unlocked zones). A random challenger from another gym comes, with a rating between 75% and 125% of the host's if one exists, otherwise the closest. The home crowd buys tickets (section 12.2). |
| **Away** | The player picks a gym and a zone, and the fighter challenges the fighter who hosts there that day, or that zone's regular fighter if nobody hosts. The fighter gets XP ×1.5 and wins earn more fans (section 12.3). |
| **Rest** | No battle. The fighter gains +5 happiness. |

- **"Same as yesterday"** is the default for each fighter. At the start of the game every fighter is set to Home if
  there's a zone free, otherwise Rest.
- **"Auto"** lets the AI assign the whole roster for the day (section 14.2 rules).
- **Unplaced fighters:** a fighter set to Home with no free zone is changed to Rest, and the planning screen shows this.

### 10.2 Resolving an exhibition

- The two fighters battle mon against mon, in order, with health carried over. The side whose mons all faint first
  loses, which is the old code's `ExhibitionMatchState`.
- XP is given out as in section 4.4.
- Happiness (section 13.1) and fans (section 12.3) change.
- Each exhibition is stored in the day report as `{ seed, sideA snapshot, sideB snapshot, winner, xp, levelUps }`, so
  the viewer can replay it.

### 10.3 What else happens each day

After the exhibitions, in order: money (section 12.2), the fan movement for the day (section 12.3), happiness
departures (section 13.1), friendship changes (section 13.4) and the advance to the next day. On Mondays there are new
wild mons (section 13.5) and a new free agent list (section 13.3).

### 10.4 Free agent challengers

Each exhibition day, each free agent has a 50% chance (`CONFIG.faChallengeChance`) to challenge one of the player's
Home fighters. That fighter's challenger then becomes the free agent, instead of a fighter from another gym. This
works like a tryout: the player gets to see free agents fight. It's from the wiki's Gym page.

---

## 11. The sanctioned match (day 7)

The weekly gym-vs-gym match decides the league standings. It's from the wiki's Sanctioned Match page, made fully
specific here. **This is the main interactive moment of the week.**

### 11.1 The field

- The match is played at the **home** gym. The field has `n` zones, where `n` = the home gym's unlocked zones. The
  minimum is 3. If the away gym can field more fighters than `n`, the extras sit out.
- **Lineup:** each side places up to `n` fighters, one per zone. The two sides place without seeing each other: the
  AI's lineup is fixed before the player's is shown. A zone may be empty on one side.

### 11.2 Rounds

A **round** goes like this:

1. **Battles:** in every zone with a fighter from each side, their current lead mons (the first conscious mon in
   order) battle (section 7). Health carries over through the whole match. Mons aren't healed between rounds.
2. **Eliminations:** a fighter with no conscious mons left is **eliminated**, leaves the field, and scores **1 point**
   for the other side.
3. **Report:** show each zone's battle result, and let the player watch any of them (section 17.6).
4. **Home swap phase:** the home side may make any number of moves among its own fighters. A move is to an empty
   own-side slot in another zone, or a swap of two of its own fighters.
5. **Away swap phase:** the away side, seeing the home side's moves, does the same.
6. **Modifiers for the next round** (section 11.3).
7. **Pairing check (deviation):** if no zone has a pairing but both sides still have fighters, the away fighters
   without opponents are moved automatically, lowest zone first, to zones where a home fighter is unchallenged. They
   do **not** get the move penalty. The screen says "The referee calls a challenge!" This stops a match from stalling
   when both sides refuse to engage.
8. **End check** (section 11.4). If the match goes on, start the next round.

### 11.3 Match modifiers

These are the wiki's rules, with numbers:

| Condition at the start of a round | Modifier for that round |
|---|---|
| The fighter moved zones in the last swap phase | **−50% SPD** for all their mons |
| A home fighter stayed in the same zone | **+10% HP, DEF and SPDEF** |
| An away fighter stayed in the same zone | **+10% ATK and SPATK** |
| A home fighter with no challenger (unchallenged) | **+10% SPD per round unchallenged**, up to +30%. The bonus is kept until the fighter moves. |

"Stayed" bonuses don't apply in round 1. Moving clears every stay and unchallenged bonus for that fighter.

**Deviation:** the wiki says "The fighter who struck the killing blow may swap with another fighter at the end of the
round. Otherwise he is removed from the playing field." Here the winning fighter is never removed. They stay in their
zone, unchallenged, and their side can move them during the swap phase as normal. This is simpler and keeps strong
fighters in play.

### 11.4 End and result

- **The match ends** when a side has no fighters left on the field, or after `CONFIG.matchRoundCap` = 12 rounds.
- **The winner** has the most **points** (eliminations). Ties go, in order, to: more fighters left; a higher total
  health fraction across all conscious mons on the field; the home side.
- The league table records the win or loss and the points for and against.

### 11.5 Sanctioned match XP (from the wiki)

These are given out at the end of the match, to every mon that fought:

| Event | XP |
|---|---|
| Fought in a round | +1 per round |
| Knocked out a mon | +1 per KO |
| Killing blow (eliminated a fighter) | +2 |
| Survived consecutive rounds | +1 for each round after the first in a row the mon ended conscious |
| Team won | +2 |

The usual multipliers (boosters, difficulty) apply.

### 11.6 Player controls

- **Lineup screen:** drag fighter cards onto zone slots, or tap a fighter and then tap a zone. "Auto lineup" places
  the strongest fighters first, by rating.
- **Swap phase:** the zone board shows each zone's home fighter, away fighter, the lead mons' health bars and the
  modifiers. Tap an own fighter, then tap a target zone. A preview shows the −50% SPD tag. **Undo** and **Done** are
  big buttons at the bottom.
- **"Auto-manage this match"** hands the swaps to the AI (section 14.3) for the rest of the match. **"Sim to end"**
  shows only the final result.
- **Skip:** the player may choose "Auto-manage all matches" in settings, which is useful for quick weeks.

---

## 12. Economy: money, fans, amenities

The currency is **coins**, used only inside the game. NOVA Mobile has no real money (SPEC principle 6).

### 12.1 Money

- **Starting cash** is `CONFIG.startCash` = 5,000 for every gym.
- **Money comes in from** tickets, concessions, merchandise and prize money. In phase 3 there's also renting a free
  zone for training, which gives 100 coins a day for each unlocked zone not used on that day.
- **Money goes out on:**
  - **salaries**, paid weekly after the match on day 7
  - **zone unlocks:** zone *k* costs `250 × k²`, so zone 4 is 4,000 and zone 15 is 56,250
  - **amenities and boosters**
  - **advertising:** a weekly budget the player sets
- **Daily income** is added at the end of each day, and the Gym screen shows a weekly ledger.
- **Running short:** if cash would go below 0 on payday, the player chooses who to pay on a priority screen. The AI
  pays in rating order. Unpaid fighters lose happiness (section 13.1). Cash can't go below 0, and nothing can be bought
  while it's at 0.

### 12.2 Attendance and revenue

Revenue is worked out per home event: each home exhibition day, and each home sanctioned match.

```
for each tier in (casual, serious, ultra):
  p      = attendRate[event][tier]                 // see table
  will   = ticketWill[tier]                        // casual 10, serious 20, ultra 35
  price  = gym.ticketPrice                         // set by the player, 0..60, default 10
  pf     = price <= will ? 1 : (will / price)²     // over-priced fans stay home
  come[tier] = round(fans[tier] × p × pf)
attendance = min(sum(come), capacity)                // scale each tier down evenly if over capacity
tickets    = attendance × price
concessions= attendance × 3 × (1 + concessionBonus)  // all tiers spend the same on food (wiki)
merch      = Σ come[tier] × merchSpend[tier] × (1 + shopBonus)   // casual 2, serious 5, ultra 10
```

| Event | Casual | Serious | Ultra |
|---|---|---|---|
| Home exhibition day (scaled by home-hosting fighters ÷ unlocked zones) | 5% | 10% | 25% |
| Home sanctioned match | 30% | 60% | 90% |
| Home playoff match | 50% | 80% | 100% |

- **Capacity** = 200 for each unlocked zone, plus amenities.

### 12.3 Fans (from the wiki's Fans page)

- **The world fan pool** is fixed: `CONFIG.worldFans` = 60,000. At the start, each gym has 1,000 casual fans and the
  rest (45,000) belong to no gym.
- **Tiers:** casual, serious and ultra. A tier changes what fans pay for tickets and merch, but not for food.

**Gains:** when the gain comes from "unaligned", take from the unaligned pool if it has any. Otherwise take from the
losing or weakest gym's casual fans.

| Event | Fans gained (casual) |
|---|---|
| Home exhibition win | +3 from unaligned |
| Away exhibition win | +6, taken from the losing fighter's gym |
| Sanctioned match win | 2% of the loser's casual fans move to the winner, plus 1% of the loser's serious fans become the winner's casual fans |
| Playoff win | twice the sanctioned amounts |
| Advertising | each 100 coins spent in the week brings `40 × (unaligned / worldFans)` new casual fans from unaligned |

**Weekly tier movement** (after the match), for each gym:

```
q = fanQuality / 100                               // 0..1, section 12.4
w = gym win fraction this season (0.5 before any match)
casual → serious : 3% × q × (0.5 + w)
serious → ultra  : 1.5% × q × (0.5 + w)
ultra → serious  : 1% × (1.5 − w)
serious → casual : 2% × (1.5 − w)
casual → leave   : 2% × (1.5 − w) + overpricing   // leavers go back to unaligned
overpricing      = 3% if ticketPrice > ticketWill.casual, +3% more if > ticketWill.serious
```

- **Fan quality** = 20 plus the amenities' quality points (section 12.4), up to 100.

### 12.4 Amenities and boosters (from the wiki's Amenities and Battle Amenities pages)

**Fan amenities** are gym-wide and bought on the Gym screen. **Deviation:** the wiki puts them on each zone. Gym-wide
is easier to show and manage on a phone, and it's the same idea.

| Amenity | Cost | Effect | Max |
|---|---|---|---|
| Bleacher seats | 1,500 | +300 capacity, +2 quality | 10 |
| Club seats | 3,000 | +80 capacity, +6 quality | 10 |
| Ice cream stand | 2,000 | +20% concessions, +4 quality | 1 |
| Grill | 2,500 | +25% concessions, +4 quality | 1 |
| Bathrooms | 2,000 | +10 quality | 1 |
| Team shop | 4,000 | +50% merch, +10 quality | 1 |
| Meet and greet | 3,500 | +10 quality, +3 happiness each week for every fighter | 1 |
| Escalators | 2,500 | +3 quality | 1 |
| Elevators | 3,000 | +5 quality | 1 |
| Shouting vendors | 800 | +5% concessions, +3 quality | 3 |
| Cheerleaders | 1,500 | +8 quality | 3 |

**Battle boosters** apply to the gym's own mons when fighting **at their own gym**, in home exhibitions and home
sanctioned matches.

| Booster | Level 1 / 2 / 3 cost | Effect at level 1 / 2 / 3 |
|---|---|---|
| Health, Speed, Attack, Special Attack, Defense, Special Defense | 3,000 / 7,000 / 15,000 | +5% / +10% / +15% to that stat |
| Experience | 4,000 / 9,000 / 18,000 | XP ×1.25 / 1.5 / 1.75 everywhere (section 4.4) |

---

## 13. People: happiness, salaries, free agency, friendship, wild mons

### 13.1 Happiness (0 to 100, starting at 70)

| Event | Change |
|---|---|
| Won an exhibition, or won the team's match while on the field | +3 |
| Lost an exhibition | −2 |
| Rested | +5 |
| Paid in full on payday | +5 |
| Not paid, or paid in part | −25 |
| Meet and greet amenity | +3 a week |
| Didn't play in the sanctioned match while a less-rated teammate did | −4 |
| A raise due after the offseason (section 9.4) | −15 until given |

- At the end of each day, a fighter with **0 happiness** leaves with a 70% chance (`CONFIG.leaveChance`, from the
  wiki) and becomes a free agent. **Their mons go with them.**
- The Boss is never unhappy.
- **Display:** a face icon in 5 steps (0–20, 21–40, 41–60, 61–80, 81–100) and a warning badge below 20.

### 13.2 Salaries

- **The asking salary** = `round10(30 + 4 × rating)` coins a week. A starting fighter with two level 1 mons (rating
  24) asks 130.
- **A fighter's salary is fixed when they sign**, and set again each offseason (section 9.4).
- **The player can release a fighter** at any time. Released fighters become free agents and are owed nothing.

### 13.3 Free agency (from the wiki's Free Agency page)

- **Every Monday**, a new list: the fighters who left a gym that week, plus `CONFIG.newFreeAgents` = 3 to 5 new ones.
  New free agents have a rating close to the **average of each gym's weakest fighter**: their mons are levelled until
  they reach that rating ±10%. Each one asks a salary (section 13.2).
- **Bids:** the player can bid any weekly salary of at least 80% of the asking salary, until Saturday's end. AI gyms
  bid by section 14.2.
- **Resolution** happens on Sunday after the match: the highest salary signs. Ties go to a seeded coin flip, as in the
  wiki. A signing needs a roster spot (fewer than `maxRoster`).
- **Unsigned free agents** leave the game at the end of the week. A fighter who leaves can't come back.
- **Free agents show up as challengers** at the player's gym (section 10.4). The Market screen shows their record for
  that week.

### 13.4 Friendship (0 to 100, from the wiki's FeneMon and Fighter pages)

- **Kept per pair of mon and fighter.** A newly caught mon starts at 0 with its owner.
- **Gains:** +1 a day with the current owner, and +2 for each battle the mon fights for them.
- **Fading:** friendship with every *former* owner fades by 2 a day. A mon that goes back to a former owner gets back
  whatever is left.
- **In battle** (section 7.4): damage is multiplied by `0.9 + f/500`, and accuracy by `1 + f/1000`.
- **Transfers:** the player can move a mon between their own fighters from the Roster screen. A confirm screen shows
  how much friendship is lost. The receiving fighter must have fewer than 4 mons.
- **Why it matters (wiki example):** a fighter's personality steers how a mon's level-up points are spent, so it can
  be worth moving a high-HP mon to a Persistent fighter, even though it costs friendship.

### 13.5 Wild mons (addition)

The wiki doesn't say how fighters get new mons, so this spec adds a source.

- **Every Monday, 2 wild mons appear at each gym.** Their level is the gym's average mon level − 2, at least 1.
- **The player can give one** to any fighter with a free slot. It costs nothing, and friendship starts at 0.
- **Unclaimed mons leave on Sunday.**
- **The player can release any mon**, and it's gone for good.
- AI gyms claim theirs by section 14.2.

---

## 14. AI gyms

The AI runs the 14 other gyms with the same rules and the same functions as the player. It never sees the player's
hidden choices: lineups are placed without seeing each other, and bids are sealed.

### 14.1 Difficulty

The difficulty is set at a new game: **Easy**, **Normal** (the default) or **Hard**. It changes only the AI gyms' XP
(×0.75, ×1, ×1.25) and their starting cash (×0.8, ×1, ×1.2).

### 14.2 Daily and weekly decisions

- **Assignments:**
  - Every fighter with a zone is set to Home, except that a fighter below 30 happiness rests.
  - Fighters without a zone go Away to a random gym of similar strength. Strength is the mean rating, and similar
    means ±25%.
  - About 1 in 4 fighters goes Away even if they have a zone, for the XP.
- **Strategy:** each fighter uses the strategy their personality leans toward (section 6.2), or Smart if they have no
  lean.
- **Lineup:** the highest-rated fighters, one per zone. The strongest go in the lowest zones.
- **Spending (on Sundays, after payday)**, while cash is more than 3 weeks of salaries:
  1. if the roster has more fighters than zones, unlock the next zone
  2. otherwise, buy a booster level in the gym's specialty stat
  3. otherwise, buy the cheapest amenity it doesn't have yet
- **Ticket price:** 10, raised by 2 each week while attendance is at capacity, and lowered by 2 when it's below 70%.
  Between 6 and 30.
- **Advertising:** 5% of the last week's income.
- **Free agents:** if the roster has fewer fighters than zones + 1 and the gym can afford 3 more weeks of salaries,
  bid on the highest-rated free agent. The bid is between 100% and 115% of the asking salary (seeded).
- **Wild mons:** give each one to the fighter with the fewest mons. If every fighter has 4, swap it in for the weakest
  mon when it's stronger.
- **Raises:** given whenever the gym can afford them.

### 14.3 Swap phase heuristic (also used for the player's "Auto-manage")

For each of the side's fighters that is unchallenged, or losing badly (lead mon below 25% health while the opponent's
lead mon is above 60%), score each move to a zone:

```
score = advantage(myLead vs targetOpponentLead)    // the best type multiplier I have minus the best they have
      + 0.5 × (myLead health fraction − targetLead health fraction)
      − 0.4                                       // the cost of the −50% SPD penalty
      + 0.6 if the target zone's own fighter is losing badly (a rescue: a swap of the two)
```

Make the best move if its score is above 0. Repeat until no move scores above 0, with at most `n` moves per phase.
Moves must be legal (section 11.2).

### 14.4 Performance shortcuts (use only if a day takes too long, section 1)

1. Make battles cheaper: no event log in AI-vs-AI battles, and a turn cap of 25.
2. If that isn't enough, resolve AI-vs-AI exhibitions with an **abstract roll**: the winner is chosen with probability
   `ratingA² / (ratingA² + ratingB²)`, and XP is given out as for one battle each. Only the sanctioned matches and
   battles involving the player have to be simulated in full.

---

## 15. Configuration constants

All of these go in one `CONFIG` object in `assets/data.mjs`. The rules code reads them only from there.

```js
export const CONFIG = {
  startZones: 3, maxZones: 15, maxRoster: 20, maxMonsPerFighter: 4,
  startCash: 5000, zoneCost: k => 250 * k * k,
  startFightersPerGym: 3,          // the boss + 2 fighters, each with 2 level-1 mons
  maxLevel: 50, pointsPerLevel: 2, xpToNext: L => 5 + 3 * L,
  endurancePool: 5, enduranceRegen: 1, turnCap: 40, matchRoundCap: 12,
  stab: 1.5, critChance: 1 / 16, critMult: 1.5, varianceMin: 0.85,
  gymSpecialty: 0.10, bossSpecialty: 0.15, homeType: 0.05,
  personalityMild: 0.10, personalityStrong: 0.20, personalityMinus: -0.10,
  obedienceMild: 0.90, obedienceStrong: 0.75,
  awayXp: 1.5, faChallengeChance: 0.5, leaveChance: 0.7, newFreeAgents: [3, 5],
  worldFans: 60000, startFansPerGym: 1000, capacityPerZone: 200,
  ticketWill: { casual: 10, serious: 20, ultra: 35 }, merchSpend: { casual: 2, serious: 5, ultra: 10 },
  concessionSpend: 3, defaultTicketPrice: 10,
  prize: { quarter: 1000, semi: 2500, runnerUp: 5000, champion: 10000 },
  difficulty: { easy: { xp: 0.75, cash: 0.8 }, normal: { xp: 1, cash: 1 }, hard: { xp: 1.25, cash: 1.2 } },
};
```

The rate tables in sections 12.2 and 12.3, and the amenity and booster tables in 12.4, go in `data.mjs` as data as
well.

---

## 16. Save data

- **Where:** `localStorage` key `nova-mobile.novamon.save`, as JSON. Wrap reads and writes in try/catch. If storage is
  refused, the game still runs and shows a "Progress isn't being saved in this browser" notice, as music-tutor does.
- **When:** after each day, after each sanctioned match round, and after any change on the Roster, Gym or Market
  screens.
- **Shape:**
  ```js
  { format: 1, version: "0.1.0", seed, rng, season, week, day, difficulty, playerGymId,
    gyms: [...], fighters: {id: ...}, mons: {id: ...}, moves: {id: ...}, freeAgents: [...], wild: {...},
    schedule: [...], results: [...], fans: {...}, unaligned, hall: [...], lastReport, match | null, settings }
  ```
- **Size:** about 15 gyms × 15 fighters × 4 mons = 900 mons at the most. Keep each mon to about 300 bytes of JSON by
  using short keys (`lv`, `st: [hp,atk,def,spa,spd,spe]`, and so on) and storing moves by id. Never store battle logs.
  `lastReport` keeps only the last day's seeds and snapshots. The target is under 400 KB for a late-game save, against
  the 1 MB budget (SPEC 3).
- **Migration:** `readSave(json)` checks `format` and fills in missing fields with defaults, so a newer version can
  open an older save. A save it can't read is kept under `nova-mobile.novamon.save.broken` and the game starts fresh,
  with a notice.
- **Backup:** Settings has **Export save** (downloads a `.json` file) and **Import save** (a file picker, then a
  confirm).
- **A mid-match save** stores `match` (the field, the round and the side to act), so closing the app during a swap
  phase resumes at that phase.

---

## 17. Screens and controls

The layout is portrait and one-thumbed. Main actions go at the bottom, where the thumb reaches. Every touch target is
at least 44 × 44 CSS pixels (SPEC 4.1). Text is at least 15 CSS pixels. Content stays inside the safe area.

### 17.1 Navigation

A **bottom tab bar** with 5 tabs: **Today**, **Roster**, **League**, **Gym** and **Market**. A header shows the date,
the cash (a number that counts up and down) and the record (W–L). Settings sits behind a gear icon in the header.
During a sanctioned match, the tab bar is hidden until the match ends.

### 17.2 Title and new game

- **Title:** the game logo, plus **Continue** (shown when a save exists), **New game** and **How to play**.
- **New game:** one step at a time, on 4 short screens.
  1. **Pick your gym type** from a 3 × 5 grid of type badges. Each shows its specialty stat.
  2. **Your name**, with first and last fields and a 🎲 random button.
  3. **Your Boss specialty**, from 6 stat chips, each with a one-line description.
  4. **Difficulty**, then **Start**.

  The Boss starts with 2 level 1 mons, and 2 fighters are hired at their asking salaries.

### 17.3 Today

- **Top:** a card with this week's opponent ("Sunday vs The Rock Gym (away)"), both records, and the opponent's top 3
  fighters' types.
- **Middle:** a scrolling list with **one card per fighter**. It shows the portrait, name, personality chip, happiness
  face and mon icons, plus a 3-way segmented control: **Home**, **Away** and **Rest**.
  - Picking **Away** opens a sheet: a list of gyms (type badge, rating, record), then zones (the fighter there, their
    rating, their lead mon's type). It shows the type advantage against the fighter's lead mon as ▲ or ▼.
  - A strategy chip (Aggressive, Smart or Steady) is on each card. Tapping it cycles the strategy.
- **Bottom:** a big **Play Day** button, with **Auto** and **Sim to match day** as smaller buttons beside it.
- **On day 7 the button is "Go to Match"**, which opens the lineup screen (17.6).

### 17.4 Day report

This opens after **Play Day**.

- **Highlight:** a headline for the day's best moment, for example "Rosa's Embercub swept 3 mons!".
- **Each exhibition** is a row: our fighter vs theirs, W or L, and the XP gained. Tap the row to watch it (17.5).
- **Level ups** get a celebration card, with the stat points shown going into bars. A new move offer ("Learn
  Blaze Fang? Replace…") is a choice.
- **Money and fans:** today's income with a breakdown, and the change in fans.
- **Bottom:** a **Next day** button, which goes back to Today.

### 17.5 Battle viewer

- **Layout:** the two mons face each other. Each has a portrait, name, level, type badge, an animated health bar and
  endurance pips.
- **Each turn** shows:
  - the move name banner, colored by type
  - a hit flash and the damage number
  - "Super effective!", "Not very effective…" and "Critical!" callouts
  - "Missed!"
  - booster arrows (▲ ATK)
  - obedience slips ("Cocky Rex ignores the plan!")
- **When a mon faints,** it drops and fades out, and the next one slides in.
- **Controls:** speed ×1 or ×2 (about 0.8 s a turn at ×1), **Skip** to the result, and **Close**.
- **Data:** the viewer replays a battle by running the battle function again with the stored seed and snapshots. The
  animation plays the event list.

### 17.6 Sanctioned match

- **Lineup:** a vertical list of zones (zone 1 at the top). Each row has an "our slot" and a "their slot". The
  opponent's lineup is shown as soon as it's fixed (it's placed blind, section 11.1). Our fighters are in a tray at the
  bottom: drag them, or tap one then tap a slot. There are **Auto lineup** and **Start match** buttons.
- **Round playback:** the zones resolve one after another with short animations, about 1.5 s each, each a small
  version of the battle viewer. Tap a zone to watch its full battle. There's a scoreboard at the top: HOME 2 – 1 AWAY,
  Round 3.
- **Swap phase:**
  - **The zone board** shows each fighter's chip with their lead mon's health, and modifier tags (🏠 +DEF, ⚔ +ATK,
    ⚡ unchallenged +SPD, 🐢 moved −SPD).
  - **To move a fighter,** tap them, and the legal target zones glow. A preview shows the new modifiers.
  - **Buttons:** **Undo**, **Done** and **Auto-manage**.
  - **When we're away,** the home side's moves are shown first, with arrows.
- **Result:** "WIN 4–2". It shows the fan change, the gate (attendance × price for a home match), the XP awards, and
  any eliminations of ours ("Leo was eliminated").

### 17.7 Roster

- **The list:** a card for each fighter (rating, salary, happiness, mons) that can be sorted by rating, salary or
  happiness.
- **Fighter detail:**
  - the portrait
  - the personality and its effects in plain words
  - the strategy picker
  - happiness and its last changes
  - salary, plus a **Give raise** button when one is due
  - mons in battle order, which can be dragged to reorder
  - **Transfer mon** and **Release fighter** buttons, each with a confirm
- **Mon detail:**
  - portrait, name (tap to rename), type, level and an XP bar
  - six stat bars, each showing the base value and the bonuses as a lighter segment
  - 4 move cards: type, kind icon, power, accuracy %, priority (⚡ for 1) and endurance cost pips
  - friendship hearts, with the current owner and any former owners
  - record (wins and KOs)

### 17.8 League

- **Standings:** a compact table with rank, gym badge, W–L, point difference and a form strip (the last 5 results as
  dots). Our row is highlighted. A line marks the 8th place cut.
- **Schedule:** a week picker, with that week's 7 matches and the bye. Past weeks show their scores.
- **Playoffs:** a bracket, from week 21.
- **Gym profile:** opened by tapping a gym. It shows the boss, specialty, fans (by tier), capacity, top fighters and
  the record against us.
- **Hall of Champions.**

### 17.9 Gym

- **Finances:** cash, a bar chart of the last 4 weeks' income against expenses, and next payday's total.
- **Tickets:** a price stepper (−/+ in steps of 1, from 0 to 60) with a live estimate: "Expected match day: 640 fans,
  6,400 coins".
- **Advertising:** a weekly budget stepper.
- **Zones:** a 3 × 5 grid. Locked zones show their unlock price.
- **Amenities and boosters:** shop cards with the cost, the effect, the number owned and a **Buy** button.

### 17.10 Market

- **Free agents:** a card for each, with rating, mons, asking salary and this week's tryout record (section 10.4). A
  bid stepper. Shows "Leading bid hidden — results Sunday".
- **Wild mons:** cards for this week's 2 wild mons, with a **Give to…** picker.

### 17.11 Settings and help

- Music and effects volume, haptics on or off, battle speed, and "Auto-manage all matches".
- Export and import save, and **New game** (with a confirm).
- **How to play:** 6 short illustrated cards that explain the week, exhibitions, the sanctioned match and swaps, types,
  money and fans, and people.

### 17.12 Feel

The other NOVA Mobile carts are polished, and this one should be too. The motions listed here are decoration, so they
can live in the interface layer. Touches give haptics where the phone allows them (`navigator.vibrate`) and can be
turned off.

| Event | Animation | Haptic |
|---|---|---|
| Cards | slide in with easing | none |
| Cash changes | the number counts up or down | none |
| Health bar | eases down, with a white "ghost" bar trailing | none |
| A win | confetti | success |
| Level up | stars burst | tap |
| A hit | — | tick |
| Elimination | — | thud |
| Respect for "reduced motion" | shorter animations, no confetti | none |

---

## 18. Art and audio

The implementer makes the art and sound.

### 18.1 Art direction

- **Two looks at once:** a Saturday-morning monster cartoon meets a sports broadcast. Bright, saturated creatures with
  bold outlines and soft shading, set against crisp scoreboard-style UI (dark navy panels, white type, the 15 type
  colors as accents).
- **The look of each gym** comes from its type color (section 3), like a team jersey.
- The game's style is its own. The NOVA brand colors are for the website only (nova-mobile `AGENTS.md`).
- **Format:** pictures are PNG or WebP with transparent backgrounds, drawn at 2× the size they're shown at.

### 18.2 Asset list

| Asset | Count | Size | Notes |
|---|---|---|---|
| Mon portraits | 45 (3 species × 15 types); at least 15 for phase 1 | 512 × 512 | Facing right. The viewer mirrors the left mon. Name each species, for example Fire: Embercub, Pyrrot, Cindrake |
| Type badges | 15 | 128 × 128 | A round icon on the type color |
| Fighter portraits | 24 (12 female, 12 male) | 256 × 256 | Bust shots with a neutral background. Tinted in the gym color in the interface |
| Boss portrait | 2 (female, male) | 256 × 256 | Can be chosen at a new game |
| Gym crests | 15 | 256 × 256 | Shown in the league table, the match header and the poster |
| Arena backgrounds | 15 (one per gym type); at least 3 generic for phase 1 | 720 × 900 | For the battle viewer, behind the mons |
| Zone board tile | 1 to 3 | 720 × 140 | A strip for each zone row in the sanctioned match |
| Kind icons | 3 | 64 × 64 | Physical (fist), special (swirl), booster (up arrow) |
| Stat icons | 6 | 64 × 64 | HP, ATK, DEF, SPATK, SPDEF, SPD |
| Happiness faces | 5 | 64 × 64 | For the 5 happiness steps |
| Amenity icons | 11 + 7 boosters | 128 × 128 | |
| Logo | 1 | about 600 × 300 | "NOVAMON GYM MANAGER" |
| Poster | 1 | **1200 × 630** | Required by the manifest (SPEC 9.2) |
| App icon | 1 | **512 × 512** | Required by the manifest |

- The shared NOVA Mobile assets (`docs/SHARED_ASSETS.md`) can supply coins, trophies, stars, hearts and navigation
  icons. Copy them into `carts/novamon/assets/` and list them in `game.json`.
- List the authors and the licenses of anything not made for the cart in `game.json` `credits`.

### 18.3 Audio

Synthesize audio in the browser with Web Audio, as `marketbound` and `maestro` do, or use short sample files.
Effects can duck the music.

- **Music loops:**
  - title (big and brassy)
  - hub and planning (light and bouncy)
  - battle (driving)
  - match day (stadium drums)
  - victory sting
  - defeat sting
  - season champion fanfare
- **Effects:**
  - a tap
  - a toggle
  - coins
  - a hit, a super-effective hit and a crit
  - a miss
  - a faint
  - a level up
  - a booster
  - crowd cheer and crowd groan
  - a whistle (round start)
  - a buzzer (elimination)
- **Audio starts after the first touch** (SPEC 7). Music and effects have separate volume settings.

---

## 19. Build phases

Each phase leaves the game playable from start to finish.

| Phase | Contents | Done when |
|---|---|---|
| **1: Core** | Sections 2 to 11, the league with AI assignments and lineups, the battle viewer, the Today, Report, Match, Roster (read-only plus strategy and order) and League screens, saves, and a minimum set of art | A whole season can be played to a champion, and the tests in section 20 pass |
| **2: Economy** | Section 12 (money, attendance, fans, amenities, boosters), the Gym screen, zone unlocks, AI spending | Fans move between gyms over a season, and the balance targets (section 20.2) are met |
| **3: People** | Section 13 (happiness, salaries, payday choices, free agency and bidding, tryouts, friendship, transfers, wild mons), the Market screen, the offseason | A gym can lose a fighter, sign a new one and carry on into season 2 |
| **4: Polish** | All 45 mon portraits, 15 arenas, full audio, How to play, the Hall of Champions, the awards | — |

In phase 1, the economy is stubbed with fixed cash and no salaries. To give fighters new mons, phase 1 includes the
wild mons part of section 13.5.

The first pull request in nova-mobile is this spec alone (SPEC 13.1). The cart's pull requests then follow the phases.

---

## 20. Tests and balance checks

### 20.1 Rule tests (`tests/novamon.test.mjs`, node:test, run by `tools/verify.js`)

- **Type chart:**
  - all 225 entries are in {0.25, 0.5, 1, 2}
  - the spot checks Fire→Grass = 2, Water→Fire = 2, Electric→Ground = 0.25, Ghost→Normal = 0.25 and
    Dragon→Dragon = 2 hold
  - it agrees with the table in section 3
- **Generation:**
  - a level 1 mon has 12 points with every stat ≥ 1
  - a mon has 4 moves, at most 1 booster, and the first two of its own type
  - every move's fields are in range
  - priority 1 moves are about 20% of 10,000 generated moves (±2%)
- **Damage:** the formula in section 7.4 gives a fixed result for a fixed seed and inputs (a golden value), and the
  minimum damage is 1.
- **Termination:** 10,000 random battles, with random levels from 1 to 50 and random moves, all end within the turn
  cap. 1,000 random sanctioned matches all end within the round cap.
- **Turn order:** priority 1 beats a faster priority 2 move, and a faster mon goes first when priorities are equal.
- **Personalities:** over 10,000 level ups for a Strong fighter, about 75% of points go to ATK (±2%). A strong
  personality's minus stat never gets a point.
- **Schedule:**
  - in weeks 1 to 15 each pair of gyms meets exactly once
  - every week has 7 matches and 1 bye
  - each gym has 9 to 11 home matches in the 20 weeks
- **Standings and playoffs:** a fixed set of results sorts as expected, ties included, and the bracket seeds 1 v 8 and
  so on.
- **Sanctioned match rules:**
  - moving gives −50% SPD
  - stay bonuses don't apply in round 1
  - the referee pairing step makes progress
  - points equal eliminations
- **Determinism:** `newGame({...}, 1234)`, then 30 days of `playDay` with Auto plans, gives the same state hash every
  run, and the same as a save, a load and 15 more days.
- **Saves:**
  - `readSave(JSON.parse(JSON.stringify(state)))` round-trips
  - an old save with fields missing loads with defaults
  - a 10-season bot save is under 1 MB
- **Economy** (phase 2):
  - fans are conserved: the sum over gyms plus unaligned always equals `worldFans`
  - cash never goes below 0
  - no value is ever NaN
- **Free agency** (phase 3): the highest bid wins, a tie is broken by a seeded coin flip, and unsigned free agents are
  gone after the week.

### 20.2 Balance bot (a node script in `carts/novamon/tests/`, not run in CI)

The bot plays 200 seeded seasons with the player's gym on **Auto** for everything, on Normal. These are the starting
targets to tune `CONFIG` toward:

- The auto-managed player gym makes the playoffs in **40% to 65%** of seasons. Better play should beat that.
- **Battle length:** the median battle takes 4 to 8 turns, and fewer than 1% reach the turn cap.
- **Sanctioned matches:** they last 3 to 8 rounds, and the referee pairing step fires in fewer than 10% of matches.
- **Type matchups:** a 2× type advantage between equal mons wins 70% to 85% of battles.
- **Economy:**
  - cash after season 1 is between 0.5× and 4× the starting cash for an auto gym
  - no gym holds more than 25% of all fans after 5 seasons
  - the unaligned pool falls below 20% by about season 3
- **Speed:** one `playDay` stays under 150 ms on the reference phone. Measure it on a desktop too and record both.

The bot writes a summary table to the console, and the results are noted in this spec's Status line when they're
tuned.

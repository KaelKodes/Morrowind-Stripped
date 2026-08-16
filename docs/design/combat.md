# Physical Combat Design

Design target: honest contact like modern action RPGs, with Morrowind’s skill fantasy preserved through **quality and stamina cost**, never ghost misses.

## Pillars

1. **Contact is honest** — if a swing/projectile connects, it hits.
2. **Defense is intentional** — no passive auto-block RNG.
3. **Block is safe; parry is skill expression.**
4. **Stamina is the governor** — one shared pool for attack, block, parry, sprint, etc.
5. **Skills reshape cost, efficiency, and power** — never whether the animation lied.

---

## Attack (melee)

- Contact = hit. No miss roll.
- Weapon skill scales **damage**, cadence / charge quality, and control — not hit chance.
- Light stamina cost on swings; higher on power attacks.
- Stagger is restrained:
  - Normal hits: rare / light, threshold-based
  - Power attacks: real stagger potential
  - No perpetual flinch machine

### Power attacks

- Higher stamina cost
- Higher damage
- Higher block/parry absorb cost for the defender
- Better chance to push toward guard-break
- Still always-hit if undefended contact lands

---

## Shield block (active)

- Hold to raise shield (no passive auto-block).
- While blocking:
  - Front-arc physical attacks can be blocked
  - Continuous **stamina drain** to hold
  - **Block skill** lowers hold drain
  - Movement penalized; cannot attack/cast while hard-blocking
- On blocked hit:
  - Stamina impact cost **scales with attacker swing strength**
  - If defender cannot pay the full impact cost → **tramp-through**
    - **Full damage**
    - **Guard break**
    - Stamina dump
    - Short recovery before guard can be raised again

Block either holds or it doesn’t. No soft half-block consolation on tramp-through.

---

## Parry

- Timed defense with weapon ready (press block near impact).
- **Attempt cost:** 25% of a successful attack’s stamina cost (paid on attempt).
- On successful timing, must still **absorb** the hit:
  - Absorb cost **scales with swing strength** (same family of curve as shield impact)
  - If short on stamina, **the unpaid remainder tramples through as damage**
- Successful **full** parry:
  - Negates the absorbed hit
  - Opens a riposte window
  - Tiny stagger on the opponent
  - Riposte deals **+5% damage**

### Riposte

- Costs **the same stamina as a normal attack**
- Reward is tempo (tiny stagger + 5%), not a free execute

### Parry vs shield

| | Shield block | Parry |
|---|---|---|
| Hold drain | Yes | No (attempt cost instead) |
| Can’t afford absorb | Full tramp-through + guard break | Remainder damage (partial fail) |
| Best at | Endurance / turtle turns | Tempo / punish |

---

## Weapon styles

### One-hand + shield

- Best sustained defense
- Block skill matters hard
- Can still weapon-parry

### Two-handed

- No shield block
- Defense = footwork, armor, parry
- Slightly wider parry window, slightly higher parry absorb cost
- Stronger offense / power-attack pressure

### Hand-to-hand

- Fast, lower per-hit damage, lower attack stamina
- No shield
- Can parry; absorb efficiency worse than armed parry
- Wins on tempo and fatigue pressure

---

## Armor

Armor reduces damage **after** a successful connect (including tramp-through remainder).  
Armor never creates miss chance.

| Class | Role |
|---|---|
| Unarmored | Mobility / stamina recovery |
| Light | Skirmish reduction, low penalty |
| Medium | Hybrid |
| Heavy | Best reduction, worst move/recovery |

Heavier armor can make defense recovery a bit more expensive. Armor **type skills** improve that lane’s efficiency (see progression docs).

---

## Ranged physical

- Projectiles **always hit on contact** (aim, cover, block, dodge — no RNG miss).
- Marksman improves **damage, draw speed, stability**, not ghost accuracy.
- Raised shields **can block** arrows/throws; impact stamina scales with shot power.
- Can’t pay → full tramp-through + guard break (same as melee).
- Projectile parry is allowed, but usually a stamina waste unless you convert into a close-gap punish.

---

## Magic combat

Magic is **rare** in this world and should feel exceptional when it appears.

- Spells do **not** auto-connect. The caster must **aim and actually hit** the target (player skill / placement).
- On connect, resolve in order:
  1. Raised-shield partial mitigation for eligible direct damage (see below), if any
  2. Resist / Reflect / Absorb / other magicka defenses
  3. Final damage or effect
- Magic is not a common substitute for steel; most fights are physical.

### Magic vs shields

- No full spell block by default.
- Raised mundane shields can **partially mitigate Destruction-like direct damage** (never 100%).
- Only the **mitigated portion** costs block stamina.
- Unmitigated remainder continues into resist/reflect resolution and does **not** charge block stamina.
- Spell parry / bat: **no for now** (possible perk later).
- Enchanted shields are the future “actually good vs magic” fantasy.

### Mitigation order (current lock, revisit in playtest)

On a connecting destruction hit against a raised shield:

1. **Shield mitigation** (partial)
2. **Resist / Reflect / related effects** on the remainder

Working numbers for raised shield vs destruction:

- Low Block / poor shield: ~15–25% mitigated
- Scales with Block + shield quality toward ~40–50% max
- Never full immunity

---

## NPC parity

NPCs use the same verbs:

- Hold-block, run out of stamina, get trampled
- Attempt parries at skill-influenced competence
- Elites manage stamina and punish; trash mostly swings

---

## Open playtest knobs

- Exact hold-drain and impact-cost curves
- Parry window lengths by skill
- 2H parry window / absorb deltas
- Shield-vs-magic mitigation caps
- Whether vanilla-style cast-chance failure exists at all (default lean: no ghost fails; aim + magicka + defenses matter)

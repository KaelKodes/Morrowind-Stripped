# Progression, Professions, and Authority

Morrowind-Stripped uses Morrowind’s native **Combat / Stealth / Magic** split as the three combat professions, plus exclusive crafting professions, teacher-gated advancement, and a player-driven economy.

## Core rules

- Each character has **1 combat profession + 1 crafting profession**.
- Skill tiers (every 20 points):
  1. Novice (0–19)
  2. Apprentice (20–39)
  3. Journeyman (40–59)
  4. Expert (60–79)
  5. Master (80–100)
- **For now, tiers are level-cap gates only.** Being granted Apprentice/Journeyman/etc. lets you raise that skill into that band. Extra per-tier mechanical unlocks are TBD and will be decided later with players.
- **Combat / magic skills:** anyone may use them in the **Novice band**. Past Novice requires a **designated teacher** and profession ownership (or Great Teacher grant).
- **Crafting:** profession-exclusive. No off-profession crafting verbs or gated materials.
- High skill ≠ teacher. Only appointed teachers can grant advancement.
- Authority cascades from **Admin / Great Teacher** downward so the world can eventually self-govern.

---

## Combat professions

Mapped from vanilla specializations:

| Profession | Vanilla spec | Fantasy |
|---|---|---|
| **Warrior** | Combat | Martial backbone, shield game, heavy frontline |
| **Ranger** | Stealth | Ranged / skirmish / mobility (not the Hunter job) |
| **Scholar** | Magic | Magic-attuned learner; no free spells or ranks |

### Warrior — Combat

**Armor lanes:** Heavy, Medium

**Owns past Novice:**

- Long Blade, Blunt Weapon, Axe, Spear
- **Block**
- Heavy Armor, Medium Armor
- Athletics (past 19; shared gate with Ranger)

**Notes:**

- Short Blade is Ranger-owned.
- **Armorer is removed from combat progression** and folded into smith crafting professions.

### Ranger — Stealth

**Armor lanes:** Light, Medium

**Owns past Novice:**

- Marksman, Short Blade, Hand-to-hand
- Light Armor, Medium Armor
- Sneak
- Acrobatics (past 19; shared gate with Warrior)

**Notes:**

- Sneak stays on the Ranger sheet, but the **Thief House** are the ones who teach and advance it.
- **Security is not a Stealth/Ranger skill.** It is **Thief House only**.
- Mercantile / Speechcraft are not hard-owned combat power yet (RP / soft systems later).
- Hunter is a **crafting profession**; Ranger is the stealth combat path. Name overlap is acceptable.

**Archery pillars:** damage, draw speed, stability. Hit = hit.

### Scholar — Magic

**Armor lanes:** Unarmored, Light  
*(Vanilla Morrowind has no Oblivion-style armored cast penalty, so Light is allowed.)*

**Starts with:** better Intelligence / magicka only.

**Owns past Novice:**

- Alteration, Conjuration, Destruction, Illusion, Mysticism, Restoration
- Unarmored

**Notes:**

- Scholars do **not** start with spells or free magic ranks. Everything is taught.
- **Alchemy and Enchant crafting verbs/advancement are craft-profession only.**
- A Scholar who also takes Alchemist or Enchanter may get an **RP / affinity bonus**, not free access without the craft.

### Shared mobility gates

- **Athletics** and **Acrobatics:** universal through **19**.
- Past 19: advanceable by **Warrior or Ranger** (shared gate).
- Scholar stays capped at 19 unless specially granted.

### Block ownership

- Block above Novice is **Warrior-owned**.
- Others may flail at Novice block quality only.

---

## Attribute → skill reference (vanilla chart, our gates)

| Attribute | Skills | Our gate |
|---|---|---|
| Endurance | Heavy Armor, Medium Armor, Spear | Warrior (Ranger also Medium) |
| Strength | Acrobatics, Armorer, Axe, Blunt, Long Blade | Warrior melee; Acrobatics shared mobility; Armorer → smith crafts |
| Agility | Block, Light Armor, Marksman, Sneak | Block → Warrior; Light/Marksman/Sneak → Ranger (Sneak via Thief House teachers) |
| Speed | Athletics, Hand-to-hand, Short Blade, Unarmored | Athletics shared mobility; H2H + Short Blade → Ranger; Unarmored → Scholar |
| Personality | Illusion, Mercantile, Speechcraft | Illusion → Scholar; Merc/Speech soft/RP for now |
| Intelligence | Alchemy, Conjuration, Enchant, Security | Conjuration → Scholar; Alchemy/Enchant → crafts; **Security → Thief House only** |
| Willpower | Alteration, Destruction, Mysticism, Restoration | Scholar |
| Luck | — | General spice |

---

## Crafting professions

Crafting is hard-gated. If you don’t have the profession, you don’t get the verb.

| Profession | Exclusive verbs / outputs | Depends on |
|---|---|---|
| **Hunter** | Hides → leather | Animals in the world |
| **Leatherworker** | Leather clothing / armor | Hunter leather |
| **Prospector** | Ore → ingots | Veins |
| **Lumberjack** | Wood → timber / coal | Trees |
| **Weaponsmith** | Weapons | Ingots, wood, leather as needed |
| **Armorsmith** | Armor | Ingots, leather, etc. |
| **Blacksmith** | Weapons **and** armor | Same supply chain; **rare superseding path** |
| **Tailor** | Cloth / silk clothing | **Cotton** (content to add); **silk** likely from spiders/similar drops |
| **Alchemist** | Potions via alchemy tools | Ingredients (see gathering) |
| **Enchanter** | Enchanted items / scrolls; may craft Soultrap weapons/scrolls for others | Filled soul gems via network (casters / their own trap gear) |
| **Cook** | Meals / food benefits | Raw meat, fish, ingredients |

### Gathering / material chain

| Source | Who can get it | Becomes |
|---|---|---|
| Animal hides | **Hunter only** | Leather → Leatherworker / smiths as needed |
| Ore veins | **Prospector only** | Ingots → smiths |
| Trees | **Lumberjack only** | Timber / coal → smiths etc. |
| Flowers / most plants | **Anyone** | Alchemy ingredients (and similar) |
| Souls / filled gems | Enchanters don’t casually farm souls alone. Souls come from people who can cast **Soultrap** and fill gems, or from **weapons/scrolls the Enchanter makes** so others can trap for them. Niche skill; hard to train without a network. | Enchanted gear / scrolls |
| Cotton | World content to add; Tailor input | Cloth goods |
| Silk | Likely spider (or similar) drops — content TBD | Fine cloth / Tailor input |
| Raw meat / fish | World creature drops / fishing content | Cook meals |

Smiths (weapon/armor/blacksmith) pull from **ingots + wood + leather** as recipes require. That is the cross-profession economy pressure.

### Economy notes

- **Raw meat / fish / plant ingredients** need a full loot/gather table retune.
- **Cotton must be present** in the world for Tailor to function.
- Equipment from monsters/chests is **very rare**. Most gear is player-made or exceptional finds.
- The intended game is an **economy / society sim**: work, guard, govern, teach — then also survive player-driven great threats.

### Blacksmith rarity

- Supersedes Weaponsmith + Armorsmith.
- Requires training in both paths **or** GM grant.
- Intentionally scarce (order-of-magnitude: ~5 per server vibe). Do not encourage wide adoption.

---

## Teaching and authority

- Only **designated teachers** grant advancement.
- A Great Teacher / Admin can appoint deputies (example: guild second-in-command) with authority to teach/grant up to a defined cap (typically one tier below).
- Advancement is expected to be **RP-heavy**: tasks, travel, reports, proving readiness before ranks/spells are granted.
- Goal: start Admin-gated, end player-self-governed if culture holds.

### Thief House

- Not a combat profession.
- Owns **Security** entirely (House-only skill path).
- Also teaches and advances **Sneak** for Rangers (and any specially granted students).
- Requires future lock/ownership overhaul so player property isn’t freely pickable while instanced dungeon locks/traps still work.

### Merchant / Priest

- Roleplay identities, not gated combat/crafting jobs.

---

## Player Monster Characters (PMCs)

Examples: werewolves, vampires, cultists, necromancers.

- Granted by application and/or in-game events.
- Strict RP rules.
- Extra abilities normal players do not have.
- **Additional layer on top of** normal 1 combat + 1 craft professions.
- **Full PMC rules = separate deep dive** (not part of this design pass).

---

## Platform

Built on **OpenMW** plus a **custom server engine** (Tamriel Online stack). Profession gates, economy verbs, and chargen live in that mod/script layer.

Local project path on your machine: `D:\Tamriel Online`  
*(Not available in this cloud agent workspace — only `Morrowind-Stripped` is linked here.)*

---

## Parked / TBD

- **Chargen** — custom modstack/scripts; deep dive when ready
- **PMC rules** — separate deep dive
- Per-tier mechanical payoffs beyond the level-cap gate (sit-down with players)
- Spider/silk drop tuning; cotton world placement
- Full mob/fish/plant/chest loot table rewrite
- Mercantile / Speechcraft soft systems
- Whether Armorer-as-repair exists as a smith-only verb distinct from crafting
- Who may cast Soultrap (Novice anyone vs taught) vs Enchanter-made trap gear dependency

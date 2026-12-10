# Slay the Spire 2 — Deepsearch Notes

**Status as of December 10, 2026**  
Developed and published by **Mega Crit**. Entered Steam Early Access on **March 5, 2026**. Sold over 3 million copies in the first week. Actively updated.

---

## Overview

*Slay the Spire 2* is a roguelike deck-building game. The core loop remains familiar: select a character, climb a procedurally generated Spire across 3 Acts (branching maps with combat, elites, events, rest sites, and merchants), build a deck, collect relics and potions, and survive turn-based combat where enemy intents are telegraphed.

You draw 5 cards and start with 3 Energy each turn. Unspent Energy is lost; the hand discards at the end of the turn (unless modified). Thin, focused decks (roughly 10–20 cards) still win.

The game was rebuilt in the **Godot** engine after an initial Unity period. Mega Crit switched following Unity’s 2023 runtime fee controversy.

---

## Core Gameplay Loop

- Pick a character with a unique starting deck and card pool.
- Navigate a map of nodes: normal fights (card reward + gold + possible potion), elites (relic), events, rest sites (heal/upgrade/smith), merchants, and bosses.
- Combat is turn-based. Read enemy intent icons every turn.
- After each act boss, interact with an **Ancient** for blessings.
- Goal: clear the Spire (or die and try again). Progression tracked via **Epochs / Timeline** (global unlocks) and per-character **Ascension**.

**Alternate Acts**: Each Act has two variants randomly selected per run (e.g., Act 1: Overgrowth jungle vs. Underdocks flooded harbor). Different enemies, elites, bosses, events, and environments.

---

## New and Evolved Mechanics

### Enchantments
Permanent card modifiers applied during a run (often from events). Add powerful effects (keywords, damage boosts, cost reductions) but frequently with trade-offs. A single card can hold multiple Enchantments. Distinct from normal upgrades. Shown with purple text and icons.

### Afflictions
Enemy-applied temporary modifiers on your cards during combat:
- **Bound**: Only 1 Bound card can be played each turn (clears at end of turn).
- **Entangled**: Costs +1 Energy.
- **Galvanized**: Take damage when played (stackable).
- **Hexed**: Gains Ethereal.
- **Ringing**: You can only play 1 card this turn.
- **Smoggy**: Cannot play additional Skills this turn.
- Others inject status cards (e.g., Lure causes HP loss on draw).

### Quest Cards
Unplayable cards from specific Unknown events that act as multi-step objectives (dead draws until completed). Examples:
- **Byrdonis Egg**: Hatch at a Rest Site → gain 0-cost 14-damage Byrd Swoop.
- **Spoils Map**: Carry through an Act → ~600 gold.
- **Lantern Key**: Unlocks a special event chain.

### Ancients
Replaces the old boss relic system. After bosses / at Act starts, powerful beings offer choices of blessings/relics with personalities and trade-offs. Neow still appears at the start with varied options. Healing is reduced on higher Ascension.

### Co-op Mode
Up to 4 players online.
- Shared map (path voting possible).
- Simultaneous turns.
- Independent decks and health pools.
- Enemies have more HP and often target everyone; debuffs can apply broadly.
- Multiplayer-exclusive cards for sharing Block, doubling ally attacks, energy transfer, etc.
- Downed players revive with 1 HP after combat; the run ends only if all fall.

### Epochs / Timeline
Global metaprogression that unlocks characters, cards, relics, and lore fragments across all runs (instead of purely per-character leveling).

### Ascension
Per-character difficulty ladder (A1–A10, stacking modifiers). Examples:
- A1: More elites.
- A2: Ancients heal only 80% of missing HP.
- A3: Reduced gold.
- A4: Fewer potion slots.
- A5: Starting curse (Ascender’s Bane).
- Higher levels: Tougher enemies, rarer cards, double final boss, etc.

**New modes (beta as of late 2026)**:
- **Blitz**: Condensed pure deckbuilding (no map, gold irrelevant). Unlocks after any Ascension run.
- **Dread**: Extreme mode. Requires A10 on every character. All Ascension modifiers + bosses buff act enemies + stacking curses.

Other systems include more full-screen events, crafting/enchanting options, and expanded keywords.

---

## Characters

Main branch currently has five (three returning with reworks, two new). **The Fool** is on the public-beta branch.

### Ironclad (returning)
High HP, Strength/Vigor scaling, life-for-power trades, Exhaust synergies. Gameplan largely familiar.

### Silent (returning)
Poison, Shivs, card draw.  
**Sly** keyword: Sly cards play for free if discarded from hand during your turn. Enables explosive discard combos.

### Defect (returning)
Orbs (Lightning damage, Frost Block, Dark, Plasma energy) with Focus scaling and Evoke. Reworked kit.

### Necrobinder (new)
Low HP (~35). Never fights alone.
- **Summon Osty**: Reanimated skeletal hand that tanks and attacks independently. Can be strengthened on subsequent summons.
- **Doom**: Stack a threshold on enemies. When their current HP ≤ Doom, they die instantly (ignores Block). Strong in co-op (shared stacks).
- **Souls**: 0-cost tokens for draw/exhaust engines.

### Regent (new)
Secondary persistent **Stars** resource (no turn reset, no hard cap). Starts with some via relic (Divine Right).
- Many cards cost Energy + Stars or scale with banked Stars.
- **Forge**: Upgrades the **Sovereign Blade** (Retain attack that grows stronger for the combat).
- Can transform hand cards into temporary minions (e.g., Guards → Minion Sacrifice for Block).
- Core tension: banking Stars vs. spending for tempo.

### The Fool (beta — first Early Access addition)
Silly musician/bard with a bow.
- **Arrows**: Can stay Impaled in enemies and return to hand. Aim adds damage to the next Arrow.
- Musical **Melodies** (Wah / Cho / Ki) started by specific cards.
- **Sadness** cards that clog the hand (convertible to Joy).
- **Stretch**: Extra Block the next time a card gives Block.
- Starting relic: Song Bow (grants Aim each combat).

The Watcher has not returned yet. More characters are planned.

---

## Graphics and Presentation

Rebuilt in **Godot** for higher-resolution 2D assets, smoother animations, and more VFX than the original.

Art direction (led in part by Marlowe Dobbe) evolves the original hand-drawn style while keeping it recognizable:
- More **playful** tone and colorful (while retaining some dark/creepy elements).
- **Crisper** and less painterly look.
- Significantly **livelier** with far more character/enemy animations, transitions, and VFX (sparkles, fire, particles).
- More **cinematic** full-screen art and event illustrations.
- Weird, expressive creature designs with hidden faces and motifs that feel bigger and more epic.

Combat and map screens show clean, vibrant 2D with clear UI, animated characters/enemies, and atmospheric environments. Card art remains high-quality and thematic. Early Access has seen progressive polish (including full boss animations).

---

## Engine

- Migrated from Unity to **Godot** (open-source, MIT license) after Unity’s 2023 runtime fee proposal.
- Mega Crit tested Godot with a short jam (*Dancing Duelists*) before fully committing.
- Benefits include better 2D pipeline, git-friendly scene files, lighter weight, and no runtime fees.
- UI-heavy nature of the game required extra polish time.

---

## Current Status (December 2026)

- **Main branch**: ~v0.111.1 (Major Update #3, mid-November 2026). Includes new Neow relics, multiplayer cards, keyboard-only mode, balance changes, additional languages, and improved animations.
- **Public beta**: Further ahead (v0.113.x–v0.114.x) with The Fool, Blitz, and Dread modes.
- Reviews: Very Positive overall.
- Steam Deck Verified. Controller support. Steam Workshop modding available.
- Early Access expected to continue with more content, balance, a true ending, and additional modes before full release.

---

## Key Differences from Original *Slay the Spire*

| Feature              | Original          | Slay the Spire 2                     |
|----------------------|-------------------|--------------------------------------|
| Engine               | LibGDX            | Godot                                |
| Co-op                | Mods only         | Official 4-player                    |
| Boss rewards         | Relic pool        | Ancients with choices                |
| Acts                 | Fixed             | Alternate variants                   |
| Card modifiers       | Upgrades only     | Enchantments + Afflictions           |
| Characters           | 4                 | 5+ (Fool on beta)                    |
| Art / Animation      | Minimalist        | Livelier, more VFX, full-screen art  |
| Metaprogression      | Per-character     | Global Epochs / Timeline             |

---

*Compiled from public sources, Steam pages, wikis, reviews, and developer updates as of December 10, 2026. Information may change with further Early Access patches.*

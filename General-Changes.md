# General Changes

This page contains general changes made in PD2 Reawakening relative to vanilla PD2.

## Class Changes

- All movement skills are now usable in town.

## Corruptions

- Hellfire Torch can now be corrupted using Tainted Worldstone Shard, with the same corruption outcomes as Annihilus.

## Gambling

- Circlet base type can no longer be gambled.

## Mercenaries

#### Act 4 Light

- Casts Holy Nova instead of Holy Light
- Casts Lower Resist, no longer has Sanctuary aura
- Merc Mastery now grants Magic Skill Damage

#### Act 4 Dark

- Merc Mastery now grants Magic Skill Damage

## Uber Ancients

- Now drop runes and gems in their stacked form
- Drops the new [orbs](Orbs "Orbs") and [fate cards](Fate-Card "Fate Card")

## Reawakening rules retained in Season 14

- Killable monsters newly added in Season 14 receive Reawakening's resistance cap: resistances at or above 100 become 95. The rule excludes Prime Evils, uncounted event monsters, town NPCs, and the Bitter Depths sarcophagus.
- PvP charm rows are retained for stable item IDs, but their `spawnable` field is 0.
- Reawakening's **Loyalty helm** runeword is retained alongside Season 14's separate Loyalty spear and bow runewords.

These rules are documented in the [Season 14 merge decisions](https://github.com/synpoox/pd2-reawakening/blob/f80ab35/docs/s14-merge/README.md).

## Drops and density

The repository's feature overview describes a **500% increase to rune drops** and broader increases in other drops. Exact distributions are defined in [TreasureClassEx.txt](https://github.com/synpoox/pd2-reawakening/blob/f80ab35/data/global/excel/TreasureClassEx.txt); the percentage alone does not give a per-monster drop chance.

Release builds provide 1×, 2×, 3×, 5×, and 10× density variants. These multiply monster density and unique-pack counts in Levels; unique-pack counts cap at 255.

---

[Home](Home) · [Sources and maintenance](Sources) · [Archived source](https://web.archive.org/web/20241006003843/https://pd2reawakening.com/wiki/index.php?title=General_Changes)

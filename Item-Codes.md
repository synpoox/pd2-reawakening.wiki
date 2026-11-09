# Reawakening Item Codes

These codes identify Reawakening items in loot filters and cube recipes. The displayed name is resolved from the current English string tables; internal names may differ (for example, `mfo` is **Ancient Orb**, although its internal row still says Mythic Orb).

| Display name | Code | Internal type |
| --- | --- | --- |
| Ancient Orb | `mfo` | `norb` |
| Divine Orb | `dvo` | `norb` |
| Regal Orb | `rgo` | `norb` |
| Chaos Orb | `cho` | `norb` |
| Orb of Unmaking | `oou` | `norb` |
| Tainted Jeweller's Orb | `tjo` | `norb` |
| Hatred Ember | `heo` | `norb` |
| Terror Ember | `teo` | `norb` |
| Destruction Ember | `deo` | `norb` |
| Lawful Sentence | `fsls` | `fash` |
| Luminescence | `fslu` | `fash` |
| Ammuit Treasure | `fsat` | `fash` |
| Untethered Soul | `fsus` | `fash` |
| Rotting Bride | `fsrb` | `fash` |
| The Man from the High Castle | `fstm` | `fash` |
| Dawn | `fsdn` | `fash` |
| Heritage | `fsht` | `fash` |
| Eternal Damnation | `fsed` | `fash` |
| The Gilded Dream | `fsgd` | `fash` |
| Legacy of Cain | `fslc` | `fash` |
| The Hellforge's Secret | `fshs` | `fash` |
| Pendant of the Void | `fspv` | `fash` |
| Cartographer's Favor | `fscf` | `fash` |
| Chaos Stone | `fscs` | `fash` |
| The Awakening | `fsta` | `fash` |
| Hood of the Archangel | `fsha` | `fash` |
| The Corrupt | `fstc` | `fash` |
| The Dark Wanderer | `fsdw` | `fash` |
| The Summit | `fsts` | `fash` |
| Deckard's Gift | `fsdg` | `fash` |
| Deckard's Stash | `fsds` | `fash` |
| Deckard's Blessing | `fsdb` | `fash` |
| The Fall of Tristram | `fstf` | `fash` |
| Jordan's Perfected Stone | `fsjp` | `fash` |
| The Arcane Pact | `fsap` | `fash` |
| The Lifespring | `fstl` | `fash` |
| Demonic Infusion | `fsdi` | `fash` |
| Bloodlust | `fsbl` | `fash` |
| Serpent's Fang | `fssf` | `fash` |
| Serpent's Embrace | `fsse` | `fash` |
| The Elementalist's Ward | `fsew` | `fash` |
| The Slayer's Gambit | `fssg` | `fash` |
| The Unstoppable Force | `fstu` | `fash` |
| Mana Weaver | `fsmw` | `fash` |
| The Armory | `fsar` | `fash` |
| The Weaponry | `fstw` | `fash` |
| Empower | `fsem` | `fash` |
| Prismatic Splinters | `fsps` | `fash` |
| Momentum Shift | `fsms` | `fash` |
| Larzuk's Anvil | `fsla` | `fash` |
| The False Reflection | `fsfr` | `fash` |
| Bottled Radiance | `fsbr` | `fash` |
| The Lord of Terror | `fslr` | `fash` |
| Victory | `fsvi` | `fash` |
| The Brotherhood | `fstb` | `fash` |
| The Fallen Archangel | `fsfa` | `fash` |
| Blessing of Might | `fsbm` | `fash` |
| The Destruction | `fstd` | `fash` |
| The Chaos | `fsch` | `fash` |
| The Enlightened | `fste` | `fash` |
| Ascension | `fsas` | `fash` |
| Unbending Will | `fsuw` | `fash` |
| The Mind | `fsmi` | `fash` |
| The Lost Traveler | `fslt` | `fash` |
| Akara's Jewelry Box | `fsaj` | `fash` |
| The Void | `fstv` | `fash` |
| Winter's End | `fswe` | `fash` |
| Resilience | `fsre` | `fash` |
| The Prince of Hatred | `fsph` | `fash` |
| Eternal Coin | `ncoi` | `scro` |
| Awakened Worldstone Shard | `awst` | `corr` |
| Vial of Awakening | `dvia` | `norb` |
| Relic of the Nephalem | `rotf` | `norb` |
| Relic of the Void | `rotv` | `norb` |
| Relic of the False Prophet | `rofp` | `norb` |

## Loot filter example

```text
ItemDisplay[dvia OR mfo OR dvo OR rgo OR cho OR tjo OR oou OR heo OR teo OR deo OR rotf OR rotv OR rofp]: %NAME%
ItemDisplay[CARD]: %NAME%
```

Place matching rules above rules that would hide these items. See the [repository filter instructions](https://github.com/synpoox/pd2-reawakening#adding-new-orbscards-to-your-filter) for a styled example.

---

[Home](Home) · [Sources](Sources)

Repository source: [Misc.txt](https://github.com/synpoox/pd2-reawakening/blob/f80ab35/data/global/excel/Misc.txt)

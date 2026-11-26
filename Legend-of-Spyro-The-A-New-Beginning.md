# Legend of Spyro, The - A New Beginning

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B3YP-r0-0dc54e9f679d2dd6.html)** · **[Save Format Map](Legend-of-Spyro-The-A-New-Beginning-Save-map)**

- **Full Release Title:** Legend of Spyro, The - A New Beginning (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `B3YP` / `B3Y`
- **Release Key:** `B3YP-r0-0dc54e9f679d2dd6`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/B3YP-r0-0dc54e9f679d2dd6-boot.png) ![Loaded](screenshots/B3YP-r0-0dc54e9f679d2dd6-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Legend of Spyro, The - A New Beginning Save Map](Legend-of-Spyro-The-A-New-Beginning-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/legend-of-spyro-the-a-new-beginning/legend-of-spyro-the-a-new-beginning.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/legend-of-spyro-the-a-new-beginning/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `36` · **Caller Chains:** `7` · **Python-Verified Checksums:** `2`

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Late-Game Synthesized Save:** [b3yp_lategame.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/b3yp_lategame.sav) (`EEPROM 64K (8 KiB)`, `rol32_add_le`, `gbakit save verify`: OK)
  - **State Summary:** Activated Slot 0 with maxed breath/upgrade stats and progression counters across 4 verified rol32_add_le checksums.

| Baseline | Late-Game Save |
| :---: | :---: |
| ![B3YP Baseline](images/late-game-saves/b3yp_early_level_load.png) | ![B3YP Late-Game Save](images/late-game-saves/b3yp_late_04_stage_action.png) |

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `B3YE` (`B3YE-r0-0bc0197b4db95dbd`, header family `B3Y`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 609,408 B (595.1 KiB) (3.63%) | 566 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,964,511 B (2.83 MiB) (17.67%) | 1 |
| **Unknown** | 13,203,297 B (12.59 MiB) (78.70%) | 539 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 1,106 |
| **Coverage %** | **21.30%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 490 / 1,106 (44.30%) | — |

- **Top Identified Formats:** `audio.engine-sw-sample` (86 · 523,326 B (511.1 KiB)) · `gfx.gba-palette` (478 · 81,536 B (79.6 KiB)) · `compress.bios-huffman` (1 · 4,354 B (4.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001B3050` | 1,041,836 B (1017.4 KiB) | `5.999` bits/B | 0 |
| `0x00AC99E8` | 943,640 B (921.5 KiB) | `7.034` bits/B | 0 |
| `0x00144DBC` | 451,188 B (440.6 KiB) | `6.615` bits/B | 0 |
| `0x00800820` | 354,016 B (345.7 KiB) | `4.688` bits/B | 0 |
| `0x00C32C20` | 347,304 B (339.2 KiB) | `4.122` bits/B | 0 |

- **Download Asset Map:** [`B3YE-r0-0bc0197b4db95dbd.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B3YE-r0-0bc0197b4db95dbd.asset-map.json.gz) (68,534 B (66.9 KiB))

```sh
gzip -dk B3YE-r0-0bc0197b4db95dbd.asset-map.json.gz && gbakit map verify rom.gba B3YE-r0-0bc0197b4db95dbd.asset-map.json
gbakit assets export rom.gba --asset-map B3YE-r0-0bc0197b4db95dbd.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,572` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `22` · LZ77 `0x11/12`: `25` · Huffman `0x13`: `14` · RLE `0x14/15`: `29`
- **Scene & Packaging Footprint:** `63` ROM pointer tables (`≥32` entries, `2` `≥200`) · `95` relative `u32` TOCs · `229` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0af920`, `0x0d9946`, `0x0dfd12`, `0x16bca8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

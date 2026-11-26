# Castlevania - Circle of the Moon

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AAME-r0-ad9fabaf4398e0f4.html)** · **[Save Format Map](Castlevania-Circle-of-the-Moon-Save-map)**

- **Full Release Title:** Castlevania - Circle of the Moon (USA)
- **Game Code / Family:** `AAME` / `AAM`
- **Release Key:** `AAME-r0-ad9fabaf4398e0f4`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Castlevania - Circle of the Moon Save Map](Castlevania-Circle-of-the-Moon-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/castlevania-circle-of-the-moon/castlevania-circle-of-the-moon.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/castlevania-circle-of-the-moon/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `5` · **Caller Chains:** `3` · **Python-Verified Checksums:** `1`

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Late-Game Synthesized Save:** [aame_lategame.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/aame_lategame.sav) (`SRAM (32 KiB)`, `sum8`, `gbakit save verify`: OK)
  - **State Summary:** Populated Dracula's Castle late-game save slot (DSS cards, map exploration, Nathan Graves progression) with verified sum8 slot checksum.

| Baseline | Late-Game Save |
| :---: | :---: |
| ![AAME Baseline](images/late-game-saves/aame_early_title_menu.png) | ![AAME Late-Game Save](images/late-game-saves/aame_late_02_file_select_loaded.png) |

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AAME` (`AAME-r0-2ea06ceae0d1c6c2`, header family `AAM`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,079,389 B (1.03 MiB) (12.87%) | 1,789 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,560,452 B (1.49 MiB) (18.60%) | 1 |
| **Unknown** | 5,748,767 B (5.48 MiB) (68.53%) | 1,511 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,301 |
| **Coverage %** | **31.47%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,964 / 3,301 (59.50%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (367 · 929,723 B (907.9 KiB)) · `gfx.gba-palette` (1,419 · 145,728 B (142.3 KiB)) · `audio.m4a-song-table` (1 · 3,640 B (3.6 KiB)) · `gba.rom-header` (1 · 192 B) · `compress.bios-huffman` (1 · 106 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001BBC18` | 1,125,324 B (1.07 MiB) | `7.368` bits/B | 0 |
| `0x00323354` | 450,616 B (440.1 KiB) | `7.168` bits/B | 0 |
| `0x00125894` | 246,612 B (240.8 KiB) | `6.097` bits/B | 0 |
| `0x002CE804` | 152,652 B (149.1 KiB) | `6.644` bits/B | 0 |
| `0x002FFAB4` | 145,536 B (142.1 KiB) | `7.266` bits/B | 0 |

- **Download Asset Map:** [`AAME-r0-2ea06ceae0d1c6c2.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AAME-r0-2ea06ceae0d1c6c2.asset-map.json.gz) (187,800 B (183.4 KiB))

```sh
gzip -dk AAME-r0-2ea06ceae0d1c6c2.asset-map.json.gz && gbakit map verify rom.gba AAME-r0-2ea06ceae0d1c6c2.asset-map.json
gbakit assets export rom.gba --asset-map AAME-r0-2ea06ceae0d1c6c2.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`4` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `9` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `26` ROM pointer tables (`≥32` entries, `9` `≥200`) · `51` relative `u32` TOCs · `293` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x12637c`, `0x13038a`, `0x17232a`, `0x18434c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

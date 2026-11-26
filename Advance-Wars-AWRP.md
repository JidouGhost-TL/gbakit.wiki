# Advance Wars

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AWRP-r0-9cc6db0832d7b725.html)** · **[Save Format Map](Advance-Wars-AWRP-Save-map)**

- **Full Release Title:** Advance Wars (Europe) (En,Fr,De,Es)
- **Game Code / Family:** `AWRP` / `AWR`
- **Release Key:** `AWRP-r0-9cc6db0832d7b725`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `Flash 512K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Advance Wars Save Map](Advance-Wars-AWRP-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/advance-wars-awrp/advance-wars-awrp.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/advance-wars-awrp/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `13` · **Caller Chains:** `2` · **Python-Verified Checksums:** `2`

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Late-Game Synthesized Save:** [awrp_lategame.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/awrp_lategame.sav) (`Flash 512K (64 KiB)`, `sum8_inv`, `gbakit save verify`: OK)
  - **State Summary:** Maxed session counter, War Room / Battle Map unlock flags, and sparse stride progression table with verified sum8_inv guard checksum.

| Baseline | Late-Game Save |
| :---: | :---: |
| ![AWRP Baseline](images/late-game-saves/awrp_early_mode_select.png) | ![AWRP Late-Game Save](images/late-game-saves/awrp_late_04_battlefield.png) |

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AWRE` (`AWRE-r1-4dd4bd22441f29b2`, header family `AWR`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,177,153 B (1.12 MiB) (28.07%) | 2,279 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 33,420 B (32.6 KiB) (0.80%) | 1 |
| **Unknown** | 2,983,731 B (2.85 MiB) (71.14%) | 1,952 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 4,232 |
| **Coverage %** | **28.86%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,345 / 4,232 (55.41%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (703 · 878,349 B (857.8 KiB)) · `gfx.gba-palette` (1,547 · 192,544 B (188.0 KiB)) · `compress.bios-rle` (25 · 62,326 B (60.9 KiB)) · `compress.bios-huffman` (1 · 32,958 B (32.2 KiB)) · `rom.multiboot` (1 · 8,984 B (8.8 KiB)) · `audio.m4a-song-table` (1 · 1,800 B (1.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001C8DA8` | 307,072 B (299.9 KiB) | `7.429` bits/B | 0 |
| `0x003BD0E0` | 240,788 B (235.1 KiB) | `6.726` bits/B | 2 |
| `0x0018AD3C` | 149,996 B (146.5 KiB) | `7.410` bits/B | 0 |
| `0x001685D4` | 141,128 B (137.8 KiB) | `6.683` bits/B | 0 |
| `0x00213D48` | 123,552 B (120.7 KiB) | `7.050` bits/B | 0 |

- **Download Asset Map:** [`AWRE-r1-4dd4bd22441f29b2.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AWRE-r1-4dd4bd22441f29b2.asset-map.json.gz) (250,548 B (244.7 KiB))

```sh
gzip -dk AWRE-r1-4dd4bd22441f29b2.asset-map.json.gz && gbakit map verify rom.gba AWRE-r1-4dd4bd22441f29b2.asset-map.json
gbakit assets export rom.gba --asset-map AWRE-r1-4dd4bd22441f29b2.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`5,305` ASCII strings · `29` Shift-JIS runs · `4` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `20` · LZ77 `0x11/12`: `40` · Huffman `0x13`: `8` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `36` ROM pointer tables (`≥32` entries, `5` `≥200`) · `0` relative `u32` TOCs · `238` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x030174`, `0x030228`, `0x030284` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0304d8`, `0x06aa20`, `0x06aa84`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07a1a2`, `0x0f615c`, `0x252cde`, `0x259aea`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

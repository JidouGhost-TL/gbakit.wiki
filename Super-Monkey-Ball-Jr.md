# Super Monkey Ball Jr.

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALUP-r0-8725f545f19362b1.html)** · **[Save Format Map](Super-Monkey-Ball-Jr-Save-map)**

- **Full Release Title:** Super Monkey Ball Jr. (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `ALUP` / `ALU`
- **Release Key:** `ALUP-r0-8725f545f19362b1`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/ALUP-r0-8725f545f19362b1-boot.png) ![Loaded](screenshots/ALUP-r0-8725f545f19362b1-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Super Monkey Ball Jr. Save Map](Super-Monkey-Ball-Jr-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/super-monkey-ball-jr/super-monkey-ball-jr.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/super-monkey-ball-jr/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `24` · **Caller Chains:** `4` · **Python-Verified Checksums:** `2`

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Late-Game Synthesized Save:** [alup_lategame.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/alup_lategame.sav) (`EEPROM 64K (8 KiB)`, `crc16_xmodem`, `gbakit save verify`: OK)
  - **State Summary:** Set all 25 progress bitfield bytes to 0xFF (unlocking Master Mode, Expert Extra, and Party Games) plus 999,999 high score with verified CRC16-XMODEM.

| Baseline | Late-Game Save |
| :---: | :---: |
| ![ALUP Baseline](images/late-game-saves/alup_early_character_stage.png) | ![ALUP Late-Game Save](images/late-game-saves/alup_late_03_stage_gameplay.png) |

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `ALUE` (`ALUE-r0-de40cac26ae34908`, header family `ALU`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 45,197 B (44.1 KiB) (1.08%) | 157 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 11,040 B (10.8 KiB) (0.26%) | 1 |
| **Unknown** | 4,138,067 B (3.95 MiB) (98.66%) | 141 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 299 |
| **Coverage %** | **1.34%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 161 / 299 (53.85%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (155 · 43,840 B (42.8 KiB)) · `compress.bios-lz77` (1 · 1,165 B (1.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002B0828` | 830,428 B (811.0 KiB) | `6.322` bits/B | 0 |
| `0x00176050` | 569,328 B (556.0 KiB) | `6.734` bits/B | 0 |
| `0x00104B20` | 464,144 B (453.3 KiB) | `6.728` bits/B | 0 |
| `0x0037B424` | 347,160 B (339.0 KiB) | `6.555` bits/B | 0 |
| `0x00273F1C` | 248,044 B (242.2 KiB) | `6.670` bits/B | 0 |

- **Download Asset Map:** [`ALUE-r0-de40cac26ae34908.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ALUE-r0-de40cac26ae34908.asset-map.json.gz) (20,754 B (20.3 KiB))

```sh
gzip -dk ALUE-r0-de40cac26ae34908.asset-map.json.gz && gbakit map verify rom.gba ALUE-r0-de40cac26ae34908.asset-map.json
gbakit assets export rom.gba --asset-map ALUE-r0-de40cac26ae34908.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`227` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `25` · LZ77 `0x11/12`: `172` · Huffman `0x13`: `13` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `17` ROM pointer tables (`≥32` entries, `1` `≥200`) · `3` relative `u32` TOCs · `241` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x038ef4`, `0x0391b0`, `0x03937c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03919c`, `0x039364`, `0x03a988`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x192c86`, `0x49eede`, `0x4c6090`, `0x566fe4` · ARM SWI 0x25 (`0xEF000025`): `0x67b6ec`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

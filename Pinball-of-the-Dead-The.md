# Pinball of the Dead, The

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/APDP-r0-57578a9edff81079.html)** · **[Save Format Map](Pinball-of-the-Dead-The-Save-map)**

- **Full Release Title:** Pinball of the Dead, The (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `APDP` / `APD`
- **Release Key:** `APDP-r0-57578a9edff81079`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/APDP-r0-57578a9edff81079-boot.png) ![Loaded](screenshots/APDP-r0-57578a9edff81079-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pinball of the Dead, The Save Map](Pinball-of-the-Dead-The-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/pinball-of-the-dead-the/pinball-of-the-dead-the.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pinball-of-the-dead-the/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `12` · **Caller Chains:** `2` · **Python-Verified Checksums:** `2`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `APDE` (`APDE-r0-7275aeee6b5fa6fd`, header family `APD`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,183,423 B (1.13 MiB) (14.11%) | 383 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 314,004 B (306.6 KiB) (3.74%) | 1 |
| **Unknown** | 6,891,181 B (6.57 MiB) (82.15%) | 306 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 690 |
| **Coverage %** | **17.85%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 419 / 690 (60.72%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (52 · 1,160,367 B (1.11 MiB)) · `gfx.gba-palette` (329 · 21,568 B (21.1 KiB)) · `audio.m4a-song-table` (1 · 1,296 B (1.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000700D8` | 727,104 B (710.1 KiB) | `6.924` bits/B | 0 |
| `0x00700B20` | 301,284 B (294.2 KiB) | `6.873` bits/B | 0 |
| `0x0058E0CC` | 294,464 B (287.6 KiB) | `2.787` bits/B | 0 |
| `0x005D610C` | 294,464 B (287.6 KiB) | `2.262` bits/B | 0 |
| `0x0025E124` | 285,728 B (279.0 KiB) | `4.282` bits/B | 0 |

- **Download Asset Map:** [`APDE-r0-7275aeee6b5fa6fd.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/APDE-r0-7275aeee6b5fa6fd.asset-map.json.gz) (41,265 B (40.3 KiB))

```sh
gzip -dk APDE-r0-7275aeee6b5fa6fd.asset-map.json.gz && gbakit map verify rom.gba APDE-r0-7275aeee6b5fa6fd.asset-map.json
gbakit assets export rom.gba --asset-map APDE-r0-7275aeee6b5fa6fd.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`7` ASCII strings · `49` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `36` · Huffman `0x13`: `13` · RLE `0x14/15`: `30`
- **Scene & Packaging Footprint:** `44` ROM pointer tables (`≥32` entries, `3` `≥200`) · `3` relative `u32` TOCs · `256` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ!` @ `0x7b265a`
- **Password UI Strings:** `enter password`, `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x03066e`, `0x05b44a`, `0x071c16`, `0x07f66c` · ARM SWI 0x25 (`0xEF000025`): `0x05718c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

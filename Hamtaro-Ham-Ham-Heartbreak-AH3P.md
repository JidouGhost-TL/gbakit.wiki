# Hamtaro - Ham-Ham Heartbreak

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AH3P-r0-401968322b324538.html)** · **[Save Format Map](Hamtaro-Ham-Ham-Heartbreak-AH3P-Save-map)**

- **Full Release Title:** Hamtaro - Ham-Ham Heartbreak (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AH3P` / `AH3`
- **Release Key:** `AH3P-r0-401968322b324538`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AH3P-r0-401968322b324538-boot.png) ![Loaded](screenshots/AH3P-r0-401968322b324538-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hamtaro - Ham-Ham Heartbreak Save Map](Hamtaro-Ham-Ham-Heartbreak-AH3P-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/hamtaro-ham-ham-heartbreak-ah3p/hamtaro-ham-ham-heartbreak-ah3p.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hamtaro-ham-ham-heartbreak-ah3p/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `11` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AH3E` (`AH3E-r0-06f359a322fdba92`, header family `AH3`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,563,653 B (1.49 MiB) (18.64%) | 3,129 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,260,232 B (1.20 MiB) (15.02%) | 1 |
| **Unknown** | 5,564,723 B (5.31 MiB) (66.34%) | 2,734 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 5,864 |
| **Coverage %** | **33.66%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,184 / 5,864 (54.30%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (2,382 · 1,451,125 B (1.38 MiB)) · `gfx.gba-palette` (743 · 42,016 B (41.0 KiB)) · `compress.bios-huffman` (1 · 36,924 B (36.1 KiB)) · `compress.bios-rle` (1 · 30,628 B (29.9 KiB)) · `audio.m4a-song-table` (1 · 2,768 B (2.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0060037C` | 339,668 B (331.7 KiB) | `6.796` bits/B | 0 |
| `0x0066FC30` | 264,200 B (258.0 KiB) | `6.027` bits/B | 0 |
| `0x0057CE94` | 257,812 B (251.8 KiB) | `6.354` bits/B | 0 |
| `0x005C3158` | 196,736 B (192.1 KiB) | `6.261` bits/B | 0 |
| `0x0052BD50` | 147,796 B (144.3 KiB) | `6.421` bits/B | 0 |

- **Download Asset Map:** [`AH3E-r0-06f359a322fdba92.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AH3E-r0-06f359a322fdba92.asset-map.json.gz) (318,477 B (311.0 KiB))

```sh
gzip -dk AH3E-r0-06f359a322fdba92.asset-map.json.gz && gbakit map verify rom.gba AH3E-r0-06f359a322fdba92.asset-map.json
gbakit assets export rom.gba --asset-map AH3E-r0-06f359a322fdba92.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`4` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `60` · LZ77 `0x11/12`: `57` · Huffman `0x13`: `4` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `57` ROM pointer tables (`≥32` entries, `6` `≥200`) · `0` relative `u32` TOCs · `228` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x011198`, `0x0111cc`, `0x011460` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x011458`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x27ca30`, `0x2ab664`, `0x2c2e2e`, `0x30ff20`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

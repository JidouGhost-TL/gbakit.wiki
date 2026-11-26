# J.League Winning Eleven Advance 2002

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2JJ-r0-49115d02cb64ae7c.html)** · **[Save Format Map](J-League-Winning-Eleven-Advance-2002-Save-map)**

- **Full Release Title:** J.League Winning Eleven Advance 2002 (Japan)
- **Game Code / Family:** `A2JJ` / `A2J`
- **Release Key:** `A2JJ-r0-49115d02cb64ae7c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A2JJ-r0-49115d02cb64ae7c-boot.png) ![Loaded](screenshots/A2JJ-r0-49115d02cb64ae7c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[J.League Winning Eleven Advance 2002 Save Map](J-League-Winning-Eleven-Advance-2002-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/j-league-winning-eleven-advance-2002/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 345,158 B (337.1 KiB) (4.11%) | 855 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 17,880 B (17.5 KiB) (0.21%) | 1 |
| **Unknown** | 8,025,570 B (7.65 MiB) (95.67%) | 761 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,617 |
| **Coverage %** | **4.33%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 924 / 1,617 (57.14%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (519 · 312,926 B (305.6 KiB)) · `gfx.gba-palette` (334 · 31,808 B (31.1 KiB)) · `audio.m4a-song-table` (1 · 232 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00464338` | 3,720,628 B (3.55 MiB) | `1.311` bits/B | 0 |
| `0x0022CBB4` | 738,900 B (721.6 KiB) | `7.137` bits/B | 0 |
| `0x0036113C` | 499,436 B (487.7 KiB) | `1.435` bits/B | 0 |
| `0x003DB048` | 339,164 B (331.2 KiB) | `1.284` bits/B | 0 |
| `0x002E1228` | 250,200 B (244.3 KiB) | `7.181` bits/B | 0 |

- **Download Asset Map:** [`A2JJ-r0-49115d02cb64ae7c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A2JJ-r0-49115d02cb64ae7c.asset-map.json.gz) (92,333 B (90.2 KiB))

```sh
gzip -dk A2JJ-r0-49115d02cb64ae7c.asset-map.json.gz && gbakit map verify rom.gba A2JJ-r0-49115d02cb64ae7c.asset-map.json
gbakit assets export rom.gba --asset-map A2JJ-r0-49115d02cb64ae7c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`5` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `28` · LZ77 `0x11/12`: `25` · Huffman `0x13`: `3` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `203` ROM pointer tables (`≥32` entries, `8` `≥200`) · `0` relative `u32` TOCs · `91` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x009c20`, `0x009f08`, `0x00a208` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0ca29c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x230f06`, `0x231a58`, `0x276a4e`, `0x28344a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

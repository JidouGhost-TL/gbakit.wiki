# Karnaaj Rally

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AYKE-r0-524502fd1c66112c.html)** · **[Save Format Map](Karnaaj-Rally-Save-map)**

- **Full Release Title:** Karnaaj Rally (USA, Europe)
- **Game Code / Family:** `AYKE` / `AYK`
- **Release Key:** `AYKE-r0-524502fd1c66112c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AYKE-r0-524502fd1c66112c-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Karnaaj Rally Save Map](Karnaaj-Rally-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/karnaaj-rally/karnaaj-rally.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/karnaaj-rally/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `2` · **Caller Chains:** `0` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 48,773 B (47.6 KiB) (0.58%) | 238 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 4,728 B (4.6 KiB) (0.06%) | 1 |
| **Unknown** | 8,335,107 B (7.95 MiB) (99.36%) | 230 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 469 |
| **Coverage %** | **0.64%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 238 / 469 (50.75%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (236 · 46,432 B (45.3 KiB)) · `audio.paragon5-sample` (1 · 2,149 B (2.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x005A7BA0` | 558,176 B (545.1 KiB) | `6.809` bits/B | 0 |
| `0x00529200` | 491,820 B (480.3 KiB) | `6.164` bits/B | 0 |
| `0x00799C5C` | 413,996 B (404.3 KiB) | `7.161` bits/B | 0 |
| `0x00052030` | 343,884 B (335.8 KiB) | `6.627` bits/B | 0 |
| `0x00750894` | 281,052 B (274.5 KiB) | `6.852` bits/B | 0 |

- **Download Asset Map:** [`AYKE-r0-524502fd1c66112c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AYKE-r0-524502fd1c66112c.asset-map.json.gz) (31,840 B (31.1 KiB))

```sh
gzip -dk AYKE-r0-524502fd1c66112c.asset-map.json.gz && gbakit map verify rom.gba AYKE-r0-524502fd1c66112c.asset-map.json
gbakit assets export rom.gba --asset-map AYKE-r0-524502fd1c66112c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`340` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `12` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `62` ROM pointer tables (`≥32` entries, `0` `≥200`) · `21` relative `u32` TOCs · `720` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`FLASH_512K`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ0123456789?` @ `0x3176c`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f67e8`, `0x0f6844`, `0x0f68ba`, `0x23efae`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

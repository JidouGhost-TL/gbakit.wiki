# Franklin's Great Adventures

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFLP-r0-66bfba421512e879.html)** · **[Save Format Map](Franklins-Great-Adventures-Save-map)**

- **Full Release Title:** Franklin's Great Adventures (Europe) (En,Fr,De,Es,It,Nl,Pt,Da)
- **Game Code / Family:** `BFLP` / `BFL`
- **Release Key:** `BFLP-r0-66bfba421512e879`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BFLP-r0-66bfba421512e879-boot.png) ![Loaded](screenshots/BFLP-r0-66bfba421512e879-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Franklin's Great Adventures Save Map](Franklins-Great-Adventures-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/franklins-great-adventures/franklins-great-adventures.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/franklins-great-adventures/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BFLE` (`BFLE-r0-9458fb793556202e`, header family `BFL`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,234,422 B (1.18 MiB) (29.43%) | 344 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 305,839 B (298.7 KiB) (7.29%) | 1 |
| **Unknown** | 2,654,043 B (2.53 MiB) (63.28%) | 343 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 688 |
| **Coverage %** | **36.72%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 345 / 688 (50.15%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (121 · 1,224,246 B (1.17 MiB)) · `gfx.gba-palette` (222 · 9,984 B (9.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00170024` | 408,812 B (399.2 KiB) | `5.279` bits/B | 0 |
| `0x001D3D30` | 330,504 B (322.8 KiB) | `5.318` bits/B | 0 |
| `0x0013004C` | 262,072 B (255.9 KiB) | `5.862` bits/B | 0 |
| `0x00318F68` | 183,358 B (179.1 KiB) | `7.116` bits/B | 1 |
| `0x00073260` | 181,932 B (177.7 KiB) | `4.971` bits/B | 0 |

- **Download Asset Map:** [`BFLE-r0-9458fb793556202e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BFLE-r0-9458fb793556202e.asset-map.json.gz) (40,444 B (39.5 KiB))

```sh
gzip -dk BFLE-r0-9458fb793556202e.asset-map.json.gz && gbakit map verify rom.gba BFLE-r0-9458fb793556202e.asset-map.json
gbakit assets export rom.gba --asset-map BFLE-r0-9458fb793556202e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,909` ASCII strings · `5` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `4` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `317` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c1d60`, `0x1051ae`, `0x1b1d28`, `0x20a5c8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

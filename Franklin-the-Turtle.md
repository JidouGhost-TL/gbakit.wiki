# Franklin the Turtle

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFKP-r2-a34ed93e2c398c50.html)** · **[Save Format Map](Franklin-the-Turtle-Save-map)**

- **Full Release Title:** Franklin the Turtle (Europe) (En,Fr,De,Es,It,Sv,No,Da,Fi) (Rev 2)
- **Game Code / Family:** `BFKP` / `BFK`
- **Release Key:** `BFKP-r2-a34ed93e2c398c50`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BFKP-r2-a34ed93e2c398c50-boot.png) ![Loaded](screenshots/BFKP-r2-a34ed93e2c398c50-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Franklin the Turtle Save Map](Franklin-the-Turtle-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/franklin-the-turtle/franklin-the-turtle.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/franklin-the-turtle/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `7` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BFKE` (`BFKE-r0-0c1f565afc9d3978`, header family `BFK`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,868,903 B (1.78 MiB) (44.56%) | 503 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 15,331 B (15.0 KiB) (0.37%) | 1 |
| **Unknown** | 2,310,070 B (2.20 MiB) (55.08%) | 421 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 925 |
| **Coverage %** | **44.92%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 528 / 925 (57.08%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (50 · 1,054,863 B (1.01 MiB)) · `audio.krawall-sample` (114 · 695,992 B (679.7 KiB)) · `gfx.gba-palette` (338 · 117,856 B (115.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0010F058` | 279,872 B (273.3 KiB) | `7.587` bits/B | 1 |
| `0x000000C0` | 279,380 B (272.8 KiB) | `6.236` bits/B | 0 |
| `0x002CE0B0` | 164,096 B (160.2 KiB) | `1.855` bits/B | 2 |
| `0x00282F2C` | 113,780 B (111.1 KiB) | `3.482` bits/B | 0 |
| `0x00183B14` | 91,136 B (89.0 KiB) | `2.698` bits/B | 2 |

- **Download Asset Map:** [`BFKE-r0-0c1f565afc9d3978.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BFKE-r0-0c1f565afc9d3978.asset-map.json.gz) (54,752 B (53.5 KiB))

```sh
gzip -dk BFKE-r0-0c1f565afc9d3978.asset-map.json.gz && gbakit map verify rom.gba BFKE-r0-0c1f565afc9d3978.asset-map.json
gbakit assets export rom.gba --asset-map BFKE-r0-0c1f565afc9d3978.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`3` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `8` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `0` `≥200`) · `8` relative `u32` TOCs · `229` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x079994`, `0x07a556`, `0x149bd0`, `0x14bea2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

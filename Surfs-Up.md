# Surf's Up

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BXUX-r0-c2ab1010beffafa1.html)** · **[Save Format Map](Surfs-Up-Save-map)**

- **Full Release Title:** Surf's Up (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BXUX` / `BXU`
- **Release Key:** `BXUX-r0-c2ab1010beffafa1`
- **Engine / SDK Community:** `comm-019`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Surf's Up Save Map](Surfs-Up-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/surfs-up/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BXUE` (`BXUE-r0-dc4c34baf53a64a0`, header family `BXU`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 142,735 B (139.4 KiB) (1.70%) | 984 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,681,340 B (2.56 MiB) (31.96%) | 1 |
| **Unknown** | 5,564,533 B (5.31 MiB) (66.33%) | 914 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,899 |
| **Coverage %** | **33.67%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,021 / 1,899 (53.77%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (12 · 84,615 B (82.6 KiB)) · `gfx.gba-palette` (970 · 53,600 B (52.3 KiB)) · `audio.m4a-song-table` (1 · 4,328 B (4.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0025C840` | 979,992 B (957.0 KiB) | `7.430` bits/B | 0 |
| `0x0034BE58` | 709,272 B (692.6 KiB) | `7.154` bits/B | 0 |
| `0x00502428` | 270,712 B (264.4 KiB) | `6.854` bits/B | 0 |
| `0x004C23A0` | 262,248 B (256.1 KiB) | `5.852` bits/B | 0 |
| `0x001C80DC` | 252,740 B (246.8 KiB) | `6.387` bits/B | 0 |

- **Download Asset Map:** [`BXUE-r0-dc4c34baf53a64a0.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BXUE-r0-dc4c34baf53a64a0.asset-map.json.gz) (117,512 B (114.8 KiB))

```sh
gzip -dk BXUE-r0-dc4c34baf53a64a0.asset-map.json.gz && gbakit map verify rom.gba BXUE-r0-dc4c34baf53a64a0.asset-map.json
gbakit assets export rom.gba --asset-map BXUE-r0-dc4c34baf53a64a0.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`32` ASCII strings · `33` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `5` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `2` `≥200`) · `32` relative `u32` TOCs · `190` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ad974`, `0x1770ca`, `0x3a1daa`, `0x5648c4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

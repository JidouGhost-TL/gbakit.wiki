# ESPN Winter X-Games Snowboarding 2002

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AWXE-r0-db4fd5751f0067c4.html)** · **[Save Format Map](ESPN-Winter-X-Games-Snowboarding-2002-Save-map)**

- **Full Release Title:** ESPN Winter X-Games Snowboarding 2002 (USA)
- **Game Code / Family:** `AWXE` / `AWX`
- **Release Key:** `AWXE-r0-db4fd5751f0067c4`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[ESPN Winter X-Games Snowboarding 2002 Save Map](ESPN-Winter-X-Games-Snowboarding-2002-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/espn-winter-x-games-snowboarding-2002/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 153,042 B (149.5 KiB) (3.65%) | 497 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 151,384 B (147.8 KiB) (3.61%) | 1 |
| **Unknown** | 3,889,878 B (3.71 MiB) (92.74%) | 473 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 971 |
| **Coverage %** | **7.26%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 505 / 971 (52.01%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (493 · 152,096 B (148.5 KiB)) · `studio.is-asc03` (2 · 410 B) · `audio.m4a-song-table` (1 · 344 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001A36B8` | 455,012 B (444.3 KiB) | `2.179` bits/B | 0 |
| `0x00040528` | 318,740 B (311.3 KiB) | `6.773` bits/B | 0 |
| `0x00131838` | 261,580 B (255.4 KiB) | `6.691` bits/B | 0 |
| `0x0021283C` | 171,628 B (167.6 KiB) | `3.156` bits/B | 0 |
| `0x002FEF48` | 149,980 B (146.5 KiB) | `2.553` bits/B | 0 |

- **Download Asset Map:** [`AWXE-r0-db4fd5751f0067c4.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AWXE-r0-db4fd5751f0067c4.asset-map.json.gz) (58,397 B (57.0 KiB))

```sh
gzip -dk AWXE-r0-db4fd5751f0067c4.asset-map.json.gz && gbakit map verify rom.gba AWXE-r0-db4fd5751f0067c4.asset-map.json
gbakit assets export rom.gba --asset-map AWXE-r0-db4fd5751f0067c4.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`5` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `24` · Huffman `0x13`: `14` · RLE `0x14/15`: `22`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `1` `≥200`) · `0` relative `u32` TOCs · `355` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x090884`, `0x0e2208`, `0x117a56`, `0x18d22c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

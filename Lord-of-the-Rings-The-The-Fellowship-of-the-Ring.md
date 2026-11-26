# Lord of the Rings, The - The Fellowship of the Ring

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALOE-r0-ef7529eacc8f68eb.html)** · **[Save Format Map](Lord-of-the-Rings-The-The-Fellowship-of-the-Ring-Save-map)**

- **Full Release Title:** Lord of the Rings, The - The Fellowship of the Ring (USA)
- **Game Code / Family:** `ALOE` / `ALO`
- **Release Key:** `ALOE-r0-ef7529eacc8f68eb`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 64K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Lord of the Rings, The - The Fellowship of the Ring Save Map](Lord-of-the-Rings-The-The-Fellowship-of-the-Ring-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lord-of-the-rings-the-the-fellowship-of-the-ring/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `41` · RLE (`0x30`): `1` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `ALOE` (`ALOE-r1-58ef7f240d222226`, header family `ALO`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 5,398,651 B (5.15 MiB) (64.36%) | 879 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 2,989,957 B (2.85 MiB) (35.64%) | 846 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,725 |
| **Coverage %** | **64.36%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 896 / 1,725 (51.94%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 4,303,400 B (4.10 MiB)) · `compress.bios-lz77` (41 · 1,011,595 B (987.9 KiB)) · `gfx.gba-palette` (835 · 82,400 B (80.5 KiB)) · `audio.m4a-song-table` (1 · 1,064 B (1.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002A6C28` | 507,840 B (495.9 KiB) | `4.575` bits/B | 0 |
| `0x003BA320` | 172,552 B (168.5 KiB) | `2.051` bits/B | 0 |
| `0x00222020` | 171,016 B (167.0 KiB) | `4.812` bits/B | 0 |
| `0x0032D1F8` | 155,760 B (152.1 KiB) | `4.876` bits/B | 0 |
| `0x00370424` | 155,344 B (151.7 KiB) | `4.795` bits/B | 0 |

- **Download Asset Map:** [`ALOE-r1-58ef7f240d222226.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ALOE-r1-58ef7f240d222226.asset-map.json.gz) (106,414 B (103.9 KiB))

```sh
gzip -dk ALOE-r1-58ef7f240d222226.asset-map.json.gz && gbakit map verify rom.gba ALOE-r1-58ef7f240d222226.asset-map.json
gbakit assets export rom.gba --asset-map ALOE-r1-58ef7f240d222226.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`4,434` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `37` · LZ77 `0x11/12`: `349` · Huffman `0x13`: `10` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `3` `≥200`) · `53` relative `u32` TOCs · `122` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0aea60`, `0x13ff82`, `0x20008c`, `0x443b92`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

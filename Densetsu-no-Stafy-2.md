# Densetsu no Stafy 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AVFJ-r0-09b45e8b4467bdc1.html)** · **[Save Format Map](Densetsu-no-Stafy-2-Save-map)**

- **Full Release Title:** Densetsu no Stafy 2 (Japan) (Virtual Console)
- **Game Code / Family:** `AVFJ` / `AVF`
- **Release Key:** `AVFJ-r0-09b45e8b4467bdc1`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AVFJ-r0-09b45e8b4467bdc1-boot.png) ![Loaded](screenshots/AVFJ-r0-09b45e8b4467bdc1-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Densetsu no Stafy 2 Save Map](Densetsu-no-Stafy-2-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/densetsu-no-stafy-2/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AVFJ` (`AVFJ-r0-57e1108d3ec3f3ff`, header family `AVF`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,521,326 B (3.36 MiB) (20.99%) | 3,241 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 4,251,996 B (4.06 MiB) (25.34%) | 1 |
| **Unknown** | 9,003,894 B (8.59 MiB) (53.67%) | 2,845 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 6,087 |
| **Coverage %** | **46.33%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,309 / 6,087 (54.36%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,416 · 3,123,032 B (2.98 MiB)) · `gfx.gba-palette` (1,818 · 227,136 B (221.8 KiB)) · `compress.bios-rle` (3 · 146,220 B (142.8 KiB)) · `compress.bios-huffman` (2 · 23,682 B (23.1 KiB)) · `audio.m4a-song-table` (1 · 1,064 B (1.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0099E354` | 2,440,016 B (2.33 MiB) | `6.912` bits/B | 1 |
| `0x0080936C` | 1,657,792 B (1.58 MiB) | `6.450` bits/B | 0 |
| `0x00383A18` | 416,220 B (406.5 KiB) | `3.898` bits/B | 0 |
| `0x006B9E09` | 198,771 B (194.1 KiB) | `2.282` bits/B | 0 |
| `0x00735318` | 117,248 B (114.5 KiB) | `2.073` bits/B | 0 |

- **Download Asset Map:** [`AVFJ-r0-57e1108d3ec3f3ff.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AVFJ-r0-57e1108d3ec3f3ff.asset-map.json.gz) (353,388 B (345.1 KiB))

```sh
gzip -dk AVFJ-r0-57e1108d3ec3f3ff.asset-map.json.gz && gbakit map verify rom.gba AVFJ-r0-57e1108d3ec3f3ff.asset-map.json
gbakit assets export rom.gba --asset-map AVFJ-r0-57e1108d3ec3f3ff.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`13` ASCII strings · `200` Shift-JIS runs · `3` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `87` ROM pointer tables (`≥32` entries, `8` `≥200`) · `9` relative `u32` TOCs · `168` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x22dd08`, `0x22ddd2`, `0x22def0`, `0x2e8680`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

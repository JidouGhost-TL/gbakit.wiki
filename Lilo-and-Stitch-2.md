# Lilo & Stitch 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BLSP-r0-b0bec90eb3e3e51b.html)** · **[Save Format Map](Lilo-and-Stitch-2-Save-map)**

- **Full Release Title:** Lilo & Stitch 2 (Europe) (En,Fr,De,Es)
- **Game Code / Family:** `BLSP` / `BLS`
- **Release Key:** `BLSP-r0-b0bec90eb3e3e51b`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Lilo & Stitch 2 Save Map](Lilo-and-Stitch-2-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lilo-and-stitch-2/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BLSE` (`BLSE-r0-c9be397256e0535c`, header family `BLS`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,393,856 B (1.33 MiB) (16.62%) | 788 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 269,972 B (263.6 KiB) (3.22%) | 1 |
| **Unknown** | 6,724,780 B (6.41 MiB) (80.17%) | 567 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,356 |
| **Coverage %** | **19.83%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 809 / 1,356 (59.66%) | — |

- **Top Identified Formats:** `compress.bios-huffman` (148 · 1,209,024 B (1.15 MiB)) · `gfx.gba-palette` (638 · 183,616 B (179.3 KiB)) · `audio.m4a-song-table` (1 · 1,024 B (1.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006F5FC4` | 549,180 B (536.3 KiB) | `6.691` bits/B | 0 |
| `0x00206640` | 343,388 B (335.3 KiB) | `4.591` bits/B | 0 |
| `0x00780A30` | 251,708 B (245.8 KiB) | `5.921` bits/B | 0 |
| `0x0067D500` | 236,504 B (231.0 KiB) | `6.236` bits/B | 8 |
| `0x006B70F8` | 178,492 B (174.3 KiB) | `6.424` bits/B | 0 |

- **Download Asset Map:** [`BLSE-r0-c9be397256e0535c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BLSE-r0-c9be397256e0535c.asset-map.json.gz) (89,488 B (87.4 KiB))

```sh
gzip -dk BLSE-r0-c9be397256e0535c.asset-map.json.gz && gbakit map verify rom.gba BLSE-r0-c9be397256e0535c.asset-map.json
gbakit assets export rom.gba --asset-map BLSE-r0-c9be397256e0535c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`20` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `8` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `2` `≥200`) · `328` relative `u32` TOCs · `624` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a5ece`, `0x0bad14`, `0x0e08ac`, `0x0fc618`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

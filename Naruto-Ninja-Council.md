# Naruto - Ninja Council

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A7AE-r0-0108679db5f628eb.html)** · **[Save Format Map](Naruto-Ninja-Council-Save-map)**

- **Full Release Title:** Naruto - Ninja Council (USA)
- **Game Code / Family:** `A7AE` / `A7A`
- **Release Key:** `A7AE-r0-0108679db5f628eb`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A7AE-r0-0108679db5f628eb-boot.png) ![Loaded](screenshots/A7AE-r0-0108679db5f628eb-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Naruto - Ninja Council Save Map](Naruto-Ninja-Council-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/naruto-ninja-council/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 16,712 B (16.3 KiB) (0.20%) | 233 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 377,844 B (369.0 KiB) (4.50%) | 1 |
| **Unknown** | 7,994,052 B (7.62 MiB) (95.30%) | 218 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 452 |
| **Coverage %** | **4.70%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 243 / 452 (53.76%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (231 · 15,552 B (15.2 KiB)) · `audio.m4a-song-table` (1 · 968 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00263C2C` | 869,332 B (849.0 KiB) | `2.595` bits/B | 0 |
| `0x00190110` | 866,588 B (846.3 KiB) | `2.618` bits/B | 0 |
| `0x004F4B38` | 734,268 B (717.1 KiB) | `4.697` bits/B | 0 |
| `0x00091C58` | 685,140 B (669.1 KiB) | `6.685` bits/B | 0 |
| `0x00700020` | 609,784 B (595.5 KiB) | `3.920` bits/B | 0 |

- **Download Asset Map:** [`A7AE-r0-0108679db5f628eb.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A7AE-r0-0108679db5f628eb.asset-map.json.gz) (30,339 B (29.6 KiB))

```sh
gzip -dk A7AE-r0-0108679db5f628eb.asset-map.json.gz && gbakit map verify rom.gba A7AE-r0-0108679db5f628eb.asset-map.json
gbakit assets export rom.gba --asset-map A7AE-r0-0108679db5f628eb.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`20` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `4` · RLE `0x14/15`: `25`
- **Scene & Packaging Footprint:** `68` ROM pointer tables (`≥32` entries, `3` `≥200`) · `44` relative `u32` TOCs · `323` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x275516`, `0x2e8d22`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

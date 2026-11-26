# Spyro - Season of Ice

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASYE-r0-d331abe19e3f02e2.html)** · **[Save Format Map](Spyro-Season-of-Ice-Save-map)**

- **Full Release Title:** Spyro - Season of Ice (USA)
- **Game Code / Family:** `ASYE` / `ASY`
- **Release Key:** `ASYE-r0-d331abe19e3f02e2`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ASYE-r0-d331abe19e3f02e2-boot.png) ![Loaded](screenshots/ASYE-r0-d331abe19e3f02e2-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Spyro - Season of Ice Save Map](Spyro-Season-of-Ice-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/spyro-season-of-ice/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `265` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 920,041 B (898.5 KiB) (10.97%) | 1,215 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 196,972 B (192.4 KiB) (2.35%) | 1 |
| **Unknown** | 7,271,595 B (6.93 MiB) (86.68%) | 945 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,161 |
| **Coverage %** | **13.32%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,270 / 2,161 (58.77%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (239 · 824,377 B (805.1 KiB)) · `gfx.gba-palette` (974 · 93,568 B (91.4 KiB)) · `audio.m4a-song-table` (1 · 1,904 B (1.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0055A020` | 532,796 B (520.3 KiB) | `2.875` bits/B | 0 |
| `0x006B6D40` | 299,712 B (292.7 KiB) | `5.268` bits/B | 0 |
| `0x00603220` | 262,432 B (256.3 KiB) | `5.186` bits/B | 0 |
| `0x00703970` | 247,440 B (241.6 KiB) | `5.359` bits/B | 0 |
| `0x004A9324` | 226,780 B (221.5 KiB) | `4.327` bits/B | 0 |

- **Download Asset Map:** [`ASYE-r0-d331abe19e3f02e2.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ASYE-r0-d331abe19e3f02e2.asset-map.json.gz) (130,053 B (127.0 KiB))

```sh
gzip -dk ASYE-r0-d331abe19e3f02e2.asset-map.json.gz && gbakit map verify rom.gba ASYE-r0-d331abe19e3f02e2.asset-map.json
gbakit assets export rom.gba --asset-map ASYE-r0-d331abe19e3f02e2.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`21` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `7` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `25` ROM pointer tables (`≥32` entries, `2` `≥200`) · `1` relative `u32` TOCs · `359` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x11327c`, `0x19bd1e`, `0x233056`, `0x24311c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

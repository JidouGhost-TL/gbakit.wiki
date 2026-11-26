# Spyro - Attack of the Rhynocs

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AOWE-r0-65a929eae6786ac3.html)** · **[Save Format Map](Spyro-Attack-of-the-Rhynocs-Save-map)**

- **Full Release Title:** Spyro - Attack of the Rhynocs (USA)
- **Game Code / Family:** `AOWE` / `AOW`
- **Release Key:** `AOWE-r0-65a929eae6786ac3`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AOWE-r0-65a929eae6786ac3-boot.png) ![Loaded](screenshots/AOWE-r0-65a929eae6786ac3-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Spyro - Attack of the Rhynocs Save Map](Spyro-Attack-of-the-Rhynocs-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/spyro-attack-of-the-rhynocs/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1203` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,734,359 B (1.65 MiB) (20.68%) | 1,989 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 934,612 B (912.7 KiB) (11.14%) | 1 |
| **Unknown** | 5,719,637 B (5.45 MiB) (68.18%) | 1,636 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,626 |
| **Coverage %** | **31.82%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,039 / 3,626 (56.23%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,303 · 1,654,375 B (1.58 MiB)) · `gfx.gba-palette` (684 · 77,568 B (75.8 KiB)) · `audio.m4a-song-table` (1 · 2,224 B (2.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00588920` | 233,952 B (228.5 KiB) | `4.389` bits/B | 0 |
| `0x004FEDB8` | 220,300 B (215.1 KiB) | `4.310` bits/B | 0 |
| `0x00494208` | 156,972 B (153.3 KiB) | `4.842` bits/B | 0 |
| `0x000C6320` | 155,952 B (152.3 KiB) | `6.052` bits/B | 0 |
| `0x000F2708` | 131,208 B (128.1 KiB) | `5.081` bits/B | 0 |

- **Download Asset Map:** [`AOWE-r0-65a929eae6786ac3.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AOWE-r0-65a929eae6786ac3.asset-map.json.gz) (184,007 B (179.7 KiB))

```sh
gzip -dk AOWE-r0-65a929eae6786ac3.asset-map.json.gz && gbakit map verify rom.gba AOWE-r0-65a929eae6786ac3.asset-map.json
gbakit assets export rom.gba --asset-map AOWE-r0-65a929eae6786ac3.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`17` ASCII strings · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `24` · LZ77 `0x11/12`: `28` · Huffman `0x13`: `10` · RLE `0x14/15`: `18`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `1` `≥200`) · `1` relative `u32` TOCs · `164` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x012990`, `0x012ba4`, `0x012c4c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x013438`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06e008`, `0x09d270`, `0x0e18d6`, `0x1f7520`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

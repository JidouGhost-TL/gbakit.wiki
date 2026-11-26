# Madden NFL 2005

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMFE-r0-01a800c3f736041f.html)** · **[Save Format Map](Madden-NFL-2005-Save-map)**

- **Full Release Title:** Madden NFL 2005 (USA)
- **Game Code / Family:** `BMFE` / `BMF`
- **Release Key:** `BMFE-r0-01a800c3f736041f`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BMFE-r0-01a800c3f736041f-boot.png) ![Loaded](screenshots/BMFE-r0-01a800c3f736041f-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Madden NFL 2005 Save Map](Madden-NFL-2005-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/madden-nfl-2005/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `6` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 139,265 B (136.0 KiB) (3.32%) | 801 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 254,660 B (248.7 KiB) (6.07%) | 1 |
| **Unknown** | 3,800,379 B (3.62 MiB) (90.61%) | 729 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,531 |
| **Coverage %** | **9.39%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 828 / 1,531 (54.08%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (794 · 97,888 B (95.6 KiB)) · `compress.bios-lz77` (6 · 41,185 B (40.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0011083C` | 479,704 B (468.5 KiB) | `6.043` bits/B | 0 |
| `0x00327670` | 163,424 B (159.6 KiB) | `4.354` bits/B | 0 |
| `0x0004E62C` | 139,996 B (136.7 KiB) | `6.611` bits/B | 0 |
| `0x000DEBF4` | 139,628 B (136.4 KiB) | `7.278` bits/B | 0 |
| `0x00192038` | 131,252 B (128.2 KiB) | `6.418` bits/B | 0 |

- **Download Asset Map:** [`BMFE-r0-01a800c3f736041f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BMFE-r0-01a800c3f736041f.asset-map.json.gz) (87,974 B (85.9 KiB))

```sh
gzip -dk BMFE-r0-01a800c3f736041f.asset-map.json.gz && gbakit map verify rom.gba BMFE-r0-01a800c3f736041f.asset-map.json
gbakit assets export rom.gba --asset-map BMFE-r0-01a800c3f736041f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`153` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `3` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `49` ROM pointer tables (`≥32` entries, `5` `≥200`) · `148` relative `u32` TOCs · `172` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0004fc`, `0x0005b4`, `0x000674` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x3bfaac`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0fc9ee`, `0x101344`, `0x1ca5ee`, `0x1ca5f0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

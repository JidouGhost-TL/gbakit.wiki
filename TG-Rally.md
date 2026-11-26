# TG Rally

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BTGP-r0-102ba4b4e893e055.html)** · **[Save Format Map](TG-Rally-Save-map)**

- **Full Release Title:** TG Rally (Europe)
- **Game Code / Family:** `BTGP` / `BTG`
- **Release Key:** `BTGP-r0-102ba4b4e893e055`
- **Engine / SDK Community:** `comm-023`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BTGP-r0-102ba4b4e893e055-boot.png) ![Loaded](screenshots/BTGP-r0-102ba4b4e893e055-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[TG Rally Save Map](TG-Rally-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tg-rally/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BTGE` (`BTGE-r0-1bbb24e62befc3ca`, header family `BTG`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,434,223 B (3.28 MiB) (81.88%) | 362 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 760,081 B (742.3 KiB) (18.12%) | 335 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 697 |
| **Coverage %** | **81.88%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 222 / 697 (31.85%) | — |

- **Top Identified Formats:** `studio.piff-rbhf` (150 · 3,231,868 B (3.08 MiB)) · `audio.gax-sample` (27 · 184,987 B (180.7 KiB)) · `gfx.gba-palette` (183 · 16,896 B (16.5 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000652BA` | 161,162 B (157.4 KiB) | `7.004` bits/B | 1 |
| `0x0009FF6E` | 133,450 B (130.3 KiB) | `7.275` bits/B | 1 |
| `0x0002483C` | 93,744 B (91.5 KiB) | `6.625` bits/B | 0 |
| `0x000C4B96` | 73,070 B (71.4 KiB) | `6.806` bits/B | 1 |
| `0x000000C0` | 65,084 B (63.6 KiB) | `6.732` bits/B | 0 |

- **Download Asset Map:** [`BTGE-r0-1bbb24e62befc3ca.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BTGE-r0-1bbb24e62befc3ca.asset-map.json.gz) (40,486 B (39.5 KiB))

```sh
gzip -dk BTGE-r0-1bbb24e62befc3ca.asset-map.json.gz && gbakit map verify rom.gba BTGE-r0-1bbb24e62befc3ca.asset-map.json
gbakit assets export rom.gba --asset-map BTGE-r0-1bbb24e62befc3ca.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`36` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `2` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `1` `≥200`) · `22` relative `u32` TOCs · `156` OAM metasprite hits · FourCC archives: `GAX2`, `PACK`, `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00c5c0`, `0x00c700`, `0x00c880` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00c5b8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x134ef4`, `0x14e956`, `0x31354e`, `0x342338`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

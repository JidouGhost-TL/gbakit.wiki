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
| **Identified** | 210,391 B (205.5 KiB) (5.02%) | 361 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 3,983,913 B (3.80 MiB) (94.98%) | 332 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 693 |
| **Coverage %** | **5.02%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 369 / 693 (53.25%) | — |

- **Top Identified Formats:** `audio.gax-sample` (34 · 185,119 B (180.8 KiB)) · `gfx.gba-palette` (325 · 24,800 B (24.2 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0021BA30` | 540,708 B (528.0 KiB) | `7.513` bits/B | 0 |
| `0x003937D4` | 444,460 B (434.0 KiB) | `7.993` bits/B | 0 |
| `0x0029FA74` | 438,824 B (428.5 KiB) | `7.457` bits/B | 0 |
| `0x00180E18` | 397,160 B (387.9 KiB) | `6.613` bits/B | 0 |
| `0x001E1DA0` | 215,716 B (210.7 KiB) | `6.551` bits/B | 0 |

- **Download Asset Map:** [`BTGE-r0-1bbb24e62befc3ca.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BTGE-r0-1bbb24e62befc3ca.asset-map.json.gz) (39,049 B (38.1 KiB))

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

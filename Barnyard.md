# Barnyard

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BBYX-r0-6ff7310164563ca8.html)** · **[Save Format Map](Barnyard-Save-map)**

- **Full Release Title:** Barnyard (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `BBYX` / `BBY`
- **Release Key:** `BBYX-r0-6ff7310164563ca8`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BBYX-r0-6ff7310164563ca8-boot.png) ![Loaded](screenshots/BBYX-r0-6ff7310164563ca8-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Barnyard Save Map](Barnyard-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/barnyard/barnyard.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/barnyard/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `12` · **Caller Chains:** `5` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BBYE` (`BBYE-r0-af94b4d8dc26800d`, header family `BBY`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 115,918 B (113.2 KiB) (1.38%) | 531 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 17,872 B (17.5 KiB) (0.21%) | 1 |
| **Unknown** | 8,254,818 B (7.87 MiB) (98.41%) | 506 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,038 |
| **Coverage %** | **1.59%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 535 / 1,038 (51.54%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (521 · 73,312 B (71.6 KiB)) · `audio.engine-sw-sample` (9 · 42,414 B (41.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00129E00` | 549,376 B (536.5 KiB) | `6.329` bits/B | 0 |
| `0x004A0A40` | 536,788 B (524.2 KiB) | `7.070` bits/B | 0 |
| `0x00577744` | 401,636 B (392.2 KiB) | `4.205` bits/B | 0 |
| `0x00776A88` | 366,076 B (357.5 KiB) | `6.984` bits/B | 0 |
| `0x006803E0` | 284,996 B (278.3 KiB) | `4.029` bits/B | 0 |

- **Download Asset Map:** [`BBYE-r0-af94b4d8dc26800d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BBYE-r0-af94b4d8dc26800d.asset-map.json.gz) (65,520 B (64.0 KiB))

```sh
gzip -dk BBYE-r0-af94b4d8dc26800d.asset-map.json.gz && gbakit map verify rom.gba BBYE-r0-af94b4d8dc26800d.asset-map.json
gbakit assets export rom.gba --asset-map BBYE-r0-af94b4d8dc26800d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`123` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `9` · RLE `0x14/15`: `23`
- **Scene & Packaging Footprint:** `42` ROM pointer tables (`≥32` entries, `1` `≥200`) · `114` relative `u32` TOCs · `382` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter code`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0cc95a`, `0x0ef536`, `0x0fee60`, `0x112cb8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

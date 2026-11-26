# Shrek - Swamp Kart Speedway

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AS4E-r0-29807b45c7faf85b.html)** · **[Save Format Map](Shrek-Swamp-Kart-Speedway-Save-map)**

- **Full Release Title:** Shrek - Swamp Kart Speedway (USA, Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `AS4E` / `AS4`
- **Release Key:** `AS4E-r0-29807b45c7faf85b`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AS4E-r0-29807b45c7faf85b-boot.png) ![Loaded](screenshots/AS4E-r0-29807b45c7faf85b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shrek - Swamp Kart Speedway Save Map](Shrek-Swamp-Kart-Speedway-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shrek-swamp-kart-speedway/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `1494` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AS4E` (`AS4E-r1-f429b77fbbac75ca`, header family `AS4`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,196,466 B (1.14 MiB) (14.26%) | 2,047 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,295,692 B (1.24 MiB) (15.45%) | 1 |
| **Unknown** | 5,896,450 B (5.62 MiB) (70.29%) | 1,579 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,627 |
| **Coverage %** | **29.71%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,016 / 3,627 (55.58%) | — |

- **Top Identified Formats:** `audio.konami-sample` (109 · 628,821 B (614.1 KiB)) · `compress.bios-rle` (1,503 · 449,885 B (439.3 KiB)) · `gfx.gba-palette` (434 · 117,568 B (114.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0027D0C0` | 471,360 B (460.3 KiB) | `3.301` bits/B | 1 |
| `0x004E0220` | 269,668 B (263.3 KiB) | `2.796` bits/B | 0 |
| `0x001EB280` | 154,144 B (150.5 KiB) | `3.854` bits/B | 0 |
| `0x00132F00` | 150,816 B (147.3 KiB) | `3.615` bits/B | 0 |
| `0x005268A8` | 150,108 B (146.6 KiB) | `4.721` bits/B | 0 |

- **Download Asset Map:** [`AS4E-r1-f429b77fbbac75ca.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AS4E-r1-f429b77fbbac75ca.asset-map.json.gz) (166,221 B (162.3 KiB))

```sh
gzip -dk AS4E-r1-f429b77fbbac75ca.asset-map.json.gz && gbakit map verify rom.gba AS4E-r1-f429b77fbbac75ca.asset-map.json
gbakit assets export rom.gba --asset-map AS4E-r1-f429b77fbbac75ca.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`126` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `45` · Huffman `0x13`: `11` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `30` ROM pointer tables (`≥32` entries, `16` `≥200`) · `9` relative `u32` TOCs · `333` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x49f1d6` · `0x49f214`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000410`, `0x000474`, `0x00049c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0007b0`, `0x00500c`, `0x005164`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x005634`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x64f3bc`, `0x654818`, `0x659998`, `0x663f68`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

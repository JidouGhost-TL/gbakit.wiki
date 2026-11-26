# Disney Sports - Basketball

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2AE-r0-2257e2afd309b29a.html)** · **[Save Format Map](Disney-Sports-Basketball-Save-map)**

- **Full Release Title:** Disney Sports - Basketball (USA)
- **Game Code / Family:** `A2AE` / `A2A`
- **Release Key:** `A2AE-r0-2257e2afd309b29a`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A2AE-r0-2257e2afd309b29a-boot.png) ![Live VRAM Tiles](screenshots/A2AE-r0-2257e2afd309b29a-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Disney Sports - Basketball Save Map](Disney-Sports-Basketball-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/disney-sports-basketball/disney-sports-basketball.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/disney-sports-basketball/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `17` · **Caller Chains:** `3` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `60` · RLE (`0x30`): `9833` · Compressed Pointer Tables: `30` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1246` non-zero tiles · `31` active palettes · VRAM ROM matches: `0/152` · PRAM ROM matches: `2/4`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 105,120 B (102.7 KiB) (0.63%) | 2,035 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 4,123,796 B (3.93 MiB) (24.58%) | 1 |
| **Unknown** | 12,548,300 B (11.97 MiB) (74.79%) | 1,824 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,860 |
| **Coverage %** | **25.21%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,389 / 3,860 (61.89%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,034 · 104,928 B (102.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00135A84` | 11,385,064 B (10.86 MiB) | `6.883` bits/B | 0 |
| `0x00060920` | 61,132 B (59.7 KiB) | `6.432` bits/B | 0 |
| `0x000133B0` | 49,728 B (48.6 KiB) | `6.702` bits/B | 0 |
| `0x00027040` | 48,756 B (47.6 KiB) | `6.629` bits/B | 0 |
| `0x00076474` | 40,844 B (39.9 KiB) | `6.406` bits/B | 0 |

- **Download Asset Map:** [`A2AE-r0-2257e2afd309b29a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A2AE-r0-2257e2afd309b29a.asset-map.json.gz) (222,875 B (217.7 KiB))

```sh
gzip -dk A2AE-r0-2257e2afd309b29a.asset-map.json.gz && gbakit map verify rom.gba A2AE-r0-2257e2afd309b29a.asset-map.json
gbakit assets export rom.gba --asset-map A2AE-r0-2257e2afd309b29a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`14` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `56` ROM pointer tables (`≥32` entries, `8` `≥200`) · `40` relative `u32` TOCs · `171` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x157b14` · `0x157b84`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000358`, `0x0fbf30`, `0x0fbf70` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0fecdc`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x009ec4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x00a2d0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x00a094`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x00a2d4`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x009ec0`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x009f00`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0096c8`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x009ebc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1e8d1e`, `0x2f1892`, `0x71e9c8`, `0x81de74`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

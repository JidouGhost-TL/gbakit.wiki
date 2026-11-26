# All-Star Baseball 2004 Featuring Derek Jeter

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AA7E-r0-06c9b7dd1dc90920.html)** · **[Save Format Map](All-Star-Baseball-2004-Featuring-Derek-Jeter-Save-map)**

- **Full Release Title:** All-Star Baseball 2004 Featuring Derek Jeter (USA)
- **Game Code / Family:** `AA7E` / `AA7`
- **Release Key:** `AA7E-r0-06c9b7dd1dc90920`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AA7E-r0-06c9b7dd1dc90920-boot.png) ![Loaded](screenshots/AA7E-r0-06c9b7dd1dc90920-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[All-Star Baseball 2004 Featuring Derek Jeter Save Map](All-Star-Baseball-2004-Featuring-Derek-Jeter-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/all-star-baseball-2004-featuring-derek-jeter/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `127` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 66,048 B (64.5 KiB) (0.79%) | 244 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 220,051 B (214.9 KiB) (2.62%) | 1 |
| **Unknown** | 8,102,509 B (7.73 MiB) (96.59%) | 189 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 434 |
| **Coverage %** | **3.41%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 249 / 434 (57.37%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (243 · 65,856 B (64.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0006D22C` | 7,721,537 B (7.36 MiB) | `6.621` bits/B | 0 |
| `0x0000CF60` | 59,668 B (58.3 KiB) | `6.654` bits/B | 0 |
| `0x00040C20` | 57,816 B (56.5 KiB) | `6.558` bits/B | 0 |
| `0x00033124` | 56,028 B (54.7 KiB) | `6.641` bits/B | 0 |
| `0x000000C0` | 52,864 B (51.6 KiB) | `6.632` bits/B | 0 |

- **Download Asset Map:** [`AA7E-r0-06c9b7dd1dc90920.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AA7E-r0-06c9b7dd1dc90920.asset-map.json.gz) (25,700 B (25.1 KiB))

```sh
gzip -dk AA7E-r0-06c9b7dd1dc90920.asset-map.json.gz && gbakit map verify rom.gba AA7E-r0-06c9b7dd1dc90920.asset-map.json
gbakit assets export rom.gba --asset-map AA7E-r0-06c9b7dd1dc90920.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`1,558` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `7` · RLE `0x14/15`: `74`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `4` `≥200`) · `29` relative `u32` TOCs · `192` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x042ca4`, `0x042cf4`, `0x042d84` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x042eac`, `0x043000`, `0x0445bc`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x04b734`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x04b7b4`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x04b738`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x04b7ac`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x04b7b0`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x04b9a8`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x04b6d0`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x04b7a4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x09692c`, `0x279a66`, `0x3962c2`, `0x3a72ce`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

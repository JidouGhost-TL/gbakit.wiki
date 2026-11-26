# Golden Sun

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AGSE-r0-c14f1151897e8d73.html)** · **[Save Format Map](Golden-Sun-Save-map)**

- **Full Release Title:** Golden Sun (USA, Europe)
- **Game Code / Family:** `AGSE` / `AGS`
- **Release Key:** `AGSE-r0-c14f1151897e8d73`
- **Engine / SDK Community:** `comm-046`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AGSE-r0-c14f1151897e8d73-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Golden Sun Save Map](Golden-Sun-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/golden-sun/golden-sun.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/golden-sun/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `0` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH_V123`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 54,848 B (53.6 KiB) (0.65%) | 747 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 11,076 B (10.8 KiB) (0.13%) | 1 |
| **Unknown** | 8,322,684 B (7.94 MiB) (99.21%) | 731 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,479 |
| **Coverage %** | **0.79%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 822 / 1,479 (55.58%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (745 · 52,160 B (50.9 KiB)) · `audio.m4a-song-table` (1 · 2,496 B (2.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0051D920` | 1,711,844 B (1.63 MiB) | `7.747` bits/B | 0 |
| `0x0043C044` | 923,836 B (902.2 KiB) | `7.829` bits/B | 0 |
| `0x0075A804` | 666,808 B (651.2 KiB) | `7.758` bits/B | 0 |
| `0x006BF824` | 634,816 B (619.9 KiB) | `7.583` bits/B | 0 |
| `0x001368E0` | 321,312 B (313.8 KiB) | `7.194` bits/B | 0 |

- **Download Asset Map:** [`AGSE-r0-c14f1151897e8d73.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AGSE-r0-c14f1151897e8d73.asset-map.json.gz) (91,456 B (89.3 KiB))

```sh
gzip -dk AGSE-r0-c14f1151897e8d73.asset-map.json.gz && gbakit map verify rom.gba AGSE-r0-c14f1151897e8d73.asset-map.json
gbakit assets export rom.gba --asset-map AGSE-r0-c14f1151897e8d73.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`8` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `35` · Huffman `0x13`: `14` · RLE `0x14/15`: `23`
- **Scene & Packaging Footprint:** `125` ROM pointer tables (`≥32` entries, `4` `≥200`) · `29` relative `u32` TOCs · `87` OAM metasprite hits

### Verified ROM Offsets & Notes (Camelot / Nintendo · RPG)

- **Verified Text Encoding:** Custom 255-tree context/bigram Huffman (tree pointer table @ 0x029EE4..0x02A2E0)
- **VWF Width Table:** `0x0370B4`
- **VWF Widths ('A'–'J' px):** `[6, 6, 6, 6, 6, 6, 6, 6, 4, 6]`
- **Master Asset Pack:** `0x320000` (974 entries)
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`FLASH_512K`)
- **Verified Deep Dive (Camelot / Nintendo):** `multi_tier_bitstream_transfer_base64`
- **Verified Format:** 6 bits/char · Tiers: Bronze (16c/96b), Silver (61c/366b), Gold (260c/1560b)
- **Verified Alphabet:** `24 uppercase (no I,O) + 24 lowercase (no l,o) + 8 digits (2-9) + 8 symbols`
- **Checksum / Integrity:** 16-bit CRC/checksum + XOR obfuscation + row-level verification
- **Verified ROM Offsets:** AGSE Glyph Grid @ `0x0fb944` · AGFE @ `0x1c35e0`
- **Storage Note:** No contiguous uncompressed 64-byte ASCII password alphabet exists in AGSE or AGFE; Camelot stores UI/text tables via custom compression and indexed glyph grids.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005dbc`, `0x005ed0`, `0x005f00` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0062b4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x35b660`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0710e2`, `0x18d9b2`, `0x18dca6`, `0x190d1e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

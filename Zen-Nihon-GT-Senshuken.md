# Zen-Nihon GT Senshuken

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AGTJ-r0-d9c8819be3b4ef9a.html)** · **[Save Format Map](Zen-Nihon-GT-Senshuken-Save-map)**

- **Full Release Title:** Zen-Nihon GT Senshuken (Japan)
- **Game Code / Family:** `AGTJ` / `AGT`
- **Release Key:** `AGTJ-r0-d9c8819be3b4ef9a`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AGTJ-r0-d9c8819be3b4ef9a-boot.png) ![Loaded](screenshots/AGTJ-r0-d9c8819be3b4ef9a-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Zen-Nihon GT Senshuken Save Map](Zen-Nihon-GT-Senshuken-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/zen-nihon-gt-senshuken/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `323` · RLE (`0x30`): `76` · Compressed Pointer Tables: `31` · SDK Save Tags: `FLASH_V121`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,213,991 B (1.16 MiB) (28.94%) | 1,361 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,464 B (1.4 KiB) (0.03%) | 1 |
| **Unknown** | 2,978,849 B (2.84 MiB) (71.02%) | 851 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,213 |
| **Coverage %** | **28.98%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,459 / 2,213 (65.93%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (328 · 889,923 B (869.1 KiB)) · `compress.bios-huffman` (390 · 224,132 B (218.9 KiB)) · `compress.bios-rle` (500 · 86,272 B (84.2 KiB)) · `gfx.gba-palette` (141 · 12,672 B (12.4 KiB)) · `audio.m4a-song-table` (1 · 800 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00173E20` | 705,544 B (689.0 KiB) | `4.959` bits/B | 0 |
| `0x00220248` | 584,912 B (571.2 KiB) | `4.913` bits/B | 0 |
| `0x003A0B2C` | 381,016 B (372.1 KiB) | `6.615` bits/B | 0 |
| `0x00131A3C` | 271,300 B (264.9 KiB) | `4.869` bits/B | 0 |
| `0x002AEF38` | 224,328 B (219.1 KiB) | `4.290` bits/B | 0 |

- **Download Asset Map:** [`AGTJ-r0-d9c8819be3b4ef9a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AGTJ-r0-d9c8819be3b4ef9a.asset-map.json.gz) (118,081 B (115.3 KiB))

```sh
gzip -dk AGTJ-r0-d9c8819be3b4ef9a.asset-map.json.gz && gbakit map verify rom.gba AGTJ-r0-d9c8819be3b4ef9a.asset-map.json
gbakit assets export rom.gba --asset-map AGTJ-r0-d9c8819be3b4ef9a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`3` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `3` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `86` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x04d068`, `0x04d1f8`, `0x04d388` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x04fa30`, `0x0518c8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a8010`, `0x0afdb0`, `0x0dd978`, `0x140452`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

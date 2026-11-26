# Robopon 2 - Ring Version

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ARPE-r0-3311053265f29a9b.html)** · **[Save Format Map](Robopon-2-Ring-Version-Save-map)**

- **Full Release Title:** Robopon 2 - Ring Version (USA)
- **Game Code / Family:** `ARPE` / `ARP`
- **Release Key:** `ARPE-r0-3311053265f29a9b`
- **Engine / SDK Community:** `comm-010`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/ARPE-r0-3311053265f29a9b-boot.png) ![Loaded](screenshots/ARPE-r0-3311053265f29a9b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Robopon 2 - Ring Version Save Map](Robopon-2-Ring-Version-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/robopon-2-ring-version/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `3050` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH_V126`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 117,594 B (114.8 KiB) (1.40%) | 540 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 918,385 B (896.9 KiB) (10.95%) | 1 |
| **Unknown** | 7,352,629 B (7.01 MiB) (87.65%) | 529 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,070 |
| **Coverage %** | **12.35%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 547 / 1,070 (51.12%) | — |

- **Top Identified Formats:** `rom.multiboot` (2 · 74,380 B (72.6 KiB)) · `gfx.gba-palette` (536 · 42,592 B (41.6 KiB)) · `compress.bios-lz77` (1 · 430 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003BD64C` | 2,370,228 B (2.26 MiB) | `0.006` bits/B | 0 |
| `0x00686688` | 628,231 B (613.5 KiB) | `6.798` bits/B | 0 |
| `0x001BB3F4` | 307,584 B (300.4 KiB) | `7.007` bits/B | 0 |
| `0x0007BB88` | 253,896 B (247.9 KiB) | `3.687` bits/B | 0 |
| `0x00150520` | 236,404 B (230.9 KiB) | `4.914` bits/B | 0 |

- **Download Asset Map:** [`ARPE-r0-3311053265f29a9b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ARPE-r0-3311053265f29a9b.asset-map.json.gz) (63,787 B (62.3 KiB))

```sh
gzip -dk ARPE-r0-3311053265f29a9b.asset-map.json.gz && gbakit map verify rom.gba ARPE-r0-3311053265f29a9b.asset-map.json
gbakit assets export rom.gba --asset-map ARPE-r0-3311053265f29a9b.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`424` ASCII strings · `2` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `35` · LZ77 `0x11/12`: `36` · Huffman `0x13`: `14` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `11` ROM pointer tables (`≥32` entries, `3` `≥200`) · `2` relative `u32` TOCs · `121` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`FLASH_512K`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03df80`, `0x03e018`, `0x03e1a4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x048410`, `0x048474`, `0x0484e0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x049322`, `0x0ab092`, `0x0ecca6`, `0x12aeda`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Robopon 2 - Cross Version

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ACVE-r0-5a1b58bcf880fc26.html)** · **[Save Format Map](Robopon-2-Cross-Version-Save-map)**

- **Full Release Title:** Robopon 2 - Cross Version (USA)
- **Game Code / Family:** `ACVE` / `ACV`
- **Release Key:** `ACVE-r0-5a1b58bcf880fc26`
- **Engine / SDK Community:** `comm-010`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/ACVE-r0-5a1b58bcf880fc26-boot.png) ![Loaded](screenshots/ACVE-r0-5a1b58bcf880fc26-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Robopon 2 - Cross Version Save Map](Robopon-2-Cross-Version-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/robopon-2-cross-version/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `5` · **Caller Chains:** `3` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `3050` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH_V126`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 118,490 B (115.7 KiB) (1.41%) | 538 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 918,385 B (896.9 KiB) (10.95%) | 1 |
| **Unknown** | 7,351,733 B (7.01 MiB) (87.64%) | 528 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,067 |
| **Coverage %** | **12.36%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 546 / 1,067 (51.17%) | — |

- **Top Identified Formats:** `rom.multiboot` (2 · 74,380 B (72.6 KiB)) · `gfx.gba-palette` (534 · 43,488 B (42.5 KiB)) · `compress.bios-lz77` (1 · 430 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003BD64C` | 2,370,228 B (2.26 MiB) | `0.006` bits/B | 0 |
| `0x00686688` | 628,231 B (613.5 KiB) | `6.798` bits/B | 0 |
| `0x001BB3F4` | 307,584 B (300.4 KiB) | `7.007` bits/B | 0 |
| `0x0007BB90` | 253,888 B (247.9 KiB) | `3.687` bits/B | 0 |
| `0x00150520` | 236,404 B (230.9 KiB) | `4.914` bits/B | 0 |

- **Download Asset Map:** [`ACVE-r0-5a1b58bcf880fc26.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ACVE-r0-5a1b58bcf880fc26.asset-map.json.gz) (59,109 B (57.7 KiB))

```sh
gzip -dk ACVE-r0-5a1b58bcf880fc26.asset-map.json.gz && gbakit map verify rom.gba ACVE-r0-5a1b58bcf880fc26.asset-map.json
gbakit assets export rom.gba --asset-map ACVE-r0-5a1b58bcf880fc26.asset-map.json -o out/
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
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03df94`, `0x03e02c`, `0x03e1b8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x048424`, `0x048488`, `0x0484f4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x049336`, `0x0ab092`, `0x0ecca6`, `0x12aeda`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

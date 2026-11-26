# Sigma Star Saga

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B3GE-r0-0fa1daa6099ce9a1.html)**

- **Full Release Title:** Sigma Star Saga (USA, Europe)
- **Game Code / Family:** `B3GE` / `B3G`
- **Release Key:** `B3GE-r0-0fa1daa6099ce9a1`
- **Engine / SDK Community:** `comm-007`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B3GE-r0-0fa1daa6099ce9a1-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `212` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 852,595 B (832.6 KiB) (10.16%) | 918 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 147,946 B (144.5 KiB) (1.76%) | 1 |
| **Unknown** | 7,388,067 B (7.05 MiB) (88.07%) | 790 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,709 |
| **Coverage %** | **11.93%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 942 / 1,709 (55.12%) | — |

- **Top Identified Formats:** `audio.gax-sample` (96 · 744,689 B (727.2 KiB)) · `gfx.gba-palette` (819 · 82,368 B (80.4 KiB)) · `compress.bios-huffman` (2 · 25,346 B (24.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0025156C` | 782,312 B (764.0 KiB) | `3.212` bits/B | 0 |
| `0x00383228` | 553,516 B (540.5 KiB) | `4.668` bits/B | 0 |
| `0x00310574` | 470,164 B (459.1 KiB) | `5.303` bits/B | 0 |
| `0x00468E40` | 348,608 B (340.4 KiB) | `4.867` bits/B | 0 |
| `0x00672220` | 320,488 B (313.0 KiB) | `3.929` bits/B | 0 |

- **Download Asset Map:** [`B3GE-r0-0fa1daa6099ce9a1.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B3GE-r0-0fa1daa6099ce9a1.asset-map.json.gz) (105,932 B (103.4 KiB))

```sh
gzip -dk B3GE-r0-0fa1daa6099ce9a1.asset-map.json.gz && gbakit map verify rom.gba B3GE-r0-0fa1daa6099ce9a1.asset-map.json
gbakit assets export rom.gba --asset-map B3GE-r0-0fa1daa6099ce9a1.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,060` ASCII strings · `7` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `2` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `34` ROM pointer tables (`≥32` entries, `5` `≥200`) · `30` relative `u32` TOCs · `197` OAM metasprite hits · FourCC archives: `GAX2`, `WAYF`

### Verified ROM Offsets & Notes (WayForward · RPG / Shooter)

- **Verified Text Encoding:** Plain ASCII dialogue strings
- **Sample String Offset:** `0x5af1c`
- **Relative u32 Archive TOC:** `0x25154C` (334 entries)
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x522018`, `0x5ce0e6`, `0x5d3ec4`, `0x5e0482`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

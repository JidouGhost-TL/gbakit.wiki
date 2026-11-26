# Salt Lake 2002

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AS5E-r0-f78471e44924237a.html)**

- **Full Release Title:** Salt Lake 2002 (USA) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `AS5E` / `AS5`
- **Release Key:** `AS5E-r0-f78471e44924237a`
- **Engine / SDK Community:** `comm-083`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AS5E-r0-f78471e44924237a-boot.png) ![Live VRAM Tiles](screenshots/AS5E-r0-f78471e44924237a-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `52` · RLE (`0x30`): `391` · Compressed Pointer Tables: `17` · SDK Save Tags: `EEPROM_V121`
- **Live mGBA VRAM/PRAM Probe (600f):** `542` non-zero tiles · `1` active palettes · VRAM ROM matches: `60/67` · PRAM ROM matches: `0/0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,102,332 B (1.05 MiB) (26.28%) | 1,023 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 159,136 B (155.4 KiB) (3.79%) | 1 |
| **Unknown** | 2,932,836 B (2.80 MiB) (69.92%) | 809 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,833 |
| **Coverage %** | **30.08%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,082 / 1,833 (59.03%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (52 · 370,352 B (361.7 KiB)) · `audio.gax-sample` (42 · 339,346 B (331.4 KiB)) · `compress.bios-rle` (404 · 290,946 B (284.1 KiB)) · `gfx.gba-palette` (523 · 101,216 B (98.8 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001CF984` | 199,548 B (194.9 KiB) | `1.831` bits/B | 0 |
| `0x00122484` | 167,552 B (163.6 KiB) | `4.244` bits/B | 0 |
| `0x00200520` | 152,152 B (148.6 KiB) | `1.353` bits/B | 0 |
| `0x0018EB24` | 139,860 B (136.6 KiB) | `1.560` bits/B | 0 |
| `0x002C1FBC` | 135,728 B (132.5 KiB) | `2.881` bits/B | 0 |

- **Download Asset Map:** [`AS5E-r0-f78471e44924237a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AS5E-r0-f78471e44924237a.asset-map.json.gz) (101,673 B (99.3 KiB))

```sh
gzip -dk AS5E-r0-f78471e44924237a.asset-map.json.gz && gbakit map verify rom.gba AS5E-r0-f78471e44924237a.asset-map.json
gbakit assets export rom.gba --asset-map AS5E-r0-f78471e44924237a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`114` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `20` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `16` ROM pointer tables (`≥32` entries, `2` `≥200`) · `24` relative `u32` TOCs · `747` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x26ba14`, `0x2750e2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

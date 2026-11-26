# Iridion II

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/1234-r0-c3e296ed6806f48f.html)**

- **Full Release Title:** Iridion II (USA) (Beta)
- **Game Code / Family:** `1234` / `123`
- **Release Key:** `1234-r0-c3e296ed6806f48f`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/1234-r0-c3e296ed6806f48f-boot.png) ![Live VRAM Tiles](screenshots/1234-r0-c3e296ed6806f48f-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `285` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1599` non-zero tiles · `28` active palettes · VRAM ROM matches: `0/171` · PRAM ROM matches: `1/4`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 483,480 B (472.1 KiB) (5.76%) | 693 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 98,304 B (96.0 KiB) (1.17%) | 1 |
| **Unknown** | 7,806,824 B (7.45 MiB) (93.06%) | 618 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,312 |
| **Coverage %** | **6.94%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 905 / 1,312 (68.98%) | — |

- **Top Identified Formats:** `audio.gax-sample` (40 · 386,262 B (377.2 KiB)) · `compress.bios-lz77` (13 · 48,490 B (47.4 KiB)) · `gfx.gba-palette` (638 · 48,256 B (47.1 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006AA82A` | 1,300,438 B (1.24 MiB) | `2.679` bits/B | 0 |
| `0x005BE6D4` | 727,348 B (710.3 KiB) | `1.900` bits/B | 0 |
| `0x00295010` | 460,800 B (450.0 KiB) | `5.936` bits/B | 1 |
| `0x00337870` | 409,600 B (400.0 KiB) | `6.085` bits/B | 1 |
| `0x0039B890` | 409,600 B (400.0 KiB) | `5.309` bits/B | 1 |

- **Download Asset Map:** [`1234-r0-c3e296ed6806f48f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/1234-r0-c3e296ed6806f48f.asset-map.json.gz) (84,153 B (82.2 KiB))

```sh
gzip -dk 1234-r0-c3e296ed6806f48f.asset-map.json.gz && gbakit map verify rom.gba 1234-r0-c3e296ed6806f48f.asset-map.json
gbakit assets export rom.gba --asset-map 1234-r0-c3e296ed6806f48f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`63` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `10` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `0` `≥200`) · `3` relative `u32` TOCs · `1,229` OAM metasprite hits · FourCC archives: `GAX2`, `TEXT`, `LZ77`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2574cc`, `0x4cc99c`, `0x4d75fa`, `0x4d7a28` · ARM SWI 0x25 (`0xEF000025`): `0x22f6e0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

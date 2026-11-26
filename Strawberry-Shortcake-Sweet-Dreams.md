# Strawberry Shortcake - Sweet Dreams

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B4TE-r0-b41e30193a241a20.html)**

- **Full Release Title:** Strawberry Shortcake - Sweet Dreams (USA)
- **Game Code / Family:** `B4TE` / `B4T`
- **Release Key:** `B4TE-r0-b41e30193a241a20`
- **Engine / SDK Community:** `comm-031`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B4TE-r0-b41e30193a241a20-boot.png) ![Live VRAM Tiles](screenshots/B4TE-r0-b41e30193a241a20-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `306` · RLE (`0x30`): `546` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`
- **Live mGBA VRAM/PRAM Probe (600f):** `1238` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/155` · PRAM ROM matches: `2/2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,014,120 B (990.4 KiB) (24.18%) | 697 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 662,440 B (646.9 KiB) (15.79%) | 1 |
| **Unknown** | 2,517,744 B (2.40 MiB) (60.03%) | 599 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,297 |
| **Coverage %** | **39.97%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 734 / 1,297 (56.59%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (49 · 935,037 B (913.1 KiB)) · `gfx.gba-palette` (645 · 74,400 B (72.7 KiB)) · `compress.bios-rle` (1 · 4,203 B (4.1 KiB)) · `audio.m4a-song-table` (1 · 288 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00120D34` | 378,132 B (369.3 KiB) | `6.356` bits/B | 0 |
| `0x0006453C` | 194,596 B (190.0 KiB) | `6.760` bits/B | 0 |
| `0x002A77DC` | 165,440 B (161.6 KiB) | `6.889` bits/B | 0 |
| `0x000A1840` | 126,920 B (123.9 KiB) | `4.768` bits/B | 0 |
| `0x00105420` | 77,552 B (75.7 KiB) | `5.553` bits/B | 0 |

- **Download Asset Map:** [`B4TE-r0-b41e30193a241a20.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B4TE-r0-b41e30193a241a20.asset-map.json.gz) (76,563 B (74.8 KiB))

```sh
gzip -dk B4TE-r0-b41e30193a241a20.asset-map.json.gz && gbakit map verify rom.gba B4TE-r0-b41e30193a241a20.asset-map.json
gbakit assets export rom.gba --asset-map B4TE-r0-b41e30193a241a20.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`154` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `17` · Huffman `0x13`: `7` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `0` `≥200`) · `2` relative `u32` TOCs · `158` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x124f0e`, `0x126cb2`, `0x16748e`, `0x188af0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

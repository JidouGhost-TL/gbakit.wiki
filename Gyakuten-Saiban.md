# Gyakuten Saiban

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASBJ-r0-f2690a0f5cfc1c1d.html)**

- **Full Release Title:** Gyakuten Saiban (Japan)
- **Game Code / Family:** `ASBJ` / `ASB`
- **Release Key:** `ASBJ-r0-f2690a0f5cfc1c1d`
- **Engine / SDK Community:** `comm-049`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ASBJ-r0-f2690a0f5cfc1c1d-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1148` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `SRAM_V112`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `ASBJ` (`ASBJ-r1-6ee314d92d946a47`, header family `ASB`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 649,621 B (634.4 KiB) (7.74%) | 461 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 251,428 B (245.5 KiB) (3.00%) | 1 |
| **Unknown** | 7,487,559 B (7.14 MiB) (89.26%) | 428 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 890 |
| **Coverage %** | **10.74%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 466 / 890 (52.36%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (128 · 627,389 B (612.7 KiB)) · `gfx.gba-palette` (331 · 21,152 B (20.7 KiB)) · `audio.m4a-song-table` (1 · 888 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0011E014` | 401,388 B (392.0 KiB) | `0.000` bits/B | 0 |
| `0x001F4720` | 336,492 B (328.6 KiB) | `3.443` bits/B | 0 |
| `0x00089750` | 254,048 B (248.1 KiB) | `6.634` bits/B | 0 |
| `0x001B290A` | 251,722 B (245.8 KiB) | `4.297` bits/B | 0 |
| `0x0057D7B4` | 237,320 B (231.8 KiB) | `4.525` bits/B | 0 |

- **Download Asset Map:** [`ASBJ-r1-6ee314d92d946a47.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ASBJ-r1-6ee314d92d946a47.asset-map.json.gz) (53,489 B (52.2 KiB))

```sh
gzip -dk ASBJ-r1-6ee314d92d946a47.asset-map.json.gz && gbakit map verify rom.gba ASBJ-r1-6ee314d92d946a47.asset-map.json
gbakit assets export rom.gba --asset-map ASBJ-r1-6ee314d92d946a47.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`16` ASCII strings · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `4` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `2` ROM pointer tables (`≥32` entries, `1` `≥200`) · `1` relative `u32` TOCs · `267` OAM metasprite hits

### Verified ROM Offsets & Notes (Capcom · Visual Novel / Adventure)

- **Verified Text Encoding:** 16-bit LE custom script/kanji bytecode (16x16 1bpp/2bpp kanji sheet + inline court/portrait/BGM script opcodes)
- **Script / Code Pointer Table:** `0x11DC10` (257 entries)
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06059e`, `0x107298`, `0x1850e0`, `0x1a2780`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

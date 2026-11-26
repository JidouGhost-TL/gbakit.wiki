# Bubble Bobble - Old & New

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2BJ-r0-8b06a5ce76fe280c.html)**

- **Full Release Title:** Bubble Bobble - Old & New (Japan)
- **Game Code / Family:** `A2BJ` / `A2B`
- **Release Key:** `A2BJ-r0-8b06a5ce76fe280c`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/A2BJ-r0-8b06a5ce76fe280c-boot.png) ![Live VRAM Tiles](screenshots/A2BJ-r0-8b06a5ce76fe280c-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `753` non-zero tiles · `32` active palettes · VRAM ROM matches: `81/94` · PRAM ROM matches: `1/4`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 112,020 B (109.4 KiB) (2.67%) | 456 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 4,082,284 B (3.89 MiB) (97.33%) | 437 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 893 |
| **Coverage %** | **2.67%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 491 / 893 (54.98%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (451 · 100,832 B (98.5 KiB)) · `rom.multiboot` (1 · 9,392 B (9.2 KiB)) · `audio.m4a-song-table` (1 · 888 B) · `compress.bios-huffman` (2 · 716 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002D8134` | 540,288 B (527.6 KiB) | `6.425` bits/B | 0 |
| `0x00297B48` | 263,628 B (257.4 KiB) | `6.127` bits/B | 0 |
| `0x000B7860` | 137,056 B (133.8 KiB) | `2.659` bits/B | 0 |
| `0x00033AC0` | 129,824 B (126.8 KiB) | `1.919` bits/B | 0 |
| `0x0035C1B8` | 127,636 B (124.6 KiB) | `0.039` bits/B | 0 |

- **Download Asset Map:** [`A2BJ-r0-8b06a5ce76fe280c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A2BJ-r0-8b06a5ce76fe280c.asset-map.json.gz) (57,499 B (56.2 KiB))

```sh
gzip -dk A2BJ-r0-8b06a5ce76fe280c.asset-map.json.gz && gbakit map verify rom.gba A2BJ-r0-8b06a5ce76fe280c.asset-map.json
gbakit assets export rom.gba --asset-map A2BJ-r0-8b06a5ce76fe280c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`11` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `2` `≥200`) · `1` relative `u32` TOCs · `274` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0259d8`, `0x025b28`, `0x025c48` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x025bb8`, `0x02686c`, `0x0268d0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x02a7b2`, `0x2dccb8`, `0x3fe244`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

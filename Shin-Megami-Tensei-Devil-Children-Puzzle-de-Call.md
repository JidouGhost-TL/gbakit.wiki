# Shin Megami Tensei - Devil Children - Puzzle de Call!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A8ZJ-r0-e79f4c206fa6ff69.html)**

- **Full Release Title:** Shin Megami Tensei - Devil Children - Puzzle de Call! (Japan)
- **Game Code / Family:** `A8ZJ` / `A8Z`
- **Release Key:** `A8ZJ-r0-e79f4c206fa6ff69`
- **Engine / SDK Community:** `comm-064`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A8ZJ-r0-e79f4c206fa6ff69-boot.png) ![Live VRAM Tiles](screenshots/A8ZJ-r0-e79f4c206fa6ff69-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `361` · RLE (`0x30`): `0` · Compressed Pointer Tables: `9` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1533` non-zero tiles · `22` active palettes · VRAM ROM matches: `0/196` · PRAM ROM matches: `2/3`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,208,732 B (1.15 MiB) (28.82%) | 1,147 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 710,196 B (693.6 KiB) (16.93%) | 1 |
| **Unknown** | 2,275,376 B (2.17 MiB) (54.25%) | 998 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,146 |
| **Coverage %** | **45.75%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,199 / 2,146 (55.87%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (363 · 1,131,876 B (1.08 MiB)) · `gfx.gba-palette` (781 · 68,672 B (67.1 KiB)) · `rom.multiboot` (1 · 6,960 B (6.8 KiB)) · `audio.m4a-song-table` (1 · 1,032 B (1.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002B7C5C` | 225,528 B (220.2 KiB) | `6.812` bits/B | 0 |
| `0x0032CED4` | 154,360 B (150.7 KiB) | `6.802` bits/B | 3 |
| `0x002EED74` | 84,648 B (82.7 KiB) | `7.255` bits/B | 0 |
| `0x0031C6B8` | 33,328 B (32.5 KiB) | `1.527` bits/B | 0 |
| `0x000187B4` | 32,636 B (31.9 KiB) | `6.654` bits/B | 0 |

- **Download Asset Map:** [`A8ZJ-r0-e79f4c206fa6ff69.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A8ZJ-r0-e79f4c206fa6ff69.asset-map.json.gz) (110,939 B (108.3 KiB))

```sh
gzip -dk A8ZJ-r0-e79f4c206fa6ff69.asset-map.json.gz && gbakit map verify rom.gba A8ZJ-r0-e79f4c206fa6ff69.asset-map.json
gbakit assets export rom.gba --asset-map A8ZJ-r0-e79f4c206fa6ff69.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`22` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `1` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `24` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `108` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x021844`, `0x0218c4`, `0x0218f0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x021d90`, `0x021ef8`, `0x021f5c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0248b6`, `0x161276`, `0x1c7cd2`, `0x1c8d2c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

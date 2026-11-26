# Megaman Zero 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A62E-r0-43ab6753ac99d00b.html)**

- **Full Release Title:** Megaman Zero 2 (USA) (Virtual Console)
- **Game Code / Family:** `A62E` / `A62`
- **Release Key:** `A62E-r0-43ab6753ac99d00b`
- **Engine / SDK Community:** `comm-021`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A62E-r0-43ab6753ac99d00b-boot.png) ![Live VRAM Tiles](screenshots/A62E-r0-43ab6753ac99d00b-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1190` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`
- **Live mGBA VRAM/PRAM Probe (600f):** `1837` non-zero tiles · `26` active palettes · VRAM ROM matches: `17/46` · PRAM ROM matches: `1/4`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `A62E` (`A62E-r0-4bb8b71ca8d50b5a`, header family `A62`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 71,159 B (69.5 KiB) (0.85%) | 1,015 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 128 B (0.00%) | 1 |
| **Unknown** | 8,317,321 B (7.93 MiB) (99.15%) | 978 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,994 |
| **Coverage %** | **0.85%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,073 / 1,994 (53.81%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,011 · 68,352 B (66.8 KiB)) · `audio.m4a-song-table` (1 · 2,184 B (2.1 KiB)) · `compress.bios-lz77` (1 · 289 B) · `gba.rom-header` (1 · 192 B) · `compress.bios-rle` (1 · 142 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00112120` | 777,396 B (759.2 KiB) | `6.513` bits/B | 0 |
| `0x001E0C28` | 519,936 B (507.8 KiB) | `6.170` bits/B | 0 |
| `0x00516BA4` | 498,840 B (487.1 KiB) | `4.661` bits/B | 0 |
| `0x00290E20` | 493,280 B (481.7 KiB) | `7.068` bits/B | 0 |
| `0x004CC574` | 304,656 B (297.5 KiB) | `3.954` bits/B | 0 |

- **Download Asset Map:** [`A62E-r0-4bb8b71ca8d50b5a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A62E-r0-4bb8b71ca8d50b5a.asset-map.json.gz) (116,681 B (113.9 KiB))

```sh
gzip -dk A62E-r0-4bb8b71ca8d50b5a.asset-map.json.gz && gbakit map verify rom.gba A62E-r0-4bb8b71ca8d50b5a.asset-map.json
gbakit assets export rom.gba --asset-map A62E-r0-4bb8b71ca8d50b5a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x25) (`77` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `33` · Huffman `0x13`: `7` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `79` ROM pointer tables (`≥32` entries, `7` `≥200`) · `9` relative `u32` TOCs · `335` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0016fc`, `0x001808`, `0x0018cc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001324`, `0x001c40`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x159aba`, `0x1911f2`, `0x1b8db6`, `0x2c2408`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

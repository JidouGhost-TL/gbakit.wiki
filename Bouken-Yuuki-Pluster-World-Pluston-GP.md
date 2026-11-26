# Bouken Yuuki Pluster World - Pluston GP

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2PJ-r0-e011849d801f7592.html)**

- **Full Release Title:** Bouken Yuuki Pluster World - Pluston GP (Japan)
- **Game Code / Family:** `A2PJ` / `A2P`
- **Release Key:** `A2PJ-r0-e011849d801f7592`
- **Engine / SDK Community:** `comm-010`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A2PJ-r0-e011849d801f7592-boot.png) ![Live VRAM Tiles](screenshots/A2PJ-r0-e011849d801f7592-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`
- **Live mGBA VRAM/PRAM Probe (600f):** `1353` non-zero tiles · `23` active palettes · VRAM ROM matches: `11/166` · PRAM ROM matches: `1/3`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 63,520 B (62.0 KiB) (0.76%) | 480 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 754,044 B (736.4 KiB) (8.99%) | 1 |
| **Unknown** | 7,571,044 B (7.22 MiB) (90.25%) | 471 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 952 |
| **Coverage %** | **9.75%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 496 / 952 (52.10%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (479 · 63,328 B (61.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004F0340` | 399,292 B (389.9 KiB) | `6.140` bits/B | 0 |
| `0x006B0020` | 262,112 B (256.0 KiB) | `4.962` bits/B | 0 |
| `0x00495A84` | 181,528 B (177.3 KiB) | `6.836` bits/B | 0 |
| `0x00375D34` | 174,540 B (170.4 KiB) | `6.349` bits/B | 0 |
| `0x0026E420` | 172,068 B (168.0 KiB) | `6.107` bits/B | 0 |

- **Download Asset Map:** [`A2PJ-r0-e011849d801f7592.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A2PJ-r0-e011849d801f7592.asset-map.json.gz) (58,549 B (57.2 KiB))

```sh
gzip -dk A2PJ-r0-e011849d801f7592.asset-map.json.gz && gbakit map verify rom.gba A2PJ-r0-e011849d801f7592.asset-map.json
gbakit assets export rom.gba --asset-map A2PJ-r0-e011849d801f7592.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`14` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `24` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `1` `≥200`) · `84` relative `u32` TOCs · `237` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001948`, `0x0019c8`, `0x0019f4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001d64`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x29d796`, `0x526b6e`, `0x52ce78`, `0x530206`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

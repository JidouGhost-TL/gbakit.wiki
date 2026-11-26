# Sabrina the Teenage Witch - Potion Commotion

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3BE-r0-0522cf52b51982ed.html)**

- **Full Release Title:** Sabrina the Teenage Witch - Potion Commotion (USA) (En,Fr,Es)
- **Game Code / Family:** `A3BE` / `A3B`
- **Release Key:** `A3BE-r0-0522cf52b51982ed`
- **Engine / SDK Community:** `comm-019`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/A3BE-r0-0522cf52b51982ed-boot.png) ![Live VRAM Tiles](screenshots/A3BE-r0-0522cf52b51982ed-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `252` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none
- **Live mGBA VRAM/PRAM Probe (600f):** `211` non-zero tiles · `18` active palettes · VRAM ROM matches: `0/43` · PRAM ROM matches: `2/2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 442,061 B (431.7 KiB) (10.54%) | 795 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 67,836 B (66.2 KiB) (1.62%) | 1 |
| **Unknown** | 3,684,407 B (3.51 MiB) (87.84%) | 682 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,478 |
| **Coverage %** | **12.16%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 834 / 1,478 (56.43%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (26 · 403,349 B (393.9 KiB)) · `gfx.gba-palette` (767 · 36,064 B (35.2 KiB)) · `audio.m4a-song-table` (1 · 2,456 B (2.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00290048` | 522,680 B (510.4 KiB) | `6.504` bits/B | 0 |
| `0x000DF8EC` | 331,100 B (323.3 KiB) | `6.601` bits/B | 0 |
| `0x00098FDC` | 289,008 B (282.2 KiB) | `6.089` bits/B | 0 |
| `0x0030FA20` | 279,060 B (272.5 KiB) | `7.062` bits/B | 0 |
| `0x001B3A08` | 259,884 B (253.8 KiB) | `5.329` bits/B | 0 |

- **Download Asset Map:** [`A3BE-r0-0522cf52b51982ed.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A3BE-r0-0522cf52b51982ed.asset-map.json.gz) (90,604 B (88.5 KiB))

```sh
gzip -dk A3BE-r0-0522cf52b51982ed.asset-map.json.gz && gbakit map verify rom.gba A3BE-r0-0522cf52b51982ed.asset-map.json
gbakit assets export rom.gba --asset-map A3BE-r0-0522cf52b51982ed.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`892` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `19` · LZ77 `0x11/12`: `239` · Huffman `0x13`: `6` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `0` `≥200`) · `17` relative `u32` TOCs · `196` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x255e48`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ac828`, `0x0c67a6`, `0x225866`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

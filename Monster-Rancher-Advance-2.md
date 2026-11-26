# Monster Rancher Advance 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2QE-r0-05778f76f57b6ab8.html)**

- **Full Release Title:** Monster Rancher Advance 2 (USA)
- **Game Code / Family:** `A2QE` / `A2Q`
- **Release Key:** `A2QE-r0-05778f76f57b6ab8`
- **Engine / SDK Community:** `comm-058`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A2QE-r0-05778f76f57b6ab8-boot.png) ![Live VRAM Tiles](screenshots/A2QE-r0-05778f76f57b6ab8-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `74` · RLE (`0x30`): `2809` · Compressed Pointer Tables: `8` · SDK Save Tags: `SRAM_F_V102`
- **Live mGBA VRAM/PRAM Probe (600f):** `1218` non-zero tiles · `18` active palettes · VRAM ROM matches: `0/147` · PRAM ROM matches: `2/3`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 95,864 B (93.6 KiB) (1.14%) | 2,438 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 536,219 B (523.7 KiB) (6.39%) | 1 |
| **Unknown** | 7,756,525 B (7.40 MiB) (92.46%) | 1,882 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,321 |
| **Coverage %** | **7.54%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,501 / 4,321 (57.88%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,436 · 93,792 B (91.6 KiB)) · `audio.m4a-song-table` (1 · 1,880 B (1.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00220DC0` | 5,620,645 B (5.36 MiB) | `6.541` bits/B | 8 |
| `0x000D6C1C` | 1,350,220 B (1.29 MiB) | `4.874` bits/B | 0 |
| `0x000118D4` | 85,068 B (83.1 KiB) | `6.657` bits/B | 0 |
| `0x00036A94` | 68,572 B (67.0 KiB) | `6.480` bits/B | 0 |
| `0x0005733C` | 45,832 B (44.8 KiB) | `6.479` bits/B | 1 |

- **Download Asset Map:** [`A2QE-r0-05778f76f57b6ab8.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A2QE-r0-05778f76f57b6ab8.asset-map.json.gz) (231,907 B (226.5 KiB))

```sh
gzip -dk A2QE-r0-05778f76f57b6ab8.asset-map.json.gz && gbakit map verify rom.gba A2QE-r0-05778f76f57b6ab8.asset-map.json
gbakit assets export rom.gba --asset-map A2QE-r0-05778f76f57b6ab8.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`5` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `59` ROM pointer tables (`≥32` entries, `4` `≥200`) · `25` relative `u32` TOCs · `362` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x06e318`, `0x06e358`, `0x06e5fc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x06e640`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x00e2b4`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x05c9b8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2a248c`, `0x2bcf66`, `0x2e7538`, `0x3825f6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

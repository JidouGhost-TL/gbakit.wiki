# F-Zero - GP Legend

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFZE-r0-43ed950744170d57.html)**

- **Full Release Title:** F-Zero - GP Legend (Unknown) (Proto) (2005-08-16) (Netcard)
- **Game Code / Family:** `BFZE` / `BFZ`
- **Release Key:** `BFZE-r0-43ed950744170d57`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BFZE-r0-43ed950744170d57-boot.png) ![Loaded](screenshots/BFZE-r0-43ed950744170d57-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08542c9e)
- **Button Sequence:** `B, A, B, A, UP, RIGHT, DOWN, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x0300000D` · **ROM Table Address:** `0x08542c9e`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BFZE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BFZE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BFZE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `354` · RLE (`0x30`): `2201` · Compressed Pointer Tables: `4` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BFZE` (`BFZE-r0-f499a88fae072452`, header family `BFZ`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,870,935 B (3.69 MiB) (23.07%) | 3,192 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 4,436,432 B (4.23 MiB) (26.44%) | 1 |
| **Unknown** | 8,469,849 B (8.08 MiB) (50.48%) | 2,702 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 5,895 |
| **Coverage %** | **49.52%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,276 / 5,895 (55.57%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (353 · 2,477,643 B (2.36 MiB)) · `compress.bios-rle` (1,334 · 949,252 B (927.0 KiB)) · `gfx.gba-palette` (1,501 · 426,752 B (416.8 KiB)) · `rom.multiboot` (2 · 14,280 B (13.9 KiB)) · `audio.m4a-song-table` (1 · 2,816 B (2.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00AB6BD4` | 1,106,524 B (1.06 MiB) | `6.344` bits/B | 1 |
| `0x009C83C6` | 904,262 B (883.1 KiB) | `6.124` bits/B | 0 |
| `0x00268778` | 265,664 B (259.4 KiB) | `5.168` bits/B | 0 |
| `0x000E668C` | 238,340 B (232.8 KiB) | `7.196` bits/B | 0 |
| `0x00142340` | 193,516 B (189.0 KiB) | `6.678` bits/B | 0 |

- **Download Asset Map:** [`BFZE-r0-f499a88fae072452.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BFZE-r0-f499a88fae072452.asset-map.json.gz) (290,477 B (283.7 KiB))

```sh
gzip -dk BFZE-r0-f499a88fae072452.asset-map.json.gz && gbakit map verify rom.gba BFZE-r0-f499a88fae072452.asset-map.json
gbakit assets export rom.gba --asset-map BFZE-r0-f499a88fae072452.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`90` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `7` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `36` ROM pointer tables (`≥32` entries, `5` `≥200`) · `168` relative `u32` TOCs · `237` OAM metasprite hits · FourCC archives: `GBFS`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Nintendo Netcard (e-Reader Proto)**
- **Nintendo Netcard (e-Reader Proto):** Nintendo Netcard / Card-e network prototype build with `e-Reader` hooks
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x035808`, `0x0358f0`, `0x03594c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x035a0c`, `0x035a70`, `0x035adc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05a7d6`, `0x101c60`, `0x1054ae`, `0x2ce2f2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

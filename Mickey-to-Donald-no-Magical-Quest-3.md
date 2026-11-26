# Mickey to Donald no Magical Quest 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BM3J-r0-706d6fa533812525.html)**

- **Full Release Title:** Mickey to Donald no Magical Quest 3 (Japan)
- **Game Code / Family:** `BM3J` / `BM3`
- **Release Key:** `BM3J-r0-706d6fa533812525`
- **Engine / SDK Community:** `comm-040`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BM3J-r0-706d6fa533812525-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x081160ac)
- **Button Sequence:** `DOWN, A, B, SELECT, START, RIGHT, LEFT, UP, R, L`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03002C20` · **ROM Table Address:** `0x081160ac`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BM3J
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BM3J_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BM3J_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `614` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 195,022 B (190.5 KiB) (4.65%) | 1,287 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 5,592 B (5.5 KiB) (0.13%) | 1 |
| **Unknown** | 3,993,690 B (3.81 MiB) (95.22%) | 1,238 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,526 |
| **Coverage %** | **4.78%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,430 / 2,526 (56.61%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (57 · 118,382 B (115.6 KiB)) · `gfx.gba-palette` (1,228 · 74,816 B (73.1 KiB)) · `audio.m4a-song-table` (1 · 1,632 B (1.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0011F640` | 365,800 B (357.2 KiB) | `6.976` bits/B | 8 |
| `0x002C4618` | 270,424 B (264.1 KiB) | `6.840` bits/B | 0 |
| `0x001DFF20` | 238,084 B (232.5 KiB) | `6.129` bits/B | 0 |
| `0x003BDC50` | 171,488 B (167.5 KiB) | `5.902` bits/B | 0 |
| `0x00274614` | 131,120 B (128.0 KiB) | `6.687` bits/B | 0 |

- **Download Asset Map:** [`BM3J-r0-706d6fa533812525.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BM3J-r0-706d6fa533812525.asset-map.json.gz) (157,366 B (153.7 KiB))

```sh
gzip -dk BM3J-r0-706d6fa533812525.asset-map.json.gz && gbakit map verify rom.gba BM3J-r0-706d6fa533812525.asset-map.json
gbakit assets export rom.gba --asset-map BM3J-r0-706d6fa533812525.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `5` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `231` ROM pointer tables (`≥32` entries, `24` `≥200`) · `1` relative `u32` TOCs · `138` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0147ac`, `0x014898`, `0x014cb8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x015fcc`, `0x2377f8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x2377f4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x2b5e4c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x17b894`, `0x1ca66c`, `0x1caf50`, `0x22df3e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

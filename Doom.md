# Doom

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ADME-r0-f5f4f0aac6c1884e.html)**

- **Full Release Title:** Doom (USA, Europe)
- **Game Code / Family:** `ADME` / `ADM`
- **Release Key:** `ADME-r0-f5f4f0aac6c1884e`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ADME-r0-f5f4f0aac6c1884e-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Invulnerability (God Mode) / All Weapons Combo
- **Button Sequence:** `UP, DOWN, RIGHT, LEFT, L, R, START, B`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02000000`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Screen border color flash and God Mode / All Weapons enabled

```sh
gbakit cheat verify ADME
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ADME_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ADME_reaction.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 611,042 B (596.7 KiB) (7.28%) | 431 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 729,616 B (712.5 KiB) (8.70%) | 1 |
| **Unknown** | 7,047,950 B (6.72 MiB) (84.02%) | 390 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 822 |
| **Coverage %** | **15.98%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 440 / 822 (53.53%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (68 · 561,602 B (548.4 KiB)) · `gfx.gba-palette` (360 · 47,040 B (45.9 KiB)) · `audio.southpaw-sample` (2 · 2,208 B (2.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00177F28` | 509,740 B (497.8 KiB) | `6.902` bits/B | 0 |
| `0x00302080` | 406,300 B (396.8 KiB) | `4.561` bits/B | 0 |
| `0x00030470` | 352,664 B (344.4 KiB) | `6.914` bits/B | 0 |
| `0x006005A0` | 261,888 B (255.8 KiB) | `3.727` bits/B | 0 |
| `0x00520A50` | 222,236 B (217.0 KiB) | `6.433` bits/B | 0 |

- **Download Asset Map:** [`ADME-r0-f5f4f0aac6c1884e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ADME-r0-f5f4f0aac6c1884e.asset-map.json.gz) (52,465 B (51.2 KiB))

```sh
gzip -dk ADME-r0-f5f4f0aac6c1884e.asset-map.json.gz && gbakit map verify rom.gba ADME-r0-f5f4f0aac6c1884e.asset-map.json
gbakit assets export rom.gba --asset-map ADME-r0-f5f4f0aac6c1884e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`103` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `5` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `19` ROM pointer tables (`≥32` entries, `1` `≥200`) · `118` relative `u32` TOCs · `209` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x093208`, `0x0932e0`, `0x093344` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0932d8`, `0x463874`, `0x46a0b4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x39eb10`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x39ee3c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

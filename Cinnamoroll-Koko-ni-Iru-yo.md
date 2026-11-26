# Cinnamoroll - Koko ni Iru yo

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BPSJ-r0-9a677452e232f7e8.html)**

- **Full Release Title:** Cinnamoroll - Koko ni Iru yo (Japan)
- **Game Code / Family:** `BPSJ` / `BPS`
- **Release Key:** `BPSJ-r0-9a677452e232f7e8`
- **Engine / SDK Community:** `comm-010`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BPSJ-r0-9a677452e232f7e8-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080b12d4)
- **Button Sequence:** `START, RIGHT, LEFT, UP, RIGHT, LEFT, UP, DOWN, RIGHT, LEFT, UP, DOWN, RIGHT, LEFT, UP, DOWN`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000078` · **ROM Table Address:** `0x080b12d4`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BPSJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BPSJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BPSJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 19,016 B (18.6 KiB) (0.45%) | 90 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 430,136 B (420.1 KiB) (10.26%) | 1 |
| **Unknown** | 3,745,152 B (3.57 MiB) (89.29%) | 85 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 176 |
| **Coverage %** | **10.71%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 94 / 176 (53.41%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (87 · 11,904 B (11.6 KiB)) · `rom.multiboot` (1 · 6,208 B (6.1 KiB)) · `audio.m4a-song-table` (1 · 712 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00030C7C` | 414,400 B (404.7 KiB) | `6.575` bits/B | 0 |
| `0x002A310C` | 399,136 B (389.8 KiB) | `4.300` bits/B | 0 |
| `0x0033EF84` | 360,516 B (352.1 KiB) | `6.979` bits/B | 0 |
| `0x000F254C` | 324,292 B (316.7 KiB) | `7.627` bits/B | 0 |
| `0x0030484C` | 239,384 B (233.8 KiB) | `5.489` bits/B | 0 |

- **Download Asset Map:** [`BPSJ-r0-9a677452e232f7e8.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BPSJ-r0-9a677452e232f7e8.asset-map.json.gz) (11,387 B (11.1 KiB))

```sh
gzip -dk BPSJ-r0-9a677452e232f7e8.asset-map.json.gz && gbakit map verify rom.gba BPSJ-r0-9a677452e232f7e8.asset-map.json
gbakit assets export rom.gba --asset-map BPSJ-r0-9a677452e232f7e8.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`18` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `7` · RLE `0x14/15`: `22`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `0` `≥200`) · `16` relative `u32` TOCs · `520` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0072c8`, `0x007324`, `0x0076f0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0073e4`, `0x007448`, `0x0074b4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x00864c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x008694`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0085cc`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x008650`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x00838c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0083a8`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x00836c`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x008654`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x025b66`, `0x054b76`, `0x09ecc8`, `0x15638a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

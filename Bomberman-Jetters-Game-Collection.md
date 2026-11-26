# Bomberman Jetters - Game Collection

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BOMJ-r0-70a0aa8329a5d324.html)**

- **Full Release Title:** Bomberman Jetters - Game Collection (Japan)
- **Game Code / Family:** `BOMJ` / `BOM`
- **Release Key:** `BOMJ-r0-70a0aa8329a5d324`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BOMJ-r0-70a0aa8329a5d324-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08606df8)
- **Button Sequence:** `UP, DOWN, LEFT, RIGHT, A, B, L, R, START, SELECT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030000F0` · **ROM Table Address:** `0x08606df8`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BOMJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BOMJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BOMJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `877` · RLE (`0x30`): `0` · Compressed Pointer Tables: `3` · SDK Save Tags: `EEPROM_V122`, `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,397,143 B (3.24 MiB) (40.50%) | 352 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 155,268 B (151.6 KiB) (1.85%) | 1 |
| **Unknown** | 4,836,197 B (4.61 MiB) (57.65%) | 303 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 656 |
| **Coverage %** | **42.35%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 372 / 656 (56.71%) | — |

- **Top Identified Formats:** `rom.multiboot` (19 · 3,081,372 B (2.94 MiB)) · `compress.bios-lz77` (41 · 269,731 B (263.4 KiB)) · `gfx.gba-palette` (290 · 44,800 B (43.8 KiB)) · `audio.m4a-song-table` (1 · 1,048 B (1.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006A56F0` | 353,280 B (345.0 KiB) | `3.788` bits/B | 0 |
| `0x00222E04` | 255,752 B (249.8 KiB) | `7.313` bits/B | 0 |
| `0x007904C0` | 196,160 B (191.6 KiB) | `4.540` bits/B | 0 |
| `0x001E2E4C` | 186,836 B (182.5 KiB) | `6.936` bits/B | 0 |
| `0x000F0A1C` | 183,244 B (178.9 KiB) | `6.580` bits/B | 0 |

- **Download Asset Map:** [`BOMJ-r0-70a0aa8329a5d324.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BOMJ-r0-70a0aa8329a5d324.asset-map.json.gz) (39,644 B (38.7 KiB))

```sh
gzip -dk BOMJ-r0-70a0aa8329a5d324.asset-map.json.gz && gbakit map verify rom.gba BOMJ-r0-70a0aa8329a5d324.asset-map.json
gbakit assets export rom.gba --asset-map BOMJ-r0-70a0aa8329a5d324.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`123` Shift-JIS runs · `3` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `32` · LZ77 `0x11/12`: `46` · Huffman `0x13`: `10` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `16` ROM pointer tables (`≥32` entries, `1` `≥200`) · `16` relative `u32` TOCs · `355` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x02bb90`, `0x02be64`, `0x02bf18` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02b94c`, `0x02be68`, `0x02bf88`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x344a44`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x45d2c4`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x1342c0`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x1402c0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x032ed6`, `0x05436a`, `0x077866`, `0x0904e2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

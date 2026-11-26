# Super Real Mahjong Dousoukai

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BDMJ-r0-1402fab850ff3cc0.html)**

- **Full Release Title:** Super Real Mahjong Dousoukai (Japan)
- **Game Code / Family:** `BDMJ` / `BDM`
- **Release Key:** `BDMJ-r0-1402fab850ff3cc0`
- **Engine / SDK Community:** `comm-010`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BDMJ-r0-1402fab850ff3cc0-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08204be4)
- **Button Sequence:** `START, RIGHT, LEFT, UP, RIGHT, LEFT, UP, DOWN, RIGHT, LEFT, UP, DOWN, RIGHT, LEFT, UP, DOWN`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030027AC` · **ROM Table Address:** `0x08204be4`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BDMJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BDMJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BDMJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 891,422 B (870.5 KiB) (10.63%) | 1,446 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 293,200 B (286.3 KiB) (3.50%) | 1 |
| **Unknown** | 7,203,986 B (6.87 MiB) (85.88%) | 1,012 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,459 |
| **Coverage %** | **14.12%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 283 / 2,459 (11.51%) | — |

- **Top Identified Formats:** `studio.plt-engine` (1,172 · 863,414 B (843.2 KiB)) · `gfx.gba-palette` (271 · 20,672 B (20.2 KiB)) · `rom.multiboot` (1 · 6,208 B (6.1 KiB)) · `audio.m4a-song-table` (1 · 936 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0032CB24` | 466,448 B (455.5 KiB) | `5.684` bits/B | 0 |
| `0x001AF2CC` | 349,752 B (341.6 KiB) | `6.496` bits/B | 0 |
| `0x00142838` | 292,180 B (285.3 KiB) | `7.093` bits/B | 0 |
| `0x00300840` | 180,932 B (176.7 KiB) | `5.224` bits/B | 0 |
| `0x000D0E30` | 140,760 B (137.5 KiB) | `7.456` bits/B | 0 |

- **Download Asset Map:** [`BDMJ-r0-1402fab850ff3cc0.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BDMJ-r0-1402fab850ff3cc0.asset-map.json.gz) (117,327 B (114.6 KiB))

```sh
gzip -dk BDMJ-r0-1402fab850ff3cc0.asset-map.json.gz && gbakit map verify rom.gba BDMJ-r0-1402fab850ff3cc0.asset-map.json
gbakit assets export rom.gba --asset-map BDMJ-r0-1402fab850ff3cc0.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`54` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `16` · LZ77 `0x11/12`: `24` · Huffman `0x13`: `15` · RLE `0x14/15`: `28`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `1` `≥200`) · `48` relative `u32` TOCs · `390` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0084dc`, `0x008538`, `0x008904` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0085f8`, `0x00865c`, `0x0086c8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x009860`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0098a8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0097e0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x009864`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0095a0`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0095bc`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x009580`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x009868`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x00df7c`, `0x043c52`, `0x060ad6`, `0x06ba8c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

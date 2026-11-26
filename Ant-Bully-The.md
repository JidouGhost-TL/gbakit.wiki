# Ant Bully, The

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BUYE-r0-4f52192abda8957a.html)** · **[Save Format Map](Ant-Bully-The-Save-map)**

- **Full Release Title:** Ant Bully, The (USA) (En,Fr)
- **Game Code / Family:** `BUYE` / `BUY`
- **Release Key:** `BUYE-r0-4f52192abda8957a`
- **Engine / SDK Community:** `comm-015`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BUYE-r0-4f52192abda8957a-boot.png) ![Loaded](screenshots/BUYE-r0-4f52192abda8957a-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08157374)
- **Button Sequence:** `RIGHT, SELECT, A, A, A, B, SELECT, START, START`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x0300022F` · **ROM Table Address:** `0x08157374`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BUYE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BUYE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BUYE_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Ant Bully, The Save Map](Ant-Bully-The-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ant-bully-the/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 948,101 B (925.9 KiB) (11.30%) | 498 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,678,084 B (1.60 MiB) (20.00%) | 1 |
| **Unknown** | 5,762,423 B (5.50 MiB) (68.69%) | 360 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 859 |
| **Coverage %** | **31.31%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 510 / 859 (59.37%) | — |

- **Top Identified Formats:** `audio.gax-sample` (109 · 896,365 B (875.4 KiB)) · `gfx.gba-palette` (387 · 51,264 B (50.1 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0056DC14` | 981,512 B (958.5 KiB) | `7.156` bits/B | 0 |
| `0x0022D020` | 933,864 B (912.0 KiB) | `5.701` bits/B | 0 |
| `0x00370858` | 522,152 B (509.9 KiB) | `5.199` bits/B | 0 |
| `0x00330020` | 264,216 B (258.0 KiB) | `6.515` bits/B | 0 |
| `0x00512604` | 254,544 B (248.6 KiB) | `5.481` bits/B | 0 |

- **Download Asset Map:** [`BUYE-r0-4f52192abda8957a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BUYE-r0-4f52192abda8957a.asset-map.json.gz) (51,273 B (50.1 KiB))

```sh
gzip -dk BUYE-r0-4f52192abda8957a.asset-map.json.gz && gbakit map verify rom.gba BUYE-r0-4f52192abda8957a.asset-map.json
gbakit assets export rom.gba --asset-map BUYE-r0-4f52192abda8957a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`14` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `34` ROM pointer tables (`≥32` entries, `2` `≥200`) · `353` relative `u32` TOCs · `320` OAM metasprite hits · FourCC archives: `GAX2`, `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03f998`, `0x03fac8`, `0x044110` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x04422c`, `0x044290`, `0x0442fc`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x03ef84`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x66271c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x03ef4c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x662724`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x662728`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x662718`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x057ed6`, `0x2afbda`, `0x2b2bd8`, `0x33aba2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

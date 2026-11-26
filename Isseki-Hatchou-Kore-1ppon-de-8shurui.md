# Isseki Hatchou - Kore 1ppon de 8shurui!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AIEJ-r0-f8d2857075b2de7b.html)** · **[Save Format Map](Isseki-Hatchou-Kore-1ppon-de-8shurui-Save-map)**

- **Full Release Title:** Isseki Hatchou - Kore 1ppon de 8shurui! (Japan)
- **Game Code / Family:** `AIEJ` / `AIE`
- **Release Key:** `AIEJ-r0-f8d2857075b2de7b`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AIEJ-r0-f8d2857075b2de7b-boot.png) ![Loaded](screenshots/AIEJ-r0-f8d2857075b2de7b-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080f32b8)
- **Button Sequence:** `A, B, SELECT, START, B, SELECT, START, RIGHT, SELECT, START, RIGHT, LEFT, START, RIGHT, LEFT, UP`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x0300194C` · **ROM Table Address:** `0x080f32b8`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AIEJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AIEJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AIEJ_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Isseki Hatchou - Kore 1ppon de 8shurui! Save Map](Isseki-Hatchou-Kore-1ppon-de-8shurui-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/isseki-hatchou-kore-1ppon-de-8shurui/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `660` · RLE (`0x30`): `0` · Compressed Pointer Tables: `7` · SDK Save Tags: `SRAM_V112`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 506,219 B (494.4 KiB) (12.07%) | 1,060 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,126,376 B (2.03 MiB) (50.70%) | 1 |
| **Unknown** | 1,561,709 B (1.49 MiB) (37.23%) | 904 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,965 |
| **Coverage %** | **62.77%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,092 / 1,965 (55.57%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (492 · 434,303 B (424.1 KiB)) · `gfx.gba-palette` (565 · 60,320 B (58.9 KiB)) · `rom.multiboot` (1 · 10,332 B (10.1 KiB)) · `audio.m4a-song-table` (1 · 1,072 B (1.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0017A48C` | 438,396 B (428.1 KiB) | `6.875` bits/B | 8 |
| `0x000A0B2C` | 188,360 B (183.9 KiB) | `6.669` bits/B | 0 |
| `0x000CEB14` | 138,476 B (135.2 KiB) | `6.710` bits/B | 0 |
| `0x00022BB8` | 124,016 B (121.1 KiB) | `6.495` bits/B | 1 |
| `0x00082848` | 123,588 B (120.7 KiB) | `6.579` bits/B | 0 |

- **Download Asset Map:** [`AIEJ-r0-f8d2857075b2de7b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AIEJ-r0-f8d2857075b2de7b.asset-map.json.gz) (105,368 B (102.9 KiB))

```sh
gzip -dk AIEJ-r0-f8d2857075b2de7b.asset-map.json.gz && gbakit map verify rom.gba AIEJ-r0-f8d2857075b2de7b.asset-map.json
gbakit assets export rom.gba --asset-map AIEJ-r0-f8d2857075b2de7b.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `33` · LZ77 `0x11/12`: `61` · Huffman `0x13`: `18` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `23` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `130` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0043a8`, `0x004408`, `0x0047d4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0044c8`, `0x00452c`, `0x004598`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0063f0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x006644`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04bc9a`, `0x05dc98`, `0x0a992e`, `0x0ab998`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

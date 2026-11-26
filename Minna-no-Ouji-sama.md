# Minna no Ouji-sama

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMOJ-r0-57381312afaad22b.html)**

- **Full Release Title:** Minna no Ouji-sama (Japan)
- **Game Code / Family:** `BMOJ` / `BMO`
- **Release Key:** `BMOJ-r0-57381312afaad22b`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BMOJ-r0-57381312afaad22b-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x09bc7f44)
- **Button Sequence:** `UP, UP, DOWN, DOWN, L, R, L, R, B, SELECT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030004E4` · **ROM Table Address:** `0x09bc7f44`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BMOJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BMOJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BMOJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `143` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `SRAM_F_V103`, `SRAM_F_V103`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,936,157 B (2.80 MiB) (8.75%) | 2,085 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,307,587 B (2.20 MiB) (6.88%) | 1 |
| **Unknown** | 28,310,688 B (27.00 MiB) (84.37%) | 1,914 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 4,000 |
| **Coverage %** | **15.63%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,258 / 4,000 (56.45%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (133 · 1,892,084 B (1.80 MiB)) · `gfx.gba-palette` (1,944 · 564,288 B (551.1 KiB)) · `audio.krawall-sample` (6 · 445,675 B (435.2 KiB)) · `compress.bios-huffman` (1 · 33,918 B (33.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x01620324` | 5,116,528 B (4.88 MiB) | `0.090` bits/B | 0 |
| `0x009A322C` | 5,041,868 B (4.81 MiB) | `5.368` bits/B | 0 |
| `0x01222848` | 2,701,752 B (2.58 MiB) | `5.541` bits/B | 0 |
| `0x01C61E20` | 1,485,789 B (1.42 MiB) | `6.010` bits/B | 0 |
| `0x014B6220` | 1,482,980 B (1.41 MiB) | `5.475` bits/B | 0 |

- **Download Asset Map:** [`BMOJ-r0-57381312afaad22b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BMOJ-r0-57381312afaad22b.asset-map.json.gz) (259,702 B (253.6 KiB))

```sh
gzip -dk BMOJ-r0-57381312afaad22b.asset-map.json.gz && gbakit map verify rom.gba BMOJ-r0-57381312afaad22b.asset-map.json
gbakit assets export rom.gba --asset-map BMOJ-r0-57381312afaad22b.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`42` ASCII strings · `112` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `0` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `54` ROM pointer tables (`≥32` entries, `2` `≥200`) · `92` relative `u32` TOCs · `123` OAM metasprite hits · FourCC archives: `KCEJ`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x1c46790`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000540`, `0x0005c0`, `0x0005ec` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000a98`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x02a0e8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0678a0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x038638`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1c96a0`, `0xf36500`, `0xf36f58`, `0xf89da0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

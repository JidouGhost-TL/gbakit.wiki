# 2 Disney Games - Disney Sports - Football + Disney Sports - Skateboarding

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFBP-r0-f97c95207d412842.html)**

- **Full Release Title:** 2 Disney Games - Disney Sports - Football + Disney Sports - Skateboarding (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BFBP` / `BFB`
- **Release Key:** `BFBP-r0-f97c95207d412842`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BFBP-r0-f97c95207d412842-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 1), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Secret Tournament Modes & Max Skater Stats
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02001800`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Title screen palette flash and sound chime; unlocks secret tournament modes in VRAM/RAM

```sh
gbakit cheat verify BFBP
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BFBP_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BFBP_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `197` · RLE (`0x30`): `14352` · Compressed Pointer Tables: `1613` · SDK Save Tags: `SRAM_V113`, `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 33,542,380 B (31.99 MiB) (99.96%) | 10 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 12,052 B (11.8 KiB) (0.04%) | 9 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 19 |
| **Coverage %** | **99.96%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 11 / 19 (57.89%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 33,541,940 B (31.99 MiB)) · `gfx.gba-palette` (7 · 224 B) · `gba.rom-header` (1 · 192 B) · `audio.m4a-song-table` (1 · 24 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0000021C` | 9,772 B (9.5 KiB) | `6.636` bits/B | 0 |
| `0x00002868` | 844 B | `5.728` bits/B | 0 |
| `0x00002E7C` | 516 B | `3.405` bits/B | 0 |
| `0x00002BD4` | 340 B | `6.946` bits/B | 0 |
| `0x000000C0` | 316 B | `5.177` bits/B | 2 |

- **Download Asset Map:** [`BFBP-r0-f97c95207d412842.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BFBP-r0-f97c95207d412842.asset-map.json.gz) (1,910 B (1.9 KiB))

```sh
gzip -dk BFBP-r0-f97c95207d412842.asset-map.json.gz && gbakit map verify rom.gba BFBP-r0-f97c95207d412842.asset-map.json
gbakit assets export rom.gba --asset-map BFBP-r0-f97c95207d412842.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`20` ASCII strings · `13` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `0` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `95` ROM pointer tables (`≥32` entries, `25` `≥200`) · `81` relative `u32` TOCs · `211` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01033c`, `0x0fb494`, `0x0fb4bc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0fb7c8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x4caf6c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x43ba26`, `0x4e47ea`, `0x757ed2`, `0x907c68`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

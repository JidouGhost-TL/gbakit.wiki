# RPG Tsukuru Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A8TJ-r0-ffaa9d256ea01cbd.html)** · **[Save Format Map](RPG-Tsukuru-Advance-Save-map)**

- **Full Release Title:** RPG Tsukuru Advance (Japan)
- **Game Code / Family:** `A8TJ` / `A8T`
- **Release Key:** `A8TJ-r0-ffaa9d256ea01cbd`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/A8TJ-r0-ffaa9d256ea01cbd-boot.png) ![Loaded](screenshots/A8TJ-r0-ffaa9d256ea01cbd-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080fc070)
- **Button Sequence:** `A, SELECT, RIGHT, UP, B, SELECT, START, LEFT, B, SELECT, START, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000008` · **ROM Table Address:** `0x080fc070`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A8TJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A8TJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A8TJ_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[RPG Tsukuru Advance Save Map](RPG-Tsukuru-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/rpg-tsukuru-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `334` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `FLASH512_V130`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,370,509 B (2.26 MiB) (28.26%) | 3,068 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 24,656 B (24.1 KiB) (0.29%) | 1 |
| **Unknown** | 5,993,443 B (5.72 MiB) (71.45%) | 2,974 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 6,043 |
| **Coverage %** | **28.55%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,129 / 6,043 (51.78%) | — |

- **Top Identified Formats:** `studio.is-asc03` (2,164 · 1,851,234 B (1.77 MiB)) · `compress.bios-lz77` (45 · 369,161 B (360.5 KiB)) · `gfx.gba-palette` (856 · 114,272 B (111.6 KiB)) · `compress.bios-huffman` (1 · 33,194 B (32.4 KiB)) · `audio.m4a-song-table` (1 · 2,456 B (2.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0058C972` | 2,545,214 B (2.43 MiB) | `5.359` bits/B | 0 |
| `0x0043E288` | 277,088 B (270.6 KiB) | `6.565` bits/B | 2 |
| `0x00338B20` | 229,344 B (224.0 KiB) | `1.036` bits/B | 0 |
| `0x001BACF4` | 217,900 B (212.8 KiB) | `6.017` bits/B | 0 |
| `0x00171678` | 172,868 B (168.8 KiB) | `7.059` bits/B | 0 |

- **Download Asset Map:** [`A8TJ-r0-ffaa9d256ea01cbd.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A8TJ-r0-ffaa9d256ea01cbd.asset-map.json.gz) (256,848 B (250.8 KiB))

```sh
gzip -dk A8TJ-r0-ffaa9d256ea01cbd.asset-map.json.gz && gbakit map verify rom.gba A8TJ-r0-ffaa9d256ea01cbd.asset-map.json
gbakit assets export rom.gba --asset-map A8TJ-r0-ffaa9d256ea01cbd.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`32` ASCII strings · `11` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `17` · Huffman `0x13`: `2` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `68` ROM pointer tables (`≥32` entries, `8` `≥200`) · `6` relative `u32` TOCs · `588` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x064628`, `0x0646f4`, `0x064938` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x064934`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x176dae`, `0x19abce`, `0x3756dc`, `0x79b678`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

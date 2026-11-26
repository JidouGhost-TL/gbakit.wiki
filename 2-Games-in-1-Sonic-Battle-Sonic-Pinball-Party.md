# 2 Games in 1 - Sonic Battle + Sonic Pinball Party

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BW6P-r0-d55f76fd79b790b4.html)** · **[Save Format Map](2-Games-in-1-Sonic-Battle-Sonic-Pinball-Party-Save-map)**

- **Full Release Title:** 2 Games in 1 - Sonic Battle + Sonic Pinball Party (Europe) (En,Ja,Fr,De,Es,It)
- **Game Code / Family:** `BW6P` / `BW6`
- **Release Key:** `BW6P-r0-d55f76fd79b790b4`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/BW6P-r0-d55f76fd79b790b4-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080c6ddc)
- **Button Sequence:** `UP, DOWN, LEFT, RIGHT, A, B, L, R, START, SELECT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03006788` · **ROM Table Address:** `0x080c6ddc`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BW6P
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BW6P_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BW6P_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[2 Games in 1 - Sonic Battle + Sonic Pinball Party Save Map](2-Games-in-1-Sonic-Battle-Sonic-Pinball-Party-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/2-games-in-1-sonic-battle-sonic-pinball-party/2-games-in-1-sonic-battle-sonic-pinball-party.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/2-games-in-1-sonic-battle-sonic-pinball-party/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `754` · RLE (`0x30`): `2` · Compressed Pointer Tables: `23` · SDK Save Tags: `FLASH512_V133`, `FLASH512_V133`, `FLASH512_V133`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,164,197 B (2.06 MiB) (6.45%) | 3,040 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 145,110 B (141.7 KiB) (0.43%) | 1 |
| **Unknown** | 31,245,125 B (29.80 MiB) (93.12%) | 2,810 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 5,851 |
| **Coverage %** | **6.88%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,133 / 5,851 (53.55%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (462 · 1,402,163 B (1.34 MiB)) · `rom.multiboot` (3 · 524,760 B (512.5 KiB)) · `gfx.gba-palette` (2,565 · 188,640 B (184.2 KiB)) · `compress.bios-rle` (8 · 41,778 B (40.8 KiB)) · `audio.m4a-song-table` (1 · 6,664 B (6.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x01155A40` | 11,151,844 B (10.64 MiB) | `3.378` bits/B | 1 |
| `0x007EE864` | 7,609,236 B (7.26 MiB) | `0.338` bits/B | 1 |
| `0x01BF9E2C` | 3,091,044 B (2.95 MiB) | `7.027` bits/B | 8 |
| `0x01EECA68` | 982,722 B (959.7 KiB) | `6.122` bits/B | 2 |
| `0x00196420` | 387,396 B (378.3 KiB) | `6.296` bits/B | 0 |

- **Download Asset Map:** [`BW6P-r0-d55f76fd79b790b4.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BW6P-r0-d55f76fd79b790b4.asset-map.json.gz) (309,185 B (301.9 KiB))

```sh
gzip -dk BW6P-r0-d55f76fd79b790b4.asset-map.json.gz && gbakit map verify rom.gba BW6P-r0-d55f76fd79b790b4.asset-map.json
gbakit assets export rom.gba --asset-map BW6P-r0-d55f76fd79b790b4.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`10` ASCII strings · `200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `16` · LZ77 `0x11/12`: `12` · Huffman `0x13`: `10` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `100` ROM pointer tables (`≥32` entries, `16` `≥200`) · `24` relative `u32` TOCs · `235` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0bc7f8`, `0x0bc87c`, `0x0bc950` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0bcbf8`, `0x0bcddc`, `0x0bce40`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0xfd57d0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0bffca`, `0x144000`, `0x175984`, `0x1a45ce`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Zettaizetsumei Dangerous Jiisan - Naki no 1-kai - Zettaifukujuu Violence Kouchou - Wagahai ga 1-ban Erainjai!!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BZGJ-r0-9afbb1018cee9a7d.html)**

- **Full Release Title:** Zettaizetsumei Dangerous Jiisan - Naki no 1-kai - Zettaifukujuu Violence Kouchou - Wagahai ga 1-ban Erainjai!! (Japan)
- **Game Code / Family:** `BZGJ` / `BZG`
- **Release Key:** `BZGJ-r0-9afbb1018cee9a7d`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BZGJ-r0-9afbb1018cee9a7d-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Konami-Style Button-Combo Unlock (ROM table 0x08251f94)
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A, UP, UP, DOWN, DOWN, L, R`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x030037A0` · **ROM Table Address:** `0x08251f94`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BZGJ
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `548` · RLE (`0x30`): `0` · Compressed Pointer Tables: `10` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 581,236 B (567.6 KiB) (6.93%) | 1,828 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 892,192 B (871.3 KiB) (10.64%) | 1 |
| **Unknown** | 6,915,180 B (6.59 MiB) (82.44%) | 1,679 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,508 |
| **Coverage %** | **17.56%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,959 / 3,508 (55.84%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (594 · 343,796 B (335.7 KiB)) · `gfx.gba-palette` (1,232 · 236,224 B (230.7 KiB)) · `audio.m4a-song-table` (1 · 1,024 B (1.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00091034` | 431,492 B (421.4 KiB) | `6.861` bits/B | 0 |
| `0x005A38DC` | 330,208 B (322.5 KiB) | `3.941` bits/B | 0 |
| `0x000FA5D8` | 261,732 B (255.6 KiB) | `7.004` bits/B | 0 |
| `0x0015068C` | 176,564 B (172.4 KiB) | `6.100` bits/B | 0 |
| `0x0005BD5C` | 157,532 B (153.8 KiB) | `7.262` bits/B | 8 |

- **Download Asset Map:** [`BZGJ-r0-9afbb1018cee9a7d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BZGJ-r0-9afbb1018cee9a7d.asset-map.json.gz) (184,226 B (179.9 KiB))

```sh
gzip -dk BZGJ-r0-9afbb1018cee9a7d.asset-map.json.gz && gbakit map verify rom.gba BZGJ-r0-9afbb1018cee9a7d.asset-map.json
gbakit assets export rom.gba --asset-map BZGJ-r0-9afbb1018cee9a7d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`14` ASCII strings · `15` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `6` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `4` `≥200`) · `2` relative `u32` TOCs · `519` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x09ce7a`, `0x0bc0da`, `0x134546`, `0x6a2a72`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

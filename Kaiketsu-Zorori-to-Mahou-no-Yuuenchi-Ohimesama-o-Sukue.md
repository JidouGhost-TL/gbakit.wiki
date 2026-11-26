# Kaiketsu Zorori to Mahou no Yuuenchi - Ohimesama o Sukue!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKOJ-r0-a5f5189acb2e7ea5.html)**

- **Full Release Title:** Kaiketsu Zorori to Mahou no Yuuenchi - Ohimesama o Sukue! (Japan)
- **Game Code / Family:** `BKOJ` / `BKO`
- **Release Key:** `BKOJ-r0-a5f5189acb2e7ea5`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BKOJ-r0-a5f5189acb2e7ea5-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080851d8)
- **Button Sequence:** `UP, DOWN, LEFT, RIGHT, L, R, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000421` · **ROM Table Address:** `0x080851d8`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BKOJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BKOJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BKOJ_reaction.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 637,453 B (622.5 KiB) (15.20%) | 1,426 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,168,436 B (2.07 MiB) (51.70%) | 1 |
| **Unknown** | 1,388,415 B (1.32 MiB) (33.10%) | 1,060 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,487 |
| **Coverage %** | **66.90%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,498 / 2,487 (60.23%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (812 · 601,293 B (587.2 KiB)) · `gfx.gba-palette` (612 · 28,224 B (27.6 KiB)) · `audio.m4a-song-table` (1 · 7,744 B (7.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00177664` | 224,692 B (219.4 KiB) | `6.152` bits/B | 0 |
| `0x001AE438` | 208,036 B (203.2 KiB) | `6.882` bits/B | 0 |
| `0x00053BB8` | 71,908 B (70.2 KiB) | `6.528` bits/B | 0 |
| `0x0014AF78` | 68,296 B (66.7 KiB) | `6.650` bits/B | 8 |
| `0x0015BA60` | 59,132 B (57.7 KiB) | `6.824` bits/B | 0 |

- **Download Asset Map:** [`BKOJ-r0-a5f5189acb2e7ea5.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BKOJ-r0-a5f5189acb2e7ea5.asset-map.json.gz) (125,981 B (123.0 KiB))

```sh
gzip -dk BKOJ-r0-a5f5189acb2e7ea5.asset-map.json.gz && gbakit map verify rom.gba BKOJ-r0-a5f5189acb2e7ea5.asset-map.json
gbakit assets export rom.gba --asset-map BKOJ-r0-a5f5189acb2e7ea5.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `18` · LZ77 `0x11/12`: `37` · Huffman `0x13`: `11` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `44` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `80` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000520`, `0x0005a0`, `0x0005cc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000934`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0cb732`, `0x0dd18a`, `0x1101f2`, `0x178d2a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

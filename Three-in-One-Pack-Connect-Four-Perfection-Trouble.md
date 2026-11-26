# Three-in-One Pack - Connect Four + Perfection + Trouble

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B65E-r0-a72bad45358bb176.html)**

- **Full Release Title:** Three-in-One Pack - Connect Four + Perfection + Trouble (USA)
- **Game Code / Family:** `B65E` / `B65`
- **Release Key:** `B65E-r0-a72bad45358bb176`
- **Engine / SDK Community:** `comm-026`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B65E-r0-a72bad45358bb176-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0823a264)
- **Button Sequence:** `LEFT, A, DOWN, B, UP, SELECT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03002AB1` · **ROM Table Address:** `0x0823a264`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B65E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/B65E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/B65E_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 32,389 B (31.6 KiB) (0.77%) | 160 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,857,308 B (1.77 MiB) (44.28%) | 1 |
| **Unknown** | 2,304,607 B (2.20 MiB) (54.95%) | 145 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 306 |
| **Coverage %** | **45.05%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 174 / 306 (56.86%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (158 · 31,456 B (30.7 KiB)) · `compress.bios-rle` (1 · 741 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001D1EE0` | 378,040 B (369.2 KiB) | `6.364` bits/B | 0 |
| `0x000D1638` | 251,052 B (245.2 KiB) | `5.618` bits/B | 0 |
| `0x0019F94C` | 206,196 B (201.4 KiB) | `6.215` bits/B | 0 |
| `0x0004082C` | 195,028 B (190.5 KiB) | `4.799` bits/B | 0 |
| `0x0001071C` | 194,012 B (189.5 KiB) | `4.418` bits/B | 0 |

- **Download Asset Map:** [`B65E-r0-a72bad45358bb176.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B65E-r0-a72bad45358bb176.asset-map.json.gz) (19,230 B (18.8 KiB))

```sh
gzip -dk B65E-r0-a72bad45358bb176.asset-map.json.gz && gbakit map verify rom.gba B65E-r0-a72bad45358bb176.asset-map.json
gbakit assets export rom.gba --asset-map B65E-r0-a72bad45358bb176.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`9` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `5` · RLE `0x14/15`: `21`
- **Scene & Packaging Footprint:** `2` ROM pointer tables (`≥32` entries, `1` `≥200`) · `0` relative `u32` TOCs · `80` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x01d604`, `0x01dd88`, `0x01dd8c`, `0x01df68`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

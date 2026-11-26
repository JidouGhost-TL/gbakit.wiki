# Tennis no Ouji-sama - Genius Boys Academy

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ATIJ-r0-e5bc9daaa8e74f1a.html)**

- **Full Release Title:** Tennis no Ouji-sama - Genius Boys Academy (Japan)
- **Game Code / Family:** `ATIJ` / `ATI`
- **Release Key:** `ATIJ-r0-e5bc9daaa8e74f1a`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ATIJ-r0-e5bc9daaa8e74f1a-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0823596c)
- **Button Sequence:** `UP, UP, DOWN, DOWN, L, R, L, R, B, SELECT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03004CD4` · **ROM Table Address:** `0x0823596c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ATIJ
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `98` · RLE (`0x30`): `0` · Compressed Pointer Tables: `6` · SDK Save Tags: `FLASH_V126`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,486,214 B (2.37 MiB) (29.64%) | 654 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,637,002 B (2.51 MiB) (31.44%) | 1 |
| **Unknown** | 3,265,392 B (3.11 MiB) (38.93%) | 632 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,287 |
| **Coverage %** | **61.07%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 584 / 1,287 (45.38%) | — |

- **Top Identified Formats:** `audio.konami-sample` (125 · 1,771,666 B (1.69 MiB)) · `compress.bios-lz77` (94 · 619,828 B (605.3 KiB)) · `gfx.gba-palette` (434 · 94,528 B (92.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00275F1C` | 174,028 B (169.9 KiB) | `3.395` bits/B | 0 |
| `0x001FE90C` | 173,648 B (169.6 KiB) | `0.910` bits/B | 0 |
| `0x0039FBCC` | 93,396 B (91.2 KiB) | `5.639` bits/B | 2 |
| `0x0026233C` | 76,836 B (75.0 KiB) | `5.936` bits/B | 0 |
| `0x0005072C` | 66,016 B (64.5 KiB) | `6.038` bits/B | 0 |

- **Download Asset Map:** [`ATIJ-r0-e5bc9daaa8e74f1a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ATIJ-r0-e5bc9daaa8e74f1a.asset-map.json.gz) (80,329 B (78.4 KiB))

```sh
gzip -dk ATIJ-r0-e5bc9daaa8e74f1a.asset-map.json.gz && gbakit map verify rom.gba ATIJ-r0-e5bc9daaa8e74f1a.asset-map.json
gbakit assets export rom.gba --asset-map ATIJ-r0-e5bc9daaa8e74f1a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`1` ASCII strings · `110` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `20` ROM pointer tables (`≥32` entries, `0` `≥200`) · `27` relative `u32` TOCs · `192` OAM metasprite hits · FourCC archives: `KCEJ`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0005bc`, `0x00063c`, `0x000668` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000b04`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x037b2c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0541cc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x333ac2`, `0x33ffe8`, `0x35b4ba`, `0x3908da`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

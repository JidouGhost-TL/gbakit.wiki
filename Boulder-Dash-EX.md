# Boulder Dash EX

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ABDE-r0-ffaabce2401a54dc.html)**

- **Full Release Title:** Boulder Dash EX (USA)
- **Game Code / Family:** `ABDE` / `ABD`
- **Release Key:** `ABDE-r0-ffaabce2401a54dc`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080919fc)
- **Button Sequence:** `DOWN, RIGHT, A, B, SELECT, START, LEFT, UP, R, L`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000C8C` · **ROM Table Address:** `0x080919fc`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ABDE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ABDE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ABDE_reaction.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,426,851 B (3.27 MiB) (81.70%) | 1,290 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 767,453 B (749.5 KiB) (18.30%) | 1,011 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,301 |
| **Coverage %** | **81.70%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,338 / 2,301 (58.15%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 2,868,876 B (2.74 MiB)) · `compress.bios-lz77` (881 · 483,331 B (472.0 KiB)) · `gfx.gba-palette` (404 · 50,368 B (49.2 KiB)) · `rom.multiboot` (1 · 23,360 B (22.8 KiB)) · `audio.m4a-song-table` (1 · 688 B) · `gba.rom-header` (1 · 192 B) · `compress.bios-rle` (1 · 36 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00047BC0` | 103,288 B (100.9 KiB) | `6.607` bits/B | 0 |
| `0x00079D20` | 90,592 B (88.5 KiB) | `6.853` bits/B | 0 |
| `0x0001755C` | 58,288 B (56.9 KiB) | `6.561` bits/B | 1 |
| `0x00027448` | 42,604 B (41.6 KiB) | `6.596` bits/B | 0 |
| `0x00114700` | 39,580 B (38.7 KiB) | `3.558` bits/B | 0 |

- **Download Asset Map:** [`ABDE-r0-ffaabce2401a54dc.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ABDE-r0-ffaabce2401a54dc.asset-map.json.gz) (113,837 B (111.2 KiB))

```sh
gzip -dk ABDE-r0-ffaabce2401a54dc.asset-map.json.gz && gbakit map verify rom.gba ABDE-r0-ffaabce2401a54dc.asset-map.json
gbakit assets export rom.gba --asset-map ABDE-r0-ffaabce2401a54dc.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,129` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `25` · LZ77 `0x11/12`: `29` · Huffman `0x13`: `6` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `113` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x05b0e0`, `0x05b6cc`, `0x05dfb8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x05e514`, `0x05e67c`, `0x05e6e0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05ef9e`, `0x1f367e`, `0x20181e`, `0x235d74`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

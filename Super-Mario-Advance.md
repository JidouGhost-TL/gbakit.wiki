# Super Mario Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMAE-r0-d29dec02caacbf44.html)** · **[Save Format Map](Super-Mario-Advance-Save-map)**

- **Full Release Title:** Super Mario Advance (USA, Europe)
- **Game Code / Family:** `AMAE` / `AMA`
- **Release Key:** `AMAE-r0-d29dec02caacbf44`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 4K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080da850)
- **Button Sequence:** `START, RIGHT, LEFT, UP, SELECT, START, RIGHT, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030007E8` · **ROM Table Address:** `0x080da850`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AMAE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AMAE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AMAE_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Super Mario Advance Save Map](Super-Mario-Advance-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/super-mario-advance/super-mario-advance.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/super-mario-advance/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `18` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 144,660 B (141.3 KiB) (3.45%) | 441 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 98,924 B (96.6 KiB) (2.36%) | 1 |
| **Unknown** | 3,950,720 B (3.77 MiB) (94.19%) | 383 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 825 |
| **Coverage %** | **5.81%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 479 / 825 (58.06%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (427 · 61,664 B (60.2 KiB)) · `compress.bios-huffman` (7 · 52,616 B (51.4 KiB)) · `rom.multiboot` (1 · 21,232 B (20.7 KiB)) · `compress.bios-lz77` (4 · 5,380 B (5.3 KiB)) · `audio.m4a-song-table` (1 · 3,576 B (3.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0021E28C` | 620,140 B (605.6 KiB) | `6.769` bits/B | 0 |
| `0x001686F8` | 554,096 B (541.1 KiB) | `7.011` bits/B | 0 |
| `0x0011CD4C` | 309,644 B (302.4 KiB) | `6.706` bits/B | 0 |
| `0x00380C50` | 219,748 B (214.6 KiB) | `6.311` bits/B | 0 |
| `0x001F4678` | 157,512 B (153.8 KiB) | `7.059` bits/B | 0 |

- **Download Asset Map:** [`AMAE-r0-d29dec02caacbf44.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AMAE-r0-d29dec02caacbf44.asset-map.json.gz) (58,075 B (56.7 KiB))

```sh
gzip -dk AMAE-r0-d29dec02caacbf44.asset-map.json.gz && gbakit map verify rom.gba AMAE-r0-d29dec02caacbf44.asset-map.json
gbakit assets export rom.gba --asset-map AMAE-r0-d29dec02caacbf44.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`17` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `6` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `60` ROM pointer tables (`≥32` entries, `40` `≥200`) · `0` relative `u32` TOCs · `235` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002398`, `0x002490`, `0x002524` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002778`, `0x002b98`, `0x005e88`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b68a2`, `0x1d687a`, `0x232390`, `0x2ace20`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

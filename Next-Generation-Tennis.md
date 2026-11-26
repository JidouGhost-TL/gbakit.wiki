# Next Generation Tennis

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ATXP-r0-1780c4b6b73ce6e8.html)** · **[Save Format Map](Next-Generation-Tennis-Save-map)**

- **Full Release Title:** Next Generation Tennis (Europe) (En,Fr,De,Es,It,Pt)
- **Game Code / Family:** `ATXP` / `ATX`
- **Release Key:** `ATXP-r0-1780c4b6b73ce6e8`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ATXP-r0-1780c4b6b73ce6e8-boot.png) ![Loaded](screenshots/ATXP-r0-1780c4b6b73ce6e8-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x081b4fbc)
- **Button Sequence:** `B, DOWN, SELECT, START, RIGHT, LEFT, UP, A, R, L`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03002760` · **ROM Table Address:** `0x081b4fbc`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ATXP
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ATXP_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ATXP_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Next Generation Tennis Save Map](Next-Generation-Tennis-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/next-generation-tennis/next-generation-tennis.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/next-generation-tennis/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `25` · **Caller Chains:** `3` · **Python-Verified Checksums:** `3`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `24` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,570,624 B (1.50 MiB) (37.45%) | 1,101 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 11,800 B (11.5 KiB) (0.28%) | 1 |
| **Unknown** | 2,611,880 B (2.49 MiB) (62.27%) | 973 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,075 |
| **Coverage %** | **37.73%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,125 / 2,075 (54.22%) | — |

- **Top Identified Formats:** `audio.gax-sample` (127 · 1,291,300 B (1.23 MiB)) · `compress.bios-lz77` (1 · 145,966 B (142.5 KiB)) · `compress.bios-huffman` (2 · 69,966 B (68.3 KiB)) · `gfx.gba-palette` (970 · 63,200 B (61.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00021500` | 70,988 B (69.3 KiB) | `6.662` bits/B | 0 |
| `0x00337C74` | 62,140 B (60.7 KiB) | `3.649` bits/B | 0 |
| `0x00327380` | 49,064 B (47.9 KiB) | `4.281` bits/B | 0 |
| `0x0020455C` | 44,516 B (43.5 KiB) | `2.000` bits/B | 0 |
| `0x002E6F50` | 40,940 B (40.0 KiB) | `3.417` bits/B | 0 |

- **Download Asset Map:** [`ATXP-r0-1780c4b6b73ce6e8.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ATXP-r0-1780c4b6b73ce6e8.asset-map.json.gz) (118,261 B (115.5 KiB))

```sh
gzip -dk ATXP-r0-1780c4b6b73ce6e8.asset-map.json.gz && gbakit map verify rom.gba ATXP-r0-1780c4b6b73ce6e8.asset-map.json
gbakit assets export rom.gba --asset-map ATXP-r0-1780c4b6b73ce6e8.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`5` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `9` · RLE `0x14/15`: `19`
- **Scene & Packaging Footprint:** `77` ROM pointer tables (`≥32` entries, `2` `≥200`) · `12` relative `u32` TOCs · `152` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`, `contraseña`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x027f10`, `0x028048`, `0x02817c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x028298`, `0x0282fc`, `0x028368`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x1af6bc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x02d91a`, `0x136cde`, `0x1526ea`, `0x1b8c88`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

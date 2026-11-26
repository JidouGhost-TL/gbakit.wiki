# LEGO Star Wars - The Video Game

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BLWE-r0-15f383f118a142fa.html)** · **[Save Format Map](LEGO-Star-Wars-The-Video-Game-Save-map)**

- **Full Release Title:** LEGO Star Wars - The Video Game (USA, Europe) (En,Fr,De,Es,It,Nl,Da)
- **Game Code / Family:** `BLWE` / `BLW`
- **Release Key:** `BLWE-r0-15f383f118a142fa`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BLWE-r0-15f383f118a142fa-boot.png) ![Loaded](screenshots/BLWE-r0-15f383f118a142fa-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Konami-Style Button-Combo Unlock (ROM table 0x080521b6)
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, L, R, START`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03001528` · **ROM Table Address:** `0x080521b6`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BLWE
```

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[LEGO Star Wars - The Video Game Save Map](LEGO-Star-Wars-The-Video-Game-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/lego-star-wars-the-video-game/lego-star-wars-the-video-game.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lego-star-wars-the-video-game/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `18` · **Caller Chains:** `5` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `21` · RLE (`0x30`): `392` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,757,847 B (2.63 MiB) (16.44%) | 2,437 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,299,639 B (1.24 MiB) (7.75%) | 1 |
| **Unknown** | 12,719,730 B (12.13 MiB) (75.82%) | 2,377 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 4,815 |
| **Coverage %** | **24.18%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,717 / 4,815 (56.43%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (225 · 2,523,967 B (2.41 MiB)) · `compress.bios-rle` (1 · 118,809 B (116.0 KiB)) · `gfx.gba-palette` (2,208 · 114,816 B (112.1 KiB)) · `gba.rom-header` (1 · 192 B) · `compress.bios-lz77` (2 · 63 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00E26804` | 261,788 B (255.7 KiB) | `7.435` bits/B | 0 |
| `0x0085AA58` | 242,740 B (237.1 KiB) | `7.874` bits/B | 1 |
| `0x0073E540` | 226,916 B (221.6 KiB) | `7.948` bits/B | 1 |
| `0x00E81A18` | 214,864 B (209.8 KiB) | `7.738` bits/B | 0 |
| `0x005B351C` | 203,116 B (198.4 KiB) | `7.896` bits/B | 1 |

- **Download Asset Map:** [`BLWE-r0-15f383f118a142fa.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BLWE-r0-15f383f118a142fa.asset-map.json.gz) (269,047 B (262.7 KiB))

```sh
gzip -dk BLWE-r0-15f383f118a142fa.asset-map.json.gz && gbakit map verify rom.gba BLWE-r0-15f383f118a142fa.asset-map.json
gbakit assets export rom.gba --asset-map BLWE-r0-15f383f118a142fa.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `21` ROM pointer tables (`≥32` entries, `3` `≥200`) · `137` relative `u32` TOCs · `108` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x96ddb0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x96ddbc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3cdb66`, `0x42c4be`, `0x45b006`, `0x4fec70`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

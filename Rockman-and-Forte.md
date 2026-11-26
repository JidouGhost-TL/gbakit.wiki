# Rockman & Forte

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFCJ-r0-1065d6e3945cfb37.html)** · **[Save Format Map](Rockman-and-Forte-Save-map)**

- **Full Release Title:** Rockman & Forte (Japan)
- **Game Code / Family:** `AFCJ` / `AFC`
- **Release Key:** `AFCJ-r0-1065d6e3945cfb37`
- **Engine / SDK Community:** `comm-062`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AFCJ-r0-1065d6e3945cfb37-boot.png) ![Loaded](screenshots/AFCJ-r0-1065d6e3945cfb37-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x084ef198)
- **Button Sequence:** `B, START, DOWN, A, SELECT, START, DOWN, B`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03007E9D` · **ROM Table Address:** `0x084ef198`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AFCJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AFCJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AFCJ_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Rockman & Forte Save Map](Rockman-and-Forte-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/rockman-and-forte/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 282,802 B (276.2 KiB) (3.37%) | 1,074 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 644,764 B (629.7 KiB) (7.69%) | 1 |
| **Unknown** | 7,461,042 B (7.12 MiB) (88.94%) | 1,048 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,123 |
| **Coverage %** | **11.06%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,089 / 2,123 (51.30%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,068 · 204,576 B (199.8 KiB)) · `compress.bios-huffman` (4 · 74,962 B (73.2 KiB)) · `audio.m4a-song-table` (1 · 3,072 B (3.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004EFFF0` | 2,566,516 B (2.45 MiB) | `6.408` bits/B | 0 |
| `0x00140A14` | 915,964 B (894.5 KiB) | `6.195` bits/B | 0 |
| `0x00252E50` | 580,260 B (566.7 KiB) | `6.608` bits/B | 0 |
| `0x00317F8C` | 335,996 B (328.1 KiB) | `6.146` bits/B | 0 |
| `0x004487C8` | 330,132 B (322.4 KiB) | `6.790` bits/B | 0 |

- **Download Asset Map:** [`AFCJ-r0-1065d6e3945cfb37.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AFCJ-r0-1065d6e3945cfb37.asset-map.json.gz) (98,477 B (96.2 KiB))

```sh
gzip -dk AFCJ-r0-1065d6e3945cfb37.asset-map.json.gz && gbakit map verify rom.gba AFCJ-r0-1065d6e3945cfb37.asset-map.json
gbakit assets export rom.gba --asset-map AFCJ-r0-1065d6e3945cfb37.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`7` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `24` · Huffman `0x13`: `8` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `63` ROM pointer tables (`≥32` entries, `4` `≥200`) · `0` relative `u32` TOCs · `223` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x15f914`, `0x199ccc`, `0x19e610`, `0x1a3086`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

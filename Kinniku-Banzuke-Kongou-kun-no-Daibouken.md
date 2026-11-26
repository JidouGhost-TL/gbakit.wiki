# Kinniku Banzuke - Kongou-kun no Daibouken!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AK4J-r0-d8f552707b384c8b.html)** · **[Save Format Map](Kinniku-Banzuke-Kongou-kun-no-Daibouken-Save-map)**

- **Full Release Title:** Kinniku Banzuke - Kongou-kun no Daibouken! (Japan)
- **Game Code / Family:** `AK4J` / `AK4`
- **Release Key:** `AK4J-r0-d8f552707b384c8b`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AK4J-r0-d8f552707b384c8b-boot.png) ![Loaded](screenshots/AK4J-r0-d8f552707b384c8b-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08062f34)
- **Button Sequence:** `A, B, SELECT, START, B, SELECT, START, RIGHT, SELECT, START, RIGHT, LEFT, START, RIGHT, LEFT, UP`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000610` · **ROM Table Address:** `0x08062f34`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AK4J
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AK4J_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AK4J_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kinniku Banzuke - Kongou-kun no Daibouken! Save Map](Kinniku-Banzuke-Kongou-kun-no-Daibouken-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kinniku-banzuke-kongou-kun-no-daibouken/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 178,418 B (174.2 KiB) (2.13%) | 1,826 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,148,976 B (1.10 MiB) (13.70%) | 1 |
| **Unknown** | 7,061,214 B (6.73 MiB) (84.18%) | 1,748 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,575 |
| **Coverage %** | **15.82%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,937 / 3,575 (54.18%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,820 · 164,800 B (160.9 KiB)) · `compress.bios-huffman` (4 · 12,090 B (11.8 KiB)) · `audio.m4a-song-table` (1 · 1,336 B (1.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00631828` | 740,564 B (723.2 KiB) | `6.771` bits/B | 0 |
| `0x00591094` | 289,644 B (282.9 KiB) | `6.427` bits/B | 0 |
| `0x00180F30` | 270,800 B (264.5 KiB) | `5.766` bits/B | 0 |
| `0x0014702C` | 237,284 B (231.7 KiB) | `6.292` bits/B | 0 |
| `0x0053663C` | 165,184 B (161.3 KiB) | `6.705` bits/B | 0 |

- **Download Asset Map:** [`AK4J-r0-d8f552707b384c8b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AK4J-r0-d8f552707b384c8b.asset-map.json.gz) (206,460 B (201.6 KiB))

```sh
gzip -dk AK4J-r0-d8f552707b384c8b.asset-map.json.gz && gbakit map verify rom.gba AK4J-r0-d8f552707b384c8b.asset-map.json
gbakit assets export rom.gba --asset-map AK4J-r0-d8f552707b384c8b.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`6` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `7` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `52` ROM pointer tables (`≥32` entries, `4` `≥200`) · `7` relative `u32` TOCs · `181` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x008498`, `0x008500`, `0x008a00` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0095d0`, `0x05176c`, `0x053898`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x088912`, `0x156814`, `0x21a66e`, `0x21e062`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

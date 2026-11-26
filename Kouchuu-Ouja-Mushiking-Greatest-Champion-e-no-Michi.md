# Kouchuu Ouja Mushiking - Greatest Champion e no Michi

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BK6J-r0-44e5793ffd95dd17.html)** · **[Save Format Map](Kouchuu-Ouja-Mushiking-Greatest-Champion-e-no-Michi-Save-map)**

- **Full Release Title:** Kouchuu Ouja Mushiking - Greatest Champion e no Michi (Japan)
- **Game Code / Family:** `BK6J` / `BK6`
- **Release Key:** `BK6J-r0-44e5793ffd95dd17`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BK6J-r0-44e5793ffd95dd17-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kouchuu Ouja Mushiking - Greatest Champion e no Michi Save Map](Kouchuu-Ouja-Mushiking-Greatest-Champion-e-no-Michi-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/kouchuu-ouja-mushiking-greatest-champion-e-no-michi/kouchuu-ouja-mushiking-greatest-champion-e-no-michi.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kouchuu-ouja-mushiking-greatest-champion-e-no-michi/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `7` · **Caller Chains:** `0` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `12824` · RLE (`0x30`): `0` · Compressed Pointer Tables: `6` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 4,559,421 B (4.35 MiB) (13.59%) | 3,114 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 10,440 B (10.2 KiB) (0.03%) | 1 |
| **Unknown** | 28,984,571 B (27.64 MiB) (86.38%) | 2,596 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 5,711 |
| **Coverage %** | **13.62%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,230 / 5,711 (56.56%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,017 · 4,306,307 B (4.11 MiB)) · `gfx.gba-palette` (2,090 · 235,360 B (229.8 KiB)) · `compress.bios-rle` (2 · 11,122 B (10.9 KiB)) · `audio.m4a-song-table` (1 · 6,224 B (6.1 KiB)) · `studio.is-asc03` (3 · 216 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x01E55F2D` | 1,734,667 B (1.65 MiB) | `2.828` bits/B | 0 |
| `0x00D090F0` | 1,082,124 B (1.03 MiB) | `1.109` bits/B | 0 |
| `0x00595348` | 450,840 B (440.3 KiB) | `7.736` bits/B | 0 |
| `0x006BBA20` | 413,288 B (403.6 KiB) | `6.778` bits/B | 0 |
| `0x007E7E10` | 344,292 B (336.2 KiB) | `5.645` bits/B | 0 |

- **Download Asset Map:** [`BK6J-r0-44e5793ffd95dd17.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BK6J-r0-44e5793ffd95dd17.asset-map.json.gz) (327,342 B (319.7 KiB))

```sh
gzip -dk BK6J-r0-44e5793ffd95dd17.asset-map.json.gz && gbakit map verify rom.gba BK6J-r0-44e5793ffd95dd17.asset-map.json
gbakit assets export rom.gba --asset-map BK6J-r0-44e5793ffd95dd17.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`177` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `218` ROM pointer tables (`≥32` entries, `69` `≥200`) · `5` relative `u32` TOCs · `183` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Static Password Lookup Table (`static_password_table`)
- **Static Password Table(s):** `0x381a7c`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002238`, `0x00227c`, `0x0024d0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0025e8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x5138ac`, `0x51fcc0`, `0x557932`, `0x566088` · ARM SWI 0x25 (`0xEF000025`): `0x819a24`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

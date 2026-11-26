# Ohanaya-san Monogatari GBA - Iyashikei Ohanaya-san Ikusei Game

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A87J-r0-d094ceae9e10710b.html)** · **[Save Format Map](Ohanaya-san-Monogatari-GBA-Iyashikei-Ohanaya-san-Ikusei-Game-Save-map)**

- **Full Release Title:** Ohanaya-san Monogatari GBA - Iyashikei Ohanaya-san Ikusei Game (Japan)
- **Game Code / Family:** `A87J` / `A87`
- **Release Key:** `A87J-r0-d094ceae9e10710b`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A87J-r0-d094ceae9e10710b-boot.png) ![Loaded](screenshots/A87J-r0-d094ceae9e10710b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Ohanaya-san Monogatari GBA - Iyashikei Ohanaya-san Ikusei Game Save Map](Ohanaya-san-Monogatari-GBA-Iyashikei-Ohanaya-san-Ikusei-Game-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ohanaya-san-monogatari-gba-iyashikei-ohanaya-san-ikusei-game/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`, `SRAM_F_V102`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 122,008 B (119.1 KiB) (1.45%) | 396 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,008,472 B (984.8 KiB) (12.02%) | 1 |
| **Unknown** | 7,258,128 B (6.92 MiB) (86.52%) | 392 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 789 |
| **Coverage %** | **13.48%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 407 / 789 (51.58%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (394 · 121,568 B (118.7 KiB)) · `audio.m4a-song-table` (1 · 248 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00174548` | 581,080 B (567.5 KiB) | `6.277` bits/B | 0 |
| `0x0027006C` | 543,716 B (531.0 KiB) | `4.682` bits/B | 0 |
| `0x004C9D78` | 500,096 B (488.4 KiB) | `1.133` bits/B | 0 |
| `0x00446108` | 393,552 B (384.3 KiB) | `4.490` bits/B | 0 |
| `0x00544800` | 379,000 B (370.1 KiB) | `1.207` bits/B | 0 |

- **Download Asset Map:** [`A87J-r0-d094ceae9e10710b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A87J-r0-d094ceae9e10710b.asset-map.json.gz) (45,866 B (44.8 KiB))

```sh
gzip -dk A87J-r0-d094ceae9e10710b.asset-map.json.gz && gbakit map verify rom.gba A87J-r0-d094ceae9e10710b.asset-map.json
gbakit assets export rom.gba --asset-map A87J-r0-d094ceae9e10710b.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`20` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `0` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `18` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `364` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000cb0`, `0x001460`, `0x0014e4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001820`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0796d6`, `0x086ffc`, `0x12874c`, `0x6b2c04`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Wanko de Kururin! Wancle

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BWKJ-r0-6291b1a21f840892.html)** · **[Save Format Map](Wanko-de-Kururin-Wancle-Save-map)**

- **Full Release Title:** Wanko de Kururin! Wancle (Japan)
- **Game Code / Family:** `BWKJ` / `BWK`
- **Release Key:** `BWKJ-r0-6291b1a21f840892`
- **Engine / SDK Community:** `comm-018`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BWKJ-r0-6291b1a21f840892-boot.png) ![Loaded](screenshots/BWKJ-r0-6291b1a21f840892-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Wanko de Kururin! Wancle Save Map](Wanko-de-Kururin-Wancle-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/wanko-de-kururin-wancle/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `5089` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 25,392 B (24.8 KiB) (0.30%) | 357 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,484,376 B (2.37 MiB) (29.62%) | 1 |
| **Unknown** | 5,878,840 B (5.61 MiB) (70.08%) | 336 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 694 |
| **Coverage %** | **29.92%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 378 / 694 (54.47%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (353 · 23,776 B (23.2 KiB)) · `audio.m4a-song-table` (1 · 1,056 B (1.0 KiB)) · `compress.bios-lz77` (2 · 368 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00166634` | 648,044 B (632.9 KiB) | `6.081` bits/B | 0 |
| `0x002747E8` | 286,400 B (279.7 KiB) | `5.451` bits/B | 1 |
| `0x00552614` | 271,664 B (265.3 KiB) | `6.374` bits/B | 0 |
| `0x004D086C` | 254,452 B (248.5 KiB) | `7.224` bits/B | 0 |
| `0x00223058` | 252,996 B (247.1 KiB) | `6.187` bits/B | 0 |

- **Download Asset Map:** [`BWKJ-r0-6291b1a21f840892.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BWKJ-r0-6291b1a21f840892.asset-map.json.gz) (45,250 B (44.2 KiB))

```sh
gzip -dk BWKJ-r0-6291b1a21f840892.asset-map.json.gz && gbakit map verify rom.gba BWKJ-r0-6291b1a21f840892.asset-map.json
gbakit assets export rom.gba --asset-map BWKJ-r0-6291b1a21f840892.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`2` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `14` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `1` `≥200`) · `102` relative `u32` TOCs · `182` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0022ac`, `0x00232c`, `0x002358` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0026b8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x3f4864`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ad4a8`, `0x175ab0`, `0x18de26`, `0x251c38`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

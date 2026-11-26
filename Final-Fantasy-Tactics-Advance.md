# Final Fantasy Tactics Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFXE-r0-43fc8204c6dceee5.html)** · **[Save Format Map](Final-Fantasy-Tactics-Advance-Save-map)**

- **Full Release Title:** Final Fantasy Tactics Advance (USA)
- **Game Code / Family:** `AFXE` / `AFX`
- **Release Key:** `AFXE-r0-43fc8204c6dceee5`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AFXE-r0-43fc8204c6dceee5-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Final Fantasy Tactics Advance Save Map](Final-Fantasy-Tactics-Advance-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/final-fantasy-tactics-advance/final-fantasy-tactics-advance.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/final-fantasy-tactics-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `2` · **Caller Chains:** `1` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `781` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH512_V130`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 210,976 B (206.0 KiB) (1.26%) | 3,039 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,048 B (2.0 KiB) (0.01%) | 1 |
| **Unknown** | 16,564,192 B (15.80 MiB) (98.73%) | 2,598 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 5,638 |
| **Coverage %** | **1.27%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,159 / 5,638 (56.03%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (3,037 · 205,664 B (200.8 KiB)) · `audio.m4a-song-table` (1 · 5,120 B (5.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x008EAF64` | 7,424,156 B (7.08 MiB) | `1.883` bits/B | 0 |
| `0x00243F60` | 654,264 B (638.9 KiB) | `7.426` bits/B | 0 |
| `0x00568B64` | 619,852 B (605.3 KiB) | `7.250` bits/B | 0 |
| `0x006000D0` | 459,604 B (448.8 KiB) | `7.291` bits/B | 0 |
| `0x0019B270` | 446,784 B (436.3 KiB) | `7.664` bits/B | 0 |

- **Download Asset Map:** [`AFXE-r0-43fc8204c6dceee5.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AFXE-r0-43fc8204c6dceee5.asset-map.json.gz) (308,405 B (301.2 KiB))

```sh
gzip -dk AFXE-r0-43fc8204c6dceee5.asset-map.json.gz && gbakit map verify rom.gba AFXE-r0-43fc8204c6dceee5.asset-map.json
gbakit assets export rom.gba --asset-map AFXE-r0-43fc8204c6dceee5.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`21` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `1` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `62` ROM pointer tables (`≥32` entries, `18` `≥200`) · `37` relative `u32` TOCs · `214` OAM metasprite hits

### Verified ROM Offsets & Notes (Square Enix · Tactical RPG)

- **Verified Text Encoding:** Compressed dialogue banks (BIOS LZ77 + custom dictionary/Huffman) with VWF width table
- **VWF Width Table:** `0x98D318`
- **VWF Widths Sample (px):** `[3, 6, 6, 3, 3, 3, 2, 2, 3, 3, 6, 4]`
- **Large Pointer Table:** `0x0319A0` (257 entries)
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x241c34`, `0x272b66`, `0x278fa8`, `0x29e634`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

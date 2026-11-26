# Yu-Gi-Oh! Duel Monsters 6 Expert 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AY6J-r0-6b75a36a9da1d157.html)** · **[Save Format Map](Yu-Gi-Oh-Duel-Monsters-6-Expert-2-Save-map)**

- **Full Release Title:** Yu-Gi-Oh! Duel Monsters 6 Expert 2 (Japan)
- **Game Code / Family:** `AY6J` / `AY6`
- **Release Key:** `AY6J-r0-6b75a36a9da1d157`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AY6J-r0-6b75a36a9da1d157-boot.png) ![Loaded](screenshots/AY6J-r0-6b75a36a9da1d157-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Yu-Gi-Oh! Duel Monsters 6 Expert 2 Save Map](Yu-Gi-Oh-Duel-Monsters-6-Expert-2-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/yu-gi-oh-duel-monsters-6-expert-2/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 593,809 B (579.9 KiB) (3.54%) | 1,162 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,986,188 B (3.80 MiB) (23.76%) | 1 |
| **Unknown** | 12,197,219 B (11.63 MiB) (72.70%) | 1,118 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,281 |
| **Coverage %** | **27.30%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,147 / 2,281 (50.28%) | — |

- **Top Identified Formats:** `audio.konami-sample` (62 · 482,122 B (470.8 KiB)) · `gfx.gba-palette` (1,098 · 91,776 B (89.6 KiB)) · `compress.bios-rle` (1 · 19,719 B (19.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002A9D80` | 7,147,792 B (6.82 MiB) | `6.064` bits/B | 0 |
| `0x0020D980` | 606,856 B (592.6 KiB) | `5.534` bits/B | 0 |
| `0x0017C568` | 594,936 B (581.0 KiB) | `0.329` bits/B | 0 |
| `0x009ADA90` | 277,116 B (270.6 KiB) | `6.723` bits/B | 1 |
| `0x00BF0D04` | 134,112 B (131.0 KiB) | `2.453` bits/B | 0 |

- **Download Asset Map:** [`AY6J-r0-6b75a36a9da1d157.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AY6J-r0-6b75a36a9da1d157.asset-map.json.gz) (119,469 B (116.7 KiB))

```sh
gzip -dk AY6J-r0-6b75a36a9da1d157.asset-map.json.gz && gbakit map verify rom.gba AY6J-r0-6b75a36a9da1d157.asset-map.json
gbakit assets export rom.gba --asset-map AY6J-r0-6b75a36a9da1d157.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`24` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `7` · RLE `0x14/15`: `26`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `4` `≥200`) · `62` relative `u32` TOCs · `261` OAM metasprite hits · FourCC archives: `KCEJ`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01f128`, `0x075364`, `0x07697c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x079540`, `0x07cb34`, `0x07cb64`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

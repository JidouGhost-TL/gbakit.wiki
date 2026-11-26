# Kunio-kun Nekketsu Collection 1

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B9AJ-r0-71183315b4a6c47e.html)** · **[Save Format Map](Kunio-kun-Nekketsu-Collection-1-Save-map)**

- **Full Release Title:** Kunio-kun Nekketsu Collection 1 (Japan)
- **Game Code / Family:** `B9AJ` / `B9A`
- **Release Key:** `B9AJ-r0-71183315b4a6c47e`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/B9AJ-r0-71183315b4a6c47e-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kunio-kun Nekketsu Collection 1 Save Map](Kunio-kun-Nekketsu-Collection-1-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kunio-kun-nekketsu-collection-1/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 274,368 B (267.9 KiB) (6.54%) | 62 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,632,396 B (2.51 MiB) (62.76%) | 1 |
| **Unknown** | 1,287,540 B (1.23 MiB) (30.70%) | 59 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 122 |
| **Coverage %** | **69.30%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 63 / 122 (51.64%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (54 · 9,888 B (9.7 KiB)) · `audio.m4a-song-table` (1 · 1,784 B (1.7 KiB)) · `studio.is-asc03` (5 · 360 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0005F81C` | 331,244 B (323.5 KiB) | `6.867` bits/B | 0 |
| `0x001079A4` | 232,316 B (226.9 KiB) | `5.632` bits/B | 0 |
| `0x0015005C` | 131,864 B (128.8 KiB) | `6.431` bits/B | 0 |
| `0x000EA450` | 109,052 B (106.5 KiB) | `6.126` bits/B | 0 |
| `0x00045240` | 69,828 B (68.2 KiB) | `7.036` bits/B | 0 |

- **Download Asset Map:** [`B9AJ-r0-71183315b4a6c47e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B9AJ-r0-71183315b4a6c47e.asset-map.json.gz) (8,246 B (8.1 KiB))

```sh
gzip -dk B9AJ-r0-71183315b4a6c47e.asset-map.json.gz && gbakit map verify rom.gba B9AJ-r0-71183315b4a6c47e.asset-map.json
gbakit assets export rom.gba --asset-map B9AJ-r0-71183315b4a6c47e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`3` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `2` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `1` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `86` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0008dc`, `0x000910` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x005d70`, `0x005e78`, `0x00621c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

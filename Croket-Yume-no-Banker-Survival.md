# Croket! - Yume no Banker Survival!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A6CJ-r0-36179f79f77eb59a.html)** · **[Save Format Map](Croket-Yume-no-Banker-Survival-Save-map)**

- **Full Release Title:** Croket! - Yume no Banker Survival! (Japan)
- **Game Code / Family:** `A6CJ` / `A6C`
- **Release Key:** `A6CJ-r0-36179f79f77eb59a`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A6CJ-r0-36179f79f77eb59a-boot.png) ![Loaded](screenshots/A6CJ-r0-36179f79f77eb59a-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Croket! - Yume no Banker Survival! Save Map](Croket-Yume-no-Banker-Survival-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/croket-yume-no-banker-survival/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `9` · RLE (`0x30`): `67` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V102`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 540,797 B (528.1 KiB) (6.45%) | 1,987 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,088,376 B (1.04 MiB) (12.97%) | 1 |
| **Unknown** | 6,759,435 B (6.45 MiB) (80.58%) | 1,786 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,774 |
| **Coverage %** | **19.42%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,097 / 3,774 (55.56%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,913 · 251,296 B (245.4 KiB)) · `compress.bios-rle` (67 · 246,963 B (241.2 KiB)) · `compress.bios-lz77` (5 · 39,690 B (38.8 KiB)) · `audio.m4a-song-table` (1 · 2,656 B (2.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00411328` | 2,423,476 B (2.31 MiB) | `6.027` bits/B | 0 |
| `0x0066183C` | 609,356 B (595.1 KiB) | `7.032` bits/B | 8 |
| `0x00081E10` | 191,120 B (186.6 KiB) | `5.736` bits/B | 1 |
| `0x001EDD50` | 126,772 B (123.8 KiB) | `3.613` bits/B | 0 |
| `0x001B7520` | 105,156 B (102.7 KiB) | `3.259` bits/B | 0 |

- **Download Asset Map:** [`A6CJ-r0-36179f79f77eb59a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A6CJ-r0-36179f79f77eb59a.asset-map.json.gz) (218,343 B (213.2 KiB))

```sh
gzip -dk A6CJ-r0-36179f79f77eb59a.asset-map.json.gz && gbakit map verify rom.gba A6CJ-r0-36179f79f77eb59a.asset-map.json
gbakit assets export rom.gba --asset-map A6CJ-r0-36179f79f77eb59a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`34` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `23` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `2` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `35` ROM pointer tables (`≥32` entries, `3` `≥200`) · `16` relative `u32` TOCs · `547` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x04d088`, `0x06e5e0`, `0x06e644` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x06e68c`, `0x06ea18`, `0x078280`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x127802`, `0x308280`, `0x68a0b6`, `0x68b176`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

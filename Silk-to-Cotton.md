# Silk to Cotton

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A7IJ-r0-71233fc1419e483b.html)** · **[Save Format Map](Silk-to-Cotton-Save-map)**

- **Full Release Title:** Silk to Cotton (Japan)
- **Game Code / Family:** `A7IJ` / `A7I`
- **Release Key:** `A7IJ-r0-71233fc1419e483b`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A7IJ-r0-71233fc1419e483b-boot.png) ![Loaded](screenshots/A7IJ-r0-71233fc1419e483b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Silk to Cotton Save Map](Silk-to-Cotton-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/silk-to-cotton/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 291,280 B (284.5 KiB) (3.47%) | 2,435 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 909,236 B (887.9 KiB) (10.84%) | 1 |
| **Unknown** | 7,188,092 B (6.86 MiB) (85.69%) | 2,330 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,766 |
| **Coverage %** | **14.31%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,906 / 4,766 (60.97%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,433 · 288,576 B (281.8 KiB)) · `audio.m4a-song-table` (1 · 2,512 B (2.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001BC748` | 526,968 B (514.6 KiB) | `6.515` bits/B | 8 |
| `0x002974D8` | 181,276 B (177.0 KiB) | `6.616` bits/B | 0 |
| `0x00177E1C` | 157,024 B (153.3 KiB) | `5.058` bits/B | 0 |
| `0x0024553C` | 155,000 B (151.4 KiB) | `7.125` bits/B | 0 |
| `0x002C3914` | 125,528 B (122.6 KiB) | `6.343` bits/B | 0 |

- **Download Asset Map:** [`A7IJ-r0-71233fc1419e483b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A7IJ-r0-71233fc1419e483b.asset-map.json.gz) (283,638 B (277.0 KiB))

```sh
gzip -dk A7IJ-r0-71233fc1419e483b.asset-map.json.gz && gbakit map verify rom.gba A7IJ-r0-71233fc1419e483b.asset-map.json
gbakit assets export rom.gba --asset-map A7IJ-r0-71233fc1419e483b.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`96` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `24` ROM pointer tables (`≥32` entries, `3` `≥200`) · `4` relative `u32` TOCs · `212` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x05604c`, `0x0560f0`, `0x05618c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x056188`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x13e8f6`, `0x1b4d56`, `0x1c1f84`, `0x1e454a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

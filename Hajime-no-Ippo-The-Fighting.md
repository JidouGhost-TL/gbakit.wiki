# Hajime no Ippo - The Fighting!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2HJ-r0-5cbc2753a76523a7.html)** · **[Save Format Map](Hajime-no-Ippo-The-Fighting-Save-map)**

- **Full Release Title:** Hajime no Ippo - The Fighting! (Japan)
- **Game Code / Family:** `A2HJ` / `A2H`
- **Release Key:** `A2HJ-r0-5cbc2753a76523a7`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A2HJ-r0-5cbc2753a76523a7-boot.png) ![Loaded](screenshots/A2HJ-r0-5cbc2753a76523a7-loaded.png) ![Live VRAM Tiles](screenshots/A2HJ-r0-5cbc2753a76523a7-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hajime no Ippo - The Fighting! Save Map](Hajime-no-Ippo-The-Fighting-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hajime-no-ippo-the-fighting/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1236` non-zero tiles · `18` active palettes · VRAM ROM matches: `0/155` · PRAM ROM matches: `2/3`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 462,632 B (451.8 KiB) (5.52%) | 1,408 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 152,248 B (148.7 KiB) (1.81%) | 1 |
| **Unknown** | 7,773,728 B (7.41 MiB) (92.67%) | 1,322 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,731 |
| **Coverage %** | **7.33%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,488 / 2,731 (54.49%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,406 · 460,192 B (449.4 KiB)) · `audio.m4a-song-table` (1 · 2,248 B (2.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x005545F8` | 2,647,888 B (2.53 MiB) | `7.021` bits/B | 8 |
| `0x003BB450` | 1,673,440 B (1.60 MiB) | `6.760` bits/B | 0 |
| `0x000B6D28` | 451,164 B (440.6 KiB) | `3.788` bits/B | 0 |
| `0x000868A0` | 73,336 B (71.6 KiB) | `4.159` bits/B | 1 |
| `0x003926A8` | 55,652 B (54.3 KiB) | `5.557` bits/B | 0 |

- **Download Asset Map:** [`A2HJ-r0-5cbc2753a76523a7.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A2HJ-r0-5cbc2753a76523a7.asset-map.json.gz) (169,121 B (165.2 KiB))

```sh
gzip -dk A2HJ-r0-5cbc2753a76523a7.asset-map.json.gz && gbakit map verify rom.gba A2HJ-r0-5cbc2753a76523a7.asset-map.json
gbakit assets export rom.gba --asset-map A2HJ-r0-5cbc2753a76523a7.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`9` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `40` ROM pointer tables (`≥32` entries, `0` `≥200`) · `10` relative `u32` TOCs · `557` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0026f0`, `0x002880`, `0x0029bc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002ab0`, `0x002b88`, `0x002c60`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x59547c`, `0x619eea`, `0x68b544`, `0x69e4b8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

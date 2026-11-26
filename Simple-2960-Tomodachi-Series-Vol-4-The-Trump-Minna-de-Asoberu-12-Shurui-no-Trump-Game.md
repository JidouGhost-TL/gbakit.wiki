# Simple 2960 Tomodachi Series Vol. 4 - The Trump - Minna de Asoberu 12 Shurui no Trump Game

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BS4J-r1-bf8d828a0a2a70f4.html)** · **[Save Format Map](Simple-2960-Tomodachi-Series-Vol-4-The-Trump-Minna-de-Asoberu-12-Shurui-no-Trump-Game-Save-map)**

- **Full Release Title:** Simple 2960 Tomodachi Series Vol. 4 - The Trump - Minna de Asoberu 12 Shurui no Trump Game (Japan) (Rev 1)
- **Game Code / Family:** `BS4J` / `BS4`
- **Release Key:** `BS4J-r1-bf8d828a0a2a70f4`
- **Engine / SDK Community:** `comm-027`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BS4J-r1-bf8d828a0a2a70f4-boot.png) ![Loaded](screenshots/BS4J-r1-bf8d828a0a2a70f4-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Simple 2960 Tomodachi Series Vol. 4 - The Trump - Minna de Asoberu 12 Shurui no Trump Game Save Map](Simple-2960-Tomodachi-Series-Vol-4-The-Trump-Minna-de-Asoberu-12-Shurui-no-Trump-Game-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/simple-2960-tomodachi-series-vol-4-the-trump-minna-de-asoberu-12-shurui-no-trump-game/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 286,813 B (280.1 KiB) (6.84%) | 194 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,472,108 B (3.31 MiB) (82.78%) | 1 |
| **Unknown** | 435,383 B (425.2 KiB) (10.38%) | 160 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 355 |
| **Coverage %** | **89.62%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 207 / 355 (58.31%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 198,304 B (193.7 KiB)) · `compress.bios-lz77` (77 · 76,237 B (74.5 KiB)) · `gfx.gba-palette` (114 · 11,808 B (11.5 KiB)) · `audio.m4a-song-table` (1 · 272 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0004994C` | 161,688 B (157.9 KiB) | `7.270` bits/B | 2 |
| `0x000A3E88` | 50,432 B (49.2 KiB) | `3.304` bits/B | 2 |
| `0x00006508` | 36,428 B (35.6 KiB) | `6.550` bits/B | 0 |
| `0x0001DFF0` | 31,896 B (31.1 KiB) | `6.643` bits/B | 0 |
| `0x00019C84` | 17,228 B (16.8 KiB) | `6.494` bits/B | 0 |

- **Download Asset Map:** [`BS4J-r1-bf8d828a0a2a70f4.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BS4J-r1-bf8d828a0a2a70f4.asset-map.json.gz) (19,997 B (19.5 KiB))

```sh
gzip -dk BS4J-r1-bf8d828a0a2a70f4.asset-map.json.gz && gbakit map verify rom.gba BS4J-r1-bf8d828a0a2a70f4.asset-map.json
gbakit assets export rom.gba --asset-map BS4J-r1-bf8d828a0a2a70f4.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`6` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `4` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `5` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `3,413` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003a5c`, `0x00dd58`, `0x00ddb0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00de34`, `0x00de6c`, `0x00ded0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

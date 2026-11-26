# Famicom Mini 20 - Ganbare Goemon! - Karakuri Douchuu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FGGJ-r0-6bde6ca5d03ef185.html)** · **[Save Format Map](Famicom-Mini-20-Ganbare-Goemon-Karakuri-Douchuu-Save-map)**

- **Full Release Title:** Famicom Mini 20 - Ganbare Goemon! - Karakuri Douchuu (Japan)
- **Game Code / Family:** `FGGJ` / `FGG`
- **Release Key:** `FGGJ-r0-6bde6ca5d03ef185`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FGGJ-r0-6bde6ca5d03ef185-boot.png) ![Loaded](screenshots/FGGJ-r0-6bde6ca5d03ef185-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 20 - Ganbare Goemon! - Karakuri Douchuu Save Map](Famicom-Mini-20-Ganbare-Goemon-Karakuri-Douchuu-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-20-ganbare-goemon-karakuri-douchuu/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,904 B (3.8 KiB) (0.37%) | 12 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 1,044,672 B (1020.2 KiB) (99.63%) | 12 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 24 |
| **Coverage %** | **0.37%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 11 / 24 (45.83%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (11 · 3,712 B (3.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00080524` | 522,972 B (510.7 KiB) | `8.000` bits/B | 0 |
| `0x00032208` | 320,252 B (312.7 KiB) | `6.472` bits/B | 0 |
| `0x0000315C` | 126,208 B (123.2 KiB) | `6.589` bits/B | 0 |
| `0x0002205C` | 29,632 B (28.9 KiB) | `1.943` bits/B | 0 |
| `0x0002E58C` | 14,972 B (14.6 KiB) | `3.120` bits/B | 0 |

- **Download Asset Map:** [`FGGJ-r0-6bde6ca5d03ef185.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FGGJ-r0-6bde6ca5d03ef185.asset-map.json.gz) (1,969 B (1.9 KiB))

```sh
gzip -dk FGGJ-r0-6bde6ca5d03ef185.asset-map.json.gz && gbakit map verify rom.gba FGGJ-r0-6bde6ca5d03ef185.asset-map.json
gbakit assets export rom.gba --asset-map FGGJ-r0-6bde6ca5d03ef185.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `2` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `354` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05fd1a`, `0x0602e8`, `0x0a4558`, `0x0fcd30`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Pinobee no Daibouken

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/APBJ-r0-b9747dbdb518ff34.html)** · **[Save Format Map](Pinobee-no-Daibouken-Save-map)**

- **Full Release Title:** Pinobee no Daibouken (Japan)
- **Game Code / Family:** `APBJ` / `APB`
- **Release Key:** `APBJ-r0-b9747dbdb518ff34`
- **Engine / SDK Community:** `comm-028`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/APBJ-r0-b9747dbdb518ff34-boot.png) ![Loaded](screenshots/APBJ-r0-b9747dbdb518ff34-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pinobee no Daibouken Save Map](Pinobee-no-Daibouken-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pinobee-no-daibouken/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `APBE` (`APBE-r0-b111c47083f055f1`, header family `APB`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 215,004 B (210.0 KiB) (2.56%) | 1,367 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 312,668 B (305.3 KiB) (3.73%) | 1 |
| **Unknown** | 7,860,936 B (7.50 MiB) (93.71%) | 1,162 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,530 |
| **Coverage %** | **6.29%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,533 / 2,530 (60.59%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,290 · 107,040 B (104.5 KiB)) · `compress.bios-lz77` (66 · 91,316 B (89.2 KiB)) · `compress.bios-huffman` (9 · 15,288 B (14.9 KiB)) · `audio.m4a-song-table` (1 · 1,168 B (1.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0055F2F8` | 660,072 B (644.6 KiB) | `2.794` bits/B | 0 |
| `0x0067C9FC` | 506,612 B (494.7 KiB) | `2.552` bits/B | 0 |
| `0x000B9CAC` | 426,840 B (416.8 KiB) | `7.819` bits/B | 0 |
| `0x00510BF0` | 304,144 B (297.0 KiB) | `3.015` bits/B | 0 |
| `0x002948BC` | 273,844 B (267.4 KiB) | `6.918` bits/B | 0 |

- **Download Asset Map:** [`APBE-r0-b111c47083f055f1.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/APBE-r0-b111c47083f055f1.asset-map.json.gz) (143,161 B (139.8 KiB))

```sh
gzip -dk APBE-r0-b111c47083f055f1.asset-map.json.gz && gbakit map verify rom.gba APBE-r0-b111c47083f055f1.asset-map.json
gbakit assets export rom.gba --asset-map APBE-r0-b111c47083f055f1.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `23` · Huffman `0x13`: `10` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `40` ROM pointer tables (`≥32` entries, `11` `≥200`) · `1` relative `u32` TOCs · `110` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03de20`, `0x03fec0`, `0x04005c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x040244`, `0x1b33e8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x08e618`, `0x09b734`, `0x0b88f8`, `0x176ec0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Final Fire Pro Wrestling - Yume no Dantai Unei!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFWJ-r0-19dc970c74f4da4d.html)** · **[Save Format Map](Final-Fire-Pro-Wrestling-Yume-no-Dantai-Unei-Save-map)**

- **Full Release Title:** Final Fire Pro Wrestling - Yume no Dantai Unei! (Japan)
- **Game Code / Family:** `AFWJ` / `AFW`
- **Release Key:** `AFWJ-r0-19dc970c74f4da4d`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AFWJ-r0-19dc970c74f4da4d-boot.png) ![Loaded](screenshots/AFWJ-r0-19dc970c74f4da4d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Final Fire Pro Wrestling - Yume no Dantai Unei! Save Map](Final-Fire-Pro-Wrestling-Yume-no-Dantai-Unei-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/final-fire-pro-wrestling-yume-no-dantai-unei/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `761` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH_V126`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 47,843 B (46.7 KiB) (0.29%) | 439 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 256 B (0.00%) | 1 |
| **Unknown** | 16,729,117 B (15.95 MiB) (99.71%) | 397 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 837 |
| **Coverage %** | **0.29%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 476 / 837 (56.87%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (436 · 46,112 B (45.0 KiB)) · `audio.m4a-song-table` (1 · 1,512 B (1.5 KiB)) · `gba.rom-header` (1 · 192 B) · `compress.bios-lz77` (1 · 27 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0084391C` | 8,111,588 B (7.74 MiB) | `0.035` bits/B | 2 |
| `0x00675F1C` | 647,616 B (632.4 KiB) | `5.323` bits/B | 0 |
| `0x00798D1C` | 641,480 B (626.4 KiB) | `5.621` bits/B | 0 |
| `0x00315BA4` | 541,344 B (528.7 KiB) | `6.402` bits/B | 0 |
| `0x001A0B0C` | 519,472 B (507.3 KiB) | `7.326` bits/B | 0 |

- **Download Asset Map:** [`AFWJ-r0-19dc970c74f4da4d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AFWJ-r0-19dc970c74f4da4d.asset-map.json.gz) (50,927 B (49.7 KiB))

```sh
gzip -dk AFWJ-r0-19dc970c74f4da4d.asset-map.json.gz && gbakit map verify rom.gba AFWJ-r0-19dc970c74f4da4d.asset-map.json
gbakit assets export rom.gba --asset-map AFWJ-r0-19dc970c74f4da4d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`3` ASCII strings · `200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `21` · LZ77 `0x11/12`: `46` · Huffman `0x13`: `13` · RLE `0x14/15`: `28`
- **Scene & Packaging Footprint:** `33` ROM pointer tables (`≥32` entries, `6` `≥200`) · `41` relative `u32` TOCs · `108` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x023cd8`, `0x023dac`, `0x023fe8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x06ba98`, `0x06ca38`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0feae4`, `0x100e0e`, `0x101684`, `0x1042ee`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

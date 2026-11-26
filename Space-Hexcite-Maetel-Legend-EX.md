# Space Hexcite - Maetel Legend EX

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AJSJ-r0-f32aedfb0669ac9e.html)** · **[Save Format Map](Space-Hexcite-Maetel-Legend-EX-Save-map)**

- **Full Release Title:** Space Hexcite - Maetel Legend EX (Japan)
- **Game Code / Family:** `AJSJ` / `AJS`
- **Release Key:** `AJSJ-r0-f32aedfb0669ac9e`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AJSJ-r0-f32aedfb0669ac9e-boot.png) ![Loaded](screenshots/AJSJ-r0-f32aedfb0669ac9e-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Space Hexcite - Maetel Legend EX Save Map](Space-Hexcite-Maetel-Legend-EX-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/space-hexcite-maetel-legend-ex/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `90` · RLE (`0x30`): `0` · Compressed Pointer Tables: `6` · SDK Save Tags: `SRAM_V111`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,040,817 B (1.95 MiB) (48.66%) | 207 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 186,780 B (182.4 KiB) (4.45%) | 1 |
| **Unknown** | 1,966,707 B (1.88 MiB) (46.89%) | 186 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 394 |
| **Coverage %** | **53.11%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 215 / 394 (54.57%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (80 · 1,966,529 B (1.88 MiB)) · `rom.multiboot` (1 · 65,984 B (64.4 KiB)) · `gfx.gba-palette` (124 · 7,808 B (7.6 KiB)) · `audio.m4a-song-table` (1 · 304 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002D2664` | 1,048,576 B (1.00 MiB) | `7.998` bits/B | 2 |
| `0x00033B28` | 592,064 B (578.2 KiB) | `3.687` bits/B | 0 |
| `0x000C4450` | 35,572 B (34.7 KiB) | `4.116` bits/B | 0 |
| `0x0002B31C` | 32,432 B (31.7 KiB) | `3.325` bits/B | 0 |
| `0x002BC1FC` | 23,968 B (23.4 KiB) | `7.107` bits/B | 0 |

- **Download Asset Map:** [`AJSJ-r0-f32aedfb0669ac9e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AJSJ-r0-f32aedfb0669ac9e.asset-map.json.gz) (22,521 B (22.0 KiB))

```sh
gzip -dk AJSJ-r0-f32aedfb0669ac9e.asset-map.json.gz && gbakit map verify rom.gba AJSJ-r0-f32aedfb0669ac9e.asset-map.json
gbakit assets export rom.gba --asset-map AJSJ-r0-f32aedfb0669ac9e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `1263` · Huffman `0x13`: `39` · RLE `0x14/15`: `29`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `1` `≥200`) · `0` relative `u32` TOCs · `117` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0009a8`, `0x0009e4`, `0x000ad0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000ae0`, `0x001380`, `0x0013e4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x01705e`, `0x0d32e0`, `0x15e2e4`, `0x168718`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

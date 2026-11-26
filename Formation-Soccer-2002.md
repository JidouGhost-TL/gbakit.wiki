# Formation Soccer 2002

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFMJ-r0-5dfa54d26c3845a4.html)** · **[Save Format Map](Formation-Soccer-2002-Save-map)**

- **Full Release Title:** Formation Soccer 2002 (Japan)
- **Game Code / Family:** `AFMJ` / `AFM`
- **Release Key:** `AFMJ-r0-5dfa54d26c3845a4`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AFMJ-r0-5dfa54d26c3845a4-boot.png) ![Loaded](screenshots/AFMJ-r0-5dfa54d26c3845a4-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Formation Soccer 2002 Save Map](Formation-Soccer-2002-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/formation-soccer-2002/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `234` · RLE (`0x30`): `0` · Compressed Pointer Tables: `25` · SDK Save Tags: `SRAM_V112`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 434,028 B (423.9 KiB) (10.35%) | 500 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,344,608 B (1.28 MiB) (32.06%) | 1 |
| **Unknown** | 2,415,668 B (2.30 MiB) (57.59%) | 449 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 950 |
| **Coverage %** | **42.41%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 545 / 950 (57.37%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (231 · 384,300 B (375.3 KiB)) · `gfx.gba-palette` (267 · 48,384 B (47.2 KiB)) · `audio.m4a-song-table` (1 · 1,152 B (1.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002515C8` | 249,468 B (243.6 KiB) | `6.255` bits/B | 0 |
| `0x00140834` | 227,036 B (221.7 KiB) | `3.931` bits/B | 0 |
| `0x0008B6C4` | 175,876 B (171.8 KiB) | `7.125` bits/B | 0 |
| `0x00066DD8` | 149,708 B (146.2 KiB) | `6.979` bits/B | 0 |
| `0x0001209C` | 120,168 B (117.4 KiB) | `6.845` bits/B | 0 |

- **Download Asset Map:** [`AFMJ-r0-5dfa54d26c3845a4.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AFMJ-r0-5dfa54d26c3845a4.asset-map.json.gz) (60,396 B (59.0 KiB))

```sh
gzip -dk AFMJ-r0-5dfa54d26c3845a4.asset-map.json.gz && gbakit map verify rom.gba AFMJ-r0-5dfa54d26c3845a4.asset-map.json
gbakit assets export rom.gba --asset-map AFMJ-r0-5dfa54d26c3845a4.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`3` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `12` · Huffman `0x13`: `7` · RLE `0x14/15`: `22`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `1` `≥200`) · `0` relative `u32` TOCs · `243` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04fdb0`, `0x09907c`, `0x0a69ee`, `0x20f14e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

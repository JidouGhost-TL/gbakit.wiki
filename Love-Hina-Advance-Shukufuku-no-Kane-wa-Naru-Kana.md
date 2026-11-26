# Love Hina Advance - Shukufuku no Kane wa Naru Kana

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALHJ-r0-462ea93e2fc8a6b1.html)** · **[Save Format Map](Love-Hina-Advance-Shukufuku-no-Kane-wa-Naru-Kana-Save-map)**

- **Full Release Title:** Love Hina Advance - Shukufuku no Kane wa Naru Kana (Japan)
- **Game Code / Family:** `ALHJ` / `ALH`
- **Release Key:** `ALHJ-r0-462ea93e2fc8a6b1`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ALHJ-r0-462ea93e2fc8a6b1-boot.png) ![Loaded](screenshots/ALHJ-r0-462ea93e2fc8a6b1-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Love Hina Advance - Shukufuku no Kane wa Naru Kana Save Map](Love-Hina-Advance-Shukufuku-no-Kane-wa-Naru-Kana-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/love-hina-advance-shukufuku-no-kane-wa-naru-kana/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1550` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V121`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 58,117 B (56.8 KiB) (0.69%) | 1,060 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 460,620 B (449.8 KiB) (5.49%) | 1 |
| **Unknown** | 7,869,871 B (7.51 MiB) (93.82%) | 1,044 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,105 |
| **Coverage %** | **6.18%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,098 / 2,105 (52.16%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,057 · 51,584 B (50.4 KiB)) · `audio.m4a-song-table` (1 · 3,232 B (3.2 KiB)) · `compress.bios-lz77` (1 · 3,109 B (3.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0002FD10` | 264,552 B (258.4 KiB) | `6.947` bits/B | 0 |
| `0x00080424` | 242,784 B (237.1 KiB) | `6.308` bits/B | 0 |
| `0x00560940` | 111,840 B (109.2 KiB) | `3.138` bits/B | 0 |
| `0x000DA070` | 93,848 B (91.6 KiB) | `6.690` bits/B | 0 |
| `0x000BB8A4` | 61,200 B (59.8 KiB) | `5.778` bits/B | 0 |

- **Download Asset Map:** [`ALHJ-r0-462ea93e2fc8a6b1.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ALHJ-r0-462ea93e2fc8a6b1.asset-map.json.gz) (137,312 B (134.1 KiB))

```sh
gzip -dk ALHJ-r0-462ea93e2fc8a6b1.asset-map.json.gz && gbakit map verify rom.gba ALHJ-r0-462ea93e2fc8a6b1.asset-map.json
gbakit assets export rom.gba --asset-map ALHJ-r0-462ea93e2fc8a6b1.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`2` ASCII strings · `41` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `66` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0602e4`, `0x06428a`, `0x065f68`, `0x06770a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

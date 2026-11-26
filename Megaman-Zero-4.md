# Megaman Zero 4

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B4ZE-r0-61c344754f25f8ec.html)** · **[Save Format Map](Megaman-Zero-4-Save-map)**

- **Full Release Title:** Megaman Zero 4 (USA)
- **Game Code / Family:** `B4ZE` / `B4Z`
- **Release Key:** `B4ZE-r0-61c344754f25f8ec`
- **Engine / SDK Community:** `comm-021`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/B4ZE-r0-61c344754f25f8ec-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Megaman Zero 4 Save Map](Megaman-Zero-4-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/megaman-zero-4/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `137` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 15,555,909 B (14.84 MiB) (92.72%) | 300 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 1,221,307 B (1.16 MiB) (7.28%) | 288 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 588 |
| **Coverage %** | **92.72%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 323 / 588 (54.93%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 15,493,272 B (14.78 MiB)) · `compress.bios-rle` (1 · 41,621 B (40.6 KiB)) · `gfx.gba-palette` (296 · 17,152 B (16.8 KiB)) · `audio.m4a-song-table` (1 · 3,672 B (3.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0003083C` | 63,628 B (62.1 KiB) | `6.302` bits/B | 0 |
| `0x00041328` | 51,400 B (50.2 KiB) | `6.459` bits/B | 0 |
| `0x00025F6C` | 43,184 B (42.2 KiB) | `6.578` bits/B | 0 |
| `0x000C408C` | 41,764 B (40.8 KiB) | `6.544` bits/B | 0 |
| `0x000D5A04` | 41,744 B (40.8 KiB) | `6.581` bits/B | 0 |

- **Download Asset Map:** [`B4ZE-r0-61c344754f25f8ec.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B4ZE-r0-61c344754f25f8ec.asset-map.json.gz) (37,599 B (36.7 KiB))

```sh
gzip -dk B4ZE-r0-61c344754f25f8ec.asset-map.json.gz && gbakit map verify rom.gba B4ZE-r0-61c344754f25f8ec.asset-map.json
gbakit assets export rom.gba --asset-map B4ZE-r0-61c344754f25f8ec.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) · custom 1-byte charmap (base 'A' = 0x25) (`140` ASCII strings · `11` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `7` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `123` ROM pointer tables (`≥32` entries, `11` `≥200`) · `12` relative `u32` TOCs · `258` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x16db7c`, `0x19779e`, `0x1977f2`, `0x2a3cd8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

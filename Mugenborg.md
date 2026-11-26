# Mugenborg

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AG6J-r0-d42a0dab0d2590b0.html)** · **[Save Format Map](Mugenborg-Save-map)**

- **Full Release Title:** Mugenborg (Japan)
- **Game Code / Family:** `AG6J` / `AG6`
- **Release Key:** `AG6J-r0-d42a0dab0d2590b0`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AG6J-r0-d42a0dab0d2590b0-boot.png) ![Loaded](screenshots/AG6J-r0-d42a0dab0d2590b0-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mugenborg Save Map](Mugenborg-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mugenborg/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V102`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 140,258 B (137.0 KiB) (1.67%) | 1,322 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,236 B (2.2 KiB) (0.03%) | 1 |
| **Unknown** | 8,246,114 B (7.86 MiB) (98.30%) | 1,297 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,620 |
| **Coverage %** | **1.70%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,376 / 2,620 (52.52%) | — |

- **Top Identified Formats:** `compress.bios-rle` (2 · 74,314 B (72.6 KiB)) · `gfx.gba-palette` (1,317 · 49,344 B (48.2 KiB)) · `compress.bios-huffman` (1 · 8,432 B (8.2 KiB)) · `audio.m4a-song-table` (1 · 7,976 B (7.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x005647FC` | 232,840 B (227.4 KiB) | `7.708` bits/B | 0 |
| `0x005D9B10` | 231,452 B (226.0 KiB) | `6.556` bits/B | 0 |
| `0x007CCC58` | 207,596 B (202.7 KiB) | `0.302` bits/B | 0 |
| `0x00221B3C` | 190,056 B (185.6 KiB) | `7.783` bits/B | 0 |
| `0x00131E38` | 180,276 B (176.1 KiB) | `6.973` bits/B | 0 |

- **Download Asset Map:** [`AG6J-r0-d42a0dab0d2590b0.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AG6J-r0-d42a0dab0d2590b0.asset-map.json.gz) (153,452 B (149.9 KiB))

```sh
gzip -dk AG6J-r0-d42a0dab0d2590b0.asset-map.json.gz && gbakit map verify rom.gba AG6J-r0-d42a0dab0d2590b0.asset-map.json
gbakit assets export rom.gba --asset-map AG6J-r0-d42a0dab0d2590b0.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `9` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `121` ROM pointer tables (`≥32` entries, `11` `≥200`) · `1` relative `u32` TOCs · `139` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x004b00`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x011778`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x162324`, `0x1c3e1c`, `0x1ccfb4`, `0x257540`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

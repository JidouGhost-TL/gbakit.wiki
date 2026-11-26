# Over the Hedge - Hammy Goes Nuts!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BH7E-r0-097774a246b85fde.html)** · **[Save Format Map](Over-the-Hedge-Hammy-Goes-Nuts-Save-map)**

- **Full Release Title:** Over the Hedge - Hammy Goes Nuts! (USA)
- **Game Code / Family:** `BH7E` / `BH7`
- **Release Key:** `BH7E-r0-097774a246b85fde`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BH7E-r0-097774a246b85fde-boot.png) ![Loaded](screenshots/BH7E-r0-097774a246b85fde-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Over the Hedge - Hammy Goes Nuts! Save Map](Over-the-Hedge-Hammy-Goes-Nuts-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/over-the-hedge-hammy-goes-nuts/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `16` · RLE (`0x30`): `4` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,537,360 B (1.47 MiB) (18.33%) | 1,606 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 6,851,248 B (6.53 MiB) (81.67%) | 1,250 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,856 |
| **Coverage %** | **18.33%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,723 / 2,856 (60.33%) | — |

- **Top Identified Formats:** `audio.gax-sample` (95 · 884,527 B (863.8 KiB)) · `compress.bios-lz77` (17 · 464,973 B (454.1 KiB)) · `gfx.gba-palette` (1,490 · 183,040 B (178.8 KiB)) · `compress.bios-rle` (2 · 4,348 B (4.2 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00768764` | 620,700 B (606.2 KiB) | `0.171` bits/B | 0 |
| `0x0070FF20` | 343,828 B (335.8 KiB) | `7.178` bits/B | 0 |
| `0x006C12A4` | 322,652 B (315.1 KiB) | `7.226` bits/B | 0 |
| `0x00454420` | 207,356 B (202.5 KiB) | `3.947` bits/B | 0 |
| `0x00361DDC` | 206,592 B (201.8 KiB) | `4.064` bits/B | 0 |

- **Download Asset Map:** [`BH7E-r0-097774a246b85fde.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BH7E-r0-097774a246b85fde.asset-map.json.gz) (163,690 B (159.9 KiB))

```sh
gzip -dk BH7E-r0-097774a246b85fde.asset-map.json.gz && gbakit map verify rom.gba BH7E-r0-097774a246b85fde.asset-map.json
gbakit assets export rom.gba --asset-map BH7E-r0-097774a246b85fde.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`687` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `4` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `20` ROM pointer tables (`≥32` entries, `2` `≥200`) · `62` relative `u32` TOCs · `298` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x006fe8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

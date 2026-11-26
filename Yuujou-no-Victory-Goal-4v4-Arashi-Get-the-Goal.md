# Yuujou no Victory Goal 4v4 Arashi - Get the Goal!!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A4VJ-r0-9ce8e50ac4bf4bf0.html)** · **[Save Format Map](Yuujou-no-Victory-Goal-4v4-Arashi-Get-the-Goal-Save-map)**

- **Full Release Title:** Yuujou no Victory Goal 4v4 Arashi - Get the Goal!! (Japan)
- **Game Code / Family:** `A4VJ` / `A4V`
- **Release Key:** `A4VJ-r0-9ce8e50ac4bf4bf0`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A4VJ-r0-9ce8e50ac4bf4bf0-boot.png) ![Loaded](screenshots/A4VJ-r0-9ce8e50ac4bf4bf0-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Yuujou no Victory Goal 4v4 Arashi - Get the Goal!! Save Map](Yuujou-no-Victory-Goal-4v4-Arashi-Get-the-Goal-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/yuujou-no-victory-goal-4v4-arashi-get-the-goal/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `28` · RLE (`0x30`): `71` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V102`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 714,598 B (697.8 KiB) (8.52%) | 1,437 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,785,224 B (3.61 MiB) (45.12%) | 1 |
| **Unknown** | 3,888,786 B (3.71 MiB) (46.36%) | 1,372 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,810 |
| **Coverage %** | **53.64%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,576 / 2,810 (56.09%) | — |

- **Top Identified Formats:** `compress.bios-huffman` (33 · 238,692 B (233.1 KiB)) · `compress.bios-rle` (71 · 214,018 B (209.0 KiB)) · `gfx.gba-palette` (1,303 · 157,856 B (154.2 KiB)) · `compress.bios-lz77` (28 · 102,696 B (100.3 KiB)) · `audio.m4a-song-table` (1 · 1,144 B (1.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003655BB` | 299,765 B (292.7 KiB) | `4.688` bits/B | 0 |
| `0x0006DD10` | 190,640 B (186.2 KiB) | `5.729` bits/B | 1 |
| `0x0040EBC8` | 173,144 B (169.1 KiB) | `7.285` bits/B | 0 |
| `0x0032C1A0` | 162,536 B (158.7 KiB) | `5.431` bits/B | 1 |
| `0x0043E348` | 121,836 B (119.0 KiB) | `6.907` bits/B | 0 |

- **Download Asset Map:** [`A4VJ-r0-9ce8e50ac4bf4bf0.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A4VJ-r0-9ce8e50ac4bf4bf0.asset-map.json.gz) (160,718 B (157.0 KiB))

```sh
gzip -dk A4VJ-r0-9ce8e50ac4bf4bf0.asset-map.json.gz && gbakit map verify rom.gba A4VJ-r0-9ce8e50ac4bf4bf0.asset-map.json
gbakit assets export rom.gba --asset-map A4VJ-r0-9ce8e50ac4bf4bf0.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`10` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `1` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `146` ROM pointer tables (`≥32` entries, `3` `≥200`) · `6` relative `u32` TOCs · `177` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00468c`, `0x00f524`, `0x00f588` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00f5d0`, `0x00f95c`, `0x01b3f0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

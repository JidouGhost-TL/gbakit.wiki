# Hikaru no Go 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AKEJ-r0-33f2160de8880d2f.html)** · **[Save Format Map](Hikaru-no-Go-2-Save-map)**

- **Full Release Title:** Hikaru no Go 2 (Japan)
- **Game Code / Family:** `AKEJ` / `AKE`
- **Release Key:** `AKEJ-r0-33f2160de8880d2f`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AKEJ-r0-33f2160de8880d2f-boot.png) ![Loaded](screenshots/AKEJ-r0-33f2160de8880d2f-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hikaru no Go 2 Save Map](Hikaru-no-Go-2-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hikaru-no-go-2/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V102`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,443,899 B (2.33 MiB) (14.57%) | 1,673 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 310,136 B (302.9 KiB) (1.85%) | 1 |
| **Unknown** | 14,023,181 B (13.37 MiB) (83.58%) | 1,609 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,283 |
| **Coverage %** | **16.42%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,589 / 3,283 (48.40%) | — |

- **Top Identified Formats:** `audio.konami-sample` (161 · 2,297,915 B (2.19 MiB)) · `gfx.gba-palette` (1,511 · 145,792 B (142.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00300A82` | 3,671,002 B (3.50 MiB) | `5.685` bits/B | 0 |
| `0x00B001A0` | 772,908 B (754.8 KiB) | `5.419` bits/B | 0 |
| `0x00A00020` | 458,788 B (448.0 KiB) | `7.025` bits/B | 0 |
| `0x009300F4` | 334,904 B (327.1 KiB) | `4.572` bits/B | 0 |
| `0x00D31E00` | 332,780 B (325.0 KiB) | `2.840` bits/B | 0 |

- **Download Asset Map:** [`AKEJ-r0-33f2160de8880d2f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AKEJ-r0-33f2160de8880d2f.asset-map.json.gz) (190,768 B (186.3 KiB))

```sh
gzip -dk AKEJ-r0-33f2160de8880d2f.asset-map.json.gz && gbakit map verify rom.gba AKEJ-r0-33f2160de8880d2f.asset-map.json
gbakit assets export rom.gba --asset-map AKEJ-r0-33f2160de8880d2f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`30` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `18` ROM pointer tables (`≥32` entries, `3` `≥200`) · `105` relative `u32` TOCs · `250` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x96b04` · `0x97594`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2a9158`, `0x2bf6f8`, `0x2c99b8`, `0x2d8c96`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

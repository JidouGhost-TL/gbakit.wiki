# Hikaru no Go

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AHKJ-r0-c33ac8640a066ac8.html)** · **[Save Format Map](Hikaru-no-Go-Save-map)**

- **Full Release Title:** Hikaru no Go (Japan)
- **Game Code / Family:** `AHKJ` / `AHK`
- **Release Key:** `AHKJ-r0-c33ac8640a066ac8`
- **Engine / SDK Community:** `comm-007`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AHKJ-r0-c33ac8640a066ac8-boot.png) ![Loaded](screenshots/AHKJ-r0-c33ac8640a066ac8-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hikaru no Go Save Map](Hikaru-no-Go-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hikaru-no-go/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V102`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AHKJ` (`AHKJ-r1-cc0f3733fb8f4681`, header family `AHK`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 764,303 B (746.4 KiB) (9.11%) | 1,633 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 513,944 B (501.9 KiB) (6.13%) | 1 |
| **Unknown** | 7,110,361 B (6.78 MiB) (84.76%) | 1,584 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,218 |
| **Coverage %** | **15.24%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,614 / 3,218 (50.16%) | — |

- **Top Identified Formats:** `audio.konami-sample` (60 · 586,607 B (572.9 KiB)) · `gfx.gba-palette` (1,572 · 177,504 B (173.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0057A350` | 2,085,928 B (1.99 MiB) | `5.479` bits/B | 0 |
| `0x004CD6B4` | 707,228 B (690.7 KiB) | `7.467` bits/B | 0 |
| `0x00373A14` | 605,756 B (591.6 KiB) | `6.154` bits/B | 0 |
| `0x00407890` | 430,004 B (419.9 KiB) | `4.124` bits/B | 0 |
| `0x00494208` | 183,620 B (179.3 KiB) | `2.565` bits/B | 0 |

- **Download Asset Map:** [`AHKJ-r1-cc0f3733fb8f4681.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AHKJ-r1-cc0f3733fb8f4681.asset-map.json.gz) (177,706 B (173.5 KiB))

```sh
gzip -dk AHKJ-r1-cc0f3733fb8f4681.asset-map.json.gz && gbakit map verify rom.gba AHKJ-r1-cc0f3733fb8f4681.asset-map.json
gbakit assets export rom.gba --asset-map AHKJ-r1-cc0f3733fb8f4681.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`7` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `15` ROM pointer tables (`≥32` entries, `4` `≥200`) · `27` relative `u32` TOCs · `337` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x13bd24` · `0x13c7b4`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x202464`, `0x232f7e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

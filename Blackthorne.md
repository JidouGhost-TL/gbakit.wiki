# Blackthorne

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AQXE-r0-2699ea8f2848dc41.html)** · **[Save Format Map](Blackthorne-Save-map)**

- **Full Release Title:** Blackthorne (USA)
- **Game Code / Family:** `AQXE` / `AQX`
- **Release Key:** `AQXE-r0-2699ea8f2848dc41`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AQXE-r0-2699ea8f2848dc41-boot.png) ![Loaded](screenshots/AQXE-r0-2699ea8f2848dc41-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Blackthorne Save Map](Blackthorne-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/blackthorne/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 53,152 B (51.9 KiB) (1.27%) | 231 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 100,048 B (97.7 KiB) (2.39%) | 1 |
| **Unknown** | 4,041,104 B (3.85 MiB) (96.35%) | 229 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 461 |
| **Coverage %** | **3.65%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 236 / 461 (51.19%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (230 · 52,960 B (51.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001A4224` | 1,438,348 B (1.37 MiB) | `6.951` bits/B | 0 |
| `0x0038A8A0` | 381,072 B (372.1 KiB) | `6.730` bits/B | 0 |
| `0x00044D10` | 176,616 B (172.5 KiB) | `2.671` bits/B | 0 |
| `0x00325244` | 127,712 B (124.7 KiB) | `4.262` bits/B | 0 |
| `0x003621A0` | 107,024 B (104.5 KiB) | `5.113` bits/B | 0 |

- **Download Asset Map:** [`AQXE-r0-2699ea8f2848dc41.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AQXE-r0-2699ea8f2848dc41.asset-map.json.gz) (30,883 B (30.2 KiB))

```sh
gzip -dk AQXE-r0-2699ea8f2848dc41.asset-map.json.gz && gbakit map verify rom.gba AQXE-r0-2699ea8f2848dc41.asset-map.json
gbakit assets export rom.gba --asset-map AQXE-r0-2699ea8f2848dc41.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`4` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `1` `≥200`) · `2` relative `u32` TOCs · `382` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x44600`

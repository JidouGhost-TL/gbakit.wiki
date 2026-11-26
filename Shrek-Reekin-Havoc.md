# Shrek - Reekin' Havoc

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AOIE-r0-55158d0a74d6ec54.html)** · **[Save Format Map](Shrek-Reekin-Havoc-Save-map)**

- **Full Release Title:** Shrek - Reekin' Havoc (USA) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `AOIE` / `AOI`
- **Release Key:** `AOIE-r0-55158d0a74d6ec54`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AOIE-r0-55158d0a74d6ec54-boot.png) ![Loaded](screenshots/AOIE-r0-55158d0a74d6ec54-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shrek - Reekin' Havoc Save Map](Shrek-Reekin-Havoc-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shrek-reekin-havoc/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 857,655 B (837.6 KiB) (10.22%) | 2,122 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,788,260 B (1.71 MiB) (21.32%) | 1 |
| **Unknown** | 5,742,693 B (5.48 MiB) (68.46%) | 1,629 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,752 |
| **Coverage %** | **31.54%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,157 / 3,752 (57.49%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,421 · 715,959 B (699.2 KiB)) · `gfx.gba-palette` (699 · 139,968 B (136.7 KiB)) · `audio.m4a-song-table` (1 · 1,536 B (1.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002B20B8` | 3,773,924 B (3.60 MiB) | `7.010` bits/B | 8 |
| `0x001969A2` | 1,159,446 B (1.11 MiB) | `6.618` bits/B | 0 |
| `0x00014DB4` | 45,788 B (44.7 KiB) | `6.513` bits/B | 0 |
| `0x00104120` | 35,808 B (35.0 KiB) | `4.932` bits/B | 0 |
| `0x0004672C` | 26,776 B (26.1 KiB) | `6.376` bits/B | 0 |

- **Download Asset Map:** [`AOIE-r0-55158d0a74d6ec54.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AOIE-r0-55158d0a74d6ec54.asset-map.json.gz) (171,336 B (167.3 KiB))

```sh
gzip -dk AOIE-r0-55158d0a74d6ec54.asset-map.json.gz && gbakit map verify rom.gba AOIE-r0-55158d0a74d6ec54.asset-map.json
gbakit assets export rom.gba --asset-map AOIE-r0-55158d0a74d6ec54.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`9` ASCII strings · `3` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `36` · LZ77 `0x11/12`: `27` · Huffman `0x13`: `9` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `23` ROM pointer tables (`≥32` entries, `3` `≥200`) · `1` relative `u32` TOCs · `201` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x86194`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000844`, `0x000874`, `0x000adc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000bf0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a66d0`, `0x0bedf6`, `0x1e3e88`, `0x2c0c10`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

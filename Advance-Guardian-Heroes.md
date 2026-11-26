# Advance Guardian Heroes

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BGCE-r0-9b34f8aa61f9b306.html)** · **[Save Format Map](Advance-Guardian-Heroes-Save-map)**

- **Full Release Title:** Advance Guardian Heroes (USA)
- **Game Code / Family:** `BGCE` / `BGC`
- **Release Key:** `BGCE-r0-9b34f8aa61f9b306`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BGCE-r0-9b34f8aa61f9b306-boot.png) ![Loaded](screenshots/BGCE-r0-9b34f8aa61f9b306-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Advance Guardian Heroes Save Map](Advance-Guardian-Heroes-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/advance-guardian-heroes/advance-guardian-heroes.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/advance-guardian-heroes/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `177` · RLE (`0x30`): `0` · Compressed Pointer Tables: `8` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,516,932 B (1.45 MiB) (18.08%) | 951 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 233,788 B (228.3 KiB) (2.79%) | 1 |
| **Unknown** | 6,637,888 B (6.33 MiB) (79.13%) | 741 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,693 |
| **Coverage %** | **20.87%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 990 / 1,693 (58.48%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (185 · 1,413,767 B (1.35 MiB)) · `gfx.gba-palette` (763 · 94,016 B (91.8 KiB)) · `compress.bios-rle` (1 · 5,597 B (5.5 KiB)) · `audio.m4a-song-table` (1 · 3,360 B (3.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00501924` | 502,048 B (490.3 KiB) | `7.356` bits/B | 0 |
| `0x006490C4` | 462,740 B (451.9 KiB) | `6.213` bits/B | 0 |
| `0x004915F0` | 376,756 B (367.9 KiB) | `7.031` bits/B | 0 |
| `0x001B2038` | 251,312 B (245.4 KiB) | `4.503` bits/B | 0 |
| `0x00790330` | 224,148 B (218.9 KiB) | `3.820` bits/B | 0 |

- **Download Asset Map:** [`BGCE-r0-9b34f8aa61f9b306.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BGCE-r0-9b34f8aa61f9b306.asset-map.json.gz) (100,068 B (97.7 KiB))

```sh
gzip -dk BGCE-r0-9b34f8aa61f9b306.asset-map.json.gz && gbakit map verify rom.gba BGCE-r0-9b34f8aa61f9b306.asset-map.json
gbakit assets export rom.gba --asset-map BGCE-r0-9b34f8aa61f9b306.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x42) (`4` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `28` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `40` ROM pointer tables (`≥32` entries, `3` `≥200`) · `14` relative `u32` TOCs · `226` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0d99cc`, `0x0d9ae8`, `0x0d9bd0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0d9af0`, `0x0d9d00`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3a39c0`, `0x3e82e0`, `0x480d08`, `0x480d0a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

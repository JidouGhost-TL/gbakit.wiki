# Yu-Gi-Oh! - Reshef of Destruction

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AY8E-r0-b64014de39862621.html)** · **[Save Format Map](Yu-Gi-Oh-Reshef-of-Destruction-Save-map)**

- **Full Release Title:** Yu-Gi-Oh! - Reshef of Destruction (USA)
- **Game Code / Family:** `AY8E` / `AY8`
- **Release Key:** `AY8E-r0-b64014de39862621`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AY8E-r0-b64014de39862621-boot.png) ![Loaded](screenshots/AY8E-r0-b64014de39862621-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Yu-Gi-Oh! - Reshef of Destruction Save Map](Yu-Gi-Oh-Reshef-of-Destruction-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/yu-gi-oh-reshef-of-destruction/yu-gi-oh-reshef-of-destruction.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/yu-gi-oh-reshef-of-destruction/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `7` · **Caller Chains:** `3` · **Python-Verified Checksums:** `2`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `848` · RLE (`0x30`): `0` · Compressed Pointer Tables: `6` · SDK Save Tags: `SRAM_F_V102`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 5,865,058 B (5.59 MiB) (34.96%) | 2,377 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 256 B (0.00%) | 1 |
| **Unknown** | 10,911,902 B (10.41 MiB) (65.04%) | 1,291 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,669 |
| **Coverage %** | **34.96%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,400 / 3,669 (65.41%) | — |

- **Top Identified Formats:** `compress.bios-huffman` (816 · 3,391,824 B (3.23 MiB)) · `compress.bios-lz77` (81 · 2,152,234 B (2.05 MiB)) · `gfx.gba-palette` (1,478 · 315,136 B (307.8 KiB)) · `audio.m4a-song-table` (1 · 5,672 B (5.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00AFD40C` | 5,253,876 B (5.01 MiB) | `7.201` bits/B | 8 |
| `0x0093A5D8` | 1,841,164 B (1.76 MiB) | `6.623` bits/B | 0 |
| `0x0057A200` | 535,060 B (522.5 KiB) | `1.730` bits/B | 0 |
| `0x00222714` | 477,424 B (466.2 KiB) | `1.464` bits/B | 0 |
| `0x004E3834` | 370,160 B (361.5 KiB) | `1.855` bits/B | 0 |

- **Download Asset Map:** [`AY8E-r0-b64014de39862621.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AY8E-r0-b64014de39862621.asset-map.json.gz) (212,916 B (207.9 KiB))

```sh
gzip -dk AY8E-r0-b64014de39862621.asset-map.json.gz && gbakit map verify rom.gba AY8E-r0-b64014de39862621.asset-map.json
gbakit assets export rom.gba --asset-map AY8E-r0-b64014de39862621.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`30,948` ASCII strings · `194` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `2` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `82` ROM pointer tables (`≥32` entries, `16` `≥200`) · `31` relative `u32` TOCs · `331` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter a password`, `password`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x030c50`, `0x030cd8`, `0x032748` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x030c58`, `0x030cfc`, `0x032844`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x075ab2`, `0x085132`, `0x0e3594`, `0x2dec02`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

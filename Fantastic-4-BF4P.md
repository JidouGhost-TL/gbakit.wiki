# Fantastic 4

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BF4P-r0-b6ec89a0c9b2bf83.html)** · **[Save Format Map](Fantastic-4-BF4P-Save-map)**

- **Full Release Title:** Fantastic 4 (Europe)
- **Game Code / Family:** `BF4P` / `BF4`
- **Release Key:** `BF4P-r0-b6ec89a0c9b2bf83`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Fantastic 4 Save Map](Fantastic-4-BF4P-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/fantastic-4-bf4p/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **DirectSound WaveData PCM:** `9` samples (`1` looped, `288.3 KB` PCM)

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BF4E` (`BF4E-r0-25fc394e58eb4ae1`, header family `BF4`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 93,376 B (91.2 KiB) (0.56%) | 843 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 51,212 B (50.0 KiB) (0.31%) | 1 |
| **Unknown** | 16,632,628 B (15.86 MiB) (99.14%) | 831 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 1,675 |
| **Coverage %** | **0.86%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 857 / 1,675 (51.16%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (842 · 93,184 B (91.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00D475E0` | 758,496 B (740.7 KiB) | `5.941` bits/B | 0 |
| `0x00EBE610` | 730,596 B (713.5 KiB) | `5.989` bits/B | 0 |
| `0x00321240` | 340,504 B (332.5 KiB) | `4.640` bits/B | 0 |
| `0x00E6D4F0` | 332,032 B (324.2 KiB) | `6.083` bits/B | 0 |
| `0x00CD1A10` | 326,596 B (318.9 KiB) | `6.514` bits/B | 0 |

- **Download Asset Map:** [`BF4E-r0-25fc394e58eb4ae1.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BF4E-r0-25fc394e58eb4ae1.asset-map.json.gz) (103,093 B (100.7 KiB))

```sh
gzip -dk BF4E-r0-25fc394e58eb4ae1.asset-map.json.gz && gbakit map verify rom.gba BF4E-r0-25fc394e58eb4ae1.asset-map.json
gbakit assets export rom.gba --asset-map BF4E-r0-25fc394e58eb4ae1.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`224` ASCII strings · `20` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `19` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `11` · RLE `0x14/15`: `29`
- **Scene & Packaging Footprint:** `18` ROM pointer tables (`≥32` entries, `0` `≥200`) · `269` relative `u32` TOCs · `187` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x067120`, `0x067a40`, `0x067a50` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x06788c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x093a62`, `0x0b46e4`, `0x0c0dde`, `0x141be4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

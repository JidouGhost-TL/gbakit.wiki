# Yu-Gi-Oh! Double Pack

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BY2E-r0-b86546b5c52316d9.html)** · **[Save Format Map](Yu-Gi-Oh-Double-Pack-Save-map)**

- **Full Release Title:** Yu-Gi-Oh! Double Pack (USA)
- **Game Code / Family:** `BY2E` / `BY2`
- **Release Key:** `BY2E-r0-b86546b5c52316d9`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BY2E-r0-b86546b5c52316d9-boot.png) ![Loaded](screenshots/BY2E-r0-b86546b5c52316d9-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Yu-Gi-Oh! Double Pack Save Map](Yu-Gi-Oh-Double-Pack-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/yu-gi-oh-double-pack/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1634` · RLE (`0x30`): `0` · Compressed Pointer Tables: `8` · SDK Save Tags: `SRAM_F_V102`, `SRAM_F_V102`, `SRAM_F_V102`, `SRAM_V112`, `SRAM_F_V102`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 27,178,905 B (25.92 MiB) (81.00%) | 2,503 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 6,375,527 B (6.08 MiB) (19.00%) | 1,566 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 4,069 |
| **Coverage %** | **81.00%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,538 / 4,069 (62.37%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 21,366,204 B (20.38 MiB)) · `compress.bios-huffman` (815 · 3,391,504 B (3.23 MiB)) · `compress.bios-lz77` (86 · 2,163,525 B (2.06 MiB)) · `gfx.gba-palette` (1,599 · 251,808 B (245.9 KiB)) · `audio.m4a-song-table` (1 · 5,672 B (5.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x009BD860` | 1,969,080 B (1.88 MiB) | `6.759` bits/B | 1 |
| `0x0057FD24` | 365,820 B (357.2 KiB) | `1.821` bits/B | 0 |
| `0x006392F8` | 345,064 B (337.0 KiB) | `1.698` bits/B | 0 |
| `0x0020C828` | 333,800 B (326.0 KiB) | `1.752` bits/B | 0 |
| `0x002BEB18` | 324,072 B (316.5 KiB) | `1.664` bits/B | 0 |

- **Download Asset Map:** [`BY2E-r0-b86546b5c52316d9.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BY2E-r0-b86546b5c52316d9.asset-map.json.gz) (255,119 B (249.1 KiB))

```sh
gzip -dk BY2E-r0-b86546b5c52316d9.asset-map.json.gz && gbakit map verify rom.gba BY2E-r0-b86546b5c52316d9.asset-map.json
gbakit assets export rom.gba --asset-map BY2E-r0-b86546b5c52316d9.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`55,834` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `3` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `154` ROM pointer tables (`≥32` entries, `35` `≥200`) · `66` relative `u32` TOCs · `380` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter a password`, `password`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0c0908`, `0x0c0990`, `0x0c240c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0c0910`, `0x0c09b4`, `0x0c250c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1064ba`, `0x1135ba`, `0x17fa84`, `0x37b0f2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

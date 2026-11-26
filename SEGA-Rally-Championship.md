# SEGA Rally Championship

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AYLE-r0-f1f5c54f4a6c5092.html)** · **[Save Format Map](SEGA-Rally-Championship-Save-map)**

- **Full Release Title:** SEGA Rally Championship (USA)
- **Game Code / Family:** `AYLE` / `AYL`
- **Release Key:** `AYLE-r0-f1f5c54f4a6c5092`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[SEGA Rally Championship Save Map](SEGA-Rally-Championship-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sega-rally-championship/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 538,448 B (525.8 KiB) (6.42%) | 2,013 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 686,530 B (670.4 KiB) (8.18%) | 1 |
| **Unknown** | 7,163,630 B (6.83 MiB) (85.40%) | 1,895 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,909 |
| **Coverage %** | **14.60%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,060 / 3,909 (52.70%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,011 · 537,152 B (524.6 KiB)) · `audio.m4a-song-table` (1 · 1,104 B (1.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00555CE0` | 968,564 B (945.9 KiB) | `3.310` bits/B | 0 |
| `0x0014CE44` | 736,212 B (719.0 KiB) | `7.305` bits/B | 0 |
| `0x00108FD4` | 222,988 B (217.8 KiB) | `7.379` bits/B | 0 |
| `0x00660020` | 172,324 B (168.3 KiB) | `3.148` bits/B | 0 |
| `0x00213D50` | 133,676 B (130.5 KiB) | `7.391` bits/B | 0 |

- **Download Asset Map:** [`AYLE-r0-f1f5c54f4a6c5092.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AYLE-r0-f1f5c54f4a6c5092.asset-map.json.gz) (233,474 B (228.0 KiB))

```sh
gzip -dk AYLE-r0-f1f5c54f4a6c5092.asset-map.json.gz && gbakit map verify rom.gba AYLE-r0-f1f5c54f4a6c5092.asset-map.json
gbakit assets export rom.gba --asset-map AYLE-r0-f1f5c54f4a6c5092.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`17` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `12` · RLE `0x14/15`: `28`
- **Scene & Packaging Footprint:** `30` ROM pointer tables (`≥32` entries, `14` `≥200`) · `150` relative `u32` TOCs · `440` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x004b30`, `0x004bac`, `0x004bd8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x004f34`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b3718`, `0x12ee64`, `0x1448f8`, `0x163c38`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

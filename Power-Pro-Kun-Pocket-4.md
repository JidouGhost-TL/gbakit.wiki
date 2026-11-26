# Power Pro Kun Pocket 4

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AP4J-r0-97f00aac3b27e150.html)** · **[Save Format Map](Power-Pro-Kun-Pocket-4-Save-map)**

- **Full Release Title:** Power Pro Kun Pocket 4 (Japan)
- **Game Code / Family:** `AP4J` / `AP4`
- **Release Key:** `AP4J-r0-97f00aac3b27e150`
- **Engine / SDK Community:** `comm-030`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AP4J-r0-97f00aac3b27e150-boot.png) ![Loaded](screenshots/AP4J-r0-97f00aac3b27e150-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Power Pro Kun Pocket 4 Save Map](Power-Pro-Kun-Pocket-4-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/power-pro-kun-pocket-4/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AP4J` (`AP4J-r1-1f1746ecc664e6c5`, header family `AP4`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 176,070 B (171.9 KiB) (2.10%) | 1,615 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 15,888 B (15.5 KiB) (0.19%) | 1 |
| **Unknown** | 8,196,650 B (7.82 MiB) (97.71%) | 1,402 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,018 |
| **Coverage %** | **2.29%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,671 / 3,018 (55.37%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,613 · 141,856 B (138.5 KiB)) · `compress.bios-huffman` (1 · 34,022 B (33.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x005D5B48` | 2,254,504 B (2.15 MiB) | `6.915` bits/B | 0 |
| `0x00252F44` | 462,072 B (451.2 KiB) | `6.568` bits/B | 0 |
| `0x003DA64C` | 449,532 B (439.0 KiB) | `4.380` bits/B | 0 |
| `0x002C3C5C` | 281,404 B (274.8 KiB) | `6.266` bits/B | 0 |
| `0x002264FC` | 164,632 B (160.8 KiB) | `5.991` bits/B | 1 |

- **Download Asset Map:** [`AP4J-r1-1f1746ecc664e6c5.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AP4J-r1-1f1746ecc664e6c5.asset-map.json.gz) (174,273 B (170.2 KiB))

```sh
gzip -dk AP4J-r1-1f1746ecc664e6c5.asset-map.json.gz && gbakit map verify rom.gba AP4J-r1-1f1746ecc664e6c5.asset-map.json
gbakit assets export rom.gba --asset-map AP4J-r1-1f1746ecc664e6c5.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`39` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `0` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `160` ROM pointer tables (`≥32` entries, `14` `≥200`) · `3` relative `u32` TOCs · `474` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x004e08`, `0x004e2c`, `0x004e8c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x005304`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x75c2bc`, `0x7865b6`, `0x7868dc`, `0x7f1d8c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

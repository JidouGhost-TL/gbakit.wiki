# Kisekko Gurumii - Chesty to Nuigurumi-tachi no Mahou no Bouken

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2VJ-r0-aae0c872d22130e5.html)** · **[Save Format Map](Kisekko-Gurumii-Chesty-to-Nuigurumi-tachi-no-Mahou-no-Bouken-Save-map)**

- **Full Release Title:** Kisekko Gurumii - Chesty to Nuigurumi-tachi no Mahou no Bouken (Japan)
- **Game Code / Family:** `A2VJ` / `A2V`
- **Release Key:** `A2VJ-r0-aae0c872d22130e5`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/A2VJ-r0-aae0c872d22130e5-boot.png) ![Loaded](screenshots/A2VJ-r0-aae0c872d22130e5-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kisekko Gurumii - Chesty to Nuigurumi-tachi no Mahou no Bouken Save Map](Kisekko-Gurumii-Chesty-to-Nuigurumi-tachi-no-Mahou-no-Bouken-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kisekko-gurumii-chesty-to-nuigurumi-tachi-no-mahou-no-bouken/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 159,261 B (155.5 KiB) (1.90%) | 1,370 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 394,528 B (385.3 KiB) (4.70%) | 1 |
| **Unknown** | 7,834,819 B (7.47 MiB) (93.40%) | 1,314 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,685 |
| **Coverage %** | **6.60%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,416 / 2,685 (52.74%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,365 · 157,920 B (154.2 KiB)) · `audio.m4a-song-table` (1 · 816 B) · `compress.bios-rle` (3 · 333 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0021F1CC` | 5,769,492 B (5.50 MiB) | `4.475` bits/B | 0 |
| `0x00060620` | 455,640 B (445.0 KiB) | `7.021` bits/B | 0 |
| `0x000CFA18` | 436,940 B (426.7 KiB) | `5.340` bits/B | 0 |
| `0x0013A504` | 341,836 B (333.8 KiB) | `5.077` bits/B | 0 |
| `0x00190328` | 142,500 B (139.2 KiB) | `7.292` bits/B | 0 |

- **Download Asset Map:** [`A2VJ-r0-aae0c872d22130e5.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A2VJ-r0-aae0c872d22130e5.asset-map.json.gz) (131,819 B (128.7 KiB))

```sh
gzip -dk A2VJ-r0-aae0c872d22130e5.asset-map.json.gz && gbakit map verify rom.gba A2VJ-r0-aae0c872d22130e5.asset-map.json
gbakit assets export rom.gba --asset-map A2VJ-r0-aae0c872d22130e5.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`7` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `2` · RLE `0x14/15`: `22`
- **Scene & Packaging Footprint:** `19` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `283` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0004a0`, `0x000538`, `0x000564` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0008c8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0d3a6e`, `0x0e316e`, `0x111a16`, `0x3b2fda`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

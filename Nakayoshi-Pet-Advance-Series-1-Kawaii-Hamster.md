# Nakayoshi Pet Advance Series 1 - Kawaii Hamster

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AH7J-r0-fc54e999abd3a0bb.html)** · **[Save Format Map](Nakayoshi-Pet-Advance-Series-1-Kawaii-Hamster-Save-map)**

- **Full Release Title:** Nakayoshi Pet Advance Series 1 - Kawaii Hamster (Japan)
- **Game Code / Family:** `AH7J` / `AH7`
- **Release Key:** `AH7J-r0-fc54e999abd3a0bb`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AH7J-r0-fc54e999abd3a0bb-boot.png) ![Loaded](screenshots/AH7J-r0-fc54e999abd3a0bb-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Nakayoshi Pet Advance Series 1 - Kawaii Hamster Save Map](Nakayoshi-Pet-Advance-Series-1-Kawaii-Hamster-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/nakayoshi-pet-advance-series-1-kawaii-hamster/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `34` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`, `SRAM_V112`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 243,955 B (238.2 KiB) (5.82%) | 568 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 380,564 B (371.6 KiB) (9.07%) | 1 |
| **Unknown** | 3,569,785 B (3.40 MiB) (85.11%) | 538 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,107 |
| **Coverage %** | **14.89%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 587 / 1,107 (53.03%) | — |

- **Top Identified Formats:** `compress.bios-rle` (38 · 171,308 B (167.3 KiB)) · `gfx.gba-palette` (525 · 71,520 B (69.8 KiB)) · `studio.is-asc03` (3 · 679 B) · `audio.m4a-song-table` (1 · 256 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001E48FC` | 840,908 B (821.2 KiB) | `1.219` bits/B | 0 |
| `0x00050320` | 396,016 B (386.7 KiB) | `7.336` bits/B | 0 |
| `0x00140020` | 135,124 B (132.0 KiB) | `4.185` bits/B | 0 |
| `0x00022A4C` | 119,208 B (116.4 KiB) | `7.123` bits/B | 1 |
| `0x00313732` | 83,114 B (81.2 KiB) | `6.222` bits/B | 0 |

- **Download Asset Map:** [`AH7J-r0-fc54e999abd3a0bb.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AH7J-r0-fc54e999abd3a0bb.asset-map.json.gz) (65,776 B (64.2 KiB))

```sh
gzip -dk AH7J-r0-fc54e999abd3a0bb.asset-map.json.gz && gbakit map verify rom.gba AH7J-r0-fc54e999abd3a0bb.asset-map.json
gbakit assets export rom.gba --asset-map AH7J-r0-fc54e999abd3a0bb.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `2` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `31` ROM pointer tables (`≥32` entries, `3` `≥200`) · `1` relative `u32` TOCs · `329` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0022b4`, `0x002318`, `0x002340` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002654`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x097d32`, `0x09b420`, `0x0a486e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

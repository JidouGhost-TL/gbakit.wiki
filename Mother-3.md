# Mother 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3UJ-r0-d0f76a5a75454793.html)** · **[Save Format Map](Mother-3-Save-map)**

- **Full Release Title:** Mother 3 (Japan)
- **Game Code / Family:** `A3UJ` / `A3U`
- **Release Key:** `A3UJ-r0-d0f76a5a75454793`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/A3UJ-r0-d0f76a5a75454793-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mother 3 Save Map](Mother-3-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mother-3/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `17` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `5122` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH512_V131`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 32,495,770 B (30.99 MiB) (96.84%) | 340 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 1,058,662 B (1.01 MiB) (3.16%) | 324 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 664 |
| **Coverage %** | **96.84%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 354 / 664 (53.31%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 32,355,304 B (30.86 MiB)) · `gfx.gba-palette` (335 · 69,280 B (67.7 KiB)) · `compress.bios-huffman` (2 · 55,250 B (54.0 KiB)) · `audio.m4a-song-table` (1 · 15,744 B (15.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000A7394` | 107,588 B (105.1 KiB) | `6.487` bits/B | 0 |
| `0x00090FE0` | 86,676 B (84.6 KiB) | `6.747` bits/B | 0 |
| `0x00075EC0` | 73,008 B (71.3 KiB) | `6.707` bits/B | 0 |
| `0x0006013C` | 65,732 B (64.2 KiB) | `6.672` bits/B | 0 |
| `0x00033664` | 47,400 B (46.3 KiB) | `6.547` bits/B | 0 |

- **Download Asset Map:** [`A3UJ-r0-d0f76a5a75454793.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A3UJ-r0-d0f76a5a75454793.asset-map.json.gz) (45,607 B (44.5 KiB))

```sh
gzip -dk A3UJ-r0-d0f76a5a75454793.asset-map.json.gz && gbakit map verify rom.gba A3UJ-r0-d0f76a5a75454793.asset-map.json
gbakit assets export rom.gba --asset-map A3UJ-r0-d0f76a5a75454793.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`18` ASCII strings · `6` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `1` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `53` ROM pointer tables (`≥32` entries, `1` `≥200`) · `288` relative `u32` TOCs · `346` OAM metasprite hits

### Verified ROM Offsets & Notes (Brownie Brown / HAL / Nintendo · RPG)

- **Verified Text Encoding:** 16-bit LE custom charmap ('A'=0x00DC, Japanese kana/kanji + Latin in 16-bit code units)
- **Sample Text Offset:** `0xD2AED0`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x0c7de8`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1e8272`, `0x1eabf2`, `0x40cfa6`, `0x45e3e4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

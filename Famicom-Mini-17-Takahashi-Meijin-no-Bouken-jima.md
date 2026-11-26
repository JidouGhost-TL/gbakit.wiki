# Famicom Mini 17 - Takahashi Meijin no Bouken-jima

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FTBJ-r0-63ee997526cba0ac.html)** · **[Save Format Map](Famicom-Mini-17-Takahashi-Meijin-no-Bouken-jima-Save-map)**

- **Full Release Title:** Famicom Mini 17 - Takahashi Meijin no Bouken-jima (Japan)
- **Game Code / Family:** `FTBJ` / `FTB`
- **Release Key:** `FTBJ-r0-63ee997526cba0ac`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FTBJ-r0-63ee997526cba0ac-boot.png) ![Loaded](screenshots/FTBJ-r0-63ee997526cba0ac-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 17 - Takahashi Meijin no Bouken-jima Save Map](Famicom-Mini-17-Takahashi-Meijin-no-Bouken-jima-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-17-takahashi-meijin-no-bouken-jima/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,952 B (1.9 KiB) (0.19%) | 11 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 1,046,624 B (1022.1 KiB) (99.81%) | 11 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 22 |
| **Coverage %** | **0.19%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 10 / 22 (45.45%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (10 · 1,760 B (1.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000808A4` | 522,076 B (509.8 KiB) | `8.000` bits/B | 0 |
| `0x00010128` | 460,636 B (449.8 KiB) | `7.780` bits/B | 0 |
| `0x00002790` | 53,608 B (52.4 KiB) | `7.513` bits/B | 0 |
| `0x000000C0` | 3,120 B (3.0 KiB) | `6.375` bits/B | 0 |
| `0x00000DA4` | 2,652 B (2.6 KiB) | `5.981` bits/B | 0 |

- **Download Asset Map:** [`FTBJ-r0-63ee997526cba0ac.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FTBJ-r0-63ee997526cba0ac.asset-map.json.gz) (1,696 B (1.7 KiB))

```sh
gzip -dk FTBJ-r0-63ee997526cba0ac.asset-map.json.gz && gbakit map verify rom.gba FTBJ-r0-63ee997526cba0ac.asset-map.json
gbakit assets export rom.gba --asset-map FTBJ-r0-63ee997526cba0ac.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `4` · RLE `0x14/15`: `16`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `127` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04eef4`, `0x085b66`, `0x092d3c`, `0x0fe8e4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

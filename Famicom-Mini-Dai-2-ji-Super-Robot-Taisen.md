# Famicom Mini - Dai-2-ji Super Robot Taisen

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FSRJ-r0-c8e9944efdee407c.html)** · **[Save Format Map](Famicom-Mini-Dai-2-ji-Super-Robot-Taisen-Save-map)**

- **Full Release Title:** Famicom Mini - Dai-2-ji Super Robot Taisen (Japan) (Promo)
- **Game Code / Family:** `FSRJ` / `FSR`
- **Release Key:** `FSRJ-r0-c8e9944efdee407c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FSRJ-r0-c8e9944efdee407c-boot.png) ![Loaded](screenshots/FSRJ-r0-c8e9944efdee407c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini - Dai-2-ji Super Robot Taisen Save Map](Famicom-Mini-Dai-2-ji-Super-Robot-Taisen-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-dai-2-ji-super-robot-taisen/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 8,192 B (8.0 KiB) (0.78%) | 26 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 1,040,384 B (1016.0 KiB) (99.22%) | 26 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 52 |
| **Coverage %** | **0.78%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 26 / 52 (50.00%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (25 · 8,000 B (7.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0000D918` | 273,136 B (266.7 KiB) | `6.089` bits/B | 0 |
| `0x00090838` | 134,172 B (131.0 KiB) | `1.898` bits/B | 0 |
| `0x000E0228` | 130,520 B (127.5 KiB) | `8.000` bits/B | 0 |
| `0x000694F8` | 94,736 B (92.5 KiB) | `2.179` bits/B | 0 |
| `0x000C9730` | 92,888 B (90.7 KiB) | `7.848` bits/B | 0 |

- **Download Asset Map:** [`FSRJ-r0-c8e9944efdee407c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FSRJ-r0-c8e9944efdee407c.asset-map.json.gz) (3,865 B (3.8 KiB))

```sh
gzip -dk FSRJ-r0-c8e9944efdee407c.asset-map.json.gz && gbakit map verify rom.gba FSRJ-r0-c8e9944efdee407c.asset-map.json
gbakit assets export rom.gba --asset-map FSRJ-r0-c8e9944efdee407c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` ASCII strings · `5` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `3` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `465` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

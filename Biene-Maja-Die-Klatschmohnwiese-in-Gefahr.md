# Biene Maja, Die - Klatschmohnwiese in Gefahr

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKFX-r0-e079a782fc2d4c1e.html)** · **[Save Format Map](Biene-Maja-Die-Klatschmohnwiese-in-Gefahr-Save-map)**

- **Full Release Title:** Biene Maja, Die - Klatschmohnwiese in Gefahr (Germany)
- **Game Code / Family:** `BKFX` / `BKF`
- **Release Key:** `BKFX-r0-e079a782fc2d4c1e`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BKFX-r0-e079a782fc2d4c1e-boot.png) ![Loaded](screenshots/BKFX-r0-e079a782fc2d4c1e-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Biene Maja, Die - Klatschmohnwiese in Gefahr Save Map](Biene-Maja-Die-Klatschmohnwiese-in-Gefahr-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/biene-maja-die-klatschmohnwiese-in-gefahr/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BKFE` (`BKFE-r0-2770d0cb708ff718`, header family `BKF`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 756,974 B (739.2 KiB) (18.05%) | 309 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 174,072 B (170.0 KiB) (4.15%) | 1 |
| **Unknown** | 3,263,258 B (3.11 MiB) (77.80%) | 290 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 600 |
| **Coverage %** | **22.20%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 313 / 600 (52.17%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (55 · 740,526 B (723.2 KiB)) · `gfx.gba-palette` (253 · 16,256 B (15.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000601E8` | 589,848 B (576.0 KiB) | `2.880` bits/B | 0 |
| `0x001596E4` | 570,536 B (557.2 KiB) | `4.937` bits/B | 0 |
| `0x001E4BAC` | 570,452 B (557.1 KiB) | `6.751` bits/B | 0 |
| `0x00111940` | 294,276 B (287.4 KiB) | `4.400` bits/B | 0 |
| `0x00270020` | 262,620 B (256.5 KiB) | `4.907` bits/B | 0 |

- **Download Asset Map:** [`BKFE-r0-2770d0cb708ff718.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BKFE-r0-2770d0cb708ff718.asset-map.json.gz) (35,335 B (34.5 KiB))

```sh
gzip -dk BKFE-r0-2770d0cb708ff718.asset-map.json.gz && gbakit map verify rom.gba BKFE-r0-2770d0cb708ff718.asset-map.json
gbakit assets export rom.gba --asset-map BKFE-r0-2770d0cb708ff718.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`15` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `5` ROM pointer tables (`≥32` entries, `0` `≥200`) · `35` relative `u32` TOCs · `635` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x269ed8`

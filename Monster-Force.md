# Monster Force

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AM8P-r0-247acd70070f9ce5.html)** · **[Save Format Map](Monster-Force-Save-map)**

- **Full Release Title:** Monster Force (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AM8P` / `AM8`
- **Release Key:** `AM8P-r0-247acd70070f9ce5`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AM8P-r0-247acd70070f9ce5-boot.png) ![Loaded](screenshots/AM8P-r0-247acd70070f9ce5-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Monster Force Save Map](Monster-Force-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/monster-force/monster-force.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/monster-force/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AM8E` (`AM8E-r0-1eca053e73c5463b`, header family `AM8`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 183,856 B (179.5 KiB) (2.19%) | 2,215 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 321,244 B (313.7 KiB) (3.83%) | 1 |
| **Unknown** | 7,883,508 B (7.52 MiB) (93.98%) | 2,206 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,422 |
| **Coverage %** | **6.02%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,301 / 4,422 (52.04%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,213 · 182,656 B (178.4 KiB)) · `audio.m4a-song-table` (1 · 1,008 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0023D6DC` | 305,776 B (298.6 KiB) | `3.575` bits/B | 0 |
| `0x006BF130` | 159,404 B (155.7 KiB) | `6.889` bits/B | 8 |
| `0x00700020` | 122,112 B (119.2 KiB) | `6.584` bits/B | 0 |
| `0x007271B0` | 120,056 B (117.2 KiB) | `6.554` bits/B | 0 |
| `0x0076B890` | 118,496 B (115.7 KiB) | `6.361` bits/B | 0 |

- **Download Asset Map:** [`AM8E-r0-1eca053e73c5463b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AM8E-r0-1eca053e73c5463b.asset-map.json.gz) (277,060 B (270.6 KiB))

```sh
gzip -dk AM8E-r0-1eca053e73c5463b.asset-map.json.gz && gbakit map verify rom.gba AM8E-r0-1eca053e73c5463b.asset-map.json
gbakit assets export rom.gba --asset-map AM8E-r0-1eca053e73c5463b.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`300` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `15` ROM pointer tables (`≥32` entries, `0` `≥200`) · `4` relative `u32` TOCs · `260` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

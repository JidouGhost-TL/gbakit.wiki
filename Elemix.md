# Elemix!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AEKJ-r0-647e501388b5216f.html)** · **[Save Format Map](Elemix-Save-map)**

- **Full Release Title:** Elemix! (Japan)
- **Game Code / Family:** `AEKJ` / `AEK`
- **Release Key:** `AEKJ-r0-647e501388b5216f`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AEKJ-r0-647e501388b5216f-boot.png) ![Loaded](screenshots/AEKJ-r0-647e501388b5216f-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Elemix! Save Map](Elemix-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/elemix/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 160,226 B (156.5 KiB) (3.82%) | 831 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 150,268 B (146.7 KiB) (3.58%) | 1 |
| **Unknown** | 3,883,810 B (3.70 MiB) (92.60%) | 805 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,637 |
| **Coverage %** | **7.40%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 844 / 1,637 (51.56%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (828 · 145,056 B (141.7 KiB)) · `compress.bios-huffman` (1 · 13,770 B (13.4 KiB)) · `audio.m4a-song-table` (1 · 1,208 B (1.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0037C200` | 369,560 B (360.9 KiB) | `6.711` bits/B | 0 |
| `0x001710A6` | 265,390 B (259.2 KiB) | `1.889` bits/B | 0 |
| `0x00129150` | 220,848 B (215.7 KiB) | `1.902` bits/B | 0 |
| `0x001B1D74` | 190,016 B (185.6 KiB) | `2.706` bits/B | 0 |
| `0x0027DE94` | 80,080 B (78.2 KiB) | `4.170` bits/B | 0 |

- **Download Asset Map:** [`AEKJ-r0-647e501388b5216f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AEKJ-r0-647e501388b5216f.asset-map.json.gz) (95,108 B (92.9 KiB))

```sh
gzip -dk AEKJ-r0-647e501388b5216f.asset-map.json.gz && gbakit map verify rom.gba AEKJ-r0-647e501388b5216f.asset-map.json
gbakit assets export rom.gba --asset-map AEKJ-r0-647e501388b5216f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`108` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `21` ROM pointer tables (`≥32` entries, `3` `≥200`) · `4` relative `u32` TOCs · `588` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

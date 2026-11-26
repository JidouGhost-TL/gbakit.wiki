# Famicom Mini 10 - Star Soldier

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FSOJ-r0-2ebfcd0a4f4a271f.html)** · **[Save Format Map](Famicom-Mini-10-Star-Soldier-Save-map)**

- **Full Release Title:** Famicom Mini 10 - Star Soldier (Japan) (En)
- **Game Code / Family:** `FSOJ` / `FSO`
- **Release Key:** `FSOJ-r0-2ebfcd0a4f4a271f`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FSOJ-r0-2ebfcd0a4f4a271f-boot.png) ![Loaded](screenshots/FSOJ-r0-2ebfcd0a4f4a271f-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 10 - Star Soldier Save Map](Famicom-Mini-10-Star-Soldier-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-10-star-soldier/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 192 B (0.02%) | 1 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 975,188 B (952.3 KiB) (93.00%) | 1 |
| **Unknown** | 73,196 B (71.5 KiB) (6.98%) | 1 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 3 |
| **Coverage %** | **93.02%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 0 / 3 (0.00%) | — |

- **Top Identified Formats:** `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000000C0` | 73,196 B (71.5 KiB) | `7.526` bits/B | 0 |

- **Download Asset Map:** [`FSOJ-r0-2ebfcd0a4f4a271f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FSOJ-r0-2ebfcd0a4f4a271f.asset-map.json.gz) (613 B)

```sh
gzip -dk FSOJ-r0-2ebfcd0a4f4a271f.asset-map.json.gz && gbakit map verify rom.gba FSOJ-r0-2ebfcd0a4f4a271f.asset-map.json
gbakit assets export rom.gba --asset-map FSOJ-r0-2ebfcd0a4f4a271f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `4` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `0` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

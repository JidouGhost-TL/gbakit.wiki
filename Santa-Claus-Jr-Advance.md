# Santa Claus Jr. Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AXXP-r0-406f2984d829aeb8.html)** · **[Save Format Map](Santa-Claus-Jr-Advance-Save-map)**

- **Full Release Title:** Santa Claus Jr. Advance (Europe) (Beta)
- **Game Code / Family:** `AXXP` / `AXX`
- **Release Key:** `AXXP-r0-406f2984d829aeb8`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AXXP-r0-406f2984d829aeb8-boot.png) ![Loaded](screenshots/AXXP-r0-406f2984d829aeb8-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Santa Claus Jr. Advance Save Map](Santa-Claus-Jr-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/santa-claus-jr-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AXXP` (`AXXP-r0-d1f1a2aeaeb731ea`, header family `AXX`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 468,685 B (457.7 KiB) (11.17%) | 645 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 19,031 B (18.6 KiB) (0.45%) | 1 |
| **Unknown** | 3,706,588 B (3.53 MiB) (88.37%) | 553 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,199 |
| **Coverage %** | **11.63%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 683 / 1,199 (56.96%) | — |

- **Top Identified Formats:** `audio.gax-sample` (48 · 367,841 B (359.2 KiB)) · `gfx.gba-palette` (593 · 59,776 B (58.4 KiB)) · `compress.bios-huffman` (3 · 40,876 B (39.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00293E64` | 657,948 B (642.5 KiB) | `3.463` bits/B | 0 |
| `0x00362498` | 618,952 B (604.4 KiB) | `3.146` bits/B | 0 |
| `0x0026542C` | 191,000 B (186.5 KiB) | `3.922` bits/B | 0 |
| `0x003348A0` | 187,352 B (183.0 KiB) | `3.017` bits/B | 0 |
| `0x000B0920` | 128,736 B (125.7 KiB) | `5.461` bits/B | 0 |

- **Download Asset Map:** [`AXXP-r0-d1f1a2aeaeb731ea.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AXXP-r0-d1f1a2aeaeb731ea.asset-map.json.gz) (76,314 B (74.5 KiB))

```sh
gzip -dk AXXP-r0-d1f1a2aeaeb731ea.asset-map.json.gz && gbakit map verify rom.gba AXXP-r0-d1f1a2aeaeb731ea.asset-map.json
gbakit assets export rom.gba --asset-map AXXP-r0-d1f1a2aeaeb731ea.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`23` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `5` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `5` `≥200`) · `2` relative `u32` TOCs · `214` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

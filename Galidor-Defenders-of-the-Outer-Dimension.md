# Galidor - Defenders of the Outer Dimension

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AG8E-r0-f78f2dee2a7af91c.html)** · **[Save Format Map](Galidor-Defenders-of-the-Outer-Dimension-Save-map)**

- **Full Release Title:** Galidor - Defenders of the Outer Dimension (USA) (En,Fr,De,Es,It,Nl,Sv,Da)
- **Game Code / Family:** `AG8E` / `AG8`
- **Release Key:** `AG8E-r0-f78f2dee2a7af91c`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AG8E-r0-f78f2dee2a7af91c-boot.png) ![Loaded](screenshots/AG8E-r0-f78f2dee2a7af91c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Galidor - Defenders of the Outer Dimension Save Map](Galidor-Defenders-of-the-Outer-Dimension-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/galidor-defenders-of-the-outer-dimension/galidor-defenders-of-the-outer-dimension.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/galidor-defenders-of-the-outer-dimension/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `23` · **Caller Chains:** `7` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `45` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 304,064 B (296.9 KiB) (7.25%) | 452 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 4,776 B (4.7 KiB) (0.11%) | 1 |
| **Unknown** | 3,885,464 B (3.71 MiB) (92.64%) | 444 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 897 |
| **Coverage %** | **7.36%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 330 / 897 (36.79%) | — |

- **Top Identified Formats:** `audio.konami-sample` (127 · 268,064 B (261.8 KiB)) · `gfx.gba-palette` (324 · 35,808 B (35.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001907FC` | 237,572 B (232.0 KiB) | `6.428` bits/B | 0 |
| `0x00325B20` | 189,664 B (185.2 KiB) | `5.756` bits/B | 0 |
| `0x00367A00` | 183,940 B (179.6 KiB) | `6.264` bits/B | 0 |
| `0x000B433C` | 177,848 B (173.7 KiB) | `5.289` bits/B | 0 |
| `0x00055F78` | 176,280 B (172.1 KiB) | `6.063` bits/B | 0 |

- **Download Asset Map:** [`AG8E-r0-f78f2dee2a7af91c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AG8E-r0-f78f2dee2a7af91c.asset-map.json.gz) (53,313 B (52.1 KiB))

```sh
gzip -dk AG8E-r0-f78f2dee2a7af91c.asset-map.json.gz && gbakit map verify rom.gba AG8E-r0-f78f2dee2a7af91c.asset-map.json
gbakit assets export rom.gba --asset-map AG8E-r0-f78f2dee2a7af91c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`728` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `1` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `1` `≥200`) · `6` relative `u32` TOCs · `428` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x34c6e8`

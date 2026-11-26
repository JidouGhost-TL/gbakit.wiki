# Polarium Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BIIE-r0-f03f192ea9ceb7dd.html)** · **[Save Format Map](Polarium-Advance-Save-map)**

- **Full Release Title:** Polarium Advance (USA)
- **Game Code / Family:** `BIIE` / `BII`
- **Release Key:** `BIIE-r0-f03f192ea9ceb7dd`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `Flash 512K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Polarium Advance Save Map](Polarium-Advance-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/polarium-advance/polarium-advance.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/polarium-advance/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `10` · **Caller Chains:** `0` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 61,323 B (59.9 KiB) (1.46%) | 372 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,313,564 B (1.25 MiB) (31.32%) | 1 |
| **Unknown** | 2,819,417 B (2.69 MiB) (67.22%) | 343 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 716 |
| **Coverage %** | **32.78%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 378 / 716 (52.79%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (77 · 33,677 B (32.9 KiB)) · `gfx.gba-palette` (293 · 27,136 B (26.5 KiB)) · `compress.bios-huffman` (1 · 318 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001ACB00` | 576,364 B (562.9 KiB) | `6.252` bits/B | 0 |
| `0x000A0524` | 348,964 B (340.8 KiB) | `4.208` bits/B | 0 |
| `0x0014C25C` | 347,264 B (339.1 KiB) | `6.308` bits/B | 0 |
| `0x00110918` | 181,024 B (176.8 KiB) | `0.524` bits/B | 0 |
| `0x0029211C` | 124,704 B (121.8 KiB) | `3.653` bits/B | 0 |

- **Download Asset Map:** [`BIIE-r0-f03f192ea9ceb7dd.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BIIE-r0-f03f192ea9ceb7dd.asset-map.json.gz) (46,518 B (45.4 KiB))

```sh
gzip -dk BIIE-r0-f03f192ea9ceb7dd.asset-map.json.gz && gbakit map verify rom.gba BIIE-r0-f03f192ea9ceb7dd.asset-map.json
gbakit assets export rom.gba --asset-map BIIE-r0-f03f192ea9ceb7dd.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `1` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `0` `≥200`) · `2` relative `u32` TOCs · `193` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`FLASH_512K`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

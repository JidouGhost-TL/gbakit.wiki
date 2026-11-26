# Sonic Advance 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AS2E-r0-f2b7a3329401a027.html)** · **[Save Format Map](Sonic-Advance-2-AS2E-Save-map)**

- **Full Release Title:** Sonic Advance 2 (USA)
- **Game Code / Family:** `AS2E` / `AS2`
- **Release Key:** `AS2E-r0-f2b7a3329401a027`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sonic Advance 2 Save Map](Sonic-Advance-2-AS2E-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sonic-advance-2-as2e/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AS2E` (`AS2E-r0-ab3ae5f9d411aa4f`, header family `AS2`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,704,262 B (1.63 MiB) (20.32%) | 895 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 268,617 B (262.3 KiB) (3.20%) | 1 |
| **Unknown** | 6,415,729 B (6.12 MiB) (76.48%) | 800 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,696 |
| **Coverage %** | **23.52%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 933 / 1,696 (55.01%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (75 · 1,565,356 B (1.49 MiB)) · `gfx.gba-palette` (818 · 88,096 B (86.0 KiB)) · `compress.bios-huffman` (1 · 50,618 B (49.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0007C6BE` | 938,306 B (916.3 KiB) | `6.187` bits/B | 0 |
| `0x00019AE8` | 353,820 B (345.5 KiB) | `6.447` bits/B | 0 |
| `0x00248D08` | 252,928 B (247.0 KiB) | `0.883` bits/B | 1 |
| `0x001754EC` | 176,876 B (172.7 KiB) | `3.711` bits/B | 1 |
| `0x00287088` | 172,448 B (168.4 KiB) | `2.863` bits/B | 0 |

- **Download Asset Map:** [`AS2E-r0-ab3ae5f9d411aa4f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AS2E-r0-ab3ae5f9d411aa4f.asset-map.json.gz) (105,126 B (102.7 KiB))

```sh
gzip -dk AS2E-r0-ab3ae5f9d411aa4f.asset-map.json.gz && gbakit map verify rom.gba AS2E-r0-ab3ae5f9d411aa4f.asset-map.json
gbakit assets export rom.gba --asset-map AS2E-r0-ab3ae5f9d411aa4f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`397` ASCII strings · `10` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `2` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `8` ROM pointer tables (`≥32` entries, `1` `≥200`) · `23` relative `u32` TOCs · `336` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`, `contraseña`, `mot de passe`, `passwort`

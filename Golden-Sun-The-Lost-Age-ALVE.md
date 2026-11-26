# Golden Sun - The Lost Age

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALVE-r0-4199d82f845edf3e.html)** · **[Save Format Map](Golden-Sun-The-Lost-Age-ALVE-Save-map)**

- **Full Release Title:** Golden Sun - The Lost Age (USA, Europe)
- **Game Code / Family:** `ALVE` / `ALV`
- **Release Key:** `ALVE-r0-4199d82f845edf3e`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `None / unknown`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Golden Sun - The Lost Age Save Map](Golden-Sun-The-Lost-Age-ALVE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/golden-sun-the-lost-age-alve/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `ALVE` (`ALVE-r0-6aac137817828937`, header family `ALV`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 63,648 B (62.2 KiB) (1.52%) | 259 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 452,256 B (441.7 KiB) (10.78%) | 1 |
| **Unknown** | 3,678,400 B (3.51 MiB) (87.70%) | 253 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 513 |
| **Coverage %** | **12.30%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 264 / 513 (51.46%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (258 · 63,456 B (62.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0022A538` | 1,471,528 B (1.40 MiB) | `7.269` bits/B | 0 |
| `0x001A0A08` | 196,600 B (192.0 KiB) | `6.519` bits/B | 0 |
| `0x001D0A20` | 194,780 B (190.2 KiB) | `7.018` bits/B | 0 |
| `0x0013BB68` | 96,024 B (93.8 KiB) | `4.265` bits/B | 0 |
| `0x00213284` | 85,420 B (83.4 KiB) | `6.301` bits/B | 0 |

- **Download Asset Map:** [`ALVE-r0-6aac137817828937.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ALVE-r0-6aac137817828937.asset-map.json.gz) (34,929 B (34.1 KiB))

```sh
gzip -dk ALVE-r0-6aac137817828937.asset-map.json.gz && gbakit map verify rom.gba ALVE-r0-6aac137817828937.asset-map.json
gbakit assets export rom.gba --asset-map ALVE-r0-6aac137817828937.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`62` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `3` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `5` ROM pointer tables (`≥32` entries, `2` `≥200`) · `2` relative `u32` TOCs · `207` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Static Password Lookup Table (`static_password_table`)
- **Static Password Table(s):** `0x79be8`
- **Password UI Strings:** `invalid password`, `contraseca`, `mot de passe`, `passwort`

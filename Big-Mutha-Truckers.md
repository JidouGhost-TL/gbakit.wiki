# Big Mutha Truckers

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B63P-r0-b76e6ef88ed63cf5.html)** · **[Save Format Map](Big-Mutha-Truckers-Save-map)**

- **Full Release Title:** Big Mutha Truckers (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `B63P` / `B63`
- **Release Key:** `B63P-r0-b76e6ef88ed63cf5`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/B63P-r0-b76e6ef88ed63cf5-boot.png) ![Loaded](screenshots/B63P-r0-b76e6ef88ed63cf5-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Big Mutha Truckers Save Map](Big-Mutha-Truckers-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/big-mutha-truckers/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `B63E` (`B63E-r0-78a17fd1ed21f93a`, header family `B63`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,030,820 B (1006.7 KiB) (24.58%) | 914 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 416 B (0.01%) | 1 |
| **Unknown** | 3,163,068 B (3.02 MiB) (75.41%) | 877 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,792 |
| **Coverage %** | **24.59%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,072 / 1,792 (59.82%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (89 · 818,829 B (799.6 KiB)) · `compress.bios-huffman` (3 · 94,966 B (92.7 KiB)) · `gfx.gba-palette` (816 · 69,312 B (67.7 KiB)) · `compress.bios-lz77` (5 · 47,521 B (46.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00230B68` | 322,580 B (315.0 KiB) | `7.113` bits/B | 0 |
| `0x002861B0` | 269,924 B (263.6 KiB) | `7.972` bits/B | 0 |
| `0x00048C84` | 269,904 B (263.6 KiB) | `3.329` bits/B | 0 |
| `0x001D0B68` | 206,240 B (201.4 KiB) | `6.958` bits/B | 0 |
| `0x003B0BC4` | 191,432 B (186.9 KiB) | `5.633` bits/B | 0 |

- **Download Asset Map:** [`B63E-r0-78a17fd1ed21f93a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B63E-r0-78a17fd1ed21f93a.asset-map.json.gz) (100,387 B (98.0 KiB))

```sh
gzip -dk B63E-r0-78a17fd1ed21f93a.asset-map.json.gz && gbakit map verify rom.gba B63E-r0-78a17fd1ed21f93a.asset-map.json
gbakit assets export rom.gba --asset-map B63E-r0-78a17fd1ed21f93a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`134` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `1` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `4` `≥200`) · `0` relative `u32` TOCs · `206` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01e990`, `0x01eae0`, `0x01ebf8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02ed78`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1892f4`, `0x27b8e0`, `0x281e0c`, `0x296c86`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

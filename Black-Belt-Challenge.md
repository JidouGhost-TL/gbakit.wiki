# Black Belt Challenge

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AB6P-r0-7b0a5a6e0a2d7ced.html)** · **[Save Format Map](Black-Belt-Challenge-Save-map)**

- **Full Release Title:** Black Belt Challenge (Europe)
- **Game Code / Family:** `AB6P` / `AB6`
- **Release Key:** `AB6P-r0-7b0a5a6e0a2d7ced`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AB6P-r0-7b0a5a6e0a2d7ced-boot.png) ![Loaded](screenshots/AB6P-r0-7b0a5a6e0a2d7ced-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Black Belt Challenge Save Map](Black-Belt-Challenge-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/black-belt-challenge/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 24,118 B (23.6 KiB) (0.29%) | 241 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 5,956 B (5.8 KiB) (0.07%) | 1 |
| **Unknown** | 8,358,534 B (7.97 MiB) (99.64%) | 232 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 474 |
| **Coverage %** | **0.36%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 250 / 474 (52.74%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (237 · 22,944 B (22.4 KiB)) · `compress.bios-lz77` (3 · 982 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00686020` | 513,540 B (501.5 KiB) | `4.350` bits/B | 0 |
| `0x00789E12` | 477,866 B (466.7 KiB) | `5.405` bits/B | 0 |
| `0x00703644` | 405,532 B (396.0 KiB) | `5.194` bits/B | 0 |
| `0x002C3D60` | 383,904 B (374.9 KiB) | `7.156` bits/B | 0 |
| `0x00454464` | 375,708 B (366.9 KiB) | `4.981` bits/B | 0 |

- **Download Asset Map:** [`AB6P-r0-7b0a5a6e0a2d7ced.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AB6P-r0-7b0a5a6e0a2d7ced.asset-map.json.gz) (29,161 B (28.5 KiB))

```sh
gzip -dk AB6P-r0-7b0a5a6e0a2d7ced.asset-map.json.gz && gbakit map verify rom.gba AB6P-r0-7b0a5a6e0a2d7ced.asset-map.json
gbakit assets export rom.gba --asset-map AB6P-r0-7b0a5a6e0a2d7ced.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`166` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `20` · RLE `0x14/15`: `28`
- **Scene & Packaging Footprint:** `5` ROM pointer tables (`≥32` entries, `0` `≥200`) · `54` relative `u32` TOCs · `192` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05429c`, `0x089f1e`, `0x089f3c`, `0x1283d8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

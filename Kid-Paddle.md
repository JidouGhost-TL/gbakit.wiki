# Kid Paddle

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BD6E-r0-61faf7b6a44782d6.html)** · **[Save Format Map](Kid-Paddle-Save-map)**

- **Full Release Title:** Kid Paddle (Europe) (Fr,Nl) (Beta 1) (2005-06-28)
- **Game Code / Family:** `BD6E` / `BD6`
- **Release Key:** `BD6E-r0-61faf7b6a44782d6`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BD6E-r0-61faf7b6a44782d6-boot.png) ![Loaded](screenshots/BD6E-r0-61faf7b6a44782d6-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kid Paddle Save Map](Kid-Paddle-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kid-paddle/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 67,259 B (65.7 KiB) (0.80%) | 151 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,408,116 B (2.30 MiB) (28.71%) | 1 |
| **Unknown** | 5,913,233 B (5.64 MiB) (70.49%) | 145 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 297 |
| **Coverage %** | **29.51%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 150 / 297 (50.51%) | — |

- **Top Identified Formats:** `compress.bios-huffman` (2 · 41,540 B (40.6 KiB)) · `audio.krawall-sample` (4 · 12,592 B (12.3 KiB)) · `gfx.gba-palette` (143 · 12,256 B (12.0 KiB)) · `compress.bios-lz77` (1 · 679 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00290E3C` | 862,716 B (842.5 KiB) | `3.362` bits/B | 0 |
| `0x00082A32` | 576,190 B (562.7 KiB) | `6.039` bits/B | 0 |
| `0x00464464` | 464,936 B (454.0 KiB) | `4.729` bits/B | 0 |
| `0x00162848` | 404,672 B (395.2 KiB) | `6.666` bits/B | 0 |
| `0x004D5CAC` | 403,416 B (394.0 KiB) | `7.776` bits/B | 0 |

- **Download Asset Map:** [`BD6E-r0-61faf7b6a44782d6.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BD6E-r0-61faf7b6a44782d6.asset-map.json.gz) (18,140 B (17.7 KiB))

```sh
gzip -dk BD6E-r0-61faf7b6a44782d6.asset-map.json.gz && gbakit map verify rom.gba BD6E-r0-61faf7b6a44782d6.asset-map.json
gbakit assets export rom.gba --asset-map BD6E-r0-61faf7b6a44782d6.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,425` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `5` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `1` `≥200`) · `73` relative `u32` TOCs · `268` OAM metasprite hits · FourCC archives: `GBAMOD30`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x21c6c4`, `0x21c800`, `0x21cbc0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x21ce6c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x363204`, `0x364b04`, `0x365400`, `0x3677bc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Hugo - The Evil Mirror

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AHJE-r0-47a776f9a6abdd4d.html)** · **[Save Format Map](Hugo-The-Evil-Mirror-Save-map)**

- **Full Release Title:** Hugo - The Evil Mirror (USA) (En,Fr,Es)
- **Game Code / Family:** `AHJE` / `AHJ`
- **Release Key:** `AHJE-r0-47a776f9a6abdd4d`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hugo - The Evil Mirror Save Map](Hugo-The-Evil-Mirror-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hugo-the-evil-mirror/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,166,640 B (1.11 MiB) (27.81%) | 365 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 39,348 B (38.4 KiB) (0.94%) | 1 |
| **Unknown** | 2,988,316 B (2.85 MiB) (71.25%) | 332 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 698 |
| **Coverage %** | **28.75%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 376 / 698 (53.87%) | — |

- **Top Identified Formats:** `video.mobiclip-v1` (2 · 1,127,504 B (1.08 MiB)) · `gfx.gba-palette` (362 · 38,944 B (38.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00369A60` | 565,180 B (551.9 KiB) | `6.532` bits/B | 0 |
| `0x001C28C8` | 238,636 B (233.0 KiB) | `6.954` bits/B | 0 |
| `0x00190648` | 203,464 B (198.7 KiB) | `6.966` bits/B | 0 |
| `0x00348038` | 137,736 B (134.5 KiB) | `6.276` bits/B | 1 |
| `0x000E9020` | 107,060 B (104.6 KiB) | `7.088` bits/B | 0 |

- **Download Asset Map:** [`AHJE-r0-47a776f9a6abdd4d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AHJE-r0-47a776f9a6abdd4d.asset-map.json.gz) (43,463 B (42.4 KiB))

```sh
gzip -dk AHJE-r0-47a776f9a6abdd4d.asset-map.json.gz && gbakit map verify rom.gba AHJE-r0-47a776f9a6abdd4d.asset-map.json
gbakit assets export rom.gba --asset-map AHJE-r0-47a776f9a6abdd4d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`13` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `18` · LZ77 `0x11/12`: `26` · Huffman `0x13`: `12` · RLE `0x14/15`: `51`
- **Scene & Packaging Footprint:** `5` ROM pointer tables (`≥32` entries, `3` `≥200`) · `4` relative `u32` TOCs · `168` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x01a8c0`, `0x033532`, `0x03cd88`, `0x0419ee`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

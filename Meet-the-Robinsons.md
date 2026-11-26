# Meet the Robinsons

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BRHP-r0-c259a7dc6c47be37.html)** · **[Save Format Map](Meet-the-Robinsons-Save-map)**

- **Full Release Title:** Meet the Robinsons (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `BRHP` / `BRH`
- **Release Key:** `BRHP-r0-c259a7dc6c47be37`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BRHP-r0-c259a7dc6c47be37-boot.png) ![Loaded](screenshots/BRHP-r0-c259a7dc6c47be37-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Meet the Robinsons Save Map](Meet-the-Robinsons-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/meet-the-robinsons/meet-the-robinsons.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/meet-the-robinsons/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `14` · **Caller Chains:** `5` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BRHE` (`BRHE-r0-3296198ff1cc808a`, header family `BRH`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,208,700 B (2.11 MiB) (26.33%) | 827 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 840,771 B (821.1 KiB) (10.02%) | 1 |
| **Unknown** | 5,339,137 B (5.09 MiB) (63.65%) | 622 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,450 |
| **Coverage %** | **36.35%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 864 / 1,450 (59.59%) | — |

- **Top Identified Formats:** `compress.bios-huffman` (125 · 1,211,752 B (1.16 MiB)) · `compress.bios-lz77` (20 · 805,692 B (786.8 KiB)) · `gfx.gba-palette` (680 · 189,280 B (184.8 KiB)) · `audio.m4a-song-table` (1 · 1,784 B (1.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00231B0C` | 194,136 B (189.6 KiB) | `6.893` bits/B | 0 |
| `0x003BAD6C` | 162,616 B (158.8 KiB) | `4.029` bits/B | 0 |
| `0x00496B28` | 141,852 B (138.5 KiB) | `2.645` bits/B | 0 |
| `0x0036F410` | 131,948 B (128.9 KiB) | `2.386` bits/B | 0 |
| `0x0020FE20` | 106,776 B (104.3 KiB) | `5.887` bits/B | 0 |

- **Download Asset Map:** [`BRHE-r0-3296198ff1cc808a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BRHE-r0-3296198ff1cc808a.asset-map.json.gz) (93,589 B (91.4 KiB))

```sh
gzip -dk BRHE-r0-3296198ff1cc808a.asset-map.json.gz && gbakit map verify rom.gba BRHE-r0-3296198ff1cc808a.asset-map.json
gbakit assets export rom.gba --asset-map BRHE-r0-3296198ff1cc808a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`156` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `10` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `17` ROM pointer tables (`≥32` entries, `1` `≥200`) · `242` relative `u32` TOCs · `457` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0bc75c`, `0x1327e4`, `0x16687e`, `0x2b27c0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

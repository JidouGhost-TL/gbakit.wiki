# Justice League - Injustice for All

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AJLE-r0-71c7829c906de735.html)** · **[Save Format Map](Justice-League-Injustice-for-All-Save-map)**

- **Full Release Title:** Justice League - Injustice for All (USA)
- **Game Code / Family:** `AJLE` / `AJL`
- **Release Key:** `AJLE-r0-71c7829c906de735`
- **Engine / SDK Community:** `comm-035`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AJLE-r0-71c7829c906de735-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Justice League - Injustice for All Save Map](Justice-League-Injustice-for-All-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/justice-league-injustice-for-all/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `176` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 878,052 B (857.5 KiB) (10.47%) | 1,508 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 504,631 B (492.8 KiB) (6.02%) | 1 |
| **Unknown** | 7,005,925 B (6.68 MiB) (83.52%) | 1,390 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,899 |
| **Coverage %** | **16.48%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,570 / 2,899 (54.16%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (211 · 706,652 B (690.1 KiB)) · `gfx.gba-palette` (1,294 · 153,728 B (150.1 KiB)) · `compress.bios-huffman` (1 · 16,840 B (16.4 KiB)) · `audio.m4a-song-table` (1 · 640 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000F1030` | 712,536 B (695.8 KiB) | `6.527` bits/B | 0 |
| `0x006ED1C0` | 252,420 B (246.5 KiB) | `6.419` bits/B | 0 |
| `0x007314E0` | 151,216 B (147.7 KiB) | `6.473` bits/B | 0 |
| `0x005463E4` | 126,532 B (123.6 KiB) | `1.470` bits/B | 0 |
| `0x006D0868` | 117,048 B (114.3 KiB) | `6.326` bits/B | 0 |

- **Download Asset Map:** [`AJLE-r0-71c7829c906de735.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AJLE-r0-71c7829c906de735.asset-map.json.gz) (173,588 B (169.5 KiB))

```sh
gzip -dk AJLE-r0-71c7829c906de735.asset-map.json.gz && gbakit map verify rom.gba AJLE-r0-71c7829c906de735.asset-map.json
gbakit assets export rom.gba --asset-map AJLE-r0-71c7829c906de735.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`929` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `11` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `36` ROM pointer tables (`≥32` entries, `5` `≥200`) · `2` relative `u32` TOCs · `93` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1ce336`, `0x260830`, `0x26093a`, `0x2609e0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

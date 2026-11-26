# Galaxy Angel Game Boy Advance - Moridakusan Tenshi no Full-Course - Okawari Jiyuu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AGZJ-r0-f1fb3e2c96d2e780.html)** · **[Save Format Map](Galaxy-Angel-Game-Boy-Advance-Moridakusan-Tenshi-no-Full-Course-Okawari-Jiyuu-Save-map)**

- **Full Release Title:** Galaxy Angel Game Boy Advance - Moridakusan Tenshi no Full-Course - Okawari Jiyuu (Japan)
- **Game Code / Family:** `AGZJ` / `AGZ`
- **Release Key:** `AGZJ-r0-f1fb3e2c96d2e780`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AGZJ-r0-f1fb3e2c96d2e780-boot.png) ![Loaded](screenshots/AGZJ-r0-f1fb3e2c96d2e780-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Galaxy Angel Game Boy Advance - Moridakusan Tenshi no Full-Course - Okawari Jiyuu Save Map](Galaxy-Angel-Game-Boy-Advance-Moridakusan-Tenshi-no-Full-Course-Okawari-Jiyuu-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/galaxy-angel-game-boy-advance-moridakusan-tenshi-no-full-course-okawari-jiyuu/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `3055` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 389,754 B (380.6 KiB) (2.32%) | 2,223 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,032,840 B (1008.6 KiB) (6.16%) | 1 |
| **Unknown** | 15,354,622 B (14.64 MiB) (91.52%) | 2,042 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 4,266 |
| **Coverage %** | **8.48%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,335 / 4,266 (54.74%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (165 · 182,505 B (178.2 KiB)) · `gfx.gba-palette` (1,984 · 179,648 B (175.4 KiB)) · `compress.bios-rle` (1 · 13,824 B (13.5 KiB)) · `studio.is-asc03` (71 · 10,785 B (10.5 KiB)) · `audio.m4a-song-table` (1 · 2,800 B (2.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001607B0` | 917,072 B (895.6 KiB) | `5.513` bits/B | 0 |
| `0x00270820` | 338,116 B (330.2 KiB) | `6.792` bits/B | 0 |
| `0x00D8F9E0` | 277,024 B (270.5 KiB) | `5.324` bits/B | 0 |
| `0x00240620` | 197,088 B (192.5 KiB) | `6.926` bits/B | 0 |
| `0x00D5F9C0` | 192,848 B (188.3 KiB) | `5.195` bits/B | 0 |

- **Download Asset Map:** [`AGZJ-r0-f1fb3e2c96d2e780.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AGZJ-r0-f1fb3e2c96d2e780.asset-map.json.gz) (267,183 B (260.9 KiB))

```sh
gzip -dk AGZJ-r0-f1fb3e2c96d2e780.asset-map.json.gz && gbakit map verify rom.gba AGZJ-r0-f1fb3e2c96d2e780.asset-map.json
gbakit assets export rom.gba --asset-map AGZJ-r0-f1fb3e2c96d2e780.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`26` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `3` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `14` ROM pointer tables (`≥32` entries, `1` `≥200`) · `4` relative `u32` TOCs · `255` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x139888`, `0x16b21e`, `0x1a7f12`, `0x25784c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

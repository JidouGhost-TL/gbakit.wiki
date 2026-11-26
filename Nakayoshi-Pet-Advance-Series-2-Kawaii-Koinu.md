# Nakayoshi Pet Advance Series 2 - Kawaii Koinu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AI7J-r0-f55495208f82a349.html)** · **[Save Format Map](Nakayoshi-Pet-Advance-Series-2-Kawaii-Koinu-Save-map)**

- **Full Release Title:** Nakayoshi Pet Advance Series 2 - Kawaii Koinu (Japan)
- **Game Code / Family:** `AI7J` / `AI7`
- **Release Key:** `AI7J-r0-f55495208f82a349`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AI7J-r0-f55495208f82a349-boot.png) ![Loaded](screenshots/AI7J-r0-f55495208f82a349-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Nakayoshi Pet Advance Series 2 - Kawaii Koinu Save Map](Nakayoshi-Pet-Advance-Series-2-Kawaii-Koinu-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/nakayoshi-pet-advance-series-2-kawaii-koinu/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2` · RLE (`0x30`): `33` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 203,354 B (198.6 KiB) (4.85%) | 302 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 227,312 B (222.0 KiB) (5.42%) | 1 |
| **Unknown** | 3,763,638 B (3.59 MiB) (89.73%) | 298 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 601 |
| **Coverage %** | **10.27%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 281 / 601 (46.76%) | — |

- **Top Identified Formats:** `compress.bios-rle` (34 · 154,844 B (151.2 KiB)) · `gfx.gba-palette` (229 · 39,488 B (38.6 KiB)) · `studio.is-asc03` (37 · 8,462 B (8.3 KiB)) · `audio.m4a-song-table` (1 · 368 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00260A08` | 1,421,252 B (1.36 MiB) | `2.736` bits/B | 0 |
| `0x00060D34` | 261,064 B (254.9 KiB) | `7.376` bits/B | 0 |
| `0x000A091C` | 199,164 B (194.5 KiB) | `6.750` bits/B | 0 |
| `0x000D1338` | 131,444 B (128.4 KiB) | `7.119` bits/B | 0 |
| `0x0004021C` | 131,300 B (128.2 KiB) | `7.345` bits/B | 0 |

- **Download Asset Map:** [`AI7J-r0-f55495208f82a349.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AI7J-r0-f55495208f82a349.asset-map.json.gz) (37,364 B (36.5 KiB))

```sh
gzip -dk AI7J-r0-f55495208f82a349.asset-map.json.gz && gbakit map verify rom.gba AI7J-r0-f55495208f82a349.asset-map.json
gbakit assets export rom.gba --asset-map AI7J-r0-f55495208f82a349.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`7` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `39` ROM pointer tables (`≥32` entries, `5` `≥200`) · `0` relative `u32` TOCs · `220` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00149c`, `0x001500`, `0x00152c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00189c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

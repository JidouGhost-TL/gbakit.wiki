# Final Fantasy VI Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BZ6E-r0-1310f2ad3c13f544.html)** · **[Save Format Map](Final-Fantasy-VI-Advance-Save-map)**

- **Full Release Title:** Final Fantasy VI Advance (USA)
- **Game Code / Family:** `BZ6E` / `BZ6`
- **Release Key:** `BZ6E-r0-1310f2ad3c13f544`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Final Fantasy VI Advance Save Map](Final-Fantasy-VI-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/final-fantasy-vi-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `7` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 99,345 B (97.0 KiB) (1.18%) | 698 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,038 B (1.0 KiB) (0.01%) | 1 |
| **Unknown** | 8,288,225 B (7.90 MiB) (98.80%) | 670 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,369 |
| **Coverage %** | **1.20%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 716 / 1,369 (52.30%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (662 · 71,584 B (69.9 KiB)) · `compress.bios-lz77` (28 · 22,252 B (21.7 KiB)) · `audio.m4a-song-table` (1 · 2,968 B (2.9 KiB)) · `compress.bios-rle` (1 · 2,055 B (2.0 KiB)) · `studio.is-asc03` (5 · 294 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003CA104` | 464,924 B (454.0 KiB) | `7.271` bits/B | 0 |
| `0x001C762C` | 415,700 B (406.0 KiB) | `7.559` bits/B | 7 |
| `0x0079F600` | 364,043 B (355.5 KiB) | `6.400` bits/B | 3 |
| `0x00548446` | 300,206 B (293.2 KiB) | `7.789` bits/B | 4 |
| `0x00253C00` | 285,216 B (278.5 KiB) | `7.369` bits/B | 0 |

- **Download Asset Map:** [`BZ6E-r0-1310f2ad3c13f544.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BZ6E-r0-1310f2ad3c13f544.asset-map.json.gz) (91,509 B (89.4 KiB))

```sh
gzip -dk BZ6E-r0-1310f2ad3c13f544.asset-map.json.gz && gbakit map verify rom.gba BZ6E-r0-1310f2ad3c13f544.asset-map.json
gbakit assets export rom.gba --asset-map BZ6E-r0-1310f2ad3c13f544.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `4` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `27` ROM pointer tables (`≥32` entries, `6` `≥200`) · `132` relative `u32` TOCs · `161` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x239dae`, `0x290184`, `0x4eaef8`, `0x534910`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

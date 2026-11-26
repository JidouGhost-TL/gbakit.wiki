# Klonoa - Empire of Dreams

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AKLE-r0-7fe0b833376b560b.html)** · **[Save Format Map](Klonoa-Empire-of-Dreams-Save-map)**

- **Full Release Title:** Klonoa - Empire of Dreams (USA)
- **Game Code / Family:** `AKLE` / `AKL`
- **Release Key:** `AKLE-r0-7fe0b833376b560b`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Klonoa - Empire of Dreams Save Map](Klonoa-Empire-of-Dreams-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/klonoa-empire-of-dreams/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `68` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V121`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 29,201 B (28.5 KiB) (0.70%) | 277 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 625,148 B (610.5 KiB) (14.90%) | 1 |
| **Unknown** | 3,539,955 B (3.38 MiB) (84.40%) | 257 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 535 |
| **Coverage %** | **15.60%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 285 / 535 (53.27%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (274 · 27,488 B (26.8 KiB)) · `audio.m4a-song-table` (1 · 1,320 B (1.3 KiB)) · `compress.bios-lz77` (1 · 201 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0018BB5C` | 1,131,740 B (1.08 MiB) | `7.928` bits/B | 0 |
| `0x002A0B49` | 343,531 B (335.5 KiB) | `7.891` bits/B | 0 |
| `0x0011902C` | 254,668 B (248.7 KiB) | `7.132` bits/B | 0 |
| `0x0032A9A4` | 248,928 B (243.1 KiB) | `7.907` bits/B | 0 |
| `0x002FBE30` | 155,244 B (151.6 KiB) | `7.912` bits/B | 0 |

- **Download Asset Map:** [`AKLE-r0-7fe0b833376b560b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AKLE-r0-7fe0b833376b560b.asset-map.json.gz) (31,632 B (30.9 KiB))

```sh
gzip -dk AKLE-r0-7fe0b833376b560b.asset-map.json.gz && gbakit map verify rom.gba AKLE-r0-7fe0b833376b560b.asset-map.json
gbakit assets export rom.gba --asset-map AKLE-r0-7fe0b833376b560b.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`3` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `19` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `6` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `32` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `69` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x18fc8c`, `0x24cf74`, `0x2b829c`, `0x2e90d8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

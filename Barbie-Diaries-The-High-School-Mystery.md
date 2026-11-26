# Barbie Diaries, The - High School Mystery

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BBIE-r0-52c2a27f914de65d.html)** · **[Save Format Map](Barbie-Diaries-The-High-School-Mystery-Save-map)**

- **Full Release Title:** Barbie Diaries, The - High School Mystery (USA)
- **Game Code / Family:** `BBIE` / `BBI`
- **Release Key:** `BBIE-r0-52c2a27f914de65d`
- **Engine / SDK Community:** `comm-031`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Barbie Diaries, The - High School Mystery Save Map](Barbie-Diaries-The-High-School-Mystery-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/barbie-diaries-the-high-school-mystery/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `353` · RLE (`0x30`): `1410` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,000,826 B (977.4 KiB) (11.93%) | 1,680 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 97,736 B (95.4 KiB) (1.17%) | 1 |
| **Unknown** | 7,290,046 B (6.95 MiB) (86.90%) | 1,487 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,168 |
| **Coverage %** | **13.10%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,752 / 3,168 (55.30%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (48 · 857,154 B (837.1 KiB)) · `gfx.gba-palette` (1,630 · 142,400 B (139.1 KiB)) · `audio.m4a-song-table` (1 · 1,080 B (1.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003B7530` | 301,604 B (294.5 KiB) | `7.456` bits/B | 0 |
| `0x00258CAC` | 280,916 B (274.3 KiB) | `6.587` bits/B | 0 |
| `0x004488A8` | 258,052 B (252.0 KiB) | `6.820` bits/B | 0 |
| `0x005BA4FC` | 253,328 B (247.4 KiB) | `5.921` bits/B | 8 |
| `0x0060AF38` | 230,176 B (224.8 KiB) | `6.042` bits/B | 0 |

- **Download Asset Map:** [`BBIE-r0-52c2a27f914de65d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BBIE-r0-52c2a27f914de65d.asset-map.json.gz) (179,001 B (174.8 KiB))

```sh
gzip -dk BBIE-r0-52c2a27f914de65d.asset-map.json.gz && gbakit map verify rom.gba BBIE-r0-52c2a27f914de65d.asset-map.json
gbakit assets export rom.gba --asset-map BBIE-r0-52c2a27f914de65d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`862` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `4` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `14` ROM pointer tables (`≥32` entries, `1` `≥200`) · `2` relative `u32` TOCs · `188` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x099a3c`, `0x477cbe`, `0x4b4084`, `0x4c92b4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

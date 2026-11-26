# Gachinko Pro Yakyuu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ANYJ-r0-a5e996830622f7f5.html)** · **[Save Format Map](Gachinko-Pro-Yakyuu-Save-map)**

- **Full Release Title:** Gachinko Pro Yakyuu (Japan)
- **Game Code / Family:** `ANYJ` / `ANY`
- **Release Key:** `ANYJ-r0-a5e996830622f7f5`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ANYJ-r0-a5e996830622f7f5-boot.png) ![Loaded](screenshots/ANYJ-r0-a5e996830622f7f5-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Gachinko Pro Yakyuu Save Map](Gachinko-Pro-Yakyuu-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/gachinko-pro-yakyuu/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V102`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 159,124 B (155.4 KiB) (1.90%) | 551 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 526,608 B (514.3 KiB) (6.28%) | 1 |
| **Unknown** | 7,702,876 B (7.35 MiB) (91.83%) | 545 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,097 |
| **Coverage %** | **8.17%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 573 / 1,097 (52.23%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (548 · 116,896 B (114.2 KiB)) · `compress.bios-rle` (1 · 39,812 B (38.9 KiB)) · `audio.m4a-song-table` (1 · 2,224 B (2.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004E6044` | 1,227,720 B (1.17 MiB) | `4.454` bits/B | 0 |
| `0x0025B2D0` | 556,352 B (543.3 KiB) | `6.388` bits/B | 0 |
| `0x00383F20` | 552,960 B (540.0 KiB) | `7.123` bits/B | 0 |
| `0x00690A68` | 519,712 B (507.5 KiB) | `4.235` bits/B | 0 |
| `0x002E5E98` | 501,608 B (489.9 KiB) | `7.114` bits/B | 0 |

- **Download Asset Map:** [`ANYJ-r0-a5e996830622f7f5.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ANYJ-r0-a5e996830622f7f5.asset-map.json.gz) (68,273 B (66.7 KiB))

```sh
gzip -dk ANYJ-r0-a5e996830622f7f5.asset-map.json.gz && gbakit map verify rom.gba ANYJ-r0-a5e996830622f7f5.asset-map.json
gbakit assets export rom.gba --asset-map ANYJ-r0-a5e996830622f7f5.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`13` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `3` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `30` ROM pointer tables (`≥32` entries, `0` `≥200`) · `26` relative `u32` TOCs · `309` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1cae5c`, `0x33f5da`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

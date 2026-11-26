# Fire Pro Wrestling 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFYE-r0-47ee453a65644fab.html)** · **[Save Format Map](Fire-Pro-Wrestling-2-Save-map)**

- **Full Release Title:** Fire Pro Wrestling 2 (USA)
- **Game Code / Family:** `AFYE` / `AFY`
- **Release Key:** `AFYE-r0-47ee453a65644fab`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AFYE-r0-47ee453a65644fab-boot.png) ![Loaded](screenshots/AFYE-r0-47ee453a65644fab-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Fire Pro Wrestling 2 Save Map](Fire-Pro-Wrestling-2-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/fire-pro-wrestling-2/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `698` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH_V126`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 99,687 B (97.4 KiB) (1.19%) | 618 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 163,884 B (160.0 KiB) (1.95%) | 1 |
| **Unknown** | 8,125,037 B (7.75 MiB) (96.86%) | 532 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,151 |
| **Coverage %** | **3.14%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 643 / 1,151 (55.86%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (613 · 94,496 B (92.3 KiB)) · `compress.bios-lz77` (3 · 3,487 B (3.4 KiB)) · `audio.m4a-song-table` (1 · 1,512 B (1.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006D0020` | 855,780 B (835.7 KiB) | `5.431` bits/B | 0 |
| `0x005CBB20` | 703,288 B (686.8 KiB) | `5.363` bits/B | 0 |
| `0x00550820` | 504,544 B (492.7 KiB) | `5.304` bits/B | 0 |
| `0x000D7510` | 460,096 B (449.3 KiB) | `7.374` bits/B | 0 |
| `0x001B0DA4` | 274,528 B (268.1 KiB) | `6.651` bits/B | 0 |

- **Download Asset Map:** [`AFYE-r0-47ee453a65644fab.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AFYE-r0-47ee453a65644fab.asset-map.json.gz) (68,113 B (66.5 KiB))

```sh
gzip -dk AFYE-r0-47ee453a65644fab.asset-map.json.gz && gbakit map verify rom.gba AFYE-r0-47ee453a65644fab.asset-map.json
gbakit assets export rom.gba --asset-map AFYE-r0-47ee453a65644fab.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,000` ASCII strings · `13` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `25` · LZ77 `0x11/12`: `62` · Huffman `0x13`: `13` · RLE `0x14/15`: `25`
- **Scene & Packaging Footprint:** `25` ROM pointer tables (`≥32` entries, `5` `≥200`) · `38` relative `u32` TOCs · `204` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x028314`, `0x0283f4`, `0x033ba8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x042008`, `0x042fa8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ccf64`, `0x0cf28e`, `0x0cfb04`, `0x0d276e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

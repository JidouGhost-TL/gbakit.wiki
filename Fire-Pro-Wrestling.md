# Fire Pro Wrestling

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFPE-r0-58afd5ced5c16adf.html)** · **[Save Format Map](Fire-Pro-Wrestling-Save-map)**

- **Full Release Title:** Fire Pro Wrestling (USA, Europe)
- **Game Code / Family:** `AFPE` / `AFP`
- **Release Key:** `AFPE-r0-58afd5ced5c16adf`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AFPE-r0-58afd5ced5c16adf-boot.png) ![Loaded](screenshots/AFPE-r0-58afd5ced5c16adf-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Fire Pro Wrestling Save Map](Fire-Pro-Wrestling-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/fire-pro-wrestling/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `713` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH_V123`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 111,778 B (109.2 KiB) (1.33%) | 422 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 28,844 B (28.2 KiB) (0.34%) | 1 |
| **Unknown** | 8,247,986 B (7.87 MiB) (98.32%) | 376 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 799 |
| **Coverage %** | **1.68%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 442 / 799 (55.32%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (419 · 70,048 B (68.4 KiB)) · `compress.bios-huffman` (1 · 41,516 B (40.5 KiB)) · `gba.rom-header` (1 · 192 B) · `compress.bios-lz77` (1 · 22 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0070110C` | 978,752 B (955.8 KiB) | `5.462` bits/B | 0 |
| `0x006200E0` | 508,752 B (496.8 KiB) | `5.290` bits/B | 0 |
| `0x00524048` | 446,480 B (436.0 KiB) | `5.531` bits/B | 0 |
| `0x002E77EC` | 445,836 B (435.4 KiB) | `6.894` bits/B | 0 |
| `0x0021922C` | 423,420 B (413.5 KiB) | `6.611` bits/B | 0 |

- **Download Asset Map:** [`AFPE-r0-58afd5ced5c16adf.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AFPE-r0-58afd5ced5c16adf.asset-map.json.gz) (53,543 B (52.3 KiB))

```sh
gzip -dk AFPE-r0-58afd5ced5c16adf.asset-map.json.gz && gbakit map verify rom.gba AFPE-r0-58afd5ced5c16adf.asset-map.json
gbakit assets export rom.gba --asset-map AFPE-r0-58afd5ced5c16adf.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`99` ASCII strings · `13` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `21` · LZ77 `0x11/12`: `33` · Huffman `0x13`: `9` · RLE `0x14/15`: `16`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `3` `≥200`) · `40` relative `u32` TOCs · `228` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x029b30`, `0x029c10`, `0x040168` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x044ec4`, `0x045e64`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ed382`, `0x18de86`, `0x1daa20`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

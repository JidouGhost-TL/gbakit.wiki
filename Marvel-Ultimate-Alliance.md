# Marvel - Ultimate Alliance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B4ME-r0-8dd28ec9cfe93a64.html)** · **[Save Format Map](Marvel-Ultimate-Alliance-Save-map)**

- **Full Release Title:** Marvel - Ultimate Alliance (USA)
- **Game Code / Family:** `B4ME` / `B4M`
- **Release Key:** `B4ME-r0-8dd28ec9cfe93a64`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/B4ME-r0-8dd28ec9cfe93a64-boot.png) ![Loaded](screenshots/B4ME-r0-8dd28ec9cfe93a64-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Marvel - Ultimate Alliance Save Map](Marvel-Ultimate-Alliance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/marvel-ultimate-alliance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 427,838 B (417.8 KiB) (5.10%) | 402 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 63,828 B (62.3 KiB) (0.76%) | 1 |
| **Unknown** | 7,896,942 B (7.53 MiB) (94.14%) | 385 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 788 |
| **Coverage %** | **5.86%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 410 / 788 (52.03%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (52 · 338,238 B (330.3 KiB)) · `gfx.gba-palette` (349 · 89,408 B (87.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002DE110` | 737,016 B (719.7 KiB) | `7.058` bits/B | 0 |
| `0x00471B28` | 599,048 B (585.0 KiB) | `6.369` bits/B | 0 |
| `0x001F72F0` | 496,432 B (484.8 KiB) | `2.713` bits/B | 0 |
| `0x00504130` | 468,432 B (457.5 KiB) | `5.325` bits/B | 0 |
| `0x00410860` | 393,148 B (383.9 KiB) | `6.822` bits/B | 0 |

- **Download Asset Map:** [`B4ME-r0-8dd28ec9cfe93a64.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B4ME-r0-8dd28ec9cfe93a64.asset-map.json.gz) (50,907 B (49.7 KiB))

```sh
gzip -dk B4ME-r0-8dd28ec9cfe93a64.asset-map.json.gz && gbakit map verify rom.gba B4ME-r0-8dd28ec9cfe93a64.asset-map.json
gbakit assets export rom.gba --asset-map B4ME-r0-8dd28ec9cfe93a64.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,249` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `29` ROM pointer tables (`≥32` entries, `1` `≥200`) · `9` relative `u32` TOCs · `777` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x308ca6`, `0x35fbc0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Advance GTA

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AG7J-r0-07bb59b8243c7c86.html)** · **[Save Format Map](Advance-GTA-Save-map)**

- **Full Release Title:** Advance GTA (Japan) (En)
- **Game Code / Family:** `AG7J` / `AG7`
- **Release Key:** `AG7J-r0-07bb59b8243c7c86`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AG7J-r0-07bb59b8243c7c86-boot.png) ![Loaded](screenshots/AG7J-r0-07bb59b8243c7c86-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Advance GTA Save Map](Advance-GTA-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/advance-gta/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `209` · RLE (`0x30`): `2` · Compressed Pointer Tables: `1` · SDK Save Tags: `SRAM_V110`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AG7J` (`AG7J-r1-e17570f50d930158`, header family `AG7`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 63,362 B (61.9 KiB) (0.76%) | 214 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,047,560 B (1023.0 KiB) (12.49%) | 1 |
| **Unknown** | 7,277,686 B (6.94 MiB) (86.76%) | 203 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 418 |
| **Coverage %** | **13.24%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 223 / 418 (53.35%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (5 · 39,802 B (38.9 KiB)) · `gfx.gba-palette` (207 · 22,944 B (22.4 KiB)) · `audio.m4a-song-table` (1 · 424 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0043FE38` | 1,056,712 B (1.01 MiB) | `6.662` bits/B | 0 |
| `0x00541E20` | 1,037,292 B (1013.0 KiB) | `6.689` bits/B | 0 |
| `0x00320340` | 467,088 B (456.1 KiB) | `6.716` bits/B | 0 |
| `0x003E0564` | 391,348 B (382.2 KiB) | `6.558` bits/B | 0 |
| `0x003923F0` | 319,828 B (312.3 KiB) | `6.671` bits/B | 0 |

- **Download Asset Map:** [`AG7J-r1-e17570f50d930158.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AG7J-r1-e17570f50d930158.asset-map.json.gz) (28,726 B (28.1 KiB))

```sh
gzip -dk AG7J-r1-e17570f50d930158.asset-map.json.gz && gbakit map verify rom.gba AG7J-r1-e17570f50d930158.asset-map.json
gbakit assets export rom.gba --asset-map AG7J-r1-e17570f50d930158.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `34` · Huffman `0x13`: `8` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `0` `≥200`) · `62` relative `u32` TOCs · `137` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x27d746`, `0x356d36`, `0x361afe`, `0x3dd702`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

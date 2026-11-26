# Star Wars Trilogy - Apprentice of the Force

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BCKE-r0-3c75c4326997a923.html)** · **[Save Format Map](Star-Wars-Trilogy-Apprentice-of-the-Force-Save-map)**

- **Full Release Title:** Star Wars Trilogy - Apprentice of the Force (USA) (Beta)
- **Game Code / Family:** `BCKE` / `BCK`
- **Release Key:** `BCKE-r0-3c75c4326997a923`
- **Engine / SDK Community:** `comm-019`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BCKE-r0-3c75c4326997a923-boot.png) ![Loaded](screenshots/BCKE-r0-3c75c4326997a923-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Star Wars Trilogy - Apprentice of the Force Save Map](Star-Wars-Trilogy-Apprentice-of-the-Force-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/star-wars-trilogy-apprentice-of-the-force/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `83` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BCKE` (`BCKE-r0-eaea569052f76aaa`, header family `BCK`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 194,763 B (190.2 KiB) (2.32%) | 2,453 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 314,088 B (306.7 KiB) (3.74%) | 1 |
| **Unknown** | 7,879,757 B (7.51 MiB) (93.93%) | 1,964 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,418 |
| **Coverage %** | **6.07%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,680 / 4,418 (60.66%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,450 · 96,640 B (94.4 KiB)) · `compress.bios-rle` (1 · 95,731 B (93.5 KiB)) · `audio.m4a-song-table` (1 · 2,200 B (2.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000E1CF0` | 7,149,608 B (6.82 MiB) | `6.937` bits/B | 8 |
| `0x000D2700` | 60,760 B (59.3 KiB) | `4.085` bits/B | 0 |
| `0x00020824` | 47,080 B (46.0 KiB) | `6.356` bits/B | 0 |
| `0x000384A4` | 47,024 B (45.9 KiB) | `6.352` bits/B | 0 |
| `0x00043C74` | 46,956 B (45.9 KiB) | `6.515` bits/B | 0 |

- **Download Asset Map:** [`BCKE-r0-eaea569052f76aaa.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BCKE-r0-eaea569052f76aaa.asset-map.json.gz) (244,479 B (238.7 KiB))

```sh
gzip -dk BCKE-r0-eaea569052f76aaa.asset-map.json.gz && gbakit map verify rom.gba BCKE-r0-eaea569052f76aaa.asset-map.json
gbakit assets export rom.gba --asset-map BCKE-r0-eaea569052f76aaa.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`3,211` ASCII strings · `7` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `39` · Huffman `0x13`: `14` · RLE `0x14/15`: `37`
- **Scene & Packaging Footprint:** `68` ROM pointer tables (`≥32` entries, `10` `≥200`) · `16` relative `u32` TOCs · `237` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f88b6`, `0x0fe260`, `0x15f17c`, `0x1767e0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

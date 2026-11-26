# SimCity 2000

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A5CE-r0-02a951f2918e1305.html)** · **[Save Format Map](SimCity-2000-Save-map)**

- **Full Release Title:** SimCity 2000 (USA)
- **Game Code / Family:** `A5CE` / `A5C`
- **Release Key:** `A5CE-r0-02a951f2918e1305`
- **Engine / SDK Community:** `comm-017`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A5CE-r0-02a951f2918e1305-boot.png) ![Live VRAM Tiles](screenshots/A5CE-r0-02a951f2918e1305-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[SimCity 2000 Save Map](SimCity-2000-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/simcity-2000/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `41` · RLE (`0x30`): `0` · Compressed Pointer Tables: `3` · SDK Save Tags: `EEPROM_V124`
- **Live mGBA VRAM/PRAM Probe (600f):** `298` non-zero tiles · `5` active palettes · VRAM ROM matches: `0/39` · PRAM ROM matches: `1/1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `A5CE` (`A5CE-r1-28c675ee8995416f`, header family `A5C`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 188,020 B (183.6 KiB) (4.48%) | 1,098 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 291,520 B (284.7 KiB) (6.95%) | 1 |
| **Unknown** | 3,714,764 B (3.54 MiB) (88.57%) | 939 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,038 |
| **Coverage %** | **11.43%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,147 / 2,038 (56.28%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (41 · 132,436 B (129.3 KiB)) · `gfx.gba-palette` (1,056 · 55,392 B (54.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00272C74` | 382,132 B (373.2 KiB) | `2.542` bits/B | 0 |
| `0x00012B38` | 324,348 B (316.7 KiB) | `6.365` bits/B | 0 |
| `0x002D0148` | 286,220 B (279.5 KiB) | `2.489` bits/B | 0 |
| `0x0033DF10` | 251,500 B (245.6 KiB) | `7.101` bits/B | 0 |
| `0x0024437C` | 183,800 B (179.5 KiB) | `2.635` bits/B | 0 |

- **Download Asset Map:** [`A5CE-r1-28c675ee8995416f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A5CE-r1-28c675ee8995416f.asset-map.json.gz) (119,733 B (116.9 KiB))

```sh
gzip -dk A5CE-r1-28c675ee8995416f.asset-map.json.gz && gbakit map verify rom.gba A5CE-r1-28c675ee8995416f.asset-map.json
gbakit assets export rom.gba --asset-map A5CE-r1-28c675ee8995416f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,302` ASCII strings · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `42` ROM pointer tables (`≥32` entries, `17` `≥200`) · `1` relative `u32` TOCs · `183` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0b2f80`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1d1b06`, `0x35541c`, `0x36f552`, `0x372746`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

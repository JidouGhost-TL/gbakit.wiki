# Disney Princess - Royal Adventure

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BQNP-r0-1225bb8a19f842aa.html)** · **[Save Format Map](Disney-Princess-Royal-Adventure-Save-map)**

- **Full Release Title:** Disney Princess - Royal Adventure (Europe) (En,Fr,De)
- **Game Code / Family:** `BQNP` / `BQN`
- **Release Key:** `BQNP-r0-1225bb8a19f842aa`
- **Engine / SDK Community:** `comm-088`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BQNP-r0-1225bb8a19f842aa-boot.png) ![Loaded](screenshots/BQNP-r0-1225bb8a19f842aa-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Disney Princess - Royal Adventure Save Map](Disney-Princess-Royal-Adventure-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/disney-princess-royal-adventure/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BQNE` (`BQNE-r0-c9f67fbf3853fd0d`, header family `BQN`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,830,913 B (2.70 MiB) (33.75%) | 1,976 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,948,680 B (2.81 MiB) (35.15%) | 1 |
| **Unknown** | 2,609,015 B (2.49 MiB) (31.10%) | 1,625 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,602 |
| **Coverage %** | **68.90%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,072 / 3,602 (57.52%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (542 · 2,671,585 B (2.55 MiB)) · `gfx.gba-palette` (1,433 · 159,136 B (155.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000BE2B4` | 1,364,880 B (1.30 MiB) | `5.998` bits/B | 1 |
| `0x0023C308` | 114,712 B (112.0 KiB) | `0.424` bits/B | 0 |
| `0x0008561C` | 99,840 B (97.5 KiB) | `1.050` bits/B | 4 |
| `0x0006835C` | 97,936 B (95.6 KiB) | `0.580` bits/B | 4 |
| `0x0002C8CC` | 81,976 B (80.1 KiB) | `2.739` bits/B | 0 |

- **Download Asset Map:** [`BQNE-r0-c9f67fbf3853fd0d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BQNE-r0-c9f67fbf3853fd0d.asset-map.json.gz) (148,734 B (145.2 KiB))

```sh
gzip -dk BQNE-r0-c9f67fbf3853fd0d.asset-map.json.gz && gbakit map verify rom.gba BQNE-r0-c9f67fbf3853fd0d.asset-map.json
gbakit assets export rom.gba --asset-map BQNE-r0-c9f67fbf3853fd0d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`816` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `6` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `14` ROM pointer tables (`≥32` entries, `5` `≥200`) · `0` relative `u32` TOCs · `79` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1c7c8e`, `0x1dcf14`, `0x2a4e74`, `0x2ddbc2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

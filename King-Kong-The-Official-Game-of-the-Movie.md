# King Kong - The Official Game of the Movie

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKQP-r0-5cf9f744d23bb10c.html)** · **[Save Format Map](King-Kong-The-Official-Game-of-the-Movie-Save-map)**

- **Full Release Title:** King Kong - The Official Game of the Movie (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `BKQP` / `BKQ`
- **Release Key:** `BKQP-r0-5cf9f744d23bb10c`
- **Engine / SDK Community:** `comm-019`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BKQP-r0-5cf9f744d23bb10c-boot.png) ![Loaded](screenshots/BKQP-r0-5cf9f744d23bb10c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[King Kong - The Official Game of the Movie Save Map](King-Kong-The-Official-Game-of-the-Movie-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/king-kong-the-official-game-of-the-movie/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BKQE` (`BKQE-r0-1ffad9378e1bac39`, header family `BKQ`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 126,951 B (124.0 KiB) (1.51%) | 1,701 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 371,316 B (362.6 KiB) (4.43%) | 1 |
| **Unknown** | 7,890,341 B (7.52 MiB) (94.06%) | 1,434 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,136 |
| **Coverage %** | **5.94%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,839 / 3,136 (58.64%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,695 · 99,360 B (97.0 KiB)) · `compress.bios-lz77` (3 · 24,939 B (24.4 KiB)) · `audio.m4a-song-table` (1 · 2,040 B (2.0 KiB)) · `compress.bios-huffman` (1 · 420 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00565464` | 2,359,592 B (2.25 MiB) | `6.920` bits/B | 0 |
| `0x003606EC` | 1,538,324 B (1.47 MiB) | `6.645` bits/B | 0 |
| `0x00256078` | 512,656 B (500.6 KiB) | `5.453` bits/B | 0 |
| `0x002D3328` | 492,264 B (480.7 KiB) | `4.527` bits/B | 0 |
| `0x00110F2C` | 325,300 B (317.7 KiB) | `6.352` bits/B | 0 |

- **Download Asset Map:** [`BKQE-r0-1ffad9378e1bac39.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BKQE-r0-1ffad9378e1bac39.asset-map.json.gz) (191,658 B (187.2 KiB))

```sh
gzip -dk BKQE-r0-1ffad9378e1bac39.asset-map.json.gz && gbakit map verify rom.gba BKQE-r0-1ffad9378e1bac39.asset-map.json
gbakit assets export rom.gba --asset-map BKQE-r0-1ffad9378e1bac39.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,783` ASCII strings · `44` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `4` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `14` ROM pointer tables (`≥32` entries, `2` `≥200`) · `39` relative `u32` TOCs · `330` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1514a0`, `0x151cb6`, `0x1a6ca8`, `0x1cb23e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

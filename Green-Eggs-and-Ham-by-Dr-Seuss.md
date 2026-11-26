# Green Eggs and Ham by Dr. Seuss

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BUSE-r0-47d822b098cf1808.html)** · **[Save Format Map](Green-Eggs-and-Ham-by-Dr-Seuss-Save-map)**

- **Full Release Title:** Green Eggs and Ham by Dr. Seuss (USA)
- **Game Code / Family:** `BUSE` / `BUS`
- **Release Key:** `BUSE-r0-47d822b098cf1808`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BUSE-r0-47d822b098cf1808-boot.png) ![Loaded](screenshots/BUSE-r0-47d822b098cf1808-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Green Eggs and Ham by Dr. Seuss Save Map](Green-Eggs-and-Ham-by-Dr-Seuss-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/green-eggs-and-ham-by-dr-seuss/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `98` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 866,820 B (846.5 KiB) (20.67%) | 1,466 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 500,880 B (489.1 KiB) (11.94%) | 1 |
| **Unknown** | 2,826,604 B (2.70 MiB) (67.39%) | 1,227 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,694 |
| **Coverage %** | **32.61%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,575 / 2,694 (58.46%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (120 · 441,443 B (431.1 KiB)) · `audio.musyx-sample` (41 · 258,657 B (252.6 KiB)) · `gfx.gba-palette` (1,304 · 166,528 B (162.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0004011C` | 157,144 B (153.5 KiB) | `6.350` bits/B | 0 |
| `0x00360A1C` | 151,892 B (148.3 KiB) | `0.312` bits/B | 0 |
| `0x00018B24` | 117,024 B (114.3 KiB) | `6.394` bits/B | 0 |
| `0x00066DDC` | 70,944 B (69.3 KiB) | `6.611` bits/B | 0 |
| `0x00035464` | 44,184 B (43.1 KiB) | `6.202` bits/B | 0 |

- **Download Asset Map:** [`BUSE-r0-47d822b098cf1808.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BUSE-r0-47d822b098cf1808.asset-map.json.gz) (148,012 B (144.5 KiB))

```sh
gzip -dk BUSE-r0-47d822b098cf1808.asset-map.json.gz && gbakit map verify rom.gba BUSE-r0-47d822b098cf1808.asset-map.json
gbakit assets export rom.gba --asset-map BUSE-r0-47d822b098cf1808.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`172` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `27` · Huffman `0x13`: `10` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `1` `≥200`) · `2` relative `u32` TOCs · `328` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0aaef6`, `0x187d10`, `0x1c81b0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

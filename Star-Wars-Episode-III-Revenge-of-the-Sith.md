# Star Wars - Episode III - Revenge of the Sith

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BE3E-r0-04f247311ad968e2.html)** · **[Save Format Map](Star-Wars-Episode-III-Revenge-of-the-Sith-Save-map)**

- **Full Release Title:** Star Wars - Episode III - Revenge of the Sith (USA) (En,Fr,Es)
- **Game Code / Family:** `BE3E` / `BE3`
- **Release Key:** `BE3E-r0-04f247311ad968e2`
- **Engine / SDK Community:** `comm-019`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BE3E-r0-04f247311ad968e2-boot.png) ![Loaded](screenshots/BE3E-r0-04f247311ad968e2-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Star Wars - Episode III - Revenge of the Sith Save Map](Star-Wars-Episode-III-Revenge-of-the-Sith-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/star-wars-episode-iii-revenge-of-the-sith/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `73` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 87,704 B (85.6 KiB) (1.05%) | 1,915 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 260,800 B (254.7 KiB) (3.11%) | 1 |
| **Unknown** | 8,040,104 B (7.67 MiB) (95.85%) | 1,688 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,604 |
| **Coverage %** | **4.15%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,051 / 3,604 (56.91%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,912 · 84,224 B (82.2 KiB)) · `audio.m4a-song-table` (1 · 1,704 B (1.7 KiB)) · `compress.bios-huffman` (1 · 1,584 B (1.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0010D814` | 7,023,916 B (6.70 MiB) | `6.556` bits/B | 8 |
| `0x000D86E0` | 215,692 B (210.6 KiB) | `4.917` bits/B | 0 |
| `0x0008FD14` | 86,588 B (84.6 KiB) | `6.685` bits/B | 0 |
| `0x00061684` | 77,644 B (75.8 KiB) | `6.626` bits/B | 1 |
| `0x00020A2C` | 60,612 B (59.2 KiB) | `6.413` bits/B | 0 |

- **Download Asset Map:** [`BE3E-r0-04f247311ad968e2.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BE3E-r0-04f247311ad968e2.asset-map.json.gz) (220,523 B (215.4 KiB))

```sh
gzip -dk BE3E-r0-04f247311ad968e2.asset-map.json.gz && gbakit map verify rom.gba BE3E-r0-04f247311ad968e2.asset-map.json
gbakit assets export rom.gba --asset-map BE3E-r0-04f247311ad968e2.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`3,695` ASCII strings · `46` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `29` · Huffman `0x13`: `12` · RLE `0x14/15`: `24`
- **Scene & Packaging Footprint:** `62` ROM pointer tables (`≥32` entries, `8` `≥200`) · `58` relative `u32` TOCs · `396` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x133902`, `0x136bfe`, `0x13ca60`, `0x1b96d0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

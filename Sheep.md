# Sheep

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AEPP-r0-d76908c941ec3495.html)** · **[Save Format Map](Sheep-Save-map)**

- **Full Release Title:** Sheep (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AEPP` / `AEP`
- **Release Key:** `AEPP-r0-d76908c941ec3495`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AEPP-r0-d76908c941ec3495-boot.png) ![Loaded](screenshots/AEPP-r0-d76908c941ec3495-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sheep Save Map](Sheep-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sheep/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `16` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 256,242 B (250.2 KiB) (6.11%) | 1,194 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 26,996 B (26.4 KiB) (0.64%) | 1 |
| **Unknown** | 3,911,066 B (3.73 MiB) (93.25%) | 1,060 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,255 |
| **Coverage %** | **6.75%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,264 / 2,255 (56.05%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (17 · 147,354 B (143.9 KiB)) · `gfx.gba-palette` (1,175 · 108,160 B (105.6 KiB)) · `audio.m4a-song-table` (1 · 536 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00091A10` | 1,097,204 B (1.05 MiB) | `7.852` bits/B | 0 |
| `0x002CF4BC` | 1,007,856 B (984.2 KiB) | `7.861` bits/B | 0 |
| `0x0020A17C` | 332,448 B (324.7 KiB) | `6.534` bits/B | 0 |
| `0x00280284` | 198,600 B (193.9 KiB) | `6.057` bits/B | 0 |
| `0x0025B43C` | 116,536 B (113.8 KiB) | `4.205` bits/B | 0 |

- **Download Asset Map:** [`AEPP-r0-d76908c941ec3495.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AEPP-r0-d76908c941ec3495.asset-map.json.gz) (137,835 B (134.6 KiB))

```sh
gzip -dk AEPP-r0-d76908c941ec3495.asset-map.json.gz && gbakit map verify rom.gba AEPP-r0-d76908c941ec3495.asset-map.json
gbakit assets export rom.gba --asset-map AEPP-r0-d76908c941ec3495.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`849` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `38` · Huffman `0x13`: `4` · RLE `0x14/15`: `23`
- **Scene & Packaging Footprint:** `49` ROM pointer tables (`≥32` entries, `10` `≥200`) · `10` relative `u32` TOCs · `120` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b03bc`, `0x0f65a0`, `0x0fa108`, `0x141330`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

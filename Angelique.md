# Angelique

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AAGJ-r0-2848bd6bb017d2a8.html)** · **[Save Format Map](Angelique-Save-map)**

- **Full Release Title:** Angelique (Japan)
- **Game Code / Family:** `AAGJ` / `AAG`
- **Release Key:** `AAGJ-r0-2848bd6bb017d2a8`
- **Engine / SDK Community:** `comm-013`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AAGJ-r0-2848bd6bb017d2a8-boot.png) ![Loaded](screenshots/AAGJ-r0-2848bd6bb017d2a8-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Angelique Save Map](Angelique-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/angelique/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1072` · RLE (`0x30`): `0` · Compressed Pointer Tables: `9` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,405,689 B (1.34 MiB) (33.51%) | 1,327 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 355,095 B (346.8 KiB) (8.47%) | 1 |
| **Unknown** | 2,433,520 B (2.32 MiB) (58.02%) | 987 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,315 |
| **Coverage %** | **41.98%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,368 / 2,315 (59.09%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,091 · 1,364,857 B (1.30 MiB)) · `gfx.gba-palette` (235 · 40,640 B (39.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00101620` | 526,072 B (513.7 KiB) | `6.481` bits/B | 0 |
| `0x0006021C` | 330,996 B (323.2 KiB) | `6.649` bits/B | 0 |
| `0x000B0F30` | 261,344 B (255.2 KiB) | `6.425` bits/B | 0 |
| `0x0023B97C` | 114,864 B (112.2 KiB) | `5.462` bits/B | 0 |
| `0x00257A4C` | 112,744 B (110.1 KiB) | `5.491` bits/B | 0 |

- **Download Asset Map:** [`AAGJ-r0-2848bd6bb017d2a8.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AAGJ-r0-2848bd6bb017d2a8.asset-map.json.gz) (109,498 B (106.9 KiB))

```sh
gzip -dk AAGJ-r0-2848bd6bb017d2a8.asset-map.json.gz && gbakit map verify rom.gba AAGJ-r0-2848bd6bb017d2a8.asset-map.json
gbakit assets export rom.gba --asset-map AAGJ-r0-2848bd6bb017d2a8.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `19` · LZ77 `0x11/12`: `34` · Huffman `0x13`: `13` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `26` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `121` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x39c794`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0941bc`, `0x094f98`, `0x09aeda`, `0x28b802`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

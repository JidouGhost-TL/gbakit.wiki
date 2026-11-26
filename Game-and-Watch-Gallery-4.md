# Game & Watch Gallery 4

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AQWE-r0-8166a4d8a307999d.html)** · **[Save Format Map](Game-and-Watch-Gallery-4-Save-map)**

- **Full Release Title:** Game & Watch Gallery 4 (USA)
- **Game Code / Family:** `AQWE` / `AQW`
- **Release Key:** `AQWE-r0-8166a4d8a307999d`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AQWE-r0-8166a4d8a307999d-boot.png) ![Loaded](screenshots/AQWE-r0-8166a4d8a307999d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Game & Watch Gallery 4 Save Map](Game-and-Watch-Gallery-4-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/game-and-watch-gallery-4/game-and-watch-gallery-4.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/game-and-watch-gallery-4/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `20` · **Caller Chains:** `5` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,500,261 B (1.43 MiB) (35.77%) | 1,087 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 58,512 B (57.1 KiB) (1.40%) | 1 |
| **Unknown** | 2,635,531 B (2.51 MiB) (62.84%) | 941 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,029 |
| **Coverage %** | **37.16%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,130 / 2,029 (55.69%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (557 · 1,382,037 B (1.32 MiB)) · `rom.multiboot` (4 · 75,632 B (73.9 KiB)) · `gfx.gba-palette` (524 · 38,848 B (37.9 KiB)) · `audio.m4a-song-table` (1 · 3,552 B (3.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0012EADC` | 268,416 B (262.1 KiB) | `7.239` bits/B | 0 |
| `0x00171334` | 145,428 B (142.0 KiB) | `6.749` bits/B | 0 |
| `0x000F0830` | 132,316 B (129.2 KiB) | `6.926` bits/B | 0 |
| `0x000D5C64` | 109,484 B (106.9 KiB) | `6.902` bits/B | 8 |
| `0x001CC75C` | 98,224 B (95.9 KiB) | `6.914` bits/B | 2 |

- **Download Asset Map:** [`AQWE-r0-8166a4d8a307999d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AQWE-r0-8166a4d8a307999d.asset-map.json.gz) (105,862 B (103.4 KiB))

```sh
gzip -dk AQWE-r0-8166a4d8a307999d.asset-map.json.gz && gbakit map verify rom.gba AQWE-r0-8166a4d8a307999d.asset-map.json
gbakit assets export rom.gba --asset-map AQWE-r0-8166a4d8a307999d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII · custom 1-byte charmap (base 'A' = 0xa1) (`8` ASCII strings · `1` Shift-JIS runs · `2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `18` · LZ77 `0x11/12`: `27` · Huffman `0x13`: `19` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `56` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `300` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01517c`, `0x0151d8`, `0x0155a4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x015298`, `0x0152fc`, `0x015368`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x050658`, `0x0c3e16`, `0x129aee`, `0x1300ae`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

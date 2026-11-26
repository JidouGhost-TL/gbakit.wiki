# Chocobo Land - A Game of Dice

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A5BJ-r0-cb422870fe58a442.html)** · **[Save Format Map](Chocobo-Land-A-Game-of-Dice-Save-map)**

- **Full Release Title:** Chocobo Land - A Game of Dice (Japan)
- **Game Code / Family:** `A5BJ` / `A5B`
- **Release Key:** `A5BJ-r0-cb422870fe58a442`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A5BJ-r0-cb422870fe58a442-boot.png) ![Loaded](screenshots/A5BJ-r0-cb422870fe58a442-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Chocobo Land - A Game of Dice Save Map](Chocobo-Land-A-Game-of-Dice-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/chocobo-land-a-game-of-dice/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,897,970 B (1.81 MiB) (22.63%) | 1,280 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 204,552 B (199.8 KiB) (2.44%) | 1 |
| **Unknown** | 6,286,086 B (5.99 MiB) (74.94%) | 1,137 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,418 |
| **Coverage %** | **25.06%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,309 / 2,418 (54.14%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (437 · 1,542,684 B (1.47 MiB)) · `studio.is-asc03` (1 · 232,766 B (227.3 KiB)) · `gfx.gba-palette` (840 · 119,520 B (116.7 KiB)) · `audio.m4a-song-table` (1 · 2,808 B (2.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00680920` | 1,352,948 B (1.29 MiB) | `6.770` bits/B | 0 |
| `0x005BBA6C` | 681,928 B (665.9 KiB) | `6.408` bits/B | 0 |
| `0x0049625C` | 583,860 B (570.2 KiB) | `6.370` bits/B | 0 |
| `0x00415C60` | 525,788 B (513.5 KiB) | `6.733` bits/B | 0 |
| `0x00524B30` | 367,528 B (358.9 KiB) | `6.751` bits/B | 0 |

- **Download Asset Map:** [`A5BJ-r0-cb422870fe58a442.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A5BJ-r0-cb422870fe58a442.asset-map.json.gz) (139,475 B (136.2 KiB))

```sh
gzip -dk A5BJ-r0-cb422870fe58a442.asset-map.json.gz && gbakit map verify rom.gba A5BJ-r0-cb422870fe58a442.asset-map.json
gbakit assets export rom.gba --asset-map A5BJ-r0-cb422870fe58a442.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`14` ASCII strings · `11` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `28` · LZ77 `0x11/12`: `34` · Huffman `0x13`: `22` · RLE `0x14/15`: `21`
- **Scene & Packaging Footprint:** `21` ROM pointer tables (`≥32` entries, `2` `≥200`) · `12` relative `u32` TOCs · `203` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04de98`, `0x12b51e`, `0x13a1a6`, `0x168afc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

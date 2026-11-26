# Zooo - Action Puzzle Game

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMZP-r0-a63b6ee26bd341c3.html)** · **[Save Format Map](Zooo-Action-Puzzle-Game-Save-map)**

- **Full Release Title:** Zooo - Action Puzzle Game (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BMZP` / `BMZ`
- **Release Key:** `BMZP-r0-a63b6ee26bd341c3`
- **Engine / SDK Community:** `comm-057`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BMZP-r0-a63b6ee26bd341c3-boot.png) ![Loaded](screenshots/BMZP-r0-a63b6ee26bd341c3-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Zooo - Action Puzzle Game Save Map](Zooo-Action-Puzzle-Game-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/zooo-action-puzzle-game/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2936` · RLE (`0x30`): `0` · Compressed Pointer Tables: `39` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 7,658,542 B (7.30 MiB) (91.30%) | 3,036 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 730,066 B (713.0 KiB) (8.70%) | 2,380 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 5,416 |
| **Coverage %** | **91.30%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,068 / 5,416 (56.65%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 6,144,416 B (5.86 MiB)) · `compress.bios-lz77` (2,262 · 1,291,094 B (1.23 MiB)) · `gfx.gba-palette` (771 · 220,512 B (215.3 KiB)) · `audio.m4a-song-table` (1 · 2,328 B (2.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0019A1C8` | 217,984 B (212.9 KiB) | `2.171` bits/B | 1 |
| `0x001FAF43` | 165,377 B (161.5 KiB) | `5.844` bits/B | 0 |
| `0x00015408` | 40,064 B (39.1 KiB) | `6.486` bits/B | 0 |
| `0x00009E50` | 27,824 B (27.2 KiB) | `6.534` bits/B | 0 |
| `0x000217B0` | 23,436 B (22.9 KiB) | `6.630` bits/B | 0 |

- **Download Asset Map:** [`BMZP-r0-a63b6ee26bd341c3.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BMZP-r0-a63b6ee26bd341c3.asset-map.json.gz) (255,790 B (249.8 KiB))

```sh
gzip -dk BMZP-r0-a63b6ee26bd341c3.asset-map.json.gz && gbakit map verify rom.gba BMZP-r0-a63b6ee26bd341c3.asset-map.json
gbakit assets export rom.gba --asset-map BMZP-r0-a63b6ee26bd341c3.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `20` · LZ77 `0x11/12`: `44` · Huffman `0x13`: `11` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `24` ROM pointer tables (`≥32` entries, `4` `≥200`) · `2` relative `u32` TOCs · `147` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06580e`, `0x105ba6`, `0x3a4094`, `0x491648`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

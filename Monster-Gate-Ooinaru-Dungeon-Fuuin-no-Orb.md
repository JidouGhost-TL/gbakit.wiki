# Monster Gate - Ooinaru Dungeon - Fuuin no Orb

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A6GJ-r0-94c4ff4eb0a63232.html)** · **[Save Format Map](Monster-Gate-Ooinaru-Dungeon-Fuuin-no-Orb-Save-map)**

- **Full Release Title:** Monster Gate - Ooinaru Dungeon - Fuuin no Orb (Japan)
- **Game Code / Family:** `A6GJ` / `A6G`
- **Release Key:** `A6GJ-r0-94c4ff4eb0a63232`
- **Engine / SDK Community:** `comm-052`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A6GJ-r0-94c4ff4eb0a63232-boot.png) ![Live VRAM Tiles](screenshots/A6GJ-r0-94c4ff4eb0a63232-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Monster Gate - Ooinaru Dungeon - Fuuin no Orb Save Map](Monster-Gate-Ooinaru-Dungeon-Fuuin-no-Orb-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/monster-gate-ooinaru-dungeon-fuuin-no-orb/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V102`
- **Live mGBA VRAM/PRAM Probe (600f):** `1489` non-zero tiles · `9` active palettes · VRAM ROM matches: `180/181` · PRAM ROM matches: `1/1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 273,528 B (267.1 KiB) (3.26%) | 2,572 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 473,064 B (462.0 KiB) (5.64%) | 1 |
| **Unknown** | 7,642,016 B (7.29 MiB) (91.10%) | 2,512 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 5,085 |
| **Coverage %** | **8.90%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,835 / 5,085 (55.75%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,569 · 260,288 B (254.2 KiB)) · `rom.multiboot` (1 · 8,096 B (7.9 KiB)) · `audio.m4a-song-table` (1 · 4,952 B (4.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002BB728` | 282,848 B (276.2 KiB) | `7.168` bits/B | 8 |
| `0x00322508` | 282,560 B (275.9 KiB) | `6.813` bits/B | 0 |
| `0x00754F58` | 227,520 B (222.2 KiB) | `6.470` bits/B | 4 |
| `0x00036678` | 182,712 B (178.4 KiB) | `6.694` bits/B | 0 |
| `0x00013C48` | 141,840 B (138.5 KiB) | `6.696` bits/B | 0 |

- **Download Asset Map:** [`A6GJ-r0-94c4ff4eb0a63232.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A6GJ-r0-94c4ff4eb0a63232.asset-map.json.gz) (308,599 B (301.4 KiB))

```sh
gzip -dk A6GJ-r0-94c4ff4eb0a63232.asset-map.json.gz && gbakit map verify rom.gba A6GJ-r0-94c4ff4eb0a63232.asset-map.json
gbakit assets export rom.gba --asset-map A6GJ-r0-94c4ff4eb0a63232.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`44` ASCII strings · `5` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `3` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `47` ROM pointer tables (`≥32` entries, `6` `≥200`) · `1` relative `u32` TOCs · `492` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0027ec`, `0x002848`, `0x002944` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002c64`, `0x0051b4`, `0x0052e8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x094fda`, `0x1dcb56`, `0x1dcbba`, `0x1dcbbe`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

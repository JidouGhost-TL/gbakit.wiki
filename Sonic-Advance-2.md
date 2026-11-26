# Sonic Advance 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2NE-r0-f2b7a3329401a027.html)**

- **Full Release Title:** Sonic Advance 2 (USA) (En,Ja,Fr,De,Es,It)
- **Game Code / Family:** `A2NE` / `A2N`
- **Release Key:** `A2NE-r0-f2b7a3329401a027`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/A2NE-r0-f2b7a3329401a027-boot.png) ![Live VRAM Tiles](screenshots/A2NE-r0-f2b7a3329401a027-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `14` · RLE (`0x30`): `41` · Compressed Pointer Tables: `3` · SDK Save Tags: `FLASH512_V130`
- **Live mGBA VRAM/PRAM Probe (600f):** `49` non-zero tiles · `8` active palettes · VRAM ROM matches: `1/6` · PRAM ROM matches: `0/1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 779,681 B (761.4 KiB) (4.65%) | 1,337 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,316,112 B (3.16 MiB) (19.77%) | 1 |
| **Unknown** | 12,681,423 B (12.09 MiB) (75.59%) | 1,278 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,616 |
| **Coverage %** | **24.41%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,427 / 2,616 (54.55%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (9 · 329,299 B (321.6 KiB)) · `gfx.gba-palette` (1,228 · 226,976 B (221.7 KiB)) · `compress.bios-huffman` (1 · 114,454 B (111.8 KiB)) · `compress.bios-rle` (96 · 92,084 B (89.9 KiB)) · `rom.multiboot` (1 · 12,620 B (12.3 KiB)) · `audio.m4a-song-table` (1 · 4,056 B (4.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00AEA7A8` | 858,820 B (838.7 KiB) | `6.588` bits/B | 0 |
| `0x00200830` | 854,704 B (834.7 KiB) | `2.802` bits/B | 0 |
| `0x002E4068` | 638,872 B (623.9 KiB) | `2.984` bits/B | 0 |
| `0x00380020` | 535,540 B (523.0 KiB) | `2.747` bits/B | 0 |
| `0x00678F20` | 462,568 B (451.7 KiB) | `4.404` bits/B | 0 |

- **Download Asset Map:** [`A2NE-r0-f2b7a3329401a027.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A2NE-r0-f2b7a3329401a027.asset-map.json.gz) (144,519 B (141.1 KiB))

```sh
gzip -dk A2NE-r0-f2b7a3329401a027.asset-map.json.gz && gbakit map verify rom.gba A2NE-r0-f2b7a3329401a027.asset-map.json
gbakit assets export rom.gba --asset-map A2NE-r0-f2b7a3329401a027.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`114` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `2` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `37` ROM pointer tables (`≥32` entries, `9` `≥200`) · `0` relative `u32` TOCs · `254` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000440`, `0x0007d0`, `0x000850` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00094c`, `0x0009b0`, `0x000a20`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x09712a`, `0xb31e88`, `0xc2c402`, `0xc3406a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

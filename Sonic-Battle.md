# Sonic Battle

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BSBE-r0-536c7d7bdb37862c.html)** · **[Save Format Map](Sonic-Battle-Save-map)**

- **Full Release Title:** Sonic Battle (USA) (En,Ja,Fr,De,Es,It)
- **Game Code / Family:** `BSBE` / `BSB`
- **Release Key:** `BSBE-r0-536c7d7bdb37862c`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `Flash 512K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sonic Battle Save Map](Sonic-Battle-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sonic-battle/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `446` · RLE (`0x30`): `0` · Compressed Pointer Tables: `16` · SDK Save Tags: `FLASH512_V131`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 785,557 B (767.1 KiB) (4.68%) | 3,416 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 397,801 B (388.5 KiB) (2.37%) | 1 |
| **Unknown** | 15,593,858 B (14.87 MiB) (92.95%) | 3,299 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 6,716 |
| **Coverage %** | **7.05%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,443 / 6,716 (51.27%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (433 · 561,963 B (548.8 KiB)) · `gfx.gba-palette` (2,963 · 103,936 B (101.5 KiB)) · `compress.bios-rle` (12 · 81,588 B (79.7 KiB)) · `compress.bios-huffman` (5 · 30,742 B (30.0 KiB)) · `audio.m4a-song-table` (1 · 6,664 B (6.5 KiB)) · `rom.multiboot` (1 · 472 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00201394` | 10,444,464 B (9.96 MiB) | `3.145` bits/B | 0 |
| `0x00BF8C4C` | 3,091,012 B (2.95 MiB) | `7.025` bits/B | 8 |
| `0x00EEB868` | 734,639 B (717.4 KiB) | `7.159` bits/B | 2 |
| `0x0007C8B8` | 255,328 B (249.3 KiB) | `3.384` bits/B | 2 |
| `0x00021B80` | 59,992 B (58.6 KiB) | `6.570` bits/B | 0 |

- **Download Asset Map:** [`BSBE-r0-536c7d7bdb37862c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BSBE-r0-536c7d7bdb37862c.asset-map.json.gz) (329,886 B (322.2 KiB))

```sh
gzip -dk BSBE-r0-536c7d7bdb37862c.asset-map.json.gz && gbakit map verify rom.gba BSBE-r0-536c7d7bdb37862c.asset-map.json
gbakit assets export rom.gba --asset-map BSBE-r0-536c7d7bdb37862c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`3` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `31` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `10` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `46` ROM pointer tables (`≥32` entries, `10` `≥200`) · `2` relative `u32` TOCs · `317` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x017a70`, `0x018720`, `0x01874c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x018c04`, `0x018df8`, `0x018e5c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04a5be`, `0x11f688`, `0x12066c`, `0x1990fc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

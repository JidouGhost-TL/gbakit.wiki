# WinX Club - Quest for the Codex

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BWVE-r0-1c3924ca0a19f60e.html)** · **[Save Format Map](WinX-Club-Quest-for-the-Codex-Save-map)**

- **Full Release Title:** WinX Club - Quest for the Codex (USA)
- **Game Code / Family:** `BWVE` / `BWV`
- **Release Key:** `BWVE-r0-1c3924ca0a19f60e`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BWVE-r0-1c3924ca0a19f60e-boot.png) ![Loaded](screenshots/BWVE-r0-1c3924ca0a19f60e-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[WinX Club - Quest for the Codex Save Map](WinX-Club-Quest-for-the-Codex-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/winx-club-quest-for-the-codex/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1394` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,231,405 B (2.13 MiB) (26.60%) | 745 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 23,984 B (23.4 KiB) (0.29%) | 1 |
| **Unknown** | 6,133,219 B (5.85 MiB) (73.11%) | 661 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,407 |
| **Coverage %** | **26.89%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 658 / 1,407 (46.77%) | — |

- **Top Identified Formats:** `audio.musyx-sample` (104 · 2,032,971 B (1.94 MiB)) · `gfx.gba-palette` (637 · 116,864 B (114.1 KiB)) · `compress.bios-huffman` (1 · 80,578 B (78.7 KiB)) · `compress.bios-lz77` (2 · 800 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00461104` | 399,636 B (390.3 KiB) | `6.872` bits/B | 0 |
| `0x0006A990` | 278,904 B (272.4 KiB) | `0.535` bits/B | 0 |
| `0x00410330` | 133,428 B (130.3 KiB) | `1.948` bits/B | 0 |
| `0x00792EBC` | 127,812 B (124.8 KiB) | `6.729` bits/B | 0 |
| `0x001B3B4C` | 118,696 B (115.9 KiB) | `5.120` bits/B | 0 |

- **Download Asset Map:** [`BWVE-r0-1c3924ca0a19f60e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BWVE-r0-1c3924ca0a19f60e.asset-map.json.gz) (85,627 B (83.6 KiB))

```sh
gzip -dk BWVE-r0-1c3924ca0a19f60e.asset-map.json.gz && gbakit map verify rom.gba BWVE-r0-1c3924ca0a19f60e.asset-map.json
gbakit assets export rom.gba --asset-map BWVE-r0-1c3924ca0a19f60e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`254` ASCII strings · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `27` · LZ77 `0x11/12`: `34` · Huffman `0x13`: `12` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `14` ROM pointer tables (`≥32` entries, `3` `≥200`) · `36` relative `u32` TOCs · `230` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2084d6`, `0x3a8b2a`, `0x48b124`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

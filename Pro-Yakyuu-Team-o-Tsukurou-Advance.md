# Pro Yakyuu Team o Tsukurou! Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALMJ-r0-333c7d9c7af58255.html)** · **[Save Format Map](Pro-Yakyuu-Team-o-Tsukurou-Advance-Save-map)**

- **Full Release Title:** Pro Yakyuu Team o Tsukurou! Advance (Japan)
- **Game Code / Family:** `ALMJ` / `ALM`
- **Release Key:** `ALMJ-r0-333c7d9c7af58255`
- **Engine / SDK Community:** `comm-077`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ALMJ-r0-333c7d9c7af58255-boot.png) ![Loaded](screenshots/ALMJ-r0-333c7d9c7af58255-loaded.png) ![Live VRAM Tiles](screenshots/ALMJ-r0-333c7d9c7af58255-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pro Yakyuu Team o Tsukurou! Advance Save Map](Pro-Yakyuu-Team-o-Tsukurou-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pro-yakyuu-team-o-tsukurou-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `28737` · RLE (`0x30`): `0` · Compressed Pointer Tables: `6` · SDK Save Tags: `SRAM_V112`
- **Live mGBA VRAM/PRAM Probe (600f):** `671` non-zero tiles · `16` active palettes · VRAM ROM matches: `3/80` · PRAM ROM matches: `0/2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 5,454,583 B (5.20 MiB) (65.02%) | 775 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 2,934,025 B (2.80 MiB) (34.98%) | 753 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,528 |
| **Coverage %** | **65.02%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 789 / 1,528 (51.64%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 5,282,516 B (5.04 MiB)) · `compress.bios-rle` (2 · 109,179 B (106.6 KiB)) · `gfx.gba-palette` (770 · 61,600 B (60.2 KiB)) · `audio.m4a-song-table` (1 · 1,096 B (1.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00292040` | 189,588 B (185.1 KiB) | `3.254` bits/B | 0 |
| `0x00250A24` | 147,524 B (144.1 KiB) | `3.321` bits/B | 0 |
| `0x00229920` | 103,956 B (101.5 KiB) | `3.204` bits/B | 0 |
| `0x00277410` | 103,396 B (101.0 KiB) | `3.226` bits/B | 0 |
| `0x002D1E28` | 96,984 B (94.7 KiB) | `3.314` bits/B | 0 |

- **Download Asset Map:** [`ALMJ-r0-333c7d9c7af58255.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ALMJ-r0-333c7d9c7af58255.asset-map.json.gz) (73,252 B (71.5 KiB))

```sh
gzip -dk ALMJ-r0-333c7d9c7af58255.asset-map.json.gz && gbakit map verify rom.gba ALMJ-r0-333c7d9c7af58255.asset-map.json
gbakit assets export rom.gba --asset-map ALMJ-r0-333c7d9c7af58255.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings · `9` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `54` ROM pointer tables (`≥32` entries, `14` `≥200`) · `153` relative `u32` TOCs · `569` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002210`, `0x002248`, `0x0025e4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0025dc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x41ebc2`, `0x650d5c`, `0x6544ac`, `0x7464a0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

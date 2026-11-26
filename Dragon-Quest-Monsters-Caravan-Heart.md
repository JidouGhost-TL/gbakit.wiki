# Dragon Quest Monsters - Caravan Heart

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A9HJ-r0-fb388539b95fdaf6.html)**

- **Full Release Title:** Dragon Quest Monsters - Caravan Heart (Japan)
- **Game Code / Family:** `A9HJ` / `A9H`
- **Release Key:** `A9HJ-r0-fb388539b95fdaf6`
- **Engine / SDK Community:** `comm-065`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/A9HJ-r0-fb388539b95fdaf6-boot.png) ![Live VRAM Tiles](screenshots/A9HJ-r0-fb388539b95fdaf6-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `33` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1567` non-zero tiles · `21` active palettes · VRAM ROM matches: `0/191` · PRAM ROM matches: `0/4`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 332,478 B (324.7 KiB) (3.96%) | 1,614 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,280,620 B (1.22 MiB) (15.27%) | 1 |
| **Unknown** | 6,775,510 B (6.46 MiB) (80.77%) | 1,533 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,148 |
| **Coverage %** | **19.23%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,899 / 3,148 (60.32%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,575 · 217,920 B (212.8 KiB)) · `compress.bios-huffman` (2 · 76,454 B (74.7 KiB)) · `compress.bios-lz77` (35 · 36,224 B (35.4 KiB)) · `audio.m4a-song-table` (1 · 1,688 B (1.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00121638` | 788,700 B (770.2 KiB) | `7.554` bits/B | 0 |
| `0x00628CFC` | 389,128 B (380.0 KiB) | `1.441` bits/B | 0 |
| `0x0031D324` | 216,592 B (211.5 KiB) | `7.931` bits/B | 0 |
| `0x00235688` | 191,348 B (186.9 KiB) | `7.265` bits/B | 0 |
| `0x001F5024` | 182,260 B (178.0 KiB) | `5.882` bits/B | 0 |

- **Download Asset Map:** [`A9HJ-r0-fb388539b95fdaf6.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A9HJ-r0-fb388539b95fdaf6.asset-map.json.gz) (198,371 B (193.7 KiB))

```sh
gzip -dk A9HJ-r0-fb388539b95fdaf6.asset-map.json.gz && gbakit map verify rom.gba A9HJ-r0-fb388539b95fdaf6.asset-map.json
gbakit assets export rom.gba --asset-map A9HJ-r0-fb388539b95fdaf6.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`8` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `5` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `138` ROM pointer tables (`≥32` entries, `37` `≥200`) · `96` relative `u32` TOCs · `513` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x16b150`, `0x189036`, `0x18f368`, `0x21c468`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

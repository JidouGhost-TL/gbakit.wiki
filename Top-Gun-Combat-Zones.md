# Top Gun - Combat Zones

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2YE-r0-6948b9dedfd4eaf1.html)**

- **Full Release Title:** Top Gun - Combat Zones (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `A2YE` / `A2Y`
- **Release Key:** `A2YE-r0-6948b9dedfd4eaf1`
- **Engine / SDK Community:** `comm-042`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/A2YE-r0-6948b9dedfd4eaf1-boot.png) ![Live VRAM Tiles](screenshots/A2YE-r0-6948b9dedfd4eaf1-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `223` · RLE (`0x30`): `0` · Compressed Pointer Tables: `3` · SDK Save Tags: `FLASH512_V131`, `FLASH1M_V102`, `SRAM_V113`
- **Live mGBA VRAM/PRAM Probe (600f):** `797` non-zero tiles · `1` active palettes · VRAM ROM matches: `0/97` · PRAM ROM matches: `0/0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,491,262 B (1.42 MiB) (35.55%) | 2,394 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 117,412 B (114.7 KiB) (2.80%) | 1 |
| **Unknown** | 2,585,630 B (2.47 MiB) (61.65%) | 2,152 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 4,547 |
| **Coverage %** | **38.35%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,662 / 4,547 (58.54%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (253 · 1,302,678 B (1.24 MiB)) · `gfx.gba-palette` (2,139 · 187,488 B (183.1 KiB)) · `audio.m4a-song-table` (1 · 904 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0037F06C` | 410,864 B (401.2 KiB) | `3.654` bits/B | 0 |
| `0x000ED194` | 196,260 B (191.7 KiB) | `5.986` bits/B | 0 |
| `0x0004C228` | 148,156 B (144.7 KiB) | `6.251` bits/B | 0 |
| `0x000CF36C` | 122,376 B (119.5 KiB) | `5.755` bits/B | 0 |
| `0x000B0A24` | 116,824 B (114.1 KiB) | `6.437` bits/B | 0 |

- **Download Asset Map:** [`A2YE-r0-6948b9dedfd4eaf1.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A2YE-r0-6948b9dedfd4eaf1.asset-map.json.gz) (213,683 B (208.7 KiB))

```sh
gzip -dk A2YE-r0-6948b9dedfd4eaf1.asset-map.json.gz && gbakit map verify rom.gba A2YE-r0-6948b9dedfd4eaf1.asset-map.json
gbakit assets export rom.gba --asset-map A2YE-r0-6948b9dedfd4eaf1.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,667` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `30` · LZ77 `0x11/12`: `63` · Huffman `0x13`: `21` · RLE `0x14/15`: `18`
- **Scene & Packaging Footprint:** `19` ROM pointer tables (`≥32` entries, `4` `≥200`) · `15` relative `u32` TOCs · `383` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`FLASH_1M`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXZ0123456789` @ `0x8a896`
- **Password UI Strings:** `password`, `contraseña`, `kennwort`, `mot de passe`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x15d9cc`, `0x16e0ac`, `0x1c8670`, `0x1cfe22`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

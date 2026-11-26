# bit Generations - Orbital

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BVEJ-r0-e83c877144062a91.html)**

- **Full Release Title:** bit Generations - Orbital (Japan) (En)
- **Game Code / Family:** `BVEJ` / `BVE`
- **Release Key:** `BVEJ-r0-e83c877144062a91`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BVEJ-r0-e83c877144062a91-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 197,131 B (192.5 KiB) (1.17%) | 569 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,534,308 B (3.37 MiB) (21.07%) | 1 |
| **Unknown** | 13,045,777 B (12.44 MiB) (77.76%) | 545 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 1,115 |
| **Coverage %** | **22.24%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 679 / 1,115 (60.90%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (565 · 96,320 B (94.1 KiB)) · `compress.bios-huffman` (1 · 51,914 B (50.7 KiB)) · `studio.is-asc03` (1 · 48,297 B (47.2 KiB)) · `audio.m4a-song-table` (1 · 408 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00547120` | 6,592,404 B (6.29 MiB) | `6.291` bits/B | 0 |
| `0x001ADD48` | 3,772,688 B (3.60 MiB) | `6.617` bits/B | 0 |
| `0x00B9D37E` | 1,060,366 B (1.01 MiB) | `6.436` bits/B | 0 |
| `0x00032728` | 47,920 B (46.8 KiB) | `0.846` bits/B | 0 |
| `0x00014BB0` | 42,844 B (41.8 KiB) | `6.618` bits/B | 0 |

- **Download Asset Map:** [`BVEJ-r0-e83c877144062a91.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BVEJ-r0-e83c877144062a91.asset-map.json.gz) (65,623 B (64.1 KiB))

```sh
gzip -dk BVEJ-r0-e83c877144062a91.asset-map.json.gz && gbakit map verify rom.gba BVEJ-r0-e83c877144062a91.asset-map.json
gbakit assets export rom.gba --asset-map BVEJ-r0-e83c877144062a91.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`21` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `1` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `5` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `81` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x031b40`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3b866e`, `0x3dc640`, `0x4445fa`, `0x448d26`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

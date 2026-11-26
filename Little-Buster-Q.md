# Little Buster Q

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALQJ-r0-8ac6d541e56a7901.html)**

- **Full Release Title:** Little Buster Q (Japan)
- **Game Code / Family:** `ALQJ` / `ALQ`
- **Release Key:** `ALQJ-r0-8ac6d541e56a7901`
- **Engine / SDK Community:** `comm-078`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ALQJ-r0-8ac6d541e56a7901-boot.png) ![Live VRAM Tiles](screenshots/ALQJ-r0-8ac6d541e56a7901-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1269` · RLE (`0x30`): `0` · Compressed Pointer Tables: `5` · SDK Save Tags: `SRAM_F_V102`
- **Live mGBA VRAM/PRAM Probe (600f):** `548` non-zero tiles · `3` active palettes · VRAM ROM matches: `0/65` · PRAM ROM matches: `0/1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,425,029 B (3.27 MiB) (40.83%) | 3,042 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 222,871 B (217.6 KiB) (2.66%) | 1 |
| **Unknown** | 4,740,708 B (4.52 MiB) (56.51%) | 2,075 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 5,118 |
| **Coverage %** | **43.49%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,116 / 5,118 (60.88%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,261 · 3,188,037 B (3.04 MiB)) · `compress.bios-huffman` (32 · 127,560 B (124.6 KiB)) · `gfx.gba-palette` (1,747 · 108,224 B (105.7 KiB)) · `audio.m4a-song-table` (1 · 1,016 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x005EB85C` | 1,958,157 B (1.87 MiB) | `1.180` bits/B | 0 |
| `0x00001750` | 296,112 B (289.2 KiB) | `5.894` bits/B | 0 |
| `0x001CCE94` | 210,860 B (205.9 KiB) | `7.267` bits/B | 0 |
| `0x002413B0` | 171,136 B (167.1 KiB) | `7.004` bits/B | 0 |
| `0x0027AEF4` | 156,128 B (152.5 KiB) | `6.748` bits/B | 0 |

- **Download Asset Map:** [`ALQJ-r0-8ac6d541e56a7901.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ALQJ-r0-8ac6d541e56a7901.asset-map.json.gz) (263,343 B (257.2 KiB))

```sh
gzip -dk ALQJ-r0-8ac6d541e56a7901.asset-map.json.gz && gbakit map verify rom.gba ALQJ-r0-8ac6d541e56a7901.asset-map.json
gbakit assets export rom.gba --asset-map ALQJ-r0-8ac6d541e56a7901.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`3` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `24` · Huffman `0x13`: `17` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `30` ROM pointer tables (`≥32` entries, `5` `≥200`) · `6` relative `u32` TOCs · `166` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0996e4`, `0x099760`, `0x09978c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x099af0`, `0x607b78`, `0x60b7a0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x08e0b4`, `0x0c62fe`, `0x1affd0`, `0x1e6aaa`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

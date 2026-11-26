# Dai-mahjong.

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AHMJ-r0-b4cf221471d9bbf8.html)**

- **Full Release Title:** Dai-mahjong. (Japan)
- **Game Code / Family:** `AHMJ` / `AHM`
- **Release Key:** `AHMJ-r0-b4cf221471d9bbf8`
- **Engine / SDK Community:** `comm-075`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AHMJ-r0-b4cf221471d9bbf8-boot.png) ![Live VRAM Tiles](screenshots/AHMJ-r0-b4cf221471d9bbf8-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`, `SRAM_V112`
- **Live mGBA VRAM/PRAM Probe (600f):** `1200` non-zero tiles · `32` active palettes · VRAM ROM matches: `112/112` · PRAM ROM matches: `2/3`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 139,768 B (136.5 KiB) (3.33%) | 194 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 785,407 B (767.0 KiB) (18.73%) | 1 |
| **Unknown** | 3,269,129 B (3.12 MiB) (77.94%) | 189 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 384 |
| **Coverage %** | **22.06%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 199 / 384 (51.82%) | — |

- **Top Identified Formats:** `rom.multiboot` (2 · 125,176 B (122.2 KiB)) · `gfx.gba-palette` (190 · 13,280 B (13.0 KiB)) · `audio.m4a-song-table` (1 · 1,120 B (1.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0007F100` | 357,820 B (349.4 KiB) | `6.483` bits/B | 0 |
| `0x00313F90` | 114,928 B (112.2 KiB) | `4.406` bits/B | 0 |
| `0x00044730` | 109,016 B (106.5 KiB) | `7.480` bits/B | 0 |
| `0x0002D7B0` | 92,244 B (90.1 KiB) | `7.422` bits/B | 8 |
| `0x0022C594` | 88,036 B (86.0 KiB) | `2.320` bits/B | 0 |

- **Download Asset Map:** [`AHMJ-r0-b4cf221471d9bbf8.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AHMJ-r0-b4cf221471d9bbf8.asset-map.json.gz) (24,595 B (24.0 KiB))

```sh
gzip -dk AHMJ-r0-b4cf221471d9bbf8.asset-map.json.gz && gbakit map verify rom.gba AHMJ-r0-b4cf221471d9bbf8.asset-map.json
gbakit assets export rom.gba --asset-map AHMJ-r0-b4cf221471d9bbf8.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `5` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `492` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x015928`, `0x0159f8`, `0x015a40` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0158b0`, `0x016908`, `0x016a20`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0194ce`, `0x02d93e`, `0x0a71ac`, `0x0e648e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

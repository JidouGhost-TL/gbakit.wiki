# One Piece - Going Baseball - Kaizoku Yakyuu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B08J-r0-e29b4945b934d4a7.html)**

- **Full Release Title:** One Piece - Going Baseball - Kaizoku Yakyuu (Japan)
- **Game Code / Family:** `B08J` / `B08`
- **Release Key:** `B08J-r0-e29b4945b934d4a7`
- **Engine / SDK Community:** `comm-085`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B08J-r0-e29b4945b934d4a7-boot.png) ![Live VRAM Tiles](screenshots/B08J-r0-e29b4945b934d4a7-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`
- **Live mGBA VRAM/PRAM Probe (600f):** `515` non-zero tiles · `12` active palettes · VRAM ROM matches: `58/61` · PRAM ROM matches: `0/2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 146,048 B (142.6 KiB) (1.74%) | 775 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,398,929 B (2.29 MiB) (28.60%) | 1 |
| **Unknown** | 5,843,631 B (5.57 MiB) (69.66%) | 667 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,443 |
| **Coverage %** | **30.34%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 838 / 1,443 (58.07%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (773 · 144,256 B (140.9 KiB)) · `audio.m4a-song-table` (1 · 1,600 B (1.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004E76DC` | 847,443 B (827.6 KiB) | `6.132` bits/B | 0 |
| `0x002A436C` | 703,480 B (687.0 KiB) | `4.161` bits/B | 0 |
| `0x00230D08` | 392,652 B (383.4 KiB) | `4.194` bits/B | 0 |
| `0x003D9438` | 369,568 B (360.9 KiB) | `6.509` bits/B | 0 |
| `0x001D18CC` | 292,876 B (286.0 KiB) | `4.881` bits/B | 0 |

- **Download Asset Map:** [`B08J-r0-e29b4945b934d4a7.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B08J-r0-e29b4945b934d4a7.asset-map.json.gz) (81,645 B (79.7 KiB))

```sh
gzip -dk B08J-r0-e29b4945b934d4a7.asset-map.json.gz && gbakit map verify rom.gba B08J-r0-e29b4945b934d4a7.asset-map.json
gbakit assets export rom.gba --asset-map B08J-r0-e29b4945b934d4a7.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`59` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `3` · RLE `0x14/15`: `26`
- **Scene & Packaging Footprint:** `218` ROM pointer tables (`≥32` entries, `13` `≥200`) · `3` relative `u32` TOCs · `281` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005fc0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00635c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

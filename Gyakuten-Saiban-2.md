# Gyakuten Saiban 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3GJ-r0-022664285d8dda22.html)**

- **Full Release Title:** Gyakuten Saiban 2 (Japan)
- **Game Code / Family:** `A3GJ` / `A3G`
- **Release Key:** `A3GJ-r0-022664285d8dda22`
- **Engine / SDK Community:** `comm-049`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A3GJ-r0-022664285d8dda22-boot.png) ![Live VRAM Tiles](screenshots/A3GJ-r0-022664285d8dda22-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1336` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `SRAM_V112`
- **Live mGBA VRAM/PRAM Probe (600f):** `1303` non-zero tiles · `23` active palettes · VRAM ROM matches: `8/112` · PRAM ROM matches: `2/3`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,058,832 B (1.01 MiB) (12.62%) | 567 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 15,032 B (14.7 KiB) (0.18%) | 1 |
| **Unknown** | 7,314,744 B (6.98 MiB) (87.20%) | 507 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,075 |
| **Coverage %** | **12.80%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 577 / 1,075 (53.67%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (204 · 1,037,448 B (1013.1 KiB)) · `gfx.gba-palette` (361 · 19,232 B (18.8 KiB)) · `audio.m4a-song-table` (1 · 1,960 B (1.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001D2F3C` | 388,300 B (379.2 KiB) | `3.262` bits/B | 0 |
| `0x0008041C` | 229,260 B (223.9 KiB) | `6.916` bits/B | 0 |
| `0x00701280` | 179,972 B (175.8 KiB) | `6.009` bits/B | 0 |
| `0x00486520` | 152,736 B (149.2 KiB) | `5.662` bits/B | 0 |
| `0x000DA6C8` | 147,012 B (143.6 KiB) | `7.410` bits/B | 0 |

- **Download Asset Map:** [`A3GJ-r0-022664285d8dda22.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A3GJ-r0-022664285d8dda22.asset-map.json.gz) (63,487 B (62.0 KiB))

```sh
gzip -dk A3GJ-r0-022664285d8dda22.asset-map.json.gz && gbakit map verify rom.gba A3GJ-r0-022664285d8dda22.asset-map.json
gbakit assets export rom.gba --asset-map A3GJ-r0-022664285d8dda22.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`13` ASCII strings · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `27` · Huffman `0x13`: `5` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `1` `≥200`) · `165` relative `u32` TOCs · `234` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x071160`, `0x0988e4`, `0x0b6a1e`, `0x0bab14`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

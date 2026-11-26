# Guilty Gear X - Advance Edition

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AGXE-r0-4874e061e34556f9.html)**

- **Full Release Title:** Guilty Gear X - Advance Edition (USA)
- **Game Code / Family:** `AGXE` / `AGX`
- **Release Key:** `AGXE-r0-4874e061e34556f9`
- **Engine / SDK Community:** `comm-073`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AGXE-r0-4874e061e34556f9-boot.png) ![Live VRAM Tiles](screenshots/AGXE-r0-4874e061e34556f9-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH_V124`
- **Live mGBA VRAM/PRAM Probe (600f):** `311` non-zero tiles · `2` active palettes · VRAM ROM matches: `13/39` · PRAM ROM matches: `0/1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 161,768 B (158.0 KiB) (1.93%) | 2,479 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 71,680 B (70.0 KiB) (0.85%) | 1 |
| **Unknown** | 8,155,160 B (7.78 MiB) (97.22%) | 2,444 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,924 |
| **Coverage %** | **2.78%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,571 / 4,924 (52.21%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,477 · 159,904 B (156.2 KiB)) · `audio.m4a-song-table` (1 · 1,672 B (1.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00745344` | 645,028 B (629.9 KiB) | `7.393` bits/B | 8 |
| `0x006E5A6C` | 281,656 B (275.1 KiB) | `4.257` bits/B | 0 |
| `0x001F2C60` | 259,488 B (253.4 KiB) | `4.172` bits/B | 0 |
| `0x004AEAF4` | 230,792 B (225.4 KiB) | `4.612` bits/B | 0 |
| `0x00398024` | 214,952 B (209.9 KiB) | `3.680` bits/B | 0 |

- **Download Asset Map:** [`AGXE-r0-4874e061e34556f9.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AGXE-r0-4874e061e34556f9.asset-map.json.gz) (301,503 B (294.4 KiB))

```sh
gzip -dk AGXE-r0-4874e061e34556f9.asset-map.json.gz && gbakit map verify rom.gba AGXE-r0-4874e061e34556f9.asset-map.json
gbakit assets export rom.gba --asset-map AGXE-r0-4874e061e34556f9.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`9` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `35` · Huffman `0x13`: `2` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `11` ROM pointer tables (`≥32` entries, `4` `≥200`) · `22` relative `u32` TOCs · `336` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ade24`, `0x0e097c`, `0x745cb6`, `0x75a4c8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

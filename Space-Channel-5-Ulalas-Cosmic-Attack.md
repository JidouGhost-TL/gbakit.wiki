# Space Channel 5 - Ulala's Cosmic Attack

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A5UE-r0-ea7e406448697ea3.html)**

- **Full Release Title:** Space Channel 5 - Ulala's Cosmic Attack (USA)
- **Game Code / Family:** `A5UE` / `A5U`
- **Release Key:** `A5UE-r0-ea7e406448697ea3`
- **Engine / SDK Community:** `comm-061`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/A5UE-r0-ea7e406448697ea3-boot.png) ![Live VRAM Tiles](screenshots/A5UE-r0-ea7e406448697ea3-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `181` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `385` non-zero tiles · `1` active palettes · VRAM ROM matches: `0/47` · PRAM ROM matches: `0/1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,218,520 B (2.12 MiB) (26.45%) | 2,015 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 864 B (0.01%) | 1 |
| **Unknown** | 6,169,224 B (5.88 MiB) (73.54%) | 1,425 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,441 |
| **Coverage %** | **26.46%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,462 / 3,441 (71.55%) | — |

- **Top Identified Formats:** `compress.bios-huffman` (1,069 · 1,145,920 B (1.09 MiB)) · `compress.bios-lz77` (178 · 963,872 B (941.3 KiB)) · `gfx.gba-palette` (766 · 101,312 B (98.9 KiB)) · `audio.m4a-song-table` (1 · 7,224 B (7.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00384924` | 507,356 B (495.5 KiB) | `7.103` bits/B | 0 |
| `0x003121FC` | 404,984 B (395.5 KiB) | `7.241` bits/B | 0 |
| `0x00468920` | 322,196 B (314.6 KiB) | `6.946` bits/B | 0 |
| `0x004D34FC` | 250,708 B (244.8 KiB) | `3.945` bits/B | 0 |
| `0x005CBCDC` | 214,204 B (209.2 KiB) | `3.535` bits/B | 0 |

- **Download Asset Map:** [`A5UE-r0-ea7e406448697ea3.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A5UE-r0-ea7e406448697ea3.asset-map.json.gz) (205,986 B (201.2 KiB))

```sh
gzip -dk A5UE-r0-ea7e406448697ea3.asset-map.json.gz && gbakit map verify rom.gba A5UE-r0-ea7e406448697ea3.asset-map.json
gbakit assets export rom.gba --asset-map A5UE-r0-ea7e406448697ea3.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`835` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `23` · LZ77 `0x11/12`: `39` · Huffman `0x13`: `16` · RLE `0x14/15`: `21`
- **Scene & Packaging Footprint:** `46` ROM pointer tables (`≥32` entries, `0` `≥200`) · `26` relative `u32` TOCs · `163` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001bbc`, `0x001c6c`, `0x001c98` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002038`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c29e8`, `0x16b640`, `0x180554`, `0x1d026e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

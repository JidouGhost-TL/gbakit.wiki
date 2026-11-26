# Golden Sun - Die Vergessene Epoche

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AGFD-r0-993cfc34b6b28f6a.html)**

- **Full Release Title:** Golden Sun - Die Vergessene Epoche (Germany)
- **Game Code / Family:** `AGFD` / `AGF`
- **Release Key:** `AGFD-r0-993cfc34b6b28f6a`
- **Engine / SDK Community:** `comm-046`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Live VRAM Tiles](screenshots/AGFD-r0-993cfc34b6b28f6a-vram.png)

## Assets, Graphics & Audio

- **Live mGBA VRAM/PRAM Probe (600f):** `1581` non-zero tiles · `31` active palettes · VRAM ROM matches: `28/76` · PRAM ROM matches: `2/4`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AGFE` (`AGFE-r0-4199d82f845edf3e`, header family `AGF`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 144,348 B (141.0 KiB) (0.86%) | 1,296 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 551,352 B (538.4 KiB) (3.29%) | 1 |
| **Unknown** | 16,081,516 B (15.34 MiB) (95.85%) | 1,236 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,533 |
| **Coverage %** | **4.15%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,336 / 2,533 (52.74%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,293 · 128,736 B (125.7 KiB)) · `compress.bios-huffman` (1 · 9,020 B (8.8 KiB)) · `audio.m4a-song-table` (1 · 6,400 B (6.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0096B338` | 2,562,756 B (2.44 MiB) | `7.783` bits/B | 0 |
| `0x00BDCE1C` | 1,778,636 B (1.70 MiB) | `7.678` bits/B | 0 |
| `0x00580080` | 1,055,296 B (1.01 MiB) | `5.517` bits/B | 0 |
| `0x00EF1488` | 557,504 B (544.4 KiB) | `7.870` bits/B | 0 |
| `0x00D8F208` | 552,968 B (540.0 KiB) | `7.682` bits/B | 0 |

- **Download Asset Map:** [`AGFE-r0-4199d82f845edf3e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AGFE-r0-4199d82f845edf3e.asset-map.json.gz) (156,020 B (152.4 KiB))

```sh
gzip -dk AGFE-r0-4199d82f845edf3e.asset-map.json.gz && gbakit map verify rom.gba AGFE-r0-4199d82f845edf3e.asset-map.json
gbakit assets export rom.gba --asset-map AGFE-r0-4199d82f845edf3e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`8` ASCII strings · `8` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `0` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `32` ROM pointer tables (`≥32` entries, `5` `≥200`) · `20` relative `u32` TOCs · `67` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01625c`, `0x016368`, `0x016394` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01673c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x6f18a0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x791b04`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x7eebb4`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x7b7d84`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x09486a`, `0x0a9222`, `0x0a9792`, `0x319584`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

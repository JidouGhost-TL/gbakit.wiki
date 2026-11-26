# Little Einsteins

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BEIE-r0-b2d41d3f6d9adbe5.html)**

- **Full Release Title:** Little Einsteins (USA)
- **Game Code / Family:** `BEIE` / `BEI`
- **Release Key:** `BEIE-r0-b2d41d3f6d9adbe5`
- **Engine / SDK Community:** `comm-089`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BEIE-r0-b2d41d3f6d9adbe5-boot.png) ![Live VRAM Tiles](screenshots/BEIE-r0-b2d41d3f6d9adbe5-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none
- **Live mGBA VRAM/PRAM Probe (600f):** `885` non-zero tiles · `14` active palettes · VRAM ROM matches: `0/99` · PRAM ROM matches: `1/2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 167,904 B (164.0 KiB) (2.00%) | 577 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 235,628 B (230.1 KiB) (2.81%) | 1 |
| **Unknown** | 7,985,076 B (7.62 MiB) (95.19%) | 574 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,152 |
| **Coverage %** | **4.81%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 578 / 1,152 (50.17%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (576 · 167,712 B (163.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x007491C4` | 179,216 B (175.0 KiB) | `5.238` bits/B | 0 |
| `0x002D7D2C` | 178,552 B (174.4 KiB) | `4.808` bits/B | 0 |
| `0x00251038` | 154,204 B (150.6 KiB) | `7.269` bits/B | 0 |
| `0x00320C70` | 147,516 B (144.1 KiB) | `4.813` bits/B | 0 |
| `0x00220C54` | 134,348 B (131.2 KiB) | `7.387` bits/B | 0 |

- **Download Asset Map:** [`BEIE-r0-b2d41d3f6d9adbe5.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BEIE-r0-b2d41d3f6d9adbe5.asset-map.json.gz) (71,001 B (69.3 KiB))

```sh
gzip -dk BEIE-r0-b2d41d3f6d9adbe5.asset-map.json.gz && gbakit map verify rom.gba BEIE-r0-b2d41d3f6d9adbe5.asset-map.json
gbakit assets export rom.gba --asset-map BEIE-r0-b2d41d3f6d9adbe5.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`185` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `2` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `50` ROM pointer tables (`≥32` entries, `43` `≥200`) · `35` relative `u32` TOCs · `229` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x058a28`, `0x058abc`, `0x058b2c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x058a24`, `0x7bc9e4`, `0x7bcc18`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x384188`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x063a74`, `0x0cbbc0`, `0x0d4bb2`, `0x12fa8a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

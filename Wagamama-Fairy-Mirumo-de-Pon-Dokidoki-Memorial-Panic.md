# Wagamama Fairy Mirumo de Pon! - Dokidoki Memorial Panic

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMIJ-r0-2af73b87af007ba1.html)**

- **Full Release Title:** Wagamama Fairy Mirumo de Pon! - Dokidoki Memorial Panic (Japan)
- **Game Code / Family:** `BMIJ` / `BMI`
- **Release Key:** `BMIJ-r0-2af73b87af007ba1`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BMIJ-r0-2af73b87af007ba1-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 303,092 B (296.0 KiB) (0.90%) | 2,199 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 4,443,834 B (4.24 MiB) (13.24%) | 1 |
| **Unknown** | 28,807,506 B (27.47 MiB) (85.85%) | 2,114 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 4,314 |
| **Coverage %** | **14.15%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,292 / 4,314 (53.13%) | — |

- **Top Identified Formats:** `compress.bios-huffman` (5 · 152,900 B (149.3 KiB)) · `gfx.gba-palette` (2,192 · 148,864 B (145.4 KiB)) · `audio.m4a-song-table` (1 · 1,136 B (1.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0168783C` | 3,158,172 B (3.01 MiB) | `7.836` bits/B | 0 |
| `0x01310484` | 298,316 B (291.3 KiB) | `7.233` bits/B | 0 |
| `0x00EC0860` | 291,488 B (284.7 KiB) | `7.764` bits/B | 0 |
| `0x00D5387C` | 267,052 B (260.8 KiB) | `7.835` bits/B | 0 |
| `0x013C5958` | 245,052 B (239.3 KiB) | `7.359` bits/B | 0 |

- **Download Asset Map:** [`BMIJ-r0-2af73b87af007ba1.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BMIJ-r0-2af73b87af007ba1.asset-map.json.gz) (278,390 B (271.9 KiB))

```sh
gzip -dk BMIJ-r0-2af73b87af007ba1.asset-map.json.gz && gbakit map verify rom.gba BMIJ-r0-2af73b87af007ba1.asset-map.json
gbakit assets export rom.gba --asset-map BMIJ-r0-2af73b87af007ba1.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`5` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `16` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `10` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `46` ROM pointer tables (`≥32` entries, `8` `≥200`) · `10` relative `u32` TOCs · `144` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1026)**
- **Wireless Adapter (RFU_V1026):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1026` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001e10`, `0x001e44`, `0x0020e8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0020e0`, `0x047af0`, `0x047bb4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x391c90`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x4f04dc`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x57f8ac`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1600fc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x160108`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0fa0e4`, `0x1ed10a`, `0x23a1c6`, `0x243a20` · ARM SWI 0x25 (`0xEF000025`): `0x13dca3c` · SDK signatures: `MBOOT` at `0x160100`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

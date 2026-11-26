# bit Generations - Dialhex

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BVBJ-r0-82b75fe95d951e9e.html)**

- **Full Release Title:** bit Generations - Dialhex (Japan) (En)
- **Game Code / Family:** `BVBJ` / `BVB`
- **Release Key:** `BVBJ-r0-82b75fe95d951e9e`
- **Engine / SDK Community:** `comm-090`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BVBJ-r0-82b75fe95d951e9e-boot.png) ![Live VRAM Tiles](screenshots/BVBJ-r0-82b75fe95d951e9e-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`
- **Live mGBA VRAM/PRAM Probe (600f):** `676` non-zero tiles · `1` active palettes · VRAM ROM matches: `63/65` · PRAM ROM matches: `0/0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 51,620 B (50.4 KiB) (0.31%) | 402 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,021,736 B (997.8 KiB) (6.09%) | 1 |
| **Unknown** | 15,703,860 B (14.98 MiB) (93.60%) | 217 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 620 |
| **Coverage %** | **6.40%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 365 / 620 (58.87%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (346 · 25,952 B (25.3 KiB)) · `studio.is-asc03` (54 · 23,300 B (22.8 KiB)) · `audio.m4a-song-table` (1 · 2,176 B (2.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0035FE14` | 9,688,520 B (9.24 MiB) | `6.074` bits/B | 0 |
| `0x00DCE844` | 985,036 B (961.9 KiB) | `5.980` bits/B | 0 |
| `0x00252D38` | 633,060 B (618.2 KiB) | `5.875` bits/B | 0 |
| `0x00CEAEE8` | 419,108 B (409.3 KiB) | `6.568` bits/B | 0 |
| `0x0015EE30` | 404,148 B (394.7 KiB) | `6.125` bits/B | 0 |

- **Download Asset Map:** [`BVBJ-r0-82b75fe95d951e9e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BVBJ-r0-82b75fe95d951e9e.asset-map.json.gz) (36,160 B (35.3 KiB))

```sh
gzip -dk BVBJ-r0-82b75fe95d951e9e.asset-map.json.gz && gbakit map verify rom.gba BVBJ-r0-82b75fe95d951e9e.asset-map.json
gbakit assets export rom.gba --asset-map BVBJ-r0-82b75fe95d951e9e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `3` `≥200`) · `1` relative `u32` TOCs · `84` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1026)**
- **Wireless Adapter (RFU_V1026):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1026` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00dcd0`, `0x00eba4`, `0x00ebd0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00dcc4`, `0x00dd88`, `0x01180c`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x007f88`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0xf02c4c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0xf02c58`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1dc760`, `0x22a4de`, `0x2407dc`, `0x246ad8` · SDK signatures: `MBOOT` at `0xf02c50`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

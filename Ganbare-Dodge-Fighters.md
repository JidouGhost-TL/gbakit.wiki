# Ganbare! Dodge Fighters

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BG8J-r0-7b87f76abc1c3727.html)**

- **Full Release Title:** Ganbare! Dodge Fighters (Japan)
- **Game Code / Family:** `BG8J` / `BG8`
- **Release Key:** `BG8J-r0-7b87f76abc1c3727`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BG8J-r0-7b87f76abc1c3727-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `359` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V124`, `SRAM_F_V103`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,188,097 B (1.13 MiB) (28.33%) | 505 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,155,640 B (1.10 MiB) (27.55%) | 1 |
| **Unknown** | 1,850,567 B (1.76 MiB) (44.12%) | 377 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 883 |
| **Coverage %** | **55.88%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 523 / 883 (59.23%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (367 · 919,121 B (897.6 KiB)) · `rom.multiboot` (1 · 234,720 B (229.2 KiB)) · `gfx.gba-palette` (135 · 33,600 B (32.8 KiB)) · `audio.m4a-song-table` (1 · 464 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001662E8` | 621,596 B (607.0 KiB) | `2.510` bits/B | 1 |
| `0x002AA090` | 245,048 B (239.3 KiB) | `5.871` bits/B | 2 |
| `0x00033850` | 189,196 B (184.8 KiB) | `6.825` bits/B | 8 |
| `0x002126AC` | 52,240 B (51.0 KiB) | `2.914` bits/B | 0 |
| `0x00149087` | 42,705 B (41.7 KiB) | `5.548` bits/B | 0 |

- **Download Asset Map:** [`BG8J-r0-7b87f76abc1c3727.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BG8J-r0-7b87f76abc1c3727.asset-map.json.gz) (42,984 B (42.0 KiB))

```sh
gzip -dk BG8J-r0-7b87f76abc1c3727.asset-map.json.gz && gbakit map verify rom.gba BG8J-r0-7b87f76abc1c3727.asset-map.json
gbakit assets export rom.gba --asset-map BG8J-r0-7b87f76abc1c3727.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`1` ASCII strings · `200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `35` · LZ77 `0x11/12`: `30` · Huffman `0x13`: `20` · RLE `0x14/15`: `25`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `136` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1024)**
- **Wireless Adapter (RFU_V1024):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1024` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x022394`, `0x022e6c`, `0x0236a0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x023aac`, `0x023c14`, `0x023c78`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x061b7c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x291ea8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x2cdbe0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x061b88`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x291eb4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x2aa094`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x061b94`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x291ec0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x2cdbf8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x02a9e2`, `0x0410de`, `0x07724c`, `0x0bd4a6` · SDK signatures: `MBOOT` at `0x02cdfa`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

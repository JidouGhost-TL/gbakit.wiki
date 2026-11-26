# Wagamama Fairy Mirumo de Pon! - Nazo no Kagi to Shinjitsu no Tobira

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BWPJ-r0-dabc403c52e5ff35.html)**

- **Full Release Title:** Wagamama Fairy Mirumo de Pon! - Nazo no Kagi to Shinjitsu no Tobira (Japan)
- **Game Code / Family:** `BWPJ` / `BWP`
- **Release Key:** `BWPJ-r0-dabc403c52e5ff35`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BWPJ-r0-dabc403c52e5ff35-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 103,546 B (101.1 KiB) (1.23%) | 678 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,400,576 B (3.24 MiB) (40.54%) | 1 |
| **Unknown** | 4,884,486 B (4.66 MiB) (58.23%) | 642 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,321 |
| **Coverage %** | **41.77%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 718 / 1,321 (54.35%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (675 · 94,080 B (91.9 KiB)) · `compress.bios-huffman` (1 · 8,290 B (8.1 KiB)) · `audio.m4a-song-table` (1 · 984 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0007D8D0` | 351,804 B (343.6 KiB) | `7.424` bits/B | 0 |
| `0x0032A948` | 243,364 B (237.7 KiB) | `7.396` bits/B | 0 |
| `0x00131D48` | 218,452 B (213.3 KiB) | `6.604` bits/B | 0 |
| `0x002A6A18` | 190,136 B (185.7 KiB) | `7.217` bits/B | 0 |
| `0x000D372C` | 169,228 B (165.3 KiB) | `6.553` bits/B | 0 |

- **Download Asset Map:** [`BWPJ-r0-dabc403c52e5ff35.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BWPJ-r0-dabc403c52e5ff35.asset-map.json.gz) (78,000 B (76.2 KiB))

```sh
gzip -dk BWPJ-r0-dabc403c52e5ff35.asset-map.json.gz && gbakit map verify rom.gba BWPJ-r0-dabc403c52e5ff35.asset-map.json
gbakit assets export rom.gba --asset-map BWPJ-r0-dabc403c52e5ff35.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`2` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `10` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `85` ROM pointer tables (`≥32` entries, `19` `≥200`) · `3` relative `u32` TOCs · `148` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1026)**
- **Wireless Adapter (RFU_V1026):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1026` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001e0c`, `0x001e40`, `0x0020e4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0020dc`, `0x076c30`, `0x076cf4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x1fecec`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x1ffeec`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1672c8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x1672d4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1280a4`, `0x358726`, `0x372ecc`, `0x4af55a` · SDK signatures: `MBOOT` at `0x1672cc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

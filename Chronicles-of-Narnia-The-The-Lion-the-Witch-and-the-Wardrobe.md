# Chronicles of Narnia, The - The Lion, the Witch and the Wardrobe

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B2WE-r0-33f3b74cebf9b157.html)**

- **Full Release Title:** Chronicles of Narnia, The - The Lion, the Witch and the Wardrobe (USA, Europe) (En,Fr,De,Es,It,Nl,Sv,Da)
- **Game Code / Family:** `B2WE` / `B2W`
- **Release Key:** `B2WE-r0-33f3b74cebf9b157`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B2WE-r0-33f3b74cebf9b157-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `58` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,773,789 B (1.69 MiB) (10.57%) | 2,907 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 216,723 B (211.6 KiB) (1.29%) | 1 |
| **Unknown** | 14,786,704 B (14.10 MiB) (88.14%) | 2,808 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 5,716 |
| **Coverage %** | **11.86%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,136 / 5,716 (54.86%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (253 · 1,631,284 B (1.56 MiB)) · `gfx.gba-palette` (2,538 · 127,296 B (124.3 KiB)) · `compress.bios-rle` (17 · 12,546 B (12.3 KiB)) · `compress.bios-lz77` (98 · 2,471 B (2.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006D2BA0` | 839,068 B (819.4 KiB) | `7.958` bits/B | 1 |
| `0x00A82EA8` | 407,172 B (397.6 KiB) | `7.956` bits/B | 1 |
| `0x008EE390` | 365,948 B (357.4 KiB) | `7.966` bits/B | 1 |
| `0x00971CF0` | 334,388 B (326.6 KiB) | `7.958` bits/B | 0 |
| `0x00847004` | 331,228 B (323.5 KiB) | `7.959` bits/B | 0 |

- **Download Asset Map:** [`B2WE-r0-33f3b74cebf9b157.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B2WE-r0-33f3b74cebf9b157.asset-map.json.gz) (347,365 B (339.2 KiB))

```sh
gzip -dk B2WE-r0-33f3b74cebf9b157.asset-map.json.gz && gbakit map verify rom.gba B2WE-r0-33f3b74cebf9b157.asset-map.json
gbakit assets export rom.gba --asset-map B2WE-r0-33f3b74cebf9b157.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`1` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `4` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `26` ROM pointer tables (`≥32` entries, `1` `≥200`) · `176` relative `u32` TOCs · `141` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x1aa44d`

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1014)**
- **Wireless Adapter (RFU_V1014):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1014` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x018c4c`, `0x02cbc8`, `0x02cc84` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02d24c`, `0x02d330`, `0x02d3ac`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0xfc5190`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0xfc519c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0efe60`, `0x104842`, `0x190c7c`, `0x3e734c` · SDK signatures: `MBOOT` at `0xfc5194`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

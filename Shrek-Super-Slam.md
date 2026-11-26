# Shrek - Super Slam

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B4UE-r0-429d12571575453a.html)** · **[Save Format Map](Shrek-Super-Slam-Save-map)**

- **Full Release Title:** Shrek - Super Slam (USA)
- **Game Code / Family:** `B4UE` / `B4U`
- **Release Key:** `B4UE-r0-429d12571575453a`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/B4UE-r0-429d12571575453a-boot.png) ![Loaded](screenshots/B4UE-r0-429d12571575453a-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shrek - Super Slam Save Map](Shrek-Super-Slam-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shrek-super-slam/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `179` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,403,549 B (1.34 MiB) (16.73%) | 2,353 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 232,787 B (227.3 KiB) (2.78%) | 1 |
| **Unknown** | 6,752,272 B (6.44 MiB) (80.49%) | 2,277 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,631 |
| **Coverage %** | **19.51%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,486 / 4,631 (53.68%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (207 · 1,247,405 B (1.19 MiB)) · `gfx.gba-palette` (2,106 · 122,112 B (119.2 KiB)) · `compress.bios-huffman` (3 · 32,470 B (31.7 KiB)) · `compress.bios-lz77` (36 · 1,370 B (1.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0020EFD0` | 314,616 B (307.2 KiB) | `7.910` bits/B | 0 |
| `0x001C9DE0` | 282,608 B (276.0 KiB) | `7.405` bits/B | 0 |
| `0x0073A51C` | 150,252 B (146.7 KiB) | `7.902` bits/B | 0 |
| `0x0067DAD4` | 140,108 B (136.8 KiB) | `7.829` bits/B | 0 |
| `0x00785B34` | 130,360 B (127.3 KiB) | `7.838` bits/B | 0 |

- **Download Asset Map:** [`B4UE-r0-429d12571575453a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B4UE-r0-429d12571575453a.asset-map.json.gz) (304,311 B (297.2 KiB))

```sh
gzip -dk B4UE-r0-429d12571575453a.asset-map.json.gz && gbakit map verify rom.gba B4UE-r0-429d12571575453a.asset-map.json
gbakit assets export rom.gba --asset-map B4UE-r0-429d12571575453a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`5` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `2` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `20` ROM pointer tables (`≥32` entries, `2` `≥200`) · `33` relative `u32` TOCs · `217` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1014)**
- **Wireless Adapter (RFU_V1014):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1014` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x030028`, `0x0300e4`, `0x03044c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x030508`, `0x0305ec`, `0x030668`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x7c2118`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x7c2124`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3ebf18`, `0x469032`, `0x49494e`, `0x4e5a62` · SDK signatures: `MBOOT` at `0x7c211c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

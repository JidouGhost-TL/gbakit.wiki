# Mario Tennis - Power Tour

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BTME-r0-bffa41f7ca1bd0c2.html)** · **[Save Format Map](Mario-Tennis-Power-Tour-Save-map)**

- **Full Release Title:** Mario Tennis - Power Tour (USA, Australia) (En,Fr,De,Es,It)
- **Game Code / Family:** `BTME` / `BTM`
- **Release Key:** `BTME-r0-bffa41f7ca1bd0c2`
- **Engine / SDK Community:** `comm-046`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mario Tennis - Power Tour Save Map](Mario-Tennis-Power-Tour-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/mario-tennis-power-tour/mario-tennis-power-tour.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mario-tennis-power-tour/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 91,762 B (89.6 KiB) (0.55%) | 1,153 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 100,113 B (97.8 KiB) (0.60%) | 1 |
| **Unknown** | 16,585,341 B (15.82 MiB) (98.86%) | 1,100 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,254 |
| **Coverage %** | **1.14%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,189 / 2,254 (52.75%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,149 · 78,048 B (76.2 KiB)) · `audio.m4a-song-table` (1 · 12,000 B (11.7 KiB)) · `compress.bios-huffman` (2 · 1,522 B (1.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0055DF28` | 1,180,712 B (1.13 MiB) | `7.245` bits/B | 0 |
| `0x00374284` | 787,728 B (769.3 KiB) | `7.326` bits/B | 0 |
| `0x00E8E138` | 734,416 B (717.2 KiB) | `7.700` bits/B | 0 |
| `0x00D8F140` | 613,844 B (599.5 KiB) | `7.897` bits/B | 0 |
| `0x00F41628` | 461,160 B (450.4 KiB) | `7.668` bits/B | 0 |

- **Download Asset Map:** [`BTME-r0-bffa41f7ca1bd0c2.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BTME-r0-bffa41f7ca1bd0c2.asset-map.json.gz) (141,130 B (137.8 KiB))

```sh
gzip -dk BTME-r0-bffa41f7ca1bd0c2.asset-map.json.gz && gbakit map verify rom.gba BTME-r0-bffa41f7ca1bd0c2.asset-map.json
gbakit assets export rom.gba --asset-map BTME-r0-bffa41f7ca1bd0c2.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`107` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `12` · RLE `0x14/15`: `19`
- **Scene & Packaging Footprint:** `42` ROM pointer tables (`≥32` entries, `5` `≥200`) · `138` relative `u32` TOCs · `186` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1028)**
- **Wireless Adapter (RFU_V1028):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1028` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x016564`, `0x016664`, `0x016d04` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0171e4`, `0x01cea4`, `0x01cf68`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x021778`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x021784`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x041e40`, `0x076d74`, `0x089b92`, `0x0933ac` · SDK signatures: `MBOOT` at `0x02177c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

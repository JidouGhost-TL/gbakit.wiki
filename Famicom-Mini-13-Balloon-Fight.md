# Famicom Mini 13 - Balloon Fight

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FBFJ-r0-441bb0b8c083d308.html)** · **[Save Format Map](Famicom-Mini-13-Balloon-Fight-Save-map)**

- **Full Release Title:** Famicom Mini 13 - Balloon Fight (Japan)
- **Game Code / Family:** `FBFJ` / `FBF`
- **Release Key:** `FBFJ-r0-441bb0b8c083d308`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FBFJ-r0-441bb0b8c083d308-boot.png) ![Loaded](screenshots/FBFJ-r0-441bb0b8c083d308-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 13 - Balloon Fight Save Map](Famicom-Mini-13-Balloon-Fight-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-13-balloon-fight/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 263,808 B (257.6 KiB) (25.16%) | 18 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 784,768 B (766.4 KiB) (74.84%) | 18 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 36 |
| **Coverage %** | **25.16%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 16 / 36 (44.44%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (16 · 1,472 B (1.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000A0A4C` | 390,580 B (381.4 KiB) | `8.000` bits/B | 0 |
| `0x000604C4` | 263,528 B (257.4 KiB) | `8.000` bits/B | 0 |
| `0x0004D658` | 76,232 B (74.4 KiB) | `7.999` bits/B | 0 |
| `0x000051B0` | 33,960 B (33.2 KiB) | `7.346` bits/B | 0 |
| `0x00001188` | 6,776 B (6.6 KiB) | `6.079` bits/B | 0 |

- **Download Asset Map:** [`FBFJ-r0-441bb0b8c083d308.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FBFJ-r0-441bb0b8c083d308.asset-map.json.gz) (2,610 B (2.5 KiB))

```sh
gzip -dk FBFJ-r0-441bb0b8c083d308.asset-map.json.gz && gbakit map verify rom.gba FBFJ-r0-441bb0b8c083d308.asset-map.json
gbakit assets export rom.gba --asset-map FBFJ-r0-441bb0b8c083d308.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `27` · Huffman `0x13`: `9` · RLE `0x14/15`: `18`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `52` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1023)**
- **Wireless Adapter (RFU_V1023):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1023` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005798`, `0x005b04`, `0x005c58` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000e58`, `0x005aa8`, `0x005d80`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x0062d0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x014678`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x018ad0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x0062dc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x018adc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0008be`, `0x04cdb2`, `0x08ad06`, `0x0ccf8c` · SDK signatures: `MBOOT` at `0x0062d4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

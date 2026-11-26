# Famicom Mini 30 - SD Gundam World - Gachapon Senshi Scramble Wars

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FSDJ-r0-d378703b348fe5bc.html)** · **[Save Format Map](Famicom-Mini-30-SD-Gundam-World-Gachapon-Senshi-Scramble-Wars-Save-map)**

- **Full Release Title:** Famicom Mini 30 - SD Gundam World - Gachapon Senshi Scramble Wars (Japan)
- **Game Code / Family:** `FSDJ` / `FSD`
- **Release Key:** `FSDJ-r0-d378703b348fe5bc`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FSDJ-r0-d378703b348fe5bc-boot.png) ![Loaded](screenshots/FSDJ-r0-d378703b348fe5bc-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 30 - SD Gundam World - Gachapon Senshi Scramble Wars Save Map](Famicom-Mini-30-SD-Gundam-World-Gachapon-Senshi-Scramble-Wars-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-30-sd-gundam-world-gachapon-senshi-scramble-wars/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 263,776 B (257.6 KiB) (25.16%) | 17 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 784,800 B (766.4 KiB) (74.84%) | 17 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 34 |
| **Coverage %** | **25.16%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 15 / 34 (44.12%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (15 · 1,440 B (1.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0004E098` | 337,440 B (329.5 KiB) | `8.000` bits/B | 0 |
| `0x000A06D8` | 262,288 B (256.1 KiB) | `8.000` bits/B | 0 |
| `0x000E0788` | 129,144 B (126.1 KiB) | `8.000` bits/B | 0 |
| `0x0000535C` | 36,156 B (35.3 KiB) | `7.341` bits/B | 0 |
| `0x00001284` | 6,924 B (6.8 KiB) | `6.067` bits/B | 0 |

- **Download Asset Map:** [`FSDJ-r0-d378703b348fe5bc.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FSDJ-r0-d378703b348fe5bc.asset-map.json.gz) (2,469 B (2.4 KiB))

```sh
gzip -dk FSDJ-r0-d378703b348fe5bc.asset-map.json.gz && gbakit map verify rom.gba FSDJ-r0-d378703b348fe5bc.asset-map.json
gbakit assets export rom.gba --asset-map FSDJ-r0-d378703b348fe5bc.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `18` · LZ77 `0x11/12`: `26` · Huffman `0x13`: `12` · RLE `0x14/15`: `25`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `44` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1026)**
- **Wireless Adapter (RFU_V1026):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1026` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005944`, `0x005cb4`, `0x005e0c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000f50`, `0x005c58`, `0x005f34`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x006484`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x015a4c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x019fe0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x006490`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x019fec`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0009b6`, `0x03c52e`, `0x04fee2`, `0x06eba6` · SDK signatures: `MBOOT` at `0x006488`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

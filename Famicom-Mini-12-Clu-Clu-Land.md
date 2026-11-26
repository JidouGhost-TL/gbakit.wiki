# Famicom Mini 12 - Clu Clu Land

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FCLJ-r0-34851731cb778606.html)** · **[Save Format Map](Famicom-Mini-12-Clu-Clu-Land-Save-map)**

- **Full Release Title:** Famicom Mini 12 - Clu Clu Land (Japan)
- **Game Code / Family:** `FCLJ` / `FCL`
- **Release Key:** `FCLJ-r0-34851731cb778606`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FCLJ-r0-34851731cb778606-boot.png) ![Loaded](screenshots/FCLJ-r0-34851731cb778606-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 12 - Clu Clu Land Save Map](Famicom-Mini-12-Clu-Clu-Land-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-12-clu-clu-land/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 263,744 B (257.6 KiB) (25.15%) | 16 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 784,832 B (766.4 KiB) (74.85%) | 16 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 32 |
| **Coverage %** | **25.15%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 15 / 32 (46.88%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (14 · 1,408 B (1.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0005FE24` | 655,836 B (640.5 KiB) | `8.000` bits/B | 0 |
| `0x0004D624` | 75,744 B (74.0 KiB) | `7.999` bits/B | 0 |
| `0x000051B4` | 33,904 B (33.1 KiB) | `7.335` bits/B | 0 |
| `0x00001168` | 6,796 B (6.6 KiB) | `6.086` bits/B | 0 |
| `0x000000C0` | 4,084 B (4.0 KiB) | `6.375` bits/B | 1 |

- **Download Asset Map:** [`FCLJ-r0-34851731cb778606.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FCLJ-r0-34851731cb778606.asset-map.json.gz) (2,392 B (2.3 KiB))

```sh
gzip -dk FCLJ-r0-34851731cb778606.asset-map.json.gz && gbakit map verify rom.gba FCLJ-r0-34851731cb778606.asset-map.json
gbakit assets export rom.gba --asset-map FCLJ-r0-34851731cb778606.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `10` · RLE `0x14/15`: `27`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `43` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1023)**
- **Wireless Adapter (RFU_V1023):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1023` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0057a0`, `0x005b10`, `0x005c68` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000e34`, `0x005ab4`, `0x005d90`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x0062e0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x014640`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x018a94`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x0062ec`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x018aa0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x00089a`, `0x05908a`, `0x06caa0`, `0x079a6e` · SDK signatures: `MBOOT` at `0x0062e4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

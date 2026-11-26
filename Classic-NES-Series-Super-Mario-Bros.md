# Classic NES Series - Super Mario Bros.

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FSME-r0-5e8ee5d663a77676.html)** · **[Save Format Map](Classic-NES-Series-Super-Mario-Bros-Save-map)**

- **Full Release Title:** Classic NES Series - Super Mario Bros. (USA, Europe)
- **Game Code / Family:** `FSME` / `FSM`
- **Release Key:** `FSME-r0-5e8ee5d663a77676`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FSME-r0-5e8ee5d663a77676-boot.png) ![Loaded](screenshots/FSME-r0-5e8ee5d663a77676-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Classic NES Series - Super Mario Bros. Save Map](Classic-NES-Series-Super-Mario-Bros-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/classic-nes-series-super-mario-bros/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 264,096 B (257.9 KiB) (25.19%) | 27 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 784,480 B (766.1 KiB) (74.81%) | 27 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 54 |
| **Coverage %** | **25.19%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 25 / 54 (46.30%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (25 · 1,760 B (1.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00080020` | 524,256 B (512.0 KiB) | `8.000` bits/B | 0 |
| `0x00060040` | 131,008 B (127.9 KiB) | `7.999` bits/B | 0 |
| `0x0004CFB8` | 77,928 B (76.1 KiB) | `7.999` bits/B | 0 |
| `0x00004EC0` | 33,016 B (32.2 KiB) | `7.320` bits/B | 0 |
| `0x00001128` | 6,660 B (6.5 KiB) | `6.073` bits/B | 0 |

- **Download Asset Map:** [`FSME-r0-5e8ee5d663a77676.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FSME-r0-5e8ee5d663a77676.asset-map.json.gz) (3,615 B (3.5 KiB))

```sh
gzip -dk FSME-r0-5e8ee5d663a77676.asset-map.json.gz && gbakit map verify rom.gba FSME-r0-5e8ee5d663a77676.asset-map.json
gbakit assets export rom.gba --asset-map FSME-r0-5e8ee5d663a77676.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `11` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `55` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1021)**
- **Wireless Adapter (RFU_V1021):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1021` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00547c`, `0x0057ec`, `0x005944` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000e10`, `0x005790`, `0x005a6c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x005fbc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x013994`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x017b28`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x005fc8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x017b34`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x000876`, `0x038054`, `0x07f142`, `0x087d26` · SDK signatures: `MBOOT` at `0x005fc0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

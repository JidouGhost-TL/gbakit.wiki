# Classic NES Series - Pac-Man

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FP7E-r0-e5dd09eb171d1081.html)** · **[Save Format Map](Classic-NES-Series-Pac-Man-Save-map)**

- **Full Release Title:** Classic NES Series - Pac-Man (USA, Europe)
- **Game Code / Family:** `FP7E` / `FP7`
- **Release Key:** `FP7E-r0-e5dd09eb171d1081`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FP7E-r0-e5dd09eb171d1081-boot.png) ![Loaded](screenshots/FP7E-r0-e5dd09eb171d1081-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Classic NES Series - Pac-Man Save Map](Classic-NES-Series-Pac-Man-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/classic-nes-series-pac-man/save-format.json)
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
| **Entries w/ Code Refs** | 27 / 54 (50.00%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (25 · 1,760 B (1.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0004D35C` | 732,324 B (715.2 KiB) | `8.000` bits/B | 0 |
| `0x00005230` | 33,068 B (32.3 KiB) | `7.317` bits/B | 0 |
| `0x000013F4` | 6,780 B (6.6 KiB) | `6.084` bits/B | 0 |
| `0x0000098C` | 2,484 B (2.4 KiB) | `6.188` bits/B | 1 |
| `0x000000C0` | 2,220 B (2.2 KiB) | `6.221` bits/B | 0 |

- **Download Asset Map:** [`FP7E-r0-e5dd09eb171d1081.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FP7E-r0-e5dd09eb171d1081.asset-map.json.gz) (3,617 B (3.5 KiB))

```sh
gzip -dk FP7E-r0-e5dd09eb171d1081.asset-map.json.gz && gbakit map verify rom.gba FP7E-r0-e5dd09eb171d1081.asset-map.json
gbakit assets export rom.gba --asset-map FP7E-r0-e5dd09eb171d1081.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `24` · Huffman `0x13`: `11` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `48` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1021)**
- **Wireless Adapter (RFU_V1021):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1021` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005814`, `0x005b80`, `0x005cd4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0010c4`, `0x005b28`, `0x005dfc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x00634c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x01410c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x018614`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x006358`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x018620`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x000b2a`, `0x0524fc`, `0x07dc5c`, `0x091c06` · SDK signatures: `MBOOT` at `0x006350`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

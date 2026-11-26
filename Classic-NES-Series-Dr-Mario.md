# Classic NES Series - Dr. Mario

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FDME-r0-0c8e7923a5fbb99f.html)** · **[Save Format Map](Classic-NES-Series-Dr-Mario-Save-map)**

- **Full Release Title:** Classic NES Series - Dr. Mario (USA, Europe)
- **Game Code / Family:** `FDME` / `FDM`
- **Release Key:** `FDME-r0-0c8e7923a5fbb99f`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FDME-r0-0c8e7923a5fbb99f-boot.png) ![Loaded](screenshots/FDME-r0-0c8e7923a5fbb99f-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Classic NES Series - Dr. Mario Save Map](Classic-NES-Series-Dr-Mario-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/classic-nes-series-dr-mario/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 264,640 B (258.4 KiB) (25.24%) | 29 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 783,936 B (765.6 KiB) (74.76%) | 29 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 58 |
| **Coverage %** | **25.24%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 27 / 58 (46.55%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (27 · 2,304 B (2.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0005DE20` | 664,032 B (648.5 KiB) | `8.000` bits/B | 0 |
| `0x00010040` | 56,800 B (55.5 KiB) | `5.656` bits/B | 0 |
| `0x000064EC` | 33,684 B (32.9 KiB) | `3.037` bits/B | 0 |
| `0x00001530` | 6,828 B (6.7 KiB) | `6.070` bits/B | 0 |
| `0x0000E8A0` | 5,216 B (5.1 KiB) | `2.541` bits/B | 0 |

- **Download Asset Map:** [`FDME-r0-0c8e7923a5fbb99f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FDME-r0-0c8e7923a5fbb99f.asset-map.json.gz) (3,828 B (3.7 KiB))

```sh
gzip -dk FDME-r0-0c8e7923a5fbb99f.asset-map.json.gz && gbakit map verify rom.gba FDME-r0-0c8e7923a5fbb99f.asset-map.json
gbakit assets export rom.gba --asset-map FDME-r0-0c8e7923a5fbb99f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `16` · LZ77 `0x11/12`: `23` · Huffman `0x13`: `7` · RLE `0x14/15`: `27`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `74` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1026)**
- **Wireless Adapter (RFU_V1026):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1026` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005988`, `0x005cfc`, `0x005e54` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001208`, `0x005ca0`, `0x005f7c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x0064cc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x025d30`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x02aaec`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x0064d8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x02aaf8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x000c6e`, `0x03dc42`, `0x0500aa`, `0x05400e` · SDK signatures: `MBOOT` at `0x0064d0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

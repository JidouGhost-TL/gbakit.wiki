# Famicom Mini 16 - Dig Dug

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FDDJ-r0-9a7acb4a1d48fc34.html)** · **[Save Format Map](Famicom-Mini-16-Dig-Dug-Save-map)**

- **Full Release Title:** Famicom Mini 16 - Dig Dug (Japan)
- **Game Code / Family:** `FDDJ` / `FDD`
- **Release Key:** `FDDJ-r0-9a7acb4a1d48fc34`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FDDJ-r0-9a7acb4a1d48fc34-boot.png) ![Loaded](screenshots/FDDJ-r0-9a7acb4a1d48fc34-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 16 - Dig Dug Save Map](Famicom-Mini-16-Dig-Dug-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-16-dig-dug/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 264,736 B (258.5 KiB) (25.25%) | 17 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 783,840 B (765.5 KiB) (74.75%) | 17 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 34 |
| **Coverage %** | **25.25%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 15 / 34 (44.12%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (15 · 2,400 B (2.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000600F8` | 655,112 B (639.8 KiB) | `8.000` bits/B | 0 |
| `0x000097B8` | 48,988 B (47.8 KiB) | `5.477` bits/B | 0 |
| `0x00055714` | 42,980 B (42.0 KiB) | `7.998` bits/B | 0 |
| `0x00005290` | 17,192 B (16.8 KiB) | `4.183` bits/B | 0 |
| `0x00001234` | 6,812 B (6.7 KiB) | `6.033` bits/B | 0 |

- **Download Asset Map:** [`FDDJ-r0-9a7acb4a1d48fc34.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FDDJ-r0-9a7acb4a1d48fc34.asset-map.json.gz) (2,488 B (2.4 KiB))

```sh
gzip -dk FDDJ-r0-9a7acb4a1d48fc34.asset-map.json.gz && gbakit map verify rom.gba FDDJ-r0-9a7acb4a1d48fc34.asset-map.json
gbakit assets export rom.gba --asset-map FDDJ-r0-9a7acb4a1d48fc34.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `17` · Huffman `0x13`: `8` · RLE `0x14/15`: `24`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `63` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1023)**
- **Wireless Adapter (RFU_V1023):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1023` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00587c`, `0x005bec`, `0x005d44` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000f00`, `0x005b90`, `0x005e6c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x0063bc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x01c7b4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x020ce4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x0063c8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x020cf0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x000966`, `0x0575ba`, `0x06b118`, `0x08af48` · SDK signatures: `MBOOT` at `0x0063c0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

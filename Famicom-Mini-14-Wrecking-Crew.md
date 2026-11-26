# Famicom Mini 14 - Wrecking Crew

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FWCJ-r0-156b442e17cfa1c5.html)** · **[Save Format Map](Famicom-Mini-14-Wrecking-Crew-Save-map)**

- **Full Release Title:** Famicom Mini 14 - Wrecking Crew (Japan)
- **Game Code / Family:** `FWCJ` / `FWC`
- **Release Key:** `FWCJ-r0-156b442e17cfa1c5`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FWCJ-r0-156b442e17cfa1c5-boot.png) ![Loaded](screenshots/FWCJ-r0-156b442e17cfa1c5-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 14 - Wrecking Crew Save Map](Famicom-Mini-14-Wrecking-Crew-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-14-wrecking-crew/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 264,256 B (258.1 KiB) (25.20%) | 17 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 784,320 B (765.9 KiB) (74.80%) | 17 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 34 |
| **Coverage %** | **25.20%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 16 / 34 (47.06%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (15 · 1,920 B (1.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0006016C` | 392,868 B (383.7 KiB) | `8.000` bits/B | 0 |
| `0x000C0030` | 262,096 B (256.0 KiB) | `8.000` bits/B | 0 |
| `0x0004DB24` | 74,824 B (73.1 KiB) | `7.999` bits/B | 0 |
| `0x00005590` | 34,196 B (33.4 KiB) | `7.339` bits/B | 0 |
| `0x00001160` | 7,472 B (7.3 KiB) | `6.077` bits/B | 0 |

- **Download Asset Map:** [`FWCJ-r0-156b442e17cfa1c5.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FWCJ-r0-156b442e17cfa1c5.asset-map.json.gz) (2,547 B (2.5 KiB))

```sh
gzip -dk FWCJ-r0-156b442e17cfa1c5.asset-map.json.gz && gbakit map verify rom.gba FWCJ-r0-156b442e17cfa1c5.asset-map.json
gbakit assets export rom.gba --asset-map FWCJ-r0-156b442e17cfa1c5.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `18` · LZ77 `0x11/12`: `26` · Huffman `0x13`: `11` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `54` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1023)**
- **Wireless Adapter (RFU_V1023):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1023` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005b7c`, `0x005eec`, `0x006044` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000e2c`, `0x005e90`, `0x00616c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x0066bc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x015038`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x019864`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x0066c8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x019870`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x000892`, `0x072bd4`, `0x089734`, `0x0ac7ac` · SDK signatures: `MBOOT` at `0x0066c0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

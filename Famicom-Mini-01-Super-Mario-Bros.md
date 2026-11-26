# Famicom Mini 01 - Super Mario Bros.

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FSMJ-r1-9d44c1e5cb6ad97c.html)**

- **Full Release Title:** Famicom Mini 01 - Super Mario Bros. (Japan) (En) (Rev 1)
- **Game Code / Family:** `FSMJ` / `FSM`
- **Release Key:** `FSMJ-r1-9d44c1e5cb6ad97c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `FSME` (`FSME-r0-5e8ee5d663a77676`, header family `FSM`).*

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
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00510c`, `0x005480`, `0x0055dc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000bcc`, `0x005424`, `0x005704`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x009c8c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x01478c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x01c5a4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x009c98`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x01c5b0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0007a2` · SDK signatures: `MBOOT` at `0x009c90`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

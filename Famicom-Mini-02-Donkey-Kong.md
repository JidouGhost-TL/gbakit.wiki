# Famicom Mini 02 - Donkey Kong

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FDKJ-r0-c3b05c5b0f4fe4ad.html)**

- **Full Release Title:** Famicom Mini 02 - Donkey Kong (Japan) (En)
- **Game Code / Family:** `FDKJ` / `FDK`
- **Release Key:** `FDKJ-r0-c3b05c5b0f4fe4ad`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FDKJ-r0-c3b05c5b0f4fe4ad-boot.png) ![Loaded](screenshots/FDKJ-r0-c3b05c5b0f4fe4ad-loaded.png)

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `FDKE` (`FDKE-r0-eb95e91780768410`, header family `FDK`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 264,032 B (257.8 KiB) (25.18%) | 25 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 784,544 B (766.2 KiB) (74.82%) | 25 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 50 |
| **Coverage %** | **25.18%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 24 / 50 (48.00%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (23 · 1,696 B (1.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0004CFC0` | 733,248 B (716.1 KiB) | `8.000` bits/B | 0 |
| `0x00004ED4` | 33,004 B (32.2 KiB) | `7.320` bits/B | 0 |
| `0x0000113C` | 6,660 B (6.5 KiB) | `6.073` bits/B | 0 |
| `0x000000C0` | 4,064 B (4.0 KiB) | `6.390` bits/B | 1 |
| `0x00004100` | 1,936 B (1.9 KiB) | `5.940` bits/B | 0 |

- **Download Asset Map:** [`FDKE-r0-eb95e91780768410.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FDKE-r0-eb95e91780768410.asset-map.json.gz) (3,377 B (3.3 KiB))

```sh
gzip -dk FDKE-r0-eb95e91780768410.asset-map.json.gz && gbakit map verify rom.gba FDKE-r0-eb95e91780768410.asset-map.json
gbakit assets export rom.gba --asset-map FDKE-r0-eb95e91780768410.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `6` · RLE `0x14/15`: `26`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `55` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1021)**
- **Wireless Adapter (RFU_V1021):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1021` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005120`, `0x005494`, `0x0055f0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000be0`, `0x005438`, `0x005718`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x009ca0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x014784`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x01c5b0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x009cac`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x01c5bc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0007b6` · SDK signatures: `MBOOT` at `0x009ca4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

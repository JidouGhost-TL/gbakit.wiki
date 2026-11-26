# Pokemon - Aurora Ticket Distribution

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/JPAJ-r0-90c3dccecbea1e7f.html)**

- **Full Release Title:** Pokemon - Aurora Ticket Distribution (USA) (Kiosk)
- **Game Code / Family:** `JPAJ` / `JPA`
- **Release Key:** `JPAJ-r0-90c3dccecbea1e7f`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/JPAJ-r0-90c3dccecbea1e7f-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 4,645 B (4.5 KiB) (0.11%) | 44 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,410,164 B (3.25 MiB) (81.30%) | 1 |
| **Unknown** | 779,495 B (761.2 KiB) (18.58%) | 37 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 82 |
| **Coverage %** | **81.42%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 49 / 82 (59.76%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (42 · 4,224 B (4.1 KiB)) · `studio.is-asc03` (1 · 229 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00016CAC` | 240,120 B (234.5 KiB) | `3.336` bits/B | 0 |
| `0x0008E5CC` | 201,024 B (196.3 KiB) | `0.068` bits/B | 0 |
| `0x00062AC0` | 163,840 B (160.0 KiB) | `1.178` bits/B | 2 |
| `0x000516C4` | 65,532 B (64.0 KiB) | `1.068` bits/B | 0 |
| `0x00006DB0` | 57,812 B (56.5 KiB) | `6.107` bits/B | 0 |

- **Download Asset Map:** [`JPAJ-r0-90c3dccecbea1e7f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/JPAJ-r0-90c3dccecbea1e7f.asset-map.json.gz) (6,113 B (6.0 KiB))

```sh
gzip -dk JPAJ-r0-90c3dccecbea1e7f.asset-map.json.gz && gbakit map verify rom.gba JPAJ-r0-90c3dccecbea1e7f.asset-map.json
gbakit assets export rom.gba --asset-map JPAJ-r0-90c3dccecbea1e7f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`5` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `20` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC)
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x08e310`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `2` load references in code
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1021)**
- **Wireless Adapter (RFU_V1021):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1021` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00820c`, `0x0090d8`, `0x009104` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x008200`, `0x0082c4`, `0x00bcfc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x08e2ec`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x08e2f8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · SDK signatures: `MBOOT` at `0x08e2f0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

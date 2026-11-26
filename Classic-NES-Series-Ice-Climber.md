# Classic NES Series - Ice Climber

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FICE-r0-2f68937c830fe192.html)** · **[Save Format Map](Classic-NES-Series-Ice-Climber-Save-map)**

- **Full Release Title:** Classic NES Series - Ice Climber (USA, Europe)
- **Game Code / Family:** `FICE` / `FIC`
- **Release Key:** `FICE-r0-2f68937c830fe192`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Classic NES Series - Ice Climber Save Map](Classic-NES-Series-Ice-Climber-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/classic-nes-series-ice-climber/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 264,032 B (257.8 KiB) (25.18%) | 25 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 784,544 B (766.2 KiB) (74.82%) | 25 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 50 |
| **Coverage %** | **25.18%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 23 / 50 (46.00%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (23 · 1,696 B (1.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0004CFA0` | 733,280 B (716.1 KiB) | `8.000` bits/B | 0 |
| `0x00004EC0` | 32,992 B (32.2 KiB) | `7.320` bits/B | 0 |
| `0x00001128` | 6,660 B (6.5 KiB) | `6.073` bits/B | 0 |
| `0x000000C0` | 4,044 B (3.9 KiB) | `6.398` bits/B | 0 |
| `0x000040EC` | 1,936 B (1.9 KiB) | `5.925` bits/B | 0 |

- **Download Asset Map:** [`FICE-r0-2f68937c830fe192.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FICE-r0-2f68937c830fe192.asset-map.json.gz) (3,353 B (3.3 KiB))

```sh
gzip -dk FICE-r0-2f68937c830fe192.asset-map.json.gz && gbakit map verify rom.gba FICE-r0-2f68937c830fe192.asset-map.json
gbakit assets export rom.gba --asset-map FICE-r0-2f68937c830fe192.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `8` · RLE `0x14/15`: `18`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `56` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1021)**
- **Wireless Adapter (RFU_V1021):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1021` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00547c`, `0x0057ec`, `0x005944` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000e10`, `0x005790`, `0x005a6c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x005fbc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x0139cc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x017b60`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x005fc8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x017b6c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x000876`, `0x02eb62`, `0x037ec2`, `0x03c5f8` · SDK signatures: `MBOOT` at `0x005fc0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

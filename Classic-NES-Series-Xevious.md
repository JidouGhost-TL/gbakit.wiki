# Classic NES Series - Xevious

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FXVE-r0-604fd742a0c19ef0.html)** · **[Save Format Map](Classic-NES-Series-Xevious-Save-map)**

- **Full Release Title:** Classic NES Series - Xevious (USA, Europe)
- **Game Code / Family:** `FXVE` / `FXV`
- **Release Key:** `FXVE-r0-604fd742a0c19ef0`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Classic NES Series - Xevious Save Map](Classic-NES-Series-Xevious-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/classic-nes-series-xevious/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 264,736 B (258.5 KiB) (25.25%) | 32 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 783,840 B (765.5 KiB) (74.75%) | 32 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 64 |
| **Coverage %** | **25.25%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 31 / 64 (48.44%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (30 · 2,400 B (2.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00060900` | 394,692 B (385.4 KiB) | `8.000` bits/B | 0 |
| `0x000C0EE4` | 258,332 B (252.3 KiB) | `8.000` bits/B | 0 |
| `0x000091E0` | 49,288 B (48.1 KiB) | `5.600` bits/B | 0 |
| `0x00055268` | 44,472 B (43.4 KiB) | `7.998` bits/B | 0 |
| `0x00006218` | 11,720 B (11.4 KiB) | `3.108` bits/B | 0 |

- **Download Asset Map:** [`FXVE-r0-604fd742a0c19ef0.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FXVE-r0-604fd742a0c19ef0.asset-map.json.gz) (4,243 B (4.1 KiB))

```sh
gzip -dk FXVE-r0-604fd742a0c19ef0.asset-map.json.gz && gbakit map verify rom.gba FXVE-r0-604fd742a0c19ef0.asset-map.json
gbakit assets export rom.gba --asset-map FXVE-r0-604fd742a0c19ef0.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `18` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `10` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `54` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1021)**
- **Wireless Adapter (RFU_V1021):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1021` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0056e4`, `0x005a54`, `0x005bac` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000f6c`, `0x0059f8`, `0x005cd4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x006224`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x01bec8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x02029c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x006230`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x0202a8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0009d2`, `0x030a74`, `0x0512e0`, `0x089218` · SDK signatures: `MBOOT` at `0x006228`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

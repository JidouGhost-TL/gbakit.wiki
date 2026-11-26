# Lord of the Rings, The - The Third Age

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B3AE-r0-721d5d0339f4c97a.html)** · **[Save Format Map](Lord-of-the-Rings-The-The-Third-Age-Save-map)**

- **Full Release Title:** Lord of the Rings, The - The Third Age (USA, Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `B3AE` / `B3A`
- **Release Key:** `B3AE-r0-721d5d0339f4c97a`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `None / unknown`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Lord of the Rings, The - The Third Age Save Map](Lord-of-the-Rings-The-The-Third-Age-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/lord-of-the-rings-the-the-third-age/lord-of-the-rings-the-the-third-age.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lord-of-the-rings-the-the-third-age/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `10` · **Caller Chains:** `0` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `56` · RLE (`0x30`): `18` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,880,793 B (1.79 MiB) (11.21%) | 2,041 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 233,251 B (227.8 KiB) (1.39%) | 1 |
| **Unknown** | 14,663,172 B (13.98 MiB) (87.40%) | 1,995 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 4,037 |
| **Coverage %** | **12.60%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,224 / 4,037 (55.09%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (265 · 1,734,723 B (1.65 MiB)) · `gfx.gba-palette` (1,753 · 120,416 B (117.6 KiB)) · `compress.bios-huffman` (1 · 24,854 B (24.3 KiB)) · `compress.bios-lz77` (10 · 334 B) · `compress.bios-rle` (11 · 274 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000FE00C` | 235,700 B (230.2 KiB) | `7.495` bits/B | 0 |
| `0x00A3201C` | 210,352 B (205.4 KiB) | `7.908` bits/B | 0 |
| `0x00C1E67C` | 190,868 B (186.4 KiB) | `7.956` bits/B | 1 |
| `0x00B3B8B0` | 188,396 B (184.0 KiB) | `7.954` bits/B | 1 |
| `0x000C2830` | 186,512 B (182.1 KiB) | `7.875` bits/B | 0 |

- **Download Asset Map:** [`B3AE-r0-721d5d0339f4c97a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B3AE-r0-721d5d0339f4c97a.asset-map.json.gz) (261,212 B (255.1 KiB))

```sh
gzip -dk B3AE-r0-721d5d0339f4c97a.asset-map.json.gz && gbakit map verify rom.gba B3AE-r0-721d5d0339f4c97a.asset-map.json
gbakit assets export rom.gba --asset-map B3AE-r0-721d5d0339f4c97a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`47` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `6` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `21` ROM pointer tables (`≥32` entries, `2` `≥200`) · `92` relative `u32` TOCs · `154` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1014)**
- **Wireless Adapter (RFU_V1014):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1014` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03c73c`, `0x03c7f8`, `0x03cac0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03cc2c`, `0x03cd10`, `0x03cd8c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0xa0a3e0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0xa0a3ec`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0bbb7e`, `0x0dbbec`, `0x140bb6`, `0x16df58` · SDK signatures: `MBOOT` at `0xa0a3e4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

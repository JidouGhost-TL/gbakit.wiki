# Keroro Gunsou - Taiketsu! Gekisou Keronprix Daisakusen de Arimasu!!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKJJ-r0-baf7eb66f3d35210.html)**

- **Full Release Title:** Keroro Gunsou - Taiketsu! Gekisou Keronprix Daisakusen de Arimasu!! (Japan)
- **Game Code / Family:** `BKJJ` / `BKJ`
- **Release Key:** `BKJJ-r0-baf7eb66f3d35210`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BKJJ-r0-baf7eb66f3d35210-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 374,229 B (365.5 KiB) (8.92%) | 590 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,033,468 B (1009.2 KiB) (24.64%) | 1 |
| **Unknown** | 2,786,607 B (2.66 MiB) (66.44%) | 540 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,131 |
| **Coverage %** | **33.56%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 599 / 1,131 (52.96%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (175 · 314,957 B (307.6 KiB)) · `gfx.gba-palette` (413 · 57,856 B (56.5 KiB)) · `audio.m4a-song-table` (1 · 1,224 B (1.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001A6B0C` | 801,436 B (782.7 KiB) | `5.373` bits/B | 0 |
| `0x002BE6D8` | 258,608 B (252.5 KiB) | `7.542` bits/B | 0 |
| `0x00080824` | 248,096 B (242.3 KiB) | `4.631` bits/B | 0 |
| `0x0027B39C` | 173,028 B (169.0 KiB) | `7.212` bits/B | 0 |
| `0x00060524` | 130,524 B (127.5 KiB) | `4.464` bits/B | 0 |

- **Download Asset Map:** [`BKJJ-r0-baf7eb66f3d35210.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BKJJ-r0-baf7eb66f3d35210.asset-map.json.gz) (64,441 B (62.9 KiB))

```sh
gzip -dk BKJJ-r0-baf7eb66f3d35210.asset-map.json.gz && gbakit map verify rom.gba BKJJ-r0-baf7eb66f3d35210.asset-map.json
gbakit assets export rom.gba --asset-map BKJJ-r0-baf7eb66f3d35210.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`10` ASCII strings · `200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `4` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `1` `≥200`) · `218` relative `u32` TOCs · `197` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1014)**
- **Wireless Adapter (RFU_V1014):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1014` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0387d0`, `0x0389bc`, `0x0389f4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0387c4`, `0x038888`, `0x038ab4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x2fd934`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x2fd940`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x123948`, `0x155204`, `0x27699a`, `0x288c2a` · SDK signatures: `MBOOT` at `0x2fd938`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

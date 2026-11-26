# Konjiki no Gashbell!! The Card Battle for GBA

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKEJ-r0-d01b486ec175fd37.html)**

- **Full Release Title:** Konjiki no Gashbell!! The Card Battle for GBA (Japan)
- **Game Code / Family:** `BKEJ` / `BKE`
- **Release Key:** `BKEJ-r0-d01b486ec175fd37`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BKEJ-r0-d01b486ec175fd37-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 9,474,417 B (9.04 MiB) (56.47%) | 1,983 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 7,302,799 B (6.96 MiB) (43.53%) | 1,724 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,707 |
| **Coverage %** | **56.47%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,196 / 3,707 (59.24%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,547 · 5,719,647 B (5.45 MiB)) · `audio.m4a-wavedata` (1 · 3,639,760 B (3.47 MiB)) · `compress.bios-huffman` (2 · 82,698 B (80.8 KiB)) · `gfx.gba-palette` (431 · 26,272 B (25.7 KiB)) · `audio.m4a-song-table` (1 · 5,848 B (5.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x007F3C58` | 4,793,088 B (4.57 MiB) | `6.909` bits/B | 1 |
| `0x006E8C07` | 137,937 B (134.7 KiB) | `4.075` bits/B | 0 |
| `0x0070C884` | 113,776 B (111.1 KiB) | `4.237` bits/B | 0 |
| `0x000E1B10` | 93,024 B (90.8 KiB) | `6.000` bits/B | 0 |
| `0x006C9739` | 58,795 B (57.4 KiB) | `4.844` bits/B | 0 |

- **Download Asset Map:** [`BKEJ-r0-d01b486ec175fd37.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BKEJ-r0-d01b486ec175fd37.asset-map.json.gz) (225,061 B (219.8 KiB))

```sh
gzip -dk BKEJ-r0-d01b486ec175fd37.asset-map.json.gz && gbakit map verify rom.gba BKEJ-r0-d01b486ec175fd37.asset-map.json
gbakit assets export rom.gba --asset-map BKEJ-r0-d01b486ec175fd37.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`2` ASCII strings · `200` Shift-JIS runs · `2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `28` · Huffman `0x13`: `3` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `51` ROM pointer tables (`≥32` entries, `3` `≥200`) · `2` relative `u32` TOCs · `191` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1028)**
- **Wireless Adapter (RFU_V1028):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1028` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0004f8`, `0x007974`, `0x00c550` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x087cf4`, `0x08a934`, `0x08a9f8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x02deb4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0xeab334`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0xeab340`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1c2dae`, `0x326fb2`, `0x436474`, `0x452e7a` · SDK signatures: `MBOOT` at `0xeab338`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Vattroller X - Taikenban

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BRXJ-r0-236d9d15f038de29.html)**

- **Full Release Title:** Vattroller X - Taikenban (Japan) (Demo) (Kiosk, GameCube)
- **Game Code / Family:** `BRXJ` / `BRX`
- **Release Key:** `BRXJ-r0-236d9d15f038de29`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BRXJ-r0-236d9d15f038de29-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08073bec)
- **Button Sequence:** `SELECT, DOWN, A, B, LEFT, UP, R`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03001A5C` · **ROM Table Address:** `0x08073bec`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BRXJ
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V103`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BRXJ` (`BRXJ-r0-f70d8207bee9d0b0`, header family `BRX`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 7,885,728 B (7.52 MiB) (94.01%) | 117 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 502,880 B (491.1 KiB) (5.99%) | 95 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 212 |
| **Coverage %** | **94.01%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 132 / 212 (62.26%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 7,875,520 B (7.51 MiB)) · `gfx.gba-palette` (114 · 7,968 B (7.8 KiB)) · `audio.m4a-song-table` (1 · 2,048 B (2.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0003FC18` | 85,088 B (83.1 KiB) | `6.604` bits/B | 0 |
| `0x00068434` | 47,032 B (45.9 KiB) | `6.590` bits/B | 0 |
| `0x00056B28` | 41,972 B (41.0 KiB) | `6.591` bits/B | 1 |
| `0x00027890` | 35,180 B (34.4 KiB) | `6.528` bits/B | 0 |
| `0x000379F0` | 31,476 B (30.7 KiB) | `6.538` bits/B | 4 |

- **Download Asset Map:** [`BRXJ-r0-f70d8207bee9d0b0.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BRXJ-r0-f70d8207bee9d0b0.asset-map.json.gz) (15,148 B (14.8 KiB))

```sh
gzip -dk BRXJ-r0-f70d8207bee9d0b0.asset-map.json.gz && gbakit map verify rom.gba BRXJ-r0-f70d8207bee9d0b0.asset-map.json
gbakit assets export rom.gba --asset-map BRXJ-r0-f70d8207bee9d0b0.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`14` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `5` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `32` ROM pointer tables (`≥32` entries, `4` `≥200`) · `18` relative `u32` TOCs · `439` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1026)**
- **Wireless Adapter (RFU_V1026):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1026` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x02190c`, `0x0227e0`, `0x02280c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x021900`, `0x0219c4`, `0x025448`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x0e4d00`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x0e4d0c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x097f86`, `0x09fb7a`, `0x0a181e`, `0x421a7e` · SDK signatures: `MBOOT` at `0x0e4d04`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

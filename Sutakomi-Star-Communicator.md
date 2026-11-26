# Sutakomi - Star Communicator

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASKJ-r0-8431715720d40839.html)**

- **Full Release Title:** Sutakomi - Star Communicator (Japan)
- **Game Code / Family:** `ASKJ` / `ASK`
- **Release Key:** `ASKJ-r0-8431715720d40839`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ASKJ-r0-8431715720d40839-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 31,266 B (30.5 KiB) (0.37%) | 296 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 8,357,342 B (7.97 MiB) (99.63%) | 281 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 577 |
| **Coverage %** | **0.37%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 324 / 577 (56.15%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (294 · 18,528 B (18.1 KiB)) · `compress.bios-rle` (1 · 12,546 B (12.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00484868` | 1,564,916 B (1.49 MiB) | `3.549` bits/B | 0 |
| `0x00738588` | 817,784 B (798.6 KiB) | `5.280` bits/B | 0 |
| `0x00240820` | 740,628 B (723.3 KiB) | `3.810` bits/B | 0 |
| `0x00300868` | 588,956 B (575.2 KiB) | `3.791` bits/B | 0 |
| `0x0008F804` | 552,532 B (539.6 KiB) | `6.870` bits/B | 0 |

- **Download Asset Map:** [`ASKJ-r0-8431715720d40839.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ASKJ-r0-8431715720d40839.asset-map.json.gz) (39,852 B (38.9 KiB))

```sh
gzip -dk ASKJ-r0-8431715720d40839.asset-map.json.gz && gbakit map verify rom.gba ASKJ-r0-8431715720d40839.asset-map.json
gbakit assets export rom.gba --asset-map ASKJ-r0-8431715720d40839.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`4` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `26` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `28` ROM pointer tables (`≥32` entries, `3` `≥200`) · `1` relative `u32` TOCs · `475` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0624cc`, `0x062880`, `0x0628d8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x062888`, `0x0649b4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x668348`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x668354`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Mail de Cute

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMCJ-r0-4e7ff8c32e0da82c.html)**

- **Full Release Title:** Mail de Cute (Japan)
- **Game Code / Family:** `AMCJ` / `AMC`
- **Release Key:** `AMCJ-r0-4e7ff8c32e0da82c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/AMCJ-r0-4e7ff8c32e0da82c-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,545,383 B (2.43 MiB) (30.34%) | 751 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 632,883 B (618.0 KiB) (7.54%) | 1 |
| **Unknown** | 5,210,342 B (4.97 MiB) (62.11%) | 741 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,493 |
| **Coverage %** | **37.89%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 804 / 1,493 (53.85%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (194 · 2,394,919 B (2.28 MiB)) · `gfx.gba-palette` (556 · 150,272 B (146.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002B1C4C` | 333,828 B (326.0 KiB) | `6.429` bits/B | 0 |
| `0x00705D6C` | 293,436 B (286.6 KiB) | `6.827` bits/B | 0 |
| `0x00698818` | 230,376 B (225.0 KiB) | `6.478` bits/B | 0 |
| `0x00665864` | 208,788 B (203.9 KiB) | `6.971` bits/B | 0 |
| `0x006D0C20` | 203,372 B (198.6 KiB) | `7.326` bits/B | 0 |

- **Download Asset Map:** [`AMCJ-r0-4e7ff8c32e0da82c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AMCJ-r0-4e7ff8c32e0da82c.asset-map.json.gz) (95,561 B (93.3 KiB))

```sh
gzip -dk AMCJ-r0-4e7ff8c32e0da82c.asset-map.json.gz && gbakit map verify rom.gba AMCJ-r0-4e7ff8c32e0da82c.asset-map.json
gbakit assets export rom.gba --asset-map AMCJ-r0-4e7ff8c32e0da82c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`8` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `3` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `3` `≥200`) · `2` relative `u32` TOCs · `214` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`FLASH_512K`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0242f8`, `0x02437c`, `0x0243fc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0245e0`, `0x027c84`, `0x029b1c`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x4d903c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x152418`, `0x2d3d06`, `0x303622`, `0x3036a0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

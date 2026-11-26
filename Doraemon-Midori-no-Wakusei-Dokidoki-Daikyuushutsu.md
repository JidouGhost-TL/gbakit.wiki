# Doraemon - Midori no Wakusei Dokidoki Daikyuushutsu!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ADRJ-r0-06ae24d11a9b69e6.html)**

- **Full Release Title:** Doraemon - Midori no Wakusei Dokidoki Daikyuushutsu! (Japan)
- **Game Code / Family:** `ADRJ` / `ADR`
- **Release Key:** `ADRJ-r0-06ae24d11a9b69e6`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ADRJ-r0-06ae24d11a9b69e6-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V110`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 185,186 B (180.8 KiB) (2.21%) | 1,799 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,326,159 B (1.26 MiB) (15.81%) | 1 |
| **Unknown** | 6,877,263 B (6.56 MiB) (81.98%) | 1,736 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,536 |
| **Coverage %** | **18.02%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,919 / 3,536 (54.27%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,797 · 173,664 B (169.6 KiB)) · `compress.bios-huffman` (1 · 11,330 B (11.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0054A554` | 608,340 B (594.1 KiB) | `6.803` bits/B | 0 |
| `0x00660020` | 374,640 B (365.9 KiB) | `6.693` bits/B | 0 |
| `0x00617D34` | 295,628 B (288.7 KiB) | `6.556` bits/B | 0 |
| `0x00361E34` | 265,148 B (258.9 KiB) | `4.772` bits/B | 0 |
| `0x005DEDC8` | 233,292 B (227.8 KiB) | `7.222` bits/B | 0 |

- **Download Asset Map:** [`ADRJ-r0-06ae24d11a9b69e6.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ADRJ-r0-06ae24d11a9b69e6.asset-map.json.gz) (211,904 B (206.9 KiB))

```sh
gzip -dk ADRJ-r0-06ae24d11a9b69e6.asset-map.json.gz && gbakit map verify rom.gba ADRJ-r0-06ae24d11a9b69e6.asset-map.json
gbakit assets export rom.gba --asset-map ADRJ-r0-06ae24d11a9b69e6.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`9` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `0` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `30` ROM pointer tables (`≥32` entries, `3` `≥200`) · `1` relative `u32` TOCs · `597` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x08fc80`, `0x090d60`, `0x090f6c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0918b8`, `0x093750`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x5cef98`, `0x5d7be0`, `0x63f00c`, `0x6a89b6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# EX Monopoly

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMOJ-r1-a12637951daa55b6.html)**

- **Full Release Title:** EX Monopoly (Japan) (Rev 1)
- **Game Code / Family:** `AMOJ` / `AMO`
- **Release Key:** `AMOJ-r1-a12637951daa55b6`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `None / unknown`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 332,425 B (324.6 KiB) (7.93%) | 374 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 237,247 B (231.7 KiB) (5.66%) | 1 |
| **Unknown** | 3,624,632 B (3.46 MiB) (86.42%) | 352 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 727 |
| **Coverage %** | **13.58%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 389 / 727 (53.51%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 257,220 B (251.2 KiB)) · `gfx.gba-palette` (333 · 50,496 B (49.3 KiB)) · `compress.bios-lz77` (38 · 23,821 B (23.3 KiB)) · `audio.m4a-song-table` (1 · 696 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0015345C` | 259,292 B (253.2 KiB) | `5.655` bits/B | 1 |
| `0x00103E3C` | 251,352 B (245.5 KiB) | `4.468` bits/B | 0 |
| `0x00192958` | 218,532 B (213.4 KiB) | `5.199` bits/B | 0 |
| `0x002B7378` | 206,616 B (201.8 KiB) | `6.682` bits/B | 0 |
| `0x00285428` | 200,956 B (196.2 KiB) | `7.682` bits/B | 0 |

- **Download Asset Map:** [`AMOJ-r1-a12637951daa55b6.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AMOJ-r1-a12637951daa55b6.asset-map.json.gz) (43,988 B (43.0 KiB))

```sh
gzip -dk AMOJ-r1-a12637951daa55b6.asset-map.json.gz && gbakit map verify rom.gba AMOJ-r1-a12637951daa55b6.asset-map.json
gbakit assets export rom.gba --asset-map AMOJ-r1-a12637951daa55b6.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`6` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `1` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `20` ROM pointer tables (`≥32` entries, `1` `≥200`) · `0` relative `u32` TOCs · `252` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001db0`, `0x01363c`, `0x035650` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x035a00`, `0x03a6a0`, `0x03a704`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x02179c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x03ac12`, `0x06a348`, `0x29a254`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

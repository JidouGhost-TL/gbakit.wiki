# Yu-Gi-Oh! Duel Monsters 5 Expert 1

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AY5J-r0-59f3141578ae1747.html)**

- **Full Release Title:** Yu-Gi-Oh! Duel Monsters 5 Expert 1 (Japan)
- **Game Code / Family:** `AY5J` / `AY5`
- **Release Key:** `AY5J-r0-59f3141578ae1747`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `SRAM 256K`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AY5E` (`AY5E-r0-1085ec7471106d15`, header family `AY5`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 738,569 B (721.3 KiB) (8.80%) | 706 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 31,384 B (30.6 KiB) (0.37%) | 1 |
| **Unknown** | 7,618,655 B (7.27 MiB) (90.82%) | 668 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,375 |
| **Coverage %** | **9.18%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 667 / 1,375 (48.51%) | — |

- **Top Identified Formats:** `audio.konami-sample` (62 · 482,122 B (470.8 KiB)) · `gfx.gba-palette` (642 · 153,984 B (150.4 KiB)) · `compress.bios-rle` (1 · 102,271 B (99.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00349DF0` | 1,011,472 B (987.8 KiB) | `7.635` bits/B | 0 |
| `0x002A4B08` | 676,552 B (660.7 KiB) | `7.588` bits/B | 0 |
| `0x00514634` | 595,696 B (581.7 KiB) | `7.621` bits/B | 0 |
| `0x00495950` | 519,364 B (507.2 KiB) | `7.584` bits/B | 0 |
| `0x005A5D44` | 516,272 B (504.2 KiB) | `7.640` bits/B | 0 |

- **Download Asset Map:** [`AY5E-r0-1085ec7471106d15.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AY5E-r0-1085ec7471106d15.asset-map.json.gz) (87,115 B (85.1 KiB))

```sh
gzip -dk AY5E-r0-1085ec7471106d15.asset-map.json.gz && gbakit map verify rom.gba AY5E-r0-1085ec7471106d15.asset-map.json
gbakit assets export rom.gba --asset-map AY5E-r0-1085ec7471106d15.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,497` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `24` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `8` · RLE `0x14/15`: `34`
- **Scene & Packaging Footprint:** `15` ROM pointer tables (`≥32` entries, `2` `≥200`) · `61` relative `u32` TOCs · `249` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00e0c0`, `0x00e134`, `0x016298` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x06a748`, `0x07b0b8`, `0x07b0e8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2764de`, `0x29b3b2`, `0x2aa12c`, `0x2bd21e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Zero-Tours

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZTJ-r0-4cb55fff4e7daecb.html)**

- **Full Release Title:** Zero-Tours (Japan)
- **Game Code / Family:** `AZTJ` / `AZT`
- **Release Key:** `AZTJ-r0-4cb55fff4e7daecb`
- **Engine / SDK Community:** `comm-078`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AZTJ-r0-4cb55fff4e7daecb-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `733` · RLE (`0x30`): `0` · Compressed Pointer Tables: `10` · SDK Save Tags: `FLASH_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,687,777 B (1.61 MiB) (40.24%) | 2,315 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,756 B (1.7 KiB) (0.04%) | 1 |
| **Unknown** | 2,504,771 B (2.39 MiB) (59.72%) | 1,891 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 4,207 |
| **Coverage %** | **40.28%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,432 / 4,207 (57.81%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (807 · 892,877 B (872.0 KiB)) · `compress.bios-huffman` (113 · 734,628 B (717.4 KiB)) · `gfx.gba-palette` (1,393 · 58,976 B (57.6 KiB)) · `audio.m4a-song-table` (1 · 1,104 B (1.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0025536C` | 441,572 B (431.2 KiB) | `7.256` bits/B | 0 |
| `0x00001610` | 193,936 B (189.4 KiB) | `6.344` bits/B | 1 |
| `0x00042DDC` | 193,252 B (188.7 KiB) | `6.688` bits/B | 0 |
| `0x0020ED64` | 138,916 B (135.7 KiB) | `7.748` bits/B | 0 |
| `0x000B11EC` | 80,412 B (78.5 KiB) | `6.261` bits/B | 0 |

- **Download Asset Map:** [`AZTJ-r0-4cb55fff4e7daecb.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AZTJ-r0-4cb55fff4e7daecb.asset-map.json.gz) (251,273 B (245.4 KiB))

```sh
gzip -dk AZTJ-r0-4cb55fff4e7daecb.asset-map.json.gz && gbakit map verify rom.gba AZTJ-r0-4cb55fff4e7daecb.asset-map.json
gbakit assets export rom.gba --asset-map AZTJ-r0-4cb55fff4e7daecb.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`2` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `26` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `12` · RLE `0x14/15`: `22`
- **Scene & Packaging Footprint:** `63` ROM pointer tables (`≥32` entries, `7` `≥200`) · `0` relative `u32` TOCs · `128` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0caea8`, `0x0caf24`, `0x0caf4c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0cb254`, `0x0d80c4`, `0x0da1f0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x07b1a8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x1d268c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1f64ee`, `0x215238`, `0x25c878`, `0x289036` · ARM SWI 0x25 (`0xEF000025`): `0x13bf80`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

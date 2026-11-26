# Mario Kart Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMKJ-r0-8c06dc43c6f918a0.html)**

- **Full Release Title:** Mario Kart Advance (Japan) (3DS Virtual Console)
- **Game Code / Family:** `AMKJ` / `AMK`
- **Release Key:** `AMKJ-r0-8c06dc43c6f918a0`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `Flash 512K`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AMKE` (`AMKE-r0-aadc8b9f3c947ff6`, header family `AMK`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 861,710 B (841.5 KiB) (20.54%) | 905 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 3,332,594 B (3.18 MiB) (79.46%) | 725 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,630 |
| **Coverage %** | **20.54%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 992 / 1,630 (60.86%) | — |

- **Top Identified Formats:** `rom.multiboot` (2 · 491,520 B (480.0 KiB)) · `compress.bios-lz77` (445 · 333,462 B (325.6 KiB)) · `gfx.gba-palette` (456 · 33,312 B (32.5 KiB)) · `audio.m4a-song-table` (1 · 3,224 B (3.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00380000` | 524,288 B (512.0 KiB) | `2.214` bits/B | 0 |
| `0x00273C48` | 389,312 B (380.2 KiB) | `6.348` bits/B | 0 |
| `0x001E6048` | 386,024 B (377.0 KiB) | `2.160` bits/B | 0 |
| `0x00103130` | 231,400 B (226.0 KiB) | `6.557` bits/B | 8 |
| `0x00142BA0` | 204,244 B (199.5 KiB) | `6.739` bits/B | 0 |

- **Download Asset Map:** [`AMKE-r0-aadc8b9f3c947ff6.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AMKE-r0-aadc8b9f3c947ff6.asset-map.json.gz) (96,333 B (94.1 KiB))

```sh
gzip -dk AMKE-r0-aadc8b9f3c947ff6.asset-map.json.gz && gbakit map verify rom.gba AMKE-r0-aadc8b9f3c947ff6.asset-map.json
gbakit assets export rom.gba --asset-map AMKE-r0-aadc8b9f3c947ff6.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`5` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `23` · Huffman `0x13`: `8` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `41` ROM pointer tables (`≥32` entries, `0` `≥200`) · `10` relative `u32` TOCs · `121` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00fe50`, `0x0111b0`, `0x011230` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0112ac`, `0x011310`, `0x011380`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x071b86`, `0x0d0862`, `0x1394b4`, `0x173dfc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

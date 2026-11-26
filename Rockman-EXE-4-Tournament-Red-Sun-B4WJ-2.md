# Rockman EXE 4 - Tournament Red Sun

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B4WJ-r1-d02a3cb338e08c7e.html)**

- **Full Release Title:** Rockman EXE 4 - Tournament Red Sun (Japan) (Rev 1) (Virtual Console)
- **Game Code / Family:** `B4WJ` / `B4W`
- **Release Key:** `B4WJ-r1-d02a3cb338e08c7e`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `B4WE` (`B4WE-r0-b04adfca9cae47fc`, header family `B4W`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 828,991 B (809.6 KiB) (9.88%) | 2,329 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 35,940 B (35.1 KiB) (0.43%) | 1 |
| **Unknown** | 7,523,677 B (7.18 MiB) (89.69%) | 2,042 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,372 |
| **Coverage %** | **10.31%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,412 / 4,372 (55.17%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (453 · 532,524 B (520.0 KiB)) · `gfx.gba-palette` (1,873 · 256,256 B (250.2 KiB)) · `compress.bios-rle` (1 · 36,363 B (35.5 KiB)) · `audio.m4a-song-table` (1 · 3,656 B (3.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0016276C` | 187,028 B (182.6 KiB) | `7.402` bits/B | 0 |
| `0x001DB238` | 179,812 B (175.6 KiB) | `7.483` bits/B | 0 |
| `0x00113A90` | 169,748 B (165.8 KiB) | `7.471` bits/B | 0 |
| `0x00323A48` | 157,572 B (153.9 KiB) | `7.039` bits/B | 0 |
| `0x00639520` | 135,904 B (132.7 KiB) | `5.966` bits/B | 0 |

- **Download Asset Map:** [`B4WE-r0-b04adfca9cae47fc.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B4WE-r0-b04adfca9cae47fc.asset-map.json.gz) (262,272 B (256.1 KiB))

```sh
gzip -dk B4WE-r0-b04adfca9cae47fc.asset-map.json.gz && gbakit map verify rom.gba B4WE-r0-b04adfca9cae47fc.asset-map.json
gbakit assets export rom.gba --asset-map B4WE-r0-b04adfca9cae47fc.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x26) (`8` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `15` · RLE `0x14/15`: `21`
- **Scene & Packaging Footprint:** `61` ROM pointer tables (`≥32` entries, `4` `≥200`) · `21` relative `u32` TOCs · `239` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Link**, **Battle Chip Gate**
- **e-Reader Link:** Game-side e-Reader Link / Card-e compatible title
- **Battle Chip Gate:** Capcom Battle / Progress / Beast Chip Gate link-port toy adapter
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x110af4`, `0x110bb4`, `0x110d3c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x110bc0`, `0x1111c8`, `0x1112bc`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0b1870`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x5d8fc8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0981d2`, `0x1b1b46`, `0x1be4ba`, `0x1c2d2e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

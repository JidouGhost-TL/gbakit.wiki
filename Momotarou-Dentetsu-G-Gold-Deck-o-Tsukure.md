# Momotarou Dentetsu G - Gold Deck o Tsukure!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BM2J-r0-f5853a1d314d9f53.html)**

- **Full Release Title:** Momotarou Dentetsu G - Gold Deck o Tsukure! (Japan)
- **Game Code / Family:** `BM2J` / `BM2`
- **Release Key:** `BM2J-r0-f5853a1d314d9f53`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BM2J-r0-f5853a1d314d9f53-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 155,104 B (151.5 KiB) (0.92%) | 959 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,048 B (2.0 KiB) (0.01%) | 1 |
| **Unknown** | 16,620,064 B (15.85 MiB) (99.06%) | 937 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 1,897 |
| **Coverage %** | **0.94%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 987 / 1,897 (52.03%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (957 · 149,184 B (145.7 KiB)) · `audio.m4a-song-table` (1 · 5,728 B (5.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00E46B14` | 1,805,548 B (1.72 MiB) | `0.115` bits/B | 2 |
| `0x002C3AF8` | 902,924 B (881.8 KiB) | `7.429` bits/B | 0 |
| `0x008B22B4` | 601,384 B (587.3 KiB) | `3.877` bits/B | 0 |
| `0x0094567C` | 596,136 B (582.2 KiB) | `2.167` bits/B | 0 |
| `0x00D91DF4` | 406,692 B (397.2 KiB) | `4.620` bits/B | 0 |

- **Download Asset Map:** [`BM2J-r0-f5853a1d314d9f53.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BM2J-r0-f5853a1d314d9f53.asset-map.json.gz) (121,054 B (118.2 KiB))

```sh
gzip -dk BM2J-r0-f5853a1d314d9f53.asset-map.json.gz && gbakit map verify rom.gba BM2J-r0-f5853a1d314d9f53.asset-map.json
gbakit assets export rom.gba --asset-map BM2J-r0-f5853a1d314d9f53.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`71` ASCII strings · `16` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `13` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `4` `≥200`) · `9` relative `u32` TOCs · `616` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1026)**
- **Wireless Adapter (RFU_V1026):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1026` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0d0f94`, `0x0d4d08`, `0x0d4e1c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0d4ff0`, `0x0e50b0`, `0x0e5174`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x070bf0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x070d2c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x3a4290`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x3a429c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1374b0`, `0x15469e`, `0x17ad1e`, `0x17b0e8` · SDK signatures: `MBOOT` at `0x3a4294`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

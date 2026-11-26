# Crushed Baseball

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BCBE-r0-57f111358648bfda.html)**

- **Full Release Title:** Crushed Baseball (USA)
- **Game Code / Family:** `BCBE` / `BCB`
- **Release Key:** `BCBE-r0-57f111358648bfda`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BCBE-r0-57f111358648bfda-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `3` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,272,787 B (1.21 MiB) (30.35%) | 917 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 349,245 B (341.1 KiB) (8.33%) | 1 |
| **Unknown** | 2,572,272 B (2.45 MiB) (61.33%) | 853 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,771 |
| **Coverage %** | **38.67%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 949 / 1,771 (53.59%) | — |

- **Top Identified Formats:** `audio.konami-sample` (195 · 1,223,952 B (1.17 MiB)) · `gfx.gba-palette` (720 · 48,480 B (47.3 KiB)) · `gba.rom-header` (1 · 192 B) · `compress.bios-rle` (1 · 163 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00071D14` | 175,644 B (171.5 KiB) | `6.436` bits/B | 0 |
| `0x00105C54` | 87,872 B (85.8 KiB) | `7.566` bits/B | 1 |
| `0x000C7D88` | 82,280 B (80.4 KiB) | `7.270` bits/B | 1 |
| `0x0003D980` | 69,756 B (68.1 KiB) | `6.795` bits/B | 0 |
| `0x000A3408` | 67,384 B (65.8 KiB) | `7.559` bits/B | 0 |

- **Download Asset Map:** [`BCBE-r0-57f111358648bfda.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BCBE-r0-57f111358648bfda.asset-map.json.gz) (109,389 B (106.8 KiB))

```sh
gzip -dk BCBE-r0-57f111358648bfda.asset-map.json.gz && gbakit map verify rom.gba BCBE-r0-57f111358648bfda.asset-map.json
gbakit assets export rom.gba --asset-map BCBE-r0-57f111358648bfda.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `29` · Huffman `0x13`: `15` · RLE `0x14/15`: `19`
- **Scene & Packaging Footprint:** `40` ROM pointer tables (`≥32` entries, `3` `≥200`) · `9` relative `u32` TOCs · `169` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1014)**
- **Wireless Adapter (RFU_V1014):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1014` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03f72c`, `0x03f7d0`, `0x03f84c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03fbfc`, `0x03fcec`, `0x03fd80`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x00c410`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x00c4d0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x00c40c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x00c4d4`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x00c688`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x00c714`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x00c408`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x00c54c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x054430`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x05443c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0871cc`, `0x094084`, `0x189a0e`, `0x1b4572` · SDK signatures: `MBOOT` at `0x054434`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

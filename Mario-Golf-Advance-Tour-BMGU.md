# Mario Golf - Advance Tour

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMGU-r0-95549077594083a8.html)** · **[Save Format Map](Mario-Golf-Advance-Tour-BMGU-Save-map)**

- **Full Release Title:** Mario Golf - Advance Tour (Australia)
- **Game Code / Family:** `BMGU` / `BMG`
- **Release Key:** `BMGU-r0-95549077594083a8`
- **Engine / SDK Community:** `comm-046`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mario Golf - Advance Tour Save Map](Mario-Golf-Advance-Tour-BMGU-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/mario-golf-advance-tour-bmgu/mario-golf-advance-tour-bmgu.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mario-golf-advance-tour-bmgu/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `14` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BMGE` (`BMGE-r0-f58b827e5b1d2ccb`, header family `BMG`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 145,965 B (142.5 KiB) (0.87%) | 1,434 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 680,492 B (664.5 KiB) (4.06%) | 1 |
| **Unknown** | 15,950,759 B (15.21 MiB) (95.07%) | 1,380 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,815 |
| **Coverage %** | **4.93%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,465 / 2,815 (52.04%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,431 · 120,672 B (117.8 KiB)) · `compress.bios-rle` (1 · 18,701 B (18.3 KiB)) · `audio.m4a-song-table` (1 · 6,400 B (6.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00932E24` | 727,700 B (710.6 KiB) | `7.571` bits/B | 0 |
| `0x00A2A0D0` | 616,556 B (602.1 KiB) | `7.828` bits/B | 0 |
| `0x00C4E644` | 504,376 B (492.6 KiB) | `7.714` bits/B | 1 |
| `0x0035DE8C` | 397,756 B (388.4 KiB) | `5.321` bits/B | 0 |
| `0x0058666C` | 377,136 B (368.3 KiB) | `6.640` bits/B | 0 |

- **Download Asset Map:** [`BMGE-r0-f58b827e5b1d2ccb.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BMGE-r0-f58b827e5b1d2ccb.asset-map.json.gz) (175,230 B (171.1 KiB))

```sh
gzip -dk BMGE-r0-f58b827e5b1d2ccb.asset-map.json.gz && gbakit map verify rom.gba BMGE-r0-f58b827e5b1d2ccb.asset-map.json
gbakit assets export rom.gba --asset-map BMGE-r0-f58b827e5b1d2ccb.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`18` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `4` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `45` ROM pointer tables (`≥32` entries, `5` `≥200`) · `160` relative `u32` TOCs · `94` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**, **Wireless Adapter (RFU_V1021)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x0234e4`
- **Wireless Adapter (RFU_V1021):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1021` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01839c`, `0x018494`, `0x018584` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x018fb4`, `0x019620`, `0x01edf8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0179d8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x017928`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0179e0`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x017780`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0177e0`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x017784`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0179dc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x027ff4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x028000`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07d428`, `0x09b0e6`, `0x1494cc`, `0x14a598` · SDK signatures: `MBOOT` at `0x027ff8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

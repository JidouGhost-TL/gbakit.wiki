# Mario & Luigi - Superstar Saga

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B88E-r0-479c3eafa77a16e3.html)**

- **Full Release Title:** Mario & Luigi - Superstar Saga (USA) (Demo) (Kiosk)
- **Game Code / Family:** `B88E` / `B88`
- **Release Key:** `B88E-r0-479c3eafa77a16e3`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 106,624 B (104.1 KiB) (1.27%) | 1,107 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 932,156 B (910.3 KiB) (11.11%) | 1 |
| **Unknown** | 7,349,828 B (7.01 MiB) (87.62%) | 1,006 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,114 |
| **Coverage %** | **12.38%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,158 / 2,114 (54.78%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,106 · 106,432 B (103.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001DCAD0` | 5,503,988 B (5.25 MiB) | `6.844` bits/B | 2 |
| `0x00085220` | 312,788 B (305.5 KiB) | `6.484` bits/B | 0 |
| `0x00125D10` | 244,736 B (239.0 KiB) | `6.558` bits/B | 0 |
| `0x00050724` | 103,752 B (101.3 KiB) | `6.506` bits/B | 0 |
| `0x00188FA0` | 97,604 B (95.3 KiB) | `5.472` bits/B | 0 |

- **Download Asset Map:** [`B88E-r0-479c3eafa77a16e3.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B88E-r0-479c3eafa77a16e3.asset-map.json.gz) (119,148 B (116.4 KiB))

```sh
gzip -dk B88E-r0-479c3eafa77a16e3.asset-map.json.gz && gbakit map verify rom.gba B88E-r0-479c3eafa77a16e3.asset-map.json
gbakit assets export rom.gba --asset-map B88E-r0-479c3eafa77a16e3.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`12,570` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `57` ROM pointer tables (`≥32` entries, `19` `≥200`) · `30` relative `u32` TOCs · `295` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x1ab914` · `0x1aba7c`

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x005408` · official 18 KB GBP logo @ `0x1a6ac4`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0049f4`, `0x004adc`, `0x004b2c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x005360`, `0x0053d4`, `0x005448`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x10ea70`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x10ef08`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

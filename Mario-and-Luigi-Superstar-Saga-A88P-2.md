# Mario & Luigi - Superstar Saga

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A88P-r0-017565a819014087.html)**

- **Full Release Title:** Mario & Luigi - Superstar Saga (Europe) (En,Fr,De,Es,It) (Virtual Console)
- **Game Code / Family:** `A88P` / `A88`
- **Release Key:** `A88P-r0-017565a819014087`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/A88P-r0-017565a819014087-boot.png) ![Loaded](screenshots/A88P-r0-017565a819014087-loaded.png)

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `A88E` (`A88E-r0-af9066e7eacdab91`, header family `A88`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 134,680 B (131.5 KiB) (0.80%) | 1,192 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 133,316 B (130.2 KiB) (0.79%) | 1 |
| **Unknown** | 16,509,220 B (15.74 MiB) (98.40%) | 1,075 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,268 |
| **Coverage %** | **1.60%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,258 / 2,268 (55.47%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,189 · 111,008 B (108.4 KiB)) · `rom.multiboot` (1 · 20,896 B (20.4 KiB)) · `audio.m4a-song-table` (1 · 2,584 B (2.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0021B010` | 13,977,016 B (13.33 MiB) | `5.845` bits/B | 0 |
| `0x00F74768` | 267,836 B (261.6 KiB) | `6.806` bits/B | 4 |
| `0x00FB67BC` | 167,808 B (163.9 KiB) | `7.014` bits/B | 8 |
| `0x0017131C` | 160,232 B (156.5 KiB) | `6.424` bits/B | 0 |
| `0x000BD4A0` | 87,808 B (85.8 KiB) | `6.335` bits/B | 0 |

- **Download Asset Map:** [`A88E-r0-af9066e7eacdab91.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A88E-r0-af9066e7eacdab91.asset-map.json.gz) (129,186 B (126.2 KiB))

```sh
gzip -dk A88E-r0-af9066e7eacdab91.asset-map.json.gz && gbakit map verify rom.gba A88E-r0-af9066e7eacdab91.asset-map.json
gbakit assets export rom.gba --asset-map A88E-r0-af9066e7eacdab91.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`21,988` ASCII strings · `7` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `66` ROM pointer tables (`≥32` entries, `25` `≥200`) · `84` relative `u32` TOCs · `241` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x1e263c` · `0x1e27bc`

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x01a848` · official 18 KB GBP logo @ `0x1de8c4`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x019e34`, `0x019f1c`, `0x019f6c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01a7a0`, `0x01a814`, `0x01a888`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x124c74`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x12510c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x34c7cc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x66e4a4`, `0xf6f326`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

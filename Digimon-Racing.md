# Digimon Racing

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BDGE-r0-f955ffeb7bed54f7.html)** · **[Save Format Map](Digimon-Racing-Save-map)**

- **Full Release Title:** Digimon Racing (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `BDGE` / `BDG`
- **Release Key:** `BDGE-r0-f955ffeb7bed54f7`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BDGE-r0-f955ffeb7bed54f7-boot.png) ![Loaded](screenshots/BDGE-r0-f955ffeb7bed54f7-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Digimon Racing Save Map](Digimon-Racing-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/digimon-racing/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `401` · RLE (`0x30`): `389` · Compressed Pointer Tables: `8` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,703,867 B (2.58 MiB) (32.23%) | 1,791 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 44,279 B (43.2 KiB) (0.53%) | 1 |
| **Unknown** | 5,640,462 B (5.38 MiB) (67.24%) | 1,755 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,547 |
| **Coverage %** | **32.76%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,948 / 3,547 (54.92%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (396 · 2,493,262 B (2.38 MiB)) · `gfx.gba-palette` (1,346 · 88,672 B (86.6 KiB)) · `compress.bios-rle` (2 · 62,279 B (60.8 KiB)) · `compress.bios-lz77` (46 · 59,462 B (58.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00239920` | 521,452 B (509.2 KiB) | `6.174` bits/B | 0 |
| `0x001C4F25` | 440,059 B (429.7 KiB) | `6.032` bits/B | 0 |
| `0x001645A4` | 341,608 B (333.6 KiB) | `6.086` bits/B | 0 |
| `0x00115570` | 286,476 B (279.8 KiB) | `6.187` bits/B | 0 |
| `0x002BB10D` | 87,207 B (85.2 KiB) | `6.315` bits/B | 0 |

- **Download Asset Map:** [`BDGE-r0-f955ffeb7bed54f7.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BDGE-r0-f955ffeb7bed54f7.asset-map.json.gz) (211,623 B (206.7 KiB))

```sh
gzip -dk BDGE-r0-f955ffeb7bed54f7.asset-map.json.gz && gbakit map verify rom.gba BDGE-r0-f955ffeb7bed54f7.asset-map.json
gbakit assets export rom.gba --asset-map BDGE-r0-f955ffeb7bed54f7.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`27` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `81` · Huffman `0x13`: `67` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `20` ROM pointer tables (`≥32` entries, `3` `≥200`) · `39` relative `u32` TOCs · `117` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1014)**
- **Wireless Adapter (RFU_V1014):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1014` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x011d1c`, `0x011ec8`, `0x011f84` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0123b0`, `0x012494`, `0x012510`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x008180`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0085bc`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x008184`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x00862c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x008228`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x008258`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x008188`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0081d4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x7d61d4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x7d61e0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0d2f5a`, `0x0de486`, `0x2bcd0e`, `0x2d6234` · SDK signatures: `MBOOT` at `0x7d61d8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

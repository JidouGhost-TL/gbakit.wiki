# Hamtaro - Ham-Ham Games

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B85A-r0-2b20acddd425242b.html)** · **[Save Format Map](Hamtaro-Ham-Ham-Games-B85A-Save-map)**

- **Full Release Title:** Hamtaro - Ham-Ham Games (Japan, USA) (En,Ja)
- **Game Code / Family:** `B85A` / `B85`
- **Release Key:** `B85A-r0-2b20acddd425242b`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/B85A-r0-2b20acddd425242b-boot.png) ![Loaded](screenshots/B85A-r0-2b20acddd425242b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hamtaro - Ham-Ham Games Save Map](Hamtaro-Ham-Ham-Games-B85A-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/hamtaro-ham-ham-games-b85a/hamtaro-ham-ham-games-b85a.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hamtaro-ham-ham-games-b85a/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `15` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `B85P` (`B85P-r0-d5fb1e05c2661fa2`, header family `B85`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 81,909 B (80.0 KiB) (0.49%) | 470 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 131,072 B (128.0 KiB) (0.78%) | 1 |
| **Unknown** | 16,564,235 B (15.80 MiB) (98.73%) | 410 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 881 |
| **Coverage %** | **1.27%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 493 / 881 (55.96%) | — |

- **Top Identified Formats:** `compress.bios-rle` (1 · 50,901 B (49.7 KiB)) · `gfx.gba-palette` (468 · 30,816 B (30.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000E3264` | 2,526,620 B (2.41 MiB) | `6.685` bits/B | 0 |
| `0x00E408FC` | 1,341,188 B (1.28 MiB) | `5.398` bits/B | 0 |
| `0x004A1A48` | 681,528 B (665.6 KiB) | `4.741` bits/B | 0 |
| `0x00AB0020` | 589,792 B (576.0 KiB) | `1.680` bits/B | 0 |
| `0x00380664` | 522,272 B (510.0 KiB) | `4.874` bits/B | 0 |

- **Download Asset Map:** [`B85P-r0-d5fb1e05c2661fa2.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B85P-r0-d5fb1e05c2661fa2.asset-map.json.gz) (57,893 B (56.5 KiB))

```sh
gzip -dk B85P-r0-d5fb1e05c2661fa2.asset-map.json.gz && gbakit map verify rom.gba B85P-r0-d5fb1e05c2661fa2.asset-map.json
gbakit assets export rom.gba --asset-map B85P-r0-d5fb1e05c2661fa2.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`15,874` ASCII strings · `85` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `62` ROM pointer tables (`≥32` entries, `15` `≥200`) · `186` relative `u32` TOCs · `494` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**, **Wireless Adapter (RFU_V1024)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x0d49dc`
- **Wireless Adapter (RFU_V1024):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1024` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x065180`, `0x065348`, `0x065414` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x090f44`, `0x091008`, `0x094ac0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0cbe30`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0xdbe778`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x0deaa8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x0deab4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x0deac0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x9474ae`, `0x947b8a`, `0x947e28`, `0x94edf0` · SDK signatures: `MBOOT` at `0x0deab8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

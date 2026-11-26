# Rayman 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AYZE-r0-3a9e63aef6ec813f.html)** · **[Save Format Map](Rayman-3-Save-map)**

- **Full Release Title:** Rayman 3 (USA) (En,Fr,Es)
- **Game Code / Family:** `AYZE` / `AYZ`
- **Release Key:** `AYZE-r0-3a9e63aef6ec813f`
- **Engine / SDK Community:** `comm-019`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Rayman 3 Save Map](Rayman-3-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/rayman-3/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `319` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 669,431 B (653.7 KiB) (7.98%) | 1,540 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 10,300 B (10.1 KiB) (0.12%) | 1 |
| **Unknown** | 7,708,877 B (7.35 MiB) (91.90%) | 1,324 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,865 |
| **Coverage %** | **8.10%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,721 / 2,865 (60.07%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (21 · 569,703 B (556.4 KiB)) · `gfx.gba-palette` (1,516 · 86,432 B (84.4 KiB)) · `rom.multiboot` (1 · 8,152 B (8.0 KiB)) · `audio.m4a-song-table` (1 · 4,952 B (4.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0067CCEC` | 742,164 B (724.8 KiB) | `6.277` bits/B | 0 |
| `0x005D1350` | 584,880 B (571.2 KiB) | `6.675` bits/B | 0 |
| `0x004C2020` | 504,980 B (493.1 KiB) | `6.852` bits/B | 0 |
| `0x0011092C` | 461,264 B (450.5 KiB) | `6.482` bits/B | 0 |
| `0x003C0314` | 425,588 B (415.6 KiB) | `6.997` bits/B | 0 |

- **Download Asset Map:** [`AYZE-r0-3a9e63aef6ec813f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AYZE-r0-3a9e63aef6ec813f.asset-map.json.gz) (176,719 B (172.6 KiB))

```sh
gzip -dk AYZE-r0-3a9e63aef6ec813f.asset-map.json.gz && gbakit map verify rom.gba AYZE-r0-3a9e63aef6ec813f.asset-map.json
gbakit assets export rom.gba --asset-map AYZE-r0-3a9e63aef6ec813f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`12,867` ASCII strings · `1` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `23` ROM pointer tables (`≥32` entries, `2` `≥200`) · `52` relative `u32` TOCs · `176` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x009b38`, `0x0966e4`, `0x09693c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x096a2c`, `0x096cd4`, `0x096d38`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0ae594`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0ae618`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0ae610`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0ae66c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0ae590`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0ae614`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0ae58c`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0ae61c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b2f92`, `0x12f548`, `0x149338`, `0x14a8a8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Harry Potter - Quidditch World Cup

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BHPJ-r0-3cc8a9c75fe56c00.html)** · **[Save Format Map](Harry-Potter-Quidditch-World-Cup-Save-map)**

- **Full Release Title:** Harry Potter - Quidditch World Cup (Japan)
- **Game Code / Family:** `BHPJ` / `BHP`
- **Release Key:** `BHPJ-r0-3cc8a9c75fe56c00`
- **Engine / SDK Community:** `comm-007`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BHPJ-r0-3cc8a9c75fe56c00-boot.png) ![Loaded](screenshots/BHPJ-r0-3cc8a9c75fe56c00-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Harry Potter - Quidditch World Cup Save Map](Harry-Potter-Quidditch-World-Cup-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/harry-potter-quidditch-world-cup/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BHPE` (`BHPE-r0-6bfe1697ddf12438`, header family `BHP`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,353,645 B (1.29 MiB) (16.14%) | 271 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 7,034,963 B (6.71 MiB) (83.86%) | 183 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 454 |
| **Coverage %** | **16.14%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 275 / 454 (60.57%) | — |

- **Top Identified Formats:** `audio.gax-sample` (85 · 1,340,085 B (1.28 MiB)) · `gfx.gba-palette` (184 · 13,088 B (12.8 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00277890` | 1,379,952 B (1.32 MiB) | `6.335` bits/B | 0 |
| `0x00118720` | 497,404 B (485.7 KiB) | `7.880` bits/B | 0 |
| `0x00051050` | 454,576 B (443.9 KiB) | `7.843` bits/B | 0 |
| `0x003C8720` | 445,920 B (435.5 KiB) | `6.165` bits/B | 0 |
| `0x004F6428` | 380,684 B (371.8 KiB) | `6.003` bits/B | 0 |

- **Download Asset Map:** [`BHPE-r0-6bfe1697ddf12438.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BHPE-r0-6bfe1697ddf12438.asset-map.json.gz) (25,663 B (25.1 KiB))

```sh
gzip -dk BHPE-r0-6bfe1697ddf12438.asset-map.json.gz && gbakit map verify rom.gba BHPE-r0-6bfe1697ddf12438.asset-map.json
gbakit assets export rom.gba --asset-map BHPE-r0-6bfe1697ddf12438.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`10,508` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `25` · Huffman `0x13`: `10` · RLE `0x14/15`: `19`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `0` `≥200`) · `157` relative `u32` TOCs · `242` OAM metasprite hits · FourCC archives: `GAX2`, `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x5e48e4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x5e4930`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x5e48e8`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x5e44c8`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x5e4588`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x5e4560`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x5e48ec`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x5e082c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x03b92a`, `0x0cb36e`, `0x0eb4b0`, `0x14aba0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

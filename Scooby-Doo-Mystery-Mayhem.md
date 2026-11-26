# Scooby-Doo! - Mystery Mayhem

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMME-r0-feb46a26569f4fbb.html)** · **[Save Format Map](Scooby-Doo-Mystery-Mayhem-Save-map)**

- **Full Release Title:** Scooby-Doo! - Mystery Mayhem (USA) (En,Fr)
- **Game Code / Family:** `BMME` / `BMM`
- **Release Key:** `BMME-r0-feb46a26569f4fbb`
- **Engine / SDK Community:** `comm-015`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Scooby-Doo! - Mystery Mayhem Save Map](Scooby-Doo-Mystery-Mayhem-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/scooby-doo-mystery-mayhem/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 791,197 B (772.7 KiB) (18.86%) | 728 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 20,436 B (20.0 KiB) (0.49%) | 1 |
| **Unknown** | 3,382,671 B (3.23 MiB) (80.65%) | 447 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,176 |
| **Coverage %** | **19.35%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 863 / 1,176 (73.38%) | — |

- **Top Identified Formats:** `audio.gax-sample` (111 · 752,325 B (734.7 KiB)) · `gfx.gba-palette` (615 · 38,400 B (37.5 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002D046C` | 654,236 B (638.9 KiB) | `5.651` bits/B | 0 |
| `0x00370028` | 553,960 B (541.0 KiB) | `6.165` bits/B | 0 |
| `0x00118200` | 526,696 B (514.4 KiB) | `7.307` bits/B | 0 |
| `0x00198B88` | 195,840 B (191.2 KiB) | `4.875` bits/B | 0 |
| `0x002813CC` | 188,160 B (183.8 KiB) | `4.682` bits/B | 0 |

- **Download Asset Map:** [`BMME-r0-feb46a26569f4fbb.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BMME-r0-feb46a26569f4fbb.asset-map.json.gz) (65,469 B (63.9 KiB))

```sh
gzip -dk BMME-r0-feb46a26569f4fbb.asset-map.json.gz && gbakit map verify rom.gba BMME-r0-feb46a26569f4fbb.asset-map.json
gbakit assets export rom.gba --asset-map BMME-r0-feb46a26569f4fbb.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`34` ASCII strings · `15` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `27` · Huffman `0x13`: `12` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `30` ROM pointer tables (`≥32` entries, `4` `≥200`) · `92` relative `u32` TOCs · `396` OAM metasprite hits · FourCC archives: `GAX2`, `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x002488`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x003228`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0031f0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x3f804c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x3f8050`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x00248c`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x3f8040`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x131b2c`, `0x134dd8`, `0x3ab978`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

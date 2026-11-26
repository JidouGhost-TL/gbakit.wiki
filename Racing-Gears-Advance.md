# Racing Gears Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BRAP-r0-af12ef0d39364078.html)** · **[Save Format Map](Racing-Gears-Advance-Save-map)**

- **Full Release Title:** Racing Gears Advance (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BRAP` / `BRA`
- **Release Key:** `BRAP-r0-af12ef0d39364078`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BRAP-r0-af12ef0d39364078-boot.png) ![Loaded](screenshots/BRAP-r0-af12ef0d39364078-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Racing Gears Advance Save Map](Racing-Gears-Advance-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/racing-gears-advance/racing-gears-advance.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/racing-gears-advance/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `7` · **Caller Chains:** `5` · **Python-Verified Checksums:** `2`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BRAE` (`BRAE-r0-2f300e80a3974937`, header family `BRA`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,656,680 B (3.49 MiB) (43.59%) | 1,317 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 312,956 B (305.6 KiB) (3.73%) | 1 |
| **Unknown** | 4,418,972 B (4.21 MiB) (52.68%) | 1,253 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,571 |
| **Coverage %** | **47.32%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,080 / 2,571 (42.01%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (109 · 1,918,568 B (1.83 MiB)) · `audio.konami-sample` (248 · 1,474,432 B (1.41 MiB)) · `gfx.gba-palette` (959 · 263,488 B (257.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00475DA8` | 207,616 B (202.8 KiB) | `5.170` bits/B | 0 |
| `0x003E0580` | 132,224 B (129.1 KiB) | `6.456` bits/B | 0 |
| `0x00398834` | 97,164 B (94.9 KiB) | `5.267` bits/B | 0 |
| `0x001F172C` | 90,324 B (88.2 KiB) | `5.403` bits/B | 0 |
| `0x00384114` | 83,712 B (81.8 KiB) | `6.014` bits/B | 0 |

- **Download Asset Map:** [`BRAE-r0-2f300e80a3974937.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BRAE-r0-2f300e80a3974937.asset-map.json.gz) (144,918 B (141.5 KiB))

```sh
gzip -dk BRAE-r0-2f300e80a3974937.asset-map.json.gz && gbakit map verify rom.gba BRAE-r0-2f300e80a3974937.asset-map.json
gbakit assets export rom.gba --asset-map BRAE-r0-2f300e80a3974937.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`8` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `28` ROM pointer tables (`≥32` entries, `1` `≥200`) · `14` relative `u32` TOCs · `268` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x006dd0`, `0x007668` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x124cc8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x1248a0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x16621c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x22df36`, `0x24889a`, `0x26df3a`, `0x2841a6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

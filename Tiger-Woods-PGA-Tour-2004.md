# Tiger Woods PGA Tour 2004

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BTWE-r0-1fd3e381d002f0c2.html)** · **[Save Format Map](Tiger-Woods-PGA-Tour-2004-Save-map)**

- **Full Release Title:** Tiger Woods PGA Tour 2004 (USA, Europe)
- **Game Code / Family:** `BTWE` / `BTW`
- **Release Key:** `BTWE-r0-1fd3e381d002f0c2`
- **Engine / SDK Community:** `comm-029`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BTWE-r0-1fd3e381d002f0c2-boot.png) ![Loaded](screenshots/BTWE-r0-1fd3e381d002f0c2-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tiger Woods PGA Tour 2004 Save Map](Tiger-Woods-PGA-Tour-2004-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tiger-woods-pga-tour-2004/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `3010` · RLE (`0x30`): `871` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 154,736 B (151.1 KiB) (0.92%) | 1,219 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 688,872 B (672.7 KiB) (4.11%) | 1 |
| **Unknown** | 15,933,608 B (15.20 MiB) (94.97%) | 1,165 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,385 |
| **Coverage %** | **5.03%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,430 / 2,385 (59.96%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,208 · 110,656 B (108.1 KiB)) · `compress.bios-huffman` (1 · 40,378 B (39.4 KiB)) · `compress.bios-lz77` (3 · 1,848 B (1.8 KiB)) · `compress.bios-rle` (5 · 1,334 B (1.3 KiB)) · `audio.m4a-song-table` (1 · 328 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00025408` | 181,756 B (177.5 KiB) | `7.004` bits/B | 0 |
| `0x007BE714` | 171,164 B (167.2 KiB) | `7.750` bits/B | 0 |
| `0x00D47E78` | 158,252 B (154.5 KiB) | `7.688` bits/B | 0 |
| `0x000D49AC` | 142,644 B (139.3 KiB) | `5.486` bits/B | 0 |
| `0x00537D0C` | 131,396 B (128.3 KiB) | `7.937` bits/B | 0 |

- **Download Asset Map:** [`BTWE-r0-1fd3e381d002f0c2.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BTWE-r0-1fd3e381d002f0c2.asset-map.json.gz) (151,402 B (147.9 KiB))

```sh
gzip -dk BTWE-r0-1fd3e381d002f0c2.asset-map.json.gz && gbakit map verify rom.gba BTWE-r0-1fd3e381d002f0c2.asset-map.json
gbakit assets export rom.gba --asset-map BTWE-r0-1fd3e381d002f0c2.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`259` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `30` · Huffman `0x13`: `4` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `69` ROM pointer tables (`≥32` entries, `4` `≥200`) · `1` relative `u32` TOCs · `119` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003194`, `0x0031e4`, `0x00354c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x004fc0`, `0x005120`, `0x1857ec`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x025218`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x02528c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x025178`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x025220`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x025054`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x025158`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x025050`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x025180`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2209c4`, `0x42146c`, `0x488f7a`, `0x48ba04` · ARM SWI 0x25 (`0xEF000025`): `0x1e8714`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

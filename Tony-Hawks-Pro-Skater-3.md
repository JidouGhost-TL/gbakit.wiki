# Tony Hawk's Pro Skater 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AT3F-r0-6e6ba7257df4ba98.html)** · **[Save Format Map](Tony-Hawks-Pro-Skater-3-Save-map)**

- **Full Release Title:** Tony Hawk's Pro Skater 3 (France)
- **Game Code / Family:** `AT3F` / `AT3`
- **Release Key:** `AT3F-r0-6e6ba7257df4ba98`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AT3F-r0-6e6ba7257df4ba98-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tony Hawk's Pro Skater 3 Save Map](Tony-Hawks-Pro-Skater-3-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/tony-hawks-pro-skater-3/tony-hawks-pro-skater-3.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tony-hawks-pro-skater-3/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `7` · **Caller Chains:** `6` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AT3E` (`AT3E-r0-59ed9dc1ff97f5a9`, header family `AT3`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 796,065 B (777.4 KiB) (9.49%) | 1,343 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,752 B (3.7 KiB) (0.04%) | 1 |
| **Unknown** | 7,588,791 B (7.24 MiB) (90.47%) | 867 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,211 |
| **Coverage %** | **9.53%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,504 / 2,211 (68.02%) | — |

- **Top Identified Formats:** `audio.gax-sample` (100 · 651,009 B (635.8 KiB)) · `gfx.gba-palette` (1,242 · 144,864 B (141.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00130484` | 5,905,096 B (5.63 MiB) | `7.412` bits/B | 0 |
| `0x00773C4D` | 570,635 B (557.3 KiB) | `6.218` bits/B | 0 |
| `0x0010C500` | 72,536 B (70.8 KiB) | `4.221` bits/B | 0 |
| `0x000D4210` | 64,252 B (62.7 KiB) | `4.367` bits/B | 0 |
| `0x000F0804` | 56,084 B (54.8 KiB) | `4.254` bits/B | 1 |

- **Download Asset Map:** [`AT3E-r0-59ed9dc1ff97f5a9.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AT3E-r0-59ed9dc1ff97f5a9.asset-map.json.gz) (149,551 B (146.0 KiB))

```sh
gzip -dk AT3E-r0-59ed9dc1ff97f5a9.asset-map.json.gz && gbakit map verify rom.gba AT3E-r0-59ed9dc1ff97f5a9.asset-map.json
gbakit assets export rom.gba --asset-map AT3E-r0-59ed9dc1ff97f5a9.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`315` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `2` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `34` ROM pointer tables (`≥32` entries, `4` `≥200`) · `53` relative `u32` TOCs · `363` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x027144`, `0x0273f8`, `0x02775c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0277f8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x178268`, `0x1783d0`, `0x1b3902`, `0x1d62ac`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Adventures of Jimmy Neutron Boy Genius, The - Attack of the Twonkies

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BJYE-r0-18d516cf91a90d18.html)** · **[Save Format Map](Adventures-of-Jimmy-Neutron-Boy-Genius-The-Attack-of-the-Twonkies-Save-map)**

- **Full Release Title:** Adventures of Jimmy Neutron Boy Genius, The - Attack of the Twonkies (USA, Europe)
- **Game Code / Family:** `BJYE` / `BJY`
- **Release Key:** `BJYE-r0-18d516cf91a90d18`
- **Engine / SDK Community:** `comm-023`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BJYE-r0-18d516cf91a90d18-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Adventures of Jimmy Neutron Boy Genius, The - Attack of the Twonkies Save Map](Adventures-of-Jimmy-Neutron-Boy-Genius-The-Attack-of-the-Twonkies-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/adventures-of-jimmy-neutron-boy-genius-the-attack-of-the-twonkies/adventures-of-jimmy-neutron-boy-genius-the-attack-of-the-twonkies.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/adventures-of-jimmy-neutron-boy-genius-the-attack-of-the-twonkies/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `10` · **Caller Chains:** `3` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 804,954 B (786.1 KiB) (19.19%) | 590 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 3,389,350 B (3.23 MiB) (80.81%) | 505 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,095 |
| **Coverage %** | **19.19%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 600 / 1,095 (54.79%) | — |

- **Top Identified Formats:** `audio.gax-sample` (67 · 759,490 B (741.7 KiB)) · `gfx.gba-palette` (521 · 44,992 B (43.9 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002C1B94` | 362,356 B (353.9 KiB) | `4.600` bits/B | 0 |
| `0x001585BC` | 260,636 B (254.5 KiB) | `6.210` bits/B | 0 |
| `0x001F96E0` | 166,288 B (162.4 KiB) | `7.788` bits/B | 0 |
| `0x0025B57C` | 152,232 B (148.7 KiB) | `5.517` bits/B | 0 |
| `0x0034A140` | 126,656 B (123.7 KiB) | `5.422` bits/B | 0 |

- **Download Asset Map:** [`BJYE-r0-18d516cf91a90d18.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BJYE-r0-18d516cf91a90d18.asset-map.json.gz) (61,462 B (60.0 KiB))

```sh
gzip -dk BJYE-r0-18d516cf91a90d18.asset-map.json.gz && gbakit map verify rom.gba BJYE-r0-18d516cf91a90d18.asset-map.json
gbakit assets export rom.gba --asset-map BJYE-r0-18d516cf91a90d18.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`547` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `3` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `0` `≥200`) · `77` relative `u32` TOCs · `169` OAM metasprite hits · FourCC archives: `GAX2`, `PACK`, `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x2faebc`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x2b2574`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1be81e`, `0x2a5992`, `0x2e5644`, `0x3eb034`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

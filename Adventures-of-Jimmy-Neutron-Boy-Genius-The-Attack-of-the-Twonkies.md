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
| **Identified** | 3,502,702 B (3.34 MiB) (83.51%) | 609 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 691,602 B (675.4 KiB) (16.49%) | 525 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,134 |
| **Coverage %** | **83.51%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 433 / 1,134 (38.18%) | — |

- **Top Identified Formats:** `studio.piff-rbhf` (188 · 2,713,716 B (2.59 MiB)) · `audio.gax-sample` (67 · 759,490 B (741.7 KiB)) · `gfx.gba-palette` (352 · 29,024 B (28.3 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000D7D87` | 113,392 B (110.7 KiB) | `6.779` bits/B | 1 |
| `0x003EF674` | 67,980 B (66.4 KiB) | `7.997` bits/B | 0 |
| `0x00034F1C` | 60,912 B (59.5 KiB) | `6.599` bits/B | 0 |
| `0x001219F1` | 58,967 B (57.6 KiB) | `6.202` bits/B | 1 |
| `0x00023F78` | 50,060 B (48.9 KiB) | `6.470` bits/B | 0 |

- **Download Asset Map:** [`BJYE-r0-18d516cf91a90d18.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BJYE-r0-18d516cf91a90d18.asset-map.json.gz) (65,843 B (64.3 KiB))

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

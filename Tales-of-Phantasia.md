# Tales of Phantasia

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AN8E-r0-9df35c5abfadf2d1.html)**

- **Full Release Title:** Tales of Phantasia (USA, Australia)
- **Game Code / Family:** `AN8E` / `AN8`
- **Release Key:** `AN8E-r0-9df35c5abfadf2d1`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AN8E-r0-9df35c5abfadf2d1-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0820e6f0)
- **Button Sequence:** `LEFT, UP, R, LEFT, R, UP, DOWN`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03003842` · **ROM Table Address:** `0x0820e6f0`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AN8E
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2119` · RLE (`0x30`): `1593` · Compressed Pointer Tables: `115` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,317,983 B (1.26 MiB) (15.71%) | 3,171 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 205,848 B (201.0 KiB) (2.45%) | 1 |
| **Unknown** | 6,864,777 B (6.55 MiB) (81.83%) | 2,507 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 5,679 |
| **Coverage %** | **18.17%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,219 / 5,679 (56.68%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,161 · 648,707 B (633.5 KiB)) · `compress.bios-rle` (1,314 · 556,834 B (543.8 KiB)) · `compress.bios-huffman` (3 · 58,946 B (57.6 KiB)) · `gfx.gba-palette` (691 · 47,552 B (46.4 KiB)) · `audio.m4a-song-table` (1 · 5,752 B (5.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00535593` | 2,721,365 B (2.60 MiB) | `6.363` bits/B | 0 |
| `0x000E73BC` | 1,147,796 B (1.09 MiB) | `7.180` bits/B | 0 |
| `0x002A5E94` | 269,804 B (263.5 KiB) | `7.906` bits/B | 0 |
| `0x00268B90` | 250,596 B (244.7 KiB) | `7.791` bits/B | 0 |
| `0x00325A70` | 224,672 B (219.4 KiB) | `7.912` bits/B | 0 |

- **Download Asset Map:** [`AN8E-r0-9df35c5abfadf2d1.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AN8E-r0-9df35c5abfadf2d1.asset-map.json.gz) (268,463 B (262.2 KiB))

```sh
gzip -dk AN8E-r0-9df35c5abfadf2d1.asset-map.json.gz && gbakit map verify rom.gba AN8E-r0-9df35c5abfadf2d1.asset-map.json
gbakit assets export rom.gba --asset-map AN8E-r0-9df35c5abfadf2d1.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`10,755` ASCII strings · `1` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `15` · RLE `0x14/15`: `23`
- **Scene & Packaging Footprint:** `82` ROM pointer tables (`≥32` entries, `9` `≥200`) · `5` relative `u32` TOCs · `241` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x4fba10`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x14ade0`, `0x15975c`, `0x164420`, `0x16555c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

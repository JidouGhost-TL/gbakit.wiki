# Reign of Fire

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AR9E-r0-e0deda4906e0b9da.html)**

- **Full Release Title:** Reign of Fire (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `AR9E` / `AR9`
- **Release Key:** `AR9E-r0-e0deda4906e0b9da`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AR9E-r0-e0deda4906e0b9da-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x08022668)
- **Button Sequence:** `B, UP, UP, DOWN, LEFT, RIGHT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03007E85` · **ROM Table Address:** `0x08022668`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AR9E
```

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 203,432 B (198.7 KiB) (2.43%) | 1,158 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 426,168 B (416.2 KiB) (5.08%) | 1 |
| **Unknown** | 7,759,008 B (7.40 MiB) (92.49%) | 1,106 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,265 |
| **Coverage %** | **7.51%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,184 / 2,265 (52.27%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,155 · 168,000 B (164.1 KiB)) · `compress.bios-huffman` (1 · 34,632 B (33.8 KiB)) · `audio.m4a-song-table` (1 · 608 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0062EE28` | 1,269,920 B (1.21 MiB) | `5.531` bits/B | 0 |
| `0x00548320` | 706,020 B (689.5 KiB) | `6.374` bits/B | 0 |
| `0x00422E20` | 252,336 B (246.4 KiB) | `7.131` bits/B | 0 |
| `0x0033E020` | 205,396 B (200.6 KiB) | `7.092` bits/B | 0 |
| `0x002A0284` | 202,900 B (198.1 KiB) | `6.893` bits/B | 0 |

- **Download Asset Map:** [`AR9E-r0-e0deda4906e0b9da.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AR9E-r0-e0deda4906e0b9da.asset-map.json.gz) (135,024 B (131.9 KiB))

```sh
gzip -dk AR9E-r0-e0deda4906e0b9da.asset-map.json.gz && gbakit map verify rom.gba AR9E-r0-e0deda4906e0b9da.asset-map.json
gbakit assets export rom.gba --asset-map AR9E-r0-e0deda4906e0b9da.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`906` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `51` ROM pointer tables (`≥32` entries, `7` `≥200`) · `1` relative `u32` TOCs · `188` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`, `wrong password`, `contraseña`, `kennwort`, `mot de passe`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x321684`, `0x784498` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x784438`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x7845b8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x784678`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x7846a8`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x7846d8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2be896`, `0x31692e`, `0x342002`, `0x38c6b0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

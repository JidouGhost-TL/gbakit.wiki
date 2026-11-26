# Crash & Spyro Super Pack Volume 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B52P-r0-12a513e4098c816a.html)**

- **Full Release Title:** Crash & Spyro Super Pack Volume 2 (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `B52P` / `B52`
- **Release Key:** `B52P-r0-12a513e4098c816a`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B52P-r0-12a513e4098c816a-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08178de0)
- **Button Sequence:** `UP, DOWN, LEFT, RIGHT, A, B`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x0300085C` · **ROM Table Address:** `0x08178de0`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B52P
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/B52P_control.png) | ![After (Cheat Reaction)](screenshots/cheats/B52P_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1008` · RLE (`0x30`): `5` · Compressed Pointer Tables: `25` · SDK Save Tags: `EEPROM_V122`, `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 16,354,032 B (15.60 MiB) (97.48%) | 75 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 423,184 B (413.3 KiB) (2.52%) | 72 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 147 |
| **Coverage %** | **97.48%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 81 / 147 (55.10%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 16,349,336 B (15.59 MiB)) · `gfx.gba-palette` (72 · 2,304 B (2.2 KiB)) · `audio.m4a-song-table` (1 · 2,200 B (2.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00056D4C` | 49,592 B (48.4 KiB) | `6.654` bits/B | 0 |
| `0x00037C58` | 48,992 B (47.8 KiB) | `6.652` bits/B | 0 |
| `0x000175C8` | 45,724 B (44.7 KiB) | `6.623` bits/B | 0 |
| `0x000479AC` | 34,388 B (33.6 KiB) | `6.620` bits/B | 0 |
| `0x00027D4C` | 27,964 B (27.3 KiB) | `6.630` bits/B | 1 |

- **Download Asset Map:** [`B52P-r0-12a513e4098c816a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B52P-r0-12a513e4098c816a.asset-map.json.gz) (10,492 B (10.2 KiB))

```sh
gzip -dk B52P-r0-12a513e4098c816a.asset-map.json.gz && gbakit map verify rom.gba B52P-r0-12a513e4098c816a.asset-map.json
gbakit assets export rom.gba --asset-map B52P-r0-12a513e4098c816a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`123` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `18` · LZ77 `0x11/12`: `24` · Huffman `0x13`: `11` · RLE `0x14/15`: `19`
- **Scene & Packaging Footprint:** `54` ROM pointer tables (`≥32` entries, `1` `≥200`) · `65` relative `u32` TOCs · `366` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ0123456789-` @ `0x832629`
- **Password UI Strings:** `enter code`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x81b9f0`, `0x81bac8`, `0x81bf00` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x81c020`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x804be4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x804ccc`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x804cc8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x804d54`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x804c3c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x804c80`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x804c38`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x804d58`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x82b458`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x093928`, `0x1d43cc`, `0x1f964e`, `0x2243fa`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

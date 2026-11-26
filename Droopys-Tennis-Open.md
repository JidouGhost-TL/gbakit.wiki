# Droopy's Tennis Open

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AD7P-r0-0b7a8f7091827ae4.html)**

- **Full Release Title:** Droopy's Tennis Open (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `AD7P` / `AD7`
- **Release Key:** `AD7P-r0-0b7a8f7091827ae4`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AD7P-r0-0b7a8f7091827ae4-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080abf0a)
- **Button Sequence:** `UP, DOWN, LEFT, RIGHT, L, R, L, R`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03000012` · **ROM Table Address:** `0x080abf0a`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AD7P
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `14` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 496,155 B (484.5 KiB) (11.83%) | 1,559 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 102,576 B (100.2 KiB) (2.45%) | 1 |
| **Unknown** | 3,595,573 B (3.43 MiB) (85.73%) | 1,495 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 3,055 |
| **Coverage %** | **14.27%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,586 / 3,055 (51.91%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `compress.bios-lz77` (15 · 123,183 B (120.3 KiB)) · `gfx.gba-palette` (1,539 · 102,048 B (99.7 KiB)) · `compress.bios-rle` (2 · 8,236 B (8.0 KiB)) · `audio.m4a-song-table` (1 · 352 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001A5678` | 1,510,156 B (1.44 MiB) | `6.009` bits/B | 0 |
| `0x00356184` | 593,356 B (579.4 KiB) | `5.525` bits/B | 0 |
| `0x0008021C` | 124,104 B (121.2 KiB) | `5.882` bits/B | 0 |
| `0x0002D82C` | 122,460 B (119.6 KiB) | `6.556` bits/B | 1 |
| `0x0005DE44` | 71,876 B (70.2 KiB) | `6.792` bits/B | 0 |

- **Download Asset Map:** [`AD7P-r0-0b7a8f7091827ae4.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AD7P-r0-0b7a8f7091827ae4.asset-map.json.gz) (118,101 B (115.3 KiB))

```sh
gzip -dk AD7P-r0-0b7a8f7091827ae4.asset-map.json.gz && gbakit map verify rom.gba AD7P-r0-0b7a8f7091827ae4.asset-map.json
gbakit assets export rom.gba --asset-map AD7P-r0-0b7a8f7091827ae4.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `4` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `49` ROM pointer tables (`≥32` entries, `32` `≥200`) · `1` relative `u32` TOCs · `290` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `invalid password`, `password`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x009cac`, `0x009d2c`, `0x009fe4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x009da8`, `0x009e0c`, `0x009e7c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x387e00`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0cfef8`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x2e3dc8`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x2e3ec4`
- **GameCube Joybus:** RCNT mode literal `0x0000c000` (`0xC000` mode) at offset `0x2e35fc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x02c1ea`, `0x0e7654`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

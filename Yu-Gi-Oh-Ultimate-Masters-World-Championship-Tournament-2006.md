# Yu-Gi-Oh! - Ultimate Masters - World Championship Tournament 2006

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BY6E-r0-f405c620da05a817.html)**

- **Full Release Title:** Yu-Gi-Oh! - Ultimate Masters - World Championship Tournament 2006 (USA) (En,Ja,Fr,De,Es,It)
- **Game Code / Family:** `BY6E` / `BY6`
- **Release Key:** `BY6E-r0-f405c620da05a817`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BY6E-r0-f405c620da05a817-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Konami-Style Button-Combo Unlock (ROM table 0x09e5f8d4)
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000040` · **ROM Table Address:** `0x09e5f8d4`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BY6E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BY6E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BY6E_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `93` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `SRAM_F_V103`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 4,025,730 B (3.84 MiB) (12.00%) | 2,638 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 29,528,702 B (28.16 MiB) (88.00%) | 2,570 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 5,208 |
| **Coverage %** | **12.00%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,469 / 5,208 (47.41%) | — |

- **Top Identified Formats:** `audio.konami-sample` (269 · 3,558,621 B (3.39 MiB)) · `gfx.gba-palette` (2,356 · 372,512 B (363.8 KiB)) · `compress.bios-huffman` (1 · 90,942 B (88.8 KiB)) · `compress.bios-lz77` (10 · 2,926 B (2.9 KiB)) · `compress.bios-rle` (1 · 537 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x01ED51A8` | 1,224,280 B (1.17 MiB) | `8.000` bits/B | 2 |
| `0x00DE023C` | 922,084 B (900.5 KiB) | `7.643` bits/B | 0 |
| `0x00C69AB0` | 877,696 B (857.1 KiB) | `7.617` bits/B | 0 |
| `0x006CA204` | 874,732 B (854.2 KiB) | `7.541` bits/B | 0 |
| `0x00A49220` | 850,188 B (830.3 KiB) | `7.662` bits/B | 0 |

- **Download Asset Map:** [`BY6E-r0-f405c620da05a817.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BY6E-r0-f405c620da05a817.asset-map.json.gz) (338,498 B (330.6 KiB))

```sh
gzip -dk BY6E-r0-f405c620da05a817.asset-map.json.gz && gbakit map verify rom.gba BY6E-r0-f405c620da05a817.asset-map.json
gbakit assets export rom.gba --asset-map BY6E-r0-f405c620da05a817.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`34,377` ASCII strings · `61` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `2` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `61` ROM pointer tables (`≥32` entries, `5` `≥200`) · `637` relative `u32` TOCs · `314` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`, `contraseña`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01f3ac`, `0x0293c0`, `0x0ed510` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0ef564`, `0x622314`, `0xa7e500`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x587d78`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x96e7b4`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0xf16b58`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x114d9c`, `0x1151fa`, `0x130ff8`, `0x1c176e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

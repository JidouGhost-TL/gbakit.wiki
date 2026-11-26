# Sound of Thunder, A

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3QE-r0-bcfcf623a1addb0f.html)**

- **Full Release Title:** Sound of Thunder, A (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `A3QE` / `A3Q`
- **Release Key:** `A3QE-r0-bcfcf623a1addb0f`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/A3QE-r0-bcfcf623a1addb0f-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080642d0)
- **Button Sequence:** `A, A, R, R, L, L, B, A, UP, DOWN`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03002190` · **ROM Table Address:** `0x080642d0`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A3QE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A3QE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A3QE_reaction.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 411,360 B (401.7 KiB) (4.90%) | 1,674 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 300,212 B (293.2 KiB) (3.58%) | 1 |
| **Unknown** | 7,677,036 B (7.32 MiB) (91.52%) | 1,593 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,268 |
| **Coverage %** | **8.48%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,732 / 3,268 (53.00%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (1,672 · 149,024 B (145.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003375B0` | 1,226,788 B (1.17 MiB) | `7.035` bits/B | 0 |
| `0x004B85F4` | 588,396 B (574.6 KiB) | `7.077` bits/B | 0 |
| `0x0054B6E0` | 457,644 B (446.9 KiB) | `7.634` bits/B | 0 |
| `0x00110394` | 457,048 B (446.3 KiB) | `6.941` bits/B | 0 |
| `0x005BB2AC` | 335,460 B (327.6 KiB) | `7.463` bits/B | 0 |

- **Download Asset Map:** [`A3QE-r0-bcfcf623a1addb0f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A3QE-r0-bcfcf623a1addb0f.asset-map.json.gz) (197,975 B (193.3 KiB))

```sh
gzip -dk A3QE-r0-bcfcf623a1addb0f.asset-map.json.gz && gbakit map verify rom.gba A3QE-r0-bcfcf623a1addb0f.asset-map.json
gbakit assets export rom.gba --asset-map A3QE-r0-bcfcf623a1addb0f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,209` ASCII strings · `7` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `3` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `24` ROM pointer tables (`≥32` entries, `13` `≥200`) · `95` relative `u32` TOCs · `384` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Static Password Lookup Table (`static_password_table`)
- **Static Password Table(s):** `0x64970`
- **Password UI Strings:** `invalid password`, `password`, `contrasea`, `contrasea`, `mot de passe`, `passwort`
- **Verified Deep Dive (Mobius Entertainment / BAM!):** `static_lookup_table_with_fn_dispatch`
- **Verified Format:** 6-char · 11 entries (stride 8 B)
- **Verified ROM Offsets:** String Table @ `0x064970` · Dispatch Table @ `0x0649c8`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x004314`, `0x004420`, `0x004530` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0045c8`, `0x00462c`, `0x0071c8`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x6a742c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0296ea`, `0x65a408`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

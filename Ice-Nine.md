# Ice Nine

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AR3E-r0-5966d11dd20bbd49.html)**

- **Full Release Title:** Ice Nine (USA, Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AR3E` / `AR3`
- **Release Key:** `AR3E-r0-5966d11dd20bbd49`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AR3E-r0-5966d11dd20bbd49-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0803c730)
- **Button Sequence:** `LEFT, UP, A, UP, LEFT, A, START, SELECT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x0300109C` · **ROM Table Address:** `0x0803c730`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AR3E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AR3E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AR3E_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V120`
- **DirectSound WaveData PCM:** `2` samples (`0` looped, `104.4 KB` PCM)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 36,768 B (35.9 KiB) (0.44%) | 244 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 75,072 B (73.3 KiB) (0.89%) | 1 |
| **Unknown** | 8,276,768 B (7.89 MiB) (98.67%) | 233 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 478 |
| **Coverage %** | **1.33%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 247 / 478 (51.67%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (243 · 36,576 B (35.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00407850` | 797,156 B (778.5 KiB) | `5.952` bits/B | 0 |
| `0x00620C40` | 448,512 B (438.0 KiB) | `6.833` bits/B | 0 |
| `0x0071BC20` | 445,544 B (435.1 KiB) | `6.369` bits/B | 0 |
| `0x00121638` | 374,416 B (365.6 KiB) | `6.954` bits/B | 0 |
| `0x002080E8` | 343,840 B (335.8 KiB) | `7.700` bits/B | 0 |

- **Download Asset Map:** [`AR3E-r0-5966d11dd20bbd49.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AR3E-r0-5966d11dd20bbd49.asset-map.json.gz) (29,326 B (28.6 KiB))

```sh
gzip -dk AR3E-r0-5966d11dd20bbd49.asset-map.json.gz && gbakit map verify rom.gba AR3E-r0-5966d11dd20bbd49.asset-map.json
gbakit assets export rom.gba --asset-map AR3E-r0-5966d11dd20bbd49.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,422` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `3` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `0` `≥200`) · `842` relative `u32` TOCs · `90` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x022208`, `0x022b10`, `0x022b20` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02295c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0fa1fe`, `0x163ac0`, `0x1753ec`, `0x18a60c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

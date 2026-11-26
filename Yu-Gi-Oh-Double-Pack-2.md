# Yu-Gi-Oh! Double Pack 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BYVE-r0-b56ff2d3ea4cd1f5.html)**

- **Full Release Title:** Yu-Gi-Oh! Double Pack 2 (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `BYVE` / `BYV`
- **Release Key:** `BYVE-r0-b56ff2d3ea4cd1f5`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BYVE-r0-b56ff2d3ea4cd1f5-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x08fd99f2)
- **Button Sequence:** `A, DOWN, LEFT, R, R, RIGHT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000000` · **ROM Table Address:** `0x08fd99f2`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BYVE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BYVE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BYVE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2592` · RLE (`0x30`): `2` · Compressed Pointer Tables: `10` · SDK Save Tags: `SRAM_V113`, `SRAM_F_V103`, `SRAM_F_V103`, `SRAM_V113`, `SRAM_F_V103`, `SRAM_F_V103`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 22,043,196 B (21.02 MiB) (65.69%) | 1,776 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 11,511,236 B (10.98 MiB) (34.31%) | 1,649 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 3,425 |
| **Coverage %** | **65.69%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,825 / 3,425 (53.28%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 21,903,484 B (20.89 MiB)) · `gfx.gba-palette` (1,773 · 135,936 B (132.8 KiB)) · `audio.m4a-song-table` (1 · 3,584 B (3.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x007F08CC` | 3,322,036 B (3.17 MiB) | `5.650` bits/B | 0 |
| `0x00715C48` | 536,520 B (523.9 KiB) | `0.145` bits/B | 0 |
| `0x0010163C` | 429,424 B (419.4 KiB) | `6.572` bits/B | 0 |
| `0x00354520` | 330,488 B (322.7 KiB) | `7.062` bits/B | 0 |
| `0x00465738` | 330,456 B (322.7 KiB) | `7.066` bits/B | 0 |

- **Download Asset Map:** [`BYVE-r0-b56ff2d3ea4cd1f5.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BYVE-r0-b56ff2d3ea4cd1f5.asset-map.json.gz) (200,981 B (196.3 KiB))

```sh
gzip -dk BYVE-r0-b56ff2d3ea4cd1f5.asset-map.json.gz && gbakit map verify rom.gba BYVE-r0-b56ff2d3ea4cd1f5.asset-map.json
gbakit assets export rom.gba --asset-map BYVE-r0-b56ff2d3ea4cd1f5.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`20,203` ASCII strings · `18` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `23` · Huffman `0x13`: `6` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `116` ROM pointer tables (`≥32` entries, `29` `≥200`) · `51` relative `u32` TOCs · `287` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x02ac44`, `0x02af1c`, `0x02af5c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02ac80`, `0x7d807c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x6df728`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x14af80`, `0x14e714`, `0x172d82`, `0x189016`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

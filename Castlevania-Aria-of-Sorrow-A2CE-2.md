# Castlevania - Aria of Sorrow

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2CE-r0-07f1acaf195aefe9.html)**

- **Full Release Title:** Castlevania - Aria of Sorrow (USA) (Virtual Console)
- **Game Code / Family:** `A2CE` / `A2C`
- **Release Key:** `A2CE-r0-07f1acaf195aefe9`
- **Engine / SDK Community:** `comm-048`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Live VRAM Tiles](screenshots/A2CE-r0-07f1acaf195aefe9-vram.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 1), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Boss Rush Mode & Sound Test Unlock
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02000020`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Sound chime and Boss Rush / sound test unlocked in VRAM & RAM

```sh
gbakit cheat verify A2CE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A2CE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A2CE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `462` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `SRAM_F_V102`
- **Live mGBA VRAM/PRAM Probe (600f):** `1012` non-zero tiles · `22` active palettes · VRAM ROM matches: `20/100` · PRAM ROM matches: `1/4`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0d7a70`, `0x0d7a9c`, `0x0d7cfc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0d7e10`, `0x5eecd8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x29f368`, `0x2bb4b0`, `0x2e76d2`, `0x2ea5e0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

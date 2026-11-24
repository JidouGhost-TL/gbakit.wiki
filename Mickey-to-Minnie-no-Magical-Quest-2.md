# Mickey to Minnie no Magical Quest 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A29J-r0-b96b203aecf90146.html)**

- **Full Release Title:** Mickey to Minnie no Magical Quest 2 (Japan)
- **Game Code / Family:** `A29J` / `A29`
- **Release Key:** `A29J-r0-b96b203aecf90146`
- **Engine / SDK Community:** `comm-040`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A29J-r0-b96b203aecf90146-boot.png) ![Live VRAM Tiles](screenshots/A29J-r0-b96b203aecf90146-vram.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0806eb1c)
- **Button Sequence:** `DOWN, A, B, SELECT, START, RIGHT, LEFT, UP, R, L`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03000012` · **ROM Table Address:** `0x0806eb1c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A29J
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1071` non-zero tiles · `22` active palettes · VRAM ROM matches: `26/129` · PRAM ROM matches: `0/3`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x008794`, `0x008918`, `0x008998` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x008910`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f815c`, `0x12c2be`, `0x20c172`, `0x2165fa`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

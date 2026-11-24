# Zettaizetsumei Dangerous Jiisan - Shijou Saikyou no Dogeza

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BZDJ-r0-f90b4cf3c58b0721.html)**

- **Full Release Title:** Zettaizetsumei Dangerous Jiisan - Shijou Saikyou no Dogeza (Japan)
- **Game Code / Family:** `BZDJ` / `BZD`
- **Release Key:** `BZDJ-r0-f90b4cf3c58b0721`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BZDJ-r0-f90b4cf3c58b0721-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Konami-Style Button-Combo Unlock (ROM table 0x081b7c1c)
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A, UP, UP, DOWN, DOWN, L, R`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03003654` · **ROM Table Address:** `0x081b7c1c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BZDJ
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `449` · RLE (`0x30`): `0` · Compressed Pointer Tables: `10` · SDK Save Tags: `SRAM_V113`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x079d9e`, `0x0a4772`, `0x0dbfe2`, `0x5851ae`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Kong - The Animated Series

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AKQE-r0-594254b0d11ed798.html)**

- **Full Release Title:** Kong - The Animated Series (USA) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `AKQE` / `AKQ`
- **Release Key:** `AKQE-r0-594254b0d11ed798`
- **Engine / SDK Community:** `comm-020`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AKQE-r0-594254b0d11ed798-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0802819c)
- **Button Sequence:** `START, A, B, SELECT, RIGHT, LEFT, UP, DOWN, R, L`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03002A14` · **ROM Table Address:** `0x0802819c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AKQE
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `172` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x025b1a`, `0x2682b6`, `0x59d74c`, `0x5a40e4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

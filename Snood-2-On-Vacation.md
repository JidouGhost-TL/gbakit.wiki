# Snood 2 - On Vacation

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B2VE-r0-9ecbd9309c159671.html)**

- **Full Release Title:** Snood 2 - On Vacation (USA)
- **Game Code / Family:** `B2VE` / `B2V`
- **Release Key:** `B2VE-r0-9ecbd9309c159671`
- **Engine / SDK Community:** `comm-026`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B2VE-r0-9ecbd9309c159671-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x0809129c)
- **Button Sequence:** `LEFT, A, DOWN, B, UP, SELECT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03001F00` · **ROM Table Address:** `0x0809129c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B2VE
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00f4e4`, `0x00f674`, `0x00f838` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00f830`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

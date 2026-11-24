# E.T. - The Extra-Terrestrial

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AETE-r0-c8617e08bf188f2f.html)**

- **Full Release Title:** E.T. - The Extra-Terrestrial (USA)
- **Game Code / Family:** `AETE` / `AET`
- **Release Key:** `AETE-r0-c8617e08bf188f2f`
- **Engine / SDK Community:** `comm-072`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AETE-r0-c8617e08bf188f2f-boot.png) ![Live VRAM Tiles](screenshots/AETE-r0-c8617e08bf188f2f-vram.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x08022670)
- **Button Sequence:** `RIGHT, A, LEFT, A, UP, B`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x030012CC` · **ROM Table Address:** `0x08022670`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AETE
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none
- **Live mGBA VRAM/PRAM Probe (600f):** `1200` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/150` · PRAM ROM matches: `2/2`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x19dce2`, `0x232506`, `0x376dca`, `0x37cba4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

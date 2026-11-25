# Shrek - Hassle at the Castle

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AH4E-r0-e716bce02239bfc8.html)**

- **Full Release Title:** Shrek - Hassle at the Castle (USA) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `AH4E` / `AH4`
- **Release Key:** `AH4E-r0-e716bce02239bfc8`
- **Engine / SDK Community:** `comm-037`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AH4E-r0-e716bce02239bfc8-boot.png) ![Loaded](screenshots/AH4E-r0-e716bce02239bfc8-loaded.png) ![Live VRAM Tiles](screenshots/AH4E-r0-e716bce02239bfc8-vram.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Level Warp / All Chapters Unlocked
- **Button Sequence:** `SELECT, SELECT, B, B, A, A, RIGHT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02002000`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Donkey audio chime and Level Warp chapter select unlocked

```sh
gbakit cheat verify ASHE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ASHE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ASHE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `567` · RLE (`0x30`): `0` · Compressed Pointer Tables: `3` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `963` non-zero tiles · `25` active palettes · VRAM ROM matches: `0/109` · PRAM ROM matches: `2/4`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`6` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `22` · LZ77 `0x11/12`: `30` · Huffman `0x13`: `10` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `262` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x3aef4`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00a8e4`, `0x01a1cc`, `0x01a6f8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x031c6c`, `0x031cd0`, `0x031d40`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x032baa`, `0x0611e0`, `0x19c542`, `0x1f8182`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

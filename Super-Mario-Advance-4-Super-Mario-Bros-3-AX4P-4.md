# Super Mario Advance 4 - Super Mario Bros. 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AX4P-r1-bc2e2a31c8f479b5.html)**

- **Full Release Title:** Super Mario Advance 4 - Super Mario Bros. 3 (Europe) (En,Fr,De,Es,It) (Rev 1) (Virtual Console)
- **Game Code / Family:** `AX4P` / `AX4`
- **Release Key:** `AX4P-r1-bc2e2a31c8f479b5`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `Flash 1M`

## Screenshots

![Boot](screenshots/AX4P-r1-bc2e2a31c8f479b5-boot.png) ![Loaded](screenshots/AX4P-r1-bc2e2a31c8f479b5-loaded.png)

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Late-Game Synthesized Save:** [ax4p_lategame.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/ax4p_lategame.sav) (`Flash 1M (128 KiB)`, `sum16_le`, `gbakit save verify`: OK)
  - **State Summary:** Unlocked SMB3 World 1-8 progression flags, e-Reader record array, and maxed header state with verified sum16_le checksum.

| Baseline | Late-Game Save |
| :---: | :---: |
| ![AX4P Baseline](images/late-game-saves/ax4p_early_late_action.png) | ![AX4P Late-Game Save](images/late-game-saves/ax4p_late_05_stage_gameplay.png) |

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`2` ASCII strings · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `28` · Huffman `0x13`: `3` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `69` ROM pointer tables (`≥32` entries, `6` `≥200`) · `7` relative `u32` TOCs · `156` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**, **e-Reader Link**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x0ab23c` · official 18 KB GBP logo @ `0x1740b4`
- **e-Reader Link:** Game-side e-Reader Link / Card-e compatible title
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0ab02c`, `0x0ab2a0`, `0x0ab324` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0ab214`, `0x0ab29c`, `0x0ab320`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0eb00e`, `0x11978c`, `0x24b78c`, `0x2bcdf0` · ARM SWI 0x25 (`0xEF000025`): `0x455d80`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Super Mario Advance 4 - Super Mario Bros. 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AX4P-r0-8f5f0f3dc8dc2cc5.html)** · **[Save Format Map](Super-Mario-Advance-4-Super-Mario-Bros-3-AX4P-Save-map)**

- **Full Release Title:** Super Mario Advance 4 - Super Mario Bros. 3 (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AX4P` / `AX4`
- **Release Key:** `AX4P-r0-8f5f0f3dc8dc2cc5`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `Flash 1M`

## Screenshots

![Boot](screenshots/AX4P-r0-8f5f0f3dc8dc2cc5-boot.png) ![Loaded](screenshots/AX4P-r0-8f5f0f3dc8dc2cc5-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Super Mario Advance 4 - Super Mario Bros. 3 Save Map](Super-Mario-Advance-4-Super-Mario-Bros-3-AX4P-Save-map)**.

- **Sample Save File:** [Download `.sav` (131,072 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/super-mario-advance-4-super-mario-bros-3-ax4p/super-mario-advance-4-super-mario-bros-3-ax4p.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/super-mario-advance-4-super-mario-bros-3-ax4p/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `16` · **Caller Chains:** `6` · **Python-Verified Checksums:** `3`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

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
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x0aad50` · official 18 KB GBP logo @ `0x173a84`
- **e-Reader Link:** Game-side e-Reader Link / Card-e compatible title
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0aab40`, `0x0aadb4`, `0x0aae38` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0aad28`, `0x0aadb0`, `0x0aae34`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0eaaa6`, `0x119224`, `0x24b15c`, `0x2bc7f4` · ARM SWI 0x25 (`0xEF000025`): `0x455784`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

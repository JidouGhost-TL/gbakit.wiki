# Final Fight One

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFFE-r0-c952ccc0bd0f6599.html)** · **[Save Format Map](Final-Fight-One-Save-map)**

- **Full Release Title:** Final Fight One (USA)
- **Game Code / Family:** `AFFE` / `AFF`
- **Release Key:** `AFFE-r0-c952ccc0bd0f6599`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AFFE-r0-c952ccc0bd0f6599-boot.png) ![Gameplay](screenshots/AFFE-r0-c952ccc0bd0f6599-gameplay.png) ![Final](screenshots/AFFE-r0-c952ccc0bd0f6599-final.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Final Fight One Save Map](Final-Fight-One-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/final-fight-one/final-fight-one.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/final-fight-one/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `15` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Late-Game Synthesized Save:** [affe_lategame.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/affe_lategame.sav) (`EEPROM 4K (512 B)`, `sum16_be_neg`, `gbakit save verify`: OK)
  - **State Summary:** Unlocked Alpha Cody, Alpha Guy, maxed 9,999,999 high-score records and custom leaderboard entries with verified sum16_be_neg checksum.

| Baseline | Late-Game Save |
| :---: | :---: |
| ![AFFE Baseline](images/late-game-saves/affe_early_char_select_early.png) | ![AFFE Late-Game Save](images/late-game-saves/affe_late_03_street_brawl.png) |

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`3` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `38` · Huffman `0x13`: `19` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `56` ROM pointer tables (`≥32` entries, `1` `≥200`) · `0` relative `u32` TOCs · `215` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00aa3c`, `0x00abb8`, `0x00abc8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00abb0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x09a784`, `0x0a3a62`, `0x0b691c`, `0x0c1424`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

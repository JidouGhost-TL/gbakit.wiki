# Harry Potter and the Prisoner of Azkaban

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BHTE-r0-f596a7b90af7504c.html)** · **[Save Format Map](Harry-Potter-and-the-Prisoner-of-Azkaban-Save-map)**

- **Full Release Title:** Harry Potter and the Prisoner of Azkaban (USA, Europe) (En,Fr,De,Es,It,Nl,Da)
- **Game Code / Family:** `BHTE` / `BHT`
- **Release Key:** `BHTE-r0-f596a7b90af7504c`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BHTE-r0-f596a7b90af7504c-boot.png) ![Loaded](screenshots/BHTE-r0-f596a7b90af7504c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Harry Potter and the Prisoner of Azkaban Save Map](Harry-Potter-and-the-Prisoner-of-Azkaban-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/harry-potter-and-the-prisoner-of-azkaban/harry-potter-and-the-prisoner-of-azkaban.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/harry-potter-and-the-prisoner-of-azkaban/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `14` · **Caller Chains:** `8` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Late-Game Synthesized Save:** [bhte_lategame.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/bhte_lategame.sav) (`EEPROM 64K (8 KiB)`, `sum16_be_neg`, `gbakit save verify`: OK)
  - **State Summary:** Populated global Folio Bruti / Wizard Card collection and progression flags with dual verified sum16_be_neg checksums.

| Baseline | Late-Game Save |
| :---: | :---: |
| ![BHTE Baseline](images/late-game-saves/bhte_early_main_menu.png) | ![BHTE Late-Game Save](images/late-game-saves/bhte_late_03_status_menu.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `459` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`23` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `4` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `21` ROM pointer tables (`≥32` entries, `3` `≥200`) · `363` relative `u32` TOCs · `209` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03f230`, `0x03f344`, `0x03f6c4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03f78c`, `0x03f8c0`, `0x03f930`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x021738`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x02173c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x021bfc`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0217f8`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x021848`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x021740`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x02178c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x084ae4`, `0x15648e`, `0x18e4be`, `0x2c4b50`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

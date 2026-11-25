# Sonic Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASOP-r0-a57c8c1a3e19a65b.html)** · **[Save Format Map](Sonic-Advance-ASOP-Save-map)**

- **Full Release Title:** Sonic Advance (Europe) (En,Ja,Fr,De,Es)
- **Game Code / Family:** `ASOP` / `ASO`
- **Release Key:** `ASOP-r0-a57c8c1a3e19a65b`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/ASOP-r0-a57c8c1a3e19a65b-boot.png) ![Loaded](screenshots/ASOP-r0-a57c8c1a3e19a65b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sonic Advance Save Map](Sonic-Advance-ASOP-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/sonic-advance-asop/sonic-advance-asop.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sonic-advance-asop/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `14` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Late-Game Synthesized Save:** [asop_lategame.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/asop_lategame.sav) (`Flash 512K (64 KiB)`, `sum32_le_words`, `gbakit save verify`: OK)
  - **State Summary:** Unlocked all Zones, 7 Chaos Emeralds, Sound Test & Extra Mode flags, and top Time Attack records with verified sum32_le_words checksum.

| Baseline | Late-Game Save |
| :---: | :---: |
| ![ASOP Baseline](images/late-game-saves/asop_early_high_speed_run.png) | ![ASOP Late-Game Save](images/late-game-saves/asop_late_03_zone_gameplay.png) |

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`30` ASCII strings · `8` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `0` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `9` ROM pointer tables (`≥32` entries, `4` `≥200`) · `2` relative `u32` TOCs · `502` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x006d74`, `0x007100`, `0x007180` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00727c`, `0x0072e0`, `0x007350`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x099aee`, `0x42034e`, `0x586f8e`, `0x5a424e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

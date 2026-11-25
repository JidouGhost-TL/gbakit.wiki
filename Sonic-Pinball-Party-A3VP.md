# Sonic Pinball Party

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3VP-r0-cdf6ec7b755dd42d.html)** · **[Save Format Map](Sonic-Pinball-Party-A3VP-Save-map)**

- **Full Release Title:** Sonic Pinball Party (Europe) (En,Ja,Fr,De,Es,It)
- **Game Code / Family:** `A3VP` / `A3V`
- **Release Key:** `A3VP-r0-cdf6ec7b755dd42d`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/A3VP-r0-cdf6ec7b755dd42d-boot.png) ![Loaded](screenshots/A3VP-r0-cdf6ec7b755dd42d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sonic Pinball Party Save Map](Sonic-Pinball-Party-A3VP-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/sonic-pinball-party-a3vp/sonic-pinball-party-a3vp.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sonic-pinball-party-a3vp/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `20` · **Caller Chains:** `5` · **Python-Verified Checksums:** `1`

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Late-Game Synthesized Save:** [a3vp_lategame.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/a3vp_lategame.sav) (`Flash 512K (64 KiB)`, `sum16_be`, `gbakit save verify`: OK)
  - **State Summary:** Unlocked all pinball boards (Sonic, NiGHTS, Samba de Amigo), maxed Casinopolis counter & leaderboard scores with verified sum16_be checksum.

| Baseline | Late-Game Save |
| :---: | :---: |
| ![A3VP Baseline](images/late-game-saves/a3vp_early_pinball_table.png) | ![A3VP Late-Game Save](images/late-game-saves/a3vp_late_03_pinball_mode.png) |

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`3` ASCII strings · `200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `21` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `9` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `45` ROM pointer tables (`≥32` entries, `6` `≥200`) · `3` relative `u32` TOCs · `276` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x05c70c`, `0x05c78c`, `0x05c860` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x05cb04`, `0x05cce8`, `0x05cd4c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05fed2`, `0x0e3e14`, `0x115798`, `0x1443e2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

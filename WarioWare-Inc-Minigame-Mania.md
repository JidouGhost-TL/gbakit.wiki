# WarioWare, Inc. - Minigame Mania

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZWP-r0-c298d2b040ad4f2c.html)** · **[Save Format Map](WarioWare-Inc-Minigame-Mania-Save-map)**

- **Full Release Title:** WarioWare, Inc. - Minigame Mania (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AZWP` / `AZW`
- **Release Key:** `AZWP-r0-c298d2b040ad4f2c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AZWP-r0-c298d2b040ad4f2c-boot.png) ![Loaded](screenshots/AZWP-r0-c298d2b040ad4f2c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[WarioWare, Inc. - Minigame Mania Save Map](WarioWare-Inc-Minigame-Mania-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/warioware-inc-minigame-mania/warioware-inc-minigame-mania.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/warioware-inc-minigame-mania/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `19` · **Caller Chains:** `6` · **Python-Verified Checksums:** `1`

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Deep In-Game Late-Stage Warp Save:** [azwp_deep.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/azwp_deep.sav) (`SRAM (32 KiB)`, `dual_bank_sum32_le_words (verified by gbakit save verify)`, `persisted_clean=True`, `99.50%` visual diff)
  - **Reached State:** Full 200+ microgame grid & 999 high scores unlocked -> LIVE unpaused gameplay in secret post-game PYORO minigame (HIGH SCORE 000999)
- **Late-Game Synthesized Save:** [azwp_lategame.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/azwp_lategame.sav) (`SRAM (32 KiB)`, `sum32_le_words`, `gbakit save verify`: OK)
  - **State Summary:** Unlocked the full WarioWare character roster, 200+ microgame Grid (0x200 table), bonus minigames, and 999 high scores with verified dual-bank sum32_le_words checksum.

| Baseline (Fresh Save) | Deep In-Game Warp |
| :---: | :---: |
| ![AZWP Baseline (Fresh Save)](images/late-game-saves/azwp_baseline.png) | ![AZWP Deep In-Game Warp](images/late-game-saves/azwp_ingame.png) |

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`29` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `14` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `77` ROM pointer tables (`≥32` entries, `4` `≥200`) · `4` relative `u32` TOCs · `398` OAM metasprite hits · FourCC archives: `MThd`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x15f43e`, `0x182ab8`, `0x1c7e2e`, `0x1d8c6a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

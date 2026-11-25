# Fire Emblem

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AE7E-r0-f1200d19771b366b.html)** · **[Save Format Map](Fire-Emblem-Save-map)**

- **Full Release Title:** Fire Emblem (USA, Australia)
- **Game Code / Family:** `AE7E` / `AE7`
- **Release Key:** `AE7E-r0-f1200d19771b366b`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Fire Emblem Save Map](Fire-Emblem-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/fire-emblem/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `9` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Late-Game / Unlocked Battery Save

Verified clean-room battery save (`.sav`) synthesized with **zero ROM patching** and booted live in headless `libmgba.so.0.10` — see **[Late-Game Saves & Unlocks Showcase](Late-Game-Saves)**.

- **Deep In-Game Late-Stage Warp Save:** [ae7e_deep.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/ae7e_deep.sav) (`SRAM (32 KiB)`, `sum16_plus_xor16_le (0x0060 over [0x0000..0x0050))`, `persisted_clean=True`, `17.66%` visual diff)
  - **Reached State:** Campaign completed + Hector/Hard clear flags -> hidden Extras menu revealed and post-game Sound Room entered live
- **Hidden / Post-Game Unlock Save:** [ae7e_unlocked.sav](https://jidoughost-tl.github.io/gbakit/assets/saves/late-game/ae7e_unlocked.sav) (`SRAM (32 KiB)`, `sum16_plus_xor16_le`, `persisted_clean=True`)
  - **Unlocked Modes:** Extras Menu (hidden on fresh save), Sound Room, Support Conversation Viewer, Hector Mode / Hard Mode flags

| Baseline (Fresh Save) | Deep In-Game Warp |
| :---: | :---: |
| ![AE7E Baseline (Fresh Save)](images/late-game-saves/ae7e_baseline.png) | ![AE7E Deep In-Game Warp](images/late-game-saves/ae7e_ingame.png) |

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03c1a0`, `0x03c1ec`, `0x03c220` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03c600`, `0x049534`, `0x049598`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x1db710`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x23fe68`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0bfa2e`, `0x1dcffc`, `0x22cac8`, `0x2315c0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

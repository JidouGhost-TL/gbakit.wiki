# Snap Kid's

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AEAJ-r0-2147033af285ca33.html)** · **[Save Format Map](Snap-Kids-Save-map)**

- **Full Release Title:** Snap Kid's (Japan)
- **Game Code / Family:** `AEAJ` / `AEA`
- **Release Key:** `AEAJ-r0-2147033af285ca33`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AEAJ-r0-2147033af285ca33-boot.png) ![Loaded](screenshots/AEAJ-r0-2147033af285ca33-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Snap Kid's Save Map](Snap-Kids-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/snap-kids/snap-kids.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/snap-kids/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `17` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00080c`, `0x0008a0`, `0x0008cc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000bd8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x973c5c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x7e8e0c`, `0x858be4`, `0x896c0a`, `0x8dc27c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

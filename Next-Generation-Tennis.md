# Next Generation Tennis

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ATXP-r0-1780c4b6b73ce6e8.html)** · **[Save Format Map](Next-Generation-Tennis-Save-map)**

- **Full Release Title:** Next Generation Tennis (Europe) (En,Fr,De,Es,It,Pt)
- **Game Code / Family:** `ATXP` / `ATX`
- **Release Key:** `ATXP-r0-1780c4b6b73ce6e8`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ATXP-r0-1780c4b6b73ce6e8-boot.png) ![Loaded](screenshots/ATXP-r0-1780c4b6b73ce6e8-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Next Generation Tennis Save Map](Next-Generation-Tennis-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/next-generation-tennis/next-generation-tennis.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/next-generation-tennis/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `25` · **Caller Chains:** `3` · **Python-Verified Checksums:** `3`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `24` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x027f10`, `0x028048`, `0x02817c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x028298`, `0x0282fc`, `0x028368`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x1af6bc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x02d91a`, `0x136cde`, `0x1526ea`, `0x1b8c88`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# LEGO Star Wars - The Video Game

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BLWE-r0-15f383f118a142fa.html)** · **[Save Format Map](LEGO-Star-Wars-The-Video-Game-Save-map)**

- **Full Release Title:** LEGO Star Wars - The Video Game (USA, Europe) (En,Fr,De,Es,It,Nl,Da)
- **Game Code / Family:** `BLWE` / `BLW`
- **Release Key:** `BLWE-r0-15f383f118a142fa`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BLWE-r0-15f383f118a142fa-boot.png) ![Loaded](screenshots/BLWE-r0-15f383f118a142fa-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[LEGO Star Wars - The Video Game Save Map](LEGO-Star-Wars-The-Video-Game-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/lego-star-wars-the-video-game/lego-star-wars-the-video-game.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lego-star-wars-the-video-game/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `18` · **Caller Chains:** `5` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `21` · RLE (`0x30`): `392` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x96ddb0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x96ddbc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3cdb66`, `0x42c4be`, `0x45b006`, `0x4fec70`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

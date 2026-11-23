# Tony Hawk's Underground

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BTOE-r0-74c7ac7cfdb488c1.html)** · **[Save Format Map](Tony-Hawks-Underground-Save-map)**

- **Full Release Title:** Tony Hawk's Underground (USA, Europe)
- **Game Code / Family:** `BTOE` / `BTO`
- **Release Key:** `BTOE-r0-74c7ac7cfdb488c1`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BTOE-r0-74c7ac7cfdb488c1-boot.png) ![Loaded](screenshots/BTOE-r0-74c7ac7cfdb488c1-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tony Hawk's Underground Save Map](Tony-Hawks-Underground-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tony-hawks-underground/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `57` · RLE (`0x30`): `146` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x03e3f8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3b6840`, `0x3b8ec0`, `0x3b9a64`, `0x3be802`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Kid Paddle

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BYLP-r0-3561615d836aceac.html)** · **[Save Format Map](Kid-Paddle-BYLP-Save-map)**

- **Full Release Title:** Kid Paddle (Europe) (Fr,Nl) (Beta 3)
- **Game Code / Family:** `BYLP` / `BYL`
- **Release Key:** `BYLP-r0-3561615d836aceac`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BYLP-r0-3561615d836aceac-boot.png) ![Loaded](screenshots/BYLP-r0-3561615d836aceac-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kid Paddle Save Map](Kid-Paddle-BYLP-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kid-paddle-bylp/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x23e294`, `0x23e3d0`, `0x23e790` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x23ea3c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a5bdc`, `0x36c9d8`, `0x36e2d8`, `0x36ebd4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

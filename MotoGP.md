# MotoGP

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AM4J-r0-2fa333d2fd4f9f02.html)** · **[Save Format Map](MotoGP-Save-map)**

- **Full Release Title:** MotoGP (Japan) (En)
- **Game Code / Family:** `AM4J` / `AM4`
- **Release Key:** `AM4J-r0-2fa333d2fd4f9f02`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AM4J-r0-2fa333d2fd4f9f02-boot.png) ![Loaded](screenshots/AM4J-r0-2fa333d2fd4f9f02-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[MotoGP Save Map](MotoGP-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/motogp/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01161c`, `0x011750`, `0x0118b0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01181c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x051cac`, `0x053902`, `0x058d06`, `0x067bd0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

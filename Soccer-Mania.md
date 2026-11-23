# Soccer Mania

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALSE-r0-2f930badb11ec10b.html)** · **[Save Format Map](Soccer-Mania-Save-map)**

- **Full Release Title:** Soccer Mania (USA, Europe) (En,Fr,De,Es,It,Nl,Sv,Da)
- **Game Code / Family:** `ALSE` / `ALS`
- **Release Key:** `ALSE-r0-2f930badb11ec10b`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ALSE-r0-2f930badb11ec10b-boot.png) ![Loaded](screenshots/ALSE-r0-2f930badb11ec10b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Soccer Mania Save Map](Soccer-Mania-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/soccer-mania/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `39` · RLE (`0x30`): `70` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0021d8`, `0x013f88`, `0x0202fc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0240f0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1e9968`, `0x1ed320`, `0x225aa0`, `0x2b61b8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Advance Guardian Heroes

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BGCE-r0-9b34f8aa61f9b306.html)** · **[Save Format Map](Advance-Guardian-Heroes-Save-map)**

- **Full Release Title:** Advance Guardian Heroes (USA)
- **Game Code / Family:** `BGCE` / `BGC`
- **Release Key:** `BGCE-r0-9b34f8aa61f9b306`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BGCE-r0-9b34f8aa61f9b306-boot.png) ![Loaded](screenshots/BGCE-r0-9b34f8aa61f9b306-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Advance Guardian Heroes Save Map](Advance-Guardian-Heroes-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/advance-guardian-heroes/advance-guardian-heroes.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/advance-guardian-heroes/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `177` · RLE (`0x30`): `0` · Compressed Pointer Tables: `8` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0d99cc`, `0x0d9ae8`, `0x0d9bd0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0d9af0`, `0x0d9d00`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3a39c0`, `0x3e82e0`, `0x480d08`, `0x480d0a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Sonic Pinball Party

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3VE-r0-5690eb0a58ac2461.html)** · **[Save Format Map](Sonic-Pinball-Party-A3VE-Save-map)**

- **Full Release Title:** Sonic Pinball Party (USA) (En,Ja,Fr,De,Es,It)
- **Game Code / Family:** `A3VE` / `A3V`
- **Release Key:** `A3VE-r0-5690eb0a58ac2461`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/A3VE-r0-5690eb0a58ac2461-boot.png) ![Loaded](screenshots/A3VE-r0-5690eb0a58ac2461-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sonic Pinball Party Save Map](Sonic-Pinball-Party-A3VE-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/sonic-pinball-party-a3ve/sonic-pinball-party-a3ve.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sonic-pinball-party-a3ve/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `14` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `295` · RLE (`0x30`): `0` · Compressed Pointer Tables: `6` · SDK Save Tags: `FLASH512_V131`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x05c70c`, `0x05c78c`, `0x05c860` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x05cb04`, `0x05cce8`, `0x05cd4c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05fed2`, `0x0e3e14`, `0x115798`, `0x1443e2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

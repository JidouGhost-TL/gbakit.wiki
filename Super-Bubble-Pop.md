# Super Bubble Pop

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AVZP-r0-112e947f0f677167.html)** · **[Save Format Map](Super-Bubble-Pop-Save-map)**

- **Full Release Title:** Super Bubble Pop (Europe) (En,Fr,De,Es,It,Nl,Pt,Sv)
- **Game Code / Family:** `AVZP` / `AVZ`
- **Release Key:** `AVZP-r0-112e947f0f677167`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AVZP-r0-112e947f0f677167-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Super Bubble Pop Save Map](Super-Bubble-Pop-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/super-bubble-pop/super-bubble-pop.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/super-bubble-pop/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `8` · **Caller Chains:** `3` · **Python-Verified Checksums:** `1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x143b46`, `0x1e310a`, `0x20449c`, `0x23c2d2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

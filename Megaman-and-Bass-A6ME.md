# Megaman & Bass

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A6ME-r0-bac48ba865906942.html)** · **[Save Format Map](Megaman-and-Bass-A6ME-Save-map)**

- **Full Release Title:** Megaman & Bass (USA)
- **Game Code / Family:** `A6ME` / `A6M`
- **Release Key:** `A6ME-r0-bac48ba865906942`
- **Engine / SDK Community:** `comm-062`
- **Battery Save Media:** `EEPROM 64K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Megaman & Bass Save Map](Megaman-and-Bass-A6ME-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/megaman-and-bass-a6me/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x162808`, `0x19cbc0`, `0x1a1504`, `0x1a5f7a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

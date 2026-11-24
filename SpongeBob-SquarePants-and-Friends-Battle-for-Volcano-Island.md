# SpongeBob SquarePants and Friends - Battle for Volcano Island

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BNVP-r0-6e37f1cb4eaf5067.html)** · **[Save Format Map](SpongeBob-SquarePants-and-Friends-Battle-for-Volcano-Island-Save-map)**

- **Full Release Title:** SpongeBob SquarePants and Friends - Battle for Volcano Island (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `BNVP` / `BNV`
- **Release Key:** `BNVP-r0-6e37f1cb4eaf5067`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BNVP-r0-6e37f1cb4eaf5067-boot.png) ![Loaded](screenshots/BNVP-r0-6e37f1cb4eaf5067-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[SpongeBob SquarePants and Friends - Battle for Volcano Island Save Map](SpongeBob-SquarePants-and-Friends-Battle-for-Volcano-Island-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/spongebob-squarepants-and-friends-battle-for-volcano-island/spongebob-squarepants-and-friends-battle-for-volcano-island.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/spongebob-squarepants-and-friends-battle-for-volcano-island/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `14` · **Caller Chains:** `6` · **Python-Verified Checksums:** `2`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`872` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `2` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `29` ROM pointer tables (`≥32` entries, `1` `≥200`) · `82` relative `u32` TOCs · `410` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07e1ea`, `0x0bd260`, `0x19089e`, `0x2bd7c0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

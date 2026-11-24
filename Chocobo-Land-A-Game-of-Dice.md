# Chocobo Land - A Game of Dice

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A5BJ-r0-cb422870fe58a442.html)** · **[Save Format Map](Chocobo-Land-A-Game-of-Dice-Save-map)**

- **Full Release Title:** Chocobo Land - A Game of Dice (Japan)
- **Game Code / Family:** `A5BJ` / `A5B`
- **Release Key:** `A5BJ-r0-cb422870fe58a442`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A5BJ-r0-cb422870fe58a442-boot.png) ![Loaded](screenshots/A5BJ-r0-cb422870fe58a442-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Chocobo Land - A Game of Dice Save Map](Chocobo-Land-A-Game-of-Dice-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/chocobo-land-a-game-of-dice/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`14` ASCII strings · `11` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `28` · LZ77 `0x11/12`: `34` · Huffman `0x13`: `22` · RLE `0x14/15`: `21`
- **Scene & Packaging Footprint:** `21` ROM pointer tables (`≥32` entries, `2` `≥200`) · `12` relative `u32` TOCs · `203` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04de98`, `0x12b51e`, `0x13a1a6`, `0x168afc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

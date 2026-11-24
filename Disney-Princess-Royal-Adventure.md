# Disney Princess - Royal Adventure

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BQNP-r0-1225bb8a19f842aa.html)** · **[Save Format Map](Disney-Princess-Royal-Adventure-Save-map)**

- **Full Release Title:** Disney Princess - Royal Adventure (Europe) (En,Fr,De)
- **Game Code / Family:** `BQNP` / `BQN`
- **Release Key:** `BQNP-r0-1225bb8a19f842aa`
- **Engine / SDK Community:** `comm-088`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BQNP-r0-1225bb8a19f842aa-boot.png) ![Loaded](screenshots/BQNP-r0-1225bb8a19f842aa-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Disney Princess - Royal Adventure Save Map](Disney-Princess-Royal-Adventure-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/disney-princess-royal-adventure/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`816` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `6` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `14` ROM pointer tables (`≥32` entries, `5` `≥200`) · `0` relative `u32` TOCs · `79` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1c7c8e`, `0x1dcf14`, `0x2a4e74`, `0x2ddbc2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

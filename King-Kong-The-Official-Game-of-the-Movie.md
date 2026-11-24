# King Kong - The Official Game of the Movie

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKQP-r0-5cf9f744d23bb10c.html)** · **[Save Format Map](King-Kong-The-Official-Game-of-the-Movie-Save-map)**

- **Full Release Title:** King Kong - The Official Game of the Movie (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `BKQP` / `BKQ`
- **Release Key:** `BKQP-r0-5cf9f744d23bb10c`
- **Engine / SDK Community:** `comm-019`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BKQP-r0-5cf9f744d23bb10c-boot.png) ![Loaded](screenshots/BKQP-r0-5cf9f744d23bb10c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[King Kong - The Official Game of the Movie Save Map](King-Kong-The-Official-Game-of-the-Movie-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/king-kong-the-official-game-of-the-movie/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,783` ASCII strings · `44` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `4` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `14` ROM pointer tables (`≥32` entries, `2` `≥200`) · `39` relative `u32` TOCs · `330` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1514a0`, `0x151cb6`, `0x1a6ca8`, `0x1cb23e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

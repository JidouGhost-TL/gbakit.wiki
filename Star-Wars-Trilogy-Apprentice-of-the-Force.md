# Star Wars Trilogy - Apprentice of the Force

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BCKE-r0-3c75c4326997a923.html)** · **[Save Format Map](Star-Wars-Trilogy-Apprentice-of-the-Force-Save-map)**

- **Full Release Title:** Star Wars Trilogy - Apprentice of the Force (USA) (Beta)
- **Game Code / Family:** `BCKE` / `BCK`
- **Release Key:** `BCKE-r0-3c75c4326997a923`
- **Engine / SDK Community:** `comm-019`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BCKE-r0-3c75c4326997a923-boot.png) ![Loaded](screenshots/BCKE-r0-3c75c4326997a923-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Star Wars Trilogy - Apprentice of the Force Save Map](Star-Wars-Trilogy-Apprentice-of-the-Force-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/star-wars-trilogy-apprentice-of-the-force/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `83` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`3,211` ASCII strings · `7` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `39` · Huffman `0x13`: `14` · RLE `0x14/15`: `37`
- **Scene & Packaging Footprint:** `68` ROM pointer tables (`≥32` entries, `10` `≥200`) · `16` relative `u32` TOCs · `237` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f88b6`, `0x0fe260`, `0x15f17c`, `0x1767e0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

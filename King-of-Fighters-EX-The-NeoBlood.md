# King of Fighters EX, The - NeoBlood

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AKOE-r0-4e5f75f98b3a5c61.html)** · **[Save Format Map](King-of-Fighters-EX-The-NeoBlood-Save-map)**

- **Full Release Title:** King of Fighters EX, The - NeoBlood (USA)
- **Game Code / Family:** `AKOE` / `AKO`
- **Release Key:** `AKOE-r0-4e5f75f98b3a5c61`
- **Engine / SDK Community:** `comm-073`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AKOE-r0-4e5f75f98b3a5c61-boot.png) ![Loaded](screenshots/AKOE-r0-4e5f75f98b3a5c61-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[King of Fighters EX, The - NeoBlood Save Map](King-of-Fighters-EX-The-NeoBlood-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/king-of-fighters-ex-the-neoblood/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`4` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `2` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `45` ROM pointer tables (`≥32` entries, `20` `≥200`) · `29` relative `u32` TOCs · `312` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05ce5c`, `0x073edc`, `0x07ef7c`, `0x744016`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Hugo - The Evil Mirror

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AHJE-r0-47a776f9a6abdd4d.html)** · **[Save Format Map](Hugo-The-Evil-Mirror-Save-map)**

- **Full Release Title:** Hugo - The Evil Mirror (USA) (En,Fr,Es)
- **Game Code / Family:** `AHJE` / `AHJ`
- **Release Key:** `AHJE-r0-47a776f9a6abdd4d`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hugo - The Evil Mirror Save Map](Hugo-The-Evil-Mirror-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hugo-the-evil-mirror/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`13` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `18` · LZ77 `0x11/12`: `26` · Huffman `0x13`: `12` · RLE `0x14/15`: `51`
- **Scene & Packaging Footprint:** `5` ROM pointer tables (`≥32` entries, `3` `≥200`) · `4` relative `u32` TOCs · `168` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x01a8c0`, `0x033532`, `0x03cd88`, `0x0419ee`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

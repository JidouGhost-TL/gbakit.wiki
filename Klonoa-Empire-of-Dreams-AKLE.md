# Klonoa - Empire of Dreams

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AKLE-r0-7fe0b833376b560b.html)** · **[Save Format Map](Klonoa-Empire-of-Dreams-AKLE-Save-map)**

- **Full Release Title:** Klonoa - Empire of Dreams (USA)
- **Game Code / Family:** `AKLE` / `AKL`
- **Release Key:** `AKLE-r0-7fe0b833376b560b`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Klonoa - Empire of Dreams Save Map](Klonoa-Empire-of-Dreams-AKLE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/klonoa-empire-of-dreams-akle/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `68` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V121`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`3` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `19` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `6` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `32` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `69` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x18fc8c`, `0x24cf74`, `0x2b829c`, `0x2e90d8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

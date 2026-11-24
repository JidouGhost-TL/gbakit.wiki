# Futari wa Pretty Cure - Arienaai! Yume no Sono wa Daimeikyuu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFPJ-r0-d11a800f7730d559.html)** · **[Save Format Map](Futari-wa-Pretty-Cure-Arienaai-Yume-no-Sono-wa-Daimeikyuu-Save-map)**

- **Full Release Title:** Futari wa Pretty Cure - Arienaai! Yume no Sono wa Daimeikyuu (Japan)
- **Game Code / Family:** `BFPJ` / `BFP`
- **Release Key:** `BFPJ-r0-d11a800f7730d559`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BFPJ-r0-d11a800f7730d559-boot.png) ![Loaded](screenshots/BFPJ-r0-d11a800f7730d559-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Futari wa Pretty Cure - Arienaai! Yume no Sono wa Daimeikyuu Save Map](Futari-wa-Pretty-Cure-Arienaai-Yume-no-Sono-wa-Daimeikyuu-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/futari-wa-pretty-cure-arienaai-yume-no-sono-wa-daimeikyuu/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `806` · RLE (`0x30`): `0` · Compressed Pointer Tables: `10` · SDK Save Tags: `EEPROM_V124`, `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`6` ASCII strings · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `21` · LZ77 `0x11/12`: `95` · Huffman `0x13`: `7` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `16` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `103` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1c1f16`, `0x1c1f32`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Cardcaptor Sakura - Sakura Card Hen - Sakura to Card to Otomodachi

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKSJ-r0-41ddbeb05c16f069.html)** · **[Save Format Map](Cardcaptor-Sakura-Sakura-Card-Hen-Sakura-to-Card-to-Otomodachi-Save-map)**

- **Full Release Title:** Cardcaptor Sakura - Sakura Card Hen - Sakura to Card to Otomodachi (Japan)
- **Game Code / Family:** `BKSJ` / `BKS`
- **Release Key:** `BKSJ-r0-41ddbeb05c16f069`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BKSJ-r0-41ddbeb05c16f069-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Cardcaptor Sakura - Sakura Card Hen - Sakura to Card to Otomodachi Save Map](Cardcaptor-Sakura-Sakura-Card-Hen-Sakura-to-Card-to-Otomodachi-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/cardcaptor-sakura-sakura-card-hen-sakura-to-card-to-otomodachi/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1834` · RLE (`0x30`): `136` · Compressed Pointer Tables: `42` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`27` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `25` · Huffman `0x13`: `9` · RLE `0x14/15`: `31`
- **Scene & Packaging Footprint:** `95` ROM pointer tables (`≥32` entries, `6` `≥200`) · `13` relative `u32` TOCs · `252` OAM metasprite hits · FourCC archives: `PFS `
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x14c932`, `0x1860f2`, `0x187508`, `0x2103e6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

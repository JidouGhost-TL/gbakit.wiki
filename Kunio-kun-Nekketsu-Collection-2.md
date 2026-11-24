# Kunio-kun Nekketsu Collection 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B9BJ-r0-a01d7977d834c6e3.html)** · **[Save Format Map](Kunio-kun-Nekketsu-Collection-2-Save-map)**

- **Full Release Title:** Kunio-kun Nekketsu Collection 2 (Japan)
- **Game Code / Family:** `B9BJ` / `B9B`
- **Release Key:** `B9BJ-r0-a01d7977d834c6e3`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/B9BJ-r0-a01d7977d834c6e3-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kunio-kun Nekketsu Collection 2 Save Map](Kunio-kun-Nekketsu-Collection-2-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kunio-kun-nekketsu-collection-2/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`10` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `2` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `1` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `103` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0008dc`, `0x000910` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x005d70`, `0x005e78`, `0x00621c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

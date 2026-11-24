# Ao-Zora to Nakama-tachi - Yume no Bouken

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AAZJ-r0-9686b20f0aed537c.html)** · **[Save Format Map](Ao-Zora-to-Nakama-tachi-Yume-no-Bouken-Save-map)**

- **Full Release Title:** Ao-Zora to Nakama-tachi - Yume no Bouken (Japan)
- **Game Code / Family:** `AAZJ` / `AAZ`
- **Release Key:** `AAZJ-r0-9686b20f0aed537c`
- **Engine / SDK Community:** `comm-018`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AAZJ-r0-9686b20f0aed537c-boot.png) ![Loaded](screenshots/AAZJ-r0-9686b20f0aed537c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Ao-Zora to Nakama-tachi - Yume no Bouken Save Map](Ao-Zora-to-Nakama-tachi-Yume-no-Bouken-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ao-zora-to-nakama-tachi-yume-no-bouken/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `3316` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `23` · LZ77 `0x11/12`: `48` · Huffman `0x13`: `10` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `14` ROM pointer tables (`≥32` entries, `2` `≥200`) · `18` relative `u32` TOCs · `151` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x007b44`, `0x007bc4`, `0x007bf0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x007f4c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f391c`, `0x123d22`, `0x2c1fae`, `0x2f86a0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

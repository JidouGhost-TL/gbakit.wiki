# World Advance Soccer - Shouri e no Michi

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AASJ-r0-36ad536b79475515.html)** · **[Save Format Map](World-Advance-Soccer-Shouri-e-no-Michi-Save-map)**

- **Full Release Title:** World Advance Soccer - Shouri e no Michi (Japan)
- **Game Code / Family:** `AASJ` / `AAS`
- **Release Key:** `AASJ-r0-36ad536b79475515`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AASJ-r0-36ad536b79475515-boot.png) ![Loaded](screenshots/AASJ-r0-36ad536b79475515-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[World Advance Soccer - Shouri e no Michi Save Map](World-Advance-Soccer-Shouri-e-no-Michi-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/world-advance-soccer-shouri-e-no-michi/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`6` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `26` ROM pointer tables (`≥32` entries, `7` `≥200`) · `0` relative `u32` TOCs · `207` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x09ca98`, `0x09cad8`, `0x09ccec` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x09cddc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x694824`, `0x6a91a6`, `0x6a9aea`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

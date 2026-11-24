# Kisekko Gurumii - Chesty to Nuigurumi-tachi no Mahou no Bouken

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2VJ-r0-aae0c872d22130e5.html)** · **[Save Format Map](Kisekko-Gurumii-Chesty-to-Nuigurumi-tachi-no-Mahou-no-Bouken-Save-map)**

- **Full Release Title:** Kisekko Gurumii - Chesty to Nuigurumi-tachi no Mahou no Bouken (Japan)
- **Game Code / Family:** `A2VJ` / `A2V`
- **Release Key:** `A2VJ-r0-aae0c872d22130e5`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/A2VJ-r0-aae0c872d22130e5-boot.png) ![Loaded](screenshots/A2VJ-r0-aae0c872d22130e5-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kisekko Gurumii - Chesty to Nuigurumi-tachi no Mahou no Bouken Save Map](Kisekko-Gurumii-Chesty-to-Nuigurumi-tachi-no-Mahou-no-Bouken-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kisekko-gurumii-chesty-to-nuigurumi-tachi-no-mahou-no-bouken/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`7` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `2` · RLE `0x14/15`: `22`
- **Scene & Packaging Footprint:** `19` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `283` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0004a0`, `0x000538`, `0x000564` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0008c8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0d3a6e`, `0x0e316e`, `0x111a16`, `0x3b2fda`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

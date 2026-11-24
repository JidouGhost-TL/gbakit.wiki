# Famicom Mini 17 - Takahashi Meijin no Bouken-jima

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FTBJ-r0-63ee997526cba0ac.html)** · **[Save Format Map](Famicom-Mini-17-Takahashi-Meijin-no-Bouken-jima-Save-map)**

- **Full Release Title:** Famicom Mini 17 - Takahashi Meijin no Bouken-jima (Japan)
- **Game Code / Family:** `FTBJ` / `FTB`
- **Release Key:** `FTBJ-r0-63ee997526cba0ac`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FTBJ-r0-63ee997526cba0ac-boot.png) ![Loaded](screenshots/FTBJ-r0-63ee997526cba0ac-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 17 - Takahashi Meijin no Bouken-jima Save Map](Famicom-Mini-17-Takahashi-Meijin-no-Bouken-jima-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-17-takahashi-meijin-no-bouken-jima/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `4` · RLE `0x14/15`: `16`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `127` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04eef4`, `0x085b66`, `0x092d3c`, `0x0fe8e4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

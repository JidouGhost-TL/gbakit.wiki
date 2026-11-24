# Mr. Driller 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BR2E-r0-9f4d7ede2d8894ae.html)** · **[Save Format Map](Mr-Driller-2-Save-map)**

- **Full Release Title:** Mr. Driller 2 (USA) (Virtual Console)
- **Game Code / Family:** `BR2E` / `BR2`
- **Release Key:** `BR2E-r0-9f4d7ede2d8894ae`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BR2E-r0-9f4d7ede2d8894ae-boot.png) ![Loaded](screenshots/BR2E-r0-9f4d7ede2d8894ae-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mr. Driller 2 Save Map](Mr-Driller-2-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mr-driller-2/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`35` ASCII strings · `5` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `19` · LZ77 `0x11/12`: `34` · Huffman `0x13`: `11` · RLE `0x14/15`: `23`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `293` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x156bcc`, `0x1b83dc`, `0x1bfcae`, `0x1c0adc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

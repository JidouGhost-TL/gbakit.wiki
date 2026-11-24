# Power Pro Kun Pocket 5

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A5PJ-r0-e70347f919664dd9.html)** · **[Save Format Map](Power-Pro-Kun-Pocket-5-Save-map)**

- **Full Release Title:** Power Pro Kun Pocket 5 (Japan)
- **Game Code / Family:** `A5PJ` / `A5P`
- **Release Key:** `A5PJ-r0-e70347f919664dd9`
- **Engine / SDK Community:** `comm-030`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Power Pro Kun Pocket 5 Save Map](Power-Pro-Kun-Pocket-5-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/power-pro-kun-pocket-5/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`59` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `26` · Huffman `0x13`: `0` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `162` ROM pointer tables (`≥32` entries, `18` `≥200`) · `13` relative `u32` TOCs · `448` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005840`, `0x005864`, `0x0058c4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x005d38`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x4efb54`, `0x768584`, `0x7abc76`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

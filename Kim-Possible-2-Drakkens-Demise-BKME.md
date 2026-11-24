# Kim Possible 2 - Drakken's Demise

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKME-r0-40c5d612a3e499b4.html)** · **[Save Format Map](Kim-Possible-2-Drakkens-Demise-BKME-Save-map)**

- **Full Release Title:** Kim Possible 2 - Drakken's Demise (USA) (En,Fr)
- **Game Code / Family:** `BKME` / `BKM`
- **Release Key:** `BKME-r0-40c5d612a3e499b4`
- **Engine / SDK Community:** `comm-015`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kim Possible 2 - Drakken's Demise Save Map](Kim-Possible-2-Drakkens-Demise-BKME-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kim-possible-2-drakkens-demise-bkme/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`, `FLASH512_V131`
- **DirectSound WaveData PCM:** `5` samples (`0` looped, `65.4 KB` PCM)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`8` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `2` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `0` `≥200`) · `72` relative `u32` TOCs · `459` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x196be2`, `0x1fc220`, `0x32dfee`, `0x4d747c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

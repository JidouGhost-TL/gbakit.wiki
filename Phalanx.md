# Phalanx

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/APXP-r0-3e36612f1eaca467.html)** · **[Save Format Map](Phalanx-Save-map)**

- **Full Release Title:** Phalanx (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `APXP` / `APX`
- **Release Key:** `APXP-r0-3e36612f1eaca467`
- **Engine / SDK Community:** `comm-035`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/APXP-r0-3e36612f1eaca467-boot.png) ![Loaded](screenshots/APXP-r0-3e36612f1eaca467-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Phalanx Save Map](Phalanx-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/phalanx/phalanx.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/phalanx/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `9` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x40) (`27` ASCII strings · `13` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `38` · LZ77 `0x11/12`: `47` · Huffman `0x13`: `18` · RLE `0x14/15`: `80`
- **Scene & Packaging Footprint:** `11` ROM pointer tables (`≥32` entries, `5` `≥200`) · `0` relative `u32` TOCs · `390` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07ee3e`, `0x09996c`, `0x09ec96`, `0x0b9abc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

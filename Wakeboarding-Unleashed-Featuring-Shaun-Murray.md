# Wakeboarding Unleashed Featuring Shaun Murray

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AWDE-r0-cbeec0174a6d46b4.html)** · **[Save Format Map](Wakeboarding-Unleashed-Featuring-Shaun-Murray-Save-map)**

- **Full Release Title:** Wakeboarding Unleashed Featuring Shaun Murray (USA)
- **Game Code / Family:** `AWDE` / `AWD`
- **Release Key:** `AWDE-r0-cbeec0174a6d46b4`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AWDE-r0-cbeec0174a6d46b4-boot.png) ![Loaded](screenshots/AWDE-r0-cbeec0174a6d46b4-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Wakeboarding Unleashed Featuring Shaun Murray Save Map](Wakeboarding-Unleashed-Featuring-Shaun-Murray-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/wakeboarding-unleashed-featuring-shaun-murray/wakeboarding-unleashed-featuring-shaun-murray.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/wakeboarding-unleashed-featuring-shaun-murray/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`10` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `0` `≥200`) · `25` relative `u32` TOCs · `146` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x4e07f0`, `0x4e09f8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Famicom Mini 26 - Famicom Mukashibanashi - Shin Onigashima - Zen, Kouhen

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FFMJ-r0-749c0eb63b713cff.html)** · **[Save Format Map](Famicom-Mini-26-Famicom-Mukashibanashi-Shin-Onigashima-Zen-Kouhen-Save-map)**

- **Full Release Title:** Famicom Mini 26 - Famicom Mukashibanashi - Shin Onigashima - Zen, Kouhen (Japan)
- **Game Code / Family:** `FFMJ` / `FFM`
- **Release Key:** `FFMJ-r0-749c0eb63b713cff`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FFMJ-r0-749c0eb63b713cff-boot.png) ![Loaded](screenshots/FFMJ-r0-749c0eb63b713cff-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 26 - Famicom Mukashibanashi - Shin Onigashima - Zen, Kouhen Save Map](Famicom-Mini-26-Famicom-Mukashibanashi-Shin-Onigashima-Zen-Kouhen-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-26-famicom-mukashibanashi-shin-onigashima-zen-kouhen/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `25` · Huffman `0x13`: `10` · RLE `0x14/15`: `21`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `98` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x00bd56`, `0x02ef88`, `0x041f84`, `0x0466f8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

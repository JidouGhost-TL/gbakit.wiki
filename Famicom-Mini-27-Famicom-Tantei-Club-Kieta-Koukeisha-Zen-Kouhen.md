# Famicom Mini 27 - Famicom Tantei Club - Kieta Koukeisha - Zen, Kouhen

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FTKJ-r0-ee1c14fd0eb194cf.html)** · **[Save Format Map](Famicom-Mini-27-Famicom-Tantei-Club-Kieta-Koukeisha-Zen-Kouhen-Save-map)**

- **Full Release Title:** Famicom Mini 27 - Famicom Tantei Club - Kieta Koukeisha - Zen, Kouhen (Japan)
- **Game Code / Family:** `FTKJ` / `FTK`
- **Release Key:** `FTKJ-r0-ee1c14fd0eb194cf`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FTKJ-r0-ee1c14fd0eb194cf-boot.png) ![Loaded](screenshots/FTKJ-r0-ee1c14fd0eb194cf-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 27 - Famicom Tantei Club - Kieta Koukeisha - Zen, Kouhen Save Map](Famicom-Mini-27-Famicom-Tantei-Club-Kieta-Koukeisha-Zen-Kouhen-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-27-famicom-tantei-club-kieta-koukeisha-zen-kouhen/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `24` · LZ77 `0x11/12`: `51` · Huffman `0x13`: `19` · RLE `0x14/15`: `41`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `131` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x014220`, `0x01eba8`, `0x054250`, `0x0946cc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

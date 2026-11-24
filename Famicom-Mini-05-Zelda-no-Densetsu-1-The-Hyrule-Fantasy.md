# Famicom Mini 05 - Zelda no Densetsu 1 - The Hyrule Fantasy

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FZLJ-r0-998968a26587100d.html)** · **[Save Format Map](Famicom-Mini-05-Zelda-no-Densetsu-1-The-Hyrule-Fantasy-Save-map)**

- **Full Release Title:** Famicom Mini 05 - Zelda no Densetsu 1 - The Hyrule Fantasy (Japan)
- **Game Code / Family:** `FZLJ` / `FZL`
- **Release Key:** `FZLJ-r0-998968a26587100d`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FZLJ-r0-998968a26587100d-boot.png) ![Loaded](screenshots/FZLJ-r0-998968a26587100d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 05 - Zelda no Densetsu 1 - The Hyrule Fantasy Save Map](Famicom-Mini-05-Zelda-no-Densetsu-1-The-Hyrule-Fantasy-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-05-zelda-no-densetsu-1-the-hyrule-fantasy/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `4` · RLE `0x14/15`: `24`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `46` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

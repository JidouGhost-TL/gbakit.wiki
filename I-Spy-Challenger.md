# I Spy Challenger!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A4CE-r0-24c222bb1813f24e.html)** · **[Save Format Map](I-Spy-Challenger-Save-map)**

- **Full Release Title:** I Spy Challenger! (USA)
- **Game Code / Family:** `A4CE` / `A4C`
- **Release Key:** `A4CE-r0-24c222bb1813f24e`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A4CE-r0-24c222bb1813f24e-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[I Spy Challenger! Save Map](I-Spy-Challenger-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/i-spy-challenger/i-spy-challenger.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/i-spy-challenger/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `16` · **Caller Chains:** `8` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **DirectSound WaveData PCM:** `31` samples (`0` looped, `944.9 KB` PCM)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`44` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `257` ROM pointer tables (`≥32` entries, `4` `≥200`) · `2` relative `u32` TOCs · `232` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

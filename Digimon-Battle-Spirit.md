# Digimon - Battle Spirit

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A8SP-r0-2bd62ed8e9a35a42.html)** · **[Save Format Map](Digimon-Battle-Spirit-Save-map)**

- **Full Release Title:** Digimon - Battle Spirit (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `A8SP` / `A8S`
- **Release Key:** `A8SP-r0-2bd62ed8e9a35a42`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A8SP-r0-2bd62ed8e9a35a42-boot.png) ![Loaded](screenshots/A8SP-r0-2bd62ed8e9a35a42-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Digimon - Battle Spirit Save Map](Digimon-Battle-Spirit-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/digimon-battle-spirit/digimon-battle-spirit.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/digimon-battle-spirit/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `21` · **Caller Chains:** `3` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `157` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

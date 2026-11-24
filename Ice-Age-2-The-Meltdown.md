# Ice Age 2 - The Meltdown

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BIAP-r0-d45e90e663b787b5.html)** · **[Save Format Map](Ice-Age-2-The-Meltdown-Save-map)**

- **Full Release Title:** Ice Age 2 - The Meltdown (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `BIAP` / `BIA`
- **Release Key:** `BIAP-r0-d45e90e663b787b5`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BIAP-r0-d45e90e663b787b5-boot.png) ![Loaded](screenshots/BIAP-r0-d45e90e663b787b5-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Ice Age 2 - The Meltdown Save Map](Ice-Age-2-The-Meltdown-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/ice-age-2-the-meltdown/ice-age-2-the-meltdown.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ice-age-2-the-meltdown/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `12` · **Caller Chains:** `6` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `14` · RLE `0x14/15`: `32`
- **Scene & Packaging Footprint:** `39` ROM pointer tables (`≥32` entries, `1` `≥200`) · `25` relative `u32` TOCs · `173` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07de34`, `0x0864a6`, `0x0b6350`, `0x0e3db4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

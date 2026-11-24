# Lord of the Rings, The - The Two Towers

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALPE-r0-0c74d49252fce1e7.html)** · **[Save Format Map](Lord-of-the-Rings-The-The-Two-Towers-Save-map)**

- **Full Release Title:** Lord of the Rings, The - The Two Towers (USA, Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `ALPE` / `ALP`
- **Release Key:** `ALPE-r0-0c74d49252fce1e7`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ALPE-r0-0c74d49252fce1e7-boot.png) ![Loaded](screenshots/ALPE-r0-0c74d49252fce1e7-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Lord of the Rings, The - The Two Towers Save Map](Lord-of-the-Rings-The-The-Two-Towers-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/lord-of-the-rings-the-the-two-towers/lord-of-the-rings-the-the-two-towers.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lord-of-the-rings-the-the-two-towers/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `13` · **Caller Chains:** `3` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `232` · RLE (`0x30`): `124` · Compressed Pointer Tables: `5` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings · `6` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `35` · LZ77 `0x11/12`: `1001` · Huffman `0x13`: `13` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `42` ROM pointer tables (`≥32` entries, `8` `≥200`) · `217` relative `u32` TOCs · `200` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03cdfc`, `0x03ce98`, `0x03cf10` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03d298`, `0x03d30c`, `0x03d33c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0584d8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x058b34`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05e806`, `0x06055e`, `0x15c0de`, `0x1cbea2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

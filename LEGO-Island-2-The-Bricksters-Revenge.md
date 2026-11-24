# LEGO Island 2 - The Brickster's Revenge

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AL2P-r0-0adb5cd81f7ea2c0.html)** · **[Save Format Map](LEGO-Island-2-The-Bricksters-Revenge-Save-map)**

- **Full Release Title:** LEGO Island 2 - The Brickster's Revenge (Europe) (En,Fr,De,Es,It,Nl,Sv,Da)
- **Game Code / Family:** `AL2P` / `AL2`
- **Release Key:** `AL2P-r0-0adb5cd81f7ea2c0`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AL2P-r0-0adb5cd81f7ea2c0-boot.png) ![Loaded](screenshots/AL2P-r0-0adb5cd81f7ea2c0-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[LEGO Island 2 - The Brickster's Revenge Save Map](LEGO-Island-2-The-Bricksters-Revenge-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lego-island-2-the-bricksters-revenge/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`29` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `210` · Huffman `0x13`: `3` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `52` ROM pointer tables (`≥32` entries, `1` `≥200`) · `4` relative `u32` TOCs · `395` OAM metasprite hits · FourCC archives: `RIFF`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002250`, `0x002278`, `0x0024a0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00258c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0985e2`, `0x687f3a`, `0x68c86a`, `0x6a478a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

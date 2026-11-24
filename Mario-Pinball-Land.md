# Mario Pinball Land

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMVE-r0-a26faded57dd0938.html)** · **[Save Format Map](Mario-Pinball-Land-Save-map)**

- **Full Release Title:** Mario Pinball Land (USA, Australia)
- **Game Code / Family:** `BMVE` / `BMV`
- **Release Key:** `BMVE-r0-a26faded57dd0938`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mario Pinball Land Save Map](Mario-Pinball-Land-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/mario-pinball-land/mario-pinball-land.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mario-pinball-land/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `15` · **Caller Chains:** `4` · **Python-Verified Checksums:** `2`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`8` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `30` · LZ77 `0x11/12`: `25` · Huffman `0x13`: `19` · RLE `0x14/15`: `31`
- **Scene & Packaging Footprint:** `8` ROM pointer tables (`≥32` entries, `5` `≥200`) · `2` relative `u32` TOCs · `155` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x044880`, `0x04e3b6`, `0x0e39f0`, `0x0e39fc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Sims 2, The - Pets

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B4OX-r0-ff7ba5c9a372373c.html)** · **[Save Format Map](Sims-2-The-Pets-Save-map)**

- **Full Release Title:** Sims 2, The - Pets (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `B4OX` / `B4O`
- **Release Key:** `B4OX-r0-ff7ba5c9a372373c`
- **Engine / SDK Community:** `comm-015`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/B4OX-r0-ff7ba5c9a372373c-boot.png) ![Loaded](screenshots/B4OX-r0-ff7ba5c9a372373c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sims 2, The - Pets Save Map](Sims-2-The-Pets-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/sims-2-the-pets/sims-2-the-pets.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sims-2-the-pets/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `20` · **Caller Chains:** `6` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`16` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `108` ROM pointer tables (`≥32` entries, `4` `≥200`) · `537` relative `u32` TOCs · `237` OAM metasprite hits · FourCC archives: `GAX2`, `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x056ba4`, `0x056cd4`, `0x05bb08` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x05bc24`, `0x05bc88`, `0x05bcf4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x056190`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x056158`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x842cf0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06dc6e`, `0x6f2f7a`, `0x857b84`, `0xa4d2e0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

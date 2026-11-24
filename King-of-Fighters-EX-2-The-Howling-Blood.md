# King of Fighters EX 2, The - Howling Blood

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AEXE-r0-d374ada18c16e78c.html)** · **[Save Format Map](King-of-Fighters-EX-2-The-Howling-Blood-Save-map)**

- **Full Release Title:** King of Fighters EX 2, The - Howling Blood (USA)
- **Game Code / Family:** `AEXE` / `AEX`
- **Release Key:** `AEXE-r0-d374ada18c16e78c`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[King of Fighters EX 2, The - Howling Blood Save Map](King-of-Fighters-EX-2-The-Howling-Blood-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/king-of-fighters-ex-2-the-howling-blood/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `16` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `0` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `66` ROM pointer tables (`≥32` entries, `30` `≥200`) · `84` relative `u32` TOCs · `241` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x08da14`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x08db10`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x460e24`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x20c2f8`, `0x5c42a2`, `0x6162d0`, `0x637eba` · ARM SWI 0x25 (`0xEF000025`): `0x21ba2c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Ed, Edd n Eddy - The Mis-Edventures

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BEDP-r0-5bad7265b089a07d.html)** · **[Save Format Map](Ed-Edd-n-Eddy-The-Mis-Edventures-BEDP-Save-map)**

- **Full Release Title:** Ed, Edd n Eddy - The Mis-Edventures (Europe) (En,Fr)
- **Game Code / Family:** `BEDP` / `BED`
- **Release Key:** `BEDP-r0-5bad7265b089a07d`
- **Engine / SDK Community:** `comm-015`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BEDP-r0-5bad7265b089a07d-boot.png) ![Loaded](screenshots/BEDP-r0-5bad7265b089a07d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Ed, Edd n Eddy - The Mis-Edventures Save Map](Ed-Edd-n-Eddy-The-Mis-Edventures-BEDP-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ed-edd-n-eddy-the-mis-edventures-bedp/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`87` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `0` `≥200`) · `104` relative `u32` TOCs · `167` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x020108`, `0x020238`, `0x0245f0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02470c`, `0x024770`, `0x0247dc`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x01f6f4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x77a000`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x01f6bc`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x77a008`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x77a00c`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x779ffc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0385c6`, `0x72f09a`, `0x751a2c`, `0x752662`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

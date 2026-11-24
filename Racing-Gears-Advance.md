# Racing Gears Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BRAP-r0-af12ef0d39364078.html)** · **[Save Format Map](Racing-Gears-Advance-Save-map)**

- **Full Release Title:** Racing Gears Advance (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BRAP` / `BRA`
- **Release Key:** `BRAP-r0-af12ef0d39364078`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BRAP-r0-af12ef0d39364078-boot.png) ![Loaded](screenshots/BRAP-r0-af12ef0d39364078-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Racing Gears Advance Save Map](Racing-Gears-Advance-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/racing-gears-advance/racing-gears-advance.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/racing-gears-advance/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `7` · **Caller Chains:** `5` · **Python-Verified Checksums:** `2`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`8` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `28` ROM pointer tables (`≥32` entries, `1` `≥200`) · `14` relative `u32` TOCs · `268` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x006dd0`, `0x007668` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x124cc8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x1248a0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x16621c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x22df36`, `0x24889a`, `0x26df3a`, `0x2841a6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

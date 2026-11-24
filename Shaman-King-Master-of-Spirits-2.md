# Shaman King - Master of Spirits 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B2MP-r0-71a634ec37b85bcc.html)** · **[Save Format Map](Shaman-King-Master-of-Spirits-2-Save-map)**

- **Full Release Title:** Shaman King - Master of Spirits 2 (Europe) (En,Fr,De)
- **Game Code / Family:** `B2MP` / `B2M`
- **Release Key:** `B2MP-r0-71a634ec37b85bcc`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/B2MP-r0-71a634ec37b85bcc-boot.png) ![Loaded](screenshots/B2MP-r0-71a634ec37b85bcc-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shaman King - Master of Spirits 2 Save Map](Shaman-King-Master-of-Spirits-2-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/shaman-king-master-of-spirits-2/shaman-king-master-of-spirits-2.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shaman-king-master-of-spirits-2/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `32` · **Caller Chains:** `6` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`611` ASCII strings · `5` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `4` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `119` ROM pointer tables (`≥32` entries, `7` `≥200`) · `60` relative `u32` TOCs · `541` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x9f2b18`, `0x9f2b78`, `0xa8ca5c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x6deff4`, `0x6fd76c`, `0x8821bc`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x638f04`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x6df004`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x16ed3a`, `0x18adbe`, `0x2bf5b0`, `0x421ff4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

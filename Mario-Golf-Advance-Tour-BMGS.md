# Mario Golf - Advance Tour

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMGS-r0-1e681d97301e790a.html)**

- **Full Release Title:** Mario Golf - Advance Tour (Spain)
- **Game Code / Family:** `BMGS` / `BMG`
- **Release Key:** `BMGS-r0-1e681d97301e790a`
- **Engine / SDK Community:** `comm-046`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BMGS-r0-1e681d97301e790a-boot.png) ![Loaded](screenshots/BMGS-r0-1e681d97301e790a-loaded.png)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`18` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `4` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `45` ROM pointer tables (`≥32` entries, `5` `≥200`) · `160` relative `u32` TOCs · `94` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**, **Wireless Adapter (RFU_V1021)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x0235ec`
- **Wireless Adapter (RFU_V1021):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1021` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01839c`, `0x018494`, `0x018584` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x018fb4`, `0x019620`, `0x01edfc`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0179d8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x017928`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0179e0`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x017780`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0177e0`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x017784`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0179dc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x0280fc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x028108`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07d17c`, `0x096004`, `0x0962b4`, `0x0a1464` · SDK signatures: `MBOOT` at `0x028100`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

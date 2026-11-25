# Pokemon - Emerald Version

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BPEE-r0-a9dec84dfe7f62ab.html)** · **[Save Format Map](Pokemon-Emerald-Version-Save-map)**

- **Full Release Title:** Pokemon - Emerald Version (USA, Europe)
- **Game Code / Family:** `BPEE` / `BPE`
- **Release Key:** `BPEE-r0-a9dec84dfe7f62ab`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BPEE-r0-a9dec84dfe7f62ab-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pokemon - Emerald Version Save Map](Pokemon-Emerald-Version-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pokemon-emerald-version/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `2` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Game Freak Gen 3 custom 1-byte charmap (base 'A' = 0xBB) (`30` ASCII strings · `21` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `150` ROM pointer tables (`≥32` entries, `27` `≥200`) · `28` relative `u32` TOCs · `147` OAM metasprite hits

### Verified ROM Offsets & Notes (Game Freak / Nintendo · RPG)

- **Verified Text Encoding:** Custom 1-byte charmap (0x00=' ', 0xA1='0', 0xBB='A', 0xD5='a', 0xFC=ext, 0xFD=var, 0xFE=NL, 0xFF=END)
- **Sample String Offset:** `0x1e881b`
- **Sample Decoded Text:** `PROF. BIRCH?\pOh! What an adorable POKéMON!\nYou got it from PRO`
- **VWF Width Table:** `0x633B03`
- **VWF Widths ('A'–'J' px):** `[5, 5, 5, 4, 4, 5, 4, 5, 5, 5]`
- **Map Group Table:** `0x485D60`
- **Sample Map Header:** `0x4824B8`
- **Map Layout (Metatiles):** `30×30` metatiles
- **Map Events:** objects: 9, warps: 6, coord_scripts: 8, bg_events: 8
- **First Object Event:** `0x525fd0`
- **NPC Script Bytecode:** `0x1DC3FD`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC)
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x9a31e8`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `2` load references in code
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Link**, **Wireless Adapter (RFU_V1026)**
- **e-Reader Link:** Game-side e-Reader Link / Card-e compatible title
- **Wireless Adapter (RFU_V1026):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1026` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x009a50`, `0x00a480`, `0x00b2f4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00b588`, `0x00bb60`, `0x00bc24`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x1fe7fc`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x25f380`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0xc24830`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x9b4390`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x9a324c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x9a3258`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU WAIT` at offset `0x2ed6e8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU BOOT` at offset `0x2ed6f7`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU ERROR` at offset `0x2ed706`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU RESET` at offset `0x2ed715`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU CONFIG` at offset `0x2ed724`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU START` at offset `0x2ed733`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU START` at offset `0x2ed760`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SC POLL` at offset `0x2ed742`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SP POLL` at offset `0x2ed751`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU SEND ERR` at offset `0x2ed76f`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU CP POLL` at offset `0x2ed77e`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x21ea78`, `0x2e7096`, `0x361d50`, `0x6bdfb4` · SDK signatures: `MBOOT` at `0x9a3250`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

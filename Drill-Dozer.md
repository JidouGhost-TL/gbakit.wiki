# Drill Dozer

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/V49E-r0-95b8a2b69103dcbc.html)**

- **Full Release Title:** Drill Dozer (USA)
- **Game Code / Family:** `V49E` / `V49`
- **Release Key:** `V49E-r0-95b8a2b69103dcbc`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/V49E-r0-95b8a2b69103dcbc-boot.png)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Game Freak Gen 3 custom 1-byte charmap (base 'A' = 0xBB) (`26` ASCII strings · `3` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `16` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `52` ROM pointer tables (`≥32` entries, `7` `≥200`) · `0` relative `u32` TOCs · `275` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** 📳 Rumble Motor
- **Cartridge Rumble Motor:** `built_in_vibration_motor` actuated by `bit_3 (0x08 on GPIO_PORT_DATA)`
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x0c2e84` · official 18 KB GBP logo @ `0x44d4b8`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0c2d54`, `0x0c3008` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0c2dd8`, `0x0c2e5c`, `0x0c2ec8`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x02be0c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1103ae`, `0x200332`, `0x510884`, `0x540832`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Sonic Advance 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B3SE-r0-f937fa93b97b14b9.html)**

- **Full Release Title:** Sonic Advance 3 (USA) (En,Ja,Fr,De,Es,It)
- **Game Code / Family:** `B3SE` / `B3S`
- **Release Key:** `B3SE-r0-f937fa93b97b14b9`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/B3SE-r0-f937fa93b97b14b9-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080d6340)
- **Button Sequence:** `UP, R, DOWN, L, RIGHT, LEFT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03003422` · **ROM Table Address:** `0x080d6340`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B3SE
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `27` · RLE (`0x30`): `101` · Compressed Pointer Tables: `5` · SDK Save Tags: `FLASH512_V131`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`72` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `17` · Huffman `0x13`: `7` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `39` ROM pointer tables (`≥32` entries, `6` `≥200`) · `10` relative `u32` TOCs · `362` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x0c6070` · official 18 KB GBP logo @ `0x2b4fb8`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x023adc`, `0x023c10`, `0x023cc0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x08d014`, `0x0c3634`, `0x0c3698`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c71ae`, `0x0eda38`, `0x12b1e6`, `0x140fb8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

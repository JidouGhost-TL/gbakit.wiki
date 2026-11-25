# Kingdom Hearts - Chain of Memories

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B8CE-r0-6f6e7b61bb7b6ef7.html)** · **[Save Format Map](Kingdom-Hearts-Chain-of-Memories-Save-map)**

- **Full Release Title:** Kingdom Hearts - Chain of Memories (USA)
- **Game Code / Family:** `B8CE` / `B8C`
- **Release Key:** `B8CE-r0-6f6e7b61bb7b6ef7`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B8CE-r0-6f6e7b61bb7b6ef7-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x088bc6b8)
- **Button Sequence:** `UP, UP, START, A, SELECT, B, SELECT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x02034014` · **ROM Table Address:** `0x088bc6b8`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B8CE
```

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kingdom Hearts - Chain of Memories Save Map](Kingdom-Hearts-Chain-of-Memories-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/kingdom-hearts-chain-of-memories/kingdom-hearts-chain-of-memories.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kingdom-hearts-chain-of-memories/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `0` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `4` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V103`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`198` ASCII strings · `34` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `119` ROM pointer tables (`≥32` entries, `17` `≥200`) · `18` relative `u32` TOCs · `348` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x121724`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x006df0`, `0x006ec4`, `0x0070cc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x006e08`, `0x0074e0`, `0x0075ac`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x6479f4`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x2a2478`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x43d900`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1d6252`, `0x26819e`, `0x2681a2`, `0x278098`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

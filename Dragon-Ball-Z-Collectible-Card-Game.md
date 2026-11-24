# Dragon Ball Z - Collectible Card Game

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ADZE-r0-4cd9ad352ead5b83.html)** · **[Save Format Map](Dragon-Ball-Z-Collectible-Card-Game-Save-map)**

- **Full Release Title:** Dragon Ball Z - Collectible Card Game (USA)
- **Game Code / Family:** `ADZE` / `ADZ`
- **Release Key:** `ADZE-r0-4cd9ad352ead5b83`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ADZE-r0-4cd9ad352ead5b83-boot.png) ![Loaded](screenshots/ADZE-r0-4cd9ad352ead5b83-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 1), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** All Cards Unlocked in Database
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02004000`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** All cards unlocked; EWRAM card database and VRAM display update

```sh
gbakit cheat verify ADZE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ADZE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ADZE_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Dragon Ball Z - Collectible Card Game Save Map](Dragon-Ball-Z-Collectible-Card-Game-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dragon-ball-z-collectible-card-game/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`934` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `6` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `36` ROM pointer tables (`≥32` entries, `9` `≥200`) · `0` relative `u32` TOCs · `310` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x05851c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0778b8`, `0x08f7c2`, `0x0ad0a2`, `0x0fc080`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

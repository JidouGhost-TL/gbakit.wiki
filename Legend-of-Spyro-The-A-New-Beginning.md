# Legend of Spyro, The - A New Beginning

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B3YP-r0-0dc54e9f679d2dd6.html)** · **[Save Format Map](Legend-of-Spyro-The-A-New-Beginning-Save-map)**

- **Full Release Title:** Legend of Spyro, The - A New Beginning (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `B3YP` / `B3Y`
- **Release Key:** `B3YP-r0-0dc54e9f679d2dd6`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/B3YP-r0-0dc54e9f679d2dd6-boot.png) ![Loaded](screenshots/B3YP-r0-0dc54e9f679d2dd6-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Legend of Spyro, The - A New Beginning Save Map](Legend-of-Spyro-The-A-New-Beginning-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/legend-of-spyro-the-a-new-beginning/legend-of-spyro-the-a-new-beginning.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/legend-of-spyro-the-a-new-beginning/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `36` · **Caller Chains:** `7` · **Python-Verified Checksums:** `2`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,572` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `22` · LZ77 `0x11/12`: `25` · Huffman `0x13`: `14` · RLE `0x14/15`: `29`
- **Scene & Packaging Footprint:** `63` ROM pointer tables (`≥32` entries, `2` `≥200`) · `95` relative `u32` TOCs · `229` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0af920`, `0x0d9946`, `0x0dfd12`, `0x16bca8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

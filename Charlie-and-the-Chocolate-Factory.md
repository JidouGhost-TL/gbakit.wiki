# Charlie and the Chocolate Factory

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BCFE-r0-908aa26aa73dfd4e.html)** · **[Save Format Map](Charlie-and-the-Chocolate-Factory-Save-map)**

- **Full Release Title:** Charlie and the Chocolate Factory (USA) (En,Fr,Es,Nl)
- **Game Code / Family:** `BCFE` / `BCF`
- **Release Key:** `BCFE-r0-908aa26aa73dfd4e`
- **Engine / SDK Community:** `comm-029`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BCFE-r0-908aa26aa73dfd4e-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Charlie and the Chocolate Factory Save Map](Charlie-and-the-Chocolate-Factory-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/charlie-and-the-chocolate-factory/charlie-and-the-chocolate-factory.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/charlie-and-the-chocolate-factory/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `10` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `4587` · RLE (`0x30`): `175` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07a1ea`, `0x0b7746`, `0x0b891e`, `0x27d0c6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

# Crash of the Titans

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BQCE-r0-8442dd6172714f20.html)** · **[Save Format Map](Crash-of-the-Titans-Save-map)**

- **Full Release Title:** Crash of the Titans (USA) (En,Fr)
- **Game Code / Family:** `BQCE` / `BQC`
- **Release Key:** `BQCE-r0-8442dd6172714f20`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BQCE-r0-8442dd6172714f20-boot.png) ![Loaded](screenshots/BQCE-r0-8442dd6172714f20-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Crash of the Titans Save Map](Crash-of-the-Titans-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/crash-of-the-titans/crash-of-the-titans.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/crash-of-the-titans/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `10` · **Caller Chains:** `5` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `61` · RLE (`0x30`): `1` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x23c36e`, `0x243f5c`, `0x2bc314`, `0x4dd7ee`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

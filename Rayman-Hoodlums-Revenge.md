# Rayman - Hoodlums' Revenge

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BRYP-r0-7669b9f2630d5eca.html)** · **[Save Format Map](Rayman-Hoodlums-Revenge-Save-map)**

- **Full Release Title:** Rayman - Hoodlums' Revenge (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `BRYP` / `BRY`
- **Release Key:** `BRYP-r0-7669b9f2630d5eca`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BRYP-r0-7669b9f2630d5eca-boot.png) ![Loaded](screenshots/BRYP-r0-7669b9f2630d5eca-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Rayman - Hoodlums' Revenge Save Map](Rayman-Hoodlums-Revenge-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/rayman-hoodlums-revenge/rayman-hoodlums-revenge.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/rayman-hoodlums-revenge/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `21` · **Caller Chains:** `6` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x079c3e`, `0x09dc7a`, `0x0be5e0`, `0x0d966a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

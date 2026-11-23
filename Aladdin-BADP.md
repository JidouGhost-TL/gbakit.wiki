# Aladdin

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BADP-r0-f42b1216b27bc47f.html)** · **[Save Format Map](Aladdin-BADP-Save-map)**

- **Full Release Title:** Aladdin (Europe) (En,Fr,De,Es)
- **Game Code / Family:** `BADP` / `BAD`
- **Release Key:** `BADP-r0-f42b1216b27bc47f`
- **Engine / SDK Community:** `comm-076`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BADP-r0-f42b1216b27bc47f-boot.png) ![Loaded](screenshots/BADP-r0-f42b1216b27bc47f-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Aladdin Save Map](Aladdin-BADP-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/aladdin-badp/aladdin-badp.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/aladdin-badp/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `15` · **Caller Chains:** `7` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c5704`, `0x0fc94c`, `0x123ff6`, `0x18289e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

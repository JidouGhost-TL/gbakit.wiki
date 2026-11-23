# Jurassic Park III - Dino Attack

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AJQP-r0-25c31819213f690b.html)** · **[Save Format Map](Jurassic-Park-III-Dino-Attack-Save-map)**

- **Full Release Title:** Jurassic Park III - Dino Attack (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AJQP` / `AJQ`
- **Release Key:** `AJQP-r0-25c31819213f690b`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AJQP-r0-25c31819213f690b-boot.png) ![Loaded](screenshots/AJQP-r0-25c31819213f690b-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Jurassic Park III - Dino Attack Save Map](Jurassic-Park-III-Dino-Attack-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/jurassic-park-iii-dino-attack/jurassic-park-iii-dino-attack.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/jurassic-park-iii-dino-attack/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `16` · **Caller Chains:** `3` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0babcc`, `0x0f6ae4`, `0x10ce16`, `0x16c328`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

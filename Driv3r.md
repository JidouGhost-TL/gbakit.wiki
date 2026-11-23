# Driv3r

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B3RE-r0-86dbaa89aaaad0ae.html)** · **[Save Format Map](Driv3r-Save-map)**

- **Full Release Title:** Driv3r (USA)
- **Game Code / Family:** `B3RE` / `B3R`
- **Release Key:** `B3RE-r0-86dbaa89aaaad0ae`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/B3RE-r0-86dbaa89aaaad0ae-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Driv3r Save Map](Driv3r-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/driv3r/driv3r.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/driv3r/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `8` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1a35f2`, `0x1e4d6c`, `0x26a20c`, `0x277152`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

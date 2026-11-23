# Hamtaro - Rainbow Rescue

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A84E-r0-2e3a8e3962c9d5fb.html)** · **[Save Format Map](Hamtaro-Rainbow-Rescue-Save-map)**

- **Full Release Title:** Hamtaro - Rainbow Rescue (USA) (Proto) (2003-07-29)
- **Game Code / Family:** `A84E` / `A84`
- **Release Key:** `A84E-r0-2e3a8e3962c9d5fb`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A84E-r0-2e3a8e3962c9d5fb-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hamtaro - Rainbow Rescue Save Map](Hamtaro-Rainbow-Rescue-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/hamtaro-rainbow-rescue/hamtaro-rainbow-rescue.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hamtaro-rainbow-rescue/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `21` · **Caller Chains:** `3` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x05fa1c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2127e2`, `0x3ba662`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

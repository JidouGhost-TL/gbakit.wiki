# Blender Bros.

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ABRE-r0-5d9a18f14392d823.html)** · **[Save Format Map](Blender-Bros-Save-map)**

- **Full Release Title:** Blender Bros. (USA)
- **Game Code / Family:** `ABRE` / `ABR`
- **Release Key:** `ABRE-r0-5d9a18f14392d823`
- **Engine / SDK Community:** `comm-010`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ABRE-r0-5d9a18f14392d823-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Blender Bros. Save Map](Blender-Bros-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/blender-bros/blender-bros.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/blender-bros/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `12` · **Caller Chains:** `3` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `5` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005c40`, `0x005c9c`, `0x006068` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x005d5c`, `0x005dc0`, `0x005e2c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05e64e`, `0x091c72`, `0x0b9e76`, `0x0d8062`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

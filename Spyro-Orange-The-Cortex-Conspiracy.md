# Spyro Orange - The Cortex Conspiracy

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BSTE-r1-974ff2bab4e5d7d2.html)** · **[Save Format Map](Spyro-Orange-The-Cortex-Conspiracy-Save-map)**

- **Full Release Title:** Spyro Orange - The Cortex Conspiracy (USA) (Rev 1)
- **Game Code / Family:** `BSTE` / `BST`
- **Release Key:** `BSTE-r1-974ff2bab4e5d7d2`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BSTE-r1-974ff2bab4e5d7d2-boot.png) ![Loaded](screenshots/BSTE-r1-974ff2bab4e5d7d2-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Spyro Orange - The Cortex Conspiracy Save Map](Spyro-Orange-The-Cortex-Conspiracy-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/spyro-orange-the-cortex-conspiracy/spyro-orange-the-cortex-conspiracy.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/spyro-orange-the-cortex-conspiracy/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `20` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x025834`, `0x034130`, `0x0341b8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03423c`, `0x0342a4`, `0x034314`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x035b34`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x03b38a`, `0x38008e`, `0x614bba`, `0x94acca`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

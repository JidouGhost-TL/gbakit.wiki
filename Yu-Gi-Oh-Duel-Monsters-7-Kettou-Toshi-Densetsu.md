# Yu-Gi-Oh! Duel Monsters 7 - Kettou Toshi Densetsu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AY7J-r0-a60ea170e5daaee6.html)** · **[Save Format Map](Yu-Gi-Oh-Duel-Monsters-7-Kettou-Toshi-Densetsu-Save-map)**

- **Full Release Title:** Yu-Gi-Oh! Duel Monsters 7 - Kettou Toshi Densetsu (Japan)
- **Game Code / Family:** `AY7J` / `AY7`
- **Release Key:** `AY7J-r0-a60ea170e5daaee6`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AY7J-r0-a60ea170e5daaee6-boot.png) ![Loaded](screenshots/AY7J-r0-a60ea170e5daaee6-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Yu-Gi-Oh! Duel Monsters 7 - Kettou Toshi Densetsu Save Map](Yu-Gi-Oh-Duel-Monsters-7-Kettou-Toshi-Densetsu-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/yu-gi-oh-duel-monsters-7-kettou-toshi-densetsu/yu-gi-oh-duel-monsters-7-kettou-toshi-densetsu.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/yu-gi-oh-duel-monsters-7-kettou-toshi-densetsu/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `16` · **Caller Chains:** `4` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01d230`, `0x01d27c`, `0x01d294` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01d228`, `0x01d244`, `0x01da1c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x066f02`, `0x076052`, `0x0a5628`, `0x0c37f4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

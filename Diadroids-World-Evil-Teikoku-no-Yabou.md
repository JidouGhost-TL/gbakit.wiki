# Diadroids World - Evil Teikoku no Yabou

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ADDJ-r0-6f11248fe4946628.html)** · **[Save Format Map](Diadroids-World-Evil-Teikoku-no-Yabou-Save-map)**

- **Full Release Title:** Diadroids World - Evil Teikoku no Yabou (Japan)
- **Game Code / Family:** `ADDJ` / `ADD`
- **Release Key:** `ADDJ-r0-6f11248fe4946628`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/ADDJ-r0-6f11248fe4946628-boot.png) ![Loaded](screenshots/ADDJ-r0-6f11248fe4946628-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Diadroids World - Evil Teikoku no Yabou Save Map](Diadroids-World-Evil-Teikoku-no-Yabou-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/diadroids-world-evil-teikoku-no-yabou/diadroids-world-evil-teikoku-no-yabou.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/diadroids-world-evil-teikoku-no-yabou/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `10` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x005138`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x005ce4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

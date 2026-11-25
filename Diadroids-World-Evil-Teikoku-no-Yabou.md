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

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`132` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `37` ROM pointer tables (`≥32` entries, `7` `≥200`) · `0` relative `u32` TOCs · `352` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x5dd252`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x005138`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x005ce4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)

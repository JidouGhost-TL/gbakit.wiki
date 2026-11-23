# Matantei Loki Ragnarok - Gensou no Labyrinth

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMRJ-r0-b2aa51f3f655eb48.html)** · **[Save Format Map](Matantei-Loki-Ragnarok-Gensou-no-Labyrinth-Save-map)**

- **Full Release Title:** Matantei Loki Ragnarok - Gensou no Labyrinth (Japan)
- **Game Code / Family:** `BMRJ` / `BMR`
- **Release Key:** `BMRJ-r0-b2aa51f3f655eb48`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BMRJ-r0-b2aa51f3f655eb48-boot.png) ![Loaded](screenshots/BMRJ-r0-b2aa51f3f655eb48-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Matantei Loki Ragnarok - Gensou no Labyrinth Save Map](Matantei-Loki-Ragnarok-Gensou-no-Labyrinth-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/matantei-loki-ragnarok-gensou-no-labyrinth/matantei-loki-ragnarok-gensou-no-labyrinth.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/matantei-loki-ragnarok-gensou-no-labyrinth/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `10` · **Caller Chains:** `5` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x016164`, `0x0161e0`, `0x0162a4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x016480`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
